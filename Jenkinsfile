pipeline {
    agent any

    environment {
        IMAGE_NAME = 'gestion-prestamos-api'
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('🔍 Verificar Código') {
            steps {
                echo "✅ Verificando rama: ${env.BRANCH_NAME}"
                sh 'git status'
            }
        }

        stage('🔨 Compilar y Probar') {
            steps {
                echo "🔨 Compilando con Maven..."
                sh './mvnw clean compile -DskipTests'
            }
        }

        stage('🧪 Ejecutar Pruebas') {
            steps {
                echo "🧪 Ejecutando pruebas..."
                sh './mvnw test'
            }
        }

        stage('📦 Empaquetar') {
            steps {
                echo "📦 Generando archivo JAR..."
                sh './mvnw package -DskipTests'
            }
        }
    }

    post {
        success {
            echo "✅ ¡Build exitoso! ✅"
        }
        failure {
            echo "❌ Falló el pipeline — revisa los errores arriba"
        }
    }
}
