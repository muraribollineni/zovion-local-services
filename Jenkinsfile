
pipeline {
    agent {
        label 'ubuntu'
    }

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
            echo "===== USER ====="
            whoami

            echo "===== USER ID ====="
            id

            echo "===== GROUPS ====="
            groups

            echo "===== DOCKER LOCATION ====="
            command -v docker

            echo "===== DOCKER VERSION ====="
            docker --version

            echo "===== DOCKER SOCKET ====="
            ls -l /var/run/docker.sock

            echo "===== DOCKER TEST ====="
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

