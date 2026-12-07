
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'shashikanth5/jenkins-java-app'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'

        DOCKER_PATH = 'C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/shashikanth57/sonar.git'
            }
        }

        stage('Build Application') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                withEnv(["PATH+DOCKER=${DOCKER_PATH}"]) {
                    bat 'docker --version'
                    bat 'docker build -t %DOCKER_IMAGE%:%BUILD_NUMBER% .'
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                withEnv(["PATH+DOCKER=${DOCKER_PATH}"]) {
                    withCredentials([
                        usernamePassword(
                            credentialsId: "${DOCKER_CREDENTIALS}",
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )
                    ]) {
                        bat '''
                            @echo off
                            echo Logging into Docker Hub...

                            docker login -u "%DOCKER_USER%" -p "%DOCKER_PASS%"

                            if errorlevel 1 exit /b 1

                            docker push %DOCKER_IMAGE%:%BUILD_NUMBER%

                            if errorlevel 1 exit /b 1

                            docker push %DOCKER_IMAGE%:latest

                            if errorlevel 1 exit /b 1

                            docker logout
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully pushed to Docker Hub!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
