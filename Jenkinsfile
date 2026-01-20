pipeline {
    agent any

    environment {
        APP = 'Aplicacion'
        ENTORNO = '{DEV | QA | PROD}'
        MENSAJE = 'Aplicacion que hace algo '
    }
    stages {
        stage('Info') {
            steps {
                echo "Nombre_APP = {env.APP}"
                echo "ENTORNO = {env.ENTORNO}"
                echo "MENSAJE = {env.MENSAJE}"
                echo "JOB_NAME = ${env.JOB_NAME}"
                echo "BUILD_NUMBER = ${env.BUILD_NUMBER}"
            }
        }
        
        stage('Aprobacion') {
            steps {
                input message: "¿Desplegar ${env.APP}?", ok: 'Continuar'
            }
        }
        
        stage('Simular Continuar') {
            steps {
                echo 'Desplegando ${env.APP} en ${env.ENTORNO}...'
            }
        }
    }
    
    post {
        success {
            echo 'OK: build existos'
        }
        failure {
            echo "ERROR: build fallido."
        }
        aborted {
            echo "CANCELADO: se abortó en el input o manualmente."
        }
        always {
            echo "FIN: este bloque siempre se ejecuta."
        }
    }
}
