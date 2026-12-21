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
    command:
    - cat
    tty: true
'''
        }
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
                    sh 'python --version'
                    sh 'cd backend && python -c "from app.main import app; print(app.title)"'
                }
            }
        }
    }
}
