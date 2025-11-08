pipeline {
    agent any
    
    stages {
        stage('pre-step') {
            steps {
                sh 'sudo rm -rf /var/www/html/*  /var/www/html/.git'
            }
        }
        stage('install httpd') {
            steps {
                sh 'sudo yum install httpd -y'
                }
            }
            
        stage('start service') {
            steps {
                sh 'sudo systemctl start httpd'
                }
             }
             
        stage('deploy website') {
            steps {
                sh ' sudo git clone  https://github.com/ashwindevop/myweb1may.git /var/www/html'
            }
        }
    }
    
    
}
