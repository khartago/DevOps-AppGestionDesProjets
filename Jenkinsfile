pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'studentmang-app'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/khartago/DevOps-AppGestionDesProjets.git',
                    credentialsId: 'github-credentials'
            }
        }

        stage('Build') {
            steps {
                dir('backend') {
                    bat 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    bat 'docker build -t %DOCKER_IMAGE% .'
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                        powershell -NoProfile -Command "$ErrorActionPreference='Stop'; $env:DOCKER_PASS | docker login -u $env:DOCKER_USER --password-stdin; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker tag $env:DOCKER_IMAGE ($env:DOCKER_USER + '/' + $env:DOCKER_IMAGE + ':latest'); if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker push ($env:DOCKER_USER + '/' + $env:DOCKER_IMAGE + ':latest'); exit $LASTEXITCODE"
                    '''
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
        }
        always {
            bat 'docker logout || exit 0'
        }
    }
}
