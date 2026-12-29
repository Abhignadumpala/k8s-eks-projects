# Step 06 — Troubleshooting

[⬅ Back to the Step 06 guide](./README.md)

Problems from the **real runs**. Each one: **Error → Why → Fix**.

| # | Problem | Task |
|---|---|---|
| 1 | [Backend stays `0/1` after the password change](#1-backend-stays-01-after-the-password-change) | 5 |
| 2 | [`AccessDenied` on `aws` commands in Task 7](#2-accessdenied-on-aws-commands-in-task-7) | 7 |

---

## 1. Backend stays `0/1` after the password change

**What I saw** (29 Dec 2026): ESO said `SecretSynced`, MySQL was `1/1`, but the backend never became ready:

```
backend-56dc6c54d8-q54p5    0/1     Running   0   3h25m
backend-56dc6c54d8-tshfq    0/1     Running   0   3h25m
mysql-0                     1/1     Running   0   98s
```

See why the Pod isn't ready:

```bash
kubectl describe pod -n three-tier -l app=backend
```

```
Started:      18:42:24                                              ← 3 hours before the new password
DB_PASSWORD:  <set to the key 'password' in secret 'mysql-secret'>  ← env var
Readiness probe failed: HTTP probe failed with statuscode: 503
```

**Why:**

| Fact | Result |
|---|---|
| The backend gets the password as an **env var** | It's read **only when the Pod starts**. The old Pods kept the **old** password |
| **Readiness** probe asks MySQL `SELECT 1` | Fails → `503` → `0/1`, no traffic |
| **Liveness** probe only asks "is the process alive?" | Passes → Kubernetes **never restarts** the Pod |
| The backend creates the `tasks` table only at startup | The new, empty database also needs a backend restart |

**Analogy 🔑:** the lock was changed, but the backend still holds the **old key**.

**Fix:** restart the backend so new Pods read the new password:

```bash
kubectl rollout restart deploy/backend -n three-tier
```

> ✅ New Pods were `1/1` in under a minute.

| Way to pick up a changed Secret | How |
|---|---|
| `kubectl rollout restart` | By hand, what we did |
| **Reloader** (Stakater) | Watches Secrets and restarts the Deployment for you |
| Mount the Secret as a **file** | The file updates by itself, but the app must re-read it |

> **Interview one-liner:** "A Secret used as an env var is read only at Pod start, so after rotating it I restart the Deployment, or let Reloader do it."

---

## 2. `AccessDenied` on `aws` commands in Task 7

**What I saw** (29 Dec 2026):

```
User: .../abhigna-prod-bastion-server-role-eks/... is not authorized to perform: eks:CreatePodIdentityAssociation
```

**Why:** the command ran on the **bastion**. Its role has only a few read permissions in AWS. The admin user is on the **laptop**.

| Prompt starts with | Where | Use it for |
|---|---|---|
| `ubuntu@ip-10-0-...` | 🖥️ Bastion | `kubectl`, `helm` |
| `sri-abhi@...` | 💻 Laptop | `terraform`, and `aws` commands that create or delete things |

**Fix:** run the same command on the laptop. Don't give the bastion more permissions: this is **least privilege** doing its job.
