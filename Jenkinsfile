pipeline {
    agent any

    environment {
        NGINX_SERVER = '3.26.195.132'
        NGINX_USER   = 'ubuntu'
        DEPLOY_PATH  = '/var/www/html'
    }

    stages {

        stage('Clone Repository') {
            steps {
                echo 'Cloning the repository...'
                git branch: 'main',
                    url: 'https://github.com/DasariGanesh71/Dynamic-Nginxwebpage.git'
            }
        }

        stage('Deploy to Nginx Server') {
            steps {
                echo 'Deploying to Nginx web server...'
                withCredentials([sshUserPrivateKey(credentialsId: 'nginx-server-key', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        scp -o StrictHostKeyChecking=no -i $SSH_KEY index.html ${NGINX_USER}@${NGINX_SERVER}:${DEPLOY_PATH}/index.html
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Verifying deployment...'
                sh "curl -s -o /dev/null -w 'HTTP Status: %{http_code}' http://${NGINX_SERVER}"
            }
        }

    }

    post {
        success {
            echo '✅ Deployment successful! Webpage is live at http://3.26.195.132'
        }
        failure {
            echo '❌ Deployment failed. Check the logs above.'
        }
    }
}
