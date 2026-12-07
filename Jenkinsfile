pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'Java'
    }

    environment {
        JAVA_HOME = "${tool 'Java'}"
        M2_HOME = "${tool 'Maven'}"
        PATH = "${M2_HOME}/bin;${JAVA_HOME}/bin;${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/spring-projects/spring-petclinic'
            }
        }
        stage('Build') {
            steps {
                bat '.\\mvnw.cmd clean package'
            }
        }
        stage('Test') {
            steps {
                bat '.\\mvnw.cmd test'
            }
            post {
                always {
                    junit 'target\\surefire-reports\\*.xml' // Publikuje raport z wynikami testu JUnit.
                }
            }
        }
    }
}
