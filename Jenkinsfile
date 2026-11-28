pipeline {
    agent {
        label 'slave1'
    }
    environment {
        JAVA_HOME       = "/usr/lib/jvm/java-17-openjdk-amd64"
        PATH            = "${JAVA_HOME}/bin:${env.PATH}"
        DOCKERHUB_CREDS = credentials('docker-hub-cred')
    }
    stages {
        stage('Check Environment') {
            steps {
                sh 'echo "JAVA_HOME is: $JAVA_HOME"'
                sh 'echo "PATH is: $PATH"'
            }
        }
        stage('SCM checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/malvihuzefa8/k8s-tomcat-project.git'
            }
        }
        stage('Application Build') {
            steps {
                echo 'Perform Application Build'
                sh 'mvn clean package'
            }
        }
        stage('Build and Push Docker Image') {
            steps {
                sh '''
                    echo "$DOCKERHUB_CREDS_PSW" | docker login -u "$DOCKERHUB_CREDS_USR" --password-stdin
                    docker build -t huzefa2612/k8s-project-repo:webapp .
                    docker push huzefa2612/k8s-project-repo:webapp
                '''
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                sshPublisher(publishers: [
                    sshPublisherDesc(
                        configName: 'Kubernates_master',
                        transfers: [
                            sshTransfer(
                                cleanRemote: false,
                                excludes: '',
                                execCommand: 'kubectl apply -f kubedeploy.yaml && kubectl rollout restart deployment/webapp-deployment',
                                execTimeout: 120000,
                                flatten: false,
                                makeEmptyDirs: false,
                                noDefaultExcludes: false,
                                patternSeparator: '[, ]+',
                                remoteDirectory: '.',
                                remoteDirectorySDF: false,
                                removePrefix: '',
                                sourceFiles: 'kubedeploy.yaml'
                            )
                        ],
                        usePromotionTimestamp: false,
                        useWorkspaceInPromotion: false,
                        verbose: true
                    )
                ])
            }
        }
    }
    post {
        always {
            sh 'docker logout || true'
        }
    }
}
