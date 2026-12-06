# Skill Test 2: Microservices Kubernetes Deployment

## Project Overview

This project containerizes and deploys a Node.js microservices application to a local Kubernetes cluster running on **Minikube**. It includes four independently deployed services, Kubernetes Service discovery, health probes, resource requests and limits, API testing through the Gateway, and an optional **NGINX Ingress bonus implementation**.

The deployment and tests were completed on an Ubuntu 24.04 EC2 host using Docker Engine, Minikube, and kubectl.

## Architecture

The application contains four services:

| Microservice | Container port | Kubernetes Service | Service type |
|---|---:|---|---|
| User Service | 3000 | `user-service` | ClusterIP |
| Product Service | 3001 | `product-service` | ClusterIP |
| Order Service | 3002 | `order-service` | ClusterIP |
| Gateway Service | 3003 | `gateway-service` | ClusterIP |

### Request flow

```mermaid
flowchart TD
    Client[Client / API request]
    Ingress[NGINX Ingress<br/>microservices.local]
    Gateway[Gateway Service<br/>port 3003]
    User[User Service<br/>port 3000]
    Product[Product Service<br/>port 3001]
    Order[Order Service<br/>port 3002]

    Client --> Ingress
    Ingress -->|/ routes| Gateway
    Ingress -->|/api/users| User
    Ingress -->|/api/products| Product
    Ingress -->|/api/orders| Order
    Gateway --> User
    Gateway --> Product
    Gateway --> Order
```

The Gateway communicates with the backend services using Kubernetes DNS names. The services are exposed internally through ClusterIP Services.

## Technologies and Tools

- Node.js
- Docker Engine
- Kubernetes
- Minikube
- kubectl
- NGINX Ingress Controller
- Ubuntu Server 24.04
- Git and GitHub

## Repository Structure

```text
Microservices-Task/
├── Microservices/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   └── gateway-service/
└── Skill-Test-2-Kubernetes/
    ├── deployments/
    ├── services/
    ├── ingress/
    │   └── microservices-ingress.yaml
    ├── screenshots/
    │   ├── pods.png
    │   ├── logs.png
    │   └── service-test.png
    └── README.md
```

## Kubernetes Implementation

Each microservice has its own Deployment and ClusterIP Service manifest.

The Deployments are configured with:

- One replica for each microservice
- Matching labels and selectors
- Container images tagged with `:skilltest2`
- Environment-based port configuration
- CPU and memory requests and limits
- HTTP readiness and liveness probes using `/health`

The Gateway Deployment uses these environment variables:

| Variable | Value |
|---|---|
| `PORT` | `3003` |
| `USER_SERVICE_URL` | `http://user-service:3000` |
| `PRODUCT_SERVICE_URL` | `http://product-service:3001` |
| `ORDER_SERVICE_URL` | `http://order-service:3002` |

Each backend Deployment sets its own `PORT` value.

## Prerequisites

- Ubuntu/Linux, or Windows with WSL2
- Docker Engine
- Minikube
- kubectl
- Git

## Deployment Instructions

Run the following commands from the repository root unless stated otherwise.

### 1. Build the Docker images

```bash
docker build -t user-service:skilltest2 ./Microservices/user-service
docker build -t product-service:skilltest2 ./Microservices/product-service
docker build -t order-service:skilltest2 ./Microservices/order-service
docker build -t gateway-service:skilltest2 ./Microservices/gateway-service
```

### 2. Start Minikube

The cluster used for this assessment was started with the Docker driver, 2 CPUs, 4 GB memory, a 15 GB disk, and Kubernetes v1.37.0.

```bash
minikube start --driver=docker --cpus=2 --memory=4096 --disk-size=15g --kubernetes-version=v1.37.0
minikube status
kubectl get nodes
```

If an existing Minikube cluster is already healthy, it does not need to be recreated.

### 3. Load the images into Minikube

```bash
minikube image load user-service:skilltest2
minikube image load product-service:skilltest2
minikube image load order-service:skilltest2
minikube image load gateway-service:skilltest2
```

### 4. Apply Deployments and Services

```bash
kubectl apply -f Skill-Test-2-Kubernetes/deployments/
kubectl apply -f Skill-Test-2-Kubernetes/services/
```

Wait for all four Deployments to become available:

```bash
kubectl rollout status deployment/user-service
kubectl rollout status deployment/product-service
kubectl rollout status deployment/order-service
kubectl rollout status deployment/gateway-service
```

### 5. Verify Kubernetes resources

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl get endpoints
```

Expected result: all four application Pods become Ready, all four Deployments become available, and each ClusterIP Service has a backend endpoint.

To inspect the Gateway environment variables:

```bash
kubectl describe deployment gateway-service
```

## Gateway and Microservice API Testing

Forward the Gateway Service to local port 3003:

```bash
kubectl port-forward service/gateway-service 3003:3003
```

Keep that terminal running. In a second terminal, test the Gateway:

```bash
curl -i http://127.0.0.1:3003/
curl -i http://127.0.0.1:3003/health
curl -i http://127.0.0.1:3003/api/users
curl -i http://127.0.0.1:3003/api/products
curl -i http://127.0.0.1:3003/api/orders
```

Create an order and retrieve the order list:

```bash
curl -i -X POST http://127.0.0.1:3003/api/orders \
  -H 'Content-Type: application/json' \
  -d '{"userId":1,"productId":1}'

curl -i http://127.0.0.1:3003/api/orders
```

The Gateway uses the Kubernetes Service DNS names configured in its environment variables to communicate with the User, Product, and Order services.

**Note:** The Order Service stores orders in memory. Order data is not persistent across Pod restarts.

## NGINX Ingress Bonus

The optional Ingress bonus was implemented using the Minikube NGINX Ingress Controller.

### 1. Enable the Ingress addon

```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx
kubectl get ingressclass
```

### 2. Apply the Ingress manifest

```bash
kubectl apply -f Skill-Test-2-Kubernetes/ingress/microservices-ingress.yaml
kubectl get ingress
kubectl describe ingress
```

The manifest defines four Ingress resources for the common host `microservices.local`.

### 3. Ingress routing

| Host | Request path | Backend Service | Backend port |
|---|---|---|---:|
| `microservices.local` | `/api/users` | `user-service` | 3000 |
| `microservices.local` | `/api/products` | `product-service` | 3001 |
| `microservices.local` | `/api/orders` | `order-service` | 3002 |
| `microservices.local` | `/` | `gateway-service` | 3003 |

The User, Product, and Order applications use the internal paths `/users`, `/products`, and `/orders`. NGINX rewrite annotations map the external `/api` paths to the corresponding backend paths.

### 4. Test the Ingress routes

The routes were tested through a local port-forward to the Ingress controller, using the `microservices.local` Host header.

Start the port-forward:

```bash
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80
```

In another terminal, run:

```bash
curl -i -H 'Host: microservices.local' http://127.0.0.1:8080/
curl -i -H 'Host: microservices.local' http://127.0.0.1:8080/api/users
curl -i -H 'Host: microservices.local' http://127.0.0.1:8080/api/products
curl -i -H 'Host: microservices.local' http://127.0.0.1:8080/api/orders
```

Test order creation through Ingress:

```bash
curl -i -X POST \
  -H 'Host: microservices.local' \
  -H 'Content-Type: application/json' \
  -d '{"userId":1,"productId":1}' \
  http://127.0.0.1:8080/api/orders

curl -i -H 'Host: microservices.local' http://127.0.0.1:8080/api/orders
```

### Ingress test results

The following requests were tested successfully and returned **HTTP 200**:

| Method | Path | Result |
|---|---|---|
| GET | `/` | HTTP 200 |
| GET | `/api/users` | HTTP 200 |
| GET | `/api/products` | HTTP 200 |
| GET | `/api/orders` | HTTP 200 |
| POST | `/api/orders` | HTTP 200 |
| GET | `/api/orders` after order creation | HTTP 200 |

An order was successfully created and retrieved through the Ingress route.

**Access note:** The Ingress tests used a local port-forward and the `microservices.local` Host header. A public DNS name or public external endpoint was not configured as part of this test.

## Logs and Troubleshooting

View application logs:

```bash
kubectl logs deployment/user-service
kubectl logs deployment/product-service
kubectl logs deployment/order-service
kubectl logs deployment/gateway-service
```

Inspect Pods and cluster events:

```bash
kubectl describe pods
kubectl get events --sort-by=.metadata.creationTimestamp
```

Common checks:

- **ImagePullBackOff:** Confirm the image was loaded into Minikube and the image tag matches the Deployment.
- **CrashLoopBackOff:** Inspect the affected Pod logs and describe output.
- **Readiness or liveness probe failures:** Confirm the service listens on its configured port and responds at `/health`.
- **Gateway errors:** Confirm backend Pods are Ready and the Gateway environment variables match the Kubernetes Service names and ports.

## Evidence and Screenshots

The following screenshots are included in this repository:

### 1. Kubernetes Pods and deployment status

![Kubernetes Pods](screenshots/pods.png)

### 2. Application logs

![Microservices application logs](screenshots/logs.png)

### 3. Gateway API tests

![Gateway API tests](screenshots/service-test.png)

## Assessment Deliverables

- Four Kubernetes Deployment manifests
- Four Kubernetes ClusterIP Service manifests
- Four containerized Node.js microservices
- Minikube deployment and resource verification
- Gateway-based inter-service communication
- API tests, including order creation and retrieval
- Application logs and deployment screenshots
- NGINX Ingress configuration and successful route tests (optional bonus)

## GitHub Repository

- **Repository:** https://github.com/aeupsc-png/Microservices-Task
- **Skill Test 2 folder:** https://github.com/aeupsc-png/Microservices-Task/tree/main/Skill-Test-2-Kubernetes

## Conclusion

This assessment demonstrates containerization of a multi-service Node.js application, deployment and service discovery with Kubernetes, health checking and resource configuration, inter-service communication through a Gateway, and external path routing with the NGINX Ingress Controller. The application services and Ingress routes were tested, and the required screenshots and Kubernetes manifests are included in the project.
