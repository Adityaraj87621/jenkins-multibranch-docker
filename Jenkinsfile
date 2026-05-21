pipeline {
    agent any

    environment {
        IMAGE_NAME = "multibranch-demo"
    }

    stages {

        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Deploy Container') {

            when {
                branch 'main'
            }

            steps {
                sh '''
                docker stop demo-container || true
                docker rm demo-container || true

                docker run -d \
                -p 8082:80 \
                --name demo-container \
                $IMAGE_NAME
                '''
            }
        }
    }
}
