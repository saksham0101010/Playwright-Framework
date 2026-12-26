

pipeline {
    agent any

    environment {
        CI = 'true'
        API_URL = 'https://conduit-api.bondaracademy.com/'
        APP_URL = 'https://conduit.bondaracademy.com/'
        USER_NAME = 'saksham_0608'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm ci'
            }
        }

        stage('Install Playwright Browser') {
            steps {
                bat 'npx playwright install chromium'
            }
        }

        stage('Run Playwright Tests') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'conduit-login',
                    usernameVariable: 'EMAIL',
                    passwordVariable: 'PASSWORD'
                )]) {
                    bat 'set URL=%APP_URL% && npm run ci'
                }
            }
        }
    }

    post {
        always {
            echo 'Playwright execution completed.'
        }
    }
}
