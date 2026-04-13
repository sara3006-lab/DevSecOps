pipeline {
    agent any

    tools {
        maven 'maven3'
        jdk 'java21'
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
                   sh '''mvn sonar:sonar \
                       -Dsonar.projectKey=devsecops \
                       -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml'''
               }
           }

        }

        stage('⏳ Quality Gate') {
    steps {
        script {
            def qg = sh(
                script: '''curl -s "http://localhost:9000/api/qualitygates/project_status?projectKey=devsecops" \
                -u admin:admin1 | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['projectStatus']['status'])"''',
                returnStdout: true
            ).trim()
            echo "Quality Gate Status: ${qg}"
            if (qg != 'OK') {
                error "Quality Gate failed: ${qg}"
            }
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
