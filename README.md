# k8s-homelab

A four-week hands-on Kubernetes lab on a single workstation: from a bare k3s cluster to
GPU-accelerated LLM inference (vLLM) managed with GitOps and monitored with Prometheus.

## Stack

| Area | Tools |
|---|---|
| Cluster | k3s (single node), containerd |
| Workloads | Deployments, StatefulSets, Services, Ingress (Traefik) |
| Packaging | Helm |
| TLS | cert-manager |
| GitOps | ArgoCD (app of apps), Terraform bootstrap |
| Observability | kube-prometheus-stack (Prometheus, Alertmanager, Grafana) |
| GPU / AI | NVIDIA container toolkit, NVIDIA device plugin, vLLM |
| Hardware | Intel i9-12900, 64 GB RAM, NVIDIA RTX 4080 16 GB |

## Repository layout

| Folder | Week | Content |
|---|---|---|
| [`00-cluster/`](00-cluster/) | 1 | k3s server configuration |
| [`01-basics/`](01-basics/) | 1 | Pods, Deployments, Services, ConfigMaps/Secrets, probes, resource limits, debugging |
| [`02-network-storage/`](02-network-storage/) | 2 | Ingress, TLS, persistent volumes, StatefulSets, Helm |
| [`03-observability-gitops/`](03-observability-gitops/) | 3 | Prometheus/Grafana, alerts, SLOs, ArgoCD |
| [`04-gpu-inference/`](04-gpu-inference/) | 4 | GPU scheduling and vLLM serving: case study with measured numbers |
| [`docs/plan.md`](docs/plan.md) | — | The four-week plan and progress |

## Status

Week 1 in progress.
