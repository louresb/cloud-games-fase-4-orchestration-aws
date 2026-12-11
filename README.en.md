# FIAP Cloud Games - Phase 4 AWS

This repository centralizes the infrastructure and orchestration for Phase 4 of FIAP Cloud Games: managed Kubernetes, CI/CD, Redis, OpenSearch, NoSQL, private registry, Ingress, external secrets, rolling updates, and observability.

## Target architecture

```mermaid
flowchart TB
    Client["Client"] --> Ingress["ALB Ingress / NGINX Ingress"]

    subgraph EKS["Amazon EKS - namespace fcg-apps"]
        Users["Users API (.NET 10)"]
        Catalog["Catalog API (.NET 10)"]
        Payments["Payments Worker/API (.NET 10)"]
        Notifications["Notifications Worker (.NET 10)"]
        Audit["Audit API (.NET 10)"]
    end

    subgraph Data["AWS managed/data services"]
        ECR["Amazon ECR private registry"]
        Redis["ElastiCache Redis"]
        OpenSearch["Amazon OpenSearch"]
        DynamoDB["DynamoDB audit table"]
        Secrets["AWS Secrets Manager"]
    end

    Broker["RabbitMQ event bus"]
    Logs["Serilog + Loki/Grafana + CloudWatch-ready"]

    Ingress --> Users
    Ingress --> Catalog
    Ingress --> Payments
    Ingress --> Audit

    Catalog --> Redis
    Catalog --> OpenSearch
    Users --> Broker
    Catalog --> Broker
    Payments --> Broker
    Broker --> Notifications
    Broker --> Audit
    Audit --> DynamoDB
    Secrets --> EKS
    Users --> Logs
    Catalog --> Logs
    Payments --> Logs
    Notifications --> Logs
    Audit --> Logs
    ECR --> EKS
```

## Phase 4 repositories

- [Users](https://github.com/louresb/cloud-games-fase-4-users)
- [Catalog](https://github.com/louresb/cloud-games-fase-4-catalog)
- [Payments](https://github.com/louresb/cloud-games-fase-4-payments)
- [Notifications](https://github.com/louresb/cloud-games-fase-4-notifications)
- [Audit](https://github.com/louresb/cloud-games-fase-4-audit)

## Services

| Service | Phase 4 status | Main items |
|---|---|---|
| Users | Implemented | JWT with `tenant_id`, TenantId in entity/migration, health checks, Serilog, K8s/HPA/CI-CD |
| Catalog | Implemented | Redis cache-aside, OpenSearch fuzzy search/read model, TenantId in Game, K8s/HPA/CI-CD |
| Payments | Implemented | Mock gateway, events with `TenantId`/`CorrelationId` headers, K8s/HPA/CI-CD |
| Notifications | Implemented | Event-driven worker, MassTransit filter for TenantId in logs, K8s/HPA/CI-CD |
| Audit | Implemented | Consumes events, persists in DynamoDB, tenant/correlation query endpoint, K8s/HPA/CI-CD |
| Orchestration | Implemented | Terraform EKS/ECR/Redis/OpenSearch/DynamoDB/Secrets, Ingress, local infrastructure, and scripts |

## Multi-tenant ready

Official tenants: `FIAP`, `Alura`, `PM3`.

Delivered preparations:

- `TenantId` in signup/login and main entities (`User`, `Game`).
- JWT claim `tenant_id` and HTTP headers `X-Tenant-Id`.
- MassTransit `TenantId` header propagated in events.
- Audit partitioned by `TenantId` in DynamoDB.
- Structured logs with `TenantId` and `CorrelationId`.

## AWS infrastructure

Terraform in `terraform/` provisions:

- Managed EKS with a managed node group.
- Private ECR for the 5 services.
- ElastiCache Redis.
- OpenSearch Service.
- DynamoDB for the audit trail.
- AWS Secrets Manager.
- IAM/IRSA for access without credentials in the pod.
- Optional ECS resource for Notifications, disabled by default.

Sensitive values are not hardcoded. Use a local `terraform.tfvars` or a secret manager/CI secrets.

## Kubernetes

Main manifests:

- `k8s/namespaces.yaml`
- `k8s/fcg-ingress.yaml`
- `k8s/redis-deployment.yaml` and `k8s/opensearch-deployment.yaml` for a local/kind demo
- `k8s/dynamodb-local-deployment.yaml` for a local/kind demo
- `k8s/external-secrets-operator.yaml` for EKS with AWS Secrets Manager
- `k8s/*` in each service with Deployment, Service, ConfigMap, and HPA

All service Deployments use RollingUpdate with `maxUnavailable: 0` and requests/limits.

## CI/CD

Each service repository contains:

- `.github/workflows/build-and-test.yml`
- `.github/workflows/deploy.yml`

Deployment pipeline:

1. `dotnet restore/build/test`
2. `docker build`
3. AWS authentication with credentials configured in GitHub
4. push to Amazon ECR
5. `aws eks update-kubeconfig`
6. `kubectl apply`
7. `kubectl rollout status`

## Local execution

Local dependencies:

```powershell
cd cloud-games-fase-4-orchestration-aws
copy .env.example .env
# adjust SQL_PASSWORD, JWT_SECRET, PAYMENT_WEBHOOK_API_KEY if necessary
docker compose -f docker-compose.fase4.yaml up -d
```

Code validation:

```powershell
.\scripts\validate-phase4.ps1
```

Deployment to an already configured Kubernetes cluster:

```powershell
.\scripts\deploy-k8s-local.ps1
kubectl -n fcg-apps get pods,svc,hpa,ingress
```

