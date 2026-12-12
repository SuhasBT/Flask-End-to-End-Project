pipeline {
    agent any

    environment {
        IMAGE_NAME = "suhasbt/flask-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    triggers {
        githubPush()
    }

    stages {

        stage('Build Docker Image') {
            steps {
                bat 'docker build --no-cache -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat 'docker login -u %DOCKER_USER% -p %DOCKER_PASS%'
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                bat 'docker push %IMAGE_NAME%:%IMAGE_TAG%'
            }
        }

        stage('Tag Latest') {
            steps {
                bat '''
                docker tag %IMAGE_NAME%:%IMAGE_TAG% %IMAGE_NAME%:latest
                docker push %IMAGE_NAME%:latest
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                bat '''
                docker stop flask-container 2>nul
                docker rm flask-container 2>nul

                docker pull %IMAGE_NAME%:latest

                docker run -d --name flask-container -p 5021:5000 %IMAGE_NAME%:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'Build, Push and Deploy Successful!'
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}