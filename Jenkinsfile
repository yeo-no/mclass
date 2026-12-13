// 단계별로 작성하여 log 확인하면서 실습
pipeline {
    agent any // (실행 서버의) 어떤 에이전트에서든 실행 가능

    tools {
        maven 'maven 3.9.12' // Jenkins Tools에 등록한 '이름'과 정확히 일치해야 함
    }
    
    environment {}

    stages{
        stage('Git Checkout') {
            steps {
                // Jenkins가 연결된 Git 저장소에서 최신 코드 Check out
                checkout scm            
            }
        }
    }
}