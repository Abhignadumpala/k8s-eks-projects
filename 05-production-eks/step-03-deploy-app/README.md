# Step 03 — Deploy the App: Helm, EBS Storage and an ALB

[⬅ Back to the project overview](../README.md) · [⬅ Step 02](../step-02-secure-images/README.md) · [Step 04 ➡](../step-04-rbac/README.md)

## What you will build in this step

The 3-tier app running on the **app nodes**, with its database on an **encrypted EBS disk**, reachable from the internet through an **Application Load Balancer (ALB)**.

```
Browser
   │ http://<alb-dns-name>
   ▼
ALB (public subnets)   ◄── created by the AWS Load Balancer Controller (system nodes)
   │ target-type ip: straight to the Pod IPs
   ▼
┌──────────────── namespace three-tier · app nodes ────────────────┐
│ frontend ×2 (nginx)  ──/api──►  backend ×2 (Node.js)  ──►  mysql-0 │
│                                                             │     │
│                                         PVC data-mysql-0 ──► EBS gp3 (encrypted)
└───────────────────────────────────────────────────────────────────┘
```

| Item | Value |
|---|---|
| Needs | Step 01 cluster running, Step 02 images in ECR |
| Runs on | 💻 Laptop (Terraform) + 🖥️ Bastion (kubectl, helm) |
| New AWS resources | IAM role + policy for the Load Balancer Controller (Pod Identity), 1 ALB, 1 EBS volume |
| Extra cost | ALB ~$0.025/hr, EBS 5 GB ~$0.40/month |
| Time | ~45 min |

---

# Part 1 — Understand (read first)

## 1.1 Concepts

### What is Helm?

**Definition:** **Helm** is the **package manager for Kubernetes**. Like `apt` or `yum` for Linux, but it installs whole apps into a cluster.

- Our app needs **12 template files** (Deployments, Services, Ingress, StatefulSet…).
- Without Helm you `kubectl apply` each file and edit values by hand in many places.
- With Helm you install **all of them with one command**, and change settings in **one file** (`values.yaml`).

**Analogy 🍰:** the **chart** is a cake recipe with blanks ("___ eggs"), the **values** are the amounts you choose, and the **release** is the cake you baked.

```
helm/three-tier/  (chart)        values.yaml            helm install
┌──────────────────────┐        ┌────────────────┐     ┌──────────────────────┐
│ templates/*.yaml     │   +    │ replicas: 2    │ ──► │ release "three-tier" │
│ replicas: {{ ___ }}  │        │ image: v1      │     │ running in the cluster│
└──────────────────────┘        └────────────────┘     └──────────────────────┘
   recipe with blanks             your amounts            the baked cake 🎂
```

| Word | Meaning | Example |
|---|---|---|
| **Chart** | The package (templates + default values) | `helm/three-tier` |
| **Values** | Settings that fill the templates | `backend.replicas: 2` |
| **Release** | One installed copy of a chart | `three-tier` in namespace `three-tier` |
| **`helm upgrade --reuse-values --set x=y`** | Change one setting, keep the others | Turn on a feature in a later step |

| | Plain `kubectl apply` | **Helm** |
|---|---|---|
| Install 12 files | Apply each one (or a folder) | 1 command ✅ |
| Change replicas / image | Edit YAML in many places ❌ | One value ✅ |
| Undo a bad change | Find old files by hand ❌ | `helm rollback` ✅ |
| Same app for dev + prod | Copy all files ❌ | Same chart, different values ✅ |

> **Interview one-liner:** "Helm packages Kubernetes YAML into a chart with templates and values, so we install, upgrade and roll back the whole app with one command."

### Helm vs Ansible

**Definition:** both install software, but in different places. **Ansible** sets up **servers** over SSH. **Helm** installs **apps into a Kubernetes cluster** through the API server.

- Ansible: `dnf install nginx` → nginx runs on **that server**.
- Helm: `helm install kyverno` → Kyverno pods run **in the cluster**.
- Helm is to Kubernetes what `dnf`/`apt` is to a Linux server.

**Analogy 🏠:** Ansible is the electrician who goes into each house and wires it. Helm is the moving company that drops ready-made furniture into a building that's already wired (Kubernetes).

```
ANSIBLE (servers)                         HELM (Kubernetes)
───────────────────                       ─────────────────────
💻 laptop                                  🖥️ bastion
  │ SSH                                     │ HTTPS (API)
  ▼                                         ▼
EC2 frontend  → install nginx             EKS API server
EC2 catalogue → install node                │ creates
EC2 mongodb   → install mongo               ▼
(you configure each machine)              Pods on nodes (the containers bring their own setup)
```

| | **Ansible** | **Helm** |
|---|---|---|
| Installs software **on** | A server (VM, EC2) | A Kubernetes cluster |
| Talks to | Each server over **SSH** | The **Kubernetes API server** |
| One "package" | A Linux package (`dnf install nginx`) | A **chart** (`helm install argo-cd`) |
| Comes from | A dnf/apt repo | A Helm chart repo (`helm repo add`) |
| Settings | Variables in the playbook | `values.yaml` / `--set` |
| Upgrade / remove | Re-run the playbook / `dnf remove` | `helm upgrade` / `helm uninstall` |
| My example | **RoboShop Ansible**: 10 playbooks configured 11 EC2 servers | **This project**: one `helm install` deploys frontend + backend + MySQL |

> **Interview one-liner:** "Ansible configures servers over SSH. Helm packages and deploys apps into Kubernetes through the API. Helm is to Kubernetes what dnf/apt is to a Linux server."

#### Why this project doesn't need Ansible

In RoboShop I installed software **on each server**. In Kubernetes, that work is done in other places:

| Job | RoboShop (Ansible) | This project (no Ansible) |
|---|---|---|
| Install the app software | Ansible `dnf install` on each EC2 | It's **inside the Docker image** (Dockerfile, Step 02) |
| Configure the app | Ansible templates config files | **Helm values** → ConfigMaps / env / Secrets |
| Set up the worker machines | Ansible | **EKS node groups** (AWS AMI + launch template, Step 01) |
| Set up the bastion | n/a | Terraform **user_data** script at boot |
| Create the infra | Terraform | Terraform |

➡️ Containers are **immutable**: you never log in and change them. You build a new image instead, so there's no server to configure.

> **When teams still use Ansible with Kubernetes:** VMs outside the cluster (Jenkins, a bastion, an on-prem DB), and self-managed clusters (kubeadm, Kubespray, which is built on Ansible).

### Who sets what: Dockerfile vs Helm vs Kubernetes

**Definition:** Helm doesn't go **inside** containers. The **Dockerfile** decides what's inside the image, **Helm** decides how Kubernetes runs it, and **Kubernetes** starts the pods.

- **Change a setting** (replicas, env var, RAM) → edit `values.yaml` → `helm upgrade` → Kubernetes **replaces** the pods.
- **Change the code** → edit `server.js` → **build a new image** (v2) → update the tag in values.
- Packages **inside** a container (node, nginx, busybox, openssl) come from the **Dockerfile** (`apk`, `npm`), not from Helm. That's why Trivy scans the image.

```
1. Dockerfile  → IMAGE        "what's INSIDE"    node, server.js, nginx (built once)
2. Helm values → K8s YAML     "how to RUN it"    image tag, replicas, env, ports, disk
3. Kubernetes  → PODS         "makes it happen"  pulls the image, starts it, restarts on crash
```

| Layer | Tool | Decides | Example in this project |
|---|---|---|---|
| Inside the container | **Dockerfile** | Software + code | Node.js + `server.js`, runs as a non-root user |
| How it runs | **Helm** | Image tag, replicas, env, CPU/RAM, probes, Service, Ingress, PVC | `backend.image.tag: v1`, `DB_HOST=mysql` |
| Running it | **Kubernetes** | Which node, pull, start, restart | Pod `backend-xxxx` on an app node |

| | Ansible (RoboShop) | Helm (this project) |
|---|---|---|
| Changes things… | **Inside** a running server | **Nothing inside.** It replaces pods |
| Config lives | On the server's disk | In Kubernetes objects (Deployment, ConfigMap, Secret) |
| Mindset | Fix the pet 🐶 | Replace the cattle 🐄 |

> **Interview one-liner:** "The Dockerfile defines what's inside the container. Helm defines how Kubernetes runs it. Kubernetes creates the pods. I never configure a running container; I change values or build a new image."

### Terraform builds the node groups, Helm fills them

**Definition:** **Terraform** creates the machines (Step 01). **Helm** installs the software as pods (Step 03+). The **Kubernetes scheduler** decides which node group each pod lands on, using the **taint** and **nodeSelector**.

- Helm installs the cluster tools: LB Controller (03), External Secrets (06), Kyverno (07), Istio (08), Argo CD (10), Prometheus + Grafana (11).
- Helm also installs **my app** (`helm/three-tier`).
- Helm never picks a node. The pod's toleration and nodeSelector decide it.

**Analogy 🏢:** Terraform constructs 2 floors (an office floor 🟦 and a shop floor 🟩). Helm delivers the desks and shelves. Kubernetes is the receptionist with the floor plan, sending each item to the right floor.

```
TERRAFORM (Step 01)                  HELM (Step 03+)                  KUBERNETES scheduler
───────────────────                  ───────────────                  ────────────────────
creates the MACHINES                 installs SOFTWARE (pods)         decides WHERE it runs
🟦 System node group (role=system)   helm install kyverno, argo-cd…   → tools on 🟦 system nodes
🟩 App node group (role=app + 🚫)    helm install three-tier          → app pods on 🟩 app nodes
```

| Pod | Toleration for the taint? | nodeSelector | Lands on |
|---|---|---|---|
| **Tools** (LB Controller, Kyverno, Argo CD, Prometheus…) | ❌ No | none (in this project) | 🟦 **System only**: the taint keeps them off app nodes. Real prod often adds `nodeSelector: role=system` too |
| **My app** (frontend, backend, mysql) | ✅ `workload=app` | `role=app` | 🟩 **App only** |
| **DaemonSets** (vpc-cni, kube-proxy, ebs-csi-node…) | ✅ Tolerate everything | none | 🟦 + 🟩 **every node** |

➡️ The **taint** pushes tools away from app nodes, and the **nodeSelector** pulls app pods onto app nodes.

> **Interview one-liner:** "Terraform creates the infrastructure, including a system node group and a tainted app node group. Helm installs the cluster tools and my app as pods. Kubernetes schedules them: tools go to system nodes because they don't tolerate the app taint, and app pods go to app nodes with a toleration and a nodeSelector."

### The AWS Load Balancer Controller

**Definition:** the **AWS Load Balancer Controller** is a program running inside the cluster. When you create an **Ingress**, it creates a real **ALB** (Application Load Balancer) in AWS for you.

**Why we need it:**
- An **Ingress** is only a **rule written on paper**: *"send website traffic to the frontend"*.
- Kubernetes itself **can't build** a load balancer in AWS.
- The **controller reads the rule** and **builds the ALB** in AWS.

**Analogy 🏠:** the Ingress is the **house plan**, the controller is the **builder**, and the ALB is the **real house**. A plan with no builder stays on paper.

| Thing | Who | Job |
|---|---|---|
| **Ingress** | You (YAML) | Says *what* you want: "traffic for `/` → frontend" |
| **LB Controller** | Pod in the cluster | Sees the Ingress, calls AWS |
| **ALB** | AWS | The real load balancer users hit from the internet |

```
You write Ingress ──► Controller sees it ──► asks AWS ──► ALB is created 🌐
                      (needs AWS permission → Pod Identity role from Terraform)
```

> **Interview one-liner:** "An Ingress is just a rule; the AWS Load Balancer Controller watches Ingresses and creates the ALB in AWS."

#### Two halves: Terraform gives the permission, Helm installs the program

The controller needs **2 things**, made by **2 different tools**:

| Half | What | Where it lives | Made by | When |
|---|---|---|---|---|
| 🔑 **Permission** | IAM policy + IAM role + attachment + **Pod Identity association** (4 resources) | AWS (IAM, EKS) | **Terraform** | Step 01 apply / Task 1 (`enable_lb_controller = true`) |
| 🤖 **Program** | Controller Pods, ServiceAccount, RBAC, webhooks, IngressClass `alb`… | Inside the cluster (`kube-system`) | **Helm** | Task 3 |

**Analogy 👷:** Terraform makes the new worker's **ID badge and door access**; Helm **hires the worker** who sits at the desk and does the job. A badge with no worker does nothing; a worker with no badge can't open any door.

```
Helm: controller Pod ──uses──► ServiceAccount "aws-load-balancer-controller"
                                      │  (name must match)
            Terraform: Pod Identity association
                                      ▼
            Terraform: IAM role + policy ──► allowed to create ALBs in AWS
```

> **Interview one-liner:** "Terraform creates the controller's IAM role and Pod Identity link; Helm installs the controller itself, whose ServiceAccount name must match the association."

#### Our ALB settings

| Setting | Our value | Why |
|---|---|---|
| `scheme: internet-facing` | Public ALB | Users on the internet reach the app. It lands in the **public** subnets (tag `kubernetes.io/role/elb`, Step 01) |
| `target-type: ip` | Pod IPs | The ALB talks straight to the Pods (no extra node hop) |
| `healthcheck-path: /healthz` | nginx answers `ok` | The ALB sends traffic only to healthy Pods |

**`target-type: ip` vs `instance`:**

```
instance:  ALB ──► node:30080 (NodePort) ──► kube-proxy ──► Pod     (2 hops)
ip:        ALB ─────────────────────────────────────────► Pod IP    (1 hop) ✅
```

#### Why the controller needs `--set vpcId`

**IMDS (Instance Metadata Service)** = a small web address on every EC2 server (`169.254.169.254`) that answers "which VPC am I in? what are my AWS keys?".

- Normally the controller **asks IMDS** "which VPC am I in?".
- In Step 01 we **blocked Pods from IMDS** (hop limit 1), so a hacked Pod can't steal the node's AWS keys.
- So the controller can't ask anymore → we **tell it the VPC ID** directly with `--set vpcId`.

**Analogy 🏨:** IMDS is the hotel front desk. We locked the desk so guests (Pods) can't grab the master key, so we hand the controller its room number ourselves.

| | IMDS open to Pods | **IMDS blocked (our setup)** |
|---|---|---|
| Controller finds VPC | Asks IMDS by itself | We pass `--set vpcId` |
| Hacked Pod steals node's AWS keys | Possible ❌ | Blocked ✅ |

> **Interview one-liner:** "We block Pods from IMDS so they can't steal the node's IAM credentials; the LB Controller then needs the VPC ID passed in, which is normal in hardened clusters."

### Storage: StorageClass → PVC → PV → EBS

**Definition:** a Pod's own files are **deleted when the Pod dies**. MySQL needs a disk that **survives restarts**. Kubernetes gets one from AWS (an **EBS volume**) through 3 objects.

- **StorageClass** = the menu: "what kind of disk can I order?" (gp3, encrypted).
- **PVC (PersistentVolumeClaim)** = the order: "I need **5 GiB** of gp3".
- **PV (PersistentVolume)** = the real disk you got. The **EBS CSI driver** (add-on from Step 01) creates it in AWS.

**Analogy 🍕:** StorageClass = the **menu**, PVC = your **order**, PV = the **pizza that arrives**, EBS CSI driver = the **kitchen**.

```
StatefulSet volumeClaimTemplate ──► PVC data-mysql-0 (I need 5 GiB, class gp3)
                                          │ EBS CSI driver (add-on from Step 01)
                                          ▼
                                   PV + EBS gp3 volume, encrypted, in the SAME AZ as mysql-0
```

| Object | Meaning |
|---|---|
| **StorageClass `gp3`** | The "type of disk" menu: EBS gp3, encrypted, created in the Pod's AZ (`WaitForFirstConsumer`) |
| **PVC** | A request: "I need 5 GiB of gp3" |
| **PV** | The real disk Kubernetes got for that request |

| | No PVC (Pod's own disk) | **PVC + EBS** |
|---|---|---|
| Pod restarts | Data **lost** ❌ | Data **kept** ✅ |
| Where data lives | Inside the container | Separate EBS disk in AWS |

**Why the chart creates `gp3`:** a new EKS cluster has **no default StorageClass** (no "default disk type"). Without one, a PVC asking for a disk just waits in `Pending` and MySQL never starts. So our Helm chart creates the `gp3` StorageClass itself.

> **Interview one-liner:** "A PVC asks for storage, the StorageClass says what kind, and the EBS CSI driver creates the real EBS volume as a PV, so the database keeps its data when the Pod restarts."

#### ⚠️ An EBS disk is stuck in one AZ

**AZ (Availability Zone)** = one separate AWS data center in the region. Our cluster uses 3: `eu-north-1a`, `1b`, `1c`.

- An **EBS volume** is like a **hard disk plugged into one building**. It can only connect to a server (node) in **that same AZ**.
- So if the `mysql-0` Pod moves (node dies, upgrade), it can only restart on a node **in the same AZ as its disk**.
- If that whole AZ goes down, **MySQL is down** until the AZ comes back, even though the other 2 AZs are fine.

```
eu-north-1a            eu-north-1b            eu-north-1c
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│ mysql-0     │       │ node ✅      │       │ node ✅      │
│ EBS disk 💾 │  ✗──► │ can't use   │       │ can't use   │
│ (stuck here)│       │ the disk    │       │ the disk    │
└─────────────┘       └─────────────┘       └─────────────┘
   AZ down = DB down
```

**What production does instead: Amazon RDS Multi-AZ**

| | MySQL in a Pod + EBS (this lab) | **RDS Multi-AZ** (production) |
|---|---|---|
| Copies of the data | 1 disk, 1 AZ | Primary in one AZ + **standby copy in another AZ** |
| AZ goes down | DB down ❌ | AWS **switches to the standby automatically** (about 1–2 min) ✅ |
| Backups, patching | You do it | AWS does it |
| Why we use it here | Learn StatefulSet, PVC, EBS | — |

> **Interview one-liner:** "An EBS volume lives in one AZ, so a database Pod using it can't fail over to another AZ. In production we use RDS Multi-AZ, which keeps a standby copy in a second AZ and fails over automatically."

### The DB password in this step

**Definition:** a **Kubernetes Secret** is an object that holds passwords or keys, so they are **not written inside** the app's YAML or image.

- The app needs a Secret called **`mysql-secret`** (MySQL root + app passwords).
- In this step **you create it by hand** with random passwords, **straight into the cluster**.
- It's **never saved to a file or Git**, so nobody can find it in the repo.

**Analogy 🔑:** the Secret is a **locked key box** on the wall. The app takes the key from the box; the key is never printed on the door.

```
openssl rand ──► kubectl create secret mysql-secret ──► mysql + backend Pods read it
 (random pw)       (only inside the cluster)              (as env variables)
```

| | Step 03 (now) | **Step 06** (production way) |
|---|---|---|
| Where the password lives | Only in the cluster | **AWS Secrets Manager** |
| Who creates it | You, by hand | External Secrets syncs it automatically |
| Rotate / audit | Hard ❌ | Easy, logged in AWS ✅ |

> **Interview one-liner:** "Passwords go in a Kubernetes Secret, never in Git; in production we sync them from AWS Secrets Manager."

## 1.2 The code, file by file

### `terraform/platform_iam.tf` (the Load Balancer Controller part)

```hcl
resource "aws_iam_policy" "lb_controller" {
  count  = var.enable_lb_controller ? 1 : 0
  name   = "${var.cluster_name}-aws-load-balancer-controller"
  policy = file("${path.module}/iam/aws-load-balancer-controller-policy.json")
}

resource "aws_iam_role" "lb_controller" {
  count              = var.enable_lb_controller ? 1 : 0
  name               = "${var.cluster_name}-aws-load-balancer-controller"
  assume_role_policy = data.aws_iam_policy_document.pod_identity_trust.json
}

resource "aws_iam_role_policy_attachment" "lb_controller" {
  count      = var.enable_lb_controller ? 1 : 0
  role       = aws_iam_role.lb_controller[0].name
  policy_arn = aws_iam_policy.lb_controller[0].arn
}

resource "aws_eks_pod_identity_association" "lb_controller" {
  count           = var.enable_lb_controller ? 1 : 0
  cluster_name    = module.eks.cluster_name
  namespace       = "kube-system"
  service_account = "aws-load-balancer-controller"
  role_arn        = aws_iam_role.lb_controller[0].arn
}
```

| Line | Explained |
|---|---|
| `count = var.enable_lb_controller ? 1 : 0` | An **on/off switch**: 0 copies when false (Step 01), 1 copy when true |
| `file(".../iam/aws-load-balancer-controller-policy.json")` | The **official** policy for controller v3.6.3, saved in the repo so it always matches the version we install |
| `assume_role_policy = ...pod_identity_trust` | Trust: *"the EKS Pod Identity service (`pods.eks.amazonaws.com`) may give this role to a Pod"* |
| `aws_iam_role_policy_attachment` | Puts the policy **on** the role (a role with no policy can do nothing) |
| `aws_eks_pod_identity_association` | The link: Pods using ServiceAccount `kube-system/aws-load-balancer-controller` get this role |
| `[0]` | Because of `count`, the resource is a list; `[0]` is the first (only) copy |

#### In simple words: who gets what

**Definition:** we create a **policy** (*what* is allowed), put it on a **role** (*who holds* the permissions), and link the role to the **controller's ServiceAccount** (*which Pods* get it).

```
Policy (what)  ──attachment──►  Role (holder)  ──association──►  ServiceAccount kube-system/aws-load-balancer-controller
"manage ALBs"                   trusted only by                       │
~80 AWS actions                 EKS Pod Identity                      ▼
                                                          the 2 controller Pods (Helm, Task 3)
```

| Piece | Attached to | Job |
|---|---|---|
| **Policy** | → the role | *What*: ~80 actions, mostly load balancer (ALB, listeners, target groups) + EC2 (security groups, read subnets/VPC) |
| **Role** | ← the policy | *Holds* the permissions; only EKS Pod Identity may hand it out |
| **Attachment** | policy ↔ role | Puts the permission list on the role |
| **Association** | role ↔ `kube-system` + `aws-load-balancer-controller` | Gives the role to **those Pods only** |

**Which Pods?** Only the **2 AWS Load Balancer Controller Pods**. Helm creates them in Task 3 (`replicaCount: 2`), with a ServiceAccount of **exactly** that name. EKS checks **namespace + ServiceAccount** on every new Pod:

| Pod | Namespace | ServiceAccount | Gets the LB role? |
|---|---|---|---|
| **aws-load-balancer-controller-…** (×2) | `kube-system` ✅ | `aws-load-balancer-controller` ✅ | **Yes** ✅ |
| coredns-… | `kube-system` ✅ | `coredns` ❌ | No |
| backend-… / frontend-… | `three-tier` ❌ | `backend` / `frontend` ❌ | No |

**What the permissions are used for:** when you create the **Ingress**, the controller uses this role to call AWS and builds the **ALB**, its **listener** (port 80), a **target group** (frontend Pod IPs) and a **security group**. It keeps them updated, and **deletes** the ALB when the Ingress is deleted (Step 13).

```
Terraform gives the role ──► you apply the Ingress ──► controller calls AWS with the role ──► ALB 🌐
```

| | Controller has the role ✅ | No role ❌ (names don't match) |
|---|---|---|
| AWS answers | OK → ALB created | `AccessDenied` |
| `kubectl get ingress` | **ADDRESS** = ALB DNS name | ADDRESS **empty** |

**Analogy 🏗️:** the policy is a **building permit**, the role is the **company** holding it, and the association is the **ID badge** that names the controller Pods as that company's workers.

**Why not give it to the node role?** Then **every** Pod on the node could create or delete load balancers and security groups. Pod Identity gives it to the controller only (least privilege).

> **Interview one-liner:** "We create an IAM policy with the LB Controller's permissions, attach it to a role trusted only by EKS Pod Identity, and associate that role with the controller's ServiceAccount in kube-system, so only the controller Pods can create ALBs for our Ingresses."

### `platform/values/aws-load-balancer-controller.yaml`

```yaml
clusterName: abhigna-prod
region: eu-north-1
replicaCount: 2
serviceAccount:
  create: true
  name: aws-load-balancer-controller
```

| Line | Explained |
|---|---|
| `clusterName` | Which cluster's Ingresses to manage (also used to tag the ALB) |
| `region` | Pods can't read it from IMDS, so we set it |
| `replicaCount: 2` | Two copies on the system nodes: one can fail |
| `serviceAccount.name` | **Must match** the Pod Identity association, or the controller gets no AWS permissions |

**In simple steps:**
1. This file holds the **settings** for the controller's Helm install (Task 3).
2. It tells the controller **which cluster** and **which region** it works for.
3. It runs **2 copies**, so the ALB keeps being managed if one Pod dies.
4. It creates the ServiceAccount with the **exact name** Terraform's association expects. That's how the controller Pods get the AWS role.

### `platform/k8s/namespace.yaml`

Creates `three-tier` with **Pod Security Standards = restricted** labels. Step 05 explains them; the chart is already built to pass them.

**In simple steps:**
1. Creates the **namespace** `three-tier`, the "folder" where all app objects live.
2. Adds the label `pod-security.kubernetes.io/enforce: restricted`, the strictest security level.
3. From now on, any Pod in this namespace that runs as **root** or has extra powers is **rejected**.
4. Our chart already uses non-root users and drops all powers (the `_helpers.tpl` security snippets), so it passes.

### The Helm chart `helm/three-tier`

**Definition:** our chart is **one folder** that holds the whole app: `values.yaml` (the settings) + `templates/` (YAML files with blanks). `helm install` fills the blanks and creates every object in one go.

```
helm install three-tier ./helm/three-tier --set global.registry=$ECR
        │
        ▼  fills the blanks in templates/ with values.yaml (+ your --set)
┌─────────────────────────────── namespace three-tier ───────────────────────────────┐
│ Ingress ──► Service frontend ──► frontend ×2 ──► Service backend ──► backend ×2    │
│ (→ ALB)                                                    │                        │
│                                         ConfigMap + mysql-secret ──► mysql-0 ──► PVC ──► EBS gp3
│ 3 ServiceAccounts · 2 PodDisruptionBudgets · StorageClass gp3 (cluster-wide)        │
└────────────────────────────────────────────────────────────────────────────────────┘
```

| File | Creates | Key points |
|---|---|---|
| `values.yaml` | — | All settings. `global.registry` is empty on purpose: you pass your ECR address with `--set`, so your account ID never goes into Git |
| `templates/_helpers.tpl` | — | Shared snippets: labels, image name, **app-node scheduling**, **AZ spreading**, **security settings** |
| `templates/serviceaccounts.yaml` | 3 ServiceAccounts | One identity per tier, `automountServiceAccountToken: false` (Step 04) |
| `templates/frontend.yaml` | Deployment + Service | nginx as uid 101, read-only filesystem, `/tmp` and `/etc/nginx/conf.d` as small writable folders |
| `templates/ingress.yaml` | Ingress | Becomes the ALB |
| `templates/backend.yaml` | ConfigMap + Deployment + Service | DB host/user from the ConfigMap, password from `mysql-secret`; readiness = DB reachable |
| `templates/mysql.yaml` | headless Service + StatefulSet | uid 999, data in `/var/lib/mysql/data` on the EBS disk |
| `templates/storageclass.yaml` | StorageClass `gp3` | Encrypted gp3, created in the Pod's AZ |
| `templates/ha.yaml` | 2 PodDisruptionBudgets (+ HPA later) | Step 09 |
| `templates/externalsecret.yaml`, `mesh.yaml`, `servicemonitor.yaml` | nothing yet | Switched off until Steps 06, 08, 11 |

Each file, in simple steps:

#### 1. `values.yaml`: the settings (one place to change things)

1. Holds **every setting**: image names and tags, replicas, CPU/memory, disk size.
2. Has **on/off switches** for later steps: `externalSecret.enabled`, `mesh.enabled`, `autoscaling.enabled`, `metrics.serviceMonitor.enabled` (all `false` now).
3. `global.registry: ""` is **empty on purpose**. You give it at install time with `--set global.registry=$ECR`, so your **account ID never goes into Git**.

```yaml
global:
  registry: ""          # ← filled by --set at install time
backend:
  image: { repository: prod-backend, tag: v1 }
  replicas: 2
```

#### 2. `templates/_helpers.tpl`: shared snippets (write once, use everywhere)

**Definition:** a **helper** is a named piece of YAML that other templates **paste in** with `include`. Change it once and every Pod gets the change.

| Snippet | What it pastes in | Used by |
|---|---|---|
| `three-tier.labels` | Standard labels (`part-of`, `managed-by`, chart version) | Every object |
| `three-tier.image` | `<registry>/<repository>:<tag>`; **stops the install** if the registry is missing | frontend, backend |
| `three-tier.scheduling` | nodeSelector + toleration → run on **app nodes** | All 3 tiers |
| `three-tier.spread` | Spread copies across **AZs and nodes** (Step 09) | frontend, backend |
| `three-tier.podSecurity` | Non-root user ID, seccomp (Step 05) | All 3 tiers |
| `three-tier.containerSecurity` | Read-only filesystem, drop ALL, no escalation (Step 05) | All 3 tiers |

**The scheduling snippet every app Pod gets:**

```yaml
nodeSelector:
  role: app                    # must go to app nodes
tolerations:
  - key: workload              # the "pass" for the app-node taint
    operator: Equal
    value: app
    effect: NoSchedule
```

1. `nodeSelector: role: app` → the Pod may **only** go to nodes with the label `role=app`.
2. App nodes have a **taint** (`workload=app:NoSchedule`, Step 01) = a "keep out" sign.
3. The **toleration** is the **pass** that lets our Pods ignore that sign.
4. Together: our app goes **only** to app nodes, and **only** our app goes there.

**The image name** is built like this, and the install **fails on purpose** if you forget the registry:

```
{{ required "Set global.registry ..." .Values.global.registry }}/prod-backend:v1
   → 123456789012.dkr.ecr.eu-north-1.amazonaws.com/prod-backend:v1
```

`required` = *"if this value is empty, stop with this message"*. Better a clear error now than Pods stuck in `ImagePullBackOff` later.

#### 3. `templates/serviceaccounts.yaml`: one identity per tier

1. A `range` loop creates **3 ServiceAccounts**: `frontend`, `backend`, `mysql`.
2. Each Pod uses its own one (`serviceAccountName: backend`).
3. `automountServiceAccountToken: false` → **no Kubernetes API token** inside the Pods (Step 04).
4. Later, Istio (Step 08) uses these names to decide **who may talk to whom**.

#### 4. `templates/frontend.yaml`: the website (nginx)

Creates a **Deployment** (2 Pods) + a **Service**.

1. **Deployment** runs 2 nginx Pods on app nodes, spread across AZs, as user **101** (not root).
2. `BACKEND_URL=http://backend:8080` → nginx forwards `/api` calls to the backend **Service**.
3. **Probes** on `/healthz`: no traffic until nginx answers; restart if it stops answering.
4. **Read-only** filesystem + 2 small writable `emptyDir` folders (`/tmp`, `/etc/nginx/conf.d`).
5. **Service** `frontend` (type **ClusterIP** = inside the cluster only) gives the 2 Pods one stable name. The ALB reaches it through the Ingress.

```
Ingress (ALB) ──► Service frontend :80 ──► frontend Pod :8080  (×2)
```

#### 5. `templates/ingress.yaml`: the door from the internet

1. Creates an **Ingress** named `frontend`: *"all traffic for `/` → Service `frontend`"*.
2. `ingressClassName: alb` → the **AWS Load Balancer Controller** picks it up and builds the **ALB**.
3. Annotations tell the controller **how** to build it:

| Annotation | Means |
|---|---|
| `scheme: internet-facing` | Public ALB, in the public subnets |
| `target-type: ip` | Send traffic straight to Pod IPs |
| `healthcheck-path: /healthz` | ALB checks this path before sending traffic |
| `listen-ports: [{"HTTP": 80}]` | Listen on port 80 |

#### 6. `templates/backend.yaml`: the API (Node.js)

Creates a **ConfigMap** + a **Deployment** (2 Pods) + a **Service**.

1. **ConfigMap** `backend-config` = the **non-secret** settings: `DB_HOST=mysql`, `DB_PORT=3306`, `DB_NAME`, `DB_USER`.
2. **Deployment** loads them all as env variables (`envFrom`), plus `DB_PASSWORD` from the **Secret** `mysql-secret` (never in the ConfigMap).
3. **readiness** = `/api/ready` → *"can I reach MySQL?"*. If not, no traffic, but **no restart**.
4. **liveness** = `/api/health` → *"is the process alive?"*. It does **not** check the DB, so a DB outage doesn't cause a restart storm.
5. **Service** `backend` (ClusterIP, port 8080) → only reachable **inside** the cluster, by the frontend.
6. `rollout.enabled: false` → a normal Deployment now; in **Step 10** the same file becomes an Argo **Rollout** (canary).

| Setting | Comes from | Why |
|---|---|---|
| `DB_HOST`, `DB_USER`… | ConfigMap | Not secret, easy to change |
| `DB_PASSWORD` | Secret `mysql-secret` | Secret: never in Git or the ConfigMap |

#### 7. `templates/mysql.yaml`: the database

Creates a **headless Service** + a **StatefulSet** (1 Pod: `mysql-0`).

**Definition:** a **StatefulSet** is like a Deployment, but for apps that keep **data**. Each Pod gets a **fixed name** (`mysql-0`) and **its own disk** that follows it.

1. **Headless Service** (`clusterIP: None`) → the DNS name `mysql` points **straight** to the Pod. That's the `DB_HOST` the backend uses.
2. **StatefulSet** runs `mysql-0` as user **999**, on app nodes.
3. Passwords come from the Secret `mysql-secret` (keys `password`, `root-password`).
4. **`volumeClaimTemplates`** → creates PVC `data-mysql-0` (5 GiB, class `gp3`) → the EBS CSI driver creates the **EBS disk**.
5. `--datadir=/var/lib/mysql/data` → data goes in a **sub-folder**, because a new EBS disk has a `lost+found` folder and MySQL wants an **empty** folder.
6. **readiness** = `mysqladmin ping` (DB answers?), **liveness** = port 3306 open.

| | Deployment (frontend, backend) | **StatefulSet** (mysql) |
|---|---|---|
| Pod names | Random (`backend-7d9f-abcde`) | Fixed (`mysql-0`) ✅ |
| Disk | None (stateless) | Own PVC per Pod, kept on restart ✅ |
| Use for | Apps without data | Databases |

#### 8. `templates/storageclass.yaml`: the disk type

1. Creates StorageClass **`gp3`** (cluster-wide). The EBS CSI driver (`ebs.csi.aws.com`) uses it.
2. `encrypted: "true"` → data on the disk is **encrypted**.
3. `WaitForFirstConsumer` → the disk is created **only when the Pod is scheduled**, in **the same AZ** as the Pod.
4. `reclaimPolicy: Delete` → deleting the PVC **deletes** the EBS disk (no forgotten disks billing you).
5. `allowVolumeExpansion: true` → you can make the disk bigger later.

#### 9. `templates/ha.yaml`: protection during maintenance

1. A loop creates **2 PodDisruptionBudgets** (frontend, backend): `maxUnavailable: 1` → during a node drain, **at most 1 Pod** of each is down at a time.
2. An **HPA** is also in this file but **off** (`autoscaling.enabled: false`). Step 09 turns it on.

#### 10. `externalsecret.yaml`, `mesh.yaml`, `servicemonitor.yaml`: switched off

Each starts with `{{- if .Values.<switch>.enabled }}`. The switch is `false`, so Helm creates **nothing** from them yet.

| File | Switch | Turned on in |
|---|---|---|
| `externalsecret.yaml` | `externalSecret.enabled` | Step 06 (password from Secrets Manager) |
| `mesh.yaml` | `mesh.enabled` | Step 08 (Istio mTLS rules) |
| `servicemonitor.yaml` | `metrics.serviceMonitor.enabled` | Step 11 (Prometheus) |

> **Interview one-liner:** "One Helm chart deploys the whole 3-tier app: shared helpers give every Pod the same scheduling and security settings, the registry is injected with `--set` so no account ID is in Git, and later features are values switches."

---

# Part 2 — 🛠️ Hands-On Lab: Let's Start

```
Task 1  Turn on the LB Controller role         💻 laptop   terraform apply
Task 2  Get the code on the bastion            🖥️ bastion
Task 3  Install the AWS Load Balancer Controller 🖥️
Task 4  Create the namespace and the DB secret  🖥️
Task 5  Install the app with Helm               🖥️
Task 6  Open the app and test it                🖥️ + browser
```

---

## Task 1 — Turn on the LB Controller role

📍 **Where:** 📝 VS Code, then 💻 Terminal in `05-production-eks/terraform`

**Why:** the controller needs AWS permissions to create ALBs.

In `terraform/terraform.tfvars`, change:

```hcl
enable_lb_controller    = true  # Step 03
```

> Alternative with sed: `sed -i 's/^enable_lb_controller *= false/enable_lb_controller    = true/' terraform.tfvars`

Go to the terraform folder:

```bash
cd ~/k8s-eks-projects/05-production-eks/terraform
```

Create the 4 new resources (policy, role, attachment, Pod Identity association):

```bash
terraform apply
```

✅ **Check:** the plan says **`Plan: 4 to add, 0 to change, 0 to destroy.`** (policy, role, attachment, Pod Identity association). Type `yes`.

---

## Task 2 — Get the code on the bastion

📍 **Where:** 💻 Terminal → 🖥️ Bastion

Log in to the bastion (Step 01, Task 7). First print the ready-made ssh command:

```bash
terraform output -raw bastion_ssh_command
```

Run the printed `ssh ...` command. Then, on the bastion, download the project code:

```bash
git clone https://github.com/Abhignadumpala/k8s-eks-projects.git ~/k8s-eks-projects
```

> Already cloned? `cd ~/k8s-eks-projects && git pull`

Save your account ID **once** in `~/.bashrc`, so every new login has it (it stays on the bastion, not in Git):

```bash
echo "export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)" >> ~/.bashrc
```

Save your ECR registry address in `~/.bashrc` too:

```bash
echo 'export ECR=$ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com' >> ~/.bashrc
```

Load the new values now and print the ECR address:

```bash
source ~/.bashrc && echo $ECR
```

✅ **Check:** prints `<your-account-id>.dkr.ecr.eu-north-1.amazonaws.com`.

---

## Task 3 — Install the AWS Load Balancer Controller

📍 **Where:** 🖥️ Bastion

Add the AWS Helm chart repo (where the controller's chart lives) and download its chart list:

```bash
helm repo add eks https://aws.github.io/eks-charts && helm repo update
```

Get your VPC ID and save it in a variable (the controller can't read it from IMDS):

```bash
VPC_ID=$(aws eks describe-cluster --name abhigna-prod --region eu-north-1 --query cluster.resourcesVpcConfig.vpcId --output text) && echo $VPC_ID
```

Install the AWS Load Balancer Controller with Helm, using our settings file and the VPC ID:

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller --version 3.6.3 -n kube-system -f ~/k8s-eks-projects/05-production-eks/platform/values/aws-load-balancer-controller.yaml --set vpcId=$VPC_ID
```

| Part | Meaning |
|---|---|
| `helm install aws-load-balancer-controller` | Install a chart and call this install (the **release**) `aws-load-balancer-controller` |
| `eks/aws-load-balancer-controller` | The chart: repo `eks` (added above) / chart name |
| `--version 3.6.3` | A pinned chart version, so every rebuild installs the same thing |
| `-n kube-system` | Put it in the `kube-system` namespace, next to the other cluster tools. Must match the Pod Identity association |
| `-f .../aws-load-balancer-controller.yaml` | Our settings file: cluster name, region, 2 replicas, ServiceAccount name |
| `--set vpcId=$VPC_ID` | One more setting from the command line: the VPC ID (Pods can't ask IMDS) |

**What did Helm create?** A chart is a bundle of Kubernetes YAML. This one created, in `kube-system`:

| Object | What it is for |
|---|---|
| **Deployment** `aws-load-balancer-controller` (2 Pods) | The controller program itself: watches Ingresses, calls AWS |
| **ServiceAccount** `aws-load-balancer-controller` | The Pods' identity. Its name matches Terraform's Pod Identity association → the Pods get the IAM role |
| **ClusterRole + ClusterRoleBinding**, **Role + RoleBinding** | Kubernetes permissions (RBAC): read Ingresses, Services, Pods, nodes cluster-wide; pick one active "leader" Pod |
| **Service** `aws-load-balancer-webhook-service` + a **Secret** with its TLS certificate | The address where the API server calls the controller's **webhooks** |
| **MutatingWebhookConfiguration + ValidatingWebhookConfiguration** | Hooks: the API server asks the controller to check (and fill in) Ingresses, Services and Pods before saving them |
| **IngressClass** `alb` (+ IngressClassParams) | The name our Ingress uses (`ingressClassName: alb`) to say "this controller, please" |
| **CRDs** such as `TargetGroupBinding` | New Kubernetes object types the controller uses to link ALB target groups to Pods |

> **Nothing in AWS is created yet.** No ALB exists until an Ingress appears (Task 5).

See the full list yourself (counts each kind of object Helm made):

```bash
helm get manifest aws-load-balancer-controller -n kube-system | grep '^kind:' | sort | uniq -c
```

> `helm get manifest` prints all the YAML Helm applied for this release; `grep '^kind:'` keeps the object types; `sort | uniq -c` counts them.

CRDs are installed separately by Helm (from the chart's `crds/` folder), so they don't show in that list. See them:

```bash
kubectl get crd | grep elbv2
```

> ✅ Lines like `targetgroupbindings.elbv2.k8s.aws` and `ingressclassparams.elbv2.k8s.aws`.

✅ **Check:** is the controller running?

```bash
kubectl get deploy aws-load-balancer-controller -n kube-system
```

> ✅ `READY 2/2` (wait ~1 minute).

Prove the controller uses **Pod Identity** (not the node's role):

```bash
kubectl get pod -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller -o yaml | grep -A1 AWS_CONTAINER_CREDENTIALS_FULL_URI
```

> ✅ Shows `value: http://169.254.170.23/v1/credentials`: the **Pod Identity agent** on the node hands out the role's credentials.

---

## Task 4 — Create the namespace and the DB secret

📍 **Where:** 🖥️ Bastion

Create the `three-tier` namespace (with the Pod Security labels):

```bash
kubectl apply -f ~/k8s-eks-projects/05-production-eks/platform/k8s/namespace.yaml
```

Create the DB secret `mysql-secret` with 2 random passwords. They go straight into the cluster: not in a file, not in Git, not on screen:

```bash
kubectl create secret generic mysql-secret -n three-tier --from-literal=password=$(openssl rand -hex 16) --from-literal=root-password=$(openssl rand -hex 16)
```

✅ **Check:** do the namespace labels and the secret exist?

```bash
kubectl get ns three-tier --show-labels && kubectl get secret mysql-secret -n three-tier
```

> ✅ Labels include `pod-security.kubernetes.io/enforce=restricted`; the secret shows `DATA 2`.

---

## Task 5 — Install the app with Helm

📍 **Where:** 🖥️ Bastion

Go to the project folder:

```bash
cd ~/k8s-eks-projects/05-production-eks
```

Install the app (frontend, backend, MySQL) with Helm, using your own ECR address:

```bash
helm install three-tier ./helm/three-tier -n three-tier --set global.registry=$ECR
```

Watch the Pods start (`Ctrl+C` to stop watching):

```bash
kubectl get pods -n three-tier -o wide -w
```

> MySQL needs ~1 minute (new EBS disk + first start). The backend shows `0/1 Running` until MySQL is ready: that's the **readiness probe** working.

✅ **Check:** are all the Pods running, and on which nodes?

```bash
kubectl get pods -n three-tier -o wide
```

> ✅ `frontend` ×2, `backend` ×2, `mysql-0`: all `1/1 Running`. The `NODE` column shows only your 2 **app** nodes.

Check that MySQL got its EBS disk:

```bash
kubectl get pvc -n three-tier
```

> ✅ `data-mysql-0   Bound   ...   5Gi   RWO   gp3`

---

## Task 6 — Open the app and test it

📍 **Where:** 🖥️ Bastion, then your browser

Get the ALB address that the controller created for the app:

```bash
kubectl get ingress frontend -n three-tier
```

> The `ADDRESS` is like `k8s-threetie-frontend-xxxx.eu-north-1.elb.amazonaws.com`. A new ALB needs **2–3 minutes** before it answers.

Call the app's health check through the ALB:

```bash
curl -s http://$(kubectl get ingress frontend -n three-tier -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')/api/health
```

> ✅ `{"status":"ok","version":"v1"}`

Open `http://<ADDRESS>` in your browser and add 2 tasks.

### Test: does the data survive when the MySQL Pod dies? 💾

**Goal:** prove that the tasks are stored on the **persistent volume (EBS disk)**, not inside the MySQL Pod. If the Pod dies and Kubernetes recreates it, the data must still be there.

**1. Before: see the tasks that are in MySQL now.** Add 2 tasks in the browser first, then list them through the ALB:

```bash
curl -s http://$(kubectl get ingress frontend -n three-tier -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')/api/tasks; echo
```

> `/api/tasks` = the backend reads all tasks from MySQL. `; echo` adds a new line after the output.

My real output:

```
[{"id":2,"title":"learn helm",...},{"id":1,"title":"new test task",...}]
```

**2. Kill the database: delete the MySQL Pod** (as if it crashed):

```bash
kubectl delete pod mysql-0 -n three-tier
```

**3. Watch Kubernetes bring it back** (`Ctrl+C` when `mysql-0` is `1/1`):

```bash
kubectl get pods -n three-tier -w
```

My real output:

```
backend-...-6778q    0/1   Running   0   18m    ← backend not Ready: DB is gone
mysql-0              0/1   Running   0   12s    ← NEW mysql-0 starting
mysql-0              1/1   Running   0   21s    ← ready again after 21 seconds
backend-...-6778q    1/1   Running   0   18m    ← backend Ready again
```

**4. After: list the tasks again** (same command as step 1), and press **F5** in the browser:

```bash
curl -s http://$(kubectl get ingress frontend -n three-tier -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')/api/tasks; echo
```

My real output, **the same 2 tasks**:

```
[{"id":2,"title":"learn helm",...},{"id":1,"title":"new test task",...}]
```

✅ **Result:** the Pod died and was recreated, but **no data was lost**. The browser still shows the 2 tasks.

#### Why the data survived

The **Pod** and the **disk** are 2 separate things. Deleting the Pod does **not** delete the disk.

```
BEFORE                     DELETE POD                   AFTER (21 s later)
┌──────────┐               ┌──────────┐                 ┌──────────┐
│ mysql-0  │               │ mysql-0  │ ✖ deleted       │ mysql-0  │ NEW Pod
│ (Pod)    │               └──────────┘                 │ (Pod)    │
└────┬─────┘                                            └────┬─────┘
     │ PVC data-mysql-0         PVC data-mysql-0              │ PVC data-mysql-0
     ▼                          (still Bound)                 ▼ (same claim)
┌──────────┐               ┌──────────┐                 ┌──────────┐
│ EBS disk │               │ EBS disk │ still there     │ EBS disk │ SAME disk
│ 2 tasks  │               │ 2 tasks  │                 │ 2 tasks ✅│
└──────────┘               └──────────┘                 └──────────┘
```

1. MySQL writes its data to `/var/lib/mysql`, which is **mounted from the PVC** `data-mysql-0`, so it's really the **EBS disk**.
2. When the Pod is deleted, only the Pod goes away. The **PVC stays `Bound`** and the **EBS disk keeps the data**.
3. The **StatefulSet** sees `mysql-0` is missing and creates a new Pod with the **same name** `mysql-0`.
4. A StatefulSet Pod always gets **its own PVC back** (`data-` + Pod name = `data-mysql-0`), so the new Pod is attached to the **same disk** and sees the same tables and rows.

**Analogy 💻:** the Pod is a **laptop** and the EBS disk is an **external hard drive**. The laptop breaks, you plug the **same drive** into a new laptop, and all your files are still there.

| | Without a PVC (data inside the container) | **With PVC + EBS (our setup)** |
|---|---|---|
| Where the data lives | Inside the Pod's container | On an EBS disk in AWS, outside the Pod |
| Pod deleted / crashes | Data **lost** ❌ | Data **kept** ✅ |
| New Pod | Starts with an empty database | Reattaches the **same disk** → same data |

**Bonus: the readiness probe.** While MySQL was down, the backend Pods went `0/1` (not Ready), so they got **no traffic** instead of showing errors. When MySQL came back, they returned to `1/1` by themselves.

> **Interview one-liner:** "I deleted the MySQL Pod and the StatefulSet recreated it in about 20 seconds with the same PVC, so it reattached the same EBS volume and no data was lost. The data lives on the persistent volume, not in the Pod."

🎉 **Step 03 is done.**

---

## Common problems

> Real errors from my runs, with fixes: [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)

| Symptom | Why | Fix |
|---|---|---|
| Ingress `ADDRESS` stays empty | The controller can't create the ALB | `kubectl logs -n kube-system deploy/aws-load-balancer-controller` · `AccessDenied` → Task 1 not applied or ServiceAccount name mismatch · `couldn't auto-discover subnets` → public subnet tags missing (Step 01 `vpc.tf`) |
| Helm: `Set global.registry` error | `$ECR` empty in this shell | `source ~/.bashrc` (Task 2) |
| Pods `ImagePullBackOff` | Wrong image name/tag, or images not pushed | `kubectl describe pod <name> -n three-tier` → Events. Repeat Step 02 Tasks 4–8 |
| Pods `Pending` | No space on the app nodes, or missing toleration | `kubectl describe pod` → Events: `Insufficient cpu` / `untolerated taint` |
| `mysql-0` `CrashLoopBackOff` | Data folder from an old, different password | Lab fix: `helm uninstall three-tier -n three-tier`, `kubectl delete pvc data-mysql-0 -n three-tier`, install again |
| `backend 0/1 Running` for a long time | MySQL not ready or wrong password | `kubectl logs deploy/backend -n three-tier` |
| PVC `Pending` | EBS CSI driver not running | `kubectl get pods -n kube-system \| grep ebs` |
| Browser: 503 | ALB has no healthy targets yet | Wait 2 min; check frontend Pods are Ready |

## Interview Questions

### Other Questions

**Q1. How does an Ingress become an ALB on EKS?**
The AWS Load Balancer Controller watches Ingress objects and calls the AWS API to create an ALB, listeners and target groups. It needs IAM permissions, which we give through Pod Identity.

**Q2. Target type `ip` vs `instance`?**
`ip` sends traffic straight to Pod IPs (VPC CNI gives Pods real VPC IPs). `instance` goes to a NodePort on every node, then kube-proxy forwards it: an extra hop.

**Q3. Why does MySQL use a StatefulSet?**
Stable name (`mysql-0`), stable DNS, and its own PVC that follows it when the Pod is recreated.

**Q4. What is `WaitForFirstConsumer`?**
The EBS volume is created only when the Pod is scheduled, in the same AZ as that Pod. Otherwise the disk might be created in an AZ where the Pod can't run.

**Q5. Why is the ECR registry not in `values.yaml`?**
It contains the AWS account ID. It's passed at install time (`--set` / the Argo CD Application), so the public Git repo holds no account details.

**Q6. What does `helm upgrade --reuse-values --set x=true` do?**
Upgrades the release, keeping all previous values and changing only `x`.

---

## 📝 Summary: what we did in Step 03 ✅

**One line:** installed the AWS Load Balancer Controller with Helm, deployed our 3-tier app with our own Helm chart, reached it from the internet through an ALB, and proved MySQL's data survives a Pod restart because it lives on an EBS disk.

### Flow

```
Terraform (Step 01 apply)          Helm (Task 3)                 Helm (Task 5)
IAM role + Pod Identity ──badge──► LB Controller Pods ◄─watches── Ingress (our chart)
                                         │
                                         ▼ creates
Internet ──► ALB ──► frontend ×2 ──► backend ×2 ──► mysql-0 ──► EBS gp3 5Gi
            (public subnets)   (all on the 2 tainted app nodes, 2 AZs)
```

### Tasks

| Task | What we did | Status |
|---|---|---|
| 1 | LB Controller IAM policy + role + Pod Identity association (Terraform, the "+4") | ✅ |
| 2 | Cloned the repo on the bastion, saved `$ECR` in `~/.bashrc` | ✅ |
| 3 | Installed the AWS Load Balancer Controller 3.6.3 (Helm): `READY 2/2`, credentials from the **Pod Identity agent** | ✅ |
| 4 | Created the `three-tier` namespace (PSS `restricted`) + `mysql-secret` with random passwords | ✅ |
| 5 | Installed our chart: 2 frontend + 2 backend + `mysql-0`, all `1/1`; PVC `data-mysql-0` Bound to EBS gp3 5Gi | ✅ |
| 6 | ALB answered `/api/health` → `{"status":"ok","version":"v1"}`; added 2 tasks; deleted `mysql-0` → back in 21 s, both tasks still there | ✅ |

### What I saw

- **Readiness probe in action:** the backend stayed `0/1` until MySQL was ready (39 s), then turned `1/1`. Same after deleting `mysql-0`.
- **Taint works:** every app Pod landed on the 2 app nodes, spread over 2 AZs.
- **Data survives:** `/api/tasks` returned the same 2 tasks (id 1, id 2) before and after the MySQL Pod was deleted.

### Interview one-liners

- "Terraform gives the controller its IAM role through Pod Identity; Helm installs the controller; the Ingress makes it create the ALB."
- "MySQL runs as a StatefulSet with a PVC, so a new Pod reattaches the same EBS volume and no data is lost."
- "The readiness probe keeps the backend out of the Service until the database answers."

### 🔁 Re-run on 27 Dec 2026 (same cluster kept running overnight)

| # | What happened | Result |
|---|---|---|
| 1 | Task 1 skipped: `enable_lb_controller = true` was already on, so Step 01's apply made **86** (82 + 4) | ✅ |
| 2 | Installed LB Controller 3.6.3 + the chart; **backend stuck `0/1`**, logs `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED` | ❌ → fixed |
| 3 | Cause: the Step 02 security upgrade (`mysql2` 3.27) refuses MySQL 8.4's RSA key exchange over plain TCP. Reproduced locally with MySQL 8.4 in Docker | 🔍 |
| 4 | Fix: backend connects over **TLS**; shipped as new immutable tag **`v2`** (Trivy 0, signed, verified) | ✅ |
| 5 | `helm upgrade --reuse-values --set backend.image.tag=v2` → 2 new backend Pods `1/1`, `DB ready` | ✅ |
| 6 | ALB: `/` → **200**, `/api/ready` → `ready`, browser shows **backend version: v2**, 2 tasks | ✅ |
| 7 | Deleted `mysql-0` → nginx **502** while backends were unready → MySQL back in ~1 min → **same 2 tasks** | ✅ |

> Details: [TROUBLESHOOTING.md #1](./TROUBLESHOOTING.md#1-backend-01-public_key_retrieval_not_allowed)

**Interview line:** "A dependency security upgrade broke my DB login. I read the error code in the logs, reproduced it locally, fixed it with TLS, and shipped it as a new signed tag with `helm upgrade`. The readiness probe kept traffic off the broken pods the whole time."
