pipeline {
    agent any

    environment{
        INPUT_PATH = 'html'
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
        string(
            name: 'environment',
            defaultValue: 'qa',
            description: 'environment',
        )
    }

    stages {
        stage('init parameters') {
            steps {
                script{
                    switch(env.environment){
                        case "dev":
                            def config = load 'env/dev.groovy'
                            break
                        case "qa":
                            def config = load 'env/qa.groovy'
                            break
                        case "prod":
                            def config = load 'env/prod.groovy'
                            break
                    }
                    echo "サーバー: ${env.TARGET_SERVER}"
                    env.USER_NAME = "ec2-user"
                    env.PUT_SERVER = "54.249.218.54"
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