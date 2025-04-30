## 요약 (Summary)

Picket 프로젝트에서 Spring Boot와 AWS SES를 사용해 회원가입 시 이메일로 인증 코드를 전송하고, 사용자가 입력한 코드를 검증해 회원가입을 완료하는 기능을 구현합니다. Redis에 인증 코드를 저장하고 Thymeleaf로 동적 이메일 템플릿을 생성하여 AWS SES API로 코드를 전송합니다.

## 배경 (Background)

Picket은 공연 티케팅 플랫폼으로, 사용자 신뢰와 보안이 핵심입니다. 현재 회원가입은 이메일과 비밀번호 입력만으로 진행되지만, 이메일 인증이 없어 가짜 계정 생성과 이메일 오입력 문제가 발생할 수 있습니다. 이는 사용자 경험 저하와 고객 지원 부하로 이어집니다. AWS SES는 높은 전송률, 저렴한 비용, Spring Boot 통합 용이성으로 선택되었습니다.

Redis는 기존 Picket 프로젝트에서 랭킹과 락(`ShedLock`)에 사용 중이므로, 인증 코드 저장/검증에 재활용해 인프라 통합성을 유지합니다.

## 목표 (Goals)

- AWS SES로 회원가입 시 6자리 인증 코드 이메일 전송 구현.
- Redis에 인증 코드 저장(TTL 5분), 사용자 입력 검증 로직 구현.
- Thymeleaf로 동적 인증 코드 이메일 템플릿 제공.
- 인증 코드 전송 성공률 99% 이상, 평균 전송 시간 500ms 이하.
- 인증 실패 시 사용자 친화적 에러 메시지 제공(예: "코드 만료").
- 전송 실패 시 재시도 로직 구현.

## 목표가 아닌 것 (Non-Goals)

- SMS 또는 전화 기반 인증 기능.
- 이메일 수신/답장 처리(예: 사용자 문의 처리).
- 인증 코드 외 추가 이메일 기능(예: 예매 확인, 프로모션).
- AWS SES 외 서비스(예: SendGrid) 통합.
- 인증 코드 템플릿의 WYSIWYG 편집기 개발.

## 계획 (Plan)

> Spring Boot에 AWS SES API를 통합해 인증 코드 이메일을 전송합니다. Redis에 인증 코드를 저장(TTL 5분)해 빠르고 안전한 검증을 구현합니다. Thymeleaf로 HTML 이메일 템플릿을 생성하며, ShedLock을 재활용해 이메일 전송 스케쥴러의 중복 실행을 방지합니다. 전송 실패 시 재시도(최대 3회)을 추가해 안정성을 확보합니다.
> 

### 시스템 아키텍처

- Spring Boot: 회원가입 API, 인증 코드 생성/검증, 이메일 전송.
- AWS SES: 인증 코드 이메일 전송, 도메인 검증.
- Redis: 인증 코드 저장(TTL 5분), ShedLock 락.
- RDS: 사용자 데이터 저장.

### API 문서

![](https://velog.velcdn.com/images/mk3701/post/bc89aaf8-46e1-42d9-a5bb-26d320e601b3/image.png)

**1. 인증 코드 요청 API**

- `POST /api/v1/signup`
    - 사용자가 이메일과 비밀번호를 제출하면, 서버가 6자리 인증 코드를 생성해 Redis에 저장하고, AWS SES로 이메일을 전송합니다. 이메일 중복 확인 후 중복 시 에러를 반환합니다.
- 흐름:
    - 요청 유효성 검증(이메일 형식, 비밀번호 규칙).
    - RDS에서 이메일 중복 확인.
    - 6자리 인증 코드 생성(SecureRandom).
    - Redis에 코드 저장(auth:code:{email}, TTL 5분).
    - Thymeleaf로 HTML 이메일 렌더링.
    - AWS SES로 이메일 전송, 실패 시 최대 3회 재시도.

**2. 인증 코드 검증 및 회원가입 완료 API**

- `POST /api/v2/signup/verify`
    - 사용자가 받은 인증 코드를 제출하면, 서버가 Redis에서 코드를 검증하고, 일치 시 RDS에 사용자를 등록해 회원가입을 완료합니다.
- 흐름
    - 요청 유효성 검증(이메일, 코드, 비밀번호).
    - Redis에서 인증 코드 조회(auth:code:{email}).
    - 코드 일치 시 RDS에 사용자 등록, Redis에서 코드 삭제.
    - 불일치/만료 시 400 에러 반환.
    

### 시퀀스 다이어그램

[[mermaid edit link](https://www.mermaidchart.com/app/projects/7ba08ee5-84f1-4cdf-9254-50d3f8f186f4/diagrams/4f87a95c-abd6-41b3-828a-c0229b27af86/version/v0.1/edit)](https://www.mermaidchart.com/app/projects/7ba08ee5-84f1-4cdf-9254-50d3f8f186f4/diagrams/4f87a95c-abd6-41b3-828a-c0229b27af86/version/v0.1/edit)

![](https://velog.velcdn.com/images/mk3701/post/0c32a377-5cd6-474d-b87f-1d6071754c1c/image.png)

```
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
            AuthService->>AuthService: 재시도 (최대 3회)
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

## 이외 고려 사항들 (Other Considerations)

- 코드 길이: 6자리 선택(보안과 사용자 입력 편의성 균형).
- 다국어 지원: 초기 구현은 한국어 단일 지원. 추후에 영어 추가 지원.
- 재전송 제한: 동일 이메일로 1분 내 재전송 제한 검토 중, 초기 구현 단순화 위해 제외될 수 있음.
- Redis TTL: 5분 선택(사용자 경험과 보안 균형). 10분은 보안 우려, 3분은 사용자 불편.

## 마일스톤 (Milestones)

~ 4/23: 테크 스펙 작성 및 피드백
~ 4/24: 피드백 수정 후 EmailAuthService, SignUpController 구현.
~ 4/25: 테스트 코드 작성 및 PR
~ 4/26: PR 리뷰 수정