# ShipFast — Kubernetes Nginx Deployment (Module 11 Assignment)

A production-style Nginx deployment on Kubernetes (`kind` v0.33.0, Kubernetes `v1.37.0`) demonstrating externalized configuration with ConfigMaps, secret management outside Git, declarative YAML hardened from a GitHub Copilot draft, Services, zero-downtime rolling updates/rollbacks, and systematic troubleshooting.

> **Security & Policy Checklist**
> - Zero real secret values or `.env` files committed to Git or shown in screenshots.
> - No `nginx:latest` (or any `:latest` tag) in final manifests — pinned to `nginx:1.27-alpine` (upgraded to `nginx:1.28-alpine` during Task 5).
> - Every resource (except the imperatively created `Secret` as instructed) is deployed declaratively with `kubectl apply -f`.

---

## Repository Layout

```text
k8s-nginx-assignment/
├── bonus/
│   └── kustomization.yaml          # Optional bonus: auto-reload via Kustomize hash
├── copilot/
│   └── prompts.md                  # Copilot prompts and review notes
├── manifests/
│   ├── namespace.yaml              # shipfast namespace
│   ├── configmap.yaml              # Key-value settings + custom index.html
│   ├── secret.example.yaml         # Placeholder template ONLY (real Secret untracked)
│   ├── deployment.copilot.yaml     # Raw Copilot draft (kept unedited for comparison)
│   ├── deployment.yaml             # Hardened 3-replica Deployment
│   └── service.yaml                # ClusterIP + NodePort (30080) Services
├── screenshots/
│   └── shipfast-live-page.png      # Live browser proof at http://localhost:30080/
├── kind-config.yaml                # Local kind cluster with NodePort 30080 mapped
├── .gitignore                      # Blocks real Secret YAML and .env files
└── README.md
```

---

## Cluster Setup

```powershell
kind create cluster --config kind-config.yaml --wait 120s
kubectl get nodes -o wide
```

```text
NAME                     STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   CONTAINER-RUNTIME
shipfast-control-plane   Ready    control-plane   31s   v1.37.0   172.29.0.2    <none>        containerd://2.3.4
```

---

## Task 1: Configuration without Rebuilding (ConfigMaps)

### Manifests & Commands

- Namespace: [`manifests/namespace.yaml`](manifests/namespace.yaml) (`shipfast`)
- ConfigMap: [`manifests/configmap.yaml`](manifests/configmap.yaml) (`shipfast-config`) holds both key-value pairs (`APP_ENV`, `APP_COLOR`, `APP_VERSION`, `WELCOME_MSG`) and a full `index.html` file.
- Injected into the container using **both** `envFrom` (`configMapRef`) and `env` (`configMapKeyRef` → `APP_WELCOME_MSG`).
- Mounted `index.html` as a read-only volume at `/usr/share/nginx/html` using `items` (without `subPath`, so kubelet can live-sync updates).

```powershell
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/configmap.yaml

# Verify env vars inside a running pod
kubectl exec -n shipfast shipfast-nginx-9bcf5bc48-69pzf -- sh -c 'env | grep -E "^(APP_|WELCOME_MSG)" | sort'
```

```text
APP_COLOR=blue
APP_ENV=production
APP_VERSION=1.0.0
APP_WELCOME_MSG=Welcome to ShipFast on Kubernetes!
WELCOME_MSG=Welcome to ShipFast on Kubernetes!
```

```powershell
# Verify custom HTML served by Nginx
kubectl exec -n shipfast shipfast-nginx-9bcf5bc48-69pzf -- sh -c 'wget -qO- http://localhost/ | head -n 10'
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ShipFast — Kubernetes Nginx</title>
```

### Question 1.1
**Change one value in the ConfigMap and apply it. Did the environment variable change inside the running pod? Did the mounted file change? Explain why the two behave differently, and show the command that makes the pods pick up the new environment value.**

- **Observed result:**
  - Before update: `ENV APP_COLOR=blue`, HTML text: `ConfigMap (volume mount)`.
  - After patching `APP_COLOR=green` and updating `index.html` text to `ConfigMap (live synced!)`:
    - **Environment variable (`APP_COLOR`):** did **NOT** change — remained `blue` inside the running pod.
    - **Mounted file (`/usr/share/nginx/html/index.html`):** **DID** change automatically after ~15 seconds (`ConfigMap (live synced!)`).
- **Why they behave differently:**
  - Environment variables are read once from the ConfigMap when the container process starts and are stored in that process's memory. Linux does not push updates to an already-running process's environment block.
  - Volume-mounted ConfigMaps (when **not** using `subPath`) are managed by `kubelet`, which periodically syncs the volume by writing a new timestamped directory and atomically flipping the `..data` symlink.
- **Command to make pods pick up the new environment value:**
  ```powershell
  kubectl rollout restart deployment/shipfast-nginx -n shipfast
  kubectl rollout status deployment/shipfast-nginx -n shipfast
  ```
  Verified output: `NEW POD ENV APP_COLOR=green`.

### Question 1.2
**A teammate wants to put `DB_PASSWORD` in this ConfigMap "because it's easier". Reply to them in 3–4 lines.**

> Please don't put `DB_PASSWORD` in a ConfigMap—ConfigMaps are designed for non-sensitive configuration and are stored and displayed in plain text everywhere (Git repos, `kubectl get -o yaml`, logs, and backups). Anyone with basic read access to the namespace or repository could steal the database credentials immediately. Let's store `DB_PASSWORD` in a Kubernetes `Secret` (never committed to Git, only `secret.example.yaml` with placeholders) and mount it read-only with strict permissions (`defaultMode: 0400`).

---

## Task 2: Secrets That Never Reach Git

### Implementation

- Template only committed: [`manifests/secret.example.yaml`](manifests/secret.example.yaml)
- Real secret YAML and `.env` files blocked in [`.gitignore`](.gitignore)
- Created imperatively in-cluster (values generated randomly in memory, never saved or printed):

```powershell
kubectl create secret generic shipfast-secret \
  --namespace shipfast \
  --from-literal=API_KEY='<your-api-key>' \
  --from-literal=DB_PASSWORD='<your-db-password>'
```

- `API_KEY` injected as an environment variable via `secretKeyRef`.
- `DB_PASSWORD` mounted as a read-only file at `/etc/secrets/DB_PASSWORD` with `defaultMode: 0400`.

### Masked Verification (no real secret values printed)

```powershell
kubectl exec -n shipfast $pod -- sh -c 'echo "API_KEY length: ${#API_KEY}, prefix: $(echo "$API_KEY" | cut -c1-2)***"'
kubectl exec -n shipfast $pod -- sh -c 'ls -la /etc/secrets/'
kubectl exec -n shipfast $pod -- sh -c 'pw=$(cat /etc/secrets/DB_PASSWORD); echo "DB_PASSWORD length: ${#pw}, prefix: $(echo "$pw" | cut -c1-2)***"'
```

```text
API_KEY length: 40, prefix: sf***
total 8
drwxrwxrwt    3 root     root           100 Jan  1 14:53 .
drwxr-xr-x    1 root     root          4096 Jan  1 14:53 ..
drwxr-xr-x    2 root     root            60 Jan  1 14:53 ..2027_01_01_14_53_14.2109300240
lrwxrwxrwx    1 root     root            32 Jan  1 14:53 ..data -> ..2027_01_01_14_53_14.2109300240
lrwxrwxrwx    1 root     root            18 Jan  1 14:53 DB_PASSWORD -> ..data/DB_PASSWORD
DB_PASSWORD length: 21, prefix: Sf***
```

```text
shipfast-secret  type=Opaque  keys={"API_KEY":"<base64-redacted>","DB_PASSWORD":"<base64-redacted>"}
```

### Question 2.1
**Run `kubectl get secret <name> -o yaml` and decode one value with `base64 -d`. Is a Kubernetes Secret encrypted? What does base64 actually protect against, and what two things would you add in production to keep secrets truly safe?**

- **Is it encrypted?** **No.** By default, Kubernetes Secrets are only **base64-encoded**, not encrypted. Anyone who can run `kubectl get secret shipfast-secret -n shipfast -o yaml` can trivially decode any value with `echo '<encoded>' | base64 -d`.
- **What does base64 protect against?** It is purely a text-safe encoding format so binary or special characters can safely travel in JSON/YAML manifests. It provides zero confidentiality—only minimal protection against casual shoulder-surfing.
- **Two things to add in production:**
  1. **Encryption at rest in etcd** (via Kubernetes `EncryptionConfiguration` backed by a KMS provider such as AWS KMS, GCP Cloud KMS, or Azure Key Vault) + strict **RBAC** limiting who can read Secrets.
  2. **External secret management** such as **External Secrets Operator (ESO)** or **HashiCorp Vault** (or **Sealed Secrets** for GitOps) so raw credentials never live in Git or manual commands.

### Question 2.2
**Compare injecting a secret as an environment variable versus mounting it as a file. Give one risk of each.**

- **Environment variable (`secretKeyRef`):**
  - *Risk:* Env vars are easily leaked in crash dumps, debug endpoints, child processes (which inherit the parent's environment), and `kubectl describe` / process listings (`/proc/<pid>/environ`). They also do not auto-update in a running pod.
- **Volume-mounted file (`/etc/secrets/DB_PASSWORD`):**
  - *Risk:* Any process or compromised dependency running inside the container with read access to that path can read the file contents (and backups/snapshots of ephemeral volumes could expose it if permissions aren't locked down). Always restrict with `readOnly: true` and `defaultMode: 0400`.

---

## Task 3: Deploy Nginx with Hand-Checked YAML & Copilot

- Copilot raw output: [`manifests/deployment.copilot.yaml`](manifests/deployment.copilot.yaml)
- Prompts & review log: [`copilot/prompts.md`](copilot/prompts.md)
- Final hardened Deployment: [`manifests/deployment.yaml`](manifests/deployment.yaml)

```powershell
# Server-side dry run on Copilot draft (fails validation)
kubectl apply --dry-run=server -f manifests/deployment.copilot.yaml
```

```text
The Deployment "nginx-deployment" is invalid: spec.template.metadata.labels: Invalid value: {"app":"nginx"}: `selector` does not match template `labels`
```

```powershell
# Server-side dry run on final hardened Deployment (passes)
kubectl apply --dry-run=server -f manifests/deployment.yaml
```

```text
deployment.apps/shipfast-nginx created (server dry run)
```

### Question 3.1
**List at least 3 things Copilot got wrong, missed, or made unsafe. How did you catch each one?**

1. **Unpinned image tag (`nginx:latest`)** — breaks reproducibility and violates the assignment policy. Caught during manual YAML review and fixed to `nginx:1.27-alpine`.
2. **Mismatched `selector.matchLabels` vs `template.metadata.labels`** (`app: shipfast-nginx` vs `app: nginx`) — causes Kubernetes to reject the Deployment. Caught via `kubectl apply --dry-run=server -f manifests/deployment.copilot.yaml`.
3. **Missing `namespace: shipfast`, CPU/memory `requests`/`limits`, `readinessProbe`, `livenessProbe`, and Secret integration** — caught by reviewing against the production hardening checklist and Task 1–3 requirements.

### Question 3.2
**Delete one pod with `kubectl delete pod`. What happened in the next 10 seconds, and which Kubernetes object made it happen?**

```powershell
kubectl delete pod -n shipfast shipfast-nginx-9bcf5bc48-69pzf --wait=false
kubectl get pods -n shipfast
```

```text
pod "shipfast-nginx-9bcf5bc48-69pzf" deleted from shipfast namespace
NAME                             READY   STATUS    RESTARTS   AGE
shipfast-nginx-9bcf5bc48-h2wd5   1/1     Running   0          37s
shipfast-nginx-9bcf5bc48-vqdrw   0/1     Running   0          3s
shipfast-nginx-9bcf5bc48-wrvp5   1/1     Running   0          37s
```

Within ~3 seconds, a brand-new replacement pod (`shipfast-nginx-9bcf5bc48-vqdrw`) was created and passed its readiness probe shortly after. The **`ReplicaSet`** controller (managed by the `Deployment`) continuously reconciles actual pod count against `replicas: 3` and immediately creates a replacement pod when one is deleted.

---

## Task 4: Expose Nginx with a Service

- Manifest: [`manifests/service.yaml`](manifests/service.yaml) (`shipfast-clusterip` and `shipfast-nodeport` on port `30080`)

### ClusterIP Verification (in-cluster)

```powershell
kubectl run tmp --rm -i --image=busybox:1.36 --restart=Never -n shipfast -- wget -qO- http://shipfast-clusterip | head -n 8
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ShipFast — Kubernetes Nginx</title>
```

### Endpoints & EndpointSlices

```powershell
kubectl get endpoints -n shipfast
kubectl get endpointslices -n shipfast -l kubernetes.io/service-name=shipfast-clusterip
```

```text
NAME                 ENDPOINTS                                   AGE
shipfast-clusterip   10.244.0.5:80,10.244.0.6:80,10.244.0.8:80   42s
shipfast-nodeport    10.244.0.5:80,10.244.0.6:80,10.244.0.8:80   42s

NAME                       ADDRESSTYPE   PORTS   ENDPOINTS                          AGE
shipfast-clusterip-xzh9n   IPv4          80      10.244.0.6,10.244.0.5,10.244.0.8   43s
```

### Live Browser Screenshot (`http://localhost:30080/`)

![ShipFast Web Platform live on Kubernetes](screenshots/shipfast-live-page.png)

### Question 4.1
**Change the Service's selector to a label no pod has, then apply it. What happens to the endpoints and to your browser?**

```powershell
kubectl patch service shipfast-nodeport -n shipfast --type merge -p '{"spec":{"selector":{"app.kubernetes.io/name":"nonexistent-app"}}}'
kubectl get endpoints shipfast-nodeport -n shipfast
curl.exe -s --max-time 3 -H "Connection: close" -o NUL -w "BROKEN SERVICE HTTP CODE: %{http_code}\n" http://localhost:30080/
```

```text
NAME                ENDPOINTS   AGE
shipfast-nodeport   <none>      2m55s
BROKEN SERVICE HTTP CODE: 000
```

- When the Service selector matches no pod labels, the EndpointSlice controller empties the Service's `ENDPOINTS` (`<none>`), so `kube-proxy` drops all backend routes and the browser cannot connect (`HTTP 000` / connection refused).
- A **Service** never tracks pods by name or IP directly; it uses its **selector** to match pod **labels**, and Kubernetes continuously populates **Endpoints / EndpointSlices** with the IPs of all *Ready* matching pods. Restoring `manifests/service.yaml` immediately repopulated all 3 pod IPs and returned `HTTP 200`.

---

## Task 5: Rolling Updates and Rollbacks

### RollingUpdate Strategy Chosen

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

- `maxUnavailable: 0` guarantees all **3** healthy pods remain available at every moment during a rollout (zero capacity drop).
- `maxSurge: 1` allows Kubernetes to spin up **1** extra new pod (4 total temporarily), wait for its `readinessProbe` to succeed, and only then terminate 1 old pod.

### Zero-Downtime Upgrade (`nginx:1.27-alpine` → `nginx:1.28-alpine`)

```powershell
kubectl set image deployment/shipfast-nginx nginx=nginx:1.28-alpine -n shipfast
kubectl annotate deployment/shipfast-nginx -n shipfast kubernetes.io/change-cause="Upgrade nginx from 1.27-alpine to 1.28-alpine" --overwrite
kubectl rollout status deployment/shipfast-nginx -n shipfast
```

Continuous curl loop summary during rollout:

```text
CURL LOOP SUMMARY: total=66, ok_200=65, failed=1
(The single non-200 occurred at loop startup right after restoring the Q4.1 selector; every request during the pod swap returned HTTP 200.)
```

Rollout history (3+ revisions):

```text
REVISION  CHANGE-CAUSE
1         Initial deployment with nginx:1.27-alpine, ConfigMap, Secret, probes, and resource limits
2         Initial deployment with nginx:1.27-alpine, ConfigMap, Secret, probes, and resource limits
3         Upgrade nginx from 1.27-alpine to 1.28-alpine
```

### Question 5.1 (Break it on purpose)
**Deploy `nginx:1.99-doesnotexist`. What did `kubectl get pods` show? Did the old pods keep serving traffic? Why did `maxUnavailable` matter here?**

```text
NAME                              READY   STATUS         RESTARTS   AGE
shipfast-nginx-5fd94646f4-kcv86   1/1     Running        0          70s
shipfast-nginx-5fd94646f4-mcr8f   1/1     Running        0          33s
shipfast-nginx-5fd94646f4-pfhkk   1/1     Running        0          25s
shipfast-nginx-6c98747cc6-ptj9k   0/1     ErrImagePull   0          16s
SITE DURING BROKEN ROLLOUT HTTP CODE: 200
```

- All 3 old healthy pods (`5fd94646f4-*`) stayed `1/1 Running` and kept serving `HTTP 200`. Only the 1 surge pod (`ptj9k`) failed with `ErrImagePull`.
- Because `maxUnavailable: 0`, Kubernetes refused to terminate any existing healthy pod until the new pod became Ready—completely protecting users from a bad image release.

### Question 5.2
**Roll back using only `kubectl rollout undo`, first to previous revision, then `--to-revision`. Why should you fix the manifest in Git after a rollback?**

Before undo:
```text
REVISION  CHANGE-CAUSE
1         Initial deployment with nginx:1.27-alpine, ConfigMap, Secret, probes, and resource limits
2         Initial deployment with nginx:1.27-alpine, ConfigMap, Secret, probes, and resource limits
3         Upgrade nginx from 1.27-alpine to 1.28-alpine
4         Broken release: nginx:1.99-doesnotexist
```

After `kubectl rollout undo deployment/shipfast-nginx -n shipfast` (moves rev 3 → rev 5):
```text
REVISION  CHANGE-CAUSE
1         Initial deployment with nginx:1.27-alpine, ConfigMap, Secret, probes, and resource limits
2         Initial deployment with nginx:1.27-alpine, ConfigMap, Secret, probes, and resource limits
4         Broken release: nginx:1.99-doesnotexist
5         Upgrade nginx from 1.27-alpine to 1.28-alpine
```

After `kubectl rollout undo deployment/shipfast-nginx -n shipfast --to-revision=1` (moves rev 1 → rev 6, image `nginx:1.27-alpine`):
```text
REVISION  CHANGE-CAUSE
2         Initial deployment with nginx:1.27-alpine, ConfigMap, Secret, probes, and resource limits
4         Broken release: nginx:1.99-doesnotexist
5         Upgrade nginx from 1.27-alpine to 1.28-alpine
6         Initial deployment with nginx:1.27-alpine, ConfigMap, Secret, probes, and resource limits
```

- **Why fix Git after a rollback:** `kubectl rollout undo` only changes live cluster state—it does **not** update your YAML manifest or `kubectl.kubernetes.io/last-applied-configuration`. The next `kubectl apply` or GitOps sync would immediately re-deploy the broken version!

---

## Task 6: Inspect, Debug and Fix

| Problem | Symptom | Commands used | Root cause | Fix |
| --- | --- | --- | --- | --- |
| 1. Non-existent image tag (`nginx:1.99-doesnotexist`) | `0/1 ImagePullBackOff` / `ErrImagePull` | `kubectl get pods -n shipfast`, `kubectl describe pod <pod> -n shipfast` | Registry returned `not found` for `docker.io/library/nginx:1.99-doesnotexist`. | Restored pinned valid tag `nginx:1.27-alpine` in `manifests/deployment.yaml` and applied. |
| 2. Missing ConfigMap key (`NON_EXISTENT_KEY`) | `0/1 CreateContainerConfigError` | `kubectl get pods -n shipfast`, `kubectl describe pod <pod> -n shipfast` | `kubelet` reported `couldn't find key NON_EXISTENT_KEY in ConfigMap shipfast/shipfast-config` (`optional: false`). | Removed invalid key reference via `kubectl replace -f manifests/deployment.yaml`. |
| 3. Wrong `livenessProbe` path (`/nonexistent-healthz`) | `0/1 CrashLoopBackOff`, `RESTARTS: 3 (3s ago)` | `kubectl get pods -n shipfast`, `kubectl describe pod <pod> -n shipfast`, `kubectl logs <pod> -n shipfast --previous` | HTTP probe returned `404`; kubelet repeatedly killed and restarted the container (`signal 29/17`, Nginx exit). | Restored `livenessProbe.httpGet.path: /` on port `http` (`80`) and replaced Deployment. |
| 4. CPU request larger than node capacity (`cpu: "100"`) | `0/1 Pending` | `kubectl get pods -n shipfast`, `kubectl describe pod <pod> -n shipfast` | Scheduler reported `FailedScheduling: 0/1 nodes are available: 1 Insufficient cpu`. | Restored realistic requests/limits (`50m`/`64Mi` requests, `200m`/`128Mi` limits) and replaced Deployment. |

### Question 6.1
**A pod is in `CrashLoopBackOff` and `kubectl logs` shows nothing useful. List, in order, the next three commands you would run and what you would look for in each.**

1. `kubectl logs <pod> -n shipfast --previous` — view logs from the *previous* crashed container instance before it restarted (current logs are often empty right after a restart).
2. `kubectl describe pod <pod> -n shipfast` — inspect `Last State`, `Exit Code` (e.g., `137` for OOMKill/SIGKILL, `1` for app error), `Restart Count`, and the `Events` section (such as failed `livenessProbe` or volume mount errors).
3. `kubectl get events -n shipfast --sort-by=.lastTimestamp` — view namespace-wide chronological events to spot external issues (node pressure, eviction, ConfigMap/Secret changes, or scheduling problems).

### Question 6.2
**What is the difference between `kubectl describe pod` and `kubectl logs`? When is each one the right tool?**

- `kubectl describe pod` shows **Kubernetes control-plane and kubelet state**: spec, labels, node placement, resource requests/limits, container statuses/exit codes, probes, volumes, and cluster **Events**. Use it when a pod won't start (`Pending`, `ImagePullBackOff`, `CreateContainerConfigError`) or is being killed by probes/OOM.
- `kubectl logs` shows **application stdout/stderr** written by the process running inside the container. Use it when the container starts running and crashes or misbehaves due to an application-level error, bad config value, or HTTP failure.

---

## Bonus: Auto-Reload on ConfigMap Change

See [`bonus/kustomization.yaml`](bonus/kustomization.yaml) and [`bonus/index.html`](bonus/index.html). Kustomize's `configMapGenerator` appends a content hash to the ConfigMap name (`shipfast-config-<hash>`). Whenever `index.html` or a literal value changes, the hash changes, causing Kubernetes to automatically perform a zero-downtime rolling update so **environment variables** and files both refresh automatically.

Verified output:

```powershell
kubectl kustomize --load-restrictor=LoadRestrictionsNone bonus/ | Select-String -Pattern "name: shipfast-config-"
```

```text
  name: shipfast-config-9d4dttcf4m
              name: shipfast-config-9d4dttcf4m
            name: shipfast-config-9d4dttcf4m
          name: shipfast-config-9d4dttcf4m
```

Apply with:

```powershell
kubectl kustomize --load-restrictor=LoadRestrictionsNone bonus/ | kubectl apply -f -
```

---

## Final Healthy Cluster State

```text
NAME                                 READY   STATUS    RESTARTS   AGE     IP            NODE
pod/shipfast-nginx-9bcf5bc48-48lm2   1/1     Running   0          5m42s   10.244.0.19   shipfast-control-plane
pod/shipfast-nginx-9bcf5bc48-kn86x   1/1     Running   0          5m56s   10.244.0.17   shipfast-control-plane
pod/shipfast-nginx-9bcf5bc48-wnpbg   1/1     Running   0          5m49s   10.244.0.18   shipfast-control-plane

NAME                         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
service/shipfast-clusterip   ClusterIP   10.96.219.69   <none>        80/TCP         10m
service/shipfast-nodeport    NodePort    10.96.63.214   <none>        80:30080/TCP   10m

NAME                             READY   UP-TO-DATE   AVAILABLE   AGE   IMAGES
deployment.apps/shipfast-nginx   3/3     3            3           10m   nginx:1.27-alpine
```
