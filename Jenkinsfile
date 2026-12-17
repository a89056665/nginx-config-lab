pipeline {
    agent any
    options { disableConcurrentBuilds() }
    triggers { pollSCM('H/2 * * * *') }

    stages {
        stage('Validate') {
            steps {
                sh 'ansible-playbook ansible/deploy.yml --tags validate'
            }
        }
        stage('Deploy') {
            steps {
                sh 'ansible-playbook ansible/deploy.yml --skip-tags validate'
            }
        }
    }

    post {
        success { echo 'Конфигурация применена' }
        failure { echo 'Релиз остановлен, смотрите лог' }
    }
}
