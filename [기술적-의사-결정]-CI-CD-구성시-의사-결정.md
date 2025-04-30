## 📄**요약 (Summary)**

프로젝트의 자동화된 통합 및 배포를 위해 CI/CD 기술을 도입합니다. 

내용은  **CI/CD 자동화 with GitHub Actions, 빌드 아티팩트 관리 with Amazon S3,  배포 with Amazon CodeDeploy and EC2, Amazion RDS and ElastiCache를 사용한 데이터베이스 구성, 로컬 개발 환경 with Docker Compose**입니다.

이를 통해 개발 생산성을 높이고 안정적인 배포를 보장합니다.

### 🏁**CI/CD 주요 내용**

1. **CI/CD 자동화 with GitHub Actions**
GitHub Actions를 활용해 Git 저장소의 CI/CD 파이프라인을 자동화합니다. 코드 푸시 및 풀 리퀘스트 시 테스트, 빌드, 검증 과정을 실행하여 코드 품질을 유지합니다.
2. **빌드 아티팩트 관리 with Amazon S3**
빌드된 JAR 파일을 Amazon S3에 업로드하여 안전하고 중앙화된 아티팩트 저장소를 운영합니다. 이를 통해 배포 과정에서 일관된 빌드 버전을 사용할 수 있습니다.
- 조금 큰 회사에서는 사내 nexus에 jar 업로드 (hash 값을 포함시켜서)
3. **배포 with Amazon EC2 and CodeDeploy**
S3에 저장된 JAR 파일을 Amazon EC2 인스턴스에 배포하여 애플리케이션을 실행합니다. EC2 환경은 확장성과 안정성을 고려해 최적화합니다.
4. **데이터베이스**
• **Amazon RDS**: 안정적인 데이터베이스 운영을 위해 RDS를 사용해 데이터베이스를 관리합니다. 
• **Amazon ElastiCache (Redis)**: Redis를 ElastiCache로 관리합니다. 이를 통해 애플리케이션 성능을 최적화합니다.
5. **로컬 개발 환경 with Docker Compose**
Docker Compose를 사용해 애플리케이션을 컨테이너화하여 개발자들이 로컬 환경에서 손쉽게 실행하고 테스트할 수 있도록 지원합니다. 이를 통해 개발과 프로덕션 환경 간 일관성을 유지합니다.

## ⛱️ **배경 (Background)**

### 해당 프로젝트는 현재 개발 및 배포 프로세스가 자동화 되어 있지 않습니다. 따라서 휴먼 에러와 같은 문제점으로 인하여 다음과 같은 문제가 발생 할 수 있습니다.

- 배포 지연: 빌드 및 배포 작업이 수동으로 이루어져, 배포 속도가 느려지고 휴먼 에러의 가능성이 높습니다.
- 환경 차이로 인한 오류: 개발자의 로컬 환경과 운영 환경 간의 차이로 인해, 로컬에서는 정상 작동하던 기능이 실제 서비스 환경에서는 오류를 발생시킬 수 있습니다.
- 품질 관리 어려움: 코드 변경 시마다 테스트와 검증을 수동으로 수행해야 하므로, 안정적인 코드 품질을 지속적으로 유지하기 어렵습니다.

## 🏁**목표 (Goals)**

따라서 개발 및 배포 프로세스를 자동화하고 안정적인 서비스 운영을 보장하기 위해 CI/CD 파이프라인과 클라우드 기반 인프라를 도입하기로 하였습니다. 

**GitHub Actions, Amazon S3, EC2, RDS, ElastiCache(Redis) 및 Docker**를 활용한 통합된 워크플로우를 구축함으로써, 효율성 및 신뢰성을 높이는 기대효과를 가져 오는 것이 목표입니다.

## ⛔**목표가 아닌 것 (Non-Goals)**

현재 애플리케이션은 단일 서버에 배포하는 것을 목적으로 하기 때문에, **Scale-Out**에 관한 사항은 고려하지 않습니다.

또한, 단일 서버 배포가 목적이기 때문에, 중단 배포로 개발하고, 무중단 배포와 관련하여 작업은 하지 않습니다. 추후에 무중단 배포로 개선할 수 있습니다.

## 🗓️계획 (Plan)

CI/CD 파이프라인 및 배포 프로세스를 구현하기 위한 계획을 상세히 설명합니다.

프로젝트는 Github Actions를 활용한 CI/CD 자동화, Amazon S3를 사용한 빌드 파일 관리, AmazonCodeDeploy와 EC2를 사용한 빌드 관리 및 배포, Amazon RDS와 ElastiCache를 활용한 데이터베이스 관리, 그리고 Docker-Compose를 이용한 로컬 개발 환경 구성을 포함합니다.

각 구성 요소의 구현 게획, 시스템 간 상호작용, 이해를 돕기 위한 다이어그램을 작성합니다.

## 1. ✈️CI/CD 파이프라인 (Github Actions)

### 접근 방식

Github Actions를 사용해 Push 및 Pull Request 시 조건에 따라 테스트, 빌드, 아티팩트 업로드를 실행합니다.

브랜치는 크게 main, dev, work 브랜치로 구성됩니다.

main : 최종적으로 배포가 되는 브랜치

dev : 개발중인 feature들을 merge 하는 브랜치

work : 개별적으로 개발하는 feature들을 가지고 있는 브랜치

Workflow는 다음 단계로 구성 됩니다.

1. 각 work 브랜치에서 작업 및 Push
2. work → dev 브랜치로 Pull Request (github actions workflow 실행)
3. dev 브랜치에서 PR Merge
4. dev → main 브랜치로 Pull Request (github actions workflow 실행)
5. main 브랜치에서 PR Merge (github actions workflow 실행)
- 해당 workflow로 나눈 이유
    - 현재 dev 브랜치에 작업한 결과들을 병합하고 있습니다.
    - 해당 브랜치를 배포 브랜치로 사용할 경우, dev 브랜치에서 PR이 Merge 될 때 마다 배포가 되는 구조가 됩니다.
    - 하지만 해당 방식을 사용한다면, PR에서 workflow를 통해 테스트가 성공적으로 되었다 하더라도, 휴먼 에러로 인한 놓친 부분이 있을 수 있다고 생각합니다.
    - 또한, PR이 Merge 될 때 마다 배포가 되기 때문에, 작은 변경에도 배포가 되는 비효율적인 배포가 될 것이라 생각했습니다.
    - 따라서 현재 사용하고 있지 않은 main 브랜치를 배포 브랜치로 사용하여, dev 브랜치에 일정 작업들이 Merge 된 후, 테스트를 거치고, 배포가 되어도 괜찮다는 결정이 되면 main 브랜치에 Pull Request 및 Merge 하여 배포를 하는 방향이 더 좋은 것 같다고 생각했습니다.
- main 브랜치에 merge되면 → 운영배포
- dev 브랜치에 merge되면 → 개발배포
- Pull Request 생성 시
    1. 최신 코드를 체크아웃 하고 Java/Gradle 환경을 설정합니다.
    2. ./gradlew build를 사용하여 빌드를 실행하며, 빌드 에러 발생 시 Pull Request가 불가능 하도록 합니다.
- main 브랜치에 Merge (main 브랜치에 commit이 추가될 때)
    1. 최신 코드를 체크아웃 하고 Java/Gradle 환경을 설정합니다.
    2. ./gradlew build를 사용하여 Gradle을 사용해 JAR 파일을 생성합니다.
    3. 빌드된 JAR 파일과 더불어, CodeDeploy에 필요한 appspec.yml 및 스크립트 파일을 같이 ZIP 파일로 압축합니다.
    4. ZIP 파일을 Amazon S3 Bucket에 업로드합니다.
    5. CodeDeploy를 통해 배포 과정을 거칩니다.

### 세부 구현

- application-prod.yml

```yaml
spring:
  application:
    name: Picket

  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: ${AWS_RDS_URL}
    username: ${AWS_RDS_USERNAME}
    password: ${AWS_RDS_PASSWORD}

  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true
    open-in-view: false

  data:
    redis:
      host: ${AWS_REDIS_URL}
      port: ${AWS_REDIS_PORT}
      lettuce:
        pool:
          max-active: 8
          max-idle: 8
          min-idle: 0

```

- Pull Request 열리고, 머지된 후

```yaml
name: 🛠️ Build & Test PR

on:
  pull_request:
    types:
      - opened
      - synchronize

jobs:
  test:
    runs-on: ubuntu-latest
    name: 🧪 Run Gradle Build & Tests

    steps:
      # 1. 최신 코드 체크아웃
      - name: 📦 Checkout Repository
        uses: actions/checkout@v4

      # 2. Docker Compose 설치
      - name: 🐳 Install Docker Compose
        run: |
          sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
          sudo chmod +x /usr/local/bin/docker-compose
          docker-compose --version

      # 3. Docker Compose로 서비스 실행
      - name: 🚀 Start Services with Docker Compose
        run: |
          docker-compose up -d
          # 컨테이너가 완전히 준비될 때까지 대기
          until docker-compose ps | grep -q "healthy"; do
            echo "Waiting for services to be healthy..."
            sleep 5
          done

      # 4. gradlew 실행 권한 부여
      - name: 🔐 Grant Execute Permission for gradlew
        run: chmod +x ./gradlew

      # 5. Java/Gradle 환경 설정
      - name: ☕ Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      # 6. Gradle 캐시 설정
      - name: ⚡ Cache Gradle Dependencies
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-

      # 7. Gradle 빌드 실행
      - name: 🏗️ Build with Gradle
        run: ./gradlew clean build --no-daemon
```

- main 브랜치 Merge 될 시

```yaml
name: 🚀 Build & Deploy to Main

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    name: 🏗️ Build JAR & Deploy to AWS

    steps:
      # 1. 최신 코드 체크아웃
      - name: 📦 Checkout Repository
        uses: actions/checkout@v4

      # 2. Docker Compose 설치
      - name: 🐳 Install Docker Compose
        run: |
          sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
          sudo chmod +x /usr/local/bin/docker-compose
          docker-compose --version

      # 3. Docker Compose로 서비스 실행
      - name: 🚀 Start Services with Docker Compose
        run: |
          docker-compose up -d
          # 컨테이너가 완전히 준비될 때까지 대기
          until docker-compose ps | grep -q "healthy"; do
            echo "Waiting for services to be healthy..."
            sleep 5
          done

      # 4. gradlew 실행 권한 부여
      - name: 🔐 Grant Execute Permission for gradlew
        run: chmod +x ./gradlew

      # 5. Java/Gradle 환경 설정
      - name: ☕ Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      # 6. Gradle 캐시 설정
      - name: ⚡ Cache Gradle Dependencies
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-

      # 7. Gradle 빌드
      - name: 🏗️ Build with Gradle
        env:
          AWS_RDS_URL: ${{ secrets.AWS_RDS_URL }}
          AWS_RDS_USERNAME: ${{ secrets.AWS_RDS_USERNAME }}
          AWS_RDS_PASSWORD: ${{ secrets.AWS_RDS_PASSWORD }}
          AWS_REDIS_URL: ${{ secrets.AWS_REDIS_URL }}
          AWS_REDIS_PORT: ${{ secrets.AWS_REDIS_PORT }}
          CLIENT_ID: ${{ secrets.CLIENT_ID }}
          CLIENT_SECRET_KEY: ${{ secrets.CLIENT_SECRET_KEY }}
          AWS_REGION: ${{ secrets.AWS_REGION }}
          AWS_S3_IMAGE_BUCKET: ${{ secrets.AWS_S3_IMAGE_BUCKET }}
          AWS_S3_ACCESS_KEY: ${{ secrets.AWS_S3_ACCESS_KEY }}
          AWS_S3_SECRET_KEY: ${{ secrets.AWS_S3_SECRET_KEY  }}
          AWS_SES_ACCESS_KEY: ${{ secrets.AWS_SES_ACCESS_KEY }}
          AWS_SES_SECRET_KEY: ${{ secrets.AWS_SES_SECRET_KEY }}
          AWS_SES_ADMIN_EMAIL: ${{ secrets.AWS_SES_ADMIN_EMAIL }}
        run: ./gradlew clean build --no-daemon -Dspring.profiles.active=prod

      # 8. JAR 파일 검증
      - name: ✅ Verify JAR File
        run: |
          if [ ! -f ./build/libs/picket.jar ]; then
            echo "Error: No JAR file found in build/libs/"
            exit 1
          fi
          echo "JAR file found: $(ls ./build/libs/*.jar)"

      # 9. ZIP 파일 생성
      - name: 📦 Create ZIP for CodeDeploy
        run: |
          echo "AWS_RDS_URL=${{ secrets.AWS_RDS_URL }}" > .env
          echo "AWS_RDS_USERNAME=${{ secrets.AWS_RDS_USERNAME }}" >> .env
          echo "AWS_RDS_PASSWORD=${{ secrets.AWS_RDS_PASSWORD }}" >> .env
          echo "AWS_REDIS_URL=${{ secrets.AWS_REDIS_URL }}" >> .env
          echo "AWS_REDIS_PORT=${{ secrets.AWS_REDIS_PORT }}" >> .env
          echo "CLIENT_ID=${{ secrets.CLIENT_ID }}" >> .env
          echo "CLIENT_SECRET_KEY=${{ secrets.CLIENT_SECRET_KEY }}" >> .env
          echo "AWS_REGION=${{ secrets.AWS_REGION }}" >> .env
          echo "AWS_S3_IMAGE_BUCKET=${{ secrets.AWS_S3_IMAGE_BUCKET }}" >> .env
          echo "AWS_S3_ACCESS_KEY=${{ secrets.AWS_S3_ACCESS_KEY }}" >> .env
          echo "AWS_S3_SECRET_KEY=${{ secrets.AWS_S3_SECRET_KEY }}" >> .env
          echo "AWS_SES_ACCESS_KEY=${{ secrets.AWS_SES_ACCESS_KEY }}" >> .env
          echo "AWS_SES_SECRET_KEY=${{ secrets.AWS_SES_SECRET_KEY }}" >> .env
          echo "AWS_SES_ADMIN_EMAIL=${{ secrets.AWS_SES_ADMIN_EMAIL }}" >> .env
          zip -j ./$GITHUB_SHA.zip build/libs/picket.jar appspec.yml scripts/deploy.sh .env
        shell: bash

      # 10. AWS CLI 설정
      - name: 🔑 Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      # 11. S3에 아티팩트 업로드
      - name: 📤 Upload ZIP Artifact to S3
        run: |
          VERSION_TAG="${{ github.sha }}"
          echo "Uploading to: s3://${{ secrets.S3_BUCKET_NAME }}/applications/${{ secrets.APPLICATION_NAME }}-${VERSION_TAG}.zip"
          aws s3api put-object \
            --bucket ${{ secrets.S3_BUCKET_NAME }} \
            --key applications/${{ secrets.APPLICATION_NAME }}-${VERSION_TAG}.zip \
            --body ./$GITHUB_SHA.zip

      # 12. CodeDeploy 배포
      - name: 🚀 Deploy to CodeDeploy
        run: |
          VERSION_TAG="${{ github.sha }}"
          DEPLOYMENT_ID=$(aws deploy create-deployment \
            --application-name ${{ secrets.APPLICATION_NAME }} \
            --deployment-group-name ${{ secrets.DEPLOYMENT_GROUP_NAME }} \
            --s3-location bucket=${{ secrets.S3_BUCKET_NAME }},key=applications/${{ secrets.APPLICATION_NAME }}-${VERSION_TAG}.zip,bundleType=zip \
            --file-exists-behavior OVERWRITE \
            --query 'deploymentId' --output text)
          echo "Deployment ID: $DEPLOYMENT_ID"
          aws deploy wait deployment-successful --deployment-id $DEPLOYMENT_ID
```

- appspec.yml (CodeDeploy가 해당 파일을 읽고 흐름대로 작동)
    - 해당 파일은 프로젝트의 제일 루트 경로에 존재해야 한다.
    - files : 배포할 아티팩트를 S3에서 가져와 대상 서버의 특정 디렉토리에 복사하도록 지시
        - jar 파일만 복사
        - script도 같이 복사
    - permissions : 복사된 파일, 디렉토리의 chmod를 설정
    - hooks : 특정 단계마다 어떤 flow가 실행될 것인지 설정

```yaml
version: 0.0
os: linux

files:
  - source: /
    destination: /home/ec2-user/

permissions:
  - object: /home/ec2-user
    pattern: '**/*.jar'
    owner: ec2-user
    group: ec2-user
    mode: '644'
    type:
      - file
  - object: /home/ec2-user
    pattern: '*.sh'
    owner: ec2-user
    group: ec2-user
    mode: '755'
    type:
      - file
  - object: /home/ec2-user
    pattern: '.env'
    owner: ec2-user
    group: ec2-user
    mode: '600'
    type:
      - file
  - object: /home/ec2-user
    pattern: '**'
    owner: ec2-user
    group: ec2-user
    mode: '755'
    type:
      - directory

hooks:
  AfterInstall:
    - location: [deploy.sh](http://deploy.sh/)
      timeout: 300
      runas: ec2-user
```

[deploy.sh](http://deploy.sh/)

- 배포하는 스크립트

```yaml
#!/bin/bash

# 디버깅 정보
echo "Running deploy.sh as $(whoami)"
echo "Current directory: $(pwd)"
ls -l /home/ec2-user/

# 환경 변수 로드
if [ -f /home/ec2-user/.env ]; then
  echo "Loading environment variables from .env"
  set -a
  source /home/ec2-user/.env
  set +a
else
  echo "Error: .env file not found"
  exit 1
fi

# 기존 Spring 프로세스 종료
echo "Stopping existing Spring application..."
PID=$(pgrep -f 'java -jar /home/ec2-user/picket.jar')
if [ -n "$PID" ]; then
  echo "Found process with PID: $PID, terminating..."
  kill -9 $PID
  sleep 2
else
  echo "No running Spring application found."
fi

# 새 JAR 파일 실행
echo "Starting new Spring application..."
nohup java -jar /home/ec2-user/picket.jar --spring.profiles.active=prod > /home/ec2-user/picket.log 2>&1 &
NEW_PID=$!
sleep 5
if ps -p $NEW_PID > /dev/null; then
  echo "Application started successfully with PID: $NEW_PID"
else
  echo "Failed to start application. Check /home/ec2-user/picket.log"
  cat /home/ec2-user/picket.log
  exit 1
fi

```


build.gradle

```yaml
bootJar {
archiveBaseName.set('picket')
archiveVersion.set('')
archiveClassifier.set('')
}
```


## 2. 🏗️빌드 JAR 파일 관리 (Amazon S3)

### 접근 방식

./gradlew build 로 생성된 JAR 파일은 appspec.yml, script와 함께 Amazon S3 Bucket에 ZIP 파일 형태로 저장됩니다.
Bucket 설정

- 버전 관리 : ZIP 파일의 이전 버전을 보존
- 액세스 제어 : IAM 역할 기반으로 Github Actions와 EC2 인스턴스, CodeDeploy만 접근 가능
- 또한, S3에서 수정은 불가하고, 업로드, 다운로드만 허용되어야 함.

### 세부 구현

S3 업로드에 필요한 최소 권한

```yaml
"s3:PutObject" -> 업로드
"s3:GetObject" -> 다운로드
"s3:ListBucket" -> 버킷의 객체 목록 조회
{ "Effect": "Allow", "Action": [ "s3:PutObject", "s3:PutObjectAcl" // 필요 시 ], "Resource": "arn:aws:s3:::${{ secrets.S3_BUCKET_NAME }}/applications/*" }
```

## 3. 🚢배포 (Amazon Code Deploy and Amazon EC2)

### 접근 방식

CodeDeploy 설정

- Application, Deployment Group 등 설정
- EC2에 미리 세팅
    - Nginx 설치 및 설정 확인
    - 애플리케이션 시작 및 Nginx 재시작
    인스턴스 설정
- EC2 인스턴스 사용(아직 미정)
- JDK 17 설치
- CodeDeploy 에이전트 설치
NGINX 설정
- EC2 인스턴스에서 동작, 애플리케이션(8080 Port)로 요청 전달
배포 프로세스
- CodeDeploy가 S3에서 ZIP파일(JAR 파일과 스크립트)을 가져와 EC2에 배포

### 세부 구현

GitHub Actions, AWS CodeDeploy 를 활용한 CI/CD 적용
EC2
생성후 미리 설정해야 할 것들

- EC2 권한
    - s3:GetObject
    - s3:ListBucket
- 기본 업데이트 및 필수 패키지 설치

```bash
sudo yum update -y
sudo yum install -y curl wget jq
```

- CodeDeploy Agent

AWS CLI 설치 (에이전트 설치에 필요)

```bash
sudo yum install -y aws-cli

# CodeDeploy 에이전트 다운로드 및 설치
sudo yum install -y ruby
cd /home/ec2-user
wget https://aws-codedeploy-ap-northeast-2.s3.ap-northeast-2.amazonaws.com/latest/install
chmod +x ./install
sudo ./install auto

# 에이전트 서비스 시작 및 활성화

- sudo systemctl start codedeploy-agent
- sudo systemctl enable codedeploy-agent
- sudo systemctl status codedeploy-agent
```

JAVA 17 설치

```bash
sudo yum install -y java-17-amazon-corretto
```

- IAM 역할 확인 및 설정
- 보안 그룹 설정

Nginx 설치

```bash
sudo yum install -y nginx

sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

Nginx /etc/nginx/conf.d/spring-app.conf 설정 → 80포트로 들어온 요청을 8080으로 넘겨주기 위함.

```bash
server {
     listen 80;
     server_name thepickets.com www.thepickets.com;
 
     location / {
         proxy_pass <http://localhost:8080>;
         proxy_set_header Host $host;
         proxy_set_header X-Real-IP $remote_addr;
         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
     }
}

```

## 4. 💽데이터베이스

### 접근 방식

Amazon RDS

- 설정
    - MySQL 기반 RDS 인스턴스
- 접근
    - Application와 RDS를 연결 데이터베이스로 활용
    Amazon ElastiCache
- 설정
    - Redis 기반 ElastiCache 클러스터
- 사용
    - 티켓 예매 시 동시성 제어 및 처리를 위해 사용
- 접근
    - Redisson Client를 사용해 Redis 연결

### 고려 사항

- 이후 인증/인가 부분 Session + Redis 도입 시 사용 사례에 추가 고려

### 세부 구현

RDS : 아래 링크 참고

[[AWS] RDS 란? (feat. RDS 생성해보기)](https://moonnight0.tistory.com/entry/AWS-RDS-%EB%9E%80-feat-RDS-%EC%83%9D%EC%84%B1%ED%95%B4%EB%B3%B4%EA%B8%B0)

ElastiCache : 아래 링크 참고

[[AWS] ElastiCache 와 Redis 적용](https://velog.io/@daoh98/AWS-ElastiCache-%EC%99%80-Redis-%EC%A0%81%EC%9A%A9)

## 5. 💻로컬 개발 환경(Docker-Compose)

### 접근 방식

DockerFile

- Gradle 빌드 결과물인 JAR 파일 사용
Docker-Compose
- 로컬에서 Application, MySQL, Redis를 함께 실행
- 로컬에서 docker-compose up으로 로컬 환경을 즉시 실행 가능

### 세부 구현

application-local.yml 파일 추가

```yaml
spring:
  application:
    name: Picket

  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true

  data:
    redis:
      host: localhost
      port: 6379
```

docker-compose.yml 파일 추가 (docker로는 mysql과 redis만 띄우고, local에서 application 실행할 수 있도록 수정)

```yaml
services:
  db:
    image: mysql:latest
    container_name: picket-mysql
    environment:
      - "MYSQL_RANDOM_ROOT_PASSWORD=1111"
      - "MYSQL_DATABASE=picket-mysql"
      - "MYSQL_USER=test"
      - "MYSQL_PASSWORD=test"
    ports:
      - "3306:3306"
    healthcheck:
      test: [ "CMD-SHELL", "mysqladmin ping -h localhost -u root -p1111" ]
      interval: 5s
      retries: 10
    restart: on-failure

  redis:
    image: redis:latest
    container_name: picket-redis
    ports:
      - "6379:6379"
    healthcheck:
      test: [ "CMD", "redis-cli", "--raw", "incr", "ping" ]
      interval: 5s
      retries: 10
    restart: on-failure
```

Local에서 실행

로컬 DB 실행

docker-compose up을 통해 mysql 및 redis 실행

```bash
docker-compose up
```

SQL 설정(SQL 구문 확인하고 싶을 경우, 아래 코드 참조)

```yaml
  jpa:
    hibernate:
      ddl-auto: create
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true
```

정상적으로 실행 된다면, application 빌드

```bash
./gradlew bootRun -Dspring.profiles.active=local
```

## 6. 💻그 외 설정 내용(AWS)

### 접근 방식

- 도메인 구매 → Route 53 통해 [thepickets.com](http://thepickets.com/) 구매
- HTTPS 연결 → ALB 사용 및 ACM에서 인증서 발급하여 도메인과 연결
- nginx conf 설정 → /etc/nginx/conf.d/spring-app.conf 설정 하여 80 포트 → 8080포트로 넘어갈 수 있도록 설정
- nginx 통해 연결 잘 되었는지 확인 → Postman 통하여 http 및 https, 그리고 도메인 사용한 요청시 성공적으로 응답 확인

## 7. 🌐Diagram

Sequence Diagram

[CI/CD Diagram.drawio](https://drive.google.com/file/d/1sHoY1njB3hSL1kxgdZ9k-eXh8JyxgVgU/view?usp=sharing)

Workflow

[CI/CD WorkFlow.drawio](https://drive.google.com/file/d/1LexzLdEvCAmj9LchADDkPNLUdwMsTlcg/view?usp=sharing)

## ✅결과 정리 자료

[AWS를 사용한 인프라 구축 부터 CI/CD 구성까지 (1) - PLAN](https://velog.io/@tak980418/CICD%EB%A5%BC-%EA%B5%AC%EC%84%B1%ED%95%B4%EB%B3%B4%EC%9E%90-1-PLAN)

[AWS를 사용한 인프라 구축 부터 CI/CD 구성까지 (2) - AWS 인프라](https://velog.io/@tak980418/CICD%EB%A5%BC-%EA%B5%AC%EC%84%B1%ED%95%B4%EB%B3%B4%EC%9E%90-2-AWS-%EC%9D%B8%ED%94%84%EB%9D%BC)

[AWS를 사용한 인프라 구축 부터 CI/CD 구성까지 (3) - 스토리지와 데이터베이스](https://velog.io/@tak980418/CICD%EB%A5%BC-%EA%B5%AC%EC%84%B1%ED%95%B4%EB%B3%B4%EC%9E%90-3-%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80%EC%99%80-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4)

[AWS를 사용한 인프라 구축 부터 CI/CD 구성까지 (4) - 배포 자동화](https://velog.io/@tak980418/CICD%EB%A5%BC-%EA%B5%AC%EC%84%B1%ED%95%B4%EB%B3%B4%EC%9E%90-4-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)

[docker-compose를 통한 local 환경 빌드](https://velog.io/@tak980418/docker-compose%EB%A5%BC-%ED%86%B5%ED%95%9C-local-%ED%99%98%EA%B2%BD-%EB%B9%8C%EB%93%9C)

