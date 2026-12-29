# CI/CD Pipeline Using Jenkins, Docker & Kubernetes

An end-to-end automated CI/CD pipeline built on **AWS EC2** that containerizes a Python Flask microservice using **Docker**, pushes the image to **Docker Hub**, and deploys it onto a **Kubernetes (K3s)** cluster with zero-downtime rolling updates using **Jenkins**.

## Architecture Workflow
1. **Source Control (GitHub):** Developer pushes application code, `Dockerfile`, Kubernetes manifests (`k8s.yaml`), and declarative `Jenkinsfile`.
2. **CI Automation (Jenkins):** Jenkins pulls the latest code from the `main` branch.
3. **Containerization (Docker):** Builds a lightweight Python 3.11 container image (`yenugaganeshkumarreddy/devops-demo:latest`).
4. **Artifact Registry (Docker Hub):** Authenticates securely via Jenkins Credentials (`dockerhub-creds`) and pushes the image to Docker Hub.
5. **CD & Orchestration (Kubernetes / K3s):** Applies `k8s.yaml` to run **2 high-availability replicas** and performs a rolling restart (`kubectl rollout restart`) exposed via a `NodePort` service on port `30007`.

## Tech Stack
* **Cloud Infrastructure:** AWS EC2 (Ubuntu Linux)
* **CI/CD Server:** Jenkins (Declarative Pipeline)
* **Containerization & Registry:** Docker, Docker Hub
* **Container Orchestration:** Kubernetes (K3s)
* **Application:** Python 3.11, Flask

## Project Structure
* `app.py` – Python Flask web service displaying live container hostname and `/health` endpoint.
* `requirements.txt` – Python dependencies (`Flask`).
* `Dockerfile` – Instructions to build the lightweight container image.
* `k8s.yaml` – Kubernetes Deployment (2 replicas) and NodePort Service (`30007`).
* `Jenkinsfile` – Declarative CI/CD pipeline stages (Build, Push, Deploy).

## Key Implementation Highlights
* **Zero-Downtime Deployment:** Configured `kubectl rollout restart deployment/devops-demo-deployment` in the pipeline so new pods become `Running` before old pods terminate.
* **Credential Security:** Managed Docker Hub authentication using Jenkins Credential Manager without hardcoding secrets in source control.
* **Resource Optimization:** Configured Linux swap memory and EBS storage expansion on AWS EC2 to run Jenkins, Docker daemon, and K3s smoothly.
