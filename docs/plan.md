# Plan — 4 weeks (2026-12-07 → 2027-01-03)

Tick a box only when the item is really done.

## Week 1 (Dec 7-13): foundations
Goal: working k3s cluster, a real app deployed from YAML, and being able to explain pods,
deployments and services out loud.
- [x] Install k3s, configure kubectl, explore the system components (`kube-system`)
- [x] Pod, ReplicaSet, Deployment: nginx, scale to 3 replicas, rolling update and rollback
- [ ] Service (ClusterIP, NodePort) and internal DNS: two apps talking to each other by name
- [ ] Namespace, ConfigMap and Secret: separate dev and prod, pass configuration to the app
- [ ] Probes (liveness/readiness) and requests/limits: what happens when a pod exceeds its memory (OOMKilled)
- [ ] Debugging: `describe`, `logs`, `events`, `exec`; break a deployment on purpose and fix it

Repo: `01-basics/` + a README page "How I debugged a CrashLoopBackOff" (first version written 2026-12-09, in `01-basics/README.md`).
Interview question: "What's the difference between a Deployment and a Pod, and why don't you create pods by hand?"

## Week 2 (Dec 14-20): networking, storage and Helm
Goal: an app with a database reachable from the browser on a local domain over HTTPS,
installed and upgraded with Helm.
- [ ] Ingress with Traefik (bundled with k3s): two apps on two different hosts
- [ ] TLS with cert-manager and a local CA (or self-signed)
- [ ] PersistentVolumeClaim with k3s local storage; a PostgreSQL that survives a pod restart
- [ ] StatefulSet vs Deployment
- [ ] Helm: install a public chart, then write my own with `values.yaml` for dev and prod
- [ ] (Optional) second node in a VM: drain and pod rescheduling

Repo: `02-network-storage/` and `charts/demo-app/`.
Interview question: "How would you expose a service outside the cluster? What's the difference between a LoadBalancer Service and an Ingress?"

## Week 3 (Dec 21-27): observability and GitOps
Goal: the cluster manages itself from the repo through ArgoCD, with Grafana dashboards and alerts.
- [ ] Install k9s (postponed from week 1: learn plain kubectl first)
- [ ] kube-prometheus-stack via Helm (Prometheus, Alertmanager, Grafana)
- [ ] ServiceMonitor for my app; my own dashboard and an alert (error rate or pod restarts)
- [ ] Example SLIs/SLOs for the demo app, written in the README
- [ ] ArgoCD: the repo becomes the source of truth, a change to `values.yaml` on Git applies itself
- [ ] "App of apps" pattern
- [ ] Bridge with what I know: bootstrap ArgoCD with Terraform (Kubernetes/Helm provider)

Repo: `03-observability-gitops/` with dashboard screenshots in the README.
Interview question: "How does a GitOps flow work, and what happens if someone edits a resource in the cluster by hand?"

## Week 4 (Dec 28 - Jan 3): GPU and inference
Goal: vLLM runs inside Kubernetes on the RTX 4080, monitored in Grafana.
- [ ] NVIDIA driver and container toolkit on the host; expose the GPU to k3s (device plugin vs GPU operator: understand the difference and choose)
- [ ] A test pod that sees the GPU (`nvidia-smi` inside the container)
- [ ] vLLM as a Deployment with a quantized 7-8B model that fits in 16 GB, exposed via Service/Ingress with an OpenAI-compatible API
- [ ] vLLM metrics in Prometheus; dashboard with requests, latency, TTFT, tokens/s, GPU usage
- [ ] Load test with concurrent requests, comparison with vLLM and Ollama on the host
- [ ] Everything deployed by ArgoCD like the other apps

Repo: `04-gpu-inference/` and a README written as a case study (goal, architecture, measured numbers, lessons learned).
Interview question: "Why does vLLM handle more load than Ollama, and what happens when VRAM fills up?"
