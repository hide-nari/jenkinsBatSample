pipeline {
    agent any

    environment{
        INPUT_PATH = '/html'
        PUT_SERVER = '52.197.177.236'
        PUT_PATH = '/efs-one/html'
    }

    stages {
        stage('scp file transfer') {
            steps {
                echo "${git_url}"
                echo "${branch}"
//                 sh 'scp -i /Users/one/.ssh/mac.pem -r html ec2-user@52.197.177.236:/efs-one/html'
                sh "scp -i /Users/one/.ssh/mac.pem -r ${INPUT_PATH} ec2-user@${PUT_SERVER}:${PUT_PATH}"
            }
        }
    }
}