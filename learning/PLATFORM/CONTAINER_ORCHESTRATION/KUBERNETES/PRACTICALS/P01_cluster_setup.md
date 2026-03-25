# P01 — Cluster Setup

## Goal
Set up a local Kubernetes cluster and get familiar with kubectl.

---

## Option A: Minikube (Easiest)

```bash
# Install
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start cluster
minikube start --driver=docker --cpus=4 --memory=8192

# Start with multiple nodes
minikube start --nodes=3 --driver=docker

# Check status
minikube status
kubectl get nodes

# Enable useful addons
minikube addons enable ingress
minikube addons enable metrics-server
minikube addons enable dashboard

# Access dashboard
minikube dashboard

# Stop/delete
minikube stop
minikube delete
```

---

## Option B: Kind (K8s in Docker)

```bash
# Install kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.22.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

# Multi-node cluster config
cat > kind-config.yaml << 'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
EOF

kind create cluster --config kind-config.yaml --name my-cluster

# Get kubeconfig
kind get kubeconfig --name my-cluster > ~/.kube/config

kubectl get nodes
```

---

## Option C: k3s (Lightweight, Production-like)

```bash
# Single command install
curl -sfL https://get.k3s.io | sh -

sudo k3s kubectl get nodes

# Copy config for kubectl
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
```

---

## Step: Install and Configure kubectl

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# Verify
kubectl version --client

# View cluster info
kubectl cluster-info

# View config
kubectl config view
kubectl config get-contexts
kubectl config current-context
```

---

## Step: kubectl Cheat Sheet Practice

```bash
# Namespace operations
kubectl create namespace test
kubectl get namespaces
kubectl config set-context --current --namespace=test

# Quick pod run (debugging)
kubectl run debug --image=busybox --rm -it -- sh

# Get all resources
kubectl get all -n default

# Wide output (shows node, IP)
kubectl get pods -o wide

# YAML output
kubectl get pod mypod -o yaml

# JSON with jsonpath
kubectl get nodes -o jsonpath='{.items[*].metadata.name}'

# Watch (live updates)
kubectl get pods -w

# Explain any resource
kubectl explain pod.spec.containers
kubectl explain deployment.spec.strategy

# Force delete stuck pod
kubectl delete pod mypod --grace-period=0 --force
```

---

## Step: Install Useful Tools

```bash
# k9s — terminal UI
curl -sS https://webinstall.dev/k9s | bash
# or: brew install derailed/k9s/k9s

# kubectx + kubens — context/namespace switcher
brew install kubectx
# or: sudo apt install kubectx

# stern — multi-pod log tailing
brew install stern

# helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

---

## Checkpoint
- [ ] Cluster running with 3+ nodes
- [ ] kubectl configured and working
- [ ] `kubectl get nodes` shows Ready status
- [ ] Can exec into a pod and reach the internet
- [ ] Metrics server working (`kubectl top nodes`)
