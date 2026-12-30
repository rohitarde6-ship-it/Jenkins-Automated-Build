pipeline {

    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven'
    }

    stages {

        stage('Build') {
            steps {
                echo 'Starting Java Build'

                bat 'mvn clean compile'
            }
        }

        stage('Success') {
            steps {
                echo 'Java Project Compiled Successfully!'
            }
        }
    }

}