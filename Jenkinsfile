pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            } cemk,l85
        }

        stage('Build') {
            steps {
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" first.py'
            }
        }

        stage('Test') {
            steps {
                bat 'echo "Executed successfully!"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Successful!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}
