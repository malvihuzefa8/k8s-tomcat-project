# Spring Boot App Deployment on Self-Managed Kubernetes

A hands-on DevOps project: a Java Spring Boot application is built and deployed automatically to a **self-managed (open-source) Kubernetes cluster** using a **Jenkins CI/CD pipeline**, Maven and Docker.

> Items marked **[EDIT]** are details only you know (versions, image name, IPs). Fill them in or delete the line before publishing.

---

## Overview

- Set up a Kubernetes cluster from scratch: **1 control plane node + 1 worker node** (not a managed service like EKS).
- Built a **Jenkins pipeline (`Jenkinsfile`)** that compiles the app with **Maven**, packages it as a **Docker image** (pushed to Docker Hub) and deploys it to the cluster.
- Defined the Kubernetes deployment in **`kubedeploy.yaml`**.
- Result: code commit to running application on Kubernetes, with no manual build or deploy steps.

## Architecture

```
Developer ──push──▶ GitHub ──▶ Jenkins ──▶ Maven build ──▶ Docker image ──▶ Kubernetes cluster
                                                                              ├─ Control plane node
                                                                              └─ Worker node (runs the app pods)
```

## Tech Stack

| Area | Tool |
|---|---|
| Application | Java, Spring Boot (Tomcat) |
| Build | Maven (`pom.xml`, Maven wrapper) |
| Containerization | Docker (`Dockerfile`) |
| CI/CD | Jenkins (`Jenkinsfile`) |
| Orchestration | Kubernetes (self-managed, 1 control plane + 1 worker), set up with kubeadm |
| Networking | Flannel (CNI) |
| Cloud | AWS EC2, Ubuntu (`m7i-flex.large`) |
| Image registry | Docker Hub (`huzefa2612/k8s-project-repo:webapp`) |
| Source control | Git, GitHub |

## Repository Structure

```
.
├── Jenkinsfile        # CI/CD pipeline definition
├── Dockerfile         # Builds the application image
├── kubedeploy.yaml    # Kubernetes deployment manifest
├── pom.xml            # Maven build configuration
├── mvnw / mvnw.cmd    # Maven wrapper
└── src/               # Spring Boot application source
```

## Kubernetes Cluster Setup

1. Prepared two Ubuntu servers on **AWS EC2** (`m7i-flex.large`): one **control plane** node and one **worker** node.
2. Installed a container runtime and the Kubernetes tools (`kubeadm`, `kubelet`, `kubectl`) on both nodes.
3. Initialized the control plane with `kubeadm init` and configured `kubectl` access.
4. Installed the **Flannel** pod network (CNI) plugin.
5. Joined the worker node to the cluster with `kubeadm join`.
6. Verified the cluster:

```bash
kubectl get nodes
```

Expected: both nodes show `Ready`.

## CI/CD Pipeline

The `Jenkinsfile` defines these stages: **[EDIT: match your actual stage names]**

| Stage | What it does |
|---|---|
| Checkout | Pulls the latest code from GitHub |
| Build | Compiles and packages the app with `mvn clean package` |
| Docker Build | Builds the Docker image from the `Dockerfile` |
| Push Image | Pushes the image to Docker Hub (`huzefa2612/k8s-project-repo:webapp`) |
| Deploy | Applies `kubedeploy.yaml` to the Kubernetes cluster |

## How to Run

**Build locally**
```bash
./mvnw clean package
docker build -t huzefa2612/k8s-project-repo:webapp .
```

**Deploy to Kubernetes**
```bash
kubectl apply -f kubedeploy.yaml
kubectl get pods
kubectl get svc
```

**Access the application**
```
http://<worker-node-ip>:<node-port>   # [EDIT: port from kubedeploy.yaml]
```

## Screenshots

Add screenshots here for a stronger README:
- Jenkins pipeline run (all stages green)
- `kubectl get nodes` showing both nodes `Ready`
- `kubectl get pods` showing the app running
- The application open in the browser

## What I Learned

- Building a Kubernetes cluster manually: control plane, worker node, networking and joining nodes.
- Writing a Jenkins pipeline as code for a Maven and Docker based Java application.
- Deploying containers to Kubernetes with a deployment manifest and troubleshooting pod and build failures.

## Author

**Huzefa Malvi** | [LinkedIn](https://linkedin.com/in/huzefa-malvi) | [GitHub](https://github.com/malvihuzefa8)
