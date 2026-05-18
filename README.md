# aws-ecs-finops

> Infraestrutura AWS production-ready com ECS Fargate, EFS, ECR, Secrets Manager, CloudFront e ALB. Padrões de FinOps integrados desde a arquitetura.

Repositório com módulos Terraform e runbooks operacionais utilizados em projetos de migração e otimização de custos em AWS. Desenvolvido para cenários reais de empresas que precisam escalar workloads containerizados com controle financeiro.

---

## Casos de uso

| Cenário | Solução |
|---|---|
| Aplicação web com picos de tráfego | ECS Fargate + ALB + Auto Scaling |
| Armazenamento compartilhado entre containers | EFS montado em tasks ECS |
| Distribuição de assets estáticos | CloudFront + S3 + Cache policies |
| Gestão de credenciais e API keys | Secrets Manager + IAM Roles for Tasks |
| Redução de custos em 30-60% | FinOps: Savings Plans + Rightsizing + Spot |
| Registry privado de imagens | ECR com lifecycle policies automáticas |

---

## Arquitetura

```
                    ┌─────────────┐
         Internet   │  CloudFront │  CDN + WAF
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │     ALB     │  Application Load Balancer
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────▼──┐   ┌─────▼──┐  ┌─────▼──┐
        │  ECS   │   │  ECS   │  │  ECS   │  Fargate Tasks
        │ Task 1 │   │ Task 2 │  │ Task N │
        └─────┬──┘   └─────┬──┘  └─────┬──┘
              └────────────┼────────────┘
                           │
                    ┌──────▼──────┐
                    │     EFS     │  Shared Storage
                    └─────────────┘

        ECR ──── imagens Docker versionadas
        Secrets Manager ──── credenciais injetadas via IAM
        CloudWatch ──── logs centralizados + alertas
```

---

## Estrutura

```
aws-ecs-finops/
├── terraform/
│   ├── modules/
│   │   ├── ecs-cluster/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── outputs.tf
│   │   ├── ecs-service/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── outputs.tf
│   │   ├── alb/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── outputs.tf
│   │   ├── efs/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── outputs.tf
│   │   ├── ecr/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── outputs.tf
│   │   ├── cloudfront/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── outputs.tf
│   │   └── secrets/
│   │       ├── main.tf
│   │       ├── variables.tf
│   │       └── outputs.tf
│   ├── environments/
│   │   ├── production/
│   │   │   ├── main.tf
│   │   │   └── terraform.tfvars
│   │   └── staging/
│   │       ├── main.tf
│   │       └── terraform.tfvars
│   └── backend.tf
├── finops/
│   ├── cost-analysis.md
│   ├── savings-plans.md
│   └── rightsizing-guide.md
├── runbooks/
│   ├── deploy-new-service.md
│   ├── rollback-procedure.md
│   ├── incident-response.md
│   └── ecr-cleanup.md
└── README.md
```

---

## Módulo ECS Cluster

```hcl
# terraform/modules/ecs-cluster/main.tf

resource "aws_ecs_cluster" "main" {
  name = "${var.project}-${var.environment}"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }

  tags = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "terraform"
    CostCenter  = var.cost_center
  }
}

resource "aws_ecs_cluster_capacity_providers" "main" {
  cluster_name = aws_ecs_cluster.main.name

  capacity_providers = ["FARGATE", "FARGATE_SPOT"]

  default_capacity_provider_strategy {
    base              = 1
    weight            = 70
    capacity_provider = "FARGATE"
  }

  # FinOps: usa FARGATE_SPOT para workloads tolerantes a interrupção
  default_capacity_provider_strategy {
    weight            = 30
    capacity_provider = "FARGATE_SPOT"
  }
}
```

---

## Módulo ECS Service

```hcl
# terraform/modules/ecs-service/main.tf

resource "aws_ecs_task_definition" "app" {
  family                   = "${var.project}-${var.service_name}"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = var.cpu
  memory                   = var.memory
  execution_role_arn       = aws_iam_role.execution.arn
  task_role_arn            = aws_iam_role.task.arn

  container_definitions = jsonencode([
    {
      name      = var.service_name
      image     = "${var.ecr_repository_url}:${var.image_tag}"
      essential = true

      portMappings = [
        {
          containerPort = var.container_port
          protocol      = "tcp"
        }
      ]

      # Secrets injetados via Secrets Manager — nunca em variáveis plaintext
      secrets = [
        for secret in var.secrets : {
          name      = secret.env_name
          valueFrom = "arn:aws:secretsmanager:${var.region}:${var.account_id}:secret:${var.project}/${var.environment}/${secret.secret_name}"
        }
      ]

      mountPoints = var.efs_enabled ? [
        {
          sourceVolume  = "efs-storage"
          containerPath = var.efs_mount_path
          readOnly      = false
        }
      ] : []

      logConfiguration = {
        logDriver = "awslogs"
        options = {
          "awslogs-group"         = "/ecs/${var.project}/${var.service_name}"
          "awslogs-region"        = var.region
          "awslogs-stream-prefix" = var.environment
        }
      }

      healthCheck = {
        command     = ["CMD-SHELL", "curl -f http://localhost:${var.container_port}${var.health_check_path} || exit 1"]
        interval    = 30
        timeout     = 5
        retries     = 3
        startPeriod = 60
      }
    }
  ])

  dynamic "volume" {
    for_each = var.efs_enabled ? [1] : []
    content {
      name = "efs-storage"
      efs_volume_configuration {
        file_system_id          = var.efs_file_system_id
        transit_encryption      = "ENABLED"
        authorization_config {
          access_point_id = var.efs_access_point_id
          iam             = "ENABLED"
        }
      }
    }
  }
}

resource "aws_ecs_service" "app" {
  name            = var.service_name
  cluster         = var.cluster_id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = var.desired_count

  capacity_provider_strategy {
    capacity_provider = "FARGATE"
    weight            = 70
    base              = 1
  }

  capacity_provider_strategy {
    capacity_provider = "FARGATE_SPOT"
    weight            = 30
  }

  network_configuration {
    subnets          = var.private_subnet_ids
    security_groups  = [aws_security_group.service.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = var.target_group_arn
    container_name   = var.service_name
    container_port   = var.container_port
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  deployment_controller {
    type = "ECS"
  }

  lifecycle {
    ignore_changes = [desired_count]
  }
}

# Auto Scaling
resource "aws_appautoscaling_target" "ecs" {
  max_capacity       = var.max_count
  min_capacity       = var.min_count
  resource_id        = "service/${var.cluster_name}/${aws_ecs_service.app.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "cpu" {
  name               = "${var.service_name}-cpu-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.ecs.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs.scalable_dimension
  service_namespace  = aws_appautoscaling_target.ecs.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    target_value       = 70.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}
```

---

## Módulo ECR com lifecycle policies

```hcl
# terraform/modules/ecr/main.tf

resource "aws_ecr_repository" "app" {
  name                 = "${var.project}/${var.service_name}"
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true  # scan de vulnerabilidades automático
  }

  encryption_configuration {
    encryption_type = "AES256"
  }

  tags = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

# FinOps: mantém apenas as últimas 10 imagens tagged e limpa untagged após 1 dia
resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name

  policy = jsonencode({
    rules = [
      {
        rulePriority = 1
        description  = "Remove imagens untagged após 1 dia"
        selection = {
          tagStatus   = "untagged"
          countType   = "sinceImagePushed"
          countUnit   = "days"
          countNumber = 1
        }
        action = { type = "expire" }
      },
      {
        rulePriority = 2
        description  = "Mantém apenas as últimas 10 imagens por ambiente"
        selection = {
          tagStatus     = "tagged"
          tagPrefixList = ["production", "staging", "v"]
          countType     = "imageCountMoreThan"
          countNumber   = 10
        }
        action = { type = "expire" }
      }
    ]
  })
}
```

---

## FinOps: Guia de otimização de custos

```markdown
# finops/cost-analysis.md

## Estratégia de redução de custos ECS Fargate

### 1. FARGATE_SPOT para workloads tolerantes
Workloads de background, processamento async e ambientes de staging
podem usar 100% FARGATE_SPOT. Economia média: 70% vs Fargate on-demand.

### 2. Rightsizing de CPU e Memory
Monitorar via CloudWatch Container Insights:
- CPU utilization média < 20%: reduzir para metade
- Memory utilization média < 30%: reduzir para metade
- Revisão mensal obrigatória

### 3. Savings Plans
Compute Savings Plans com 1 ano de comprometimento.
Economia de 20-40% vs on-demand para workloads estáveis.

### 4. ECR lifecycle policies
Sem lifecycle policy, ECR acumula GB silenciosamente.
Custo: $0.10/GB/mês. Com as policies acima: economia de 60-90% em storage.

### 5. CloudFront para assets estáticos
Servir assets via S3+CloudFront reduz custo de transferência de dados
de $0.09/GB (ALB) para $0.0085/GB (CloudFront). Economia: ~90%.

### 6. Nat Gateway
Principal fonte de custo escondido em VPCs.
Alternativa: VPC Endpoints para S3, ECR, Secrets Manager e CloudWatch.
Redução de 30-60% no custo de Nat Gateway.
```

---

## Runbook: Deploy de novo serviço

```markdown
# runbooks/deploy-new-service.md

## Pré-requisitos
- [ ] Dockerfile testado localmente
- [ ] Variáveis de ambiente mapeadas
- [ ] Secrets criados no Secrets Manager
- [ ] Health check endpoint implementado (/health)

## Passo a passo

### 1. Criar repositório ECR
terraform apply -target=module.ecr

### 2. Build e push da imagem
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  <account_id>.dkr.ecr.us-east-1.amazonaws.com

docker build -t <project>/<service>:production .
docker push <project>/<service>:production

### 3. Criar task definition e service
terraform apply -target=module.ecs-service

### 4. Validar deploy
aws ecs describe-services \
  --cluster <cluster-name> \
  --services <service-name> \
  --query 'services[0].deployments'

### 5. Verificar health check no ALB
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>

## Rollback
Em caso de falha, o deployment circuit breaker reverte automaticamente.
Para rollback manual:
aws ecs update-service \
  --cluster <cluster> \
  --service <service> \
  --task-definition <previous-task-definition-arn>
```

---

## Pré-requisitos

- Terraform >= 1.5
- AWS CLI configurado com permissões adequadas
- Conta AWS com acesso a ECS, ECR, EFS, ALB, CloudFront, Secrets Manager

---

## Contato

Dúvidas sobre implementação ou casos de uso específicos:

[![Site](https://img.shields.io/badge/Site-lastlevel.com.br-00f5ff?style=flat-square)](https://lastlevel.com.br)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Fale_conosco-00e87a?style=flat-square&logo=whatsapp)](https://wa.me/554137987968)
