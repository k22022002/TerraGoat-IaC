pipeline {
    agent any

    environment {
        // Cấu hình thông tin Black Duck Server (dựa theo IP bạn dùng ở bài trước)
        BLACKDUCK_URL = "https://192.168.12.204" 
        PROJECT_NAME  = "TerraGoat-IaC-Demo"
    }

    stages {
        stage('1. Checkout TerraGoat') {
            steps {
                echo "[Checkout] Pulling TerraGoat repository from your GitHub..."
                
                // Trỏ đúng về repo cá nhân của bạn và nhánh 'main'
                git branch: 'main', url: 'https://github.com/k22022002/TerraGoat-IaC.git'
            }
        }

        stage('2. Black Duck IaC Scan') {
            steps {
                echo "[IaC Scan] Running Black Duck Detect for Infrastructure as Code..."
                
                // Lấy API Token từ Jenkins Credentials (nhớ đảm bảo ID là 'blackduck-api-token')
                withCredentials([string(credentialsId: 'blackduck-api-token', variable: 'BLACKDUCK_API_TOKEN')]) {
                    sh """
                        # Tải công cụ Synopsys Detect mới nhất (bản 10)
                        curl -k -SL -O https://detect.blackduck.com/detect10.sh
                        chmod +x detect10.sh
                        
                        # Chạy lệnh quét tập trung vào IaC
                        ./detect10.sh \\
                            --blackduck.url="${BLACKDUCK_URL}" \\
                            --blackduck.api.token="\$BLACKDUCK_API_TOKEN" \\
                            --blackduck.trust.cert=true \\
                            --detect.project.name="${PROJECT_NAME}" \\
                            --detect.project.version.name="v\${BUILD_NUMBER}" \\
                            --detect.source.path="./" \\
                            --detect.tools=IAC_SCAN
                    """
                }
            }
        }
    }

    post {
        always {
            echo "[Cleanup] Cleaning up workspace to save disk space..."
            cleanWs()
        }
        success {
            echo "✅ IaC Pipeline completed successfully. Check Black Duck UI for the report!"
        }
        failure {
            echo "❌ Pipeline failed. Please check the Jenkins logs."
        }
    }
}
