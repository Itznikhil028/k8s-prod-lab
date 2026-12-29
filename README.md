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
