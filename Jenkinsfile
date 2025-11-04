pipeline {
  agent { docker { image 'node:18' } }

  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Install')  { steps { sh 'npm ci || npm install' } }
    stage('Test')     { steps { sh 'npm test' } }
    stage('Pack')     { steps { sh 'npm pack' } }
    stage('Archive')  { steps { archiveArtifacts artifacts: '*.tgz', fingerprint: true } }
  }
}
