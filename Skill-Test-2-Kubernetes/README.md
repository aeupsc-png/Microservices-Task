# Skill Test 2: Microservices Kubernetes Deployment

## Overview
This project deploys four Node.js microservices to Kubernetes using Minikube.

## Application components

| Service | Port | Kubernetes Service |
|---|---:|---|
| User Service | 3000 | `user-service` |
| Product Service | 3001 | `product-service` |
| Order Service | 3002 | `order-service` |
| Gateway Service | 3003 | `gateway-service` |

Source repository: https://github.com/aeupsc-png/Microservices-Task

## Kubernetes configuration
Each service has its own Deployment and ClusterIP Service manifest under `deployments/` and `services/`.

Deployments include:
- One replica per service
- Matching application labels and selectors
- Local Minikube images tagged `:skilltest2`
- Environment-based container configuration
- CPU and memory requests and limits
- HTTP readiness and liveness probes using `/health`

Gateway environment variables:
- `PORT=3003`
- `USER_SERVICE_URL=http://user-service:3000`
- `PRODUCT_SERVICE_URL=http://product-service:3001`
- `ORDER_SERVICE_URL=http://order-service:3002`

The individual service Deployments set their own `PORT` values.

## Prerequisites
- Ubuntu/Linux host or Windows with WSL
- Docker Engine
- Minikube
- kubectl
- Git

## Build and load application images
Run from the repository root:

```bash
docker build -t user-service:skilltest2 ./Microservices/user-service
docker build -t product-service:skilltest2 ./Microservices/product-service
docker build -t order-service:skilltest2 ./Microservices/order-service
docker build -t gateway-service:skilltest2 ./Microservices/gateway-service

minikube image load user-service:skilltest2
minikube image load product-service:skilltest2
minikube image load order-service:skilltest2
minikube image load gateway-service:skilltest2
```

## Start and verify Minikube

```bash
minikube start --driver=docker --cpus=2 --memory=4096 --disk-size=15g --kubernetes-version=v1.37.0
minikube status
kubectl get nodes
```

If the cluster has already been created and is healthy, do not recreate it.

## Deploy Kubernetes resources
From the repository root:

```bash
kubectl apply -f Skill-Test-2-Kubernetes/deployments/
kubectl apply -f Skill-Test-2-Kubernetes/services/
kubectl rollout status deployment/user-service
kubectl rollout status deployment/product-service
kubectl rollout status deployment/order-service
kubectl rollout status deployment/gateway-service
```

## Verify resources and environment variables

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl get endpoints
kubectl get deployments -o jsonpath='{range .items[*]}{.metadata.name}{": "}{range .spec.template.spec.containers[0].env[*]}{.name}{"="}{.value}{" "}{end}{"\n"}{end}'
```

All four Pods should become Ready, and each Service should have a populated endpoint.

## Test the Gateway and service-to-service communication
In one terminal:

```bash
kubectl port-forward service/gateway-service 3003:3003
```

In another terminal:

```bash
curl -i http://127.0.0.1:3003/
curl -i http://127.0.0.1:3003/health
curl -i http://127.0.0.1:3003/api/users
curl -i http://127.0.0.1:3003/api/products
curl -i http://127.0.0.1:3003/api/orders
curl -i -X POST http://127.0.0.1:3003/api/orders \
  -H 'Content-Type: application/json' \
  -d '{"userId":1,"productId":1}'
curl -i http://127.0.0.1:3003/api/orders
```

The Gateway calls the backend services using Kubernetes DNS names configured through environment variables. The Order Service stores sample orders in memory, so order data is not persistent across Pod restarts.

## Logs and troubleshooting

```bash
kubectl logs deployment/user-service
kubectl logs deployment/product-service
kubectl logs deployment/order-service
kubectl logs deployment/gateway-service
kubectl describe pods
kubectl get events --sort-by=.metadata.creationTimestamp
```

- **ImagePullBackOff:** Confirm the image tag exists inside Minikube and matches the Deployment.
- **CrashLoopBackOff:** Inspect the affected Pod logs and describe output.
- **Probe failures:** Confirm the application listens on the configured port and responds at `/health`.
- **Gateway errors:** Confirm backend Pods are Ready and the Gateway URL environment variables match the ClusterIP Service names and ports.

## Required screenshots
Place genuine screenshots in `screenshots/`:
- `pods.png`: all four Pods Ready and the Deployments/Services visible
- `logs.png`: service startup logs
- `service-test.png`: successful Gateway API requests and responses, including order creation/retrieval

## Submission layout

```text
submission/
├── deployments/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── services/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── screenshots/
│   ├── pods.png
│   ├── logs.png
│   └── service-test.png
└── README.md
```

## Optional Bonus: Kubernetes Ingress

### Overview
The project uses the Minikube NGINX Ingress Controller to expose the
four microservices through a common hostname: microservices.local.

### Ingress Routes

| Host | Path | Backend Service | Port |
|---|---|---|---|
| microservices.local | /api/users | user-service | 3000 |
| microservices.local | /api/products | product-service | 3001 |
| microservices.local | /api/orders | order-service | 3002 |
| microservices.local | / | gateway-service | 3003 |

### URL Rewriting
The User, Product and Order services use /users, /products and /orders
internally. NGINX rewrite annotations map the external /api paths to
these backend paths.

### Setup

Enable the Minikube Ingress addon:

    minikube addons enable ingress

Apply the Ingress configuration:

    kubectl apply -f ingress/microservices-ingress.yaml

Check the routes:

    kubectl get ingress
    kubectl describe ingress

### Testing
The following routes were tested through the NGINX Ingress Controller
using the Host header microservices.local:

- GET /api/users - HTTP 200
- GET /api/products - HTTP 200
- GET /api/orders - HTTP 200
- GET / - HTTP 200
- POST /api/orders - HTTP 200
- GET /api/orders after POST - HTTP 200

An order was successfully created and retrieved through the Ingress.

### Local Testing
A local port-forward to the Ingress controller can be used:

    kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80

Example request:

    curl -H "Host: microservices.local" http://127.0.0.1:8080/api/users
