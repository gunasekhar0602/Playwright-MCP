pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timeout(time: 60, unit: 'MINUTES')
        skipDefaultCheckout(true)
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
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Docker') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker version && docker compose version'
                    } else {
                        bat 'docker version && docker compose version'
                    }
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'npm ci'
                    } else {
                        bat 'npm ci'
                    }
                }
            }
        }

        stage('Install Playwright Browsers') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'npx playwright install --with-deps'
                    } else {
                        bat 'npx playwright install'
                    }
                }
            }
        }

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
                    def command = "docker compose run --rm -T -e CI=1 playwright-tests ${params.TEST_SUITE}"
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
        success {
            echo "Playwright suite '${params.TEST_SUITE}' completed successfully."
        }
        failure {
            echo "Playwright pipeline failed. Review the Docker and test output above."
        }
        always {
            allure([
                includeProperties: false,
                jdk: '',
                properties: [],
                reportBuildPolicy: 'ALWAYS',
                results: [[path: 'allure-results']]
            ])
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
