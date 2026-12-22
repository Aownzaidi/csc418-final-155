pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        APP    = 'shopcalc-155'
        PORT   = '8155'
        REG_NO = 'SP23_BSE_155'
    }

    stages {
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
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }
        stage('Docker Image') {
            steps {
                sh 'docker build --label app=$APP -t $APP:$BUILD_NUMBER .'
            }
        }
        stage('Approval') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Deploy build ${env.BUILD_NUMBER} to port ${env.PORT}?", ok: 'Deploy'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $APP || true
                    docker run -d --name $APP --restart unless-stopped \
                        -p $PORT:8080 -e REG_NO=$REG_NO $APP:$BUILD_NUMBER
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    for i in $(seq 1 15); do
                        curl -fs http://localhost:$PORT/health && break
                        sleep 2
                    done
                    test "$(curl -fs "http://localhost:$PORT/score?x=5")" = "32"
                    test "$(curl -fs "http://localhost:$PORT/score?x=10")" = "52"
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: build ${env.BUILD_NUMBER} is live on port ${env.PORT}"
        }
        failure {
            echo "FAILURE: build ${env.BUILD_NUMBER} failed. Check the red stage above."
        }
        aborted {
            echo "ABORTED: build ${env.BUILD_NUMBER} was not approved and not deployed."
        }
        always {
            sh 'docker image prune -af --filter label=app=$APP'
        }
    }
}
