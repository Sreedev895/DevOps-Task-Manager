
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Sreedev895/DevOps-Task-Manager.git'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    python3 -m venv venv
                    venv/bin/pip install -r requirements.txt
                    venv/bin/python -m unittest discover -s tests -v

                    // Remove this line after testing failure notification
                    exit 1
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-task-manager:latest .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh 'docker compose up -d --build'
            }
        }
    }

    post {
        success {
            emailext(
                to: 'sreedevt6238@gmail.com',
                subject: "SUCCESS: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                body: """
                Jenkins Build Successful!

                Job: ${JOB_NAME}
                Build Number: ${BUILD_NUMBER}
                Status: SUCCESS

                DevOps Task Manager deployed successfully.
                """
            )
        }

        failure {
            emailext(
                to: 'sreedevt6238@gmail.com',
                subject: "FAILED: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                body: """
                Jenkins Build Failed!

                Job: ${JOB_NAME}
                Build Number: ${BUILD_NUMBER}
                Status: FAILURE

                Please check Jenkins Console Output.
                """
            )

            withCredentials([string(
                credentialsId: 'slack-webhook',
                variable: 'SLACK_WEBHOOK'
            )]) {
                sh '''
                    curl -sS -X POST \
                    -H 'Content-type: application/json' \
                    --data "{\"text\":\"Jenkins BUILD FAILED - Job: ${JOB_NAME}, Build: #${BUILD_NUMBER}\"}" \
                    "$SLACK_WEBHOOK"
                '''
            }
        }
    }
}

