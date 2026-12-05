# Skill Test 2: Microservices Kubernetes Deployment

## Overview
This assessment extends Skill Test 1 by deploying the four Node.js microservices to Kubernetes using Minikube.

## Application components

| Service | Container port | Kubernetes Service |
|---|---:|---|
| User Service | 3000 | `user-service` |
| Product Service | 3001 | `product-service` |
| Order Service | 3002 | `order-service` |
| Gateway Service | 3003 | `gateway-service` |

Source application: https://github.com/aeupsc-png/Microservices-Task

## Assessment objectives
- Create a Kubernetes Deployment manifest for each microservice.
- Configure container images, labels, selectors, resource requests and limits.
- Configure environment variables.
- Add liveness and readiness probes.
- Create a corresponding ClusterIP Service for each component.
- Start Minikube and deploy all resources with `kubectl apply -f`.
- Validate service discovery and inter-service communication.
- Document deployment, testing, and troubleshooting.
- Capture genuine screenshots of pods, logs, and service tests.

## Submission layout

```text
submission/
├── deployments/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   └── order-service.yaml
│   └── gateway-service.yaml
├── services/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── ingress/                 # Optional bonus
│   └── ingress.yaml
├── screenshots/
│   ├── pods.png
│   ├── logs.png
│   └── service-test.png
└── README.md
```

## Prerequisites
- Docker Desktop
- Minikube
- kubectl
- Git
- The four application container images available to the Minikube cluster

## Deployment workflow

1. Start Docker Desktop and wait until the Docker Engine is ready.
2. Start Minikube using the Docker driver:

   ```powershell
   minikube start --driver=docker
   ```

3. Verify the cluster:

   ```powershell
   minikube status
   kubectl get nodes
   ```

4. Build and make the four service images available to Minikube. Use the Dockerfiles from Skill Test 1. Ensure each manifest references the exact image name and tag available to the cluster.
5. Review the image references, ports, environment variables, labels, selectors, resources, and probe paths in the Deployment YAML files.
6. Apply the Deployments and Services:

   ```powershell
   kubectl apply -f .\deployments\
   kubectl apply -f .\services\
   ```

7. Verify the resources:

   ```powershell
   kubectl get deployments
   kubectl get services
   kubectl get pods -o wide
   ```

## Service discovery and testing

Each service is exposed internally as a Kubernetes ClusterIP Service. Other pods in the same namespace can resolve the service by its DNS name. The Gateway should call the internal service DNS names, not `localhost`:

- `http://user-service:3000`
- `http://product-service:3001`
- `http://order-service:3002`

Port-forward the Gateway Service to the local machine:

```powershell
kubectl port-forward service/gateway-service 3003:3003
```

In a second PowerShell window, test the Gateway endpoints supported by the application:

```powershell
Invoke-RestMethod http://localhost:3003/health
Invoke-RestMethod http://localhost:3003/api/users
Invoke-RestMethod http://localhost:3003/api/products
Invoke-RestMethod http://localhost:3003/api/orders
```

Confirm the actual health route and API routes in the source code before relying on these examples. If the Gateway does not support these route paths or environment variables, update its configuration to match the application and Kubernetes Service DNS.

## Logs and troubleshooting

Useful commands:

```powershell
kubectl get pods -o wide
kubectl describe pods
kubectl logs deployment/gateway-service
kubectl logs deployment/user-service
kubectl get events --sort-by=.metadata.creationTimestamp
```

Common problems:
- **ImagePullBackOff:** Verify image names, tags, registry access, and Minikube image availability.
- **CrashLoopBackOff:** Inspect container logs and validate the start command and required environment variables.
- **Probe failures:** Confirm the configured HTTP health path exists and listens on the declared container port.
- **Gateway connection failures:** Confirm the Gateway uses Kubernetes Service DNS names and that target pods are Ready.

## Required screenshots

After a successful Minikube deployment, add genuine screenshots to `screenshots/`:

1. **pods.png:** `kubectl get pods -o wide`, showing all four pods Ready.
2. **logs.png:** Logs showing successful service communication.
3. **service-test.png:** Successful port-forwarded endpoint requests and responses.

Do not use placeholder images as assessment evidence.

## Optional bonus: Ingress

After the required Deployment, Service, documentation, and validation tasks are complete, the optional bonus can be attempted by enabling the Minikube Ingress controller and adding an Ingress resource. The requested paths are:

- `/api/users` → User Service
- `/api/products` → Product Service
- `/api/orders` → Order Service
- `/` → Gateway Service

Verify the host-based rule and path mapping with actual requests before including it as completed work.

## Completion status

This README describes the planned workflow and required evidence. Update it with the actual image references, commands, test outputs, screenshots, and results after performing the Minikube deployment. Do not represent the assessment as completed until all required services have been deployed and verified.
