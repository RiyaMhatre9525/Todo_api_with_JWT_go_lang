pipeline {
    agent any

    environment {
        VAULT_ADDR = 'http://127.0.0.1:8200'
    }

    stages {
        stage('Clone') {
            steps {
                echo 'Code cloned from GitHub'
            }
        }

        stage('Fetch Secrets from Vault') {
            steps {
                sh '''
                export DATABASE_URL=$(vault kv get -field=DATABASE_URL dev/todo-api)
                export JWT_SECRET=$(vault kv get -field=JWT_SECRET dev/todo-api)
                export PORT=$(vault kv get -field=PORT dev/todo-api)
                echo "Secrets fetched from Vault"
                '''
            }
        }

        stage('Build Go App') {
            steps {
                sh '''
                go version
                go mod tidy
                go build ./...
                '''
            }
        }

        stage('SonarQube Scan') {
            steps {
                withCredentials([string(credentialsId: 'SONAR_AUTH_TOKEN', variable: 'SONAR_TOKEN')]) {
                    sh '''
                    /opt/sonar-scanner/bin/sonar-scanner \
                    -Dsonar.projectKey=todo-api-go \
                    -Dsonar.projectName=todo-api-go \
                    -Dsonar.sources=. \
                    -Dsonar.host.url=http://localhost:9000 \
                    -Dsonar.token=$SONAR_TOKEN
                    '''
                }
            }
        }

        stage('Trivy FS Scan') {
            steps {
                sh 'trivy fs --severity HIGH,CRITICAL --exit-code 0 --no-progress .'
            }
        }

        stage('Secret Scan - TruffleHog') {
            steps {
                sh 'docker run --rm -v "$PWD:/repo" trufflesecurity/trufflehog:latest filesystem /repo --exclude-paths=/repo/.git --no-update --only-verified'
            }
        }
    }
}
