# k8s-eks-projects

Hands-on Kubernetes projects on **AWS EKS**. The main one is a **production-grade EKS platform with a full CI/CD pipeline**: [05-production-eks](./05-production-eks).

## 🎯 What this project does

We build a **production-style platform on AWS EKS** and deploy a **3-tier app** on it: nginx frontend, Node.js backend and MySQL. It has **two parts**:

**1. The platform**
- Create the infrastructure with **Terraform**: a VPC across 3 AZs, an EKS cluster with private worker nodes, a bastion and ECR.
- Package the app as a **Helm chart**. Traffic flows **user → ALB → frontend → backend → MySQL** on an EBS volume.
- Make it production-ready: **RBAC**, **Secrets Manager with Pod Identity**, **Kyverno** policies, **Istio mTLS**, **HPA and Karpenter** autoscaling, and **Prometheus and Grafana**.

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
