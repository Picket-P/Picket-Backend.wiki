# Code Convention

## 📨 환경 설정

---

- **Java 17**
- **Spring Boot 3.4.4**

### 📌 Name Convention

---

```yaml
class name : PascalCase(ex: MyClass)

method and var(변수) : camelCase(ex: userName)

const : UPPER_SNAKE_CASE(ex: MAX_LENGTH)

class : 명사형

interface : 형용사 or 명사형

method : 동사형

var(변수) : 명사형, 의미 알수 있도록 명확히

들여 쓰기 : 4칸

중괄호 : 한 줄 아래에서 시작

공백 : 연산자, 피연산자 사이에 공백 사용 ex : total = price + tax; / calculateTotal(price, tax);

주석 : 가능하면 JavaDoc 형식 사용

코드 : 클래스 내부 코드는 const, field, constructor, method 순으로 작성
```

### 📌 DTO Convention

---

```
(행위) + (대상) + (Response Or Request)

ex) : UpdateReviewRequest

Dto는 생략
```

### 📌 DB Name Convention

---

```
Table 이름 -> 복수형 (User X, Users O)
column 이름 -> lower_snake_case (created_at)
```

### 📌 CRUD Method Name Convention

---

```
CREA : create + ~~
READ : get + ~~
UPDATE : update + ~~
DELETE : delete + ~~

ex)

CREATE : createUser
READ : getUser, getUsers
UPDATE : updateUser
DELETE : deleteUser
```

### 📌 Constructor 관련 Convention

---

```java
Static Factory Method 패턴 사용

패턴 사용시, dto -> of**, entity -> create** 형식으로 작성.

ex) RequestDto -> RequestDto.of(Parameters);
ex) User -> User.create(Parameters);
```

### 📌 Exception Convention

---

```java
CustomException 생성 하여 에러 컨벤션 통일

@Getter
public class CustomException extends RuntimeException {
    private final HttpStatus status;

    public CustomException(HttpStatus status, String message) {
        super(message);
        this.status = status;
    }
}

ex) throw new CustomException(HTTPStatus, "에러 내용");

GlobalExceptionHandler에서 에러 처리
```

### 📌 Service 관련 Convention

---

```java
하나의 Service에서 구성 X
CommandService와 QueryService로 나누어
CommandService -> 쓰기 작업 (create, update, delete)
QueryService -> 읽기 작업 (read)
으로만 구성

ex) UserService를 UserCommandService, UserQueryService로 나누어 작업
```

### 📌 참조 Convention

---

```java
Repository가 아닌 Service DI
```

### 📌 ENUM Convention

---

```java
ENUM 클래스들은 common 디렉토리에서 관리
```

### 📌 TestCode Convention

---

```java
해당 기능에 대한 Service 부분 테스트 코드 작성
```

### 📌 코드 정렬 및 사용하지 않는 import 제거

---

`ctrl + alt + L(코드 정렬)`

`ctrl + alt + o(사용하지 않는 임포트 지워줌)`