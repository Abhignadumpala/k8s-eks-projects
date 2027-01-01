# Step 10 — CI/CD with GitOps: GitHub Actions + Argo CD + Canary Releases

[⬅ Back to the project overview](../README.md) · [⬅ Step 09](../step-09-high-availability/README.md) · [Step 11 ➡](../step-11-observability/README.md)

## What you will build in this step

A release flow like a real team's: **nobody pushes straight to production**.
You work on a **feature branch**, open a **pull request** (PR) that must pass checks, and merge it to `main`. CI then builds the image **once** and Argo CD deploys it to **staging** automatically. Production gets the **same image** only after you **approve a promotion PR**, and the new backend goes out as a **canary** first.

```
feature/v2-title ──PR──► PR checks: test ─► build ─► Trivy ─► helm template      (no AWS, nothing pushed)
                          │ ✅ checks pass + merge (main is protected: no direct push)
                          ▼
main ──► CI: test ─► build ─► Trivy ─► push :a1b2c3d ─► cosign sign            (OIDC, no AWS keys)
                          │
                          ├─► bot commits "tag: a1b2c3d" to gitops/values-staging.yaml
                          │        └─► Argo CD ─► namespace three-tier-staging   (auto, 1 Pod each)
                          │
                          └─► bot opens PR "prod: deploy three-tier a1b2c3d" (changes gitops/values-prod.yaml)
                                   │ 👀 you check staging, then approve (CODEOWNERS) + merge
                                   ▼
                              Argo CD ─► namespace three-tier: frontend rolling update,
                                         backend canary 25% ─► ⏸ you check ─► promote ─► 50% ─► 100%
                              Kyverno checks every new Pod (both namespaces): our ECR ✅  fixed tag ✅  signed ✅
```

| Item | Value |
|---|---|
| Needs | Steps 02–09 |
| Runs on | 💻 Laptop (Terraform, Git, VS Code) + 🌐 GitHub + 🖥️ Bastion |
| New AWS resources | GitHub OIDC provider + 1 IAM role (free) |
| New in GitHub | Branch ruleset on `main`, CODEOWNERS, a deploy key for the CI bot, 2 workflows |
| Environments | `three-tier-staging` and `three-tier` (prod): 2 namespaces in the same cluster, to save cost |
| Tools | Argo CD 3.6 (chart 10.18.2), Argo Rollouts 1.10 (chart 2.43.12) |
| Time | ~2 h |

---

# Part 1 — Understand (read first)

## 1.1 Concepts

### CI vs CD vs GitOps

**Definition:** **CI** builds and tests your code automatically. **CD** delivers the good build to the cluster automatically. **GitOps** is a way of doing CD where **Git is the boss**: the cluster always matches what's in Git.

**Analogy 🏭:** CI is the **factory** that makes and tests the product. CD is the **delivery truck**. GitOps = the shop shelf is stocked **only** from the official order list (Git); anything else gets removed.

```
git push ──► CI (GitHub Actions): test → build → scan → push → sign ──► update tag in Git
                                                                          │
                                         Argo CD (in the cluster) pulls ◄─┘ ──► cluster matches Git ✅
```

| Term | Meaning | Our tool |
|---|---|---|
| **CI** (Continuous Integration) | Every change is tested and built automatically | GitHub Actions |
| **CD** (Continuous Delivery/Deployment) | Every good build reaches the cluster automatically | Argo CD |
| **GitOps** | Git is the **single source of truth**; a tool **in the cluster** pulls Git and makes the cluster match | Argo CD |

> **Interview one-liner:** "CI builds and tests, CD deploys; with GitOps, Git is the single source of truth and Argo CD in the cluster pulls and applies it."

### Branching strategy: trunk-based + GitOps environments

**Definition:** a **branching strategy** is the team's rule for *where* code is written, *how* it gets into `main`, and *how* it reaches each environment.

- Everyone works on short-lived **feature branches** (`feature/v2-title`) and merges to **one main branch** (the "trunk") through a **PR**.
- `main` is **protected**: no direct pushes, the PR checks must pass, and production changes need an approval.
- Environments are **files** (`values-staging.yaml`, `values-prod.yaml`), **not branches**. Promoting = changing the image tag in the next file.

> **Analogy:** feature branch = your draft. PR = the draft sent to the editor. `main` = the printed book. Staging = the proof copy. Prod = the copy in shops.

There are two common ways to do it:

| | Branch per environment (GitFlow-style) | Trunk-based + GitOps files (this project) |
|---|---|---|
| Branches | `feature/*` → `develop` → `staging` → `preprod` → `main` | `feature/*` → `main` |
| Promote to the next env | Merge one branch into the next | PR that changes one tag in the next values file |
| Image | Often rebuilt for every env ❌ | **Built once**, the same image goes everywhere ✅ |
| Problems | Branches drift apart, merge conflicts, "works in staging, not in prod" | Few: one history, small PRs |
| Used with Argo CD | Possible | The usual way ✅ |

```
feature/x ──PR + checks──► main ──CI builds :a1b2c3d once──► values-staging.yaml ──► staging
                                                              │ promotion PR + approval
                                                              ▼
                                                        values-prod.yaml ──► prod
```

> **Interview one-liner:** "We use trunk-based development: feature branches, PRs with required checks into a protected main, the image built once per merge, then promoted from staging to prod by a reviewed PR to the GitOps values file."

### Staging vs prod in this lab

**Definition:** **staging** is a copy of production where a new version runs first, so you can test it before real users get it.

| | Lab (this project) | Real company |
|---|---|---|
| Where | 2 **namespaces** in 1 cluster: `three-tier-staging`, `three-tier` | Separate clusters, often separate AWS accounts |
| Size | Staging: 1 Pod each, 1 GiB disk, no ALB | Staging close to prod size |
| Database secret | The same Secrets Manager secret | One secret (and database) per environment |
| Approval for prod | You (the code owner) | A lead or release manager (CODEOWNERS) |

> Why namespaces? A second cluster would double the cost (~$0.60/h more). The flow you practice (PR → staging → promotion PR → prod) is exactly the same.

### Build once, promote the same image

- CI builds and signs the image **one time**, on the merge to `main`, tagged with the commit SHA (`a1b2c3d`).
- Staging gets `a1b2c3d`. If it works, the **promotion PR** puts the **same** `a1b2c3d` into `values-prod.yaml`.
- Nothing is rebuilt for prod, so what you tested is exactly what goes live.

### Who may change what

| Who | Can do | Can't do |
|---|---|---|
| You (feature branch) | Push to `feature/*`, open a PR | Push to `main` (the ruleset blocks it)* |
| PR checks workflow | Build + scan **without pushing** | Get AWS credentials (OIDC trusts `main` only) |
| CI on `main` | Push + sign images in ECR, bump `values-staging.yaml` (deploy key) | Touch EKS; change prod without a PR |
| You (code owner) | Approve + merge the promotion PR | — |
| Argo CD | Make each namespace match its values file | — |

> \* You're the repo **admin**, so GitHub lets you bypass the ruleset (you need that to push your notes). For app code, **always** use the PR flow in this step, as you would at work.

### Push vs pull deployment

**Definition:** **push** = the CI pipeline **logs in to the cluster** and deploys. **Pull** = a tool **inside the cluster** watches Git and deploys **itself**.

- With push, GitHub needs the **cluster's keys**. If GitHub is hacked, so is the cluster.
- With pull, the cluster **reaches out** to Git. GitHub has **no** cluster keys at all.
- Pull also **undoes manual changes** (self-heal), because it keeps comparing with Git.

**Analogy 📦:** push = giving the courier **your house key** so they can put the parcel inside. Pull = **you collect** the parcel from the locker. Nobody else needs your key.

```
Push:  GitHub Actions ──kubectl (cluster keys 🔑 in CI ❌)──► cluster
Pull:  GitHub repo ◄──watches── Argo CD (inside cluster) ──applies──► cluster   (no keys in CI ✅)
```

| | Push (CI runs `kubectl`/`helm`) | **Pull (GitOps)** ✅ |
|---|---|---|
| Who touches the cluster | The CI runner | Argo CD, inside the cluster |
| Cluster credentials in CI | Yes, a big risk | **None** |
| Someone changes the cluster by hand | Stays changed (drift) | Argo CD **undoes** it (self-heal) |
| Rollback | Re-run an old pipeline | `git revert` |

> **Interview one-liner:** "We use pull-based GitOps: Argo CD inside the cluster pulls from Git, so CI never holds cluster credentials and manual drift is reverted."

### GitHub → AWS without keys (OIDC)

**Definition:** **OIDC (OpenID Connect)** lets GitHub give each workflow run a **signed ID token** ("I am this repo, this branch"). AWS **trusts** GitHub's signature and swaps the token for **temporary AWS credentials**.

- CI must push images to **ECR**, so it needs AWS access.
- **Old way:** store an AWS **access key** in GitHub secrets. It never expires and can leak ❌.
- **OIDC way:** no key stored. Each run gets **1-hour** credentials, only for **our repo + main branch** ✅.

**Analogy 🎟️:** instead of giving GitHub a **permanent house key**, AWS checks GitHub's **signed ID card** at the door each time and hands out a **1-hour visitor pass**.

```
1. Workflow asks GitHub for an OIDC token: "I am repo Abhignadumpala/k8s-eks-projects, branch main"
2. aws-actions/configure-aws-credentials sends it to AWS STS (AssumeRoleWithWebIdentity)
3. AWS checks the role's trust policy:  aud = sts.amazonaws.com  AND  sub = repo:...:ref:refs/heads/main
4. ✅ 1-hour credentials for "abhigna-prod-github-ci" (may push to prod-frontend / prod-backend only)
```

No AWS access key is stored in GitHub. A fork or another branch **can't** get the role.

| | Access key in GitHub secrets | **OIDC** ✅ |
|---|---|---|
| Stored in GitHub | Permanent key ❌ | Nothing ✅ |
| Expires | Never (until rotated) ❌ | 1 hour ✅ |
| Fork / other branch can use it | If leaked, anyone ❌ | No: trust policy checks repo + branch ✅ |

> PR checks run on feature branches, so they get **no** AWS credentials: they build and scan, but can't push. Only the run on `main` (after review and merge) may push to ECR.

> **Interview one-liner:** "GitHub Actions uses OIDC to assume an AWS role with 1-hour credentials, restricted by the trust policy to our repo and main branch: no stored access keys."

### Where each secret lives

**Definition:** a **GitHub repo secret** is an encrypted value GitHub keeps for a repo; workflows can use it, but it's **hidden** in logs and never shown again.

| Secret | Where | Why |
|---|---|---|
| `AWS_ROLE_ARN` | GitHub repo secret | Which role to assume (not really secret, but keeps the account ID out of logs/code) |
| `COSIGN_PRIVATE_KEY` + `COSIGN_PASSWORD` | GitHub repo secrets | CI signs images with the **same key** as Step 02, so Kyverno accepts them |
| AWS credentials | **nowhere**: OIDC, 1 hour | — |
| Cluster credentials | **nowhere**: Argo CD pulls | — |

### Image tags = commit SHA

**Definition:** a **commit SHA** is the unique ID Git gives every commit (e.g. `a1b2c3d4…`). We use its first 7 characters as the image tag.

**Analogy 🧾:** like a **receipt number**: from the tag you can find the exact commit, and from that the exact code.

```
commit a1b2c3d ──► image prod-backend:a1b2c3d ──► running Pod
   (code)              (same ID)                  "which code is this?" → git show a1b2c3d ✅
```

Every build is tagged with the first 7 characters of the commit, e.g. `a1b2c3d`:
- unique (works with **immutable** ECR tags)
- traceable: tag → exact commit → exact code
- allowed by Kyverno (not `latest`)

### Argo CD in 4 words

**Definition:** **Argo CD** is a GitOps tool that runs **inside the cluster**, watches a Git repo, and keeps the cluster **matching** it.

**Analogy 🌡️:** a **thermostat**. You set the temperature (Git); it keeps checking the room (cluster) and fixes any difference by itself.

```
Git (desired) ──compare every 3 min──► cluster (live)
   same?  ✅ Synced
   diff?  ⚠️ OutOfSync ──► sync ──► ✅
```

| Word | Meaning |
|---|---|
| **Application** | "Deploy *this Git path* to *this namespace*" |
| **Sync** | Make the cluster match Git |
| **Prune** | Delete objects that were removed from Git |
| **Self-heal** | Undo manual changes in the cluster |

> **Interview one-liner:** "Argo CD continuously compares Git with the cluster; with automated sync, prune and self-heal, the cluster always matches Git."

### Canary with Argo Rollouts

**Definition:** a **canary release** sends a new version to a **small share** of users first. If it's healthy, you give it more; if not, you **abort** and only a few users were affected. **Argo Rollouts** adds this to Kubernetes.

- A **Rollout** object **replaces** the backend **Deployment** (same Pod template, plus a release strategy).
- It moves to the new version **step by step**: 25% → pause → 50% → 100%.
- At any step: `promote` (go on) or `abort` (back to the old version).

**Analogy 🐤:** miners took a **canary** into the mine: if the small bird was fine, the air was safe for everyone.

```
v1 ████████ 100%
   ──► v2 ██ 25%  v1 ██████ 75%   ⏸ human checks
   ──► v2 ████ 50% v1 ████ 50%    ⏸ 60 s
   ──► v2 ████████ 100% ✅        (or abort ──► v1 100%)
```

| Strategy | How | Risk |
|---|---|---|
| Rolling update (Deployment) | Replace Pods a few at a time | All users get the new version within minutes |
| Blue-green | New full copy, then switch all traffic at once | Fast rollback, double resources |
| **Canary** ✅ | A **small share** gets the new version first; promote step by step | Problems hit few users |

Our steps:

```yaml
steps:
  - setWeight: 25            # 1 of 4 Pods new
  - pause: {}                # wait for a human
  - setWeight: 50
  - pause: { duration: 60s }
  # then 100%
```

Without a traffic router, the "weight" is the **share of Pods**. (With Istio waypoints or the ALB you can split by exact %, a next step.)

Commands: `kubectl argo rollouts promote backend` (continue), `kubectl argo rollouts abort backend` (go back to stable).

> **Interview one-liner:** "We release with an Argo Rollouts canary: 25%, manual check, 50%, then 100%, and abort instantly rolls back to the stable version."

## 1.2 The code, file by file

### `terraform/github_oidc.tf`

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  count          = var.enable_github_oidc && var.create_github_oidc_provider ? 1 : 0
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1", "1c58a3a8518e8759bf075b76b750d4f2df264fcd"]
}

data "aws_iam_policy_document" "github_ci_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [local.github_oidc_provider_arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:${var.github_repo}:ref:refs/heads/main"]
    }
  }
}
```

| Line | Explained |
|---|---|
| `aws_iam_openid_connect_provider` | AWS trusts tokens signed by GitHub. **One per account**: set `create_github_oidc_provider = false` if it already exists |
| `aud = sts.amazonaws.com` | The token was made for AWS |
| `sub = repo:<owner>/<repo>:ref:refs/heads/main` | **Only** our repo, **only** main. Forks and feature branches get nothing |
| (role policy) | `GetAuthorizationToken` + push actions on the 2 repos only. It can't delete images, can't touch EKS |

**In simple steps:**
1. **OIDC provider:** tells AWS *"trust ID tokens signed by GitHub"* (one per AWS account).
2. **Trust policy:** the role may be used **only** with a GitHub token that is (a) made for AWS (`aud`) and (b) from **our repo, main branch** (`sub`).
3. **Role policy:** ECR login + **push** to our 2 repos only. It can't delete images and can't touch EKS.
4. Result: GitHub Actions gets **1-hour** AWS credentials, with **no keys stored** in GitHub.

```
GitHub run (repo X, main) ──signed token──► AWS STS ──checks aud + sub──► ✅ 1-hour creds (push to ECR only)
fork / other branch       ──signed token──► AWS STS ──sub doesn't match──► ❌ denied
```

### `gitops/values-prod.yaml`

```yaml
frontend:
  image:
    tag: v1          # CI changes this line
backend:
  image:
    tag: v1          # and this one
  rollout:
    enabled: true
externalSecret:
  enabled: true
mesh:
  enabled: true
autoscaling:
  enabled: true
metrics:
  serviceMonitor:
    enabled: false   # Step 11: true, with a Git commit
```

Every switch from Steps 06–09 is **written down in Git** now, not hidden in `--reuse-values`. That's the GitOps idea: the file **is** the production config.

**In simple steps:**
1. The **production settings file** that Argo CD reads (on top of the chart's `values.yaml`).
2. Turns **on** every feature from Steps 06–09: External Secret, mesh, autoscaling, Argo Rollouts canary.
3. Holds the **image tags**. CI changes only these 2 lines after each good build.
4. Want to change production? **Edit this file and push.** Argo CD does the rest.

### `gitops/values-staging.yaml`

```yaml
frontend:
  image:
    tag: v1            # CI changes this line after every merge to main
  replicas: 1
backend:
  image:
    tag: v1            # and this one
  replicas: 1
  rollout:
    enabled: false     # staging: normal rolling update, no canary
mysql:
  storage:
    size: 1Gi
externalSecret:
  enabled: true
ingress:
  enabled: false       # no second ALB
storageClass:
  create: false        # gp3 is cluster-wide: the prod app creates it
mesh:
  enabled: true
autoscaling:
  enabled: false
metrics:
  serviceMonitor:
    enabled: false
```

| Line | Explained |
|---|---|
| `tag:` | The image staging runs. **CI** writes the new commit SHA here after a merge |
| `replicas: 1`, `size: 1Gi`, `autoscaling: false` | Small and cheap: staging only has to prove the version works |
| `rollout.enabled: false` | The canary is for prod. Staging just replaces its Pod |
| `ingress.enabled: false` | No ALB for staging (saves money). You test it with `kubectl` from inside the cluster |
| `storageClass.create: false` | A StorageClass is **cluster-wide**. If both apps created `gp3`, the two Argo CD apps would fight over it |
| `externalSecret`, `mesh` | **Same security as prod**: passwords from Secrets Manager, mTLS + allow-lists |

**In simple steps:**
1. The **staging settings file**: same chart, smaller numbers.
2. CI changes **only the 2 tags**, right after the image is pushed and signed.
3. Argo CD deploys it to `three-tier-staging` by itself. No approval needed for staging.

### `platform/argocd/three-tier-app.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: three-tier
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Abhignadumpala/k8s-eks-projects.git
    targetRevision: main
    path: 05-production-eks/helm/three-tier
    helm:
      valueFiles:
        - ../../gitops/values-prod.yaml
      parameters:
        - name: global.registry
          value: ${ACCOUNT_ID}.dkr.ecr.eu-north-1.amazonaws.com
  destination:
    server: https://kubernetes.default.svc
    namespace: three-tier
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

| Line | Explained |
|---|---|
| `repoURL` / `targetRevision: main` / `path` | Which repo, branch and folder (the Helm chart) |
| `valueFiles: ../../gitops/values-prod.yaml` | Relative to the chart folder |
| `parameters: global.registry` | Your ECR address, filled in by `envsubst` on the bastion (not in Git) |
| `destination.server` | The cluster Argo CD runs in |
| `automated` + `prune` + `selfHeal` | Sync by itself, delete removed objects, undo manual changes |

**In simple steps:**
1. Creates an Argo CD **Application** named `three-tier`.
2. **Source:** our GitHub repo, branch `main`, folder `05-production-eks/helm/three-tier` (the chart), with `values-prod.yaml`.
3. **Destination:** this same cluster, namespace `three-tier`.
4. **Your ECR address** is added as a parameter by `envsubst` on the bastion, so it's never in Git.
5. **Automated sync:** Argo CD applies changes by itself, **deletes** objects removed from Git (`prune`), and **undoes** manual changes (`selfHeal`).

```
GitHub main: helm/three-tier + values-prod.yaml ──Argo CD pulls──► cluster namespace three-tier
```

### `platform/argocd/three-tier-staging-app.yaml`

The same as the prod Application, with 3 differences:

```yaml
metadata:
  name: three-tier-staging
spec:
  source:
    helm:
      valueFiles:
        - ../../gitops/values-staging.yaml
  destination:
    namespace: three-tier-staging
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
    managedNamespaceMetadata:
      labels:
        pod-security.kubernetes.io/enforce: restricted
        pod-security.kubernetes.io/enforce-version: latest
        pod-security.kubernetes.io/warn: restricted
        pod-security.kubernetes.io/audit: restricted
        istio.io/dataplane-mode: ambient
```

| Line | Explained |
|---|---|
| `name: three-tier-staging` | A second card in the Argo CD UI |
| `values-staging.yaml` | Reads the staging file instead of the prod one |
| `namespace: three-tier-staging` | Its own namespace, next to `three-tier` |
| `CreateNamespace=true` | Argo CD creates the namespace if it isn't there |
| `managedNamespaceMetadata.labels` | ...with the **same labels as prod**: Pod Security `restricted` (Step 05) and Istio ambient (Step 08) |

> Kyverno covers staging too: since this step, every policy in `platform/policies/` matches **both** namespaces (`operator: In, values: [three-tier, three-tier-staging]`).

### `.github/CODEOWNERS`

```
/05-production-eks/gitops/values-prod.yaml  @Abhignadumpala
```

**Definition:** **CODEOWNERS** is a GitHub file that says *who owns which files*. When a PR changes an owned file, GitHub asks the owner to review it, and the ruleset (Task 5) **requires** that approval before merge.

- Only `values-prod.yaml` has an owner, so **only PRs that change production** need your approval.
- The promotion PR is opened by the **bot**, so you can approve it. (GitHub never lets you approve your own PR.)
- At work this line would name a team, e.g. `@my-org/platform-leads`.

### The 2 workflows

| File | Runs on | Does | AWS access |
|---|---|---|---|
| `.github/workflows/prod-eks-pr-checks.yml` | Every PR to `main` + the bot's `promote-prod` branch | Test, build, Trivy scan, render the chart. **Nothing is pushed** | ❌ none |
| `.github/workflows/prod-eks-ci.yml` | Merge (push) to `main` that changes app code | Test, build, scan, push, sign → staging → open the prod PR | ✅ OIDC, ECR push only |

Both files exist in the repo **empty**. You type or paste this code yourself in Task 4.

### Workflow 1: `.github/workflows/prod-eks-pr-checks.yml`

```yaml
name: prod-eks PR checks - test, build, scan, chart

on:
  pull_request:
    branches: [main]
  push:
    branches: [promote-prod]   # the bot's promotion branch (see workflow 2)

permissions:
  contents: read               # read the code only: no AWS, no push

env:
  APP_DIR: 05-production-eks/app
  CHART_DIR: 05-production-eks/helm/three-tier

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: 05-production-eks/app/backend
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
          cache-dependency-path: 05-production-eks/app/backend/package-lock.json
      - run: npm ci
      - run: npm test

  build-scan:
    needs: test
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [frontend, backend]
    steps:
      - uses: actions/checkout@v7

      - name: Build (stays on the runner, never pushed)
        run: docker build -t "pr-${{ matrix.service }}:${{ github.sha }}" "${APP_DIR}/${{ matrix.service }}"

      - name: Trivy scan (fail on fixable HIGH/CRITICAL)
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: pr-${{ matrix.service }}:${{ github.sha }}
          severity: HIGH,CRITICAL
          ignore-unfixed: true
          exit-code: "1"

  chart:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: azure/setup-helm@v4

      - name: Lint the chart and render it for staging and prod
        run: |
          helm lint "$CHART_DIR"
          for env in staging prod; do
            helm template three-tier "$CHART_DIR" \
              -f "05-production-eks/gitops/values-${env}.yaml" \
              --set global.registry=111111111111.dkr.ecr.eu-north-1.amazonaws.com > /dev/null
            echo "values-${env}.yaml renders OK"
          done

  pr-checks:
    if: always()
    needs: [test, build-scan, chart]
    runs-on: ubuntu-latest
    steps:
      - name: All checks must pass
        run: |
          test "${{ needs.test.result }}" = success
          test "${{ needs.build-scan.result }}" = success
          test "${{ needs.chart.result }}" = success
```

| Part | Explained |
|---|---|
| `on: pull_request: branches: [main]` | Runs for every PR **into** main, and again on every new commit pushed to that PR |
| `on: push: branches: [promote-prod]` | Also checks the bot's promotion branch (PRs opened by the bot don't start workflows by themselves) |
| `permissions: contents: read` | The PR run can only **read**. No `id-token`, so no AWS at all |
| `build-scan` | Same build and Trivy scan as CI, but the image is **never pushed**. A bad image is caught **before** merge |
| `111111111111` | A fake account ID: the chart needs a registry to render, and the real one never goes in Git |
| `chart` job | `helm lint` + `helm template` with **both** values files: a typo in `values-prod.yaml` fails here, not in Argo CD |
| `pr-checks` + `if: always()` | **One** job name for the ruleset to require. It fails if any job failed **or was skipped** (a skipped required check would count as "passed") |

**In simple steps:**
1. You open a PR → 4 jobs run: **test**, **build + scan** (frontend and backend), **chart**.
2. All green → the `pr-checks` job is green → GitHub allows the merge.
3. Anything red → the **Merge** button stays blocked.

```
PR ──► test ──► build + Trivy (not pushed) ─┐
   └─► helm lint + template (staging, prod) ─┴─► pr-checks ✅ ──► merge allowed
```

### Workflow 2: `.github/workflows/prod-eks-ci.yml`

```yaml
name: prod-eks CI - build, sign, push, deploy staging, open prod PR

on:
  push:
    branches: [main]
    paths:
      - "05-production-eks/app/**"
  workflow_dispatch:

permissions:
  contents: read        # pushes use the deploy key, not GITHUB_TOKEN
  id-token: write       # get the GitHub OIDC token for AWS
  pull-requests: write  # open the promotion PR

env:
  AWS_REGION: eu-north-1
  APP_DIR: 05-production-eks/app

concurrency:
  group: prod-eks-ci
  cancel-in-progress: false

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: 05-production-eks/app/backend
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
          cache-dependency-path: 05-production-eks/app/backend/package-lock.json
      - run: npm ci
      - run: npm test

  build-scan-sign-push:
    needs: test
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [frontend, backend]
    steps:
      - uses: actions/checkout@v7

      - name: Image tag = short commit SHA
        run: echo "TAG=${GITHUB_SHA::7}" >> "$GITHUB_ENV"

      - name: AWS credentials via OIDC (no keys)
        uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Log in to ECR
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Set image name
        run: echo "IMAGE=${{ steps.ecr.outputs.registry }}/prod-${{ matrix.service }}:${TAG}" >> "$GITHUB_ENV"

      - name: Build
        run: docker build --provenance=false -t "$IMAGE" "${APP_DIR}/${{ matrix.service }}"

      - name: Trivy scan (fail on fixable HIGH/CRITICAL)
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: ${{ env.IMAGE }}
          severity: HIGH,CRITICAL
          ignore-unfixed: true
          exit-code: "1"

      - name: Push
        run: docker push "$IMAGE"

      - name: Install Cosign
        uses: sigstore/cosign-installer@v4.1.4
        with:
          cosign-release: v3.1.4

      - name: Sign the pushed digest
        env:
          COSIGN_PRIVATE_KEY: ${{ secrets.COSIGN_PRIVATE_KEY }}
          COSIGN_PASSWORD: ${{ secrets.COSIGN_PASSWORD }}
        run: |
          DIGEST_REF=$(docker inspect --format='{{index .RepoDigests 0}}' "$IMAGE")
          echo "Signing $DIGEST_REF"
          cosign sign --yes --key env://COSIGN_PRIVATE_KEY "$DIGEST_REF"

  deploy-staging:
    needs: build-scan-sign-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: main
          ssh-key: ${{ secrets.DEPLOY_KEY }}   # the deploy key may bypass the main ruleset

      - name: Image tag = short commit SHA
        run: echo "TAG=${GITHUB_SHA::7}" >> "$GITHUB_ENV"

      - name: Set the new tags in gitops/values-staging.yaml
        run: |
          yq -i '.frontend.image.tag = strenv(TAG) | .backend.image.tag = strenv(TAG)' 05-production-eks/gitops/values-staging.yaml
          git diff

      - name: Commit and push to main
        run: |
          git config user.name  "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git commit -am "staging: deploy three-tier ${TAG}" || echo "Staging already has ${TAG}"
          git push origin HEAD:main

  open-prod-pr:
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: main                            # includes the staging commit from the job before
          ssh-key: ${{ secrets.DEPLOY_KEY }}

      - name: Image tag = short commit SHA
        run: echo "TAG=${GITHUB_SHA::7}" >> "$GITHUB_ENV"

      - name: Put the SAME tags in gitops/values-prod.yaml on branch promote-prod
        run: |
          git switch -C promote-prod
          yq -i '.frontend.image.tag = strenv(TAG) | .backend.image.tag = strenv(TAG)' 05-production-eks/gitops/values-prod.yaml
          git config user.name  "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git commit -am "prod: deploy three-tier ${TAG}"
          git push --force origin promote-prod

      - name: Open the promotion PR (or update the open one)
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          TITLE="prod: deploy three-tier ${TAG}"
          BODY="Promote image tag \`${TAG}\` (already running in staging) to production.

          Before you approve:
          - [ ] Staging Pods are Running on \`${TAG}\`
          - [ ] The staging health check answers
          After merge, Argo CD starts the backend canary: promote it with \`kubectl argo rollouts promote backend -n three-tier\`."
          if [ "$(gh pr view promote-prod --json state -q .state 2>/dev/null)" = "OPEN" ]; then
            gh pr edit promote-prod --title "$TITLE" --body "$BODY"
          else
            gh pr create --base main --head promote-prod --title "$TITLE" --body "$BODY"
          fi
```

| Part | Explained |
|---|---|
| `on: push: branches: [main]` + `paths: app/**` | Runs after a PR with **app code** is merged. The bot's commits only change `gitops/`, so they don't start another build (no loop) |
| `permissions: contents: read` | `GITHUB_TOKEN` can't push. Pushes go through the **deploy key**, the only bot key allowed past the ruleset |
| `id-token: write` | Needed to get the OIDC token for AWS. This run is on `main`, so the IAM trust policy accepts it |
| `pull-requests: write` | Lets `gh` open the promotion PR |
| `concurrency` | Two merges close together run one after the other, so the tag commits don't collide |
| `--provenance=false` | Same as Step 02: push a plain image (not an OCI index), so ECR scanning works |
| `checkout` with `ssh-key: DEPLOY_KEY` | Git pushes with the deploy key instead of `GITHUB_TOKEN` |
| `deploy-staging` | Writes the new SHA into `values-staging.yaml` and pushes to `main` → Argo CD updates staging |
| `\|\| echo ...` | Re-running the workflow with the same tag doesn't fail on "nothing to commit" |
| `git switch -C promote-prod` | One fixed branch for promotions. `-C` resets it to the current `main` every time |
| `git push --force origin promote-prod` | Replaces the branch, so the PR always holds just **one** change: the newest tag |
| `gh pr view ... = OPEN` | A promotion PR is already open → update its title. Otherwise open a new one |

**In simple steps:** after a merge to `main` that changes app code, 4 jobs run **in order**.
1. **`test`:** backend unit tests. Fail → stop.
2. **`build-scan-sign-push`** (frontend + backend in parallel): OIDC login → build `:a1b2c3d` → Trivy → push to ECR → Cosign sign.
3. **`deploy-staging`:** new tag in `values-staging.yaml`, pushed to `main` → **Argo CD deploys staging**.
4. **`open-prod-pr`:** same tag in `values-prod.yaml` on branch `promote-prod` → **PR "prod: deploy three-tier a1b2c3d"** for you to approve.

```
merge to main (app code)
   └► test ──► build ──► Trivy ──► push ECR ──► sign ──► values-staging.yaml ──► Argo CD ──► staging ✅
                                                     └─► promotion PR (values-prod.yaml) ──👀 approve + merge──► Argo CD ──► prod canary 🐤
```

---

# Part 2 — 🛠️ Hands-On Lab: Let's Start

```
Task 1  GitHub OIDC role                              💻 terraform apply
Task 2  Deploy key + GitHub secrets + settings        💻 / 🌐
Task 3  Install Argo CD + Argo Rollouts               🖥️
Task 4  Write the 2 workflows                         📝 VS Code
Task 5  Protect main (ruleset)                        🌐
Task 6  Hand prod and staging over to Argo CD         🖥️
Task 7  Open the Argo CD UI                           💻 ssh tunnel + 🌐
Task 8  Release v2: feature → PR → staging → prod     📝 → 🌐 → 🖥️
Task 9  Self-heal and rollback                        🖥️ + 🌐
```

---

## Task 1 — GitHub OIDC role

📍 **Where:** 📝 VS Code → 💻 Terminal in `05-production-eks/terraform`

In `terraform.tfvars`:

```hcl
enable_github_oidc      = true  # Step 10
```

> Your account already has a provider for `token.actions.githubusercontent.com` (from another project)? Also add `create_github_oidc_provider = false`.

Create the GitHub OIDC provider and the CI role (type `yes` when asked):

```bash
terraform apply
```

✅ **Check:** `Plan: 3 to add` (OIDC provider, role, role policy). Type `yes`.

Print the CI role's ARN:

```bash
terraform output -raw github_ci_role_arn; echo
```

> ✅ `arn:aws:iam::<account-id>:role/abhigna-prod-github-ci`. Keep this terminal open.

---

## Task 2 — Deploy key, GitHub secrets and settings

📍 **Where:** 💻 Laptop terminal + 🌐 GitHub → your repo `k8s-eks-projects` → **Settings**

**Why:** `main` will be protected (Task 5), so the CI bot needs its **own key** that's allowed to push the staging tag. A **deploy key** is an SSH key that works for **one repo only**.

Create a new SSH key pair for the CI bot (no passphrase, because a robot uses it):

```bash
ssh-keygen -t ed25519 -C "k8s-eks-projects CI bot" -N "" -f ~/.ssh/k8s-eks-ci-deploy
```

| Part | Meaning |
|---|---|
| `-t ed25519` | A modern, short and strong key type |
| `-C "..."` | A comment, so you know later what the key is for |
| `-N ""` | No passphrase |
| `-f ~/.ssh/k8s-eks-ci-deploy` | Writes the private key there, and the public key to `...-deploy.pub` |

Print the **public** key and copy it:

```bash
cat ~/.ssh/k8s-eks-ci-deploy.pub
```

**🌐 Settings → Deploy keys → Add deploy key:** title `ci-bot`, paste the public key, tick ✅ **Allow write access**, **Add key**.

**🌐 Settings → Secrets and variables → Actions → New repository secret.** Create 4 secrets:

| Name | Value |
|---|---|
| `AWS_ROLE_ARN` | The ARN from Task 1 |
| `COSIGN_PRIVATE_KEY` | The **whole** content of `~/.cosign/cosign.key` (print it with `cat ~/.cosign/cosign.key`, copy everything including the BEGIN/END lines) |
| `COSIGN_PASSWORD` | The password you chose in Step 02, Task 7 |
| `DEPLOY_KEY` | The **whole** content of the **private** key `~/.ssh/k8s-eks-ci-deploy` (print it with `cat ~/.ssh/k8s-eks-ci-deploy`, including the BEGIN/END lines) |

> Alternative with the GitHub CLI (no copy-paste of keys on screen):
> `gh secret set COSIGN_PRIVATE_KEY < ~/.cosign/cosign.key`
> `gh secret set DEPLOY_KEY < ~/.ssh/k8s-eks-ci-deploy`
> `gh secret set AWS_ROLE_ARN --body "$(terraform output -raw github_ci_role_arn)"`
> `gh secret set COSIGN_PASSWORD` (it asks for the value)

**🌐 Settings → Actions → General → Workflow permissions:** tick ✅ **Allow GitHub Actions to create and approve pull requests** → **Save**. (Without it, the bot can't open the promotion PR.)

✅ **Check:** **Deploy keys** shows `ci-bot` with **Read/write**; the Actions secrets page lists the 4 names (values are hidden).

---

## Task 3 — Install Argo CD and Argo Rollouts

📍 **Where:** 🖥️ Bastion

Get the latest code on the bastion:

```bash
cd ~/k8s-eks-projects && git pull
```

Add the Argo Helm chart repo and download its chart list:

```bash
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
```

Install Argo CD with Helm:

```bash
helm install argocd argo/argo-cd --version 10.18.2 -n argocd --create-namespace -f ~/k8s-eks-projects/05-production-eks/platform/values/argo-cd.yaml --wait
```

Install Argo Rollouts with Helm:

```bash
helm install argo-rollouts argo/argo-rollouts --version 2.43.12 -n argo-rollouts --create-namespace --wait
```

Install the `kubectl argo rollouts` plugin:

```bash
curl -sSLo kubectl-argo-rollouts https://github.com/argoproj/argo-rollouts/releases/download/v1.10.2/kubectl-argo-rollouts-linux-amd64 && sudo install -m 0755 kubectl-argo-rollouts /usr/local/bin/ && rm kubectl-argo-rollouts
```

✅ **Check:** are Argo CD and Argo Rollouts running, and does the plugin work?

```bash
kubectl get pods -n argocd && kubectl get pods -n argo-rollouts && kubectl argo rollouts version
```

> ✅ All Argo CD Pods `Running` (server, repo-server, application-controller, redis, applicationset); the rollouts controller `Running`; plugin `v1.10.2`.

---

## Task 4 — Write the 2 workflows

📍 **Where:** 📝 VS Code on the laptop

Get the latest code on your laptop:

```bash
cd ~/k8s-eks-projects && git pull
```

Open **`.github/workflows/prod-eks-pr-checks.yml`** (empty) and type or paste **Workflow 1** from Part 1.2. Then open **`.github/workflows/prod-eks-ci.yml`** (empty) and type or paste **Workflow 2**. Save both.

> `.github/CODEOWNERS` is already in the repo (Part 1.2). Have a look at it.

Commit both workflows and push them (this is the last direct push to `main` for app work; from Task 5 on it's PRs only):

```bash
git add .github/workflows/prod-eks-pr-checks.yml .github/workflows/prod-eks-ci.yml && git commit -m "CI: PR checks + build, staging, prod promotion PR" && git push
```

> This commit doesn't change `05-production-eks/app/**`, so it doesn't start a build yet. That's expected.

✅ **Check:** GitHub → **Actions** lists both workflows: **"prod-eks PR checks - test, build, scan, chart"** and **"prod-eks CI - build, sign, push, deploy staging, open prod PR"**.

---

## Task 5 — Protect main (ruleset)

📍 **Where:** 🌐 GitHub → your repo → **Settings → Rules → Rulesets → New ruleset → New branch ruleset**

**Why:** a **ruleset** is GitHub's lock on a branch. With it, code reaches `main` **only through a PR** that passed the checks, and production changes need the code owner's approval.

Fill it in:

| Setting | Value | Why |
|---|---|---|
| Ruleset name | `protect-main` | |
| Enforcement status | **Active** | |
| Bypass list → **Add bypass** | **Repository admin** (Always) and **Deploy keys** (Always) | Admin = you, so you can still push your notes. Deploy keys = the CI bot's staging commit |
| Target branches → **Add target** | **Include default branch** | = `main` |
| ✅ Restrict deletions | on | Nobody deletes `main` |
| ✅ Require a pull request before merging | on | No direct pushes |
| ↳ Required approvals | `0` | You work alone and can't approve your own PRs. At work: `1` or more |
| ↳ ✅ Require review from Code Owners | on | A PR that changes `values-prod.yaml` needs **your** approval (CODEOWNERS) |
| ✅ Require status checks to pass | on → **Add checks** → type `pr-checks` → pick it | The PR can't merge until the `pr-checks` job is green |
| ✅ Block force pushes | on | History on `main` can't be rewritten |

Click **Create**.

> `pr-checks` not in the list? A check appears there after it has run once. Finish the ruleset without it, and add it after the first PR in Task 8.

✅ **Check:** **Rulesets** shows `protect-main` · **Active** · targeting `main`.

> 💡 **Interview line:** "Main is protected by a ruleset: PRs only, required status checks, no force pushes, and CODEOWNERS approval for production config."

---

## Task 6 — Hand prod and staging over to Argo CD

📍 **Where:** 🖥️ Bastion

**Why:** until now Helm (by hand) managed the app. From now on **Git + Argo CD** does, for **prod** (`three-tier`) and for **staging** (`three-tier-staging`, new).

**First prod.** Create the prod Argo CD Application (your registry is filled in from `$ACCOUNT_ID`):

```bash
envsubst '${ACCOUNT_ID}' < ~/k8s-eks-projects/05-production-eks/platform/argocd/three-tier-app.yaml | kubectl apply -f -
```

Watch it sync (1–2 minutes):

```bash
kubectl get application three-tier -n argocd -w
```

> ✅ `SYNC STATUS Synced`, `HEALTH STATUS Healthy`. `Ctrl+C`.

Argo CD created the **Rollout** for the backend. Look at it:

```bash
kubectl argo rollouts get rollout backend -n three-tier
```

> ✅ `Status: ✔ Healthy`. Then:

Delete the old backend Deployment (the Rollout replaces it):

```bash
kubectl delete deployment backend -n three-tier
```

Delete Helm's release records (Argo CD manages the app now):

```bash
kubectl delete secret -n three-tier -l owner=helm,name=three-tier
```

> Deleting Helm's release secret does **not** delete any app object; it only means "Helm no longer owns this".

✅ **Check:** is the Rollout there, and the old Deployment gone?

```bash
kubectl get rollout,deploy,hpa -n three-tier
```

> ✅ `rollout/backend`, `deployment/frontend` (no backend Deployment), and the backend HPA now points to the Rollout. The app still works in the browser.

**Now staging.** Create the staging Argo CD Application (Argo CD also creates the namespace `three-tier-staging`):

```bash
envsubst '${ACCOUNT_ID}' < ~/k8s-eks-projects/05-production-eks/platform/argocd/three-tier-staging-app.yaml | kubectl apply -f -
```

Watch it sync (1–2 minutes; MySQL needs its new disk first):

```bash
kubectl get application three-tier-staging -n argocd -w
```

> ✅ `Synced` and `Healthy`. `Ctrl+C`.

✅ **Check:** does staging have 1 Pod of each tier, and the same namespace labels as prod?

```bash
kubectl get pods -n three-tier-staging && kubectl get ns three-tier-staging --show-labels
```

> ✅ 3 Pods `Running` (frontend, backend, mysql-0). Labels include `pod-security.kubernetes.io/enforce=restricted` and `istio.io/dataplane-mode=ambient`.

Ask the staging backend for its health, from the staging frontend Pod:

```bash
kubectl exec -n three-tier-staging deploy/frontend -- wget -qO- http://backend:8080/api/health; echo
```

> ✅ A JSON answer with the version `v1`. The short name `backend` means "the backend **in my own namespace**", so staging talks only to staging.

---

## Task 7 — Open the Argo CD UI

📍 **Where:** 🖥️ Bastion + 💻 a second laptop terminal + 🌐 browser

**On the 🖥️ bastion**, print the Argo CD admin password (generated at install):

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

Forward the Argo CD UI to port 8080 on the bastion (leave it running):

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

> Leave it running.

**On your 💻 laptop, in a new terminal**, open an SSH **tunnel** from your laptop's port 8080 to the bastion:

```bash
cd ~/k8s-eks-projects/05-production-eks/terraform && ssh -i ~/.ssh/abhigna-eks-key.pem -N -L 8080:localhost:8080 ubuntu@$(terraform output -raw bastion_public_ip)
```

> `terraform output` doesn't list `bastion_public_ip`? Use the IP from `terraform output -raw bastion_ssh_command`.

Open **https://localhost:8080** (accept the self-signed certificate warning). User `admin`, the password from above.

✅ **Check:** **2** app cards are green, `three-tier` (prod) and `three-tier-staging`: **Synced / Healthy**. Click one to see every object as a tree.

> Why a tunnel and not a public LoadBalancer? The Argo CD UI can change production. It should never be on the internet.

---

## Task 8 — Release v2: feature branch → PR → staging → prod

📍 **Where:** 📝 VS Code + 💻 Laptop → 🌐 GitHub → 🖥️ Bastion

### 8.1 Work on a feature branch

**On your 💻 laptop**, get the latest `main` and create a feature branch from it:

```bash
cd ~/k8s-eks-projects && git switch main && git pull && git switch -c feature/v2-title
```

In `05-production-eks/app/frontend/index.html`, change the title. Then commit and push **the branch** (not `main`):

```bash
git add 05-production-eks/app && git commit -m "app: v2 title" && git push -u origin feature/v2-title
```

> `-u origin feature/v2-title` creates the branch on GitHub and links your local branch to it.

### 8.2 Open the PR and let the checks run

Open a PR from your branch into `main`:

```bash
gh pr create --base main --head feature/v2-title --title "app: v2 title" --body "Change the page title for v2."
```

> No `gh`? GitHub shows a yellow **Compare & pull request** button on the repo page. Click it.

**🌐** Open the PR → **Checks**: `test` ✅ → `build-scan (frontend)` ✅ + `(backend)` ✅, `chart` ✅ → `pr-checks` ✅ (~4 minutes).

> First PR ever? Now go back to the ruleset (Task 5) and add the `pr-checks` status check.

✅ **Check:** the PR says **All checks have passed** and the **Merge** button is green. Before that, it was blocked.

Merge it: **🌐 Merge pull request → Confirm** (or `gh pr merge --merge --delete-branch`).

### 8.3 CI deploys staging and opens the prod PR

**🌐 GitHub → Actions:** the CI run starts on `main`: `test` ✅ → `build-scan-sign-push` ✅ → `deploy-staging` ✅ → `open-prod-pr` ✅ (~5 minutes).

Then the repo has a bot commit **`staging: deploy three-tier a1b2c3d`** on `main`, and a new open PR **`prod: deploy three-tier a1b2c3d`**.

**On the 🖥️ bastion**, check that staging runs the new tag (Argo CD checks Git every ~3 minutes):

```bash
kubectl get pods -n three-tier-staging -o custom-columns=POD:.metadata.name,IMAGE:.spec.containers[0].image
```

> ✅ frontend and backend show `...:a1b2c3d` (your SHA). mysql stays `mysql:8.4`.

Ask the staging backend again:

```bash
kubectl exec -n three-tier-staging deploy/frontend -- wget -qO- http://backend:8080/api/health; echo
```

> ✅ The answer shows the new version. **Prod hasn't changed yet**. Check it: the browser (ALB) still shows the old title.

### 8.4 Approve the promotion PR → prod canary

**🌐** Open the PR **`prod: deploy three-tier a1b2c3d`** → **Files changed**: only the 2 tag lines in `values-prod.yaml`. The tag is the **same** one staging runs (build once, promote the same image).

GitHub says **Review required** (CODEOWNERS). Tick the checklist in the PR text, then **Review changes → Approve → Submit review** → **Merge pull request**.

**On the 🖥️ bastion**, watch Argo Rollouts move prod traffic step by step:

```bash
kubectl argo rollouts get rollout backend -n three-tier --watch
```

> ✅ The canary starts: `Step: 1/4`, `SetWeight: 25`, then **`Status: ॥ Paused`**: 1 Pod runs the new tag, the rest run the old one.

Check the new version answers. Run it a few times; some answers show the new version:

```bash
for i in 1 2 3 4 5 6; do kubectl exec -n three-tier deploy/frontend -- wget -qO- http://backend:8080/api/health; echo; done
```

Happy? **Promote** the new version (in another window):

```bash
kubectl argo rollouts promote backend -n three-tier
```

✅ **Check:** the rollout goes to 50%, waits 60 s, then 100%: `Status: ✔ Healthy`, all Pods on the new tag. The browser shows your v2 title. Kyverno let the CI-built images into **both** namespaces because they're **signed by CI** with your key.

```
feature/v2-title ─PR✅─► main ─CI─► :a1b2c3d ─► staging ✅ ─promotion PR + approve─► prod canary ─promote─► 100% ✅
```

---

## Task 9 — Self-heal and rollback

📍 **Where:** 🖥️ Bastion + 🌐 GitHub

**Self-heal.** Break the prod config by hand:

```bash
kubectl patch configmap backend-config -n three-tier --type merge -p '{"data":{"DB_NAME":"wrong"}}'
```

See your wrong value:

```bash
kubectl get configmap backend-config -n three-tier -o jsonpath='{.data.DB_NAME}{"\n"}'
```

> Shows `wrong`... wait ~1 minute (or click **Refresh** in the UI) and run it again:

> ✅ Back to `tasksdb`. **Git wins**: Argo CD undid the manual change.

**Rollback with a PR.** `main` is protected, so a rollback goes through a PR too.

**🌐** Open the **merged** PR **`prod: deploy three-tier a1b2c3d`** → click **Revert** (bottom of the PR) → GitHub opens a new PR that puts the old tags back. Wait for `pr-checks` ✅, **approve** it (CODEOWNERS asks again: it changes prod) → **Merge**.

> 💡 Revert PRs opened from GitHub's button are authored by **you**, so you can't approve them yourself. As admin, tick **Merge without waiting for requirements to be met (bypass rules)**. At work, a second person approves.

✅ **Check:** within ~3 minutes Argo CD syncs the old tags; the backend canary starts again with the old version (promote it). **Rollback = a reviewed Git commit**, fully recorded in history. Staging keeps the new version until the next merge.

> Emergency stop during a canary: `kubectl argo rollouts abort backend -n three-tier` puts 100% back on the stable version immediately.

🎉 **Step 10 is done.**

---

## Common problems

| Symptom | Why | Fix |
|---|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust conditions don't match | Workflow must run on `main` in `Abhignadumpala/k8s-eks-projects`; `id-token: write` permission set; `AWS_ROLE_ARN` correct |
| `EntityAlreadyExists ... oidc-provider` on apply | Provider exists in the account | `create_github_oidc_provider = false` |
| Trivy step fails | HIGH/CRITICAL CVE with a fix | Read the table; update the base image tag in the Dockerfile |
| `update-gitops`: `Permission ... denied to github-actions[bot]` | Workflow permissions read-only | Repo **Settings → Actions → General → Workflow permissions → Read and write**, or keep `permissions: contents: write` in the file |
| Argo CD `ComparisonError ... values-prod.yaml` | Path wrong | `valueFiles` is relative to the chart: `../../gitops/values-prod.yaml` |
| New Pods denied: `Image is not signed` | CI signed with a different key | `COSIGN_PRIVATE_KEY` must be **your** Step 02 key (matching the public key in the Kyverno policy) |
| Rollout stuck `Paused` | That's the design | `kubectl argo rollouts promote backend -n three-tier` |
| `git push` to `main`: `GH013: Repository rule violations` | The ruleset works: `main` takes PRs only | Push a `feature/*` branch and open a PR |
| PR **Merge** stays grey: `Required status check "pr-checks" is expected` | The check hasn't run, or a job failed | Open **Checks**, fix the red job, push again to the same branch |
| `deploy-staging`: `Permission denied (publickey)` or `GH013` | Deploy key missing, read-only, or not in the bypass list | Deploy key with **write access**; `DEPLOY_KEY` = the **private** key; ruleset bypass has **Deploy keys** |
| `open-prod-pr`: `GitHub Actions is not permitted to create or approve pull requests` | Repo setting off | **Settings → Actions → General** → ✅ Allow GitHub Actions to create and approve pull requests |
| Promotion PR: checks never start | PRs opened by the bot don't trigger workflows | Workflow 1 must have `push: branches: [promote-prod]` (the checks run on the branch push) |
| Can't approve your own PR | GitHub never allows it | Only the bot's promotion PRs need your approval. For your own PRs, admin bypass (lab only) |
| Staging `mysql-0` `Pending` | No `gp3` StorageClass yet | Create the prod app first (it creates `gp3`), then staging |
| Two backend versions forever | Old Helm Deployment still there | Task 5: `kubectl delete deployment backend -n three-tier` |

## Interview Questions

### Other Questions

**Q1. Walk me through your CI/CD pipeline.**
Developers push to a feature branch and open a PR. PR checks run tests, build the images, scan them with Trivy and render the Helm chart; nothing is pushed. `main` is protected, so merge needs green checks. On merge, CI builds the image once, tags it with the commit SHA, pushes it to ECR over OIDC and signs it with Cosign, then writes the tag into the staging values file. Argo CD deploys staging. CI also opens a promotion PR that puts the same tag into the prod values file; after CODEOWNERS approval, Argo CD deploys prod as an Argo Rollouts canary. Kyverno only admits signed images from our ECR.

**Q7. What branching strategy did you use, and why not a branch per environment?**
Trunk-based: short feature branches merged into a protected main through PRs. Environments are values files, not branches. Branch-per-environment drifts apart, causes merge conflicts and usually rebuilds the image per environment; with values files we build once and promote the exact same image.

**Q8. How do you promote from staging to production?**
CI opens a PR that changes only the image tag in `values-prod.yaml` to the tag already running in staging. CODEOWNERS makes the owner's approval required. Merge → Argo CD syncs prod → canary.

**Q9. How is `main` protected?**
A GitHub ruleset: PR required, required status check (`pr-checks`), code owner review for prod config, no force pushes, no deletion. Only the CI deploy key may bypass, to commit the staging tag.

**Q10. Why can't PR workflows push images or reach AWS?**
PR code isn't reviewed yet. The PR workflow has `contents: read` and no `id-token`, and the IAM trust policy only accepts OIDC tokens from `main`. So a PR can never push to ECR or touch AWS.

**Q2. Why GitOps instead of `kubectl apply` from CI?**
No cluster credentials in CI, Git as the audit log, drift is corrected automatically, and rollback is `git revert`.

**Q3. How does GitHub Actions access AWS without keys?**
OIDC: GitHub issues a signed token per run; IAM trusts GitHub's provider and checks `aud` and `sub` (repo + branch) before giving 1-hour credentials for a least-privilege role.

**Q4. Canary vs blue-green vs rolling?**
Rolling replaces Pods gradually; blue-green switches all traffic between two full versions; canary sends a small share first and increases it step by step with checks.

**Q5. What do prune and self-heal do in Argo CD?**
Prune deletes cluster objects removed from Git; self-heal reverts manual changes so the cluster always matches Git.

**Q6. Why tag images with the commit SHA?**
It's unique (needed with immutable tags), traceable to the exact code, and never ambiguous like `latest`.
