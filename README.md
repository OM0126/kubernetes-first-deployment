
# Kubernetes First Deployment

This is my first Kubernetes project using **Minikube**, **kubectl**, and an **Nginx Pod**.

In this project, I learned what a **Pod** is, how it works, and how Kubernetes creates and manages containers inside a cluster. I also learned how to write a simple YAML file, deploy a Pod, check its status, view logs, and troubleshoot basic issues.

This project is the first step in my Kubernetes learning journey. Understanding Pods is the foundation for building and deploying complete web applications on Kubernetes. In future projects, I will learn and use **Deployments**, **Services**, **ConfigMaps**, **Secrets**, **Ingress**, and other Kubernetes resources to deploy full-stack applications in a production-like environment.


---

# Technologies Used

* Kubernetes
* Minikube
* kubectl
* Docker
* Ubuntu Linux

---

# Project Structure

```text
kubernetes-first-deployment/
│── pods.yaml
└── README.md
```

---

# Requirements

Install these tools before starting:

* Docker
* kubectl
* Minikube

---

# Install kubectl

Download kubectl:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Make it executable:

```bash
chmod +x kubectl
```

Move it to your system path:

```bash
sudo mv kubectl /usr/local/bin/
```

Check the installation:

```bash
kubectl version --client
```

---

# Install Minikube

Download Minikube:

```bash
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
```

Install it:

```bash
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64
```

Check the installation:

```bash
minikube version
```

---

# Start Kubernetes

Start Minikube:

```bash
minikube start
```

Check Minikube status:

```bash
minikube status
```

Check the Kubernetes node:

```bash
kubectl get nodes
```

---

# Create the Pod

Create the Pod from the YAML file:

```bash
kubectl create -f pods.yaml
```

You can also use:

```bash
kubectl apply -f pods.yaml
```

---

# Check the Pod

Show all Pods:

```bash
kubectl get pods
```

Show more details:

```bash
kubectl get pods -o wide
```

---

# Describe the Pod

```bash
kubectl describe pod nginx
```

This command shows:

* Pod status
* Container details
* Image name
* Pod IP
* Events

---

# View Logs

```bash
kubectl logs nginx
```

---

# Access the Pod

Connect to Minikube:

```bash
minikube ssh
```

Check the Nginx page:

```bash
curl <POD-IP>
```

Example:

```bash
curl 10.244.0.3
```

Exit Minikube:

```bash
exit
```

---

# Commands Used in This Project

### Minikube Commands

Start the cluster

```bash
minikube start
```

Check cluster status

```bash
minikube status
```

Connect to the Minikube VM

```bash
minikube ssh
```

Open the Kubernetes Dashboard

```bash
minikube dashboard
```

Get the Minikube IP

```bash
minikube ip
```

Stop the cluster

```bash
minikube stop
```

Delete the cluster

```bash
minikube delete
```

---

### kubectl Commands

Check Kubernetes nodes

```bash
kubectl get nodes
```

Create resources

```bash
kubectl create -f pods.yaml
```

Apply resources

```bash
kubectl apply -f pods.yaml
```

List Pods

```bash
kubectl get pods
```

List Pods with more details

```bash
kubectl get pods -o wide
```

Describe a Pod

```bash
kubectl describe pod nginx
```

View Pod logs

```bash
kubectl logs nginx
```

Delete the Pod

```bash
kubectl delete pod nginx
```

Delete using the YAML file

```bash
kubectl delete -f pods.yaml
```

---

# Clean Up

Delete the Pod:

```bash
kubectl delete -f pods.yaml
```

Stop Minikube:

```bash
minikube stop
```

Delete the Minikube cluster:

```bash
minikube delete
```

---

# What I Learned

* How to install kubectl
* How to install Minikube
* How to start a Kubernetes cluster
* How to create a Pod using a YAML file
* How to check Pod status
* How to view Pod logs
* How to describe a Pod
* How to connect to Minikube
* How to delete Kubernetes resources

---

# Author

**Om**


