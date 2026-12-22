pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building ShopCalc...'
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit tests...'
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
                echo 'Packaging ShopCalc...'
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }
    }
        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t shopcalc-17:${BUILD_NUMBER} .'
            }
        }

        stage('Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: 'Deploy this ShopCalc build?',
                          ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying ShopCalc...'
                sh '''
                    docker stop shopcalc-17 || true
                    docker rm shopcalc-17 || true

                    docker run -d \
                        --name shopcalc-17 \
                        -p 8017:8080 \
                        -e REG_NO=FA23-BSE-017 \
                        shopcalc-17:${BUILD_NUMBER}
                '''
            }
        }
            stage('Smoke Test') {
            steps {
                echo 'Testing deployed application...'
                sh '''
                    for i in $(seq 1 10); do
                        if curl -fsS http://localhost:8017/score?x=5; then
                            break
                        fi
                        sleep 3
                    done

                    test "$(curl -fsS 'http://localhost:8017/score?x=5')" = "54"
                    test "$(curl -fsS 'http://localhost:8017/score?x=10')" = "104"
                '''
            }
        }
        post {
        success {
            echo 'ShopCalc pipeline completed successfully!'
        }

        failure {
            echo 'ShopCalc pipeline failed!'
        }

        always {
            echo 'Cleaning unused Docker images...'
            sh 'docker image prune -a -f'
        }
    }
}
