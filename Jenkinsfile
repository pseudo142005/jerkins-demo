pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Welcome') {
            steps {
                echo 'Jenkins noticed a repository change auto build'
            }
        }
    }
}
