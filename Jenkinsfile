// ============================================================
// Jenkinsfile — CI/CD Pipeline for ECS Fargate Deployment
// Stages: Test → Build → Push to ECR → Deploy → Rollback
// ============================================================

pipeline {
    agent any

    environment {
        AWS_REGION      = 'us-east-1'
        ECR_REPO        = credentials('ECR_REPO_URL')       // set in Jenkins credentials
        AWS_CREDENTIALS = credentials('aws-jenkins-creds')  // AWS key pair in Jenkins
        PROJECT_NAME    = 'social-feed'
        ECS_CLUSTER     = "${PROJECT_NAME}-prod-cluster"
        ECS_SERVICE     = "${PROJECT_NAME}-service"
        IMAGE_TAG       = "${BUILD_NUMBER}-${GIT_COMMIT[0..6]}"
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }

    stages {

        // ── Stage 1: Run Tests ──────────────────────────────
        stage('Test') {
            steps {
                echo "Running tests..."
                sh '''
                    pip install -r app/requirements.txt --quiet
                    pytest app/tests/ -v --tb=short
                '''
            }
            post {
                failure {
                    echo "Tests failed. Aborting pipeline."
                }
            }
        }

        // ── Stage 2: Build Docker Image ─────────────────────
        stage('Build') {
            steps {
                echo "Building Docker image: ${IMAGE_TAG}"
                sh '''
                    docker build \
                        --build-arg BUILD_DATE=$(date -u +"%Y-%m-%dT%H:%M:%SZ") \
                        --build-arg GIT_COMMIT=${GIT_COMMIT} \
                        -t ${PROJECT_NAME}:${IMAGE_TAG} \
                        -f app/Dockerfile .
                '''
            }
        }

        // ── Stage 3: Push to ECR ────────────────────────────
        stage('Push to ECR') {
            steps {
                withAWS(credentials: 'aws-jenkins-creds', region: "${AWS_REGION}") {
                    sh '''
                        # Authenticate Docker to ECR
                        aws ecr get-login-password --region ${AWS_REGION} | \
                            docker login --username AWS --password-stdin ${ECR_REPO}

                        # Tag and push
                        docker tag ${PROJECT_NAME}:${IMAGE_TAG} ${ECR_REPO}:${IMAGE_TAG}
                        docker tag ${PROJECT_NAME}:${IMAGE_TAG} ${ECR_REPO}:latest
                        docker push ${ECR_REPO}:${IMAGE_TAG}
                        docker push ${ECR_REPO}:latest

                        echo "Pushed ${ECR_REPO}:${IMAGE_TAG}"
                    '''
                }
            }
        }

        // ── Stage 4: Update ECS Task Definition ────────────
        stage('Update Task Definition') {
            steps {
                withAWS(credentials: 'aws-jenkins-creds', region: "${AWS_REGION}") {
                    sh '''
                        # Get current task definition
                        TASK_DEF=$(aws ecs describe-task-definition \
                            --task-definition ${PROJECT_NAME}-task \
                            --query "taskDefinition" \
                            --output json)

                        # Update image tag in task definition
                        NEW_TASK_DEF=$(echo $TASK_DEF | python3 -c "
import json, sys
td = json.load(sys.stdin)
td['containerDefinitions'][0]['image'] = '${ECR_REPO}:${IMAGE_TAG}'
for key in ['taskDefinitionArn','revision','status','requiresAttributes',
            'compatibilities','registeredAt','registeredBy']:
    td.pop(key, None)
print(json.dumps(td))
")
                        # Register new task definition revision
                        NEW_ARN=$(aws ecs register-task-definition \
                            --cli-input-json "$NEW_TASK_DEF" \
                            --query "taskDefinition.taskDefinitionArn" \
                            --output text)

                        echo "Registered new task: $NEW_ARN"
                        echo $NEW_ARN > /tmp/new_task_arn.txt
                    '''
                }
            }
        }

        // ── Stage 5: Deploy to ECS ──────────────────────────
        stage('Deploy') {
            steps {
                withAWS(credentials: 'aws-jenkins-creds', region: "${AWS_REGION}") {
                    sh '''
                        NEW_ARN=$(cat /tmp/new_task_arn.txt)

                        # Rolling update — ECS handles zero-downtime
                        aws ecs update-service \
                            --cluster ${ECS_CLUSTER} \
                            --service ${ECS_SERVICE} \
                            --task-definition $NEW_ARN \
                            --force-new-deployment

                        echo "Waiting for deployment to stabilize..."
                        aws ecs wait services-stable \
                            --cluster ${ECS_CLUSTER} \
                            --services ${ECS_SERVICE}

                        echo "Deployment successful!"
                    '''
                }
            }
        }

        // ── Stage 6: Health Check ───────────────────────────
        stage('Health Check') {
            steps {
                withAWS(credentials: 'aws-jenkins-creds', region: "${AWS_REGION}") {
                    sh '''
                        ALB_DNS=$(aws elbv2 describe-load-balancers \
                            --names ${PROJECT_NAME}-alb \
                            --query "LoadBalancers[0].DNSName" \
                            --output text)

                        echo "Checking health at http://${ALB_DNS}/health"
                        STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://${ALB_DNS}/health)

                        if [ "$STATUS" != "200" ]; then
                            echo "Health check failed with status $STATUS"
                            exit 1
                        fi

                        echo "Health check passed (HTTP $STATUS)"
                    '''
                }
            }
        }
    }

    // ── Rollback on Failure ──────────────────────────────────
    post {
        failure {
            withAWS(credentials: 'aws-jenkins-creds', region: "${AWS_REGION}") {
                sh '''
                    echo "Pipeline failed — rolling back to previous task definition..."

                    PREV_TASK=$(aws ecs describe-services \
                        --cluster ${ECS_CLUSTER} \
                        --services ${ECS_SERVICE} \
                        --query "services[0].deployments[-1].taskDefinition" \
                        --output text)

                    aws ecs update-service \
                        --cluster ${ECS_CLUSTER} \
                        --service ${ECS_SERVICE} \
                        --task-definition $PREV_TASK

                    echo "Rolled back to $PREV_TASK"
                '''
            }
            echo "Rollback complete. Notifying team..."
        }

        success {
            echo "Deployment ${IMAGE_TAG} succeeded!"
        }

        always {
            // Clean up local Docker images
            sh 'docker image prune -f || true'
        }
    }
}
