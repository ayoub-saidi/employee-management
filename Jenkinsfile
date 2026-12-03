pipeline {
    agent any
        triggers {
        githubPush()
    }

    environment {
        BACKEND_IMAGE  = 'emp_backend'
        FRONTEND_IMAGE = 'emp_frontend'
        BACKEND        = 'emp_backend'
        FRONTEND       = 'emp_frontend'
        GIT_REPO       = 'https://github.com/ayoub-saidi/employee-management.git'
    }

    stages {

        stage('Checkout') {
            steps {
                echo '==> Recuperation du code source depuis GitHub'
                git branch: 'main',
                    credentialsId: 'github-cred',
                    url: "${GIT_REPO}"
            }
        }

        stage('Tests unitaires - Spring Boot') {
            steps {
                dir("${BACKEND}") {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerUnitTest test'
                }
            }
        }

        stage('Tests integration - Spring Boot + H2') {
            steps {
                dir("${BACKEND}") {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerIntegrationTest test'
                }
            }
        }

        stage('Package Backend') {
            steps {
                dir("${BACKEND}") {
                    bat 'mvnw.cmd -B -DskipTests package'
                }
            }
        }

        stage('Build Docker Image emp -- backend') {
            steps {
                echo '==> Build de l image backend'
                bat "docker build -t ${BACKEND_IMAGE}:latest ${BACKEND}"
            }
        }

        stage('Build Docker Image emp -- frontend') {
            steps {
                echo '==> Build de l image frontend'
                bat "docker build -t ${FRONTEND_IMAGE}:latest ${FRONTEND}"
            }
        }

        stage('Push Docker Image emp -- backend') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_PASS'
                )]) {
                    bat 'echo %DOCKERHUB_PASS%| docker login -u %DOCKERHUB_USER% --password-stdin'
                    bat "docker tag ${BACKEND_IMAGE}:latest %DOCKERHUB_USER%/${BACKEND_IMAGE}:latest"
                    bat "docker push %DOCKERHUB_USER%/${BACKEND_IMAGE}:latest"
                    bat 'docker logout'
                }
            }
        }

        stage('Push Docker Image emp -- frontend') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_PASS'
                )]) {
                    bat 'echo %DOCKERHUB_PASS%| docker login -u %DOCKERHUB_USER% --password-stdin'
                    bat "docker tag ${FRONTEND_IMAGE}:latest %DOCKERHUB_USER%/${FRONTEND_IMAGE}:latest"
                    bat "docker push %DOCKERHUB_USER%/${FRONTEND_IMAGE}:latest"
                    bat 'docker logout'
                }
            }
        }

        stage('Deploiement avec Docker Compose') {
            steps {
                bat 'docker compose up -d'
            }
        }
    }

    post {
        always {
            junit testResults: 'emp_backend/target/surefire-reports/*.xml',
                  allowEmptyResults: true
        }
        success {
            echo 'Pipeline termine : tests valides, images construites et publiees.'
        }
        failure {
            echo 'Pipeline en echec : consulter le stage et les rapports de tests.'
        }
    }
}