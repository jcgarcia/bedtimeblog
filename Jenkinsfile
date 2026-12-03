pipeline {
  agent any
  environment {
    NODE_ENV = 'production'
    // Add DB and OAuth secrets here or use Jenkins credentials
  }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Install Dependencies') {
      steps {
        sh 'pnpm install'
      }
    }
    stage('Build Frontend') {
      steps {
        sh 'cd client && pnpm build'
      }
    }
    stage('Test (Optional)') {
      steps {
        sh 'pnpm test || true'
      }
    }
    stage('Build Docker Image') {
      steps {
        sh 'docker build -t bedtime-blog:latest .'
      }
    }
    stage('Deploy') {
      steps {
        // For AWS k3s migration: images are pre-built and in GitHub registry
        // - ghcr.io/jcgarcia/blog-backend:latest
        // - ghcr.io/jcgarcia/blog-frontend:latest
        // - ghcr.io/jcgarcia/oidc-provider:latest
        // - ghcr.io/jcgarcia/blog-postgres:latest
        // Deploy with: kubectl apply -f k8s-deployment.yaml
        echo 'Deploy to k3s cluster with pre-built images from GitHub registry'
      }
    }
  }
}
