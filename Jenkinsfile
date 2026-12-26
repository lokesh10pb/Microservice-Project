pipeline {
    agent any

    environment {
        K8S_NAMESPACE = 'webapps'
        K8S_SERVER = 'https://82796007376CDE79DC6A54806D0F6ABF.gr7.us-east-1.eks.amazonaws.com'
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Deploy To Kubernetes') {
            steps {
                withKubeConfig([
                    credentialsId: 'k8-token',
                    serverUrl: "${K8S_SERVER}",
                    namespace: "${K8S_NAMESPACE}"
                ]) {
                    sh '''
                        kubectl apply -f deployment-service.yml -n $K8S_NAMESPACE
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                withKubeConfig([
                    credentialsId: 'k8-token',
                    serverUrl: "${K8S_SERVER}",
                    namespace: "${K8S_NAMESPACE}"
                ]) {
                    sh '''
                        kubectl get deployments -n $K8S_NAMESPACE
                        kubectl get pods -n $K8S_NAMESPACE
                        kubectl get svc -n $K8S_NAMESPACE
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Kubernetes manifests applied successfully!'
        }

        failure {
            echo 'Deployment pipeline failed!'
        }
    }
}
