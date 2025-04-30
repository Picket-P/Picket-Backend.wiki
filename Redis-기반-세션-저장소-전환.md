### **요약 (Summary)**

프로젝트에서 기존 HttpSession 기반의 세션 관리를 Redis로 전환합니다.

추후 다중 서버 환경에서도 세션을 공유할 수 있도록 구조를 개선합니다.

### **배경 (Background)**

현재는 단일 서버 환경에서 세션정보를 HttpSession에 저장하고 있습니다. 

해당 방식은 단일 서버에서는 간단하고 효율적이지만 멀티 서버 환경으로 확장할 경우 다음과 같은 문제가 발생할 수 있습니다.

- 로그인한 사용자 정보가 특정 서버의 메모리에만 저장되므로 다른 서버로 요청이 전달되면 세션 정보가 공유되지 않음
- 서버가 변경될 경우, 사용자는 다시 로그인해야 하거나, **인증 오류 경험할 수 있음**
- 서버 재시작 또는 배포 시, 메모리에 저장된 세션이 사라져 재로그인 하는 문제 발생

이를 해결하기 위해 세션 정보를 외부 저장소인 Redis에 저장하도록 전환합니다.

 Redis를 세션 저장소로 사용하면 다음과 같은 장점이 있습니다.

- 모든 서버 인스턴스에서 사용자의 세션 정보**에 공통으로 접근 가능**하여, 서버 변경에도 로그인 상태가 유지됨
- 서버 재시작, 배포시에도 세션이 유지되어 사용자 불편 감소
- Redis의 TTL을 통해 자동으로 세션을 만료하여 관리에 효율적

따라서 Redis를 도입하여 **멀티 서버 환경에서도 안정적으로 세션을 공유할 수 있는 구조로 개선**하고자 합니다.

### **목표 (Goals)**

- Redis를 이용한 세션 관리 적용
- 세션 정보를 서버 간 공유
- 세션 TTL 설정을 통해 자동 만료 처리

### **계획 (Plan)**

```mermaid
sequenceDiagram
    participant client
    participant backend
    participant Redis

    client->>backend: 로그인 요청 (POST /signin)
    backend->>Redis: 세션 저장 (set sessionId, TTL)
    backend-->>client: Set-Cookie: JSESSIONID

    client->>backend: 요청 (JSESSIONID 포함)
    backend->>Redis: 세션 조회 (get sessionId)
    Redis-->>backend: 세션 데이터 반환
    backend-->>client: 응답
```

플로우 흐름

1. 클라이언트가 로그인 요청
2. 인증 성공 후 redis에 세션 정보 저장
3. 클라이언트에게 쿠키 응답
4. 쿠키에서 세션 ID를 추출하여 Redis에서 세션 정보를 조회
5. 세션 데이터가 존재하면, 로그인 상태로 요청을 처리하고 응답

 1. 세션 redis 설정

yml 설정

```yaml
spring:
  session:
    store-type: redis
      session:
    redis:
      namespace: spring:session
    timeout: 60m # 세션 유효 시간
```

- Spring Session이 활성화 및 HttpSession이 Redis를 통해 관리
- 세션 키는 TTL이 자동 설정되며, 만료 시 Redis에서 자동 삭제

의존성 추가

```groovy
// Redis 기반 Spring Session 기능을 활성화하기 위한 의존성 추가
implementation 'org.springframework.session:spring-session-data-redis'
```

1. **Redis 세션 키 형식 및 만료 관리**
    - 저장 형식: `spring:session:sessions:{sessionId}`
    - TTL을 이용해 세션 만료 관리
    - 세션에 접근할 때마다 TTL이 자동 갱신되는 구조
        - 세션에 직접 접근하지 않으면 TTL이 갱신되지 않을 수 있으므로 주의 필요
2. 기존 코드 수정 없이 연동
- 기존에 사용하던 `HttpSession` 관련 코드를 그대로 유지
- 세션 저장 위치만 Redis로 변경되었을 뿐, 인터페이스는 동일하므로 코드 수정 불필요

예시

```java
session.setAttribute("user", user);
session.getAttribute("user");
```

1. 세션 객체 직렬화
- 세션에 저장되는 사용자 객체(`AuthUser`)는 Redis에 직렬화되어 저장되므로 `Serializable`을 구현하도록 처리
- JDK 직렬화 대신 **GenericJackson2JsonRedisSerializer**를 사용하여 **JSON 기반 직렬화**를 적용
- Redis 데이터의 가독성을 높이고, 역직렬화 오류와 클래스 경로 노출 문제를 방지

1. **로그아웃 처리**
    - 로그아웃 시 session.invalidate()를 호출하면 Redis에 저장된 세션도 함께 제거
    - Redis의 세션 키(spring:session:sessions:{sessionId})가 삭제되어 세션이 즉시 만료