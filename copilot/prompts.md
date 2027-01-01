# GitHub Copilot Prompts Log

## Prompt 1 — Initial Deployment Draft
> Create a Kubernetes Deployment manifest for Nginx with 3 replicas. Mount the ConfigMap `shipfast-config` to serve a custom `index.html`, and load environment variables from it.

Raw output saved to: [`manifests/deployment.copilot.yaml`](../manifests/deployment.copilot.yaml)

## Issues Found During Manual Review
1. **Unpinned image tag (`nginx:latest`)** — violates reproducibility and assignment policy. Fixed to `nginx:1.27-alpine`.
2. **Mismatched selector and pod template labels** — `selector.matchLabels` used `app: shipfast-nginx` while `template.metadata.labels` used `app: nginx`, which causes `kubectl apply` to fail validation. Aligned both to `app.kubernetes.io/name: shipfast-nginx` and added `app.kubernetes.io/version` and `app.kubernetes.io/part-of`.
3. **Missing `namespace: shipfast`** — resources would have landed in the `default` namespace instead of `shipfast`.
4. **Missing CPU/memory `requests` and `limits`** — risked noisy-neighbor issues and prevented Kubernetes scheduler from placing pods safely.
5. **Missing `readinessProbe` and `livenessProbe`** — Kubernetes could not detect unhealthy containers or avoid sending traffic to pods not yet ready.
6. **Missing explicit `RollingUpdate` strategy** — did not enforce zero-downtime defaults (`maxSurge: 1`, `maxUnavailable: 0`).
7. **Missing Secret integration (`API_KEY` via `secretKeyRef`, `DB_PASSWORD` mounted read-only at `/etc/secrets/` with `defaultMode: 0400`)** and missing `configMapKeyRef` for individual env vars.
8. **Mounted entire ConfigMap without `items`**, which would expose non-HTML config keys (`APP_ENV`, `APP_COLOR`, etc.) inside `/usr/share/nginx/html/`. Fixed by specifying `items: [{ key: index.html, path: index.html }]` on the volume (intentionally avoiding `subPath` so Kubernetes can automatically sync updated ConfigMap files into running pods).
