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

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis...'

                withSonarQubeEnv(
                    installationName: 'SonarQube-Local',
                    credentialsId: 'sonarqube-token'
                ) {
                    withCredentials([
                        string(
                            credentialsId: 'sonarqube-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        bat 'mvn -s E:/maven-settings.xml sonar:sonar'
                    }
                }
            }
        }

    }

    post {
        success {
            echo 'Build and SonarQube analysis completed successfully!'
        }

        failure {
            echo 'Pipeline failed! Check Console Output.'
        }
    }
}