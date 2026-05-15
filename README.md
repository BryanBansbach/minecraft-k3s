# minecraft-k3s

Kubernetes manifests for deploying a containerized Minecraft server on K3s.

Part of a home lab project building a Minecraft server provisioning platform
as a learning vehicle for Kubernetes, Terraform, and DevOps fundamentals.

## Stack
- K3s v1.35 on Ubuntu 26.04 LTS (Proxmox VM)
- Paper 1.21.4 (pinned — dirien exporter does not support 26.x versioning scheme)
- Persistent world storage via PVC (local-path provisioner)
- Prometheus + Grafana monitoring (in progress)

## Manifests
- `namespace.yaml` — minecraft namespace
- `pvc.yaml` — 10Gi persistent volume for world data
- `deployment.yaml` — Paper server deployment with resource limits
- `service.yaml` — NodePort service exposing port 30565

## Related
- [minecraft-docker](https://github.com/BryanBansbach/minecraft-docker) — custom parameterized Minecraft image
