pipeline {
  agent any
  stages {
     stage('checkout') {
      steps {
        // Explicitly specify the main branch here
        git branch: 'main', url: 'https://github.com/pillailakshmi099-ops/html_job.git'
      }
    }
    stage('publish') {
      steps {
          publishHTML([
             allowMissing: true,
             alwaysLinkToLastBuild: false,
             keepAll: false,
             reportDir: '.',
             reportFiles: 'html_page.html',
             reportName: 'MY HTML PAGE'
          ])
      }
    }
  }
}
