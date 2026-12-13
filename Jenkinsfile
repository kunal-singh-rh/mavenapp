pipeline {
    agent { 
        label 'agent-linux'
    }
    
    tools {
        maven 'Maven-3'
    }

    stages {
        stage('Check Environment') {
            steps {
                sh '''
                hostname
                java --version
                mvn --version
                '''
            }
        }
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/kunal-singh-rh/mavenapp.git'
            }
        }
        stage('Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }
        stage('Testing') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
