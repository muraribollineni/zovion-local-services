
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Zovion source code'
                checkout scm
            }
        }

        stage('Docker Access Test') {
            steps {
                sh '''
                    echo "===== JENKINS USER ====="
                    whoami

                    echo "===== SERVER ====="
                    hostname

                    echo "===== DOCKER VERSION ====="
                    docker --version

                    echo "===== DOCKER COMPOSE ====="
                    docker compose version

                    echo "===== RUNNING CONTAINERS ====="
                    docker ps
                '''
            }
        }
    }

    post {
        success {
            echo 'Docker access test completed successfully!'
        }

        failure {
            echo 'Docker access test failed. Check Console Output.'
        }
    }
}

