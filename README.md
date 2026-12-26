# k8s-eks-projects

Hands-on Kubernetes projects on **AWS EKS**. The main one is a **production-grade EKS platform with a full CI/CD pipeline**: [05-production-eks](./05-production-eks).

## 🎯 What this project does

We build a **production-style platform on AWS EKS** and deploy a **3-tier app** on it: nginx frontend, Node.js backend and MySQL. It has **two parts**:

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

📖 **Full guide** (13 steps, every command explained) and **how it works in detail** (why the image is built twice, who approves what, where Argo CD deploys): [05-production-eks/README.md](./05-production-eks/README.md)

## 📈 Progress

| Steps | What | Status |
|---|---|---|
| 01–03 | Terraform infra, secure images, deploy the app with Helm + ALB (done by hand first) | ✅ |
| 04–09 | RBAC, pod hardening, secrets, Kyverno, Istio, high availability | ⏭️ next: 04 |
| 10 | The automatic pipeline (part 2 above) | ⏳ |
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
