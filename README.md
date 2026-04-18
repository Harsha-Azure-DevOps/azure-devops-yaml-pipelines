<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,2,5,30&height=180&section=header&text=Azure%20DevOps%20YAML%20Pipelines&fontSize=36&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Enterprise-grade%20CI%2FCD%20%7C%20AKS%20%7C%20Helm%20%7C%20Security%20Scanning%20%7C%20Blue%2FGreen%20Deploy&descAlignY=60&descColor=BFE0FF"/>

<br/>

[![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-YAML_Pipelines-0078D4?style=for-the-badge&logo=azuredevops&logoColor=white)](#)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-AKS-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](#)
[![Helm](https://img.shields.io/badge/Helm-Charts-0F1689?style=for-the-badge&logo=helm&logoColor=white)](#)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Docker-ACR-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#)
[![Security](https://img.shields.io/badge/Security-Trivy_Scan-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](#)

[![Pipeline Status](https://img.shields.io/badge/Pipeline-Passing-2ea44f?style=for-the-badge&logo=githubactions&logoColor=white)](#)
[![Stages](https://img.shields.io/badge/Stages-7_Stages-0078D4?style=for-the-badge)](#)
[![Environments](https://img.shields.io/badge/Environments-Dev_%7C_QA_%7C_Prod-1D9E75?style=for-the-badge)](#)
[![Author](https://img.shields.io/badge/Author-Harsha_Vardhan_G-7F77DD?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/harsha-vardhan-g-11a43a213)

</div>

---

## What This Repository Demonstrates

This repository contains **production-grade Azure DevOps YAML pipelines** based on real enterprise CI/CD patterns implemented during my work as an Azure DevOps Engineer at **ValueLabs (ME Bank)** and **Quest Global (Pfizer)**.

It showcases how I design and implement pipelines that are:

- **Secure** — Trivy vulnerability scanning blocks HIGH/CRITICAL CVEs before production
- **Reliable** — atomic Helm deployments with automatic rollback on failure
- **Scalable** — reusable YAML templates parameterised across environments
- **Auditable** — manual approval gates, image tagging, and full deployment history

---

## Pipeline Architecture

```
PR Push ──────────────────────────────────────────────────────────────────────┐
                                                                              │
  PR Validation ──► Lint + Type Check ──► Unit Tests ──► Docker Build ──► Helm Lint
                                                                              │
develop / main push ──────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  Stage 1 — BUILD          Install → Test → Docker Build → Push ACR → Artifact │
│  Stage 2 — SECURITY SCAN  Trivy scan · block on HIGH/CRITICAL CVEs          │
│  Stage 3 — DEPLOY DEV     Helm upgrade → AKS dev · 1 replica · verify       │
│  Stage 4 — INTEGRATION    Integration test suite · publish results           │
│  Stage 5 — DEPLOY QA      Helm upgrade → AKS qa  · 2 replicas · verify      │
│  Stage 6 — APPROVAL GATE  Manual sign-off · 24h window · Release Manager    │
│  Stage 7 — DEPLOY PROD    Blue/Green → AKS prod · 3 replicas · smoke tests  │
└─────────────────────────────────────────────────────────────────────────────┘
         │
         └──► Emergency Rollback Pipeline (manual trigger, helm rollback)
```

> Full interactive diagram: [`docs/pipeline-architecture.mermaid`](docs/pipeline-architecture.mermaid)

---

## Repository Structure

```
azure-devops-yaml-pipelines/
│
├── .azure-pipelines/
│   ├── ci-cd-pipeline.yml            ← Main 7-stage CI/CD pipeline
│   ├── infrastructure-pipeline.yml   ← Terraform plan → apply pipeline
│   ├── pr-validation.yml             ← PR fast-feedback pipeline
│   ├── rollback-pipeline.yml         ← Emergency rollback (manual)
│   │
│   └── templates/
│       ├── helm-deploy.yml           ← Reusable Helm deploy template
│       ├── smoke-test.yml            ← Post-deploy smoke test template
│       ├── terraform-plan.yml        ← Reusable Terraform plan template
│       └── terraform-apply.yml       ← Reusable Terraform apply template
│
├── docs/
│   └── pipeline-architecture.mermaid ← Architecture diagram (Mermaid)
│
└── README.md
```

---

## Pipeline Breakdown

### 1. Main CI/CD Pipeline — `ci-cd-pipeline.yml`

The core pipeline covering the full software delivery lifecycle across three environments.

| Stage | Trigger | Key Actions |
|-------|---------|-------------|
| **Build** | Every push | Install deps → Unit tests → Docker build → ACR push → Helm artifact |
| **Security Scan** | After Build | Trivy container scan — blocks HIGH/CRITICAL CVEs |
| **Deploy Dev** | `develop` branch | Helm upgrade → AKS dev (1 replica) → rollout verify |
| **Integration Tests** | After Dev deploy | Full integration suite → JUnit results |
| **Deploy QA** | After int. tests pass | Helm upgrade → AKS qa (2 replicas) → rollout verify |
| **Approval Gate** | `main` branch only | Manual sign-off with 24h window |
| **Deploy Production** | After approval | Blue/Green → AKS prod (3 replicas) → smoke tests → image tag |

**Key design decisions:**
- `--atomic` flag on Helm ensures automatic rollback if deployment fails health checks
- Image tagged as `stable-<buildId>` only after successful production smoke tests
- Environment-specific `values-<env>.yaml` files keep config clean and auditable
- Variable groups per environment — secrets never hardcoded in pipeline YAML

---

### 2. PR Validation Pipeline — `pr-validation.yml`

Fast feedback on every pull request. Runs in parallel to reduce PR cycle time.

```
Lint (Flake8 + Black + Bandit + Hadolint)
Unit Tests (80% coverage gate enforced)
Docker Build preview (no push)
Helm Chart lint (all 3 environments)
Terraform plan (on PRs targeting main)
```

The 80% code coverage gate prevents regressions from landing in protected branches.

---

### 3. Infrastructure Pipeline — `infrastructure-pipeline.yml`

Manages Azure infrastructure changes via Terraform with plan/apply split.

```
Validate → Format Check → tf init
Plan     → Dev, QA, Prod plans run in parallel
Apply    → Dev auto-applies · Prod requires approval gate
```

Plans for all environments run in parallel, reducing total pipeline time significantly.

---

### 4. Emergency Rollback Pipeline — `rollback-pipeline.yml`

One-click production rollback without needing a full redeploy cycle.

- Triggered **manually only** — never auto-runs
- Requires operator to type `CONFIRM` to prevent accidental runs
- Supports rolling back to any specific Helm revision
- Runs a smoke test after rollback to confirm health

---

## Reusable Templates

### `templates/helm-deploy.yml`

Parameterised template used by Dev, QA, and Production stages. Takes environment-specific values (namespace, replica count, resource limits) as parameters — one template serves all three environments.

```yaml
- template: templates/helm-deploy.yml
  parameters:
    environment: 'prod'
    namespace: 'production'
    aksServiceConnection: 'AKS-Prod-ServiceConnection'
    imageTag: $(tag)
    replicaCount: 3
    resourceLimitCpu: '2000m'
    resourceLimitMemory: '2Gi'
```

### `templates/smoke-test.yml`

Post-deploy health validation with configurable retry logic. Checks `/health`, `/api/v1/status`, `/metrics`, and `/readyz` endpoints.

---

## Security Practices Implemented

| Practice | Implementation |
|----------|---------------|
| Container vulnerability scanning | Trivy scan — HIGH/CRITICAL CVEs break the build |
| Secret management | Azure Key Vault + Variable Groups — zero hardcoded secrets |
| Identity-based access | Managed Identity / Service Principal per environment |
| Least-privilege ACR access | Per-environment ACR pull secrets via Kubernetes secrets |
| Production approval gates | Manual sign-off required via Azure DevOps environments |
| Image provenance | Stable image tag applied only after successful prod smoke test |

---

## Environment Configuration

Each environment uses isolated resources and separate service connections:

| Resource | Dev | QA | Production |
|----------|-----|----|------------|
| AKS Cluster | `aks-mebank-dev` | `aks-mebank-qa` | `aks-mebank-prod` |
| Namespace | `dev` | `qa` | `production` |
| Replicas | 1 | 2 | 3 |
| CPU limit | 500m | 1000m | 2000m |
| Memory limit | 512Mi | 1Gi | 2Gi |
| Approval gate | None | None | Manual — 24h |

---

## Skills Demonstrated

```
Azure DevOps YAML Pipelines    Multi-stage · Templates · Variable Groups · Environments
AKS / Kubernetes               Namespaces · Rollout verification · Health probing
Helm                           Upgrade/install · Atomic deploys · History-limited releases
Docker / ACR                   Multi-stage builds · Image tagging · Label metadata
Trivy                          Container scanning · CVE severity gating
Terraform                      Plan/apply split · Backend config · Parallel env plans
Security                       Secrets in Key Vault · RBAC · Managed Identity
Reliability                    Atomic rollouts · Smoke tests · Emergency rollback
```

---

## Related Repositories

| Repository | Description |
|------------|-------------|
| [terraform-azure-modules](https://github.com/Harsha-Azure-DevOps/terraform-azure-modules) | Reusable Terraform modules (VNet, AKS, Key Vault, NSG) |
| [aks-helm-deployment-pipeline](https://github.com/Harsha-Azure-DevOps/aks-helm-deployment-pipeline) | Full AKS deployment with Helm charts included |
| [monitoring-stack](https://github.com/Harsha-Azure-DevOps/monitoring-stack) | Prometheus + Grafana observability as code |
| [devops-scripts](https://github.com/Harsha-Azure-DevOps/devops-scripts) | Python & Bash automation scripts |

---

<div align="center">

**Harsha Vardhan G** — Azure DevOps Engineer · London, UK

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/harsha-vardhan-g-11a43a213)
[![Email](https://img.shields.io/badge/Email-Hire_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:harshavardhan.azure@gmail.com)
[![AZ-400](https://img.shields.io/badge/AZ--400-Certified-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](#)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,2,5,30&height=80&section=footer"/>

</div>
