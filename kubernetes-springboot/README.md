# Kubernetes Deployment – Spring Boot REST API

Production-ready Kubernetes manifests to deploy the Spring Boot REST API with PostgreSQL, auto-scaling, health checks, and monitoring.

## Prerequisites
- kubectl configured
- Kubernetes cluster (minikube / kind / cloud)

## Deploy
```bash
kubectl apply -f k8s/
```

## Verify
```bash
kubectl get pods -n springboot
kubectl get svc -n springboot
```

## Access (minikube)
```bash
minikube service springboot-service -n springboot
```
