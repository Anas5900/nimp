pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('List files') {
            steps {
                sh 'ls -la'
            }
        }
    }
}
