@Library('ladji-karamoko-library') _
pipeline {
    environment {
        IMAGE_NAME = 'webapp'
        IMAGE_TAG = 'v1'
        DOCKER_PASSWORD = credentials('docker-password')
        DOCKER_USERNAME = 'ladjikaramoko'
        TEST_PORT = '8081'
        HOST_PORT = '80'
        CONTAINER_PORT = '8080'
        IP_DOCKER = '172.17.0.1'
    }
    agent any
    stages {
        stage ('Build') {
            steps {
                script {
                    sh '''
                        docker build --no-cache -t $IMAGE_NAME:$IMAGE_TAG .
                    '''
                }
            }
        }
        stage ('Test') {
            steps {
                script {
                    sh '''
                        docker rm -f $IMAGE_NAME || true
                        docker run --rm -dp $TEST_PORT:$CONTAINER_PORT --name $IMAGE_NAME $IMAGE_NAME:$IMAGE_TAG
                        sleep 5
                        curl -fI http://$IP_DOCKER:$TEST_PORT
                        docker stop $IMAGE_NAME
                    '''
                }
            }
        }
        stage ('Release') {
            steps {
                script {
                    sh '''
                        docker tag $IMAGE_NAME:$IMAGE_TAG $DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG
                        echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
                        docker push $DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG
                    '''
                }
            }
        }
        stage ('Deploy Review') {
            environment {
                SERVER_IP = '172.31.27.202'
                SERVER_USERNAME = 'ubuntu'
            }
            steps {
                script {
                    timeout(time: 30, unit: 'MINUTES') {
                        input message: "Voulez-vous réaliser un déploiement sur l'environnement de review ?", ok: 'Yes'
                    }
                    sshagent(['key-pair']) {
                        sh '''
                            ssh -o StrictHostKeyChecking=no -l $SERVER_USERNAME $SERVER_IP "docker rm -f $IMAGE_NAME || true"
                            ssh -o StrictHostKeyChecking=no -l $SERVER_USERNAME $SERVER_IP "docker pull $DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
                            ssh -o StrictHostKeyChecking=no -l $SERVER_USERNAME $SERVER_IP "docker run --rm -dp $HOST_PORT:$CONTAINER_PORT --name $IMAGE_NAME $DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
                            sleep 5
                            curl -fI http://$SERVER_IP:$HOST_PORT
                        '''
                    }
                }
            }
        }
        stage ('Deploy Staging') {
            environment {
                SERVER_IP = '172.31.20.121'
                SERVER_USERNAME = 'ubuntu'
            }
            steps {
                script {
                    timeout(time: 30, unit: 'MINUTES') {
                        input message: "Voulez-vous réaliser un déploiement sur l'environnement de staging ?", ok: 'Yes'
                    }
                    sshagent(['key-pair']) {
                        sh '''
                            ssh -o StrictHostKeyChecking=no -l $SERVER_USERNAME $SERVER_IP "docker rm -f $IMAGE_NAME || true"
                            ssh -o StrictHostKeyChecking=no -l $SERVER_USERNAME $SERVER_IP "docker pull $DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
                            ssh -o StrictHostKeyChecking=no -l $SERVER_USERNAME $SERVER_IP "docker run --rm -dp $HOST_PORT:$CONTAINER_PORT --name $IMAGE_NAME $DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
                            sleep 5
                            curl -fI http://$SERVER_IP:$HOST_PORT
                        '''
                    }
                }
            }
        }
        stage ('Deploy Prod') {
            // when { expression { GIT_BRANCH == 'origin/prod' } }
            environment {
                SERVER_IP = '172.31.16.133'
                SERVER_USERNAME = 'ubuntu'
            }
            steps {
                script {
                    timeout(time: 30, unit: 'MINUTES') {
                        input message: "Voulez-vous réaliser un déploiement sur l'environnement de prod ?", ok: 'Yes'
                    }
                    sshagent(['key-pair']) {
                        sh '''
                            ssh -o StrictHostKeyChecking=no -l $SERVER_USERNAME $SERVER_IP "docker rm -f $IMAGE_NAME || true"
                            ssh -o StrictHostKeyChecking=no -l $SERVER_USERNAME $SERVER_IP "docker pull $DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
                            ssh -o StrictHostKeyChecking=no -l $SERVER_USERNAME $SERVER_IP "docker run --rm -dp $HOST_PORT:$CONTAINER_PORT --name $IMAGE_NAME $DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
                            sleep 5
                            curl -fI http://$SERVER_IP:$HOST_PORT
                        '''
                    }
                }
            }
        }
    }
    post {
        always {
            script {
                slackNotifier currentBuild.currentResult
            }
        }
    }
}