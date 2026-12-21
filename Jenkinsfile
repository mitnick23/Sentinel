pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  serviceAccountName: jenkins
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
  - name: kubectl
    image: rancher/kubectl:v1.30.3
    command: ["cat"]
    tty: true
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

        stage('Update manifest tag') {
            steps {
                container('kubectl') {
                    sh '''
                        sed -i "s#image: .*#image: ${FULL_IMAGE}#" k8s/deployment.yaml
                        cat k8s/deployment.yaml
                    '''
                }
            }
        }

        stage('Check for changes') {
            steps {
                container('kubectl') {
                    script {
                        def diffOutput = sh(
                            script: "kubectl diff -f k8s/ -n app || true",
                            returnStdout: true
                        ).trim()

                        if (diffOutput == "") {
                            echo "No changes detected, skipping apply."
                            env.HAS_CHANGES = "false"
                        } else {
                            echo "Changes detected:\\n${diffOutput}"
                            env.HAS_CHANGES = "true"
                        }
                    }
                }
            }
        }

        stage('Apply') {
            when {
                expression { env.HAS_CHANGES == "true" }
            }
            steps {
                container('kubectl') {
                    sh 'kubectl apply -f k8s/ -n app'
                }
            }
        }
    }
}
