
pipeline {
    agent any

    stages {
        stage('Start') {
            steps {
                echo 'Starting Retail Store CI/CD Pipeline'
            }
        }

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully'
            }
        }

        stage('Verify') {
            steps {
                sh 'pwd'
                sh 'ls -la'
                echo 'Repository verification completed'
            }
        }
    }
}
