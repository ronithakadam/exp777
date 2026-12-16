
pipeline {
    agent any

    environment {
        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python315\\python.exe"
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
                echo "Checking Flask installation..."

                bat '"%PYTHON%" -m pip show flask'

                echo "Testing Flask import..."

                bat '"%PYTHON%" -c "import flask; print(\'Flask installed successfully\')"'

                echo "Testing application..."

                bat '"%PYTHON%" -c "import app; print(\'Application imported successfully\')"'
            }
        }

        stage('4. Run Application') {
            steps {
                echo "Starting Flask application..."

                bat '"%PYTHON%" -c "from app import app; print(\'Flask application is ready\')"'
            }
        }
    }

    post {
        success {
            echo "=================================="
            echo "JENKINS PIPELINE SUCCESSFUL!"
            echo "Python application built and tested."
            echo "=================================="
        }

        failure {
            echo "JENKINS PIPELINE FAILED!"
            echo "Check Console Output."
        }
    }
}
