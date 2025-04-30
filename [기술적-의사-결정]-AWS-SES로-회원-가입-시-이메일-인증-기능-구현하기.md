## 요약 (Summary)

`Spring Boot`와 `AWS SES`를 사용해 회원가입 시 이메일로 인증 코드를 전송하고, 사용자가 입력한 코드를 검증해 회원가입을 완료하는 기능을 구현합니다. `Redis`에 인증 코드를 저장하고 `Thymeleaf`로 동적 이메일 템플릿을 생성하여 `AWS SES API`로 코드를 전송합니다.

<br>

## 배경 (Background)

Picket은 공연 티케팅 플랫폼으로, 사용자 신뢰와 보안이 핵심입니다. 현재 회원가입은 이메일과 비밀번호 입력만으로 진행되며, 이메일 인증 절차가 없어 가짜 계정 생성과 이메일 오입력 문제가 발생할 수 있습니다. 이를 해결하기 위해 이메일 인증 코드를 도입하였습니다. 이메일 서비스는 `AWS SES`와 `Google SMTP` 두 가지로 구현 가능합니다. 저는 `AWS SES`를 선택했는데, 그 이유는 실무에서 널리 사용되며 높은 안정성과 확장성을 제공하기 때문입니다. 반면, `Google SMTP`는 개인 또는 소규모 프로젝트에 적합하지만, 실무에서는 제약으로 인해 사용 빈도가 낮습니다. 

<br>

## 목표 (Goals)

- AWS SES로 회원가입 시 6자리 인증 코드 이메일 전송 구현
- Redis에 인증 코드 저장(TTL 5분), 사용자 입력 검증 로직 구현
- Thymeleaf로 동적 인증 코드 이메일 템플릿 제공

<br>


## 목표가 아닌 것 (Non-Goals)

- SMS 또는 전화 기반 인증 기능
- 이메일 수신/답장 처리(사용자 문의 처리 등)
- 인증 코드 외 추가 이메일 기능(예매 확인, 프로모션 등)

<br>

## 계획 (Plan)

> `Spring Boot`에 `AWS SES API`를 통합해 인증 코드 이메일을 전송합니다. `Redis`에 인증 코드를 저장(TTL 5분)해 빠르고 안전한 검증을 구현합니다. `Thymeleaf`로 `HTML` 이메일 템플릿을 생성하며, 전송 실패 시 사용자가 재전송을 클릭해 이메일을 재전송합니다.  

<br>

### 시스템 아키텍처

- Spring Boot: 회원가입 API, 인증 코드 생성/검증, 이메일 전송.
- AWS SES: 인증 코드 이메일 전송, 도메인 검증.
- Redis: 인증 코드 저장(TTL 5분)
- RDS: 사용자 데이터 저장.

### API 문서

https://www.notion.so/teamsparta/1e52dc3ef51480e3b6f4d60f11030c1f?v=170e4a80e8464f3787b4db4c89e6cbeb&pvs=4

**1. 인증 코드 요청 API**

- `POST /api/v2/auth/signup/{userRole}`
    - 사용자가 회원가입 정보를 입력하면 서버가 6자리 인증 코드를 생성해 Redis에 저장하고 유저의 정보도 tempUserData로 Redis에 임시 저장합니다. 회원가입 정보의 이메일로 AWS SES를 통해 인증 코드를 전송합니다. 이 때 이메일 중복 확인 후 중복 시 에러를 반환합니다.
- 흐름:
    - 요청 유효성 검증(`SignupRequest`)
    - RDS에서 이메일 중복 확인
    - 6자리 인증 코드 생성(`SecureRandom`)
    - Redis에 코드 저장(`auth:code:{email}`, TTL 5분)
    - Redis에 `tempUserData` 저장 (TTL 30분)
    - `Thymeleaf`로 HTML 이메일 렌더링
    - `AWS SES`로 이메일 전송, 실패 시 사용자가 직접 재전송을 눌러 요청할 수 있음.

**2. 인증 코드 검증 및 회원가입 완료 API**

- `POST /api/v2/auth/signup/verify-code`
    - 사용자가 받은 인증 코드를 제출하면, 서버가 Redis에서 코드를 검증하고, 일치 시 RDS에 사용자를 등록해 회원가입을 완료합니다.
- 흐름
    - 요청 유효성 검증(`SignupRequest`, `VerifyCodeRequest`)
    - Redis에서 인증 코드 조회(`auth:code:{email}`).
    - 코드 일치 시 RDS에 사용자 등록, Redis에서 코드 삭제.
    - 불일치/만료 시 400 에러 반환.
    

### 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant 클라이언트
    participant API as SignUpController
    participant AuthService as EmailAuthService
    participant Redis
    participant Thymeleaf
    participant AWS_SES as AWS SES
    participant SNS as AWS SNS
    participant RDS

    %% 회원가입 요청
    클라이언트->>API: POST /api/v1/signup (email, password)
    activate API
    API->>AuthService: 인증 코드 생성 요청
    activate AuthService
    AuthService->>RDS: 이메일 중복 확인
    RDS-->>AuthService: 결과
    alt 이메일 중복
        AuthService-->>API: 400 Bad Request
        API-->>클라이언트: "이미 등록된 이메일"
    else 이메일 사용 가능
        AuthService->>Redis: 인증 코드 저장 (key: auth:code:email, TTL: 5분)
        Redis-->>AuthService: 저장 완료
        AuthService->>Thymeleaf: 인증 코드 HTML 렌더링
        Thymeleaf-->>AuthService: HTML 콘텐츠
        AuthService->>AWS_SES: SendEmailRequest (인증 코드)
        alt 전송 성공
            AWS_SES-->>AuthService: 성공 응답
        else 전송 실패
            AWS_SES-->>AuthService: 에러 응답
            AuthService->>SNS: 실패 알림 전송
        end
        AuthService-->>API: 성공 응답
        API-->>클라이언트: 200 OK ("인증 코드 전송됨")
    end
    deactivate AuthService
    deactivate API

    %% 인증 코드 검증
    클라이언트->>API: POST /api/v1/signup/verify (email, code)
    activate API
    API->>AuthService: 인증 코드 검증 요청
    activate AuthService
    AuthService->>Redis: 인증 코드 조회
    Redis-->>AuthService: 코드 데이터
    alt 코드 일치
        AuthService->>RDS: 사용자 등록
        RDS-->>AuthService: 등록 완료
        AuthService-->>API: 성공 응답
        API-->>클라이언트: 200 OK ("회원가입 완료")
    else 코드 불일치/만료
        AuthService-->>API: 400 Bad Request
        API-->>클라이언트: "잘못된 또는 만료된 코드"
    end
    deactivate AuthService
    deactivate API

```
<br>

## 이외 고려 사항들 (Other Considerations)

- 코드 길이: 6자리 선택(보안과 사용자 입력 편의성 균형).
- 다국어 지원: 초기 구현은 한국어 단일 지원. 추후에 영어 추가 지원.
- 재전송 제한: 동일 이메일로 1분 내 재전송 제한 검토 중, 초기 구현 단순화 위해 제외될 수 있음.
- Redis TTL: 5분 선택(사용자 경험과 보안 균형). 10분은 보안 우려, 3분은 사용자 불편.

<br>

## 마일스톤 (Milestones)

~ 4/23: 테크 스펙 작성 및 피드백

~ 4/24: 피드백 수정 후 EmailAuthService, SignUpController 구현

~ 4/25: 테스트 코드 작성 및 PR

~ 4/26: PR 리뷰 수정
