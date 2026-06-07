pipeline {
    agent any
    stages {
        stage('Info') {
            steps {
                echo "Building branch: ${env.BRANCH_NAME}"
            }
        }
        stage('Build') {
            steps {
                echo "Running build for ${env.BRANCH_NAME}"
            }
        }
    }
}