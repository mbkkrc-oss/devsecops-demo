pipeline {
    agent any

    environment {
        IMAGE = 'burak2312/devsecops-demo'
        TAG = "${env.BUILD_NUMBER}"
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {
        stage('Kod Taramasi') {
            steps {
                sh 'grype dir:. --fail-on high'
            }
        }

        stage('Image Uret') {
            steps {
                sh 'docker build -t $IMAGE:$TAG .'
            }
        }

        stage('Image Taramasi') {
            steps {
                sh 'grype $IMAGE:$TAG --fail-on high'
            }
        }

        stage('DockerHub Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo $DH_PASS | docker login -u $DH_USER --password-stdin'
                    sh 'docker push $IMAGE:$TAG'
                }
            }
        }

        stage('Kubernetes Deploy') {
            steps {
                sh 'kubectl set image deployment/demo *=$IMAGE:$TAG'
                sh 'kubectl rollout status deployment/demo --timeout=120s'
            }
        }
    }
}