# 개요
> 무중단 배포 환경을 구축한다.

# 환경
> - 스프링부트 웹서버
>     - OS : kali linux (home)
>     - device : lg gram(2014)
>     - cpu : intel pentium 3558u
>     - ram : DDR3L 8 GB * 1
>     - storage : M.2 SSD 128 GB
> - CI/CD tool : jenkins
> - 배포 전략 : Canary 배

# Kali Linux
> 구형 펜티엄 노트북을 사용했기 때문인지 Kali linux 설치부터 패키지 설치 과정이 매끄럽지 못하다.<br>
> `$ apt install (package)`<br>
> 명령어 실행시 대부분의 패키지가 정상적으로 설치되지 않았기 때문에 다음의 명령어로 설치를 완료하여야 했다.<br>
> `$ apt install --fix-missing (package)`<br>
> 

# Jenkins
## 설치
> `$ sudo apt update`<br>
> `$ sudo install openjdk-17-jdk git nginx`<br>
> `$ wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -`<br>
> `$ sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'`<br>
> `$ sudo apt update`<br>
> `$ sudo apt install jenkins`<br>
> `$ sudo systemctl enable jenkins`<br>
> `$ sudo systemctl start jenkins`<br><br>
## 포트설정
> 여기서 jenkins는 8080포트로 실행되었기 때문에 8080포트를 포트포워딩 하여 외부에서 접속 가능하도록 설정한다.<br>
> `$ sudo firewall-cmd --zone=public --list-ports` <span style='color:#dddddd;'>- _현재 접근 가능한 포트 확인_<br>
> `22/tcp` <span style='color:#dddddd;'>- _ssh 연결을 위해 22번 포트를 사용중이기 때문에 22/tcp 가 표시된다._<br><br>
>
> `$ sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp` <span style='color:#dddddd;'>- _jenkins 접속에 사용할 포트 open_</span><br>
> `$ sudo firewall-cmd --zone=public --list-ports`<br>
> `22/tcp` <span style='color:#dddddd;'>- _변경사항을 적용하려면 firewalld를 재시작 해야한다._<br><br>
>
> `$ systemctl restart firewalld`<br>
> `$ sudo firewall-cmd --zone=public --list-ports`<br>
> `22/tcp 8080/tcp` <span style='color:#dddddd;'>- _jenkins 포트 허용을 확인_<br><br>
## 파이프라인 구축
> 1. 플러그인 설치
>     - **Publish Over SSH** 
>     - **Maven Integration** <span style='color:#dddddd;'>_- 파이프라인 구축시 maven 빌드를 위해 설치_</span>
>     - dashboard > manage jenkins > plugins > available plugins > 'Publish Over SSH' 설치
>     - Jenkins 재시작
> 2. Publish Over SSH 플러그인 설정
>     - dashboard > manage jenkins > System
>     - 하단 Publish Over SSH > SSH Servers > Add
>         - Name : 구분 가능한 이름
>         - Hostname : 서버 IP
>         - Username : SSH 접속 user id
>         - Remote Directory : 접속 후 기본 디렉토리
>         - Advanced > Use password authentication, or use a different key : SSH 접속 password
>         - Test Configuration 을 클릭하여 연결 확인 후 저장
> 3. Jenkins Build 설정
>     - dashboard > manage jenkins > Tools
>     - Maven installations
>         - Name : 구분 가능한 이름
>         - Version : Maven 버전 선택
> 4. Github webhook 설정
>     - github > repository > setting > webhook
> 5. 파이프라인 구축
>     - New Item
>     - Freestyle project
>     - Configure > Source Code Management
>     - Git
>         - General > GitHub project > Project url : Github 리포지토리 주소
>         - Triggers > GitHub hook trigger for GITScm polling
>         - Pipeline > Script :
> ```
> pipeline {
>     agent any
> 
>     environment {
>         GIT_REPO = 'git@github.com:youruser/yourrepo.git'
>         DEPLOY_SERVER = 'user@your.server.ip'
>         IMAGE_NAME = 'youruser/springboot-app'
>         SHARED_VOLUME_PATH = '/data/shared'
>         APP_NAME = 'springboot-app'
>         CANARY_PORT = '8081'
>         PROD_PORT = '8080'
>     }
> 
>     triggers {
>         githubPush()
>     }
> 
>     stages {
>         stage('Checkout') {
>             steps {
>                 git branch: 'main', url: "${env.GIT_REPO}"
>             }
>         }
> 
>         stage('Build') {
>             steps {
>                 sh 'mvn clean package -DskipTests'
>             }
>         }
> 
>         stage('Build & Push Docker Image') {
>             steps {
>                 script {
>                     def version = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
>                     env.BUILD_TAG = version
>                 }
>                 sh """
>                 docker build -t ${IMAGE_NAME}:${BUILD_TAG} .
>                 docker tag ${IMAGE_NAME}:${BUILD_TAG} ${IMAGE_NAME}:canary
>                 docker push ${IMAGE_NAME}:canary
>                 """
>             }
>         }
> 
>         stage('Deploy Canary') {
>             steps {
>                 sshagent(['deploy-key']) {
>                     sh """
>                     ssh ${DEPLOY_SERVER} << EOF
>                         docker stop ${APP_NAME}-canary || true
>                         docker rm ${APP_NAME}-canary || true
>                         docker pull ${IMAGE_NAME}:canary
>                         docker run -d \\
>                             --name ${APP_NAME}-canary \\
>                             -p ${CANARY_PORT}:8080 \\
>                             -v ${SHARED_VOLUME_PATH}:${SHARED_VOLUME_PATH} \\
>                             -e SHARED_PATH=${SHARED_VOLUME_PATH} \\
>                             ${IMAGE_NAME}:canary
>                     EOF
>                     """
>                 }
>             }
>         }
> 
>         stage('Health Check') {
>             steps {
>                 sshagent(['deploy-key']) {
>                     sh """
>                     ssh ${DEPLOY_SERVER} << EOF
>                         sleep 10
>                         curl -f http://localhost:${CANARY_PORT}/actuator/health || exit 1
>                     EOF
>                     """
>                 }
>             }
>         }
> 
>         stage('Manual Approval & Switch to Prod') {
>             steps {
>                 input message: "Canary passed. Switch traffic to production?"
>                 sshagent(['deploy-key']) {
>                     sh """
>                     ssh ${DEPLOY_SERVER} << EOF
>                         docker stop ${APP_NAME}-prod || true
>                         docker rm ${APP_NAME}-prod || true
>                         docker tag ${IMAGE_NAME}:canary ${IMAGE_NAME}:latest
>                         docker run -d \\
>                             --name ${APP_NAME}-prod \\
>                             -p ${PROD_PORT}:8080 \\
>                             -v ${SHARED_VOLUME_PATH}:${SHARED_VOLUME_PATH} \\
>                             -e SHARED_PATH=${SHARED_VOLUME_PATH} \\
>                             ${IMAGE_NAME}:latest
>                     EOF
>                     """
>                 }
>             }
>         }
>     }
> 
>     post {
>         success {
>             echo '✅ Deployment completed successfully.'
>         }
>         failure {
>             echo '❌ Deployment failed.'
>         }
>     }
> }
> ```








>         - Repository URL : 저장소 URL
>         - Credentials > add : 인증정보 추가
>             - Username : Github id
>             - Password : Github token
>             - ID : 구분 가능한 이름
>             - add
>         - Credentials > 작성한 인증 정보 추가
>         - Branches to build : 배포에 사용할 브랜치명 기입
>     - Triggers
>         - Github hook trigger for GITScm polling <span style="color:#dddddd;">_- 해당 브랜치로 push될 경우 빌드 진행_</span>
>     - Build Steps <span style="color:#dddddd;">_- 각 Build 단계에서 실행할 Maven 명령어 작성_</span>
>         - 
>         - 
>         - 
>         - 
>         - 