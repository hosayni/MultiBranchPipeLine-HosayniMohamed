pipeline {
    agent {
        docker {
            image 'my-maven-git:latest'
            args '-v /root/.m2:/root/.m2'
        }
    }
    stages {
        stage('Build & Test') {
            steps {
                echo "Building branch: ${env.BRANCH_NAME}"
                dir('maven') {
                    sh 'mvn clean test package'
                }
            }
        }
        stage('Run') {
            steps {
                echo "Running application from branch: ${env.BRANCH_NAME}"
                dir('maven') {
                    sh 'java -jar target/maven-1.1.1-SNAPSHOT.jar'
                }
            }
        }
    }
}
