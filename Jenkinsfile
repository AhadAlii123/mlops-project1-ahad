pipeline {
    agent any
    stages {
        stage('Cleanup') {
            steps {
                sh 'docker stop ahad-ml-app || true'
                sh 'docker rm ahad-ml-app || true'
            }
        }
        stage('Docker Pull') {
            steps {
                sh 'docker pull ahadalii123/mlops-app:v1'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker run -d -p 8081:5000 --name ahad-ml-app ahadalii123/mlops-app:v1'
            }
        }
    }
}
