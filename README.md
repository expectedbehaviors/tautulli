# Tautulli Helm Chart

Baseline Helm chart for [Tautulli](https://github.com/Tautulli/Tautulli) (Plex statistics and monitoring). Uses the [bjw-s app-template](https://github.com/bjw-s/helm-charts).

## Subcharts

| Subchart | Source | Values prefix | Description |
|----------|--------|---------------|-------------|
| **tautulli** (app-template) | [bjw-s helm-charts](https://github.com/bjw-s/helm-charts) | `tautulli.*` | Deployment, persistence, ingress, probes on `/status`. |

## Chart contents

- **App:** Tautulli (`ghcr.io/tautulli/tautulli`) on port 8181.
- **Persistence:** Config PVC (`/config`); cache and logs use `emptyDir`.
- **Ingress:** Single host placeholder (`tautulli.example.com`); protect with OIDC at ingress (oauth2-proxy or nginx auth).

## Prerequisites

- **Plex server** reachable from the cluster (configure in Tautulli UI after install).
- **PVC** or `existingClaim` for config if you do not use the default chart-created PVC.

## Key values

| Area | Where | What to set |
|------|--------|-------------|
| Ingress | `tautulli.ingress.main.hosts` | Your domain and TLS secret. |
| TZ | `tautulli.controllers.main.containers.main.env.TZ` | Your timezone. |
| Config PVC | `tautulli.persistence.config` | `size`, `storageClass`, or `existingClaim`. |
| Plex UID/GID | `tautulli.defaultPodOptions.securityContext` | Default `568` (Plex ecosystem); adjust if needed. |

## Install

**From this repo:**

```bash
helm dependency update .
helm install tautulli . -f my-values.yaml -n tautulli --create-namespace
```

**From Helm repo (expectedbehaviors):**

```bash
helm repo add tautulli https://expectedbehaviors.github.io/tautulli
helm install tautulli tautulli/tautulli -f my-values.yaml -n tautulli --create-namespace
```

## Render & validation

```bash
helm dependency update . && helm template tautulli . -f values.yaml -n tautulli
```

## Argo CD

Point your Application at this repo (path: `.`) and pass your own values (domain, persistence, TZ). Namespace typically `tautulli` or `media`.

## Support this project

I build tools to get the best homelab experience I can from what's available and to grow as a programmer along the way. If you'd like to contribute, donations go toward homelab operating costs and subscriptions that keep this tooling maintained. Optional and appreciated.

[![Donate with PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/donate/?business=9RHVW92WMWQNL&no_recurring=0&item_name=Optional+donations+help+support+Expected+Behaviors%E2%80%99+open+source+work.+Thank+you.&currency_code=USD)
