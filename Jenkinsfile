
pipeline {
    agent any

    environment {
        DOCKER_USER = 'lekshmi0612'
        IMAGE_NAME = 'jenkins-k8s-demo'

        PATH = "C:\\Program Files\\Docker\\Docker\\resources\\bin;${env.PATH}"

        KUBECONFIG = 'C:\\Users\\lekshmi\\minikube-config.yaml'
    }

    stages {

        stage('Verify Environment') {
            steps {
                bat '''
                    @echo off
                    echo Checking Docker installation...
                    docker --version
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Verify Kubernetes') {
            steps {
                bat '''
                    @echo off
                    echo Checking Kubernetes connection...

                    kubectl config current-context
                    if errorlevel 1 exit /b 1

                    kubectl get nodes
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                    @echo off
                    echo Building Docker Image...

                    docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .

                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo Logging into Docker Hub...

                        powershell -NoProfile -NonInteractive -Command "$env:DOCKER_TOKEN | docker login --username $env:DOCKER_USERNAME --password-stdin"

                        if errorlevel 1 exit /b 1

                        echo Pushing Docker Image...

                        docker push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%

                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    @echo off
                    echo Deploying application to Kubernetes...

                    kubectl apply -f k8s/deployment.yaml
                    if errorlevel 1 exit /b 1

                    kubectl apply -f k8s/service.yaml
                    if errorlevel 1 exit /b 1

                    kubectl set image deployment/jenkins-demo nginx=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                    if errorlevel 1 exit /b 1

                    kubectl rollout status deployment/jenkins-demo --timeout=180s
                    if errorlevel 1 exit /b 1
                '''
            }
        }
    }

    post {
        always {
            echo 'Cleaning up Docker credentials...'
            bat(returnStatus: true, script: 'docker logout')
        }

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check Console Output.'
        }
    }
}
