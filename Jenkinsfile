pipeline {

    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven-3.10.2'
    }

    stages {

        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code from GitHub...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo 'Checking Maven project...'
                bat 'mvn -s E:/maven-settings.xml validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and testing the project...'
                bat 'mvn -s E:/maven-settings.xml clean package'
            }

            post {
                always {
                    echo 'Publishing test reports...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed!'
        }
    }
}