pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/eopivaral/LiteThinkingReto3.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build('jenkins-docker-test-2')
                }
            }
        }
    }
}
