
pipeline {
    agent {
        label 'windows-agent'
    }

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
                bat 'dotnet restore DistributedSystem.sln'
            }
        }

        stage('Build') {
            steps {
                bat 'dotnet build DistributedSystem.sln --configuration Release --no-restore'
            }
        }

        stage('Test') {
            steps {
                bat 'dotnet test Tests/Tests.csproj --configuration Release --no-build --no-restore --logger "trx;LogFileName=TestResults.trx" --results-directory TestResults'
            }
        }

        stage('Package') {
            steps {
                bat 'docker build --file Server/Dockerfile --tag flower-server:%BUILD_NUMBER% .'
                bat 'docker image inspect flower-server:%BUILD_NUMBER%'
            }
        }

        stage('Deploy') {
            steps {
                // bat 'kubectl set image deployment/flower-server-wrong server=flower-server:%BUILD_NUMBER%'
                bat 'kubectl set image deployment/flower-server server=flower-server:%BUILD_NUMBER%'
                bat 'kubectl rollout status deployment/flower-server --timeout=180s'
                bat 'kubectl get deployment flower-server'
                bat 'kubectl get pods -l app=flower-server'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'TestResults/**/*.trx', allowEmptyArchive: true
        }
    }
}
