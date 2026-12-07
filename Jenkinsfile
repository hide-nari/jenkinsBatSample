pipeline {
    agent any

    environment{
        INPUT_PATH = 'html'
        PUT_PATH = '/efs-one/'
    }

    parameters {
        string(
            name: 'BLD_GIT_URL',
            defaultValue: 'https://github.com/hide-nari/jenkinsBatSample.git',
            description: 'リポジトリURL',
            trim: true
        )
        string(
            name: 'BLD_BRANCH',
            defaultValue: 'develop',
            description: 'ビルドするブランチ',
            trim: true
        )
        string(
            name: 'DEPLOY_ROOT',
            defaultValue: 'prod',
            description: 'deploy root directory',
        )
    }

    stages {
        stage('init parameters get') {
            steps {
                script{
                    load ".env/${env.DEPLOY_ROOT}.groovy"
                }
            }
        }
        stage('scp file transfer') {
            steps {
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