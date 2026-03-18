pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "anumandlashiva/devops-app:v1"
    }

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/anumandlashiva/devops-project7.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }

        stage('Push to DockerHub') {
            steps {
                sh 'docker push $DOCKER_IMAGE'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
                sh 'kubectl apply -f service.yaml'
            }
        }

    }
}
