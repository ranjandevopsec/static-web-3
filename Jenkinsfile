```groovy
pipeline {
    agent any

    environment {
        IMAGE = "ranjandevopsec/static-web-3"
        TAG = "latest"
        DOCKER_PATH = 'C:/Program Files/Docker/Docker/resources/bin/docker.exe'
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
                    if (!(Test-Path $env:DOCKER_PATH)) {
                        throw "Docker executable not found: $env:DOCKER_PATH"
                    }

                    & $env:DOCKER_PATH --version

                    if ($LASTEXITCODE -ne 0) {
                        throw "Docker is not working"
                    }
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                powershell '''
                    & $env:DOCKER_PATH build -t "$env:IMAGE`:$env:TAG" .

                    if ($LASTEXITCODE -ne 0) {
                        throw "Docker build failed"
                    }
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
                        $env:DOCKER_PASS | & $env:DOCKER_PATH login -u $env:DOCKER_USER --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker login failed"
                        }

                        & $env:DOCKER_PATH push "$env:IMAGE`:$env:TAG"

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker push failed"
                        }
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
                        (Get-Content k8s-deployment.yaml) `
                        -replace 'DOCKERHUB_USERNAME/static-site:latest', "$env:IMAGE`:$env:TAG" |
                        Set-Content k8s-deployment.yaml

                        kubectl --kubeconfig="$env:KCFG" apply -f k8s-deployment.yaml

                        if ($LASTEXITCODE -ne 0) {
                            throw "Kubernetes apply failed"
                        }

                        kubectl --kubeconfig="$env:KCFG" rollout status deployment/static-site-deploy

                        if ($LASTEXITCODE -ne 0) {
                            throw "Kubernetes rollout failed"
                        }
                    '''
                }
            }
        }
    }

    post {
        always {
            powershell '''
                if (Test-Path $env:DOCKER_PATH) {
                    & $env:DOCKER_PATH logout
                }
            '''
        }
    }
}
```
