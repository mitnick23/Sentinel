pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Sanity check') {
            steps {
                sh 'echo "Pipeline is alive"'
                sh 'ls -la backend/'
            }
        }
    }
}
