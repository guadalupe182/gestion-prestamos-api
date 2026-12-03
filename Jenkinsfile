pipeline {
    agent any
    options { timeout(time: 15, unit: 'MINUTES') }
    stages {
        stage('📥 Checkout') { steps { checkout scm } }
        stage('☕ Build y Pruebas') {
            steps { sh './mvnw clean compile test' }
        }
    }
    post {
        success { echo '✅ gestion-prestamos-api — TODO BIEN!' }
        failure { echo '❌ Falló gestion-prestamos-api' }
    }
}
