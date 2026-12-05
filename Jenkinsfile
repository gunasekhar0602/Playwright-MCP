pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    triggers {
        pollSCM('H/1 * * * *')
    }

    parameters {
        choice(
            name: 'TEST_SUITE',
            choices: ['all', 'sanity', 'regression', 'web', 'e2e', 'datadriven', 'smoke'],
            description: 'Playwright test suite to run'
        )
    }

    environment {
        CI = '1'
    }

    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker compose build playwright-tests'
                    } else {
                        bat 'docker compose build playwright-tests'
                    }
                }
            }
        }

        stage('Run Playwright Tests') {
            steps {
                script {
                    def command = "docker compose run --rm -e CI=1 playwright-tests ${params.TEST_SUITE}"
                    if (isUnix()) {
                        sh command
                    } else {
                        bat command
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'playwright-report/**, test-results/**, allure-results/**, custom-report/**, reports/**',
                allowEmptyArchive: true,
                fingerprint: true
            )
            script {
                if (isUnix()) {
                    sh 'docker compose down --remove-orphans'
                } else {
                    bat 'docker compose down --remove-orphans'
                }
            }
        }
    }
}
