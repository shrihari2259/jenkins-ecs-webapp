pipeline {
agent any
environment {
AWS_REGION = 'ap-south-1'
ACCOUNT_ID = 'YOUR_ACCOUNT_ID'
REPO = 'jenkins-ecs-webapp'
REGISTRY = "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
}
stages {
stage('Checkout') {
steps { checkout scm }
}
stage('Build Image') {
steps {
sh 'docker build -t $REGISTRY/$REPO:$BUILD_NUMBER -t $REGISTRY/$REPO:latest .'
}
}
stage('Login to ECR') {
steps {
sh 'aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $REGISTRY'
}
}
stage('Push to ECR') {
steps {
sh 'docker push $REGISTRY/$REPO:$BUILD_NUMBER'
sh 'docker push $REGISTRY/$REPO:latest'
}
}
}
}
