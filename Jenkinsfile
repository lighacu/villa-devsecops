

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m venv venv || true'
                sh 'venv/bin/pip install -r requirements.txt'
                sh 'venv/bin/pip install pip-audit'
            }
        }

        stage('Django System Check') {
            steps {
                sh 'venv/bin/python manage.py check'
            }
        }

        stage('Dependency Scan') {
            steps {
                sh 'mkdir -p reports'
                sh 'venv/bin/pip-audit -r requirements.txt -f json -o reports/pip-audit.json || true'
            }
        }

        stage('SonarQube SAST') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarCloud') {
                        withEnv(['SONAR_SCANNER_JAVA_OPTS=-Xmx512m']) {
                            sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=lighacu_villa-devsecops \
                            -Dsonar.organization=lighacu \
                            -Dsonar.sources=. \
                            -Dsonar.inclusions=**/*.py \
                            -Dsonar.tests=. \
                            -Dsonar.test.inclusions=**/tests.py \
                            -Dsonar.exclusions=venv/**,**/__pycache__/**,media/**,static/**,reports/**,db.sqlite3,**/migrations/**,**/tests.py \
                            -Dsonar.python.version=3.14
                            """
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true
        }
    }
}

