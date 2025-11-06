# 🚀 Argo CD on EKS – GitOps Made Easy

This README serves as a **complete hands-on guide** to installing and learning **Argo CD** on **Amazon EKS (Elastic Kubernetes Service)**.
It covers step-by-step installation, GitOps workflow, and essential Argo CD concepts with examples.

---

## 📚 What You’ll Learn

* ✅ How to **install Argo CD** on an existing **EKS Cluster**
* ✅ Understand **Argo CD Core Concepts** – Applications, Sync, Prune, and Self-Heal
* ✅ How to **access the Argo CD UI** securely
* ✅ How to **deploy a sample application** using GitOps
* ✅ Learn about **ApplicationSet** and **Rollouts (Canary / Blue-Green)** basics

---

## 🧠 Argo CD Overview

**Argo CD** (Argo Continuous Delivery) is a **GitOps tool** for Kubernetes that synchronizes Kubernetes manifests from Git repositories into your cluster.

### 🔑 Key Features

* Declarative Git-based configuration
* Real-time synchronization and drift detection
* Automated deployments (auto-sync)
* Integration with Helm, and plain YAML
* Rollback and version history

---

## 🧩 Argo CD Core Concepts

| Concept            | Description                                                                                         |
| ------------------ | --------------------------------------------------------------------------------------------------- |
| **Application**    | Defines what to deploy (source), and where (destination).                                           |
| **Source**         | Points to a Git repo, path, and revision that contains Kubernetes manifests or Helm charts.         |
| **Destination**    | Defines the target cluster and namespace for deployment.                                            |
| **Sync**           | Aligns the live cluster state with the Git repository state.                                        |
| **Prune**          | Deletes resources removed from the Git repo.                                                        |
| **Self-Heal**      | Automatically reverts manual cluster changes that drift from Git.                                   |
| **ApplicationSet** | Automates creation of multiple Applications dynamically (e.g., multi-cluster or multi-environment). |

---

## ⚙️ Prerequisites

Before you begin, ensure you have:

* 🟢 AWS CLI configured (`aws configure`)
* 🟢 `kubectl` installed
* 🟢 `eksctl` installed
* 🟢 `helm` installed
* 🟢 An **EKS cluster** already created and accessible
* 🟢 A **GitHub repository** with sample manifests (optional demo app)

---


## 🧩 Step 1B: Install and Configure kubectl
```bash
curl -o kubectl https://s3.us-west-2.amazonaws.com/amazon-eks/1.29.0/2024-01-04/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --client
```

## ☸️ Step 1A: Connect to Your EKS Cluster

```bash
aws configure
aws eks update-kubeconfig --name <cluster-name> --region <region>
kubectl get nodes
```

## ⚙️ Step 1C: Install Helm 3

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

Ensure nodes are listed and ready.

---

## 🚀 Step 2: Install Argo CD in EKS

Create a namespace:

```bash
kubectl create namespace argocd
```

Use this values.yaml for exposing argocd in NodePort
```yaml
# Basic Argo CD values for NodePort exposure
server:
  service:
    type: NodePort
    nodePortHttp: 30080        # optional — choose a fixed NodePort (HTTP)
    nodePortHttps: 30443       # optional — choose a fixed NodePort (HTTPS)
    ports:
      http: 80
      https: 443
  ingress:
    enabled: false
  insecure: true                # serve UI without enforcing HTTPS (for lab use)
  extraArgs:
    - --insecure                # disable TLS redirection in ArgoCD server

configs:
  cm:
    # Disable TLS redirect so UI works over plain HTTP
    server.insecure: "true"

redis:
  enabled: true

controller:
  replicas: 1
repoServer:
  replicas: 1
applicationSet:https://www.youtube.com/watch?v=3tzMmhvD6p0&list=PLYrn63eEqAzYttcyB6On1oH35O5rxgDt4&index=3
  replicas: 1
```

Install Argo CD using the official Helm:
```bash
# Add and update the Argo Helm repo
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

# Install using the NodePort values file
helm upgrade --install argocd argo/argo-cd \
  -n argocd \
  -f values.yaml
```

Verify installation:

```bash
kubectl get pods -n argocd
```

---

## 🌐 Step 3: Access the Argo CD UI

Access via browser:
Allow ==30080== port in Worker Node Security Group 
```
https://<ec2-publicip>:30080
```

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o yaml
echo <base64secret> | base64 --decode
```

Login using:

```
Username: admin
Password: <decoded-password>
```

---

## 🧩 Step 4: Create Your First Application

Example Application YAML:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  destination:
    namespace: default
    server: https://kubernetes.default.svc
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: HEAD
    path: guestbook
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Apply it:

```bash
kubectl apply -f guestbook.yaml
```

---

## 🔁 Step 5: Sync Options in Argo CD

| Option          | Description                                     |
| --------------- | ----------------------------------------------- |
| **Manual Sync** | Deploys only when you click “Sync” or run CLI.  |
| **Auto Sync**   | Automatically applies changes when Git updates. |
| **Prune**       | Removes deleted resources from cluster.         |
| **Self-Heal**   | Fixes drifted or manually changed resources.    |

---

## 🧱 Step 6: Prune & Self-Heal Demo

1. Enable **Auto Sync** in UI or YAML.
2. Delete a file from Git repo.
3. Argo CD will **automatically prune** that resource.
4. Modify a resource directly on cluster — it will be **reverted (self-healed)**.

---

## 🧰 Step 7: Install Argo CD CLI (Optional)

```bash
brew install argocd  # macOS
# or
sudo curl -sSL -o /usr/local/bin/argocd \
  https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo chmod +x /usr/local/bin/argocd
```

Login:

```bash
argocd login localhost:8080
```

---

## 🧠 Bonus: ApplicationSet Example (Helm-based)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: helm-demo
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - cluster: dev
            url: https://kubernetes.default.svc
  template:
    metadata:
      name: '{{cluster}}-nginx'
    spec:
      project: default
      source:
        repoURL: https://charts.bitnami.com/bitnami
        chart: nginx
        targetRevision: 15.3.3
        helm:
          values: |
            service:
              type: ClusterIP
      destination:
        server: '{{url}}'
        namespace: default
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

---

## ✅ Verification

* Visit the Argo CD UI → Applications → Status should show **Synced & Healthy**
* Check resources in cluster:

  ```bash
  kubectl get all -n default
  ```

---

## 🧭 Summary

You’ve learned how to:

* Install Argo CD on EKS
* Access and manage Argo CD UI
* Create and manage Applications
* Understand Sync, Prune, and Self-Heal
* Deploy using Helm via ApplicationSet

---

## 📘 Next Steps

* Explore **Argo Rollouts** for Blue-Green / Canary deployments
* Integrate **Argo CD Notifications**
* Connect **GitHub Actions → Argo CD → EKS** for a full CI/CD pipeline

---

Would you like me to make this README **include a diagram (architecture + flow)** or **add Argo Rollouts section next** (for Part 2)?
