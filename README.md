# Argo CD Guestbook Deployment

## 🚀 Live Demo
Access the application at: http://localhost:8082

## 📋 Prerequisites
- Kubernetes cluster (Minikube)
- Argo CD installed
- kubectl configured

## 🔧 Deployment Files
- deployment.yaml - Guestbook application deployment
- service.yaml - Service to expose the application

## ✅ Deployment Status
- Pod: Running (1/1)
- Service: ClusterIP exposed
- Health: Healthy

## 🌐 Access the App
\\\ash
kubectl port-forward svc/guestbook-ui 8082:80
\\\
Then open: http://localhost:8082

## 📊 Argo CD Management
Application managed via Argo CD GitOps workflow
