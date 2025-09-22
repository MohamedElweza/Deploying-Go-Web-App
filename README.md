# 🚀 End-to-End DevOps Pipeline - Golang Web Application

A complete DevOps implementation demonstrating modern CI/CD practices with a Golang web application using containerization, Kubernetes, GitOps, and infrastructure as code.

## 🏗️ Architecture Overview

![DevOps Architecture](./Project_Architecture.png)

This project showcases a complete GitOps workflow:
```
Developer → GitHub → GitHub Actions → Docker Registry → ArgoCD → Kubernetes
```

## 🛠️ Tech Stack

- **Language**: Go 1.21+
- **Containerization**: Docker (Multi-stage builds)
- **Orchestration**: Kubernetes (EKS/GKE/AKS)
- **CI/CD**: GitHub Actions + ArgoCD
- **Package Management**: Helm Charts
- **GitOps**: ArgoCD
- **Ingress**: NGINX + Custom Domain

## 📁 Project Structure

```
go-web-app-devops/
├── helm/                             # Helm charts
├── ./Dockerfile                      # Dockerfile
├── k8s/manifests/                    # Kubernetes YAML
├── .github/workflows/                # CI/CD pipelines
├── gitops/argocd                     # ArgoCd files
├── eks                               # EKS configurations
└── ingress-controller/nginx/         # Ingress rules
```

## 🚀 Quick Start

### Prerequisites
- Go 1.21+, Docker, kubectl, Helm
- Kubernetes cluster (EKS/GKE/AKS)
- Container registry access

### Local Development
```bash
# Clone repository
git clone https://github.com/your-username/go-web-app-devops.git
cd go-web-app-devops

# Run locally
go run cmd/server/main.go

# Build with Docker
docker build -f deployments/docker/Dockerfile -t go-web-app:latest .
```

### Deployment Setup

1. **Create Kubernetes Cluster**
```bash
# AWS EKS example
eksctl create cluster --name go-web-app-cluster --region us-west-2
```

2. **Install ArgoCD**
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

3. **Deploy with Helm**
```bash
# Development
helm install go-web-app-dev ./deployments/k8s/helm -f ./deployments/k8s/helm/dev/values.yaml

# Production
helm install go-web-app-prod ./deployments/k8s/helm -f ./deployments/k8s/helm/prod/values.yaml
```

## 🔄 CI/CD Pipeline

### Continuous Integration
- **Trigger**: Push to main branch
- **Process**: Code → Test → Build → Docker Image → Registry
- **Tools**: GitHub Actions, Docker multi-stage builds

### Continuous Deployment
- **Process**: ArgoCD monitors Git → Syncs K8s manifests → Deploys to cluster
- **GitOps**: Declarative deployment with Helm charts
- **Environments**: Separate configurations for dev/staging/prod

## ⚙️ Configuration

### Environment Values
```yaml
# dev/values.yaml
replicaCount: 1
image:
  tag: latest
resources:
  limits:
    memory: "256Mi"

# prod/values.yaml  
replicaCount: 3
image:
  tag: stable
resources:
  limits:
    memory: "512Mi"
autoscaling:
  enabled: true
```

## 🌐 Access & DNS

The application is accessible via:
- **Development**: `dev.yourdomain.com`
- **Production**: `yourdomain.com`
- **Health Check**: `/health` endpoint

## 📊 Key Features

- ✅ **Multi-stage Docker builds** for optimized images
- ✅ **GitOps deployment** with ArgoCD
- ✅ **Multi-environment** configurations (dev/staging/prod)
- ✅ **Automated testing** and security scanning
- ✅ **Infrastructure as Code** with Kubernetes manifests
- ✅ **Custom domain** with SSL/TLS termination
- ✅ **Auto-scaling** and resource management

## 🔍 Monitoring

Basic health checks and metrics:
```bash
# Check application health
curl https://yourdomain.com/health

# Check Kubernetes status
kubectl get pods -n production
kubectl get ingress -n production
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests: `go test ./...`
5. Submit a pull request

## 📞 Support
- 🐛 **Issues**: [GitHub Issues](https://github.com/MohamedElweza/Deploying-Go-Web-App/issues)
- 📧 **Contact**: mohamed.farouk1702@gmail.com

## 📄 License
MIT License - see [LICENSE](LICENSE) file for details.

---

**Ready to deploy? 🚀** This setup provides a production-ready DevOps pipeline for Golang applications with modern best practices and GitOps workflows.
