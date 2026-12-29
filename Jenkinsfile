
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'swiggy-app'
        IMAGE_TAG = 'v1'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code downloaded successfully'
            }
        }

        stage('Check Files') {
            steps {
                sh '''
                    echo "Checking project files..."
                    ls -la
                    ls -la docker/
                    test -f docker/Dockerfile
                    test -f docker/index.html
                '''
            }
        }

        stage('SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        /opt/sonar-scanner/bin/sonar-scanner \
                        -Dsonar.projectKey=swiggy-devsecops \
                        -Dsonar.projectName="Swiggy DevSecOps" \
                        -Dsonar.sources=docker \
                        -Dsonar.sourceEncoding=UTF-8
                    '''
                }
            }
        }

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    script {
                        def qualityGate = waitForQualityGate()

                        if (qualityGate.status != 'OK') {
                            error "SonarQube Quality Gate failed: ${qualityGate.status}"
                        }

                        echo 'SonarQube Quality Gate passed!'
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ./docker
                '''
            }
        }

        stage('Docker Image Verification') {
            steps {
                sh '''
                    docker images
                    docker image inspect ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Swiggy application Docker image built!'
        }

        failure {
            echo 'FAILURE: Please check Jenkins console output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}

