pipeline {
    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['Development', 'Testing', 'Production'],
            description: 'Choose deployment environment'
        )
    }

    stages {
        stage('Test Credentials') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'my-secret',
                        variable: 'MY_SECRET'
                    )
                ]) {
                    sh 'test -n "$MY_SECRET" && echo "Credential loaded successfully"'
                }
            }
        }

        stage('Deploy to Production') {
            when {
                expression {
                    params.ENVIRONMENT == 'Production'
                }
            }
            steps {
                echo 'Deploying to Production...'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT}"
            }
        }
    }
}
