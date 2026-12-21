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
    args:
      - "--insecure-registry=registry.registry.svc.cluster.local:5000"
'''
        }
    }

    environment {
        REGISTRY   = "registry.registry.svc.cluster.local:5000"
        IMAGE_NAME = "sentinel-api"
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
        FULL_IMAGE = "${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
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
                        docker build -t ${FULL_IMAGE} .
                    '''
                }
            }
        }

        stage('Push image') {
            steps {
                container('docker') {
                    sh 'docker push ${FULL_IMAGE}'
                }
            }
        }
    }
}
