
pipeline {
    agent any

    environment {
        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python315\\python.exe"

        DOCKER = "C:\\Program Files\\Docker\\Docker\\resources\\bin\\docker.exe"

        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo "Downloading source code from GitHub..."
                checkout scm
            }
        }

        stage('2. Build Application') {
            steps {
                echo "Checking Python version..."

                bat '"%PYTHON%" --version'

                echo "Installing Flask..."

                bat '"%PYTHON%" -m pip install flask'

                echo "Checking Python syntax..."

                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('3. Test Application') {
            steps {
                echo "Testing Flask installation..."

                bat '"%PYTHON%" -m pip show flask'

                bat '"%PYTHON%" -c "import flask; print(\'Flask installed successfully\')"'

                echo "Testing application import..."

                bat '"%PYTHON%" -c "import app; print(\'Application imported successfully\')"'
            }
        }

        stage('4. Build Docker Image') {
            steps {
                echo "Building Docker image..."

                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('5. Push Docker Image') {
            steps {
                echo "Pushing versioned Docker image..."

                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'

                echo "Pushing latest Docker image..."

                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }
    }

    post {
        success {
            echo "=================================="
            echo "CI/CD PIPELINE EXECUTED SUCCESSFULLY!"
            echo "Docker Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            echo "=================================="
        }

        failure {
            echo "CI/CD PIPELINE FAILED!"
            echo "Please check the Console Output."
        }
    }
}
