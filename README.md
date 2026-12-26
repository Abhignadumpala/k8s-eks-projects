# k8s-eks-projects

Hands-on Kubernetes projects on **AWS EKS**: cluster setup with Terraform, Helm, Argo CD and Kubernetes manifests.

## ⭐ Main project: Production-grade EKS → [05-production-eks](./05-production-eks)

**Definition:** a production-style Kubernetes platform on **AWS EKS** that runs a **3-tier app**, plus a **CI/CD pipeline** that ships every code change safely from a feature branch to production.

| Item | Value |
|---|---|
| App | frontend (**nginx**) → backend (**Node.js** API) → **MySQL** database (a small task app) |
| Cloud | AWS `eu-north-1`, 3 Availability Zones, EKS 1.36 |
| Infra | Terraform |
| CI | GitHub Actions (test, build, Trivy scan, push to ECR, Cosign sign) |
| CD | Argo CD (deploys the Helm chart from Git) + Argo Rollouts (canary) |
| Platform | RBAC, Pod Identity + Secrets Manager, Kyverno, Istio mTLS, HPA + Karpenter, Prometheus + Grafana |
| Guide | 13 steps, each with Understand + Hands-On Lab: [05-production-eks/README.md](./05-production-eks/README.md) |

The whole project is **2 parts**:

### Part A: Build the platform (once)

The "house" where the app lives.

| # | What | Tool |
|---|---|---|
| 1 | Network (VPC), EKS cluster, worker nodes, bastion, ECR (the image store) | Terraform |
| 2 | Install the app on EKS | Helm |
| 3 | Make it secure, highly available and monitored | RBAC, Kyverno, Istio, Karpenter, Prometheus |

```
User → ALB → frontend (nginx) → backend (Node.js) → MySQL (EBS disk)
```

### Part B: Ship a code change (every time code changes)

```
① Developer writes code on a feature branch, opens a PR
        ↓
② PR checks: tests + test build + Trivy scan (test image is thrown away)
        ↓
③ Merge: the CODE goes into main (in GitHub)
        ↓
④ CI builds the REAL image → scan → push to ECR → sign
        ↓
⑤ Staging: automatic, no approval
        ↓
⑥ Prod: after a lead approves the promotion PR, canary release
```

1. **Developer writes code.** Makes their own branch (`feature/v2-title`), pushes it to GitHub, and opens a **PR** = *"please merge my code into main"*.
2. **PR checks.** GitHub Actions runs tests, a **test** Docker build and a Trivy scan. Only a test: the image is never pushed. It answers *"is this code safe to merge?"*
3. **Merge.** Checks passed + reviewer OK → the **code** goes into `main`. `main` is protected: no direct pushes. Merging moves **code**, never images.
4. **Real image (CI).** The merge starts GitHub Actions again: build the image from main's code → scan → **push to ECR** tagged with the commit SHA → sign with Cosign. It logs in to AWS with **OIDC** (no stored keys).
5. **Staging (CD).** The CI bot commits the new tag to `values-staging.yaml`. Argo CD sees it and deploys to **staging**. ❌ No approval.
6. **Prod.** The CI bot opens a **promotion PR** that puts the **same** tag into `values-prod.yaml`. ✋ A **lead approves** it (CODEOWNERS) and merges. Argo CD deploys to **prod** as a canary: a few users first, then everyone.

> **Why build the image twice?** The PR build is only a test (unreviewed code never gets AWS access or reaches ECR). The real image is built once from the merged `main` commit, and that **same** image goes to staging and prod with no rebuild.

### Who approves what

Argo CD **never asks for approval**: it makes the cluster match Git. The human gate is **in GitHub**, before Argo CD sees the change.

```
STAGING:  CI bot ──commit──► values-staging.yaml ──► Argo CD deploys          (no human)
PROD:     CI bot ──PR──► 👀 lead approves + merges ──► values-prod.yaml ──► Argo CD deploys
```

| | Staging | Prod |
|---|---|---|
| Who changes the Git file | CI bot (direct commit) | CI bot (PR) |
| Approval | ❌ none | ✅ lead approves the PR |
| Type | Continuous **Deployment** | Continuous **Delivery** (human approval) |

### Where Argo CD deploys

**One** Argo CD (inside EKS) with **two** Applications, deploying to **one** EKS cluster in **two** namespaces:

```
GitHub: values-staging.yaml           values-prod.yaml
              │ watches                     │ watches
              ▼                             ▼
Argo CD:  app "three-tier-staging"     app "three-tier"
              │                             │  applies YAML to the EKS API server
              ▼                             ▼
EKS:      namespace three-tier-staging   namespace three-tier (real users via ALB)
              └──── worker nodes pull the image from ECR ────┘
```

1. Argo CD renders the Helm chart with the values file (`helm template`) → plain Kubernetes YAML.
2. It sends that YAML to the **EKS API server** (control plane, managed by AWS), in the target namespace.
3. The **scheduler** picks a node; the **kubelet** on that node **pulls the image from ECR** and starts the container.

> Lab: staging and prod are 2 namespaces in 1 cluster (saves cost). Real company: separate clusters, often separate AWS accounts.

### Remember 4 lines

1. **Git** stores code, **ECR** stores images, **EKS** runs them.
2. **GitHub Actions = CI:** test, build, scan, push the image.
3. **Argo CD = CD:** deploys the Helm chart from Git to EKS.
4. Every change: **feature branch → PR → main → staging → prod**.

### 🎤 Interview answer

> "I built a production-style platform on AWS EKS and deployed a 3-tier app on it: nginx frontend, Node.js backend and MySQL. I'll explain it in two parts.
> **The platform:** I created the infrastructure with Terraform: a VPC across 3 AZs, an EKS cluster with private worker nodes, a bastion and ECR. I packaged the app as a Helm chart; traffic flows user → ALB → frontend → backend → MySQL on an EBS volume. To make it production-ready I added RBAC, Secrets Manager with Pod Identity, Kyverno policies, Istio mTLS, HPA and Karpenter autoscaling, and Prometheus and Grafana.
> **The pipeline:** a developer creates a feature branch and raises a PR. PR checks run tests, a test Docker build and a Trivy scan. After approval, the code is merged into main, which triggers CI to build the real image, scan it, push it to ECR with the commit SHA and sign it. CI then commits the new tag to the staging values file, and Argo CD deploys staging automatically. For prod, CI opens a promotion PR; a lead approves it, and Argo CD deploys the same image to production as a canary release.
> So GitHub Actions handles CI, Argo CD handles CD, and every change goes feature branch → PR → main → staging → prod."

### Progress

| Steps | What | Status |
|---|---|---|
| 01–03 | Terraform infra, secure images, deploy the app with Helm + ALB (done by hand first) | ✅ |
| 04–09 | RBAC, pod hardening, secrets, Kyverno, Istio, high availability | ⏭️ next: 04 |
| 10 | The automatic pipeline (Part B) | ⏳ |
| 11–13 | Monitoring, break & fix, clean up | ⏳ |

---

## All folders

| Folder | What's inside | Status |
|---|---|---|
| [01-eks-terraform](./01-eks-terraform) | VPC + EKS cluster + managed node group + bastion host, built with Terraform modules | ✅ |
| [02-helm](./02-helm) | Install Helm on the bastion + Helm basics | ✅ |
| [03-argocd](./03-argocd) | Install Argo CD into EKS with Helm (`values.yaml`, `install.sh`, `uninstall.sh`) | ✅ |
| [04-three-tier-gitops](./04-three-tier-gitops) | End-to-end lab: 3-tier app → GitHub Actions → Docker Hub → Helm + Argo CD on EKS | 🚧 |
| [05-production-eks](./05-production-eks) | ⭐ **Main project:** production-grade EKS platform + 3-tier app + full CI/CD (13 steps) | 🚧 Steps 01–03 ✅ |
| [manifests](./manifests) | Pods, Deployments, Services, Jobs | Coming soon |

## Tools

Terraform · AWS (VPC, EC2, EKS, IAM, ECR, ALB, EBS, Secrets Manager) · kubectl · eksctl · Helm · Argo CD · Argo Rollouts · GitHub Actions · Docker · Trivy · Cosign · Kyverno · Istio · Karpenter · Prometheus · Grafana

## Notes

Step-by-step learning notes: [devops-interview-prep / Kubernetes](https://github.com/Abhignadumpala/devops-interview-prep/tree/main/day-22-kubernetes)
