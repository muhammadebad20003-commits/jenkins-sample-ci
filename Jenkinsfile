pipeline {
    agent any

    environment {
        IMAGE_NAME = "sample-ci-app"
        CONTAINER_NAME = "sample-ci-running"
    }

    stages {
        stage('Commit / Checkout Git Code') {
            steps {
                checkout scm
                sh 'git log -1 --stat && ls -la'
            }
        }

        stage('Build Pipeline') {
            steps {
                sh '''
                    docker run --rm \
                      -v jenkins_home:/var/jenkins_home \
                      -w "${WORKSPACE}" \
                      node:20-alpine \
                      sh -c "node -v && npm -v && npm install"
                '''
            }
        }

        stage('Automation Testing') {
            steps {
                sh '''
                    docker run --rm \
                      -v jenkins_home:/var/jenkins_home \
                      -w "${WORKSPACE}" \
                      node:20-alpine \
                      npm test
                '''
            }
        }

        stage('Quality Check') {
            steps {
                sh '''
                    docker run --rm \
                      -v jenkins_home:/var/jenkins_home \
                      -w "${WORKSPACE}" \
                      node:20-alpine \
                      sh -c "node --check index.js && test -f Dockerfile"
                '''
            }
        }

        stage('Make Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Deploy on Docker') {
            steps {
                sh """
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d --name ${CONTAINER_NAME} -p 3001:3000 ${IMAGE_NAME}:latest
                    docker ps --filter name=${CONTAINER_NAME}
                """
            }
        }
    }

    post {
        success {
            echo "CI/CD Pipeline succeeded for build #${BUILD_NUMBER}"
        }
        failure {
            echo "Pipeline failed. Check stage logs."
        }
    }
}
