# Step 03 — Troubleshooting

[⬅ Back to the Step 03 guide](./README.md)

Problems from the **real runs**. Each one: **Error → Why → Fix**.

| # | Problem | Task |
|---|---|---|
| 1 | [Backend `0/1`: `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED`](#1-backend-01-public_key_retrieval_not_allowed) | 5 |

---

## 1. Backend `0/1`: `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED`

**What I saw** (27 Dec 2026, after the mysql2 security upgrade in Step 02):

```
backend-56dc6c54d8-tmsm9    0/1     Running   0   94s
mysql-0                     1/1     Running   0   34s
```

```bash
kubectl logs -n three-tier deploy/backend --tail=20
```

```
DB not ready (PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED), retry 30/30 in 5s...
DB still not reachable; API stays up, /api/ready will return 503
```

**Why:**

| Fact | |
|---|---|
| MySQL 8.4 logs users in with `caching_sha2_password` | It needs a **secure channel** (TLS), or the client must ask MySQL for its RSA public key |
| mysql2 **≥ 3.25** (the version that fixed the Step 02 CVE) | Refuses to fetch that key over plain TCP, because a man-in-the-middle could swap the key and steal the password |
| Our backend connected **without TLS** | → login fails → `/api/ready` returns 503 → readiness probe fails → `0/1` |

> Running ≠ Ready: the process was alive (`/api/health` OK), but the readiness probe kept traffic away because the DB check failed.

**Fix:** connect to MySQL over **TLS** (`app/backend/server.js`):

```js
const pool = mysql.createPool({
  // ...host, user, password, database...
  ssl: { rejectUnauthorized: false },   // TLS on; MySQL's cert is self-signed, so not verified
});
```

| Option | Safe? | Used |
|---|---|---|
| `ssl: {...}` (TLS) | ✅ Password and data encrypted | ✅ **Our fix** |
| `allowPublicKeyRetrieval: true` | ⚠️ Accepts the man-in-the-middle risk | ❌ |
| `serverPublicKey: <pem>` | ✅ But you must copy MySQL's key into the app | ❌ More work |
| Managed DB (RDS) + its CA bundle | ✅✅ Full certificate check | Real prod |

The `v1` tag is **immutable** in ECR, so the fix ships as a new image **`v2`**:

Build, scan, push and sign `v2` on the laptop (same commands as Step 02, tag `v2`), then roll it out on the bastion:

```bash
helm upgrade three-tier ./helm/three-tier -n three-tier --reuse-values --set backend.image.tag=v2
```

> ✅ Both backend Pods `1/1`, logs show `DB ready, table 'tasks' exists`.

**Lesson:** a security upgrade can change defaults. Read the error code in the logs, reproduce it locally (MySQL 8.4 in Docker), fix it, then ship a **new tag**: never overwrite an image.
