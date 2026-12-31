pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Build and push image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        'dockerhub-creds'
                    ) {
                        def image = docker.build(
                            'pseudo14/jenkins-demo:' + env.BUILD_NUMBER
                        )
                        image.push()
                    }
                }
            }
        }
    }
}
