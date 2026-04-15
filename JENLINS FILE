pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building the project...'
                // Example: mvn clean package
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Example: mvn test
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                // Example: deploy script or docker run
            }
        }
    }
    triggers {
        githubPush()  // Automatically runs when you push to master
    }
}
