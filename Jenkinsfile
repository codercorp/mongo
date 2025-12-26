pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        K8S_NAMESPACE = "automotive"
        APP_NAME      = "mongo"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/codercorp/mongo.git'
            }
        }

        stage('Deploy MongoDB to Kubernetes') {
            steps {
                sh """
                    kubectl apply -f mongo.yaml
                """
            }
        }

        stage('Verify MongoDB Deployment') {
            steps {
                sh """
                    echo "Checking MongoDB pod status..."
                    kubectl rollout status deployment/${APP_NAME} -n ${K8S_NAMESPACE}

                    echo "Listing MongoDB pods..."
                    kubectl get pods -n ${K8S_NAMESPACE} -l app=${APP_NAME}

                    echo "Listing MongoDB service..."
                    kubectl get svc -n ${K8S_NAMESPACE} ${APP_NAME}
                """
            }
        }
    }

    post {

        success {
            emailext(
                subject: "✅ SUCCESS: MongoDB deployed to Kubernetes",
                mimeType: 'text/html',
                body: """
                    <h2 style="color:green;">MongoDB Deployment Successful 🎉</h2>
                    <p><b>Namespace:</b> automotive</p>
                    <p><b>Service:</b> mongo</p>
                    <p><b>NodePort:</b> 30017</p>
                    <p>
                        <b>Jenkins Job:</b>
                        <a href="${BUILD_URL}">${BUILD_URL}</a>
                    </p>
                """,
                to: "erdigvijaypatil01@gmail.com"
            )
        }

        failure {
            emailext(
                subject: "❌ FAILURE: MongoDB deployment failed",
                mimeType: 'text/html',
                body: """
                    <h2 style="color:red;">MongoDB Deployment Failed ❌</h2>
                    <p><b>Namespace:</b> automotive</p>
                    <p>
                        <b>Check Jenkins logs:</b>
                        <a href="${BUILD_URL}">${BUILD_URL}</a>
                    </p>
                """,
                to: "erdigvijaypatil01@gmail.com"
            )
        }
    }
}
