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
      - "--insecure-registry=10.43.212.93:5000"
  - name: git
    image: alpine/git:2.45.2
    command: ["cat"]
    tty: true
'''
        }
    }

    environment {
        REGISTRY   = "10.43.212.93:5000"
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

        stage('Commit & push manifest') {
            steps {
                container('git') {
                    withCredentials([usernamePassword(
                        credentialsId: 'github-push-creds',
                        usernameVariable: 'GIT_USER',
                        passwordVariable: 'GIT_TOKEN'
                    )]) {
                        sh '''
                            sed -i "s#image: .*#image: ${FULL_IMAGE}#" k8s/deployment.yaml
                            cat k8s/deployment.yaml

                            git config --global user.email "jenkins@sentinel.local"
                            git config --global user.name "Jenkins CI"
                            git config --global --add safe.directory '*'

                            git add k8s/deployment.yaml

                            if git diff --cached --quiet; then
                                echo "No manifest changes to commit."
                            else
                                git commit -m "ci: update sentinel-api image to ${FULL_IMAGE}"
                                git remote set-url origin https://${GIT_USER}:${GIT_TOKEN}@github.com/mitnick23/sentinel.git
                                git push origin HEAD:main
                            fi
                        '''
                    }
                }
            }
        }
    }
}
