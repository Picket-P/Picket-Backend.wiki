### 📌Branch Template

---

```jsx
브랜치 명
- feat/ "엔티티 이름" / "기능 명"
- "기능 명"은 필수가 아닌 선택.
- 추가적으로 공통된 기능이 발생할 경우 디렉토리 더 나눠도 됨.

ex) : feat/user
ex) : feat/todo/search
```

### 📌Issue Template

---

```jsx
**기능 하나 당 하나씩! -> API 명세서에 있는 메서드 하나당 하나씩 이슈 생성하기**

[Issue 템플릿]
## 📌 개요 (Overview)
이슈의 목적과 필요성을 설명해주세요.

## ✅ 작업 내용 (Tasks)
- [ ] 상세 작업 1
- [ ] 상세 작업 2
- [ ] 상세 작업 3

## 🎯 기대 결과 (Expected Result)
이 작업이 완료되었을 때 기대하는 결과를 명확히 적어주세요.

## 🚨 참고 사항 (Additional Notes)
관련 문서나 링크, 특이사항이 있다면 추가해주세요.

**Issue는 기능 하나 당 하나씩!**
```

### 📌Commit Template

---


```jsx
- feat: 새로운 기능 추가
- fix: 기능 수정
- docs: 문서 작업
- style: 코드 포맷팅, 세미콜론 누락 등 코드의 변경이 없는 경우
- refactor: 리팩토링
- test: 테스트 코드 작성
- chore: 기타(설정 변경, 세미콜론 수정, 들여쓰기 기타 관련된 설정) 

Commit Message
ex) git commit -m "feat(이슈 번호): 개발 내용"

```

### 📌Pull Request Template

---

PR 방식은 **Rebase** 커밋

```
[PR 템플릿]
### 📌 반영 브랜치
ex) feat/"엔티티"/"기능" -> dev

### ✅ 작업 내용 `기능 추가` `기능 개선` `버그 수정` `리팩토링` `문서 작업` 중 해당되는 태그
-> PR에서 작업한 내용을 간략히 설명

### 🎯 단독 테스트 결과
-> dev 브랜치에 포함되기 전에 코드가 정상적으로 동작하는지 확인

### 🚨 연관 이슈
ex) closes #이슈번호
```

```bash
git checkout dev
git pull origin dev
git checkout 작업 브랜치
git rebase dev
```