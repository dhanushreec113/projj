pipeline {
    agent any

    parameters {
        string(name: 'BRANCH_NAME',
               defaultValue: 'main',
               description: 'Git branch to build')
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: params.BRANCH_NAME,
                    url: 'https://github.com/dhanushreec113/proj.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
