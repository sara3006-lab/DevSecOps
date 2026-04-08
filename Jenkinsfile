pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'Java21'
    }

    stages {

        stage('📥 Checkout') {
            steps {
                git credentialsId: 'github-credentials',
                    url: 'https://github.com/sara3006-lab/DevSecOps.git',
                    branch: 'main'
            }
        }

        stage('🔨 Build Maven') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('🧪 Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('🔍 SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar -Dsonar.projectKey=devsecops'
                }
            }
        }

        stage('🛡️ Trivy Scan') {
            steps {
                sh 'trivy fs --severity HIGH,CRITICAL --format table . > trivy-report.txt'
                sh 'cat trivy-report.txt'
            }
        }

    }

    post {
        success {
            echo '✅ Pipeline réussi !'
        }
        failure {
            echo '❌ Pipeline échoué !'
        }
    }
}
