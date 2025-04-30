## 기본 세팅
Docker 설치

### MySQL, Redis, Grafana, Prometheus 연결
``` bash
docker-compose up
```
**MySQL 연결 오류 시,**

기존에 PC에서 실행 중 이던 MySQL 프로세스를 종료  
EX) 작업 관리자 -> 세부정보 -> Mysql 종료

### Application Local 실행
``` bash
./gradlew bootRun -Dspring.profiles.active=local
```