pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo "Checking out project..."
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building project college..."
                sh '''
                    mkdir -p build
                    cp -v index.html build/
                '''
            }
        }

        stage('Run') {
            steps {
                echo "Running file..."
                sh 'ls -l build'
            }
        }

        stage('Test') {
            steps {
                echo "Running basic tests..."
                sh '''
                    if [ -f build/index.html ]; then
                        echo "Test Passed: index.html exists."
                    else
                        echo "Test Failed: index.html not found!"
                        exit 1
                    fi
                '''
            }
        }

        stage('Artifacts') {
            steps {
                echo "Creating and archiving artifacts..."
                sh """
                    echo "Build Number: ${env.BUILD_NUMBER}" > build-info.txt
                    echo "Job Name: ${env.JOB_NAME}" >> build-info.txt
                    echo "Build Time: \$(date)" >> build-info.txt
                """
                archiveArtifacts artifacts: 'build-info.txt, build/index.html'
            }
        }
    }

    post {
        always {
            echo "Pipeline completed (success or fail)."
        }
    }
}

