## 문제

**Swagger에서 OAuth 로그인 테스트가 불가능한 문제가 발생**했습니다.

Swagger를 이용해 요청을 보내도 인증 과정 중 **브라우저 리디렉션이 이루어지지 않아 인가 코드를 받을 수 없었습니다.**

## 원인

OAuth는 사용자가 브라우저를 통해 로그인하면 Google이 인가 코드를 포함한 URL을 redirect 하는 구조입니다.

하지만 Swagger나 Postman는 **이 리디렉션 흐름을 직접 처리하지 못하는 문제가 있었습니다.**

## 해결

OAuth 인가 코드를 테스트하기 위해, **실제 브라우저에서 직접 Google 로그인 요청 URL을 실행**하고 인가 과정을 진행했습니다.
```java
https://accounts.google.com/o/oauth2/v2/auth?
  client_id=**client_id***
  &redirect_uri=http://localhost:8080/api/v2/auth/callback/director
  &response_type=code
  &scope=openid%20email%20profile
  &access_type=offline
```