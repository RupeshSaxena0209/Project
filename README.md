This project demonstrates a full CI/CD pipeline using GitHub Actions, Docker, Docker Hub.

### 🧩 Pipeline Overview
1. **CI**: GitHub Actions cloud runner builds, tests, and pushes image to Docker Hub.
2. **CD**: Self-hosted runner on your PC applies Kubernetes manifests and redeploys on Minikube.

### 🧱 Kubernetes Manifests
Located in the `k8s/` folder:
- `deployment.yaml`
- `service.yaml`

### 🧰 Local Setup

```bash
docker-compose up --build
```

### 🧪 GitHub Actions Secrets
- `DOCKERHUB_USERNAME` = ---------
- `DOCKERHUB_TOKEN` = <your Docker Hub access token>

### ☸️ Minikube Commands

```bash
minikube start
kubectl create deployment flask-demo --image=rupesh329/flask-ci-cd-demo:latest
kubectl expose deployment flask-demo --type=NodePort --port=5000
minikube service flask-demo
```

### 🌐 Access
Once deployed:
```
http://<minikube-ip>:30000
```
### ✅ Verify
- CI/CD passes in GitHub Actions
- Docker image appears in Docker Hub (`Dockerid/flask-ci-cd-demo:latest`)
- Accessible at Minikube service URL
