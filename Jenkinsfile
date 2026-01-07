pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/vishalglobe/hello-ci-cd.git', branch: 'main', credentialsId: 'github-cred'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying HTML to Apache...'
                sh 'cp -r * /var/www/html/'
            }
        }
    }
}

