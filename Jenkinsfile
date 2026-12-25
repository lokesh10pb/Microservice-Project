pipeline {
    agent any

    stages {
        stage('Build & Tag Docker Image') {
            steps {
                script {
                    dir('src') {

                    withDockerRegistry(credentialsId: 'docker-cred', toolName: 'docker') {
                        sh 'docker build --platform linux/amd64 -t lucky730/cartservice:$(git rev-parse HEAD) .'
                    }
                        }
                }
            }
        }
        
        stage('Push Docker Image') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker-cred', toolName: 'docker') {
                        sh 'docker push lucky730/cartservice:$(git rev-parse HEAD)'
                    }
                }
            }
        }
    }
}
