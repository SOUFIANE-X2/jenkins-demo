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
        
        stage('Build Information') {
                steps {
                    echo "Job: ${env.JOB_NAME}"
                    echo "Build Number: ${env.BUILD_NUMBER}"
                    echo "Workspace: ${env.WORKSPACE}"
                }
        }
        
        stage('Deploy') {
            steps {
                echo 'Deployment completed!'
            }
        }
        
    }
}
