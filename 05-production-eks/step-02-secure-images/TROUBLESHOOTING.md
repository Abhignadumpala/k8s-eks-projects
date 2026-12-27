# Step 02 — Troubleshooting

[⬅ Back to the Step 02 guide](./README.md)

Every problem from the **real run (22 Nov 2026)**, plus other common errors. Each one: **Error → Why → Fix**.

| # | Problem | Task |
|---|---|---|
| 1 | [`group 'docker' does not exist`](#1-group-docker-does-not-exist) | 1 |
| 2 | [Laptop froze on the first `compose up --build`](#2-laptop-froze-on-the-first-compose-up---build) | 3 |
| 3 | [Trivy: backend 6 HIGH inside npm](#3-trivy-backend-6-high-inside-npm) | 5 |
| 4 | [Trivy: frontend 5 CRITICAL + 15 HIGH](#4-trivy-frontend-5-critical--15-high) | 5 |
| 5 | [ECR: `ScanNotFoundException`](#5-ecr-scannotfoundexception) | 6 |
| 6 | [ECR finds CRITICAL/HIGH that Trivy passed](#6-ecr-finds-criticalhigh-that-trivy-passed) | 6 |
| 7 | [`cosign sign`: `401 Unauthorized`](#7-cosign-sign-401-unauthorized) | 8 |
| 8 | [Trivy: frontend 6 HIGH in `libxml2` (old cached layer, 28 Nov rerun)](#8-trivy-frontend-6-high-in-libxml2-old-cached-layer) | 5 |
| 9 | [Trivy: backend 13 HIGH + `mysql2`, frontend 13 HIGH (26 Dec rerun)](#9-trivy-backend-13-high-alpine--1-high-in-mysql2-frontend-13-high) | 5 |
| 10 | [`cosign sign`: `DENIED: Your authorization token has expired` (27 Dec)](#10-cosign-sign-denied-your-authorization-token-has-expired) | 8 |
| — | [Other common errors](#other-common-errors) | — |

---

## 1. `group 'docker' does not exist`

**Error** (Task 1, `sudo usermod -aG docker $USER`):
```
usermod: group 'docker' does not exist
```

**Why:** Docker was installed as a **snap** (`which docker` → `/snap/bin/docker`). Snap doesn't create the `docker` group.

**Fix:** create the group, add your user, restart the snap, reload your groups:

```bash
sudo addgroup --system docker && sudo usermod -aG docker $USER
```

```bash
sudo snap disable docker && sudo snap enable docker
```

```bash
exec su -l $USER
```

> No new user is created: we create the `docker` **group** and add **your existing user** to it, so docker runs **without sudo**. Check with `groups`.

---

## 2. Laptop froze on the first `compose up --build`

**Why:** the first run downloads MySQL and builds both images at the same time: heavy for the laptop.

**Fix:** hard reboot, then run it again (cached layers make it fast). Restart snap Docker with:

```bash
sudo snap restart docker
```

> Snap Docker has no `docker.service`, so `systemctl restart docker` doesn't work.

---

## 3. Trivy: backend 6 HIGH inside npm

**Error** (Task 5):
```
usr/local/lib/node_modules/npm/node_modules/brace-expansion   HIGH  (2)
usr/local/lib/node_modules/npm/node_modules/undici            HIGH  (4)
```

**Why:** the CVEs are in **npm itself**, which comes inside `node:24-alpine`. My app's libraries (`app/node_modules`) were clean. npm is only needed to **install** packages; the app **runs** with `node` alone.

**Fix:** delete npm, npx, yarn and corepack after `npm ci` (in `app/backend/Dockerfile`, before `USER node`):

```dockerfile
RUN rm -rf /usr/local/lib/node_modules /opt/yarn-* /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/yarn /usr/local/bin/yarnpkg /usr/local/bin/corepack
```

**Better fix (now in the Dockerfile):** a **multi-stage build**. Stage 1 runs `npm ci`; stage 2 (`alpine:3.24`) copies only the `node` binary and `/app`, so npm is never in the shipped image. 0 HIGH/CRITICAL, 274 MB → 225 MB.

**Result:** backend Trivy → `0`.

> Lesson: fewer tools in the image = fewer CVEs.

---

## 4. Trivy: frontend 5 CRITICAL + 15 HIGH

**Error** (Task 5): CVEs in `nginx 1.30.6`, `curl`, `brotli-libs`.

**Why:** the newest `nginx-unprivileged:1.30-alpine` still had nginx **1.30.6**; the fix needs **1.30.7**, not released as an image yet. Some Alpine packages were also old.

| Tried | Result |
|---|---|
| `docker build --pull` (newest `1.30-alpine`) | ❌ still 20 |
| + `apk upgrade` | ❌ still 6 (nginx itself) |
| **`1.31-alpine` (mainline 1.31.7) + `apk upgrade`** | ✅ **0**, page loads, runs as uid 101 |

**Fix** (`app/frontend/Dockerfile`):

```dockerfile
FROM nginxinc/nginx-unprivileged:1.31-alpine

USER root
RUN apk upgrade --no-cache
USER 101
```

**Result:** frontend Trivy → `0`.

---

## 5. ECR: `ScanNotFoundException`

**Error** (Task 6):
```
ScanNotFoundException: Image scan does not exist for the image with '{imageDigest:'null', imageTag:'v1'}'
```

**Why:** Docker 29 pushed `v1` as an **image index** (a list pointing to the real image + a build-info attestation). ECR scans only the real image inside, not the list, so a scan "by tag" finds nothing.

**Fix:** build without the attestation, so `v1` is a plain image:

```bash
docker build --provenance=false -t $ECR/prod-backend:v1 ./backend
```

> Empty output from `describe-image-scan-findings` = scan **complete with 0 findings** (clean).

---

## 6. ECR finds CRITICAL/HIGH that Trivy passed

**Error** (Task 6, ECR scan of backend): `CRITICAL: 1, HIGH: 4` (zlib `1.3.2-r1`, openssl `3.5.9-r0`), but Trivy said `0`.

**Why:** both found the **same CVEs**, but rate them differently:

| CVE in | Trivy (Alpine's rating) | ECR (NVD's rating) | Fixed in |
|---|---|---|---|
| zlib | MEDIUM | **CRITICAL** | `1.4-r0` |
| openssl | LOW / MEDIUM | HIGH | `3.5.9-r1` |

Our Trivy gate blocks only HIGH/CRITICAL, so it let them through.

**Fix:**

1. Add to `app/backend/Dockerfile`, right after `FROM`:
   ```dockerfile
   RUN apk upgrade --no-cache
   ```
2. `v1` is **immutable**, so it can't be overwritten. Nothing used it yet, so re-create the empty repos (💻 in `terraform`):
   ```bash
   terraform destroy -target=aws_ecr_repository.app
   ```
   ```bash
   terraform apply -target=aws_ecr_repository.app
   ```
3. Rebuild (Task 4), scan (Task 5), push (Task 6).

**Result:** ECR scan `0` for both images.

> 💡 In a real company you **don't delete** a pushed tag: push the fix as `v2`.
> Lesson: two scanners (Trivy before push + ECR after push) catch more than one = **defence in depth**.

---

## 7. `cosign sign`: `401 Unauthorized`

**Error** (Task 8):
```
GET https://<account>.dkr.ecr.eu-north-1.amazonaws.com/v2/prod-backend/manifests/sha256:...: unexpected status code 401 Unauthorized
```

**Why:** cosign reuses Docker's login from `~/.docker/config.json`. **Snap Docker** saves it in `~/snap/docker/current/.docker/config.json`, so cosign had no login.

**Fix:** log cosign in to ECR itself:

```bash
aws ecr get-login-password --region eu-north-1 | cosign login --username AWS --password-stdin $ECR
```

> Also happens after **12 hours** (the ECR token expires): run it again.

---

## 8. Trivy: frontend 6 HIGH in `libxml2` (old cached layer)

**What I saw** (rebuild in the new account, a week after the first build):

```
Total: 6 (HIGH: 6, CRITICAL: 0)
libxml2   CVE-2026-11979 ...   2.13.9-r3   fixed in 2.13.9-r5
```

and in the build output:

```
=> CACHED [2/4] RUN apk upgrade --no-cache
```

**Why:** the Dockerfile already runs `apk upgrade`, but Docker **reused the cached layer** from the old build. The `libxml2` fixes came out after that, so the image still had the old version.

**Fix:** rebuild without the cache, so `apk upgrade` really runs again:

```bash
docker build --no-cache --pull --provenance=false -t $ECR/prod-frontend:v1 ./frontend
```

> ✅ Trivy `Total: 0`, exit code `0`.

**Lesson:** the Docker cache can hide new security fixes. CI builds images fresh (Step 10), and real teams rebuild images on a schedule.

---

## 9. Trivy: backend 13 HIGH (Alpine) + 1 HIGH in `mysql2`, frontend 13 HIGH

**What I saw** (rebuild one month later, 2026-12-26):

```
prod-backend:v1 (alpine 3.24.4)   Total: 13 (HIGH: 13)   busybox 1.37.0-r31 → fixed 1.37.0-r35, libssl3/libcrypto3 3.5.9-r1 → 3.5.10-r0
Node.js (node-pkg)                Total: 1  (HIGH: 1)    mysql2 3.24.6 → fixed 3.25.0 (SQL injection, CVE-2026-139877)
prod-frontend:v1 (alpine 3.24.2)  Total: 13 (HIGH: 13)   same busybox + openssl CVEs
```

**Why:** 2 different causes.

| Finding | Type (section header) | Cause |
|---|---|---|
| busybox, openssl | OS package (`alpine`) | `CACHED` `apk upgrade` layer from last month (same as #8) |
| mysql2 | App library (`node-pkg`) | `package-lock.json` pinned the old version |

**Fix:**

Upgrade the library inside `app/backend` (updates `package.json` + `package-lock.json`):

```bash
npm install mysql2@^3.25.0
```

Rebuild both images without the cache:

```bash
docker build --no-cache --pull --provenance=false -t $ECR/prod-backend:v1 ./backend
docker build --no-cache --pull --provenance=false -t $ECR/prod-frontend:v1 ./frontend
```

> ✅ Lock file has `mysql2 3.27.0`, Trivy exit code `0` for both, ECR scan `{}` (no findings).

**Lesson:** read the section header first: OS package → rebuild from a patched base, app library → bump the version in the lock file.

---

## 10. `cosign sign`: `DENIED: Your authorization token has expired`

**What I saw** (27 Dec 2026, signing backend `v2` the day after `cosign login`):

```
GET https://<account>.dkr.ecr.eu-north-1.amazonaws.com/v2/prod-backend/manifests/sha256:b37a...: DENIED: Your authorization token has expired. Reauthenticate and try again.
```

**Why:** the cosign login in `~/.docker/config.json` was ~16 h old (ECR tokens last **12 h**). Today's `docker login` refreshed only the **snap** file (`~/snap/docker/.../config.json`), which cosign doesn't read.

**Fix:** log cosign in again, then sign:

```bash
aws ecr get-login-password --region eu-north-1 | cosign login --username AWS --password-stdin $ECR
```

> ✅ `cosign sign` → `Pushing signature to: ...`, `cosign verify` → OK.

**Lesson:** at the start of each session log in **both** tools: `docker login` and `cosign login`.

---

## Other common errors

| Error | Why | Fix |
|---|---|---|
| `permission denied ... docker.sock` | User not in the `docker` group | Task 1 (and [#1](#1-group-docker-does-not-exist) for snap Docker) |
| `no basic auth credentials` / `denied` on push | Docker not logged in to ECR, or the 12-hour token expired | Repeat the `docker login` in Task 6 |
| `name unknown: The repository with name 'prod-backend' does not exist` | ECR repos don't exist (destroyed) | `terraform apply -target=aws_ecr_repository.app` (in `terraform`) |
| `tag invalid ... already exists` | IMMUTABLE tags: `v1` is taken by a different image | Use a new tag: `v2` |
| Trivy `exit code 1` | HIGH/CRITICAL CVE with a fix | Rebuild with `--no-cache --pull` (fresh `apk upgrade`, newer base); see [#8](#8-trivy-frontend-6-high-in-libxml2-old-cached-layer), [#3](#3-trivy-backend-6-high-inside-npm), [#4](#4-trivy-frontend-5-critical--15-high) |
| `$ECR` is empty / `invalid reference format` | New terminal: variables are gone | `export ECR=$(aws sts get-caller-identity --query Account --output text).dkr.ecr.eu-north-1.amazonaws.com` |
| `cosign sign` error about an existing tag `sha256-....sig` | Signing the same digest twice in an IMMUTABLE repo (old signature format) | It is already signed: run `cosign verify` |

---

[⬅ Back to the Step 02 guide](./README.md)
