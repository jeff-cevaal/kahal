# kahal

Homelab Kubernetes, managed with Flux CD. Everything is declared in Git, secrets are encrypted with SOPS, and services are reachable only over Tailscale.

## Stack

| Area | Choice |
| --- | --- |
| Kubernetes | k3s on a single bare-metal server (`emet`) |
| GitOps | Flux CD |
| Config | Kustomize (`base/` + `staging/` overlays) and Helm |
| Secrets | SOPS with Age |
| Access | Tailscale Kubernetes operator (no public ingress) |
| Storage | NFS-backed PVCs |
| Object storage | Garage (in-cluster S3) |
| Databases | CloudNativePG |
| Backups | Barman Cloud plugin to Garage |
| Security | `restricted` Pod Security on the Garage namespace |
| Monitoring | kube-prometheus-stack (Prometheus + Grafana) |
| Alerts | ntfy, with pull request notifications from GitHub Actions |
| Updates | Renovate |

## Services

| Service | Tailscale hostname | Port / Name |
| --- | --- | --- |
| Linkding (bookmarks) | `linkding` | 9090 |
| Miniflux (rss) | `miniflux` | 8080 |
| Grafana (dashboards) | `grafana` | 3000 |
| Ntfy (alerts) | `ntfy` | http-ntfy |

## Layout

```
.github/workflows/          # Pull request notifications to ntfy
apps/                       # Workloads (base + staging overlay)
clusters/staging/           # Flux entrypoint and Kustomizations
infrastructure/controllers  # barman-cloud, cert-manager, cnpg, garage, renovate, tailscale-operator
monitoring/                 # kube-prometheus-stack
```

Each component is defined once under `base/` and wired into the cluster through a `staging/` overlay.

## Rebuilding

A rebuild needs three things: this repo, the Flux SSH deploy key, and the SOPS Age key (kept outside the repo). The full bootstrap steps, secrets workflow and known gotchas are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Lessons learned

- **Full disk from failed WAL archiving:** Garage expected the S3 region `garage`, but Barman signed requests with `us-east-1`. WAL files piled up until the disk filled. Matching the region fixed archiving and backups.

## Notes

- Changes go through Git; Flux reconciles the cluster from `main`.
- Edit encrypted files with `sops <file>`, never by hand.
