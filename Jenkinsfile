pipeline {
    agent any

    stages {
        stage('one') {
            steps {
                echo '${git_url}'
                echo '${branch}'
                sh 'scp -i /Users/one/.ssh/mac.pem -r html ec2-user@52.197.177.236:/efs-one/html'
            }
        }
    }
}