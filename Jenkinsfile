pipeline {
    agent any
    stages {
        stage('Installing Apache2') {
            steps {
                sh 'sudo apt update'
                sh 'sudo apt install -y apache2'
                sh "sudo ufw allow 'Apache Full'"
                sh 'sudo systemctl status apache2 --no-pager'
            }
        }
        stage('Checking Logs') {
            steps {
                echo "Searching for 4xx and 5xx errors || true"
                sh 'sudo grep " [45][0-9][0-9] " /var/log/apache2/access.log'
            }
        }
    }
}