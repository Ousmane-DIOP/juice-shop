pipeline {
    agent any
    
    stages {
        stage('Semgrep Scan') {
            steps {
                sh '''
                    echo "===== SCAN SECURITE ====="
                    rm -rf /tmp/js-temp
                    git clone --depth 1 https://github.com/juice-shop/juice-shop.git /tmp/js-temp
                    cd /tmp/js-temp
                    pip3 install semgrep
                    semgrep scan --config auto --text > rapport.txt
                    cat rapport.txt
                '''
            }
        }
        
        stage('Archiver') {
            steps {
                archiveArtifacts artifacts: '/tmp/js-temp/rapport.txt', allowEmptyArchive: true
            }
        }
    }
    
    post {
        always {
            sh 'rm -rf /tmp/js-temp'
            emailext(
                subject: "Scan #${BUILD_NUMBER} termine",
                body: "Resultat: ${currentBuild.currentResult}",
                to: 'ousmanediop1110@gmail.com'
            )
        }
    }
}
