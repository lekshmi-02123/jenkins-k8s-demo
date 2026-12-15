pipeline {
    agent any

    environment {
        DOCKER_USER = 'lekshmi0612'
        IMAGE_NAME = 'jenkins-k8s-demo'
    }

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER .'
            }
        }
        stage('Test WSL Access') {
            steps {
                sh 'C:/Windows/System32/wsl.exe -d Ubuntu -- kubectl get nodes'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USERNAME" --password-stdin
                        docker push $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl set image deployment/jenkins-demo \
                        nginx=$DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER
                    kubectl rollout status deployment/jenkins-demo \
                        --timeout=180s
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
