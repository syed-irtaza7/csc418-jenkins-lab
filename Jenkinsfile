pipeline {
    agent any

    environment {
        APP_NAME = 'calc-app'
        IMAGE    = "calc-app:${BUILD_NUMBER}"
        REG_NO   = 'SP23-BSE-156'
    }

    options {
        skipDefaultCheckout()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/calc-app.jar', fingerprint: true
                }
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE .'
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f calc-app || true
                    docker run -d --name calc-app -p 8081:8080 -e BUILD_NUMBER=${BUILD_NUMBER} $IMAGE
                '''
            }
        }
        stage('Verify') {
            steps {
                sh '''
                    for i in 1 2 3 4 5 6 7 8 9 10; do
                        if curl -fs http://localhost:8081/; then exit 0; fi
                        sleep 2
                    done
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${REG_NO} build #${BUILD_NUMBER} deployed as ${IMAGE}"
        }
        failure {
            echo "FAILED: ${REG_NO} build #${BUILD_NUMBER}"
        }
    }
}
