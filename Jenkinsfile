pipeline {
    agent any
    triggers {
        pollSCM('H/5 * * * *')   
    }
    stages {
        stage('Build') {
            steps {
                git branch: 'main', url: 'https://github.com/kishor17434-collab/jenkins-pipeline-demo'
                echo 'Building...'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying...'
            }
        }
        stage('Notify') {
            steps {
                echo 'Notifying team about build status...'
                bat 'echo Notification sent successfully!'
            }
        }
    }
    post {
        success { echo 'Pipeline successful!' }
        failure { echo 'Pipeline failed!' }
    }
}
