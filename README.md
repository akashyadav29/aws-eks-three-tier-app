# 🚀 AWS EKS Three-Tier MERN Application Deployment

A production-style Three-Tier MERN (MongoDB, Express.js, React.js, Node.js) application deployed on **Amazon EKS** using **Docker**, **Amazon ECR**, **Kubernetes**, **AWS ALB Ingress Controller**, and **MongoDB Persistent Volumes**.

---

## 📌 Architecture

```
                    Internet
                        │
                        ▼
             AWS Application Load Balancer
                        │
                  Kubernetes Ingress
                        │
        ┌───────────────┴───────────────┐
        ▼                               ▼
 React Frontend Service          Node.js Backend Service
                                         │
                                         ▼
                              MongoDB Stateful Database
                                         │
                              Persistent Volume (PV/PVC)
```

---

## 🛠 Tech Stack

- React.js
- Node.js
- Express.js
- MongoDB
- Docker
- Amazon ECR
- Amazon EKS
- Kubernetes
- AWS Load Balancer Controller
- Application Load Balancer (ALB)
- Persistent Volume & Persistent Volume Claim

---

## 📁 Project Structure

```
aws-eks-three-tier-app/
│
├── Application-Code/
│   ├── frontend/
│   └── backend/
│
├── Kubernetes-Manifests-file/
│   ├── Backend/
│   ├── Frontend/
│   ├── Database/
│   └── ingress.yaml
│
└── README.md
```

---

## 🚀 Features

- Three-tier architecture
- Containerized using Docker
- Docker images stored in Amazon ECR
- Kubernetes Deployments & Services
- MongoDB Persistent Storage
- AWS ALB Ingress
- High Availability using ReplicaSets
- Health Checks (Readiness & Liveness Probes)

---

## ⚙️ Deployment Workflow

```
Developer
    │
    ▼
Docker Build
    │
    ▼
Amazon ECR
    │
    ▼
Amazon EKS
    │
    ▼
Deployments
    │
    ▼
Services
    │
    ▼
Ingress
    │
    ▼
AWS Application Load Balancer
    │
    ▼
Browser
```

---

# Docker Build

### Frontend

```bash
docker build -t appfrontend .
docker tag appfrontend:latest <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/appfrontend:latest
docker push <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/appfrontend:latest
```

### Backend

```bash
docker build -t appbackend .
docker tag appbackend:latest <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/appbackend:latest
docker push <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/appbackend:latest
```

---

# Kubernetes Deployment

```bash
kubectl apply -f Kubernetes-Manifests-file/
```

Verify

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

---

# Ingress

The application is exposed using the AWS Load Balancer Controller.

```
/        ---> React Frontend
/api     ---> Node.js Backend
```

---

# MongoDB Storage

- Persistent Volume
- Persistent Volume Claim
- Kubernetes Secret for Credentials

---

# Health Checks

Backend exposes

```
GET /ok
```

Used for:

- Readiness Probe
- Liveness Probe

---

# Screenshots

Add screenshots here after deployment.

## Application

```
screenshots/app.png
```

## Pods

```
screenshots/pods.png
```

## Services

```
screenshots/services.png
```

## Ingress

```
screenshots/ingress.png
```

## AWS Load Balancer

```
screenshots/alb.png
```
<img width="960" height="540" alt="Screenshot 2026-07-21 075452" src="https://github.com/user-attachments/assets/bcaacd5b-385c-45df-bd73-0c352784101a" />


---

# Challenges Faced

### AWS Load Balancer Controller IAM Permissions

Resolved missing permissions:

- ec2:GetSecurityGroupsForVpc
- elasticloadbalancing:DescribeListenerAttributes

by updating the IAM Policy for the AWS Load Balancer Controller.

---

### React Environment Variables

Initially, the frontend could not communicate with the backend because `REACT_APP_BACKEND_URL` was configured in the Kubernetes Deployment after the Docker image had already been built.

Since React environment variables are embedded during the build process, the frontend was updated to use a relative API path:

```javascript
const apiUrl = "/api/tasks";
```

This allows the AWS ALB Ingress to route API requests correctly.

---

# Future Improvements

- Jenkins CI/CD Pipeline
- Argo CD GitOps
- Prometheus Monitoring
- Grafana Dashboard
- Terraform Infrastructure as Code
- HTTPS using ACM
- Route53 Custom Domain
- Horizontal Pod Autoscaler (HPA)

---

# Learning Outcomes

- Docker Image Creation
- Amazon ECR
- Amazon EKS
- Kubernetes Deployments
- Kubernetes Services
- Persistent Volumes
- AWS ALB Ingress Controller
- IAM Roles for Service Accounts (IRSA)
- Kubernetes Secrets
- Production Troubleshooting
- MERN Application Deployment

---
