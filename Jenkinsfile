pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/tuusuario/jenkins-docker-test.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build('jenkins-docker-test')
                }
            }
        }
    }
}
