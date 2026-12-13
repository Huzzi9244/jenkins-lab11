pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'echo "Build stage completed"'
            }
        }

        stage('Test') {
            steps {
                sh 'grep -q "Hello from Jenkins CI Pipeline" message.txt'
                sh 'echo "Test passed"'
            }
        }

        stage('Notify') {
            steps {
                echo 'Pipeline completed successfully!'
            }
        }
    }
}
