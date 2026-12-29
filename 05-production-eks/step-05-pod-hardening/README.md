# Step 05 — Pod Hardening: Non-Root, Read-Only, No Extra Powers

[⬅ Back to the project overview](../README.md) · [⬅ Step 04](../step-04-rbac/README.md) · [Step 06 ➡](../step-06-pod-identity-secrets/README.md)

## What you will build in this step

You **prove** that every app container is locked down, and that the namespace **rejects** any Pod that isn't.

```
                    namespace three-tier  (Pod Security Standard: restricted)
 kubectl apply bad-root-pod.yaml ──► ❌ REJECTED: runAsUser 0, privileged, privilege escalation
 frontend / backend / mysql      ──► ✅ allowed: non-root, read-only filesystem, no capabilities
```

| Item | Value |
|---|---|
| Needs | Step 03 (app running) |
| Runs on | 🖥️ Bastion |
| New AWS resources | none (free) |
| Time | ~30 min |

---

# Part 1 — Understand (read first)

## 1.1 Concepts

### Why harden a Pod?

**Definition:** **hardening** = removing every power a container doesn't need, so a hacked app can do as little damage as possible.

- A container is **not** a virtual machine: it **shares the node's Linux kernel** with every other Pod.
- If it runs as **root** with extra powers and an attacker breaks into the app, they are **one step from the node**.
- From the node they can reach **every other Pod** on it.

**Analogy 🏨:** a hotel guest (container) gets a key to **their own room only**. Hardening means no master key (root), no tools to break walls (capabilities), and furniture bolted down (read-only filesystem).

```
Not hardened                                  Hardened
attacker ──► app (root, all powers) ──► node ❌   attacker ──► app (user 1000, no powers) ✗ stuck ✅
                                     └► other Pods
```

| | Default container | **Hardened (our Pods)** |
|---|---|---|
| Runs as | root ❌ | normal user (101 / 1000 / 999) ✅ |
| Can change its own files | Yes ❌ | No (read-only) ✅ |
| Special Linux powers | Some ❌ | None (drop ALL) ✅ |
| Attacker reaches the node | Easier ❌ | Much harder ✅ |

> **Interview one-liner:** "Containers share the node kernel, so we run them as non-root, read-only, with all capabilities dropped; a break-in then stays stuck inside the container."

### The settings, one by one

**Definition:** a **securityContext** is the part of the Pod YAML where these settings go. Some are set for the whole **Pod**, some per **container**.

| Setting | Where | What it does | Stops |
|---|---|---|---|
| `runAsNonRoot: true` | Pod | Kubernetes refuses to start the container as root | Root inside the container |
| `runAsUser / runAsGroup` | Pod | Runs as a fixed user ID (101 nginx, 1000 node, 999 mysql) | Unknown users |
| `fsGroup` | Pod | Mounted volumes get this group, so the app can write its own disk | Permission errors on EBS |
| `seccompProfile: RuntimeDefault` | Pod | Blocks ~50 dangerous Linux system calls | Kernel exploits |
| `allowPrivilegeEscalation: false` | Container | A process can never gain more rights (no `sudo`, no setuid) | Becoming root later |
| `readOnlyRootFilesystem: true` | Container | The container can't change its own files | Attackers installing tools or changing the app |
| `capabilities: drop: ["ALL"]` | Container | Removes every special Linux power (change network, mount, kill other processes...) | Abusing root-like powers |
| `automountServiceAccountToken: false` | ServiceAccount | No Kubernetes API token in the Pod (Step 04) | Token theft |

**Simple words for 3 tricky ones:**

| Word | Simple meaning | Analogy |
|---|---|---|
| **System call** | How a program asks the Linux kernel to do something (open file, start process) | Asking the reception desk |
| **seccomp** | A list of system calls the container is **not allowed** to make | Some requests the desk always refuses |
| **Capability** | One piece of root's power (e.g. `NET_ADMIN` = change the network) | One key from root's key ring |

### Read-only root filesystem: but apps need to write somewhere!

**Definition:** `readOnlyRootFilesystem: true` makes the whole container disk **read-only**. An **`emptyDir`** volume is a small, fresh, empty folder that **is** writable and disappears with the Pod.

- An attacker can't **download tools** or **change the app code**, because nothing can be written.
- But some apps must write small **temporary** files (nginx, Node.js).
- So we mount `emptyDir` **only** on those folders. Everything else stays read-only.

**Analogy 📓:** the app gets a **printed book** (can't be changed) plus a small **notepad** for scribbles. The notepad is thrown away when the Pod stops.

```
Container filesystem
/app, /etc, /usr ...   🔒 read-only   (attacker can't change anything)
/tmp                   ✏️ emptyDir    (temp files only, deleted with the Pod)
```

| App | Writable folders | Why |
|---|---|---|
| frontend (nginx) | `/tmp`, `/etc/nginx/conf.d` | nginx temp files; the config file made from the template at start |
| backend (Node.js) | `/tmp` | Node temp files |
| mysql | `/var/lib/mysql` (EBS), `/var/run/mysqld`, `/tmp`, `/var/lib/mysql-files` | Data, socket file, temp files |

> **Interview one-liner:** "We run with a read-only root filesystem and give apps small emptyDir volumes only where they must write, like /tmp."

### Pod Security Standards (PSS) and Pod Security Admission (PSA)

**Definition:** **PSS** = 3 ready-made security levels written by Kubernetes. **PSA** = the built-in checker that **enforces** a level on a namespace.

- You **label a namespace** with a level (e.g. `restricted`).
- Every new Pod in that namespace is **checked** before it starts.
- A Pod that breaks the rules (e.g. runs as root) is **rejected**.

**Analogy 🚪:** PSS is the **dress code** (casual / smart / formal). PSA is the **doorman** who checks it. Our namespace has the strictest dress code.

```
kubectl apply bad-pod (root) ──► PSA checks namespace label "restricted" ──► ❌ rejected
kubectl apply our Pod        ──► PSA checks                               ──► ✅ created
```

| Level | Meaning | Use for |
|---|---|---|
| `privileged` | No limits | System tools (CNI, CSI drivers) |
| `baseline` | Blocks the obvious dangers (privileged, host network) | Most legacy apps |
| `restricted` | **Strictest**: non-root, drop ALL, no escalation, seccomp | **Our app** ✅ |

| Label | Effect |
|---|---|
| `pod-security.kubernetes.io/enforce: restricted` | Bad Pods are **rejected** |
| `pod-security.kubernetes.io/warn: restricted` | `kubectl` prints a warning |
| `pod-security.kubernetes.io/audit: restricted` | Written to the audit log |
| `...-version: latest` | Use the rules of the current Kubernetes version |

| | PSA (this step) | **Kyverno** (Step 07) |
|---|---|---|
| Checks | Only security settings | Any rule you write |
| Example | "No root" | "Only images from our ECR", "must be signed" |
| Install | Built in ✅ | Extra tool |

> **Interview one-liner:** "Pod Security Admission enforces the Pod Security Standards per namespace with labels; we use `restricted`, so root or privileged Pods are rejected."

## 1.2 The code

### `helm/three-tier/templates/_helpers.tpl` (security snippets)

```yaml
{{- define "three-tier.podSecurity" -}}
securityContext:
  runAsNonRoot: true
  runAsUser: {{ .uid }}
  runAsGroup: {{ .uid }}
  fsGroup: {{ .uid }}
  seccompProfile:
    type: RuntimeDefault
{{- end -}}

{{- define "three-tier.containerSecurity" -}}
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
{{- end -}}
```

| Line | Explained |
|---|---|
| `define "three-tier.podSecurity"` | A reusable snippet; each template includes it with its own user ID |
| `{{ .uid }}` | 101 for frontend, 1000 for backend, 999 for mysql: the user each image is built for |
| the rest | See the settings table above |

**In simple steps:**
1. We write the security settings **once**, as 2 named snippets.
2. **`podSecurity`** (whole Pod): run as a **fixed non-root user**, give disks that user's group, block dangerous system calls.
3. **`containerSecurity`** (each container): no gaining extra rights, **read-only** filesystem, **drop all** Linux powers.
4. Every template pastes them in with `include`, so **all 3 tiers** get the same protection. Change one line here → every Pod changes.

### How the frontend uses them (`templates/frontend.yaml`)

```yaml
      {{- include "three-tier.podSecurity" (dict "uid" 101) | nindent 6 }}
      containers:
        - name: frontend
          {{- include "three-tier.containerSecurity" . | nindent 10 }}
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
            - { name: nginx-conf, mountPath: /etc/nginx/conf.d }
      volumes:
        - { name: tmp, emptyDir: {} }
        - { name: nginx-conf, emptyDir: {} }
```

| Line | Explained |
|---|---|
| `include ... (dict "uid" 101)` | Insert the pod snippet with user 101 |
| `nindent 6` | Put it on a new line, indented 6 spaces, so the YAML stays valid |
| `emptyDir: {}` | Small writable folders for nginx; the rest of the filesystem is read-only |

**In simple steps:**
1. Paste the **Pod** snippet with user **101** (nginx's user).
2. Paste the **container** snippet → the filesystem becomes read-only.
3. nginx must still write a little, so we mount **2 empty writable folders** (`/tmp`, `/etc/nginx/conf.d`).
4. Backend does the same with user **1000** and `/tmp`; mysql with user **999** and its own folders.

### `platform/k8s/namespace.yaml` (applied in Step 03)

```yaml
metadata:
  name: three-tier
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

**In simple steps:**
1. **`enforce: restricted`** → any Pod that breaks the strictest rules is **rejected**.
2. **`warn: restricted`** → `kubectl` also prints a warning, so you see why.
3. **`audit: restricted`** → it's written to the cluster's audit log.
4. **`enforce-version: latest`** → use the rules of the current Kubernetes version.

### `platform/k8s/bad-pod.yaml` (the test)

```yaml
      securityContext:
        runAsUser: 0                    # root ❌
        privileged: true                # full access to the node ❌
        allowPrivilegeEscalation: true  # ❌
```

`privileged: true` is the most dangerous setting: the container can see and change the **node** itself.

**In simple steps:**
1. A test Pod that **breaks every rule on purpose**: runs as root (user 0), privileged, allows escalation.
2. You apply it in Task 3 into `three-tier`.
3. Pod Security Admission checks the namespace label `restricted` → **rejects** it with a list of violations.
4. That proves the guard works. Nothing is created.

```
kubectl apply bad-pod.yaml ──► PSA: "restricted" ──► ❌ Error: runAsUser=0, privileged=true, ...
```

---

# Part 2 — 🛠️ Hands-On Lab: Let's Start

```
Task 1  Check who the containers run as     🖥️
Task 2  Prove the filesystem is read-only   🖥️
Task 3  Try a dangerous Pod (must fail)     🖥️
Task 4  Check the whole namespace           🖥️
```

---

## Task 1 — Check who the containers run as

📍 **Where:** 🖥️ Bastion

Which user does the frontend run as?

```bash
kubectl exec -n three-tier deploy/frontend -- id
```

Which user does the backend run as?

```bash
kubectl exec -n three-tier deploy/backend -- id
```

Which user does MySQL run as?

```bash
kubectl exec -n three-tier mysql-0 -- id
```

✅ **Check:**

| Pod | Expected |
|---|---|
| frontend | `uid=101(nginx) gid=101(nginx)` |
| backend | `uid=1000(node) gid=1000(node)` |
| mysql | `uid=999(mysql) gid=999(mysql)` |

Not one says `uid=0(root)`.

---

## Task 2 — Prove the filesystem is read-only

📍 **Where:** 🖥️ Bastion

Try to change the app's code folder (the root filesystem is read-only):

```bash
kubectl exec -n three-tier deploy/backend -- touch /app/hacked.js
```

> ✅ `touch: /app/hacked.js: Read-only file system`

Writing to `/tmp` is allowed (it's the emptyDir):

```bash
kubectl exec -n three-tier deploy/backend -- touch /tmp/ok.txt && echo "tmp is writable"
```

> ✅ `tmp is writable`

Check the capabilities of the process (all zeros = none):

```bash
kubectl exec -n three-tier deploy/backend -- grep Cap /proc/1/status
```

✅ **Check:** `CapEff: 0000000000000000`. The process has **no** special Linux powers.

---

## Task 3 — Try a dangerous Pod (must fail)

📍 **Where:** 🖥️ Bastion

Get the latest code on the bastion:

```bash
cd ~/k8s-eks-projects && git pull
```

Try to create a Pod that breaks the rules (runs as root, privileged):

```bash
kubectl apply -f ~/k8s-eks-projects/05-production-eks/platform/k8s/bad-pod.yaml
```

✅ **Check:** the Pod is **rejected**:

```
Error from server (Forbidden): error when creating "...bad-pod.yaml": pods "bad-root-pod" is forbidden:
violates PodSecurity "restricted:latest": privileged (container "shell" must not set securityContext.privileged=true),
allowPrivilegeEscalation != false ..., unrestricted capabilities ..., runAsNonRoot != true ..., runAsUser=0 ..., seccompProfile ...
```

> The error lists **every** rule the Pod breaks. Pod Security Admission is a "bouncer at the door": it checks before anything runs.

Check the bad Pod was never created:

```bash
kubectl get pod bad-root-pod -n three-tier
```

> ✅ `NotFound`: it was never created.

---

## Task 4 — Check the whole namespace

📍 **Where:** 🖥️ Bastion

Test with a dry run: would the running Pods pass `restricted`?

```bash
kubectl label --dry-run=server --overwrite ns three-tier pod-security.kubernetes.io/enforce=restricted
```

✅ **Check:** `namespace/three-tier not labeled (server dry run)`, with **no** warnings.

> **"not labeled" is not an error.** It means the label `enforce=restricted` is **already there** (Step 03 created the namespace with it), so nothing changes. The real proof: every app Pod was checked against `restricted` when it was created, and all of them were allowed in.
>
> On a namespace **without** the label, the same command prints `labeled (server dry run)`, plus `Warning: existing pods ... violate` for any Pod that would fail. Use it that way before you turn on `restricted` for an old namespace.

🎉 **Step 05 is done.**

---

## Common problems

| Symptom | Why | Fix |
|---|---|---|
| `bad-root-pod created` | Namespace labels missing | `kubectl apply -f platform/k8s/namespace.yaml` |
| A new app fails with `Read-only file system` in its logs | It writes somewhere we didn't allow | Find the folder in the error, add an `emptyDir` mount for it |
| `container has runAsNonRoot and image will run as root` | Image has no `USER` line | Add `USER` to the Dockerfile, or set `runAsUser` |
| `Permission denied` on a mounted volume | Volume owned by root | Set `fsGroup` to the app's group |

## Interview Questions

### Other Questions

**Q1. How do you harden a Pod?**
`runAsNonRoot`, a fixed `runAsUser`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, `seccompProfile: RuntimeDefault`, no automounted API token, plus resource limits.

**Q2. What are the Pod Security Standards?**
Three levels (`privileged`, `baseline`, `restricted`), enforced per namespace by Pod Security Admission through labels, in `enforce`, `warn` or `audit` mode.

**Q3. The app needs to write files but the filesystem is read-only. What do you do?**
Mount an `emptyDir` (or a PVC for data) only at the folders it really needs.

**Q4. Why is `privileged: true` dangerous?**
The container gets almost all access to the host: devices, kernel features, the node's filesystem. It's a container escape waiting to happen.

**Q5. PSA vs Kyverno?**
PSA is built in and checks the fixed security profiles. Kyverno adds custom rules: allowed registries, tags, signatures, required labels, and can also mutate or generate resources.

## 📝 Summary: what we did in Step 05 ✅

**One line:** proved that our Pods run **without root, without Linux powers and with a read-only filesystem**, and that the namespace **rejects** any Pod that breaks these rules.

```
Pod wants to start in three-tier
        │
        ▼
Pod Security Admission (label enforce=restricted)
        ├── bad-root-pod (root, privileged) ──► ❌ Forbidden, never created
        └── frontend / backend / mysql ───────► ✅ allowed
                 non-root · read-only disk · 0 capabilities
```

| Task | What we did | Result |
|---|---|---|
| 1 | Checked the user of each container with `id` | frontend `101`, backend `1000`, mysql `999`: nobody is root |
| 2 | Tried to write files and read the capabilities | `/app` read-only ❌, `/tmp` writable ✅, all capabilities `0` |
| 3 | Tried to create a privileged root Pod | **Forbidden**, with the 6 broken rules listed; the Pod doesn't exist |
| 4 | Dry run of the `restricted` label | `not labeled` = the label was already on |

### What I saw (29 Dec 2026)

```
touch: /app/hacked.js: Read-only file system
CapEff: 0000000000000000
pods "bad-root-pod" is forbidden: violates PodSecurity "restricted:latest": privileged, runAsUser=0, ...
```

➡️ Even if an attacker gets into the backend Pod, they are a normal user, can't change the app's code and have no special Linux powers.

**Interview line:** "I hardened every Pod with a non-root user, a read-only root filesystem, all capabilities dropped and the RuntimeDefault seccomp profile, and enforced it with Pod Security Admission at the `restricted` level. I tested it by trying to deploy a privileged root Pod, and the API server rejected it."
