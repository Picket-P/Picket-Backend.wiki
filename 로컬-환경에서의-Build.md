## 기본 세팅
Docker 설치

### MySQL, Redis, Grafana, Prometheus 연결
``` bash
docker-compose up
```
**MySQL 연결 오류 시,**

기존에 PC에서 실행 중 이던 MySQL 프로세스를 종료  
EX) 작업 관리자 -> 세부정보 -> Mysql 종료

### Application 서버 실행
``` bash
./gradlew bootRun
```

### 환경 변수 설정
Google OAuth, AWS S3, AWS SES를 사용하기 위한 환경 변수는 다음과 같습니다.
``` yaml
#Google OAuth
oauth:
  google:
    client-id: ${CLIENT_ID}
    client-secret: ${CLIENT_SECRET_KEY}
    redirect-uris:
      director: http://localhost:8080/api/v2/auth/callback/director
      user: http://localhost:8080/api/v2/auth/callback/user
      admin: http://localhost:8080/api/v2/auth/callback/admin
    token-uri: https://oauth2.googleapis.com/token
    user-info-uri: https://www.googleapis.com/oauth2/v2/userinfo

#AWS S3
cloud:
  aws:
    credentials:
      access-key: ${AWS_S3_ACCESS_KEY}
      secret-key: ${AWS_S3_SECRET_KEY}
    s3:
      bucket: ${AWS_S3_IMAGE_BUCKET}
    region:
      static: ${AWS_REGION}
    stack:
      auto: false

#AWS SES
aws:
  region: ${AWS_REGION}
  ses:
    access-key: ${AWS_SES_ACCESS_KEY}
    secret-key: ${AWS_SES_SECRET_KEY}
    send-mail-from: ${AWS_SES_ADMIN_EMAIL}
```
해당 환경변수들은 현재 더미데이터로 존재합니다.
만약 사용을 원하시면 각각 필요한 내용을 생성 후 적용해주시면 되겠습니다.