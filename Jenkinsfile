
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Starting Checkout stage'
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                echo 'Preparing the environment'
                bat 'docker --version'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image'
                bat 'docker build -t projet-devops .'
            }
        }

        stage('Run') {
            steps {
                echo 'Running Docker container'
                bat(returnStatus: true, script: 'docker rm -f test-devops')
                bat 'docker run -d -p 8082:80 --name test-devops projet-devops'
            }
        }

        stage('Smoke Test') {
            steps {
                echo 'Testing the application'
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    bat '''
                        curl -f http://localhost:8082 > smoke-output.txt 2>&1
                        if errorlevel 1 (
                            echo Failed > smoke-result.txt
                            type smoke-output.txt >> smoke-result.txt
                            exit /b 1
                        ) else (
                            echo Passed > smoke-result.txt
                        )
                    '''
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                echo 'Archiving test results'
                writeFile file: 'pipeline-report.txt',
                          text: 'Pipeline 1 - Build and Smoke Test'
                archiveArtifacts artifacts: 'smoke-result.txt,smoke-output.txt,pipeline-report.txt',
                                 allowEmptyArchive: true
            }
        }
    }

    post {
        always {
            echo 'Cleaning Docker container'
            bat(returnStatus: true, script: 'docker rm -f test-devops')
        }
    }
}
