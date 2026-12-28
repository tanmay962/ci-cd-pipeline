pipeline {
    agent any

    environment {
        REPO_URL       = 'https://github.com/<repo-owner>/ci-cd-pipeline.git'
        DOCKERHUB_REPO = '<dockerhub-username>/ci_cd_pipeline'
        IMAGE_TAG      = "v${BUILD_NUMBER}"
        K8S_DEPLOYMENT = 'ci-cd-pipeline'
        K8S_CONTAINER  = 'ci-cd-pipeline'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: "${REPO_URL}"
            }
        }
        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${DOCKERHUB_REPO}:${IMAGE_TAG} ."
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${DOCKERHUB_REPO}:${IMAGE_TAG}
                    '''
                }
            }
        }
        stage('Update Minikube Deployment') {
            steps {
                sh """
                    kubectl set image deployment/${K8S_DEPLOYMENT} ${K8S_CONTAINER}=${DOCKERHUB_REPO}:${IMAGE_TAG}
                    kubectl rollout status deployment/${K8S_DEPLOYMENT} --timeout=180s
                """
            }
        }
    }
}
