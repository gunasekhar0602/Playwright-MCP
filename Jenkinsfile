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
                sh 'docker compose build playwright-tests'
            }
        }

        stage('Run Playwright Tests') {
            steps {
                sh """
                    docker compose run --rm \
                        -e CI=1 \
                        playwright-tests ${params.TEST_SUITE}
                """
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
            sh 'docker compose down --remove-orphans'
        }
    }
}
