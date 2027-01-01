# Kubernetes Production Lab (k8s-prod-lab)

![Kubernetes CI](https://github.com/Itznikhil028/k8s-prod-lab/actions/workflows/ci.yml/badge.svg)


Hands-on local Kubernetes lab built with **Docker** (multi-stage builds), **kind**, and **kubectl** demonstrating production-style workload patterns.

## Architecture & Features
- **Local Cluster:** kind (v0.27.0) running Kubernetes v1.32.2 (devops-lab).
- **Multi-Stage Container Build:** app/Dockerfile builds static assets in alpine:3.21 and serves them via minimal nginx:1.27-alpine.
- **Hardened Deployment (k8s/web-app.yaml):**
  - 2 replicas with zero-downtime rolling updates
  - CPU & memory requests and limits
  - readinessProbe and livenessProbe HTTP health checks
  - imagePullPolicy: IfNotPresent for local kind image loading
- **Configuration Management (k8s/config.yaml):** Decoupled ConfigMap (APP_ENV, LOG_LEVEL) and Secret (API_KEY) injected via envFrom.
- **Service Networking:** ClusterIP Service (web-app-svc) routing internal port 80.

## Quick Start
1. Build and load image into kind:
   docker build -t k8s-prod-lab:1.0 ./app
   kind load docker-image k8s-prod-lab:1.0 --name devops-lab
2. Deploy ConfigMap, Secret, Deployment, and Service:
   kubectl apply -f k8s/config.yaml
   kubectl apply -f k8s/web-app.yaml
3. Verify rollout & access locally:
   kubectl rollout status deployment/web-app
   kubectl port-forward svc/web-app-svc 8080:80

## Drills Completed
- **Self-healing:** Deleted a running pod and verified the ReplicaSet automatically recreated it.
- **Rolling updates & history:** Updated container images with zero downtime and inspected rollout revisions.
- **Config & Secret injection:** Verified envFrom injection inside running containers with kubectl exec.

### Day 10: Live HPA Auto-Scaling Drill
- Installed `metrics-server` in `kube-system` (patched with `--kubelet-insecure-tls` for local `kind`).
- Verified live metrics with `kubectl top nodes` and `kubectl top pods` (`2%/70%` idle).
- Ran a `busybox:1.36` HTTP load generator against `web-app-svc`.
- Confirmed `web-app-hpa` scaled `Deployment/web-app` from **2 -> 4 replicas** at `108%/70%` CPU, stabilizing at `30%-56%/70%`.

### Day 11: Helm Chart Packaging
- Packaged `web-app` into a reusable Helm v3 chart under `charts/web-app/` (`Chart.yaml`, `values.yaml`, and parameterized templates for Deployment, Service, ConfigMap, Secret, HPA, and Ingress).
- Verified chart quality with `helm lint charts/web-app` (`0 chart(s) failed`) and `helm template`.
- Added automated `helm lint` validation to GitHub Actions CI.
