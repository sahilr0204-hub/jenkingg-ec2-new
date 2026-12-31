pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy to EC2') {
            steps {
                sshagent(credentials: ['ec2-ssh-key']) {
                    sh '''
                        scp -o StrictHostKeyChecking=no index.html style.css ec2-user@3.110.123.250:/tmp/
                        ssh -o StrictHostKeyChecking=no ec2-user@3.110.123.250 "sudo cp /tmp/index.html /tmp/style.css /usr/share/nginx/html/"
                    '''
                }
            }
        }
    }
}