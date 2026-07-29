pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/divyanshhhhhhh7/samplewebpage.git'
            }
        }

        stage('Verify Files') {
            steps {
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Build') {
            steps {
                echo 'No build required for HTML project.'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Website deployed successfully!'
            }
        }
    }
}
