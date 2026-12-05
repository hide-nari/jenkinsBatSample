pipeline {
    agent any

    stages {
        stage('one') {
            steps {
                echo 'one'
//                 sh 'sftp -i /Users/one/.ssh/mac.pem ec2-user@52.197.177.236'
                sh 'scp -i /Users/one/.ssh/mac.pem -r html ec2-user@52.197.177.236:/efs-one/html'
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