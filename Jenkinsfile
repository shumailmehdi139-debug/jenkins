pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    script {
                        def scannerHome = tool 'SonarScanner'
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }
        stage('Deploy to Docker Server') {
            steps {
                sshagent(['docker-server-ssh']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@16.178.25.253 "mkdir -p ~/devops-app"
                        scp -o StrictHostKeyChecking=no index.html Dockerfile ubuntu@16.178.25.253:~/devops-app/
                        ssh -o StrictHostKeyChecking=no ubuntu@16.178.25.253 "cd ~/devops-app && docker stop devops-app || true && docker rm devops-app || true && docker build -t devops-app . && docker run -d --name devops-app -p 80:80 devops-app"
                    '''
                }
            }
        }
    }
}