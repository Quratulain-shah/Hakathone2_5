# Todo Intelligence Platform - Deployment Guide

## Overview

This guide provides comprehensive instructions for deploying the Todo Intelligence Platform to cloud environments (Azure AKS, Google GKE, or Oracle OKE).

## Architecture Overview

The Todo Intelligence Platform is a cloud-native, event-driven microservices application consisting of:

- **Frontend Service**: Next.js application for user interface
- **Backend Service**: FastAPI application with AI capabilities
- **Recurring Task Service**: Handles recurring task creation
- **Notification Service**: Processes reminder events
- **Database**: PostgreSQL for data persistence
- **Message Queue**: Apache Kafka for event streaming
- **Dapr**: Distributed Application Runtime for service mesh capabilities

## Prerequisites

### Local Development Prerequisites
- Docker Desktop (with Kubernetes enabled)
- Helm 3.x
- kubectl
- Azure CLI (for AKS) or gcloud CLI (for GKE)
- Dapr CLI

### Cloud Account Requirements
- **Azure**: AKS cluster with sufficient resources
- **Google Cloud**: GKE cluster with sufficient resources
- **Oracle Cloud**: OKE cluster with sufficient resources

## Local Deployment (Minikube)

### 1. Start Minikube
```bash
minikube start --driver=docker --cpus=4 --memory=8192
```

### 2. Install Dapr
```bash
dapr init -k
```

### 3. Install Strimzi Kafka Operator
```bash
kubectl create namespace kafka
kubectl apply -f https://strimzi.io/install/latest?namespace=kafka
kubectl wait --for=condition=available deployment/strimzi-cluster-operator -n kafka --timeout=300s
```

### 4. Deploy Kafka Cluster
```bash
kubectl apply -f ./infra/kafka/cluster.yaml
kubectl apply -f ./infra/kafka/topics.yaml
kubectl wait --for=condition=Ready kafka/taskflow-kafka -n kafka --timeout=600s
```

### 5. Build and Push Docker Images
```bash
# Build and tag images
docker build -t todo-backend:latest -f ./backend/Dockerfile ./backend
docker build -t todo-frontend:latest ./frontend

# If using local registry
minikube image load todo-backend:latest
minikube image load todo-frontend:latest
```

### 6. Deploy with Helm
```bash
helm upgrade --install todo-app ./infra/helm --namespace todo-app --create-namespace --wait
```

### 7. Access the Application
```bash
minikube service frontend -n todo-app
```

## Cloud Deployment

### Azure AKS Deployment

#### 1. Set up Azure CLI and Login
```bash
az login
az account set --subscription <your-subscription-id>
```

#### 2. Create AKS Cluster
```bash
# Create resource group
az group create --name todo-resource-group --location eastus

# Create AKS cluster
az aks create \
    --resource-group todo-resource-group \
    --name todo-aks-cluster \
    --node-count 3 \
    --enable-addons monitoring \
    --generate-ssh-keys \
    --node-vm-size Standard_D4s_v3
```

#### 3. Get AKS Credentials
```bash
az aks get-credentials --resource-group todo-resource-group --name todo-aks-cluster
```

#### 4. Install Dapr on AKS
```bash
dapr init -k
```

#### 5. Install Strimzi Kafka Operator on AKS
```bash
kubectl create namespace kafka
kubectl apply -f https://strimzi.io/install/latest?namespace=kafka
kubectl wait --for=condition=available deployment/strimzi-cluster-operator -n kafka --timeout=300s
```

#### 6. Deploy Kafka Cluster to AKS
```bash
kubectl apply -f ./infra/kafka/cluster.yaml
kubectl apply -f ./infra/kafka/topics.yaml
kubectl wait --for=condition=Ready kafka/taskflow-kafka -n kafka --timeout=600s
```

#### 7. Deploy Application with Helm
```bash
helm upgrade --install todo-app-prod ./infra/helm \
    --namespace todo-app \
    --create-namespace \
    --set frontend.replicaCount=3 \
    --set backend.replicaCount=3 \
    --set recurringService.replicaCount=2 \
    --set notificationService.replicaCount=2 \
    --wait
```

### Google GKE Deployment

#### 1. Set up gcloud CLI and Login
```bash
gcloud auth login
gcloud config set project <your-project-id>
```

#### 2. Create GKE Cluster
```bash
gcloud container clusters create todo-gke-cluster \
    --zone us-central1-a \
    --num-nodes 3 \
    --machine-type e2-standard-4 \
    --enable-autoscaling \
    --min-nodes 1 \
    --max-nodes 5
```

#### 3. Get GKE Credentials
```bash
gcloud container clusters get-credentials todo-gke-cluster --zone us-central1-a
```

#### 4. Follow same steps as AKS for Dapr, Kafka, and Helm deployment
```
dapr init -k
kubectl create namespace kafka
kubectl apply -f https://strimzi.io/install/latest?namespace=kafka
kubectl apply -f ./infra/kafka/cluster.yaml
kubectl apply -f ./infra/kafka/topics.yaml
helm upgrade --install todo-app-prod ./infra/helm ...
```

## Configuration

### Environment Variables

The application expects the following environment variables to be configured in Kubernetes secrets:

- `DATABASE_URL`: PostgreSQL connection string
- `JWT_SECRET_KEY`: JWT signing key
- `GROQ_API_KEY`: API key for Groq LLM service
- `DAPR_HTTP_BASE_URL`: Dapr sidecar endpoint
- `KAFKA_BOOTSTRAP_SERVERS`: Kafka broker addresses

### Kubernetes Secrets
```bash
kubectl create secret generic todo-secrets \
    --from-literal=DATABASE_URL="postgresql://..." \
    --from-literal=JWT_SECRET_KEY="..." \
    --from-literal=GROQ_API_KEY="..."
```

## Monitoring and Observability

### Prometheus and Grafana
The platform includes monitoring configurations:

```bash
# Install monitoring stack
kubectl apply -f ./infra/monitoring/namespace.yaml
kubectl apply -f ./infra/monitoring/
```

### Dapr Observability
Dapr provides built-in observability:
- Distributed tracing
- Metrics collection
- Health checks

## Scaling

### Horizontal Pod Autoscaling
HPA is configured for the backend service:
```bash
kubectl get hpa
```

### Manual Scaling
```bash
kubectl scale deployment backend --replicas=5
```

## Backup and Recovery

### Database Backup
```bash
kubectl exec -it $(kubectl get pods -l app=postgres -o jsonpath='{.items[0].metadata.name}') -- pg_dump -U postgres todo_db > backup.sql
```

### Disaster Recovery
- Maintain copies of all Kubernetes manifests
- Regular database backups
- Version-controlled Helm values

## Security

### Network Policies
Network policies restrict communication between services:
```bash
kubectl apply -f ./infra/security/network-policies.yaml
```

### RBAC
Role-based access control is configured for all services.

## Troubleshooting

### Common Issues

1. **Kafka not starting**: Check if the Strimzi operator is running
2. **Services not connecting**: Verify Dapr sidecars are injected
3. **Database connection issues**: Check PostgreSQL pod status and secrets

### Debug Commands
```bash
# Check all pods
kubectl get pods -A

# Check Dapr status
dapr status -k

# Check logs
kubectl logs deployment/backend
kubectl logs -l app=backend

# Port forward for debugging
kubectl port-forward svc/backend 8000:80
```

## CI/CD Pipeline

The platform includes a complete CI/CD pipeline using GitHub Actions:

- Automated testing on pull requests
- Image building and pushing on merge to main
- Deployment to staging (Minikube)
- Deployment to production (Cloud)

## Performance Validation

Run the load tests to validate performance:
```bash
cd backend
python -m tests.e2e.load_test
```

## Validation Checklist

Before going live, ensure:

- [ ] All services are running and healthy
- [ ] Database connections are established
- [ ] Kafka topics are created and accessible
- [ ] Dapr sidecars are injected and communicating
- [ ] Load tests pass with acceptable performance
- [ ] Security scans pass
- [ ] Backup procedures are tested
- [ ] Monitoring dashboards are accessible
- [ ] Failover procedures are documented

## Rollback Procedures

To rollback a deployment:
```bash
helm rollback todo-app-prod
```

## Conclusion

The Todo Intelligence Platform is now deployed and ready for production use. The platform features a robust, scalable, and observable architecture with full CI/CD capabilities.