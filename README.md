<h1 align="center">House Price Predictor — End-to-End MLOps on AWS EKS</h1>

<p align="center">
  <img src="images/aws-logo.png" alt="AWS" width="120" />
</p>

<p align="center">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white">
  <img alt="Amazon EKS" src="https://img.shields.io/badge/Amazon_EKS-FF9900?logo=amazon-eks&logoColor=white">
  <img alt="Karpenter" src="https://img.shields.io/badge/Karpenter-FF9900?logo=kubernetes&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white">
  <img alt="Docker Hub" src="https://img.shields.io/badge/Docker_Hub-2496ED?logo=docker&logoColor=white">
  <img alt="Argo CD" src="https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white">
  <img alt="Argo Rollouts" src="https://img.shields.io/badge/Argo_Rollouts-EF7B4D?logo=argo&logoColor=white">
</p>
<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python_3.11-3776AB?logo=python&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white">
  <img alt="MLflow" src="https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white">
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white">
  <img alt="CloudWatch" src="https://img.shields.io/badge/CloudWatch-FF4F8B?logo=amazoncloudwatch&logoColor=white">
</p>

End-to-end MLOps platform: a house price model trained in **GitHub Actions** and tracked in **MLflow**, served by a **FastAPI** model API and a **Streamlit** web app on **Amazon EKS**, provisioned with **Terraform**, delivered with **Argo CD** and **Argo Rollouts** canary releases, and observed with **Amazon Managed Prometheus**, **Grafana**, and **CloudWatch**.

This repository is the write-up and the screenshots from the validated run. Terraform, Kubernetes manifests, CI/CD workflows, and application source stay in a private repository.

> **Status:** Built and validated on AWS in November 2026. All screenshots below were taken on the running platform. To control cost, the stack is brought up on demand, so the endpoints below respond only while it is running.

<table width="100%">
  <tr>
    <td><strong>Cloud</strong></td>
    <td>AWS <code>us-east-1</code> · 2 availability zones</td>
  </tr>
  <tr>
    <td><strong>Compute</strong></td>
    <td>EKS <code>my-eks-cluster</code> (Kubernetes 1.34) · managed node group + Karpenter (Spot)</td>
  </tr>
  <tr>
    <td><strong>IaC</strong></td>
    <td>Terraform · 16 modules · remote state in S3</td>
  </tr>
  <tr>
    <td><strong>ML</strong></td>
    <td>scikit-learn Gradient Boosting · MLflow tracking + model registry</td>
  </tr>
  <tr>
    <td><strong>Delivery</strong></td>
    <td>GitHub Actions → Docker Hub → Argo CD → Argo Rollouts (canary)</td>
  </tr>
  <tr>
    <td><strong>Data</strong></td>
    <td>S3 (datasets, model artifacts) · RDS PostgreSQL 16 (MLflow metadata)</td>
  </tr>
  <tr>
    <td><strong>Observability</strong></td>
    <td>Prometheus agent → Amazon Managed Prometheus → Grafana · CloudWatch Container Insights</td>
  </tr>
</table>

| Service | Endpoint |
|---|---|
| Home valuation app | https://house-price.simsoliver.com |
| Argo CD | https://argocd.simsoliver.com |
| Grafana | https://grafana.simsoliver.com |
| MLflow | https://mlflow.simsoliver.com |

## Contents

1. [Architecture](#architecture)
2. [Highlights](#highlights)
3. [Repository layout](#repository-layout)
4. [Machine learning pipeline](#machine-learning-pipeline)
5. [Application](#application)
6. [Infrastructure (Terraform)](#infrastructure-terraform)
7. [CI/CD](#cicd)
8. [GitOps & progressive delivery](#gitops--progressive-delivery)
9. [Observability](#observability)
10. [Security & networking](#security--networking)
11. [Operations](#operations)
12. [Roadmap](#roadmap)
13. [Author](#author)

---

## Architecture

<p align="center">
  <img src="images/house-price-architecture-v24.png" alt="House Price Predictor architecture" width="820" />
</p>

**Request path**

```text
Visitor   → Route 53 → App ALB (HTTPS) → streamlit :8501 → model :8000  POST /predict
Operator  → Route 53 → Ops ALB (HTTPS) → Argo CD :8080 · Grafana :3000 · MLflow :5000
```

---

## Highlights

- **MLOps** — reproducible clean → feature → train pipeline in CI, experiments and model versions in MLflow
- **IaC** — VPC, EKS, Karpenter, RDS, S3, AMP, ACM, Route 53, IAM, and every Helm add-on in Terraform
- **CI/CD** — path-filtered workflows, Trivy vulnerability and secret scans, SBOMs, smoke tests, immutable SHA tags
- **GitOps** — Argo CD keeps the cluster in sync with Git; CI promotes images by committing the new tag
- **Progressive delivery** — Argo Rollouts canary with automated health analysis and automatic abort
- **Reliability** — 2 replicas per app across zones, HPA, PodDisruptionBudgets, topology spread
- **Observability** — Prometheus metrics in AMP, Grafana dashboards and provisioned alert rules, CloudWatch logs
- **Security** — private nodes, NetworkPolicies, restricted Pod Security, GitHub OIDC, KMS, Secrets Manager
- **Cost control** — Spot capacity, Karpenter consolidation, documented teardown and restore

---

## Repository layout

This public repository holds the report only:

```text
README.md           this write-up
images/             architecture diagram and live console captures
LICENSE             all rights reserved
```

Private source layout (not in this repository):

```text
data/               source dataset
src/                cleaning, feature engineering, training, model API
streamlit_app/      home valuation web app
notebooks/          EDA and model selection
infrastructure/     Terraform: state bootstrap, environment, 16 modules
deployment/         Kubernetes manifests synced by Argo CD
.github/workflows/  API CI, Streamlit CI, Promote images
docs/               runbook, teardown, security, rollouts, observability
```

---

## Machine learning pipeline

| Stage | What it does | Output |
|---|---|---|
| Clean | Fills missing values (median / mode) and removes price outliers (IQR) | Cleaned dataset |
| Features | Adds engineered features, fits an imputer + one-hot encoder | Feature table + saved preprocessor |
| Select | Compares Linear Regression, Random Forest, Gradient Boosting, and XGBoost in notebooks | Chosen model and hyperparameters in a config file |
| Train | Trains the chosen model, logs MAE and R² to MLflow | Model artifact, registered as `house_price_model` |

Features: `sqft`, `bedrooms`, `bathrooms`, `location`, `condition`, plus engineered `house_age`, `bed_bath_ratio`, and `price_per_sqft` (see [Roadmap](#roadmap)). Training runs in CI on every change to the data, the pipeline code, or the config, so the model in production always matches the code on `main`.

### Experiment tracking — MLflow

MLflow runs on EKS behind the ops ALB with basic auth. Run metadata lives in RDS PostgreSQL, and artifacts are stored in S3.

<table width="100%">
  <tr>
    <th colspan="2" align="center">Runs</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/mlflow-runs.png" width="520" alt="MLflow runs" />
    </td>
  </tr>
  <tr>
    <th align="center" width="50%">MAE and R² per run</th>
    <th align="center" width="50%">Run details</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/mlflow-run-metrics-chart.png" width="390" alt="MLflow metrics chart" />
    </td>
    <td align="center">
      <img src="images/mlflow-run-details.png" width="390" alt="MLflow run details" />
    </td>
  </tr>
  <tr>
    <th colspan="2" align="center">Registered model versions</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/mlflow-registered-models.png" width="100%" alt="MLflow registered models" />
    </td>
  </tr>
</table>

#### MLflow storage

<table width="100%">
  <tr>
    <th align="center" width="50%">RDS PostgreSQL — tracking store</th>
    <th align="center" width="50%">S3 — model artifacts</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/rds-mlflow-database.png" width="100%" alt="RDS MLflow database" />
    </td>
    <td align="center">
      <img src="images/s3-mlflow-artifacts.png" width="100%" alt="S3 MLflow artifacts" />
    </td>
  </tr>
</table>

---

## Application

| Component | Port | Image | Role |
|---|---|---|---|
| `model` | 8000 | `house-price-model:<sha>` | FastAPI — loads the model and preprocessor, returns a price and a ±10% range |
| `streamlit` | 8501 | `streamlit:<sha>` | Web form — sends property details to `model`, shows the valuation |

| Endpoint | Method | Purpose |
|---|---|---|
| `/predict` | POST | One house → `predicted_price`, `confidence_interval`, `prediction_time` |
| `/batch-predict` | POST | Many houses → list of prices |
| `/health` | GET | Liveness, readiness, and canary analysis |
| `/metrics` | GET | Prometheus metrics (request count, latency, status codes) |

### Home valuation app

<table width="100%">
  <tr>
    <th colspan="2" align="center">Valuation — 2,350 sq ft · 3 bed · rural · built 1996</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/streamlit-valuation-rural-2350.png" width="520" alt="Valuation, rural 2,350 sq ft" />
    </td>
  </tr>
  <tr>
    <th align="center" width="50%">1,500 sq ft · suburban · built 2000</th>
    <th align="center" width="50%">1,700 sq ft · rural · built 2002</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/streamlit-valuation-suburban-1500.png" width="390" alt="Valuation, suburban 1,500 sq ft" />
    </td>
    <td align="center">
      <img src="images/streamlit-valuation-rural-1700.png" width="390" alt="Valuation, rural 1,700 sq ft" />
    </td>
  </tr>
</table>

---

## Infrastructure (Terraform)

| Module | Responsibility |
|---|---|
| `network` | VPC, 4 private + 2 public subnets, NAT gateway per zone, route tables |
| `security-groups` | Ops ALB, app ALB, and node security groups |
| `eks` | Control plane (KMS-encrypted secrets, all log types), managed node group, add-ons |
| `karpenter` | Controller, Spot interruption queue, `NodePool` + `EC2NodeClass` |
| `load-balancer` · `dns` · `certificate` | AWS Load Balancer Controller, ExternalDNS, ACM wildcard certificate |
| `argocd` · `rollouts` | Argo CD and Argo Rollouts via Helm |
| `monitoring` · `amp` | kube-prometheus-stack (agent mode), Grafana alert rules, Amazon Managed Prometheus |
| `mlflow` · `rds` · `data` · `secrets` | MLflow server, PostgreSQL 16, S3 data bucket, Secrets Manager |
| `iam/*` | Roles for EKS, Karpenter, LBC, ExternalDNS, AMP, MLflow (Pod Identity), GitHub OIDC |

A bootstrap stack creates the versioned, encrypted S3 state bucket (native S3 locking). A pre-apply check runs `terraform fmt`, `terraform validate`, TFLint, and Trivy before every apply.

### EKS nodes (multi-AZ)

Two Spot `t3.small` nodes in the managed node group run cluster add-ons. Karpenter adds Spot `t3.large` nodes for application pods. Each panel below is the pod list for one node.

<table width="100%">
  <tr>
    <th align="center" width="50%">EC2</th>
    <th align="center" width="50%">EKS compute</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/eks-ec2-instances.png" width="100%" alt="EC2 instances" />
    </td>
    <td align="center">
      <img src="images/eks-compute-nodes.png" width="100%" alt="EKS compute nodes" />
    </td>
  </tr>
  <tr>
    <th align="center">10.0.1.10 · node group · us-east-1a</th>
    <th align="center">10.0.2.140 · node group · us-east-1b</th>
  </tr>
  <tr>
    <td align="center"><img src="images/eks-pods-10-0-1-10.png" width="100%" alt="Pods on 10.0.1.10" /></td>
    <td align="center"><img src="images/eks-pods-10-0-2-140.png" width="100%" alt="Pods on 10.0.2.140" /></td>
  </tr>
  <tr>
    <th align="center">10.0.3.152 · Karpenter · model + Streamlit</th>
    <th align="center">10.0.4.227 · Karpenter · Argo CD + Rollouts</th>
  </tr>
  <tr>
    <td align="center"><img src="images/eks-pods-10-0-3-152.png" width="100%" alt="Pods on 10.0.3.152" /></td>
    <td align="center"><img src="images/eks-pods-10-0-4-227.png" width="100%" alt="Pods on 10.0.4.227" /></td>
  </tr>
</table>

---

## CI/CD

| Workflow | Trigger | Jobs |
|---|---|---|
| **API CI** | Changes to the data, pipeline code, model config, or API | `data-processing` → `model-training` → `build-and-publish` |
| **Streamlit CI** | Changes to the web app | `build-and-push` |
| **Promote images** | Either CI succeeds on `main` | Run both images together, move `:latest`, commit the SHA tag to the GitOps manifests |

Every image is scanned by Trivy for critical CVEs and secrets, smoke-tested, and described by an SPDX SBOM before it is pushed. Pull requests run the full pipeline but stop before the push, and their outputs go to `s3://…/pull-requests/<number>/`. AWS access uses GitHub OIDC, so no long-lived AWS keys are stored in GitHub.

From merge to promoted images takes about 7 minutes of pipeline time: API CI 6 m 36 s, then Promote 43 s. Argo CD then syncs the new tag and starts the canary.

<table width="100%">
  <tr>
    <th align="center">GitHub Actions</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/github-banner.png" width="100%" alt="GitHub" />
    </td>
  </tr>
</table>

### API CI — pull request #66 (new training data)

<table width="100%">
  <tr>
    <th align="center" width="50%">Running</th>
    <th align="center" width="50%">Success</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/github-actions-api-ci-pr-running.png" width="390" alt="API CI running on PR" />
    </td>
    <td align="center">
      <img src="images/github-actions-api-ci-pr-success.png" width="390" alt="API CI success on PR" />
    </td>
  </tr>
  <tr>
    <th align="center">Checks passed</th>
    <th align="center">Merged</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/github-pr-66-checks-passed.png" width="390" alt="PR 66 checks passed" />
    </td>
    <td align="center">
      <img src="images/github-pr-66-merged.png" width="390" alt="PR 66 merged" />
    </td>
  </tr>
</table>

### API CI — push to main

<table width="100%">
  <tr>
    <th align="center" width="50%">Running</th>
    <th align="center" width="50%">Success</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/github-actions-api-ci-main-running.png" width="390" alt="API CI running on main" />
    </td>
    <td align="center">
      <img src="images/github-actions-api-ci-main-success.png" width="390" alt="API CI success on main" />
    </td>
  </tr>
</table>

### Promote images

<table width="100%">
  <tr>
    <th align="center" width="50%">Pair check running</th>
    <th align="center" width="50%">Promoted and Rollouts updated</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/github-actions-promote-running.png" width="390" alt="Promote running" />
    </td>
    <td align="center">
      <img src="images/github-actions-promote-success.png" width="390" alt="Promote success" />
    </td>
  </tr>
</table>

### Streamlit CI — pull request #68

<table width="100%">
  <tr>
    <th align="center" width="33%">Running</th>
    <th align="center" width="33%">Checks passed</th>
    <th align="center" width="33%">Merged</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/github-actions-streamlit-ci-pr-running.png" width="260" alt="Streamlit CI running" />
    </td>
    <td align="center">
      <img src="images/github-pr-68-checks-passed.png" width="260" alt="PR 68 checks passed" />
    </td>
    <td align="center">
      <img src="images/github-pr-68-merged.png" width="260" alt="PR 68 merged" />
    </td>
  </tr>
</table>

### Container registry — Docker Hub

Every image is tagged with its git SHA. `:latest` only moves after the pair check passes.

<table width="100%">
  <tr>
    <th colspan="2" align="center">Docker Hub</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/docker-logo.png" width="520" alt="Docker" />
    </td>
  </tr>
  <tr>
    <th align="center" width="50%"><code>house-price-model</code></th>
    <th align="center" width="50%"><code>streamlit</code></th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/dockerhub-house-price-model.png" width="100%" alt="Docker Hub model repository" />
    </td>
    <td align="center">
      <img src="images/dockerhub-streamlit.png" width="100%" alt="Docker Hub Streamlit repository" />
    </td>
  </tr>
</table>

### Pipeline data — S3

`main` writes the official cleaned dataset to `data/processed/`. Each pull request writes its own copy, plus the trained model, to `pull-requests/<number>/`.

<table width="100%">
  <tr>
    <th colspan="2" align="center">Data bucket</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/s3-data-bucket.png" width="520" alt="S3 data bucket" />
    </td>
  </tr>
  <tr>
    <th align="center" width="50%"><code>data/processed/</code> (main)</th>
    <th align="center" width="50%"><code>pull-requests/66/</code></th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/s3-processed-data.png" width="390" alt="S3 processed data" />
    </td>
    <td align="center">
      <img src="images/s3-pull-request-artifacts.png" width="390" alt="S3 pull request artifacts" />
    </td>
  </tr>
</table>

---

## GitOps & progressive delivery

An Argo CD Application watches the Kubernetes manifests on `main` of the private repository, with automated sync, prune, and self-heal. Terraform installs Argo CD. Workloads are only ever changed through Git.

Both apps run as Argo **Rollouts** with a stable and a canary Service:

```text
new image committed → 1 of 2 pods updated (50%) → canary-only Service
  → AnalysisTemplate: GET /health × 3, 10 s apart (status = healthy, model loaded)
  → pass: promote to 100%      fail or > 3 min: abort, old pods keep serving
```

<table width="100%">
  <tr>
    <th colspan="2" align="center">Login</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/argo-cd-login.png" width="520" alt="Argo CD login" />
    </td>
  </tr>
  <tr>
    <th colspan="2" align="center"><code>house-price</code> — Synced and Healthy (Ingress → Services → Rollout pods)</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/argo-cd-house-price-tree.png" width="100%" alt="Argo CD house-price application" />
    </td>
  </tr>
</table>

---

## Observability

| Signal | Tool | What it shows |
|---|---|---|
| **Metrics** | Prometheus agent → **Amazon Managed Prometheus** → **Grafana** | CPU, memory, network per namespace and pod; model request rate, latency, errors |
| **Alerts** | **Grafana** provisioned rules | Pod readiness, crash loops, 5xx rate, p95 latency |
| **Logs** | Fluent Bit → **CloudWatch** Container Insights · EKS control-plane logging | Pod stdout/stderr, node performance, Kubernetes API and audit logs |

### Metrics — Grafana

<table width="100%">
  <tr>
    <th colspan="2" align="center">Login</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/grafana-login.png" width="520" alt="Grafana login" />
    </td>
  </tr>
  <tr>
    <th align="center" width="50%">Namespace memory — <code>house-price</code></th>
    <th align="center" width="50%">Namespace network — <code>house-price</code></th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/grafana-namespace-memory.png" width="390" alt="Grafana memory" />
    </td>
    <td align="center">
      <img src="images/grafana-namespace-network.png" width="390" alt="Grafana network" />
    </td>
  </tr>
  <tr>
    <th colspan="2" align="center">Amazon Managed Prometheus workspace</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/amp-workspace.png" width="100%" alt="Amazon Managed Prometheus workspace" />
    </td>
  </tr>
</table>

### Alerting — Grafana

Five rules are provisioned by Terraform in the `house-price` folder and evaluated every minute.

| Rule | Fires when |
|---|---|
| Model is down | Fewer than 1 ready model pod for 2 min |
| Streamlit is down | Fewer than 1 ready Streamlit pod for 2 min |
| Model errors | More than 5% of predict requests return 5xx for 5 min |
| Model is slow | Predict p95 latency above 2 s for 5 min |
| App is crash looping | Any `house-price` pod in `CrashLoopBackOff` for 2 min |

The `Streamlit is down` rule, shown through a full cycle from pending to firing to recovered:

<table width="100%">
  <tr>
    <th align="center" width="50%">Pending</th>
    <th align="center" width="50%">Firing</th>
  </tr>
  <tr>
    <td align="center"><img src="images/grafana-alert-pending.png" width="390" alt="Alert pending" /></td>
    <td align="center"><img src="images/grafana-alert-firing.png" width="390" alt="Alert firing" /></td>
  </tr>
  <tr>
    <th align="center">State history</th>
    <th align="center">Recovered — all rules normal</th>
  </tr>
  <tr>
    <td align="center"><img src="images/grafana-alert-state-history.png" width="390" alt="Alert state history" /></td>
    <td align="center"><img src="images/grafana-alert-recovered.png" width="390" alt="Alerts recovered" /></td>
  </tr>
</table>

### Logs — CloudWatch

Three log groups: the `amazon-cloudwatch-observability` add-on writes `application` and `performance`, and EKS control-plane logging writes `cluster`. **Streams** lists the sources in a group. **Events** shows sample entries from one stream.

<table width="100%">
  <tr>
    <th colspan="2" align="center">Log groups</th>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="images/cloudwatch-log-groups.png" width="100%" alt="CloudWatch log groups" />
    </td>
  </tr>
  <tr>
    <th colspan="2" align="center"><code>/aws/containerinsights/my-eks-cluster/application</code></th>
  </tr>
  <tr>
    <th align="center" width="50%">Streams</th>
    <th align="center" width="50%">Events — model pod (<code>/health</code>, <code>/metrics</code>)</th>
  </tr>
  <tr>
    <td align="center"><img src="images/cloudwatch-application-log-streams.png" width="390" alt="Application log streams" /></td>
    <td align="center"><img src="images/cloudwatch-model-log-events.png" width="390" alt="Model log events" /></td>
  </tr>
  <tr>
    <th colspan="2" align="center"><code>/aws/eks/my-eks-cluster/cluster</code> — control plane</th>
  </tr>
  <tr>
    <th align="center" width="50%">Streams</th>
    <th align="center" width="50%">Events — API server audit</th>
  </tr>
  <tr>
    <td align="center"><img src="images/cloudwatch-cluster-log-streams.png" width="390" alt="Cluster log streams" /></td>
    <td align="center"><img src="images/cloudwatch-apiserver-audit-events-1.png" width="390" alt="API server audit events" /></td>
  </tr>
  <tr>
    <th align="center" width="50%"><code>/aws/containerinsights/my-eks-cluster/performance</code> — streams</th>
    <th align="center" width="50%">Events — second API server audit</th>
  </tr>
  <tr>
    <td align="center"><img src="images/cloudwatch-performance-log-streams.png" width="390" alt="Performance log streams" /></td>
    <td align="center"><img src="images/cloudwatch-apiserver-audit-events-2.png" width="390" alt="Second API server audit events" /></td>
  </tr>
</table>

---

## Security & networking

- Worker nodes and RDS sit in private subnets. Public traffic enters only through two ALBs, each with an ACM certificate, a TLS 1.3/1.2 security policy, and HTTP→HTTPS redirect. The app ALB also adds HSTS, `nosniff`, `X-Frame-Options`, and Content-Security-Policy headers and drops invalid header fields.
- The EKS API endpoint is limited to an allow-listed CIDR. Kubernetes secrets are encrypted with a customer-managed KMS key.
- The `house-price` namespace enforces the **restricted** Pod Security Standard. Pods run as non-root with a read-only root filesystem, no privilege escalation, all capabilities dropped, and the `RuntimeDefault` seccomp profile.
- **NetworkPolicies**, enforced by the VPC CNI, allow only ALB → Streamlit, Streamlit → model, Argo Rollouts and Prometheus → pods, and DNS.
- GitHub Actions assumes an IAM role through **OIDC**. MLflow and other add-ons use **EKS Pod Identity** roles. Database and MLflow credentials live in **Secrets Manager**.
- EC2 nodes require IMDSv2, EBS volumes are encrypted, and the S3 buckets block public access and reject non-TLS requests.
- Images are scanned by Trivy for critical CVEs and embedded secrets before push.
- Secrets, tfvars, and Terraform state stay out of Git. State lives in the encrypted S3 backend.

---

## Operations

Bring-up, from a private checkout:

1. Create the Terraform state bucket (bootstrap stack, once)
2. Run the pre-apply checks: `fmt`, `validate`, TFLint, Trivy
3. Apply the platform: VPC, EKS, Karpenter, load balancing and DNS, Argo CD, Argo Rollouts, monitoring, MLflow
4. Set the GitHub Actions variables from the Terraform outputs (role ARN, data bucket, MLflow URI)
5. Run API CI and Streamlit CI so Promote publishes both images and pins their tags
6. Apply the Argo CD Application once; Argo CD syncs the app and Rollouts handle every later release

Tear down in reverse: remove the app first so its load balancer and Karpenter nodes are released, then destroy the platform, then the state bucket.

For local development, the model API and the web app also run together with Docker Compose, with an optional local MLflow server.

---

## Roadmap

- Remove `price_per_sqft` from the training features. It is derived from the target (target leakage), which inflates offline scores, and it is not known at prediction time.
- Align the Streamlit location labels with the training categories so location contributes to every prediction.
- Add unit tests for the pipeline and API, and run them in CI.
- Serve the model straight from the MLflow registry instead of baking it into the image.

---

## Author

**Olivier Sims** — DevOps / Cloud Engineer · [github.com/oliversims](https://github.com/oliversims)

Designed, built, and operated end to end: infrastructure, pipelines, deployment, and monitoring on AWS.
