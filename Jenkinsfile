
pipeline {
    agent {
        label 'docker-agent'
    }

    options {
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE_NAME = 'basu690/jenkins-docker-demo'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Verify Agent') {
            steps {
                sh '''
                    hostname
                    whoami
                    java -version
                    git --version
                    docker version
                '''
            }
        }

        stage('Checkout GitHub') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/basu690/jenkins-docker-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Test Docker Image') {
            steps {
                sh '''
                    docker run -d \
                      --name demo-${BUILD_NUMBER} \
                      -p 8081:80 \
                      ${IMAGE_NAME}:${IMAGE_TAG}

                    sleep 3
                    curl --fail http://localhost:8081
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" |
                          docker login \
                          --username "$DOCKER_USER" \
                          --password-stdin

                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''
                docker rm -f demo-${BUILD_NUMBER} 2>/dev/null || true
                docker logout 2>/dev/null || true
            '''
        }

        success {
            echo 'Pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
