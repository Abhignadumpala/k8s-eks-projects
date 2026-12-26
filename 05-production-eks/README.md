# Production-Grade EKS Project (Beginner Friendly, Step by Step)

Build a **production-style Kubernetes platform on AWS (EKS)** and run a 3-tier app on it: **frontend → backend → MySQL**.
Every step explains **what** you are doing and **why**, with every piece of code explained, so you can follow it even if this is your first EKS project.

## 🎯 What we are going to do in this project

In this project we build a **production-style platform on AWS EKS** and deploy a **3-tier app** on it: nginx frontend, Node.js backend and MySQL. It has **two parts**:

**1. The platform**

**a) Infrastructure with Terraform** (one `terraform apply` creates all of it)

| Piece | What it is | Why |
|---|---|---|
| **VPC across 3 AZs** | Our own network in AWS: 3 **public** subnets + 3 **private** subnets, one NAT gateway | If one AZ (data centre) goes down, the app keeps running in the other two |
| **EKS cluster** | Kubernetes managed by AWS. AWS runs the **control plane** (API server, etcd, scheduler) | We don't have to install or patch the Kubernetes masters |
| **Worker nodes** (EC2, **private** subnets) | The servers where our **pods** actually run. No public IP, so nobody on the internet can reach them | Security: only the ALB lets traffic in |
| **ECR** | Private image registry (`prod-frontend`, `prod-backend`), immutable tags, scan on push | Nodes pull our app images from here |
| **Bastion host** (EC2, **public** subnet) | Our "admin workstation" inside the VPC | We SSH into it and run every `kubectl` / `helm` command from here |

**b) 2 node groups: system nodes and app nodes**

```
┌─────────────── EKS cluster (private subnets, 3 AZs) ───────────────┐
│  System node group (2 nodes)           App node group (2 nodes)    │
│  label role=system                     label role=app + 🚫 TAINT   │
│  ────────────────────                  ──────────────────────────  │
│  CoreDNS, LB Controller,               frontend (nginx)            │
│  Argo CD, Kyverno, Istio,              backend (Node.js)           │
│  Prometheus, Karpenter ...             MySQL                       │
│  = cluster TOOLS                       = only OUR APP              │
└────────────────────────────────────────────────────────────────────┘
```

- **System node group:** runs the **platform tools** that keep the cluster working.
- **App node group:** has a **taint** (`workload=app:NoSchedule`) = a "🚫 do not enter" sign. A pod can only run there if it has the matching **toleration** (the "pass").
- Our app pods have the **toleration** (the pass) **and** a **nodeSelector `role: app`** (go **there**). So app pods land **only** on app nodes, and tools **can't** land there.
- **Why:** a busy app can't starve the cluster tools of CPU/memory, and a broken tool can't hurt the app. Each side can be sized and scaled on its own.

> Small detail: helpers that must run on **every** node (networking `aws-node`, `kube-proxy`, the EBS CSI node driver) are DaemonSets that tolerate the taint, so they run on app nodes too.

**c) Bastion host: how we reach the cluster**

```
💻 Laptop ──ssh (.pem key)──► 🖥️ Bastion (public subnet) ──kubectl / helm──► EKS API server ──► pods on private nodes
```

- The **worker nodes are private**: you can't SSH to them or open them from the internet.
- So we **SSH into the bastion**, which sits in the same VPC. At first boot it installs **AWS CLI, kubectl, eksctl and helm** and sets up the kubeconfig.
- Its **IAM role** is given admin access to the cluster (EKS **access entry**), so `kubectl` works there with **no keys** stored on it.
- 👉 **Every cluster command** (`kubectl`, `helm`, `kubectl argo rollouts`) runs **on the bastion**. The laptop is only for `terraform`, `aws`, `docker`, `trivy`, `cosign` and `git`.

> In this lab the EKS **API endpoint** is reachable from the internet (an IAM login is still required) to keep it simple. In a strict production setup the API endpoint is **private**, and then the bastion (or a VPN) is the **only** way in.

**d) Package and deploy the app**

- The app is packaged as a **Helm chart** (all its Kubernetes YAML in one package).
- Traffic: **user → ALB → frontend → backend → MySQL**. The ALB is created by the AWS Load Balancer Controller from the Ingress. MySQL keeps its data on an **EBS volume**, so a pod restart loses nothing.

**e) Make it production-ready**

| Add-on | In one line |
|---|---|
| **RBAC** | Each person/app gets only the permissions it needs |
| **Secrets Manager + Pod Identity** | The DB password comes from AWS Secrets Manager; pods get AWS access with no keys |
| **Kyverno** | Blocks unsafe pods: unsigned images, `:latest`, no resource limits |
| **Istio mTLS** | Encrypted pod-to-pod traffic; only frontend → backend → MySQL allowed |
| **HPA + Karpenter** | More pods when busy (HPA), more nodes when pods don't fit (Karpenter) |
| **Prometheus + Grafana** | Metrics, dashboards and alerts |

**2. The pipeline**
- A developer creates a **feature branch** and raises a **PR**.
- **PR checks** run tests, a test Docker build and a Trivy scan.
- After approval, the code is **merged into main**, which triggers CI to build the **real image**, scan it, **push it to ECR** with the commit SHA and **sign** it.
- CI commits the new tag to the **staging** values file, and **Argo CD deploys staging automatically**.
- For **prod**, CI opens a **promotion PR**. A lead approves it, and Argo CD deploys the **same image** to production as a **canary release**.

```
feature branch → PR (checks) → main → CI: build → scan → ECR → sign
             → Argo CD → staging (auto) → promotion PR + lead approval → Argo CD → prod (canary)
```

> **In short:** GitHub Actions handles **CI**, Argo CD handles **CD**, and every change goes **feature branch → PR → main → staging → prod**.

<details>
<summary>🎤 The same thing as an interview answer (click to open)</summary>

> "I built a production-style platform on AWS EKS and deployed a 3-tier app on it: nginx frontend, Node.js backend and MySQL. I'll explain it in two parts. **The platform:** I created the infrastructure with Terraform: a VPC across 3 AZs, an EKS cluster with private worker nodes, a bastion and ECR. I packaged the app as a Helm chart; traffic flows user → ALB → frontend → backend → MySQL on an EBS volume. To make it production-ready I added RBAC, Secrets Manager with Pod Identity, Kyverno policies, Istio mTLS, HPA and Karpenter autoscaling, and Prometheus and Grafana. **The pipeline:** a developer creates a feature branch and raises a PR. PR checks run tests, a test Docker build and a Trivy scan. After approval, the code is merged into main, which triggers CI to build the real image, scan it, push it to ECR with the commit SHA and sign it. CI then commits the new tag to the staging values file, and Argo CD deploys staging automatically. For prod, CI opens a promotion PR; a lead approves it, and Argo CD deploys the same image to production as a canary release. So GitHub Actions handles CI, Argo CD handles CD, and every change goes feature branch → PR → main → staging → prod."

</details>

## 🧭 How it works (in detail)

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

## About this project

| Item | Value |
|---|---|
| Goal | Build a **production-grade** EKS platform and app: secure, highly available, autoscaled, monitored, deployed with GitOps |
| App | frontend (nginx) → backend (Node.js API) → MySQL database |
| Cloud | AWS, region `eu-north-1` (Stockholm), spread across 3 Availability Zones |
| Kubernetes | Amazon EKS, version **1.36** |
| Tools | Terraform, Helm, Trivy, Cosign, Kyverno, Istio (ambient), External Secrets, Karpenter, Argo CD, Argo Rollouts, GitHub Actions, Prometheus, Grafana |
| Level | Beginner → intermediate. You should know basic Linux commands and what a container is |
| Cost | About **$0.63 per hour** while the cluster runs (+ a little for the ALB and Spot tests). **Destroy it every time you stop** |

## The roadmap (13 steps)

| # | Step | What you do | Topic you learn |
|---|---|---|---|
| 01 | **[Infrastructure](./step-01-infrastructure/README.md)** | Network, EKS cluster, 2 node groups, bastion, ECR, all with Terraform | VPC, EKS, node groups, taints, IMDS, add-ons |
| 02 | **[Secure images](./step-02-secure-images/README.md)** · [🛠️ Troubleshooting](./step-02-secure-images/TROUBLESHOOTING.md) | Build, scan, push and sign the app images | Supply chain security: Trivy, ECR, Cosign |
| 03 | **[Deploy the app](./step-03-deploy-app/README.md)** | Install the app with Helm, a load balancer and a database disk | Helm, AWS Load Balancer Controller, ALB, EBS |
| 04 | **[RBAC + ServiceAccounts](./step-04-rbac/README.md)** | Give people and apps only the permissions they need | RBAC, access entries, ServiceAccounts |
| 05 | **[Pod hardening](./step-05-pod-hardening/README.md)** | Prove containers run non-root, read-only, with no extra powers | securityContext, Pod Security Standards |
| 06 | **[Pod Identity + secrets](./step-06-pod-identity-secrets/README.md)** | DB passwords from AWS Secrets Manager, no keys anywhere; prove least privilege with an S3-reader Pod | EKS Pod Identity (Terraform + CLI), IRSA, External Secrets |
| 07 | **[Policy guardrails](./step-07-kyverno/README.md)** | Block untrusted registries, `:latest`, missing limits, AWS keys, unsigned images; roll out a policy safely (Audit → Deny) | Kyverno (CEL policies), PolicyReports |
| 08 | **[Service mesh](./step-08-istio-mtls/README.md)** | Encrypt traffic and allow only frontend → backend → db | Istio ambient, mTLS, AuthorizationPolicy |
| 09 | **[High availability](./step-09-high-availability/README.md)** | Survive Pod/node failures, scale Pods and nodes automatically | Probes, spread, PDB, HPA, Karpenter, Spot |
| 10 | **[GitOps + canary](./step-10-gitops-canary/README.md)** | Feature branch → PR checks → merge → CI builds and signs once → staging → promotion PR → prod canary | Branching strategy, protected main, CODEOWNERS, GitHub Actions OIDC, Argo CD, Argo Rollouts |
| 11 | **[Observability](./step-11-observability/README.md)** | Metrics, dashboards and alerts that really fire | Prometheus, Grafana, Alertmanager |
| 12 | **[Break & fix](./step-12-break-and-fix/README.md)** | Break the app 5 ways and debug it like on-call | Troubleshooting method |
| 13 | **[Clean up](./step-13-cleanup/README.md)** | Delete everything in the right order | Cost control |

> Each step has its **own folder** with a full guide: **Part 1 Understand** (concepts + every file explained) and **Part 2 🛠️ Hands-On Lab** (task by task, with a ✅ check after each).

## Folder layout

```
05-production-eks/
├── README.md                      ← you are here (project overview)
├── terraform/                     ← all AWS infrastructure (Terraform)
│   ├── *.tf (Step 01)             network, EKS, node groups, bastion, ECR
│   ├── platform_*.tf, karpenter.tf, github_oidc.tf, iam/
│   │                              ← IAM roles etc. for Steps 03–10, turned on by switches in terraform.tfvars
│   └── terraform.tfvars           ← the only Terraform file you edit
├── app/                           ← the 3-tier app source (frontend, backend, docker-compose)
├── helm/three-tier/               ← the production Helm chart for the app
├── gitops/
│   ├── values-staging.yaml        ← staging settings (CI writes the new image tag after every merge)
│   └── values-prod.yaml           ← production settings (changed only by an approved promotion PR)
├── platform/
│   ├── values/                    ← Helm values for every platform tool
│   ├── policies/                  ← Kyverno policies
│   ├── karpenter/                 ← NodePool + test workload
│   ├── argocd/                    ← the Argo CD Applications (prod + staging)
│   ├── k8s/                       ← namespace, RBAC, secret store, alerts, test Pods
│   └── rebuild.sh                 ← reinstall everything after a destroy
└── step-01-... step-13-.../README.md   ← the guides
```

The 2 workflows are at the repo root: `.github/workflows/prod-eks-pr-checks.yml` (PR checks) and `.github/workflows/prod-eks-ci.yml` (build, staging, prod PR). You write both in Step 10. `.github/CODEOWNERS` makes prod changes need approval.

## Where each command runs

```
💻 Your laptop
   │  terraform, aws cli, git, docker, trivy, cosign
   │
   │  ssh (with your .pem key)
   ▼
🖥️ Bastion (EC2 created by Terraform, in a public subnet)
   │  kubectl, helm (cluster-admin through its IAM role)
   ▼
☸️ EKS cluster (private worker nodes)
```

| Where | What runs there |
|---|---|
| 💻 Laptop | `terraform`, `aws`, `git`, `docker`, `trivy`, `cosign`, VS Code |
| 🖥️ Bastion | `kubectl`, `helm`, `kubectl argo rollouts` |
| 🌐 GitHub | Actions (CI), repo secrets |

## Your cost plan

| Running | Approx. per hour |
|---|---|
| Steps 01–08 (cluster, 5 EC2, NAT) | ~$0.63 |
| + ALB (from Step 03) | +$0.025 |
| + Spot nodes during Step 09 tests | +$0.02–0.05 each, minutes only |

**Rule:** work in one sitting, then **destroy**. Leaving it on overnight costs ~$15.

## Coming back after a destroy

Your `terraform.tfvars` keeps the switches you turned on, so the next `terraform apply` recreates **all** AWS parts at once. Then:

| # | Where | Do |
|---|---|---|
| 1 | 💻 | `cd ~/k8s-eks-projects/05-production-eks/terraform && terraform apply` (~20 min) |
| 2 | 💻 | Images are gone (ECR was deleted). Finished Step 10? GitHub → **Actions → prod-eks CI → Run workflow**, then approve and merge the promotion PR it opens. Otherwise repeat [Step 02](./step-02-secure-images/README.md) Tasks 4–8 (5 min) |
| 3 | 🖥️ | ssh to the bastion, then: `git clone https://github.com/Abhignadumpala/k8s-eks-projects.git ~/k8s-eks-projects` and the 2 `~/.bashrc` lines from [Step 03 Task 2](./step-03-deploy-app/README.md#task-2--get-the-code-on-the-bastion) |
| 4 | 🖥️ | `bash ~/k8s-eks-projects/05-production-eks/platform/rebuild.sh <last step you finished>` (e.g. `9`) |
| 5 | 🖥️ | `kubectl get pods -A` → all Running. Continue with your next step |

> The database starts empty each time (new disk, and from Step 06 new random passwords). That's expected for a lab.

## Results to record for your resume

As you go, write down **your real numbers**:

| Step | Record |
|---|---|
| 01 | Resources created (`Plan: 82 to add`), time to create the cluster |
| 02 | Trivy findings before/after a base image update; image sizes |
| 07 | Which bad deployments the policies blocked |
| 09 | HPA: from 2 to **N** Pods under load; Karpenter: seconds from Pending to a Spot node running; app stayed `200` during a node drain |
| 10 | Pipeline duration; push → live in **N** minutes; canary promote/rollback |
| 11 | Alert fired after **N** minutes of the DB outage |

---

## Start here

👉 **[Step 01 — Infrastructure](./step-01-infrastructure/README.md)**
