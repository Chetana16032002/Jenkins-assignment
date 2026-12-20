pipeline {
    agent none

    stages {
        stage('Test') {
            agent { label 'test' }
            steps {
                checkout scm
                sh 'cp -r * /dummy/'
            }
        }

        stage('Prod') {
            agent { label 'prod' }
            steps {
                checkout scm
                sh 'cp -r * /var/www/html/'
            }
        }
    }
}

