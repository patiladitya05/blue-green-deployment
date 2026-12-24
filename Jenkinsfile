pipeline {

    agent any

    environment {
        IMAGE_NAME = "adityadckr/blue-green-deployment"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.IMAGE_TAG = "build-${BUILD_NUMBER}"
                }

                sh '''
                    docker build -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $IMAGE_NAME:$IMAGE_TAG

                        docker logout
                    '''
                }
            }
        }

        stage('Blue Green Deployment') {
            steps {
                sh '''
                    sudo /usr/local/bin/bluegreen-deploy \
                    $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Active environment:"
                    cat /opt/bluegreen/active

                    curl -fsS http://localhost/ \
                    -o /dev/null
                '''
            }
        }
    }

    post {
        success {
            echo 'Blue-Green deployment successful!'
        }

        failure {
            echo 'Deployment pipeline failed!'
        }
    }
}
