pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: python
    image: python:3.12-slim
    command: ["cat"]
    tty: true
  - name: docker
    image: docker:24-dind
    securityContext:
      privileged: true
    tty: true
'''
        }
    }

    environment {
        IMAGE_NAME = "sentinel-api"
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install deps') {
            steps {
                container('python') {
                    sh 'cd backend && pip install --no-cache-dir -r requirements.txt'
                }
            }
        }

        stage('Sanity check') {
            steps {
                container('python') {
                    sh 'cd backend && python -c "from app.main import app; print(app.title)"'
                }
            }
        }

        stage('Build image') {
            steps {
                container('docker') {
                    sh '''
                        cd backend
                        docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                        docker images
                    '''
                }
            }
        }
    }
}
