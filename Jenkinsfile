
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Zovion source code'
                checkout scm
            }
        }

        stage('Check Tools') {
            steps {
                sh 'node --version'
                sh 'npm --version'
                sh 'python3 --version'
            }
        }

        stage('Frontend Dependencies') {
            steps {
                dir('frontend') {
                    sh 'npm ci'
                }
            }
        }

        stage('Frontend Lint') {
            steps {
                dir('frontend') {
                    sh 'npm run lint'
                }
            }
        }

        stage('Frontend Build') {
            steps {
                dir('frontend') {
                    sh 'npm run build'
                }
            }
        }

        stage('Backend Dependencies') {
            steps {
                sh 'python3 -m venv backend/.venv'
                sh 'backend/.venv/bin/python -m pip install -r backend/requirements.txt'
            }
        }

        stage('Backend Validation') {
            steps {
                sh 'backend/.venv/bin/python -m compileall -q backend/main.py'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'frontend/dist/**',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Zovion CI Pipeline Completed Successfully!'
        }

        failure {
            echo 'Zovion CI Pipeline Failed. Check Console Output.'
        }
    }
}
