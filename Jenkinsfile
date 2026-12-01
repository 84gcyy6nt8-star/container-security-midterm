pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKER = '/Users/katherinesebastian/.docker/bin/docker'
        trivy image --timeout 20m --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed "$IMAGE_REPO:$BUILD_NUMBER"
        KUBECTL = '/Users/katherinesebastian/.docker/bin/kubectl'
        IMAGE_REPO = 'katherine2004/my-devops-web'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    "$DOCKER" build -t "$IMAGE_REPO:$BUILD_NUMBER" .
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    "$TRIVY" image \
                    --exit-code 1 \
                    --severity HIGH,CRITICAL \
                    --ignore-unfixed \
                    "$IMAGE_REPO:$BUILD_NUMBER"
                '''
            }
        }

        stage('Push Approved Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        printf '%s' "$DOCKERHUB_TOKEN" | \
                        "$DOCKER" login \
                        --username "$DOCKERHUB_USERNAME" \
                        --password-stdin

                        "$DOCKER" push "$IMAGE_REPO:$BUILD_NUMBER"
                        "$DOCKER" logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'kubeconfig',
                        variable: 'KUBECONFIG_FILE'
                    )
                ]) {
                    sh '''
                        export KUBECONFIG="$KUBECONFIG_FILE"

                        "$KUBECTL" set image \
                        deployment/my-devops-web \
                        web="$IMAGE_REPO:$BUILD_NUMBER" \
                        -n midterm

                        "$KUBECTL" rollout status \
                        deployment/my-devops-web \
                        -n midterm \
                        --timeout=180s
                    '''
                }
            }
        }
    }
}
