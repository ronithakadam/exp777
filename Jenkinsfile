
pipeline {
    agent any

    environment {
        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python315\\python.exe"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Checking Python application..."

                bat '"%PYTHON%" --version'

                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('Test') {
            steps {
                echo "Testing Flask application..."

                bat '"%PYTHON%" -m pip show flask'
            }
        }

        stage('Run Application') {
            steps {
                echo "Starting Flask application..."

                bat '"%PYTHON%" -c "import app; print(\'Flask application imported successfully\')"'
            }
        }
    }

    post {
        success {
            echo "CI Pipeline executed successfully!"
        }

        failure {
            echo "CI Pipeline failed. Check console output."
        }
    }
}
