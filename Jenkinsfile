
pipeline {
    agent any

    environment {
        DOCKER_USER = 'lekshmi0612'
        IMAGE_NAME = 'jenkins-k8s-demo'

        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {

        stage('Verify Environment') {
            steps {
                sh '''
                    echo "Checking Docker installation..."
                    docker --version
                    if [ $? -ne 0 ]; then exit 1; fi
                '''
            }
        }

        stage('Verify Kubernetes') {
            steps {
                sh '''
                    echo "Checking Kubernetes connection..."

                    kubectl config current-context
                    if [ $? -ne 0 ]; then exit 1; fi

                    kubectl get nodes
                    if [ $? -ne 0 ]; then exit 1; fi
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    echo "Building Docker Image..."

                    docker build -t $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER .

                    if [ $? -ne 0 ]; then exit 1; fi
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
                    sh '''
                        echo "Logging into Docker Hub..."

                        echo "$DOCKER_TOKEN" | docker login \
                            --username "$DOCKER_USERNAME" --password-stdin

                        if [ $? -ne 0 ]; then exit 1; fi

                        echo "Pushing Docker Image..."

                        docker push $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER

                        if [ $? -ne 0 ]; then exit 1; fi
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    echo "Deploying application to Kubernetes..."

                    kubectl apply -f k8s/deployment.yaml
                    if [ $? -ne 0 ]; then exit 1; fi

                    kubectl apply -f k8s/service.yaml
                    if [ $? -ne 0 ]; then exit 1; fi

                    kubectl set image deployment/jenkins-demo nginx=$DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER
                    if [ $? -ne 0 ]; then exit 1; fi

                    kubectl rollout status deployment/jenkins-demo --timeout=180s
                    if [ $? -ne 0 ]; then exit 1; fi
                '''
            }
        }
    }

    post {
        always {
            echo 'Cleaning up Docker credentials...'
            sh(returnStatus: true, script: 'docker logout')
        }

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check Console Output.'
        }
    }
}
