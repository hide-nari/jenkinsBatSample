pipeline {
    agent any

    environment{
        TARGET_BRANCH = "${env.GIT_BRANCH}"

        USER_NAME = 'ec2-user'
        INPUT_PATH = 'html'
        PUT_SERVER = '52.197.177.236'
        PUT_PATH = '/efs-one/html'
    }

    parameters {
        string(
            name: 'git_url',
            defaultValue: 'https://github.com/hide-nari/jenkinsBatSample.git',
            description: 'git url',
            trim: true
            )
        string(
            name: 'branch',
            defaultValue: 'main',
            description: 'git branch',
            trim: true
        )
    }

    stages {
        stage('scp file transfer') {
            steps {
                echo "${env.BRANCH_NAME}"
                echo "${git_url}"
                echo "${branch}"
                sh "scp -i /Users/one/.ssh/mac.pem -r ${INPUT_PATH} ${USER_NAME}@${PUT_SERVER}:${PUT_PATH}"
            }
        }
    }
}