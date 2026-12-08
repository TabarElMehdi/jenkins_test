pipeline {
    agent any

    stages {
        stage('Clonage') {
            steps {
                git credentialsId: 'github-token',
                    url: 'https://github.com/TabarElMehdi/jenkins_test.git',
                    branch: 'main'
            }
        }

        stage('Setup') {
            steps {
                sh '''
                    python3 -m venv venv
                    venv/bin/pip install --upgrade pip
                    venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Tests unitaires') {
            steps {
                sh 'venv/bin/python -m pytest tests/'
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh 'venv/bin/bandit -r src/ -ll'
            }
        }

        stage('Secrets Scan - Gitleaks') {
            steps {
                sh '/usr/local/bin/gitleaks detect --source . -v'
            }
        }

        stage('Docker Build + Scan') {
            steps {
                sh '''
                    docker build -t mon_app:latest .
                    trivy image mon_app:latest
                '''
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                    set -e
                    python3 src/app.py > flask.log 2>&1 &
                    APP_PID=$!

                    trap 'kill $APP_PID 2>/dev/null || true' EXIT

                    for i in $(seq 1 15); do
                        if curl -fsS http://127.0.0.1:5000/ > /dev/null; then
                            break
                        fi
                        sleep 1
                    done

                    curl -fsS http://127.0.0.1:5000/ > /dev/null
                    zap-baseline.py -t http://127.0.0.1:5000
                '''
            }
        }

        stage('Clean') {
            steps {
                sh 'rm -rf venv'
            }
        }
    }

    post {
        success {
            echo 'Pipeline DevSecOps réussi'
        }
        failure {
            echo 'Pipeline échoué - faille détectée'
        }
        always {
            echo 'Fin du pipeline'
        }
    }
}
