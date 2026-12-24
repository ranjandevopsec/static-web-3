```groovy
pipeline {
    agent any

    environment {
        IMAGE = "ranjandevopsec/static-web-3"
        TAG = "latest"

        // Correct Docker Desktop path
        DOCKER_PATH = 'C:/Users/ranja/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe'
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ranjandevopsec/static-web-3.git'
            }
        }

        stage('Check Docker') {
            steps {
                powershell '''
                    Write-Host "Checking Docker executable..."

                    if (!(Test-Path $env:DOCKER_PATH)) {
                        throw "Docker executable not found: $env:DOCKER_PATH"
                    }

                    & $env:DOCKER_PATH --version

                    if ($LASTEXITCODE -ne 0) {
                        throw "Docker is not working"
                    }

                    Write-Host "Docker executable found successfully"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                powershell '''
                    Write-Host "Building Docker Image..."

                    & $env:DOCKER_PATH build -t "$env:IMAGE`:$env:TAG" .

                    if ($LASTEXITCODE -ne 0) {
                        throw "Docker build failed"
                    }

                    Write-Host "Docker Image built successfully"
                '''
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    powershell '''
                        Write-Host "Logging in to DockerHub..."

                        $env:DOCKER_PASS | & $env:DOCKER_PATH login -u $env:DOCKER_USER --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker login failed"
                        }

                        Write-Host "Pushing Docker Image..."

                        & $env:DOCKER_PATH push "$env:IMAGE`:$env:TAG"

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker push failed"
                        }

                        Write-Host "Docker Image pushed successfully"
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(credentialsId: 'kubeconfig_cred', variable: 'KCFG')
                ]) {
                    powershell '''
                        Write-Host "Updating Kubernetes image..."

                        (Get-Content k8s-deployment.yaml) `
                        -replace 'DOCKERHUB_USERNAME/static-site:latest', "$env:IMAGE`:$env:TAG" |
                        Set-Content k8s-deployment.yaml

                        Write-Host "Applying Kubernetes Deployment..."

                        kubectl --kubeconfig="$env:KCFG" apply -f k8s-deployment.yaml

                        if ($LASTEXITCODE -ne 0) {
                            throw "Kubernetes apply failed"
                        }

                        Write-Host "Checking Deployment Rollout..."

                        kubectl --kubeconfig="$env:KCFG" rollout status deployment/static-site-deploy

                        if ($LASTEXITCODE -ne 0) {
                            throw "Kubernetes rollout failed"
                        }

                        Write-Host "Kubernetes deployment successful"
                    '''
                }
            }
        }
    }

    post {
        always {
            powershell '''
                Write-Host "Docker logout..."

                if (Test-Path $env:DOCKER_PATH) {
                    & $env:DOCKER_PATH logout
                }
            '''
        }

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check Console Output.'
        }
    }
}
```
