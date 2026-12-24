# Full-Stack Real-Time Chat Application

A full-stack real-time chat application with React, Node.js, Express,
MongoDB, Socket.IO, Docker, and Kubernetes manifests.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Environment Configuration](#environment-configuration)
- [Run with Docker Compose](#run-with-docker-compose)
- [Run Locally Without Containers](#run-locally-without-containers)
- [Deploy to Kubernetes](#deploy-to-kubernetes)
- [Useful Kubernetes Commands](#useful-kubernetes-commands)
- [Current Kubernetes Manifest Caveats](#current-kubernetes-manifest-caveats)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Overview

The application provides account registration/login, protected chat APIs,
real-time messaging, online user status, and profile-picture management.
JWT is used for authentication and Socket.IO provides real-time communication.

## Architecture

```text
Browser
  |
  | HTTP / WebSocket
  v
Frontend (React + Nginx)
  |
  | /api and /socket.io
  v
Backend (Node.js + Express + Socket.IO)
  |
  v
MongoDB
```

The Docker Compose setup runs the frontend, backend, and MongoDB together.
The `K8s/` directory contains Kubernetes resources for the same
three application components, plus an Ingress.

## Features

- User registration and login
- JWT-based protected routes
- Real-time messaging with Socket.IO
- Online/offline user status
- Profile picture upload/update
- Responsive React UI
- Containerized frontend and backend
- Kubernetes deployment examples

## Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, DaisyUI, Zustand |
| Backend | Node.js, Express, Socket.IO |
| Database | MongoDB |
| Authentication | JWT |
| Web server | Nginx |
| Containerization | Docker and Docker Compose |
| Orchestration | Kubernetes and Ingress NGINX |

## Repository Structure

```text
.
|-- backend/             # Express API and Socket.IO server
|-- frontend/            # React application and Nginx configuration
|-- K8s/                 # Kubernetes manifests
|-- docker-compose.yml   # Local containerized stack
|-- .env                 # Local Docker environment values
|-- Jenkinsfile          # CI/CD example
`-- package.json         # Root build/start scripts
```

Important Kubernetes files:

| File | Purpose |
| --- | --- |
| `K8s/namespace.yml` | Creates the `chat-app` namespace |
| `K8s/secrets.yml` | Example JWT Secret |
| `K8s/mongodb-deployment.yml` | MongoDB workload |
| `K8s/mongodb-service.yml` | MongoDB internal Service |
| `K8s/mongodb-pv.yml` | Example storage resource |
| `K8s/mongodb-pvc.yml` | MongoDB persistent volume claim |
| `K8s/backend-deployment.yml` | Backend workload |
| `K8s/backend-service.yml` | Backend internal Service |
| `K8s/frontend-deloyment.yml` | Frontend workload (filename is currently misspelled) |
| `K8s/frontend-service.yml` | Frontend internal Service |
| `K8s/ingress.yml` | Host-based external routing |

## Prerequisites

- Git
- Node.js 18 or later
- npm
- Docker and Docker Compose
- A Kubernetes cluster
- `kubectl`
- An Ingress NGINX controller for Ingress-based access
- A storage provisioner or a suitable PersistentVolume for MongoDB

## Environment Configuration

The repository includes a `.env` file for Docker Compose. Values for the
Docker Compose MongoDB service are normally:

```env
MONGODB_URI=mongodb://root:admin@mongo:27017/chatApp?authSource=admin&retryWrites=true&w=majority
JWT_SECRET=replace-with-a-long-random-secret
PORT=5001
NODE_ENV=production
```

Do not commit real secrets. For Docker Compose, rotate `JWT_SECRET` and
MongoDB credentials before using the stack outside a local development
environment. The Kubernetes manifests currently contain sample credentials;
replace them and preferably store both database credentials and JWT data in
Kubernetes Secrets.

To create a Kubernetes JWT Secret from a literal value:

```bash
kubectl -n chat-app create secret generic chatapp-secrets \
  --from-literal=jwt='<your-long-random-jwt-secret>' \
  --dry-run=client -o yaml
```

Save the output to a Secret manifest or pipe it directly to `kubectl apply`.
Do not reuse the encoded value in `K8s/secrets.yml` for a real environment.

## Run with Docker Compose

From the project root:

```bash
docker compose up --build
```

Stop the stack:

```bash
docker compose down
```

To remove the MongoDB volume as well:

```bash
docker compose down -v
```

With the included Compose configuration, the frontend is published on:

- Frontend: `http://localhost:8080`
- Backend: `http://localhost:5001`
- MongoDB: `localhost:27017`

The frontend Nginx configuration proxies `/api/` and `/socket.io/` to the
backend. Compose logs are useful while diagnosing startup or database
connection issues:

```bash
docker compose logs -f
```

## Run Locally Without Containers

Install dependencies and build the frontend:

```bash
npm install --prefix backend
npm install --prefix frontend
npm run build --prefix frontend
```

Start MongoDB separately and set `MONGODB_URI` appropriately. For a local
MongoDB instance without Docker credentials:

```env
MONGODB_URI=mongodb://localhost:27017/chatApp
JWT_SECRET=replace-with-a-long-random-secret
PORT=5001
NODE_ENV=development
```

Start the backend:

```bash
cd backend
npm start
```

Start the frontend in another terminal:

```bash
cd frontend
npm run dev
```

Use the ports printed by Vite and ensure the frontend development API URL
matches the running backend.

## Deploy to Kubernetes

The manifests use the `chat-app` namespace and public container images from
`sumitghosh111/chatapp-backend:latest` and
`sumitghosh111/chatapp-frontend:latest`.

1. Correct the manifest issues listed [below](#current-kubernetes-manifest-caveats).
2. Build and publish your own frontend/backend images if you change source code.
3. Update image names and tags in the deployments.
4. Configure MongoDB credentials consistently in MongoDB and backend resources.
5. Create or update the JWT Secret.
6. Apply the resources:

```bash
kubectl apply -f K8s/namespace.yml
kubectl apply -f K8s/secrets.yml
kubectl apply -f K8s/mongodb-pv.yml
kubectl apply -f K8s/mongodb-pvc.yml
kubectl apply -f K8s/mongodb-deployment.yml
kubectl apply -f K8s/mongodb-service.yml
kubectl apply -f K8s/backend-deployment.yml
kubectl apply -f K8s/backend-service.yml
kubectl apply -f K8s/frontend-deloyment.yml
kubectl apply -f K8s/frontend-service.yml
kubectl apply -f K8s/ingress.yml
```

The example Ingress uses `chat-tws.com`. Add a local DNS/hosts entry for
testing, or replace the host with a DNS name or LoadBalancer address that
resolves to the Ingress controller.

Example `/etc/hosts` entry for a cluster exposed at `127.0.0.1`:

```text
127.0.0.1 chat-tws.com
```

Windows hosts-file location: `C:\Windows\System32\drivers\etc\hosts`

## Useful Kubernetes Commands

```bash
kubectl get all -n chat-app
kubectl get ingress -n chat-app
kubectl get pods -n chat-app
kubectl describe pod <pod-name> -n chat-app
kubectl logs <pod-name> -n chat-app
kubectl logs deployment/backend-deployment -n chat-app
kubectl logs deployment/frontend-deployment -n chat-app
kubectl delete namespace chat-app
```

Watch rollouts:

```bash
kubectl rollout status deployment/backend-deployment -n chat-app
kubectl rollout status deployment/frontend-deployment -n chat-app
```

## Current Kubernetes Manifest Caveats

The YAML in `K8s/` is useful as a starting example, but several items should
be corrected before expecting `kubectl apply` and a working deployment:

- `mongodb-pv.yml` is declared as a `PersistentVolumeClaim` but contains
  PersistentVolume fields.
- The MongoDB Deployment places `volumes` under the container instead of at
  the Pod spec level.
- `frontend-service.yml` appears to have `ports` indented under `selector`,
  rather than at Service spec level.
- `frontend-deloyment.yml` has an empty container `name`.
- The Ingress is missing an explicit `ingressClassName`, and its
  `rewrite-target: /` plus `/api` routing may not match the frontend Nginx
  proxy design.
- MongoDB and JWT credentials are hard-coded/example values.
- MongoDB should use a valid PersistentVolume/PersistentVolumeClaim pair.
- `latest` tags make rollouts non-reproducible; use immutable image tags or
  digests.
- The current manifests should not be used as-is for production.

At minimum, separate MongoDB PV/PVC definitions correctly, mount the PVC
from the Pod spec, fix Service/deployment indentation and names, and decide
whether `/api` should be routed by the Ingress to the backend or proxied by
frontend Nginx. If `/api` is routed through the Ingress, configure routing
and rewrites deliberately so backend paths are not rewritten incorrectly.
Socket.IO routing also requires WebSocket upgrade support in the Ingress.

## Troubleshooting

### Backend cannot connect to MongoDB

- Confirm the MongoDB Pod and Service are running.
- Verify username, password, database, and `authSource` in `MONGODB_URI`.
- Check backend logs:

  ```bash
  kubectl logs deployment/backend-deployment -n chat-app
  ```

### Pods remain Pending

- Inspect events:

  ```bash
  kubectl describe pod <pod-name> -n chat-app
  kubectl get events -n chat-app --sort-by=.metadata.creationTimestamp
  ```

- A Pending MongoDB Pod may indicate PVC or storage-provisioner problems.
- For local clusters, ensure a supported PersistentVolume or dynamic
  provisioner exists.

### Frontend loads but API or real-time features fail

- Check frontend Nginx routing and backend Service DNS.
- Confirm `/api/` and `/socket.io/` reach the backend.
- Verify Ingress rules and WebSocket upgrade annotations/configuration.
- Inspect browser developer tools and both frontend/backend logs.

### Ingress host is unreachable

- Confirm an Ingress controller is installed.
- Confirm DNS or hosts-file routing.
- Inspect `kubectl get ingress -n chat-app` and the controller logs.

## License

See [LICENSE](LICENSE). The source project and this Kubernetes deployment
example should be reviewed for applicable upstream licensing obligations.
