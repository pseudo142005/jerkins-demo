pipeline {
    agent any

    stages {
        stage('Welcome') {
            steps {
                echo 'Jenkins loaded this Pipeline from Git'
            }
        }

        stage('Verify') {
            steps {
                sh 'git --version'
                sh 'java -version'
            }
        }
    }
}
