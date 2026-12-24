pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        FLOWER_DELIVERY_CONNECTION_STRING =
            credentials('flower-delivery-db-url')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Restore') {
            steps {
                sh 'dotnet restore DistributedSystem.sln'
            }
        }

        stage('Build') {
            steps {
                sh 'dotnet build DistributedSystem.sln --configuration Release --no-restore'
            }
        }

        stage('Test') {
            steps {
                sh 'dotnet test Tests/Tests.csproj --configuration Release --no-build --no-restore --logger "trx;LogFileName=TestResults.trx" --results-directory TestResults'
            }
        }

        stage('Package') {
            steps {
                sh 'docker build --file Server/Dockerfile --tag flower-server:$BUILD_NUMBER .'
                sh 'docker image inspect flower-server:$BUILD_NUMBER'
            }
        }

        stage('Deploy') {
            steps {
                sh 'kubectl set image deployment/flower-server server=flower-server:$BUILD_NUMBER'
                sh 'kubectl rollout status deployment/flower-server --timeout=180s'
                sh 'kubectl get deployment flower-server'
                sh 'kubectl get pods -l app=flower-server'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'TestResults/**/*.trx', allowEmptyArchive: true
        }
    }
}