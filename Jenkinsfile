pipeline {
    agent any
    tools {
        maven 'maven'
        jdk 'jdk21'
    }

    stages {
        stage ('CheckOut from Git') {
            steps {
                git branch: 'prod', url:'https://github.com/bkrrajmali/bankapp.git'
            }
        }

        stage ('Maven Compile') {
            steps {
                echo "This is Maven Compile Stage"
                dir('backend') {
                    sh 'mvn -B compile'
                }
            }
        }
      stage ('Maven Test') {
            steps {
                echo "This is Maven test Stage"
                dir('backend') {
                    sh 'mvn -B test'
                }
        post {
            always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        } 
    stage ('Frontend Test') {
            steps {
                echo "This is Frontend NODEJS  Test Stage"
                dir('frontend') {
                   sh 'npm install'
                   sh 'npm test'
                }
            }
        }
    stage ('File System Scan By Trivy') {
            steps {
                echo "Trivy Scan Started"
                sh 'trivy fs --format table --output trivy-fs-report.txt  --severity HIGH,CRITICAL .'
            }
        post {
        always {
            // Archive the scan report regardless of whether vulnerabilities were found
            archiveArtifacts artifacts: 'trivy-fs-report.txt', allowEmptyArchive: true
        }
      }
    }
  }
}