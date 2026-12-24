# Kubernetes Deployment Guide

This directory contains example resources for deploying the frontend,
backend, and MongoDB to Kubernetes.

## Resources

- Namespace: `namespace.yml`
- JWT Secret: `secrets.yml`
- MongoDB Deployment, Service, and storage manifests
- Backend Deployment and Service
- Frontend Deployment and Service
- Host-based Ingress

The complete application setup, Docker workflow, and troubleshooting notes
are in the [project README](../README.md).

## Before Applying

The current manifests are not production-ready and contain several YAML and
routing issues. Review the "Current Kubernetes Manifest Caveats" section in
the project README and correct the manifests before deployment.

At a minimum:

1. Create a proper PersistentVolume/PersistentVolumeClaim pair and mount the
   claim from the MongoDB Pod spec.
2. Correct the frontend Service indentation and the frontend container name.
3. Replace hard-coded MongoDB/JWT values with Secrets.
4. Choose and configure `/api` and `/socket.io` routing consistently.
5. Install an Ingress controller and configure Ingress routing for the cluster.
6. Replace `latest` image tags with pinned versions.

## Example Apply Workflow

After correcting the manifests:

```bash
kubectl apply -f namespace.yml
kubectl apply -f secrets.yml
kubectl apply -f mongodb-pv.yml
kubectl apply -f mongodb-pvc.yml
kubectl apply -f mongodb-deployment.yml
kubectl apply -f mongodb-service.yml
kubectl apply -f backend-deployment.yml
kubectl apply -f backend-service.yml
kubectl apply -f frontend-deloyment.yml
kubectl apply -f frontend-service.yml
kubectl apply -f ingress.yml
```

Run these resources from this `K8s/` directory.

## Inspection

```bash
kubectl get all -n chat-app
kubectl get ingress -n chat-app
kubectl describe pod <pod-name> -n chat-app
kubectl logs <pod-name> -n chat-app
```

## Cleanup

```bash
kubectl delete namespace chat-app
```
