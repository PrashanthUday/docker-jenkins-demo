pipeline {
    agent any

    environment {
        PATH = "/Users/prashanthbellamkonda/.docker/bin:/usr/local/bin:${env.PATH}"
        IMAGE_NAME = "my-demo-app"
        CONTAINER_NAME = "jenkins-demo-app"
    }

    stages {
        stage('Checkout GitHub') {
            steps {
                echo 'GitHub source code retrieved'
                sh 'git log -1 --oneline'
            }
        }

        stage('Check Docker') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-demo-app:latest .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f "$CONTAINER_NAME" 2>/dev/null || true

                    docker run -d \
                      --name "$CONTAINER_NAME" \
                      -p 127.0.0.1:8082:80 \
                      "$IMAGE_NAME:latest"
                '''
            }
        }

        stage('Verify Application') {
            steps {
                sh 'curl --fail http://127.0.0.1:8082'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: GitHub Jenkins Docker pipeline completed!'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }
    }
}
