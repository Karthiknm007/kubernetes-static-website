# CloudSpace – Static Website Deployment on Kubernetes

A hands-on project demonstrating how to build a static website, containerize it using Docker, publish the image to Docker Hub, and deploy it on a Kubernetes cluster running on AWS EC2.

## Project Overview

CloudSpace is a static website deployed using Docker and Kubernetes. This project demonstrates containerization, Kubernetes deployments, NodePort services, scaling, self-healing, rolling updates, and rollback.

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Kubernetes (kubeadm)
- Docker
- Docker Hub
- Nginx
- HTML
- CSS
- JavaScript
- YAML

## Project Architecture

1. Created a static website using HTML, CSS and JavaScript.
2. Used Docker to build a container image with Nginx.
3. Published the Docker image to Docker Hub.
4. Deployed the application on a Kubernetes cluster.
5. Exposed the application using a NodePort service.
6. Tested scaling, self-healing, application updates and rollback.

## Project Structure

```text
kubernetes-static-website/
│
├── website/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── Screenshots/
│
├── Dockerfile
├── deployment.yml
├── service.yml
└── README.md
```

## Docker Image

Docker Hub repository:

https://hub.docker.com/r/whitedeath007/cloudspace-website

Available project versions:
- v1
- v2

Build and push the first version:

```bash
# Build the Docker image
docker build -t cloudspace-website:v1 .

# Run the container locally
docker run -d -p 8080:80 --name cloudspace cloudspace-website:v1

docker push whitedeath007/cloudspace-website:v1
```

## Kubernetes Deployment

The application was deployed in a dedicated namespace named `demo`.

Create the namespace:

```bash
kubectl create namespace demo
```

Apply the deployment:

```bash
kubectl apply -f deployment.yml
```

Apply the service:

```bash
kubectl apply -f service.yml
```

## Kubernetes Configuration

- Deployment: `demo-deployment`
- Namespace: `demo`
- Initial replicas: 2
- Container port: 80
- Service: `demo-service`
- Service type: NodePort
- NodePort: 30080

## Verification Commands

Check cluster nodes:

```bash
kubectl get nodes -o wide
```

Check deployments:

```bash
kubectl get deployments -n demo
```

Check pods:

```bash
kubectl get pods -n demo -o wide
```

Check services:

```bash
kubectl get svc -n demo
```

## Practical Tests Performed

### 1. Application Deployment
Deployed the CloudSpace website using a Kubernetes Deployment with two replicas.

### 2. NodePort Service
Exposed the application through NodePort 30080 and accessed it using the worker node's public IP address.

### 3. Self-Healing
Deleted a running Pod and verified that Kubernetes automatically created a replacement Pod.

### 4. Scaling
Scaled the Deployment from two replicas to four and then scaled it back to two.

```bash
kubectl scale deployment demo-deployment --replicas=4 -n demo
kubectl scale deployment demo-deployment --replicas=2 -n demo
```

### 5. Application Update
Updated the website to version 2, built and pushed the updated Docker image, and deployed the new version.

### 6. Rollback
Performed a Kubernetes rollout rollback to restore the previous application version.

```bash
kubectl rollout undo deployment/demo-deployment -n demo
```

Verify rollout status:

```bash
kubectl rollout status deployment/demo-deployment -n demo
```

## Learning Outcomes

Through this project, I gained practical experience with:

- Docker image creation and publishing.
- Kubernetes Deployments and Services.
- Namespace management.
- Pod lifecycle and self-healing.
- Application scaling.
- Rolling updates and rollback.
- Exposing applications using NodePort.
- Deploying containerized applications on AWS EC2.

## Screenshots

Project screenshots are available in the `Screenshots/` directory. They document the Kubernetes cluster, application deployment, Docker Hub images, website access, scaling, self-healing, updates and rollback.

## Author

**Karthik N.M.**

Cloud and AWS Enthusiast | MCA Graduate
