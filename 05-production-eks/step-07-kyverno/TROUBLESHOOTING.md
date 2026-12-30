# Step 07 — Troubleshooting

[⬅ Back to the Step 07 guide](./README.md)

Problems from the **real run** (30 Dec 2026). Each one: **Problem → Why → Fix**.

| # | Problem | Task |
|---|---|---|
| 1 | [Public key pasted with one extra space](#1-public-key-pasted-with-one-extra-space) | 5 |
| 2 | [Policy reports show `ERROR 1`](#2-policy-reports-show-error-1) | 6 |
| 3 | [Policy still there after the clean-up](#3-policy-still-there-after-the-clean-up) | 7 |

---

## 1. Public key pasted with one extra space

**What I saw:** in `git diff`, the two key lines started one space further right than the `BEGIN` / `END` lines.

**Why:** the key is inside a YAML block (`data: |`), where extra spaces become **part of the key text**.

**Fix:** make all 4 lines start at the same column, then check:

```bash
grep -A3 'BEGIN PUBLIC KEY' ~/k8s-eks-projects/05-production-eks/platform/policies/verify-image-signatures.yaml
```

---

## 2. Policy reports show `ERROR 1`

**What I saw:** `FAIL` was 0, but every Pod with an ECR image had `ERROR 1`. The reports controller got `401 Unauthorized` from ECR.

**Why:**

| Kyverno part | Job | ECR access |
|---|---|---|
| Admission controller | Allows or blocks new Pods | ✅ Has the role from Task 1 |
| Reports controller | Re-checks running Pods and writes the reports | ❌ No role |

**Blocking still works:** the unsigned image was denied and the signed one was allowed.

**Fix (not applied yet):** add a second Pod Identity association, for the ServiceAccount `kyverno-reports-controller`, with the same role.

---

## 3. Policy still there after the clean-up

**What I saw:** `policy-lab-guardrails` was still listed after the clean-up command.

**Why:** deleting a namespace takes a while. I pressed **Ctrl+C**, so the second half of the command (after `&&`) never ran.

**Fix:** delete the policy by itself:

```bash
kubectl delete validatingpolicy policy-lab-guardrails
```
