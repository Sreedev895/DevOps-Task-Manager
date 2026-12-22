

pipeline {
    agent any

    environment {
        DB_VOLUME = 'devops-task-manager-ci_taskmanager-data'
        NGINX_SWITCH = '/usr/local/sbin/switch-taskmanager'
    }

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
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t devops-task-manager:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Identify Active Environment') {
            steps {
                script {
                    def activePort = sh(
                        script: """
                            grep -oE '127\\.0\\.0\\.1:[0-9]+' \
                            /etc/nginx/conf.d/taskmanager-upstream.conf |
                            tail -1 | cut -d: -f2
                        """,
                        returnStdout: true
                    ).trim()

                    if (activePort == '5000') {
                        env.ACTIVE_COLOR = 'blue'
                        env.TARGET_COLOR = 'green'
                        env.TARGET_PORT = '5001'
                        env.TARGET_CONTAINER = 'taskmanager-green'
                    } else if (activePort == '5001') {
                        env.ACTIVE_COLOR = 'green'
                        env.TARGET_COLOR = 'blue'
                        env.TARGET_PORT = '5000'
                        env.TARGET_CONTAINER = 'taskmanager-blue'
                    } else {
                        error("Unknown active port: ${activePort}")
                    }

                    env.ROLLBACK_REQUIRED = 'false'
                    env.TRAFFIC_SWITCHED = 'false'

                    echo "Active: ${env.ACTIVE_COLOR}"
                    echo "Deploying: ${env.TARGET_COLOR}"
                }
            }
        }

        stage('Deploy New Environment') {
            steps {
                sh '''
                    docker rm -f "$TARGET_CONTAINER" || true

                    if [ "$TARGET_COLOR" = "blue" ]; then
                        docker rm -f devops-task-manager || true
                    fi

                    docker run -d \
                    --name "$TARGET_CONTAINER" \
                    -p "$TARGET_PORT:5000" \
                    -e DB_PATH=/data/tasks.db \
                    -v "$DB_VOLUME:/data" \
                    --restart unless-stopped \
                    devops-task-manager:${BUILD_NUMBER}
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    echo "Testing new application..."

                    for i in $(seq 1 10); do
                        if curl -fsS \
                        http://127.0.0.1:${TARGET_PORT}/ \
                        > /dev/null; then
                            echo "Smoke test successful!"
                            exit 0
                        fi

                        echo "Waiting for application..."
                        sleep 3
                    done

                    echo "Smoke test failed!"
                    exit 1
                '''
            }
        }

        stage('Switch Traffic and Verify') {
            steps {
                catchError(
                    buildResult: 'FAILURE',
                    stageResult: 'FAILURE'
                ) {
                    script {
                        try {
                            sh '''
                                sudo -n "$NGINX_SWITCH" "$TARGET_COLOR"
                            '''

                            env.TRAFFIC_SWITCHED = 'true'

                            sh '''
                                echo "Verifying Nginx traffic..."

                                for i in $(seq 1 5); do
                                    echo "Verifying Nginx traffic..."

                                    for (i in 1..5) {
                                        if (sh(
                                            script: 'curl -fsS http://127.0.0.1/ > /dev/null',
                                            returnStatus: true
                                        ) == 0) {
                                            echo "Traffic switch successful!"
                                            return
                                        }
                                        sleep 2
                                    }

                                    error("Traffic verification failed!")
                                    sleep 2
                                done

                                exit 1
                            '''

                        } catch (err) {
                            if (env.TRAFFIC_SWITCHED == 'true') {
                                env.ROLLBACK_REQUIRED = 'true'
                            }

                            throw err
                        }
                    }
                }
            }
        }

        stage('Automatic Rollback') {
            when {
                expression {
                    env.ROLLBACK_REQUIRED == 'true'
                }
            }

            steps {
                echo 'Verification failed! Rolling back...'

                sh '''
                    sudo -n "$NGINX_SWITCH" "$ACTIVE_COLOR"
                '''

                echo 'Rollback completed successfully!'
            }
        }
    }

    post {

        success {
            emailext(
                to: 'sreedevt6238@gmail.com',
                subject: "SUCCESS: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                body: """
                Blue-Green Deployment Successful!

                Job: ${JOB_NAME}
                Build: ${BUILD_NUMBER}
                Active Environment: ${TARGET_COLOR}
                Status: SUCCESS
                """
            )
        }

        failure {
            emailext(
                to: 'sreedevt6238@gmail.com',
                subject: "FAILED: ${JOB_NAME} - Build #${BUILD_NUMBER}",
                body: """
                Blue-Green Deployment Failed!

                Job: ${JOB_NAME}
                Build: ${BUILD_NUMBER}
                Previous Environment: ${ACTIVE_COLOR}
                Target Environment: ${TARGET_COLOR}
                Status: FAILURE

                Please check Jenkins Console Output.
                """
            )

           sh '''
               payload=$(printf \
               '{"text":"Blue-Green Deployment FAILED - Job: %s, Build: #%s"}' \
               "$JOB_NAME" "$BUILD_NUMBER")

               curl -fsS -X POST \
               -H 'Content-Type: application/json' \
               --data "$payload" \
               "$SLACK_WEBHOOK"
          '''
            )]) {
                sh '''
                    curl -sS -X POST \
                    -H 'Content-type: application/json' \
                    --data "{\"text\":\"Blue-Green Deployment FAILED - Job: ${JOB_NAME}, Build: #${BUILD_NUMBER}\"}" \
                    "$SLACK_WEBHOOK"
                '''
            }
        }
    }
}
