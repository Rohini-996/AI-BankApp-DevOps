pipeline {
    agent any

    environment {
        IMAGE_NAME = 'ai-bankapp-devops'
        DOCKERHUB_CREDENTIALS = 'dockerhub-credentials'
        NAMESPACE = 'bankapp'
        DEPLOYMENT = 'bankapp'
        CONTAINER_NAME = 'bankapp'
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test') {
            steps {
                sh '''
                    chmod +x mvnw
                    ./mvnw clean verify
                '''
            }
        }

        stage('Set Image Tag') {
            steps {
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        printf '%s' "$DOCKERHUB_TOKEN" | docker login \
                            -u "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker build \
                            -t "$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG" .
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        printf '%s' "$DOCKERHUB_TOKEN" | docker login \
                            -u "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker push \
                            "$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG"

                        docker logout
                    '''
                }
            }
        }

        stage('Check Kubernetes Access') {
            steps {
                sh '''
                    kubectl config current-context
                    kubectl get nodes
                    kubectl get deployment bankapp -n bankapp
                '''
            }
        }

        stage('Deploy to Kind') {
            steps { 
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                    kubectl set image deployment/bankapp \
                        bankapp="$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG" \
                        -n bankapp

                    kubectl rollout status deployment/bankapp \
                        -n bankapp \
                        --timeout=300s
                '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get pods -n bankapp
                    kubectl get svc -n bankapp jenkins
                '''
            }
        }
    }

    post {
        success {
            echo "AI-Bankapp CI/CD pipeline completed successfully!"
            echo "Docker Image: ${env.IMAGE_TAG}"
        }

        failure {
            echo "AI-Bankapp CI/CD pipeline failed!"
        }
    }
}
