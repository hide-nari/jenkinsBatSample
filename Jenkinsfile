pipeline {
    agent any

    environment{
        USER_NAME = 'ec2-user'
        INPUT_PATH = 'html'
        PUT_SERVER = '52.197.177.236'
        PUT_PATH = '/efs-one/html'
    }

    stages {
        stage('scp file transfer') {
            steps {
                echo "${git_url}"
                echo "${branch}"
                sh "scp -i /Users/one/.ssh/mac.pem -r ${INPUT_PATH} ${USER_NAME}@${PUT_SERVER}:${PUT_PATH}"
            }
        }
    }
}