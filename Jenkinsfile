
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checkout successful'
            }
        }

        stage('Environment Check') {
            steps {
                bat 'java -version'
                bat 'git --version'
            }
        }

        stage('QA Test Execution') {
            steps {
                echo 'Executing QA test cases...'
            }
        }

        stage('Test Report') {
            steps {
                echo 'QA execution completed'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL'
        }

        failure {
            echo 'BUILD FAILED'
        }
    }
}
