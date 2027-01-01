pipeline {
    agent any

    environment {
        BACKEND_IMAGE = 'harshchaudhary01/backend-app:latest'
        FRONTEND_IMAGE = 'harshchaudhary01/frontend-app:latest'
        GITLEAKS_PATH = 'C:\\Users\\Harsh Aman\\AppData\\Local\\Microsoft\\WinGet\\Packages\\Gitleaks.Gitleaks_Microsoft.Winget.Source_8wekyb3d8bbwe\\gitleaks.exe'
        TRIVY_PATH = 'C:\\Users\\Harsh Aman\\AppData\\Local\\Microsoft\\WinGet\\Packages\\AquaSecurity.Trivy_Microsoft.Winget.Source_8wekyb3d8bbwe\\trivy.exe'
    }

    stages {

        // 1. CHECKOUT
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/harshchaudhary01/dockercompose-jenkins.git'
            }
        }

        // 2. GITLEAKS SCAN
        stage('Gitleaks Scan') {
            steps {
                bat '''
                    "%GITLEAKS_PATH%" git . --report-format json --report-path gitleaks-report.json --redact --exit-code 1
                '''
            }
        }

        // 3. SONARQUBE ANALYSIS
        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQubeServer') {
                        bat """
                            "${scannerHome}\\bin\\sonar-scanner.bat" ^
                            -Dsonar.projectKey=dockercompose-jenkins ^
                            -Dsonar.exclusions=**/node_modules/**,**/coverage/**,**/dist/**,**/build/**
                        """
                    }
                }
            }
        }

        // 4. SONAR QUALITY GATE
        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // 5. BUILD DOCKER IMAGES
        stage('Build Images') {
            steps {
                bat 'docker build -t %BACKEND_IMAGE% backend'
                bat 'docker build -t %FRONTEND_IMAGE% frontend'
            }
        }

        // 6. TRIVY SCAN
        stage('Trivy Scan') {
            steps {
                bat '''
                    "%TRIVY_PATH%" image --severity HIGH,CRITICAL --format json -o backend-report.json %BACKEND_IMAGE%

                    "%TRIVY_PATH%" image --severity HIGH,CRITICAL --format json -o frontend-report.json %FRONTEND_IMAGE%
                '''
            }
        }

        // 7. PUSH TO DOCKER HUB
        
        
        stage('Push Images') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    script {
                        try {
                            bat '''
                                @echo off
                                powershell -NoProfile -NonInteractive -Command "$env:DOCKER_PASS | docker login -u $env:DOCKER_USER --password-stdin"

                                if errorlevel 1 exit /b 1
                            '''

                            bat 'docker push %BACKEND_IMAGE%'
                            bat 'docker push %FRONTEND_IMAGE%'
                        }
                        finally {
                            bat 'docker logout'
                        }
                    }
                }
            }
        }

        // 8. DEPLOY USING DOCKER COMPOSE
        stage('Deploy Containers') {
            steps {
                script {
                    // Stop existing Compose deployment
                    bat 'docker compose down --remove-orphans'

                    // Remove old containers with conflicting names
                    bat(
                        returnStatus: true,
                        script: 'docker rm -f backend frontend backend-container frontend-container'
                    )

                    // Deploy updated containers
                    bat 'docker compose up -d --force-recreate --pull never'
                }
            }
        }

        // 9. VERIFY DEPLOYMENT
        stage('Verify Deployment') {
            steps {
                bat 'docker compose ps'
                bat 'docker ps'
                bat 'docker compose logs --tail=30'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*.json',
                allowEmptyArchive: true
        }

        success {
            echo 'Pipeline completed successfully!'
            echo 'Docker images built, scanned, pushed and deployed.'
        }

        failure {
            echo 'Pipeline failed. Check the failed stage and console output.'
        }
    }
}