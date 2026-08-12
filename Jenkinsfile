pipeline {
    agent any
    
    // 定义全局变量
    environment {
        // 如果你的网络需要代理，取消注释并配置
        // HTTP_PROXY = 'http://proxy.yourcompany.com:8080'
        // HTTPS_PROXY = 'http://proxy.yourcompany.com:8080'
        // NO_PROXY = 'localhost,127.0.0.1'
    }

    stages {
        // ========== 1. 代码拉取阶段 ==========
        stage('Checkout') {
            steps {
                echo '==========================================='
                echo '开始拉取代码...'
                echo '==========================================='
                
                // 方式一：使用 HTTPS + Token（推荐 Windows 环境）
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],  // 如果是 master 分支，改为 '*/master'
                    userRemoteConfigs: [[
                        url: 'https://github.com/jtliu-929/test.git',
                        // 需要在 Jenkins 中创建 Secret text 类型的凭证，ID 为 'github-token'
                        credentialsId: 'github-token'
                    ]],
                    // 可选：拉取深度，加快拉取速度
                    extensions: [[
                        $class: 'CloneOption',
                        depth: 1,
                        noTags: true,
                        reference: '',
                        shallow: true
                    ]]
                ])
                
                echo "代码已拉取到: ${env.WORKSPACE}"
                
                // 显示拉取的文件列表（调试用）
                script {
                    if (isUnix()) {
                        sh 'ls -la'
                    } else {
                        bat 'dir'
                    }
                }
            }
        }
        
        // ========== 2. 环境信息打印阶段 ==========
        stage('Environment Info') {
            steps {
                echo '==========================================='
                echo '环境信息'
                echo '==========================================='
                
                script {
                    echo "工作目录: ${env.WORKSPACE}"
                    echo "Jenkins 主目录: ${env.JENKINS_HOME}"
                    echo "构建编号: ${env.BUILD_NUMBER}"
                    echo "构建标签: ${env.BUILD_TAG}"
                    echo "Git 分支: ${env.BRANCH_NAME}"
                    
                    if (isUnix()) {
                        sh '''
                            echo "=== 操作系统 ==="
                            uname -a
                            echo "=== 当前用户 ==="
                            whoami
                            echo "=== Java 版本 ==="
                            java -version || echo "Java not found"
                            echo "=== Git 版本 ==="
                            git --version || echo "Git not found"
                        '''
                    } else {
                        bat '''
                            echo "=== 操作系统 ==="
                            ver
                            echo "=== 当前用户 ==="
                            whoami
                            echo "=== Java 版本 ==="
                            java -version
                            echo "=== Git 版本 ==="
                            git --version
                        '''
                    }
                }
            }
        }
        
        // ========== 3. 构建阶段（根据你的项目类型选择） ==========
        stage('Build') {
            steps {
                echo '==========================================='
                echo '开始构建...'
                echo '==========================================='
                
                script {
                    // 检查是否有 package.json（Node.js 项目）
                    def hasPackageJson = fileExists('package.json')
                    // 检查是否有 pom.xml（Maven 项目）
                    def hasPomXml = fileExists('pom.xml')
                    // 检查是否有 Dockerfile
                    def hasDockerfile = fileExists('Dockerfile')
                    
                    if (hasPackageJson) {
                        echo '检测到 Node.js 项目，执行 npm 构建...'
                        if (isUnix()) {
                            sh '''
                                npm install
                                npm run build
                            '''
                        } else {
                            bat '''
                                npm install
                                npm run build
                            '''
                        }
                    } else if (hasPomXml) {
                        echo '检测到 Maven 项目，执行 Maven 构建...'
                        if (isUnix()) {
                            sh 'mvn clean compile'
                        } else {
                            bat 'mvn clean compile'
                        }
                    } else {
                        echo '未检测到特定项目类型，执行默认构建步骤...'
                        // 这里可以放你的自定义构建命令
                        if (isUnix()) {
                            sh '''
                                echo "执行自定义构建命令..."
                                # 在这里添加你的构建命令
                            '''
                        } else {
                            bat '''
                                echo "执行自定义构建命令..."
                                REM 在这里添加你的构建命令
                            '''
                        }
                    }
                }
            }
        }
        
        // ========== 4. 测试阶段（可选） ==========
        stage('Test') {
            steps {
                echo '==========================================='
                echo '开始测试...'
                echo '==========================================='
                
                script {
                    // 检查是否有测试脚本
                    def hasTestScript = fileExists('test.sh') || fileExists('test.bat')
                    
                    if (hasTestScript) {
                        echo '执行测试脚本...'
                        if (isUnix()) {
                            sh 'chmod +x test.sh && ./test.sh'
                        } else {
                            bat 'test.bat'
                        }
                    } else {
                        echo '未找到测试脚本，跳过测试阶段'
                    }
                }
            }
        }
        
        // ========== 5. 打包归档（可选） ==========
        stage('Archive Artifacts') {
            steps {
                echo '==========================================='
                echo '归档构建产物...'
                echo '==========================================='
                
                script {
                    // 归档常见的构建产物
                    def artifacts = findFiles(glob: '**/*.jar, **/*.war, **/dist/**/*, **/build/**/*')
                    
                    if (artifacts.size() > 0) {
                        // 归档所有 jar/war/dist/build 文件
                        archiveArtifacts artifacts: '**/*.jar, **/*.war, **/dist/**/*, **/build/**/*', fingerprint: true
                        echo "已归档 ${artifacts.size()} 个文件"
                    } else {
                        echo '未找到可归档的构建产物'
                    }
                }
            }
        }
    }
    
    // ========== 后置操作 ==========
    post {
        // 构建成功后的操作
        success {
            echo '==========================================='
            echo '🎉 构建成功！'
            echo '==========================================='
        }
        
        // 构建失败后的操作
        failure {
            echo '==========================================='
            echo '❌ 构建失败！请检查日志。'
            echo '==========================================='
        }
        
        // 无论成功或失败都会执行
        always {
            echo '==========================================='
            echo '构建结束，清理工作...'
            echo '==========================================='
            
            // 清理工作空间（可选，取消注释即启用）
            // cleanWs()
        }
    }
}