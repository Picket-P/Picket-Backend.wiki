## 문제

Google OAuth 인증이 로컬 환경에서는 정상적으로 동작했지만, 실제로 배포한 이후 로그인을 시도할 때 `redirect_uri_mismatch` 오류가 발생했습니다.

![스크린샷 2025-04-30 오후 3 07 34](https://github.com/user-attachments/assets/899128e0-f9db-4c77-8765-c63415e032d2)

원인은 **Google Cloud에 등록한 redirect URI와 운영 환경에서 실제 요청된 URI가 일치하지 않아서** 발생한 문제였습니다.

## 해결

1. **원인 분석**
    - 운영 환경에서는 `https://thepickets.com` 와 같이 도메인 앞에 `www.`을 자동으로 제거한 뒤 리다이렉션 됨
    - Google Cloud OAuth 설정에는 `https://www.thepickets.com/oauth/callback/...`로 등록
    
    결과적으로 **인증 요청 시 전달되는 redirect URI와 등록된 값이 불일치하여 실패함**
    
2. **해결 방법**
    - Google Cloud Console의 redirect URI를 실제 배포 도메인(`https://thepickets.com`)에 맞게 수정
    - application 설정 파일에서 각 OAuth 리디렉션 경로를 환경에 맞게 명확하게 관리
    
    ```groovy
    oauth:
      google:
        client-id: ${CLIENT_ID}
        client-secret: ${CLIENT_SECRET_KEY}
        redirect-uris:
          director: https://thepickets.com/api/v2/auth/callback/director
          user: https://thepickets.com/api/v2/auth/callback/user
          admin: https://thepickets.com/api/v2/auth/callback/admin
        token-uri: https://oauth2.googleapis.com/token
        user-info-uri: https://www.googleapis.com/oauth2/v2/userinfo
    ```