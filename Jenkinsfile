pipeline {
    agent any
    environment {
        PATH = "/opt/maven/bin:$PATH"
    }

    stages {
        stage("build") {
            steps {
                sh 'mvn clean package -Dmaven.compiler.source=1.8 -Dmaven.compiler.target=1.8'
            }
        }

        stage('SonarQube analysis') {
            environment {
                scannerHome = tool 'kd-sonar-scanner'
            }
            steps {
                withSonarQubeEnv('saidemy-sonarqube-server') {
                    sh """
                        ${scannerHome}/bin/sonar-scanner \
                          -Dsonar.organization=kd01 \
                          -Dsonar.projectKey=kd01_maven-jar-sample \
                          -Dsonar.sources=src/main/java \
                          -Dsonar.java.binaries=target/classes
                    """
                }
            }
        }
    }
}
i
