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
