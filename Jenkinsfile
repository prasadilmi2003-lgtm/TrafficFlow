// TrafficFlow CI/CD: build both Docker images, then push them to Docker Hub.
// Runs on the rootless-Docker agent. Nothing here needs the .env files: plain
// `docker build` does not read docker-compose.yml, so no secrets are required to build.
pipeline {
    agent { label 'rootless-user-agent' }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        // Repository names on Docker Hub, under your Docker Hub username
        BACKEND_REPO  = 'trafficflow-backend'
        FRONTEND_REPO = 'trafficflow-frontend'
    }

    stages {
        stage('Check Environment') {
            steps {
                sh '''
                    git --version
                    docker context show
                    docker info --format "server {{.ServerVersion}}"
                    docker compose version
                    git log -1 --oneline
                '''
            }
        }

        stage('Build Backend') {
            steps {
                sh 'docker build -t $BACKEND_REPO:$(git rev-parse --short HEAD) ./backend'
            }
        }

        stage('Build Frontend') {
            steps {
                sh 'docker build -t $FRONTEND_REPO:$(git rev-parse --short HEAD) ./frontend'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                // 'dockerhub' = a "Username with password" credential: Docker Hub username + access token
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        TAG=$(git rev-parse --short HEAD)
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        for REPO in $BACKEND_REPO $FRONTEND_REPO; do
                            docker tag $REPO:$TAG $DH_USER/$REPO:$TAG
                            docker push $DH_USER/$REPO:$TAG
                        done
                    '''
                }
            }
        }
    }

    post {
        always {
            // docker login stores the token on the agent's disk, so remove it
            sh 'docker logout || true'
        }
        success { echo 'TrafficFlow images built and pushed.' }
        failure { echo 'TrafficFlow pipeline failed. Check the console output.' }
    }
}
