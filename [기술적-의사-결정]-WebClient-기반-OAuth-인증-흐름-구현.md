### **요약 (Summary)**

Google OAuth를 사용하여 사용자 인증 기능을 구현합니다.

Session 기반의 인증 구조를 사용하고 있으며, access token 등 민감한 정보는 서버에서 관리합니다.

클라이언트는 로그인 상태 유지를 위한 세션 쿠키를 통해 인증 상태를 유지합니다.

### **배경 (Background)**

사용자 접근성과 신뢰도 향상을 위해 Google OAuth 도입을 결정했습니다.

기존 로그인 프로세스에 추가하여 사용자 접근성을 높이는 것이 목표입니다.

### **목표 (Goals)**

Google Oauth를 통한 로그인 기능 구현

클라이언트는 access/refresh token을 다루지 않고 세션 쿠키를 유지

사용자 정보(oauth_id, oauth_provider)를 OAuth에서 받아와 회원정보생성 하거나 기존 유저와 확인

### **목표가 아닌 것 (Non-Goals)**

redis 기반의 session 저장은 포함되지 않음

refresh token 저장 및 암호화는 고려하지 않음

카카오, naver등의 OAuth 다중 지원은 추후 계획으로 현재는 고려하지 않음

![스크린샷 2025-04-11 오후 7 44 23 (1)](https://github.com/user-attachments/assets/bc83a49a-f5d5-4167-b8e7-899c46666a58)

플로우 요약

1. 사용자가 [구글 로그인] 버튼 클릭
2. 프론트에서 Spring 서버로 요청
3. Spring 서버가 Google OAuth 서버로 redirect (로그인 페이지 제공)
4. 사용자가 Google에 ID/PW 입력
5. 일치 시, Google이 Spring 서버의 redirect_uri로 access token을 전달
6. access token을 포함해 백엔드에 사용자 인증 요청
7. 백엔드에서 accessToken을 이용해서 oauth서버로 refresh 토큰 요청
8. oauth 서버가 refresh token을 백엔드에 전달
9. Spring 서버가 refresh token으로 유저 정보 요청
10. Google이 사용자 정보 응답
11. Spring 서버가 사용자 정보를 바탕으로 **세션 생성**
12. 세션 쿠키(HttpOnly)를 클라이언트에 전달 (Set-Cookie)
13. 프론트는 세션 쿠키로 인증된 상태 → 로그인 성공 처리

### **WebClient 도입**

OAuth 인증 흐름을 도입하며, 인가 코드 요청부터 사용자 정보 조회까지의 과정을 직접 구현하였습니다.
Spring Security는 OAuth 과정을 자동화해주지만, 내부 로직이 복잡하고 흐름 제어가 어려워 구조를 명확히 이해하기 어렵다고 판단했습니다.

이에 따라 HTTP Client를 직접 사용하는 방식으로 전환하였고, 그중에서도 WebClient를 선택하게 되었습니다.

- OAuth 인증 단계를 명확하게 분리하고 제어할 수 있음
- 요청 헤더, 파라미터, Body를 유연하게 구성 가능
- 비동기방식으로 확장성과 효율성 확보

### 신규 사용자 흐름

- db 정보 조회시 회원 정보 없음
- 계정 생성(oauth_id, provider, email) 정보 저장
- 세션 쿠키 생성
- 응답 정보

```json
     {
       "nickname": null,
       "isNewUser": true
     }
```

- api/v2/auth/signup 호출
- 요청 정보

```json
   {
     "nickname": "닉네임",
     "birth": "2020-01-01",
     "gender": "FEMALE"
   }
```

- 정보 저장, 회원 가입 완료
- `/home` 으로 이동

### **이외 고려 사항들 (Other Considerations)**

- redirect URI는 OAuth 제공자(Google)에 사전 등록이 필요함
- 탈퇴한 계정으로 로그인 시, 새로 insert 처리되며 과거 이력은 남기지 않음