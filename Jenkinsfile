// Jenkinsfile - Simple Deploy to Docker Host (Cách 1: All-in-One)
// Builds production images and runs them on the host Docker daemon.
pipeline {
    // Run on the Jenkins controller itself, requires docker-cli installed via Dockerfile
    agent any 

    environment {
        // --- Application & Image Naming ---
        APP_NAME            = 'corejs' // Base name for images and containers
        FRONTEND_IMAGE      = "vinhthai/${APP_NAME}-frontend:latest" // Image name for frontend
        BACKEND_IMAGE       = "vinhthai/${APP_NAME}-backend:latest"  // Image name for backend
        FRONTEND_CONTAINER  = "${APP_NAME}-frontend-app" // Fixed container name for frontend
        BACKEND_CONTAINER   = "${APP_NAME}-backend-app"  // Fixed container name for backend

        // --- Host Port Configuration ---
        // Define ports on the Docker HOST machine where the containers will be accessible.
        // Make sure these ports (e.g., 8081, 5001) are free on your host.
        FRONTEND_HOST_PORT = 8081 // Access Frontend via http://:8081
        BACKEND_HOST_PORT  = 5001 // Access Backend via http://:5001
        
        // --- Docker Network ---
        // Specify the Docker network the containers should connect to (must exist)
    }

    stages {
        // --- Stage 1: Get latest code ---
        stage('1. Checkout Code') {
            steps {
                checkout scm 
                echo "SUCCESS: Code checked out from GitLab."
            }
        }
        
        // --- Stage 2: Build Production Docker Images ---
        stage('2. Build Docker Images') {
            parallel {
                stage('Build Frontend') {
                    steps {
                        dir('frontend') { // Assumes Dockerfile is here
                            echo "INFO: Building Frontend production image: ${env.FRONTEND_IMAGE}"
                            sh "docker build -t ${env.FRONTEND_IMAGE} ." 
                        }
                        echo "SUCCESS: Frontend image built."
                    }
                }
                stage('Build Backend') {
                    steps {
                        dir('CoreAPI') { // Assumes Dockerfile is here
                            echo "INFO: Building Backend image: ${env.BACKEND_IMAGE}"
                            sh "docker build -t ${env.BACKEND_IMAGE} ."
                        }
                         echo "SUCCESS: Backend image built."
                    }
                }
            } // End parallel build
        } // End Stage 2
        
        // --- Stage 3: Manual Approval Gate ---
        stage('3. CTO Approval') {
            steps {
                timeout(time: 1, unit: 'HOURS') { 
                    input message: 'ACTION REQUIRED: Approve deployment to Production (Docker Host)?',
                          ok: 'Proceed to Deploy',
                          submitter: 'cto' // Only user 'cto' can approve
                }
            }
        } // End Stage 3
        
        // --- Stage 4: Deploy Containers to Docker Host ---
        stage('4. Deploy to Production (Docker Host)') {
            steps {
                echo "INFO: Approval received. Deploying containers to Docker Host..."
                
                echo "INFO: Stopping and removing old containers (if they exist)..."
                sh "docker stop ${env.FRONTEND_CONTAINER} || true"
                sh "docker rm ${env.FRONTEND_CONTAINER} || true"
                sh "docker stop ${env.BACKEND_CONTAINER} || true"
                sh "docker rm ${env.BACKEND_CONTAINER} || true"

                echo "INFO: Starting new Backend container..."
                // Assumes backend listens on port 80 internally
                sh "docker run -d --name ${env.BACKEND_CONTAINER} -p ${env.BACKEND_HOST_PORT}:80  --hostname ${env.BACKEND_CONTAINER} --restart always ${env.BACKEND_IMAGE}"
                echo "SUCCESS: Backend container started."

                 echo "INFO: Starting new Frontend container..."
                // Assumes frontend (Nginx) listens on port 80 internally
                sh "docker run -d --name ${env.FRONTEND_CONTAINER} -p ${env.FRONTEND_HOST_PORT}:80  --hostname ${env.FRONTEND_CONTAINER} --restart always ${env.FRONTEND_IMAGE}"
                echo "SUCCESS: Frontend container started."
                
                echo "----------------------------------------------------"
                echo "✅ DEPLOYMENT COMPLETE!"
                echo "   Access Frontend at: http://:${env.FRONTEND_HOST_PORT}"
                echo "   Access Backend API at: http://:${env.BACKEND_HOST_PORT}"
                echo "----------------------------------------------------"
                echo "(Replace  with your host's actual IP, e.g., 9.9.9.x)"
            }
        } // End Stage 4
        
    } // End of stages

    // --- Post-build Actions ---
    post { 
        always { 
            echo 'INFO: Pipeline finished execution.'
        }
        success { 
            echo '✅ SUCCESS: Pipeline completed successfully!'
        }
        failure { 
            echo '❌ FAILED: Pipeline failed!'
        }
    } // End of post
    
} // End of pipeline;;;
