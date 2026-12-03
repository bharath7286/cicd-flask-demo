pipeline {
    agent any

    stages {
        stage('Inspect Workspace') {
            steps {
                echo "Running build #${BUILD_NUMBER} from GitHub SCM"
                sh 'ls -la'
            }
        }
        stage('Syntax & App Check') {
            steps {
                echo 'Checking Python files and Dockerfile...'
                sh 'test -f app.py && test -f Dockerfile && test -f requirements.txt'
                sh 'cat app.py'
            }
        }
        stage('Package Build Info') {
            steps {
                sh 'echo "Build #${BUILD_NUMBER} verified at $(date)" > build-info.txt'
                sh 'cat build-info.txt'
            }
        }
    }

    post {
        success {
            echo "SCM Pipeline #${BUILD_NUMBER} completed cleanly!"
        }
    }
}
