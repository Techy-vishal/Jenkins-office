pipeline {
    agent any 

    stages {

        stage('build') {
            steps {
                echo "building stage running"
            }

        }
        stage('test') {
            steps {
                echo "testing done"
            }
        }
    }
}
post {
    success {
        echo "pipeline successfully created"
    }
    failure {
        echo "pipeline failed"
    }
}