pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Build image') {
            steps {
                sh 'docker build --tag jenkins-demo:$BUILD_NUMBER .'
            }
        }

        stage('Check image') {
            steps {
                sh 'docker image inspect jenkins-demo:$BUILD_NUMBER'
            }
        }
    }
}
