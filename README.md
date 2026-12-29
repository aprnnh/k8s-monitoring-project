# Kubernetes Deployment with Prometheus and Grafana Monitoring

A Flask app, containerized with Docker and deployed on Minikube.

## Features
- 2 replicas with readiness and liveness probes
- CPU and memory requests and limits
- Monitoring with Prometheus and Grafana (installed using Helm)

## Run
    docker build -t myapp:v1 .
    minikube image load myapp:v1
    kubectl apply -f deployment.yaml -f service.yaml
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
    helm repo update
    helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace

## Tested
- Load test: CPU usage rose on the Grafana dashboard
- Self-healing: a deleted pod was replaced automatically
