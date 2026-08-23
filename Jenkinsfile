pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Klonē kodu no GitHub...'
                checkout scm
            }
        }
        stage('Install Dependencies') {
            steps {
                echo 'Instalē Python atkarības...'
                sh 'pip install pytest --break-system-packages || pip install pytest'
            }
        }
        stage('Run Tests') {
            steps {
                echo 'Palaiž testus...'
                sh 'python3 -m pytest test_calculator.py -v'
            }
        }
        stage('Build Report') {
            steps {
                echo 'Pipeline veiksmīgi pabeigts!'
            }
        }
    }

    post {
        success {
            echo 'Visi testi izgāja veiksmīgi ✅'
        }
        failure {
            echo 'Kaut kas neizdevās ❌'
        }
    }
}
