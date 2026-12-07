pipeline {
    agent any

    environment{
//         USER_NAME = 'ec2-user'
        INPUT_PATH = 'html'
//         PUT_SERVER = '54.249.218.54'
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
            name: 'target_branch',
            defaultValue: 'develop',
            description: 'git branch',
            trim: true
        )
    }

    stages {
        stage('init parameters') {
            steps {
                script{
                    env.USER_NAME = "ec2-user"
                    env.PUT_SERVER = "54.249.218.54"
                }
            }
        }
        stage('scp file transfer') {
            steps {
//                 echo "target url:${git_url}"
//                 echo "target branch:${target_branch}"
//                 sh "scp -i /Users/one/.ssh/mac.pem -r ${INPUT_PATH} ${USER_NAME}@${PUT_SERVER}:${PUT_PATH}"
                sh '''
                    sftp -b - -i /Users/one/.ssh/mac.pem ${USER_NAME}@${PUT_SERVER} << EOF
                    put -r ${INPUT_PATH} ${PUT_PATH}
                    quit
                    EOF
                '''
            }
        }
    }
}