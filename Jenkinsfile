pipeline {
    agent any
    
    tools {
        maven 'maven 3.9.12' // Jenkins Tools에 등록한 이름과 정확히 일치해야 함
    }

    environment {
        DOCKER_IMAGE = "demo-app" // Docker 이미지 이름
        CONTAINER_NAME = "springboot-container" // Docker 컨테이너 이름
        JAR_FILE_NAME = "app.jar" // 빌드된 JAR 파일 이름
        PORT = "8081" // 컨테이너에서 노출할 포트

        REMOTE_USER = "root" // 원격 서버 사용자 이름
        REMOTE_HOST = "172.31.9.89" // 원격 서버 호스트(IP 또는 도메인)

        REMOTE_DIR = "/deploy"
    }

    stages {
        stage('Git Checkout') {
            steps {
                // Jenkins가 연결된 Git 저장소에서 최신 코드 체크아웃
                checkout scm
            }
        }

    }
}