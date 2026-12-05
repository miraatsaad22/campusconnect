pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building Campus Connect...'
            }
        }
        stage('Docker Build') {
            steps {
                echo 'Docker Image Building...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to AWS...'
            }
        }
    }
}
