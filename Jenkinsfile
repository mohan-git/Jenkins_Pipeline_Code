pipeline {
    agent any
    environment {
        name = "mohanr"
    }
    parameters {
        string(name:"person", defaultValue: "Mohan Rathod", description: "who are you")
        booleanParam(name: 'TOGGLE', defaultValue: true, description: 'Toggle this value')
        choice(name: 'City', choices: ['Hyderabad', 'Bangalore', 'Pune'],description:"City located")
    }

    stages {
        stage('Run a command') {
            steps {
                sh '''
                date
                pwd
                cal 2021
                ls -lrt
                '''
            }
        }
        stage('Environment Varaible') {
            environment {
                user_name = "rathod"
            }

            steps {
                sh 'echo "${BUILD_ID}"'
                sh 'echo "${name}"'
                sh 'echo "${user_name}"'
            }
        }
        stage('Parameters') {
            steps {
                echo 'Deploy on Test'
                sh 'echo "${name}"'
                sh 'echo "${person}"'
            }
        }
        stage('Continue') {
            input{
                message "Should we continue ?"
                ok "Yes we should"
            }
            steps {
                echo 'Deploy on Test'
            }
        }
        
        stage('Deploy on prod') {
            steps {
                echo 'Deploy on prod'
            }
        }
    }
    post { 
        always { 
            echo 'I will always say Hello again!'
        }
        failure { 
            echo 'failure stage '
        }
        success { 
            echo 'Success stage!'
        }
    }
}
