
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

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
                bat 'git --version'
            }
        }

        stage('Build') {
            steps {
                script {
                   def tag = bat(
                        returnStdout: true,
                        script: 'powershell -NoProfile -Command "git tag --points-at HEAD"'
                    ).trim()
                    
                    if (!tag) {
                        error 'Aucun tag Git trouvé sur ce commit'
                    }

                    if (tag && tag.startsWith('v')) {
                        env.IMAGE_TAG = tag
                        env.PIPELINE_NAME = 'Pipeline 3 - Versioned Build'
                    } else {
                        env.IMAGE_TAG = 'latest'
                        env.PIPELINE_NAME = 'Build and Smoke Test'
                    }

                    writeFile file: 'version.txt', text: env.IMAGE_TAG

                    bat 'docker build -t projet-devops:%IMAGE_TAG% .'
                }
            }
        }

        stage('Run') {
            steps {
                bat(returnStatus: true, script: 'docker rm -f test-devops')
                bat 'docker run -d -p 8082:80 --name test-devops projet-devops:%IMAGE_TAG%'
            }
        }

        stage('Smoke Test') {
            steps {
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
                writeFile file: 'pipeline-report.txt',
                    text: "${env.PIPELINE_NAME}\nDocker image: projet-devops:${env.IMAGE_TAG}\nVersion: ${env.IMAGE_TAG}"

                archiveArtifacts artifacts: 'version.txt,smoke-result.txt,smoke-output.txt,pipeline-report.txt',
                    allowEmptyArchive: false,
                    fingerprint: true
            }
        }
    }

    post {
        always {
            bat(returnStatus: true, script: 'docker rm -f test-devops')
        }
    }
}
