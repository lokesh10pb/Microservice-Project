pipeline {
    agent any

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                withKubeConfig([
                    credentialsId: 'k8-token',
                    serverUrl: 'https://82796007376CDE79DC6A54806D0F6ABF.gr7.us-east-1.eks.amazonaws.com',
                    namespace: 'webapps'
                ]) {
                    sh 'kubectl apply -f deployment-service.yml -n webapps'
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                withKubeConfig([
                    credentialsId: 'k8-token',
                    serverUrl: 'https://82796007376CDE79DC6A54806D0F6ABF.gr7.us-east-1.eks.amazonaws.com',
                    namespace: 'webapps'
                ]) {
                    sh '''
                        kubectl get deployments -n webapps
                        kubectl get pods -n webapps
                        kubectl get svc -n webapps
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment manifests applied successfully'
        }
        failure {
            echo 'Deployment Failed'
        }
    }
}
