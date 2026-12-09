pipeline {
    agent any
    environment {
        IMAGE     = 'meridian'
        CONTAINER = 'meridian'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build Image') {
            steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .' }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    docker rm -f test-$IMAGE || true
                    docker run -d --name test-$IMAGE $IMAGE:latest
                    sleep 5
                    docker exec test-$IMAGE wget -qO- http://127.0.0.1/health
                '''
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $CONTAINER || true
                    docker run -d --name $CONTAINER --restart unless-stopped -p 80:80 $IMAGE:latest
                '''
            }
        }
    }
    post {
        always { sh 'docker rm -f test-$IMAGE || true; docker image prune -f' }
        success { echo 'Deployed: open http://<server-public-ip>' }
    }
}
