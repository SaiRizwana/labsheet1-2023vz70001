pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/SaiRizwana/labsheet1-2023vz70001.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python --version'
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh 'pytest'
            }
        }
    }
}
 
