
pipeline {
    agent any

    // Define environment variables
    environment {
        APP_NAME = 'MyApplication'
        ENVIRONMENT = 'DEV'
        VERSION = '1.0'
    }

    stages {
        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"
                echo "Environment: ${ENVIRONMENT}"
                echo "Version: ${VERSION}"
            }
        }

        stage('Test') {
            steps {
                echo "Running tests for ${APP_NAME}"
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying ${APP_NAME} to ${ENVIRONMENT}"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
