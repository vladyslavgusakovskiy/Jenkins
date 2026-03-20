pipeline {
    agent any
    stages {
        stage('Installing Apache2') {
            steps {
                sh 'sudo apt update'
                sh 'sudo apt install -y apache2'
                sh "sudo ufw allow 'Apache Full'"
                sh 'sudo systemctl status apache2'
            }
        }
    }
}