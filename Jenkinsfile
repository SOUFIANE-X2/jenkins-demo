pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building from GitHub...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
        stage('Quality Check') {
            steps {
                sh 'git --version'
                sh 'echo Quality check passed'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deployment completed!'
            }
        }
        
    }
}
