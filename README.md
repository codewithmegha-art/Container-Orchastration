MERN Application Deployment with Kubernetes, Helm, and Jenkins

This project demonstrates the deployment of a MERN (MongoDB, Express.js, React.js, Node.js) application using Kubernetes, Helm, and Jenkins CI/CD automation.

-------------------------Repo Info ------------------------------------------------------------------------------------------



The project is split into three repositories:

Container-Orchastration : -

Contains the Helm chart and Jenkinsfile for CI/CD automation.

Container-Orchastration-Backend :-

Contains the backend source code, Dockerfile, and Kubernetes deployment YAML for the backend service.

Container-Orchastrations-Frontend : -

Contains the frontend source code, Dockerfile, and Kubernetes deployment YAML for the frontend service.


------------------------ Project Structure ---------------------------------------------------------


📦 Project Structure
1. Backend (Node.js + Express.js)

Repository: Container-Orchastration-Backend

Dockerfile → Defines how to build the backend container image.

backend-deploy.yaml → Kubernetes Deployment + Service for the backend.



-----------------------Backend deplyment file --------------------------------------



apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend-service
  template:
    metadata:
      labels:
        app: backend-service
    spec:
      containers:
      - name: backend-service
        image: node-backend:latest
        ports:
        - containerPort: 3000
         env:
        - name: MONGO_URI
        value: "mongodb+srv://megha:MyPassword123@cluster0.aorqndq.mongodb.net/mernapp"

---
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend-service
  ports:
  - protocol: TCP
    port: 3000
    targetPort: 3000
  type: ClusterIP





-------------------------------------------------- Backend Dockerfile -------------------------------------



FROM node:16

# Create app directory
WORKDIR /usr/src/app

# Install app dependencies
# A wildcard is used to ensure both package.json AND package-lock.json are copied
# where available (npm@5+)
COPY package*.json ./
RUN npm install
# For production RUN npm ci --only=production

# Bundle app source
COPY . .

EXPOSE 3000

#Define the command
CMD [ "node", "index.js" ]




2. Frontend (React.js)

Repository: Container-Orchastrations-Frontend

Dockerfile → Defines how to build the frontend container image.

frontend-deploy.yaml → Kubernetes Deployment + Service for the frontend.


------------------------------------ Frontend Deploy -----------------------------------------------------------



apiVersion: apps/v1
kind: Deployment
metadata:
  name: react-frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: react-frontend
  template:
    metadata:
      labels:
        app: react-frontend
    spec:
      containers:
      - name: react-frontend
        # Use the same name you built locally
        image: react-frontend:latest
        imagePullPolicy: IfNotPresent  # Important: prevents K8s from trying to pull from Docker Hub
        ports:
        - containerPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: react-frontend-service
spec:
  selector:
    app: react-frontend
  ports:
    - protocol: TCP
      port: 80          # External port
      targetPort: 80    # Container port
  type: NodePort       # Exposes service on a random node port




------------------------------------ Frontend Dockerfile ---------------------------------------------------------



# ---- build stage ----
FROM node:16-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci --legacy-peer-deps --no-audit --no-fund
COPY . .
# build React app
RUN npm run build

# ---- nginx stage ----
FROM nginx:1.27-alpine
# copy compiled build to nginx
COPY --from=build /app/build /usr/share/nginx/html
# overwrite default nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]




------------------------------------------------- Helm Chart -----------------------------------------------------------------




  3. Helm Chart

Repository: Container-Orchastration

charts/learnerreport/Chart.yaml → Defines Helm chart metadata.

charts/learnerreport/values.yaml → Contains configurable values (replica count, image name, service type, etc.).

charts/learnerreport/templates/ → Kubernetes manifests templated for Helm (deployment, service, ingress, configmaps).




------------------------ Below Helm Chart file --------------------------------------------------------------------- 



------------------------------------------------------ Jenkins File -------------------------------------------------------


pipeline {
    agent any

    environment {
        FRONTEND_IMAGE = "react-frontend"
        BACKEND_IMAGE = "node-backend"
        IMAGE_TAG = "${BUILD_NUMBER}"   // unique tag per build
        CLUSTER_NAME = "my-cluster"
        HELM_RELEASE = "mern-stack"
        HELM_CHART = "myapp-helm"
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo "Cloning repos..."
                // Clone both frontend and backend
                sh '''
                rm -rf Container-Orchastrations-Frontend Container-Orchastration-Backend
                git clone https://github.com/codewithmegha-art/Container-Orchastrations-Frontend.git
                git clone https://github.com/codewithmegha-art/Container-Orchastration-Backend.git
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                echo "Building Docker images for frontend & backend..."
                dir('Container-Orchastrations-Frontend') {
                    sh 'docker build -t $FRONTEND_IMAGE:$IMAGE_TAG .'
                }
                dir('Container-Orchastration-Backend') {
                    sh 'docker build -t $BACKEND_IMAGE:$IMAGE_TAG .'
                }
            }
        }

        stage('Load Images into Kind Cluster') {
            steps {
                echo "Loading Docker images into Kind cluster..."
                sh 'kind load docker-image $FRONTEND_IMAGE:$IMAGE_TAG --name $CLUSTER_NAME'
                sh 'kind load docker-image $BACKEND_IMAGE:$IMAGE_TAG --name $CLUSTER_NAME'
            }
        }

        stage('Helm Deploy') {
            steps {
                echo "Deploying Helm chart to Kind cluster..."
                sh '''
                helm upgrade --install $HELM_RELEASE $HELM_CHART/ \
                  --set frontend.image=$FRONTEND_IMAGE:$IMAGE_TAG \
                  --set backend.image=$BACKEND_IMAGE:$IMAGE_TAG
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Deployment successful on Kind cluster!"
        }
        failure {
            echo "❌ Deployment failed!"
        }
    }
}


4. Jenkins Pipeline (CI/CD)

Repository: Container-Orchastration

Jenkinsfile → Defines a Groovy pipeline for automating:

Build Docker images (frontend & backend).

Push images to DockerHub (or another registry).

Deploy the application using Helm into Kubernetes.



-------------------------------------🚀 Deployment Workflow --------------------------------------------------------

Clone repositories  :- 

git clone https://github.com/codewithmegha-art/Container-Orchastration.git
git clone https://github.com/codewithmegha-art/Container-Orchastration-Backend.git
git clone https://github.com/codewithmegha-art/Container-Orchastrations-Frontend.git



Build Docker images
From each repo, build and push the Docker images:

# Backend
cd Container-Orchastration-Backend
docker build -t mern-backend:latest .

# Frontend
cd ../Container-Orchastrations-Frontend
docker build -t mern-frontend:latest .



3. Load images into Kind
kind load docker-image mern-backend:latest
kind load docker-image mern-frontend:latest


4. Apply Kubernetes deployments (direct method)
kubectl apply -f backend-deploy.yaml
kubectl apply -f frontend-deploy.yaml


5. Deploy using Helm (recommended)
cd ../Container-Orchastration/charts
helm install learnerreport ./learnerreport


6. Verify deployment
kubectl get pods
kubectl get svc



🛠 Challenges & Solutions

Challenge: Kind does not pull from DockerHub by default.
Solution: Used kind load docker-image to load locally built images into Kind cluster.

Challenge: Maintaining multiple services (frontend + backend).
Solution: Created separate Dockerfiles & deployments, then unified with a Helm chart.

Challenge: Automating CI/CD.
Solution: Jenkins pipeline automates building, loading, and deploying using Helm.


📊 Summary

Backend & Frontend → Dockerized, with Kubernetes YAMLs.

Helm Chart → Simplifies deployment and configuration.

Jenkinsfile → Automates build, load, and deployment on Kind cluster.



