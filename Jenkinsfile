pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build Backend') {
      steps {
        dir('backend') {
          sh 'mvn -B clean package -DskipTests'
        }
      }
    }
    stage('Docker Build') {
      steps { sh 'docker compose -p appgestion build' }
    }
    stage('Docker Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-cred', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker compose -p appgestion push'
        }
      }
    }
    stage('Deploy') {
      steps { sh 'docker compose -p appgestion up -d' }
    }
    stage('Smoke Test') {
      steps {
        timeout(time: 5, unit: 'MINUTES') {
          sh 'until curl -sf http://localhost:8083/entreprise/all > /dev/null; do sleep 5; done'
        }
      }
    }
  }
  post {
    always { sh 'docker logout || true' }
  }
}
