pipeline {
    agent any

    stages {
        stage('one') {
            steps {
                echo 'one'
                sh 'printenv'
                sh 'ls -la'
            }
        }
        stage('two') {
            steps {
                echo 'two'
            }
        }
        stage('three') {
            steps {
                echo 'three'
            }
        }
    }
}