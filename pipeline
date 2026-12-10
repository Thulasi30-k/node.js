pipeline {
    agent any

    tools {
        nodejs 'NodeJS-18'
    }

    environment {
        IMAGE_NAME = "nagathulasi/node.js-app"   // Docker Hub username/repo
        TAG        = "${BUILD_NUMBER}"            // Build number as tag
    }

    stages {
        stage('Code') {
            steps {
                git 'https://github.com/Thulasi30-k/node.js.git'
            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t $IMAGE_NAME:$TAG ."
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push $IMAGE_NAME:$TAG"
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker stop node-app || true'
                sh 'docker rm node-app || true'
                sh "docker pull $IMAGE_NAME:$TAG"
                sh "docker run -d --name node-app -p 3000:3000 $IMAGE_NAME:$TAG"
            }
        }
    }
}
