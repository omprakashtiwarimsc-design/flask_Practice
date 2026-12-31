pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    triggers { githubPush() }

    environment {
        AWS_REGION     = 'ap-south-1'
        ECR_REPOSITORY = 'flask-practice'
        EC2_INSTANCE_ID = credentials('ec2-instance-id')
        EC2_USER       = 'ubuntu'
        EMAIL_TO       = 'omprakash.tiwarimsc@gmail.com'
        AWS_ACCESS_KEY_ID     = credentials('aws-access-key-id')
        AWS_SECRET_ACCESS_KEY = credentials('aws-secret-access-key')
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    env.FAILED_STAGE = env.STAGE_NAME
                    env.SHA = checkout(scm).GIT_COMMIT
                }
            }
        }

        stage('Install dependencies') {
            steps {
                script { env.FAILED_STAGE = env.STAGE_NAME }
                sh '''
                    set -eu
                    NAME="python-test-${BUILD_NUMBER}"
                    docker rm -f "$NAME" >/dev/null 2>&1 || true
                    docker run -d --name "$NAME" --network host \
                        --volume "$WORKSPACE:/workspace" --workdir /workspace \
                        python:3.12-slim sleep infinity
                    docker exec "$NAME" python -m pip install --no-cache-dir -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                script { env.FAILED_STAGE = env.STAGE_NAME }
                sh '''
                    set -eu
                    NAME="mongo-test-${BUILD_NUMBER}"
                    docker run -d --name "$NAME" -p 127.0.0.1:27018:27017 mongo:7.0
                    trap 'docker rm -f "$NAME" >/dev/null 2>&1 || true' EXIT

                    ready=0
                    for i in $(seq 1 30); do
                        if docker exec "$NAME" mongosh --quiet --eval 'db.adminCommand("ping").ok' | grep -q '^1$'; then
                            ready=1
                            break
                        fi
                        sleep 2
                    done
                    if [ "$ready" -ne 1 ]; then
                        docker logs "$NAME"
                        exit 1
                    fi

                    docker exec \
                        -e MONGO_URI=mongodb://127.0.0.1:27018/test_student_db \
                        -e PYTHONDONTWRITEBYTECODE=1 \
                        "python-test-${BUILD_NUMBER}" \
                        python -m pytest -p no:cacheprovider test_app.py
                '''
            }
        }

        stage('Build image') {
            steps {
                script { env.FAILED_STAGE = env.STAGE_NAME }
                sh 'docker build -t flask-app:$SHA .'
            }
        }

        stage('Push to ECR') {
            steps {
                script {
                    env.FAILED_STAGE = env.STAGE_NAME
                    def account = sh(script: 'aws sts get-caller-identity --query Account --output text', returnStdout: true).trim()
                    env.REGISTRY = "${account}.dkr.ecr.${env.AWS_REGION}.amazonaws.com"
                    env.ECR_IMAGE = "${env.REGISTRY}/${env.ECR_REPOSITORY}"
                }
                sh '''
                    aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $REGISTRY
                    docker tag flask-app:$SHA $ECR_IMAGE:$SHA
                    docker push $ECR_IMAGE:$SHA
                '''
            }
        }

        stage('Deploy') {
            steps {
                script {
                    env.FAILED_STAGE = env.STAGE_NAME
                    env.EC2_HOST = sh(
                        script: '''
                            set -eu
                            host=$(aws ec2 describe-instances \
                                --region "$AWS_REGION" \
                                --instance-ids "$EC2_INSTANCE_ID" \
                                --filters "Name=instance-state-name,Values=running" \
                                --query 'Reservations[0].Instances[0].PublicIpAddress' \
                                --output text)
                            if [ -z "$host" ] || [ "$host" = "None" ]; then
                                echo "No public IP found for running EC2 instance $EC2_INSTANCE_ID in $AWS_REGION." >&2
                                exit 1
                            fi
                            printf '%s' "$host"
                        ''',
                        returnStdout: true
                    ).trim()
                    echo "Deploying to EC2 host ${env.EC2_HOST}"
                }
                sshagent(credentials: ['ec2-ssh-key']) {
                    sh '''
ssh -o StrictHostKeyChecking=accept-new $EC2_USER@$EC2_HOST "ECR_IMAGE=$ECR_IMAGE SHA=$SHA REGISTRY=$REGISTRY AWS_REGION=$AWS_REGION bash -s" <<'REMOTE'
set -e
aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $REGISTRY
docker pull $ECR_IMAGE:$SHA
docker stop flask-app 2>/dev/null || true
docker rm flask-app 2>/dev/null || true
docker run -d --name flask-app --restart unless-stopped --env-file /opt/flask/.env -p 5000:5000 $ECR_IMAGE:$SHA
REMOTE
                    '''
                }
            }
        }

        stage('Health check') {
            steps {
                script { env.FAILED_STAGE = env.STAGE_NAME }
                sh '''
                    for i in $(seq 1 30); do
                        CODE=$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 http://$EC2_HOST:5000/health || true)
                        echo "Attempt $i: HTTP $CODE"
                        [ "$CODE" = "200" ] && exit 0
                        sleep 5
                    done
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'docker rm -f "python-test-${BUILD_NUMBER}" "mongo-test-${BUILD_NUMBER}" >/dev/null 2>&1 || true'
        }
        success {
            emailext to: env.EMAIL_TO,
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Commit SHA: ${env.SHA}\nImage tag: ${env.SHA}\nEC2 host: ${env.EC2_HOST}\nHealth: HTTP 200"
        }
        failure {
            emailext to: env.EMAIL_TO,
                subject: "FAILURE: ${env.FAILED_STAGE} (${env.JOB_NAME} #${env.BUILD_NUMBER})",
                body: "Commit SHA: ${env.SHA ?: 'unknown'}\nFailed stage: ${env.FAILED_STAGE}\nDetails: ${env.BUILD_URL}console (log attached)",
                attachLog: true
        }
    }
}