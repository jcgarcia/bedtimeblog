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
    stage('Push to GitHub Registry') {
      when {
        branch 'main'
      }
      steps {
        script {
          withCredentials([usernamePassword(credentialsId: 'ghcr-credentials', usernameVariable: 'GHCR_USER', passwordVariable: 'GHCR_TOKEN')]) {
            sh '''
              echo $GHCR_TOKEN | docker login ghcr.io -u $GHCR_USER --password-stdin
              docker tag bedtime-blog:latest ghcr.io/jcgarcia/blog:latest
              docker tag bedtime-blog:latest ghcr.io/jcgarcia/blog:${BUILD_NUMBER}-${GIT_COMMIT:0:7}
              docker push ghcr.io/jcgarcia/blog:latest
              docker push ghcr.io/jcgarcia/blog:${BUILD_NUMBER}-${GIT_COMMIT:0:7}
              docker logout ghcr.io || true
            '''
          }
        }
      }
    }
    stage('Deploy') {
      steps {
        // For local/VM: use SSH, rsync, or scp to deploy build and restart services
        // For cloud: use AWS CLI, OCI CLI, or Docker as needed
        echo 'Deploy step here'
      }
    }
  }
}
