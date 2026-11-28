# Kubernetes Troubleshooting Log

## Issue 1: Cluster NotReady
The cluster initially reported NotReady.
Used kubectl wait to allow initialization.
The node became Ready and system pods started.

## Issue 2: ImagePullBackOff
Created a test pod with an invalid Nginx image tag.

Diagnosis:
- kubectl get pods
- kubectl describe pod broken-pod

Resolution:
- kubectl set image pod/broken-pod broken-pod=nginx:alpine
- kubectl wait --for=condition=Ready pod/broken-pod --timeout=180s

Result:
The pod returned to Running with zero restarts.
All three deployment replicas remained available.
