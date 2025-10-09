# Multi-Cluster Deployment using Argo CD (Hub-Spoke Architecture)

This project demonstrates **GitOps-based multi-cluster deployment** using **Argo CD** in a **Hub-Spoke architecture**.  
The **Hub cluster** hosts the Argo CD control plane, which manages and synchronizes application deployments across multiple **Spoke (remote)** clusters — ensuring scalability, isolation, and centralized management.

---

## Architecture Overview

<img width="1024" height="477" alt="Untitled design (11)" src="https://github.com/user-attachments/assets/8d87b46a-0423-454d-a218-98f78f0589d1" />

- **Hub Cluster:** Runs the Argo CD control plane and manages configurations.  
- **Spoke Clusters:** Receive app manifests from the Hub and deploy apps locally.  
- **GitOps Flow:** Any change in Git triggers automatic syncs across clusters.

---

## Tech Stack

- **Kubernetes (EKS)** — Multi-cluster setup (Hub + Spokes)  
- **Argo CD** — GitOps-based continuous deployment  
- **GitHub** — Version control for manifests  
- **YAML** — Application manifests  
- **AWS CLI & kubectl** — Cluster and resource management  

---

## Setup Guide

### 1. Create EKS Clusters
Create one **Hub** and two **Spoke** clusters using `eksctl`:
```bash
eksctl create cluster --name hub-cluster --region us-east-1
eksctl create cluster --name spoke-cluster-1 --region us-east-1
eksctl create cluster --name spoke-cluster-2 --region us-east-1
```

### 2. Install Argo CD on Hub Cluster
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 3. Expose Argo CD Server
```bash
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'
kubectl get svc argocd-server -n argocd
```

### 4. Login to Argo DC
```bash
argocd login <hub-node-ip>:<nodeport> --username admin --password <your-password> --insecure
```

### 5. Add Spoke Cluster
```bash
argocd cluster add <context-name-of-spoke-cluster-1>
argocd cluster add <context-name-of-spoke-cluster-2>
```

### 6. Deploy the Guestbook App
```bash
argocd app create guestbook \
  --repo https://github.com/argoproj/argocd-example-apps.git \
  --path guestbook \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace guestbook

argocd app sync guestbook
```

## Results

Centralized management of multiple clusters  
Automated application sync and self-healing  
Clear separation between environments (Dev, Stage, Prod)  
Full GitOps workflow with minimal manual intervention  

---

## 📁 Repository Structure
```
├── manifests/
│ ├── guest-book/
│   └── configmap.yml/
    └── deployment.yml/
    └── service.yml/
├── README.md
```

## 🔗 GitHub Repository

[👉 View Repository on GitHub](https://github.com/sarfraj89/argocd-hub-spoke-project)

---

## 🧑‍💻 Author

**Sarfraj Khan**  
DevOps Engineer | Cloud & Kubernetes Enthusiast  
🌐 [LinkedIn](https://www.linkedin.com/in/sarfraj-khan-524a86336/)

---

## 🏷️ Tags

`#DevOps` `#Kubernetes` `#ArgoCD` `#GitOps` `#MultiCluster` `#CloudNative`
