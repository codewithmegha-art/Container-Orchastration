# Container-Orchastration

📄 Documentation: MERN Stack Deployment on Kubernetes using Kind and Jenkins
1. Introduction

This document explains the process of deploying a MERN (MongoDB, Express, React, Node.js) application on a Kubernetes cluster using Kind (Kubernetes in Docker) and automating the CI/CD pipeline with Jenkins. The process avoids using Helm charts, ensuring a deeper hands-on understanding of Kubernetes manifests and configurations.

2. Tools and Technologies Used

Kind – To create a local Kubernetes cluster.

Docker – To containerize the MERN stack services.

Kubernetes (kubectl) – For deployment, services, and configuration management.

Jenkins – For CI/CD automation.

GitHub – For source code management.

YAML Manifests – Instead of Helm charts for Kubernetes deployments.

3. Architecture

The deployment consists of:

Frontend (React) – Runs on Node.js and served via Kubernetes Service.

Backend (Express + Node.js) – Provides REST APIs.

Database (MongoDB) – Stateful workload managed with PersistentVolume and PersistentVolumeClaim.

Ingress – To route external traffic to frontend and backend.

4. Steps Followed
Step 1: Setting up Kind Cluster
kind create cluster --name mern-cluster
kubectl cluster-info --context kind-mern-cluster


✅ Verified cluster nodes and pods with:

kubectl get nodes
kubectl get pods -A

Step 2: Containerization with Docker

Created Dockerfiles for frontend and backend.

Built and tagged images:

docker build -t mern-frontend:1.0 ./frontend
docker build -t mern-backend:1.0 ./backend
docker build -t mern-mongo:1.0 ./mongo


Loaded images into Kind:

kind load docker-image mern-frontend:1.0
kind load docker-image mern-backend:1.0
kind load docker-image mern-mongo:1.0

Step 3: Kubernetes Manifests (No Helm Used)

Created YAML files:

frontend-deployment.yaml

backend-deployment.yaml

mongo-deployment.yaml

services.yaml

ingress.yaml

pvc.yaml (for MongoDB persistence)

Applied configs:

kubectl apply -f k8s/


Verified:

kubectl get pods
kubectl get svc

Step 4: Jenkins Setup

Installed Jenkins on EC2 / VM.

Installed necessary plugins: Docker, Kubernetes CLI, Git.

Configured GitHub repo credentials.

Created Jenkinsfile pipeline:

pipeline {
    agent any
    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/username/mern-app.git'
            }
        }
        stage('Build Docker Images') {
            steps {
                sh 'docker build -t mern-frontend:latest ./frontend'
                sh 'docker build -t mern-backend:latest ./backend'
            }
        }
        stage('Load Images to Kind') {
            steps {
                sh 'kind load docker-image mern-frontend:latest'
                sh 'kind load docker-image mern-backend:latest'
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }
    }
}