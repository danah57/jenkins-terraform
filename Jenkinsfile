pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'prod', 'spec'],
            description: 'Select Terraform Workspace'
        )
    }

    environment {
        AWS_CREDS = credentials('aws-credentials')
        AWS_ACCESS_KEY_ID = "${AWS_CREDS_USR}"
        AWS_SECRET_ACCESS_KEY = "${AWS_CREDS_PSW}"
        AWS_DEFAULT_REGION = 'eu-north-1'
        TF_INPUT = 'false'
    }

    stages {

        stage('Terraform Init') {
            steps {
                sh 'terraform init'
            }
        }

        stage('Select Workspace') {
            steps {
                sh 'terraform workspace select -or-create "$ENVIRONMENT"'
                sh 'terraform workspace show'
                echo "Selected Workspace: ${params.ENVIRONMENT}"
            }
        }

        stage('Terraform Validate') {
            steps {
                sh 'terraform validate'
            }
        }

        stage('Terraform Plan') {
            steps {
                sh 'terraform plan -var-file="$ENVIRONMENT.tfvars" -out=tfplan'
            }
        }

        stage('Manual Approval') {
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input message: "Do you want to apply changes to ${params.ENVIRONMENT}?",
                          ok: 'Approve'
                }
            }
        }

        stage('Terraform Apply') {
            steps {
                sh 'terraform apply tfplan'
            }
        }
    }

    post {
        always {
            sh 'rm -f tfplan'
        }

        success {
            echo "Deployment to ${params.ENVIRONMENT} completed successfully!"
        }

        failure {
            echo 'Pipeline failed!'
        }

        aborted {
            echo 'Deployment cancelled!'
        }
    }
}
