pipeline {

    agent any

    tools {
        maven 'Maven'
    }

    stages {

        stage('Check Java') {
            steps {
                bat 'java -version'
            }
        }

        stage('Check Maven') {
            steps {
                bat 'mvn -version'
            }
        }

        stage('Build Java Project') {
            steps {
                echo 'Starting Java Project Compilation'

                bat 'mvn clean compile'
            }
        }

        stage('Build Success') {
            steps {
                echo 'Java Project Compiled Successfully!'
            }
        }
    }

}