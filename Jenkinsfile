pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            agent {
                docker {
                    image 'node:24-alpine3.22'
                    reuseNode true
                }
            }

            steps {
                sh 'npm ci --cache /tmp/npm-cache'
            }
        }

        stage('Test & Coverage') {
            agent {
                docker {
                    image 'node:24-alpine3.22'
                    reuseNode true
                }
            }

            steps {
                sh 'npm run test:coverage'
            }
        }

        stage('Build') {
            agent {
                docker {
                    image 'node:24-alpine3.22'
                    reuseNode true
                }
            }

            steps {
                sh 'npm run build'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool name: 'SonarScanner'

                    echo "SonarScanner home: ${scannerHome}"

                    withSonarQubeEnv('SonarQube') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                        --platform linux/amd64 \
                        --tag devsecops-minesweeper:${BUILD_NUMBER} \
                        .
                '''
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                    trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        devsecops-minesweeper:${BUILD_NUMBER}

                    echo "WARNING: Review HIGH/CRITICAL vulnerabilities and notify the developer."
                '''
            }
        }

        stage('Push Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu

                        IMAGE_NAME="docker.io/${DOCKERHUB_USERNAME}/devsecops-minesweeper"

                        # Login to Docker Hub
                        printf '%s' "$DOCKERHUB_TOKEN" | \
                            docker login \
                                --username "$DOCKERHUB_USERNAME" \
                                --password-stdin

                        # Remove stored login credentials after this stage
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        # Tag image with build number and latest
                        docker tag \
                            devsecops-minesweeper:${BUILD_NUMBER} \
                            "${IMAGE_NAME}:${BUILD_NUMBER}"

                        docker tag \
                            devsecops-minesweeper:${BUILD_NUMBER} \
                            "${IMAGE_NAME}:latest"

                        # Push both tags
                        docker push "${IMAGE_NAME}:${BUILD_NUMBER}"
                        docker push "${IMAGE_NAME}:latest"
                    '''
                }
            }
        }

        stage('Test Infrastructure SSH') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'github-infrastructure-ssh',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USERNAME'
                    )
                ]) {
                    sh '''
                        set -eu

                        export GIT_SSH_COMMAND="ssh -i $SSH_KEY -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new"

                        git ls-remote \
                            git@github.com:yoga-nugroho129/devsecops-minesweeper-infrastructure.git
                    '''
                }
            }
        }

        stage('Update Infrastructure Repository') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'github-infrastructure-ssh',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USERNAME'
                    )
                ]) {
                    sh '''
                        set -eu

                        export GIT_SSH_COMMAND="ssh -i $SSH_KEY -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new"

                        INFRA_DIR=$(mktemp -d)
                        trap 'rm -rf "$INFRA_DIR"' EXIT

                        git clone \
                            --branch main \
                            --single-branch \
                            git@github.com:yoga-nugroho129/devsecops-minesweeper-infrastructure.git \
                            "$INFRA_DIR"
                        
                        cd "$INFRA_DIR"

                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@localhost"

                        sed -i \
                            "s|image: docker.io/yoganugroho129/devsecops-minesweeper:.*|image: docker.io/yoganugroho129/devsecops-minesweeper:$BUILD_NUMBER|" \
                            kubernetes/minesweeper/deployment.yaml

                        git diff

                        git add kubernetes/minesweeper/deployment.yaml

                        git commit -m "chore(gitops): update image to ${BUILD_NUMBER}"

                        git push origin main
                    '''
                }
            }
        }
    }
}