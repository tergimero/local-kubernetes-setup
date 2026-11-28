# Local Kubernetes kubectl Setup

## Overview
This project demonstrates local container orchestration
using Kubernetes, Docker, Kind and kubectl.

## Tools Used
- Docker 29.9.3
- Kind 0.31.0
- kubectl v1.36.1
- Kubernetes v1.35.0
- Nginx
- Intel MacBook

## Cluster Setup
kind create cluster --name devops-cluster
kubectl get nodes
kubectl cluster-info

## Application Deployment
kubectl apply -f manifests/pod.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml

## Kubernetes Resources
- Standalone Nginx Pod
- Deployment with three replicas
- ReplicaSet for automated Pod recovery
- ClusterIP Service on port 80

## Access the Application
kubectl port-forward service/nginx-service 8081:80

Open http://localhost:8081

## Resource Management
CPU request: 100m
CPU limit: 200m
Memory request: 64Mi
Memory limit: 128Mi

## Monitoring and Inspection
kubectl get all
kubectl describe deployment nginx-deployment
kubectl describe service nginx-service
kubectl logs nginx-pod
kubectl describe nodes

## Troubleshooting
An intentional invalid image tag caused ImagePullBackOff.
The image was corrected to nginx:alpine.
The Pod successfully returned to Running.

See TROUBLESHOOTING.md for details.

## Verification Results
- Kubernetes node Ready
- All five application Pods Running
- Three deployment replicas available
- Nginx website accessible
- CPU and memory allocation verified
- Troubleshooting completed successfully

## Evidence
Screenshots are stored in the screenshots directory.

## Conclusion
Successfully configured a local Kubernetes cluster,
deployed applications, configured networking, inspected
resources and resolved container deployment errors.

## Advanced Kubernetes Configuration

### Namespace Isolation
Application resources are deployed in the devops-app namespace.

### Configuration Management
- ConfigMap: nginx-config
- Secret: nginx-secret (demonstration credentials only)
- Environment variables injected using envFrom.

### Health Checks
- HTTP liveness probe on port 80.
- HTTP readiness probe on port 80.

### Horizontal Pod Autoscaler
- Minimum replicas: 3
- Maximum replicas: 6
- Target CPU utilisation: 50%
- Load testing successfully increased replicas from 3 to 4.
- CPU utilisation reached 56% during testing.

### Observability
Metrics Server provides CPU and memory monitoring.

Evidence files:
- evidence/resources.txt
- evidence/hpa.txt
- evidence/metrics.txt
- evidence/pod-logs.txt

### Verification Commands
- kubectl get all -n devops-app
- kubectl get configmaps,secrets -n devops-app
- kubectl get hpa -n devops-app
- kubectl top pods -n devops-app
- kubectl logs -n devops-app -l app=nginx

### Security Considerations
Secrets contain demonstration credentials only.
Metrics Server uses insecure kubelet TLS for local testing only.
Namespaces provide logical separation, not complete network isolation.

