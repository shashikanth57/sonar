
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

        stage('Check Docker') {
            steps {
                withEnv(["PATH+DOCKER=${DOCKER_PATH}"]) {
                    bat 'docker --version'
                    bat 'docker info'
                }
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
                    bat '''
                        docker build -t %DOCKER_IMAGE%:%BUILD_NUMBER% .
                        if errorlevel 1 exit /b 1

                        docker tag %DOCKER_IMAGE%:%BUILD_NUMBER% %DOCKER_IMAGE%:latest
                        if errorlevel 1 exit /b 1
                    '''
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

                            echo %DOCKER_PASS% | docker login -u "%DOCKER_USER%" --password-stdin

                            if errorlevel 1 exit /b 1

                            echo Pushing versioned Docker image...

                            docker push %DOCKER_IMAGE%:%BUILD_NUMBER%

                            if errorlevel 1 exit /b 1

                            echo Pushing latest Docker image...

                            docker push %DOCKER_IMAGE%:latest

                            if errorlevel 1 exit /b 1

                            echo Logging out from Docker Hub...

                            docker logout

                            echo Docker images pushed successfully!
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image successfully built and pushed to Docker Hub!'
        }

        failure {
            echo 'FAILURE: Jenkins pipeline execution failed!'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
