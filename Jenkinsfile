pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/SaiRizwana/labsheet1-2023vz70001.git'
            }
        }

        stage('Install') {
            steps {
                sh '''
                python --version
                python -m ensurepip --user
                python -m  pip install --user pytest
                python -m pip install --user wheel
                '''
            }
        }

        stage('Test') {
            steps {
                sh 'python -m pytest'
            }
        }

        stage('Package') {
            steps {
                sh '''
                python setup.py bdist_wheel
                '''
            }
        }
    }
}
 
