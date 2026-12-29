
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'swiggy-app'
        IMAGE_TAG = 'v1'
    }

    stages {

        // Stage 1: Git Checkout
        stage('Git Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code downloaded successfully'
            }
        }

        // Stage 2: Check Files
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

        // Stage 3: SonarQube Code Analysis
        stage('SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        /opt/sonar-scanner/bin/sonar-scanner \
                        -Dsonar.projectKey=swiggy-devsecops \
                        -Dsonar.projectName="Swiggy DevSecOps" \
                        -Dsonar.sources=docker \
                        -Dsonar.sourceEncoding=UTF-8 \
                        -Dsonar.text.threads=1
                    '''
                }
            }
        }

        // Stage 4: SonarQube Quality Gate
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

        // Stage 5: Docker Build
        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${IMAGE_TAG} \
                    ./docker
                '''
            }
        }

        // Stage 6: Docker Image Verification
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

