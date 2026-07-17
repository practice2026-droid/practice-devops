pipeline {
    agent any

    environment {
        DOCKERHUB_CREDS = credentials('dockerhub-creds')
        IMAGE_NAME      = 'practice2020/practice'
        IMAGE_TAG       = "${BUILD_NUMBER}"
        FULL_IMAGE      = "${IMAGE_NAME}:${IMAGE_TAG}"
        TARGET_SERVER   = '18.188.80.137'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo "Code checked out"
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${FULL_IMAGE} -t ${IMAGE_NAME}:latest -f app/Dockerfile app/"
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh '''
                    echo $DOCKERHUB_CREDS_PSW | docker login -u $DOCKERHUB_CREDS_USR --password-stdin
                    docker push ${FULL_IMAGE}
                    docker push ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Deploy to Target Server') {
            steps {
                sh '''
                    scp -i /var/lib/jenkins/.ssh/id_rsa \
                        -o StrictHostKeyChecking=no \
                        docker-compose.yml \
                        ubuntu@${TARGET_SERVER}:/home/ubuntu/app/docker-compose.yml

                    ssh -i /var/lib/jenkins/.ssh/id_rsa \
                        -o StrictHostKeyChecking=no \
                        ubuntu@${TARGET_SERVER} \
                        "cd /home/ubuntu/app && docker compose pull && docker compose up -d && docker image prune -f"
                '''
            }
        }
    }

    post {
        success {
            echo "Deployed successfully to target server!"
        }
        failure {
            echo "Pipeline failed — check logs above"
        }
        always {
            sh "docker rmi ${FULL_IMAGE} || true"
        }
    }
}
