pipeline {
    agent any

    tools {
        maven 'maven 3.9.12'
    }

    environment {
        DOCKER_IMAGE = "demo-app"
        CONTAINER_NAME = "springboot-container"
        JAR_FILE_NAME = "app.jar"
        PORT = "8081"

        REMOTE_USER = "root"
        REMOTE_HOST = "172.31.9.89"
        REMOTE_DIR = "/deploy"
    }

    stages {
        stage('Test') {
            steps {
                echo 'Jenkins Pipeline Success'
                sh 'mvn -version'
                sh 'printenv DOCKER_IMAGE'
            }
        }
    }
}