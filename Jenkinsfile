pipeline {
    agent any

    stages {
        stage ('CheckOut from Git') {
            steps {
                git branch: 'prod', url:'https://github.com/bkrrajmali/bankapp.git'
            }
        }
    }
}