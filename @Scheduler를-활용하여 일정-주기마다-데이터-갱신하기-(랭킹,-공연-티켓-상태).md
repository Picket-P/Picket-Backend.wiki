## 💬 요약 **(Summary)**

서비스에서 정기적으로 필요한 데이터 갱신 및 정리를 위해 **Spring Scheduler**를 도입합니다. 이러한 작업을 통해 사용자의 사용 경험을 개선하고, 시스템 내부 리소스 관리를 자동화하며, 운영 효율성을 높입니다.

각 항목의 주요 구현 내용은 아래와 같습니다.

### 📌 1. 인기 검색어, HOT 랭킹, 좋아요 순 랭킹 생성 (Spring Scheduler)

- **어떻게 구현할 건가요?**
    - `@Scheduler`를 활용한 정기 작업을 등록하여, **일정 주기(예: 매 30분 또는 1시간)** 마다 데이터 갱신
    - 실제 검색어 집계는 로그 기반 또는 **Redis** 기반으로 추적 후 인기 키워드를 정렬
    - `Show` 테이블에서 조회수 또는 좋아요 수를 기준으로 HOT/LIKE 랭킹 데이터를 계산 후 랭킹 테이블 및 캐시에 저장
    - 랭킹 데이터는 별도 API(`/api/v1/rankings/...`)를 통해 제공됨
- **어떤 방식으로 동작하나요?**
    - 유저가 생성한 행동 데이터(검색어, 좋아요, 조회수)를 기반으로 랭킹을 계산
    - 계산된 랭킹은 메모리 또는 **Redis**에 저장해 빠른 조회가 가능하도록 최적화

### 🔄 2. 공연, 티켓 상태 변경 (예매 시작/종료 반영)

### 📦 상태 관리 대상 요약

![](https://velog.velcdn.com/images/mk3701/post/8d18cf4d-5600-43ce-890d-4b8328d49d92/image.png)

- **공연(Show)**, **티켓(Ticket)** 은 시간 기반 상태 변화가 있으므로 `Scheduler`로 관리하는 게 적절합니다.
- **좌석(Seat)** 은 사용자 액션에 의해 상태가 바뀌므로 **Scheduler로 직접 관리하진 않지만**, 예외적 상황(예: 만료된 티켓이 좌석을 점유한 채로 방치될 경우)에 대해 정리하는 역할로는 사용될 수 있습니다.

> ✅ 따라서 공연(Show), **티켓(Ticket)**만 Scheduler로 관리할 예정입니다!
> 

---

### 🎯 구현 및 동작 원리

🎭 **공연 상태 변경 (Show Status)**

- **어떻게 구현할 건가요?**
    - 공연 시작일, 종료일을 기준으로 `@Scheduler` 작업을 통해 자동 상태 업데이트
        - 현재시간 < 예매시작일 → `RESERVATION_PENDING`
        - 예매 중 → `RESERVATION_ONGOING`
        - 예매 종료 → `RESERVATION_CLOSED`
        - 공연 중 → `PERFORMANCE_ONGOING`
        - 공연 종료 후 → `FINISHED`
- **어떤 방식으로 동작하나요?**
    - 하루 1회 이상 스케줄링으로 `ShowDate` 테이블 기준 상태 변경
        - 5분~10분에 한번씩 짧은 주기로
    - 상태 변경은 트랜잭션 내 처리되며 로그 기록

🎟️ **티켓 상태 변경 (Ticket Status)**

- **어떻게 구현할 건가요?**
    - 공연 시작일과 예매 시작일 기준으로 `@Scheduler` 작업을 통해 티켓 상태 자동 업데이트
        - 예매 시작 전 → `READY`
        - 예매 시작일 도달 시 → `OPEN`
        - 공연 시작 시점 → `CLOSED`
    - 공연 상태 `FINISHED`일 시 티켓 상태 `EXPIRED`로 변경
- **어떤 방식으로 동작하나요?**
    - 하루 1~2회 스케줄링으로 `ShowDate` 테이블에서 조건에 맞는 공연 조회 후 상태 업데이트
    - 상태 업데이트는 트랜잭션 내에서 수행하며, 변경 이력은 로그로 남김

💺 **좌석 상태 관리 (Seat Status)**

- **어떻게 구현할 건가요?**
    - 별도 스케줄링 없음 (사용자 또는 관리자 액션에 따라 상태 변경)
        - 기본 상태: `AVAILABLE`
        - 예매 시 → `RESERVED`
        - 좌석 삭제 → `DELETED`
- **어떤 방식으로 동작하나요?**
    - 예매 요청 또는 좌석 삭제 API 요청 시 즉시 상태 변경
        - 따라서 기본적으로 **Scheduler**를 사용하지는 않지만 추후 고아 상태 좌석 정리를 위해 `TICKET_EXPIRED` 시 Seat 상태 동기화 필요 시 추가 가능
    - 상태 변경은 실시간 트랜잭션으로 처리되며, 일부는 제약조건 존재 (예: 예약된 좌석은 삭제 불가)

---

## 🧩 배경 (Background)

**Spring Scheduler**는 시간 기반의 정기 작업을 자동화하기 위해 도입되었으며, **인기 검색어, HOT 랭킹, 좋아요 순 랭킹** 등 사용자의 활동 기반 데이터를 갱신하는 데 필요합니다. 또한, **공연 및 티켓의 상태**를 일정 시간 이후 자동 변경하기 위해 필요합니다.

---

## 🎯 목표 (Goals)

- `Spring Scheduler`를 통해 아래 항목들을 주기적으로 처리
    - 인기 검색어 집계 및 저장
    - HOT 쇼(조회수 기준) 랭킹 계산
    - 좋아요 순 랭킹 계산
    - 일정 조건의 티켓 상태 변경 (예: 판매 종료 등)

---

## 🚫 목표가 아닌 것 (Non-Goals)

- 랭킹 알고리즘 고도화
- 실시간 랭킹 반영
- 티켓 상태 변경에 대한 사용자 알림

---

## 📝 계획 (Plan)

### Spring Scheduler

- `@Scheduled` 어노테이션 기반으로 주기적인 작업 수행
- 대상 작업:
    - `PopularKeywordScheduler`: Redis 혹은 DB 기준으로 인기 검색어 랭킹 저장
    - `HotShowRankingScheduler`: 조회수 기준 랭킹 캐싱 (상위 N개 쇼)
    - `LikeRankingScheduler`: 좋아요 수 기준 랭킹 계산
    - `TicketStatusScheduler`: 현재 시간 기준 상태 변경 (예: 마감 상태 자동 반영)
- 필요 고려사항:
    - 트랜잭션 내 동작
    - 리소스 점유 최소화 (쿼리 최적화)
    - 작업 중복 방지 (분산 환경 대비)

---

## ⏹️ 시퀀스 다이어그램 (Sequence Diagram)

### 1. 인기 검색어 조회

![](https://velog.velcdn.com/images/mk3701/post/32e74efe-9fd5-4594-8573-27d17b427a8e/image.png)

```mermaid
sequenceDiagram
    actor Client
    participant Controller as RankingController
    participant Service as RankingService
    participant Redis as StringRedisTemplate
    participant DB as Database

    Client->>Controller: GET /api/v2/rankings/popular-keywords
    Controller->>Service: getPopularKeywords()
    Service->>Redis: range("ranking:popular_keywords", 0, -1)
    alt Redis 데이터 존재
        Redis-->>Service: JSON List
        Service->>Service: ObjectMapper.readValue(JSON, PopularKeyword)
        Service-->>Controller: List<PopularKeywordResponse>
        Controller-->>Client: 200 OK, List<PopularKeywordResponse>
    else Redis 데이터 없음
        Service->>DB: findTopKeywordsSince(now - 1 day)
        DB-->>Service: List<Object[]>
        Service->>Service: toEntity(Category, count)
        Service-->>Controller: List<PopularKeywordResponse>
        Controller-->>Client: 200 OK, List<PopularKeywordResponse>
    end

```

**1. 클라이언트 요청**

- 클라이언트가 `GET /api/v2/rankings/popular-keywords` 호출.
- `RankingController.getPopularKeywords`가 요청을 받아 `RankingService.getPopularKeywords` 호출.

**2. Redis 조회**

- `RankingService`가 Redis의 `ranking:popular_keywords` 키에서 데이터를 조회 (`range("ranking:popular_keywords", 0, -1)` -> List의 모든 요소 반환).
- 데이터가 있으면 JSON을 `PopularKeyword` 객체로 역직렬화
    - Redis에서 가져온 JSON 문자열(예: `{"category":"MUSICAL","keywordCount":100,"createdAt":"2025-04-21T10:00:00"}`)을 `PopularKeyword` 객체로 변환.

**3. 데이터베이스 폴백**

- Redis 데이터가 없거나 오류 발생 시 `SearchLogRepository.findTopKeywordsSince`로 최근 1일 간의 검색 로그를 조회.
- 결과를 `PopularKeyword`로 변환 후 응답.

**4. 응답**

- `RankingService`가 `List<PopularKeywordResponse>`를 반환.
- 컨트롤러가 HTTP 200 OK와 함께 클라이언트에 응답.

### 2. 인기 검색어 스케줄링

![](https://velog.velcdn.com/images/mk3701/post/1397acac-fcfd-4440-9bee-cf466cfb4751/image.png)

```mermaid
sequenceDiagram
    participant Scheduler as PopularKeywordScheduler
    participant Redis as StringRedisTemplate

    Scheduler->>Scheduler: updatePopularKeywords() [cron: hourly]
    Scheduler->>Redis: reverseRangeWithScores("search:keywords", 0, 9)
    Redis-->>Scheduler: Set<TypedTuple>
    Scheduler->>Scheduler: toEntity(Category, score)
    Scheduler->>Scheduler: ObjectMapper.writeValueAsString(PopularKeyword)
    Scheduler->>Redis: delete("ranking:popular_keywords")
    Scheduler->>Redis: rightPushAll("ranking:popular_keywords", JSONs)
    Scheduler->>Redis: trim("ranking:popular_keywords", -10, -1)
    Scheduler->>Redis: expire("ranking:popular_keywords", 1 hour)

```

**1. 스케줄러 실행**

- `PopularKeywordScheduler.updatePopularKeywords`가 매시간 실행 (`cron: 0 0 * * * ?`).
- `ShedLock`으로 중복 실행 방지.

**2. Redis 데이터 조회**

- `search:keywords` ZSet에서 상위 10개 카테고리 조회 (`reverseRangeWithScores`).

**3. 데이터 변환 및 저장**

- `PopularKeyword` 객체로 변환, JSON 직렬화.
- 기존 `ranking:popular_keywords` 키 삭제 후 새 데이터 저장.
- TTL 1시간 설정.

### 3. 조회수 랭킹 조회

![](https://velog.velcdn.com/images/mk3701/post/e7cc8535-6516-437e-8253-664b9e9acc77/image.png)

```mermaid
sequenceDiagram
    actor Client
    participant Controller as RankingController
    participant Service as RankingService
    participant Redis as StringRedisTemplate
    participant DB as Database

    Client->>Controller: GET /api/v2/rankings/hot-shows
    Controller->>Service: getHotShows()
    Service->>Redis: range("ranking:hot_shows", 0, -1)
    alt Redis 데이터 존재
        Redis-->>Service: JSON List
        Service->>Service: ObjectMapper.readValue(JSON, HotShow)
        Service-->>Controller: List<HotShowResponse>
        Controller-->>Client: 200 OK, List<HotShowResponse>
    else Redis 데이터 없음
        Service->>DB: findTop10ByStatusNotAndOrderByViewCountDesc(FINISHED)
        DB-->>Service: List<Show>
        Service->>Service: toEntity(id, title, viewCount, status)
        Service-->>Controller: List<HotShowResponse>
        Controller-->>Client: 200 OK, List<HotShowResponse>
    end

```

**1. 클라이언트 요청**

- 클라이언트가 `GET /api/v2/rankings/hot-shows` 호출.
- `RankingController.getHotShows`가 요청을 받아 `RankingService.getHotShows` 호출.

**2. Redis 조회**

- Redis의 `ranking:hot_shows`에서 JSON 데이터 조회.
- `HotShow` 객체로 역직렬화.

**3. 데이터베이스 폴백**

- Redis 데이터 부재 시, `ShowRepository.findTop10ByStatusNotAndOrderByViewCountDesc로 ShowStatus.FINISHED`가 아닌 상위 10개 공연 조회.
- `HotShow`로 변환.

**4. 응답**

- `List<HotShowResponse>` 반환, HTTP 200 OK.

### 4. 조회수 랭킹 스케줄러

![](https://velog.velcdn.com/images/mk3701/post/7d377ec5-1c0f-4e9c-a9de-c11d3287484e/image.png)

```mermaid
sequenceDiagram
    participant Scheduler as HotShowRankingScheduler
    participant DB as Database
    participant Redis as StringRedisTemplate

    Scheduler->>Scheduler: updateHotShowRanking() [cron: hourly]
    Scheduler->>DB: findTop10ByStatusNotAndOrderByViewCountDesc(FINISHED)
    DB-->>Scheduler: List<Show>
    Scheduler->>Scheduler: toEntity(id, title, viewCount, status)
    Scheduler->>Scheduler: ObjectMapper.writeValueAsString(HotShow)
    Scheduler->>Redis: delete("ranking:hot_shows")
    Scheduler->>Redis: rightPush("ranking:hot_shows", JSONs)
    Scheduler->>Redis: expire("ranking:hot_shows", 1 hour)

```

**1. 스케줄러 실행**

- `HotShowRankingScheduler.updateHotShowRanking`가 매시간 실행 (`cron: 0 0 * * * ?`).

**2. Redis 데이터 조회**

- `ShowRepository`에서 `ShowStatus.FINISHED` 제외, 조회수 상위 10개 공연 조회.

**3. 데이터 변환 및 저장**

- `HotShow`로 변환, JSON 직렬화.
- `ranking:hot_shows` 키 갱신, TTL 1시간.

### 5. 좋아요 랭킹 조회

![](https://velog.velcdn.com/images/mk3701/post/71b47162-b29d-4d7b-950c-d6940903a90a/image.png)

```mermaid
sequenceDiagram
    actor Client
    participant Controller as RankingController
    participant Service as RankingService
    participant Redis as StringRedisTemplate
    participant DB as Database

    Client->>Controller: GET /api/v2/rankings/like-shows
    Controller->>Service: getLikeShows()
    Service->>Redis: range("ranking:like_shows", 0, -1)
    alt Redis 데이터 존재
        Redis-->>Service: JSON List
        Service->>Service: ObjectMapper.readValue(JSON, LikeShow)
        Service-->>Controller: List<LikeShowResponse>
        Controller-->>Client: 200 OK, List<LikeShowResponse>
    else Redis 데이터 없음
        Service->>DB: findTop10ShowsByLikeCountAndStatusIn(ACTIVE_STATUSES)
        DB-->>Service: List<Object[]>
        Service->>Service: toEntity(id, title, likeCount, status)
        Service-->>Controller: List<LikeShowResponse>
        Controller-->>Client: 200 OK, List<LikeShowResponse>
    end

```

**1. 클라이언트 요청**

- `GET /api/v2/rankings/like-shows` 호출.
- `RankingController.getLikeShows`가 `RankingService.getLikeShows` 호출.

**2. Redis 조회**

- `ranking:like_shows`에서 JSON 데이터 조회, `LikeShow`로 역직렬화.

**3. 데이터베이스 폴백**

- Redis 데이터 부재 시, `LikeRepository.findTop10ShowsByLikeCountAndStatusIn`으로 활성 상태 공연(`FINISHED` 상태를 제외한 `RESERVATION_PENDING`, `RESERVATION_ONGOING`, `RESERVATION_CLOSED`, `PERFORMANCE_ONGOING`)의 좋아요 수 상위 10개 조회.
- `LikeShow`로 변환.

**4. 응답**

- `List<LikeShowResponse>` 반환, HTTP 200 OK.

### 6. 좋아요 랭킹 스케줄러

![](https://velog.velcdn.com/images/mk3701/post/a30f3aa3-b007-4a8a-aa5e-db2d4db70faa/image.png)

```mermaid
sequenceDiagram
    participant Scheduler as LikeRankingScheduler
    participant DB as Database
    participant Redis as StringRedisTemplate

    Scheduler->>Scheduler: updateLikeRanking() [cron: hourly]
    Scheduler->>DB: findTop10ShowsByLikeCountAndStatusIn(ACTIVE_STATUSES)
    DB-->>Scheduler: List<Object[]>
    Scheduler->>Scheduler: toEntity(id, title, likeCount, status)
    Scheduler->>Scheduler: ObjectMapper.writeValueAsString(LikeShow)
    Scheduler->>Redis: delete("ranking:like_shows")
    Scheduler->>Redis: rightPushAll("ranking:like_shows", JSONs)
    Scheduler->>Redis: trim("ranking:like_shows", -10, -1)
    Scheduler->>Redis: expire("ranking:like_shows", 1 hour)

```

**1. 스케줄러 실행**

- `LikeRankingScheduler.updateLikeRanking`가 매시간 실행 (`cron: 0 0 * * * ?`).

**2. Redis 데이터 조회**

- `LikeRepository`에서 `ShowStatus.FINISHED` 제외, 활성 상태 공연의 좋아요 수 상위 10개 조회.

**3. 데이터 변환 및 저장**

- `LikeShow`로 변환, JSON 직렬화.
- `ranking:like_shows` 키 갱신, TTL 1시간.

---

## ✅ API

[[Spring Scheduler](https://www.notion.so/1d42dc3ef51480c088f0e3f774105c77?pvs=21)](https://www.notion.so/1d42dc3ef51480c088f0e3f774105c77?pvs=21)

---

## 💡 이외 고려 사항들 (Other Considerations)

- 다중 서버 환경에서 작업 중복 방지를 위한 Lock 처리

---

## ⏱️ 마일스톤 (Milestones)

- ~ 4/15: 테크 스펙 피드백 및 수정
- ~ 4/17: 인기 검색어/조회수/좋아요 순 랭킹 스케줄러 개발 완료
- ~ 4/18: 티켓 상태 변경 스케줄러 적용
- ~ 4/21: QA 및 배포 준비

---
서비스에서 정기적으로 필요한 데이터 갱신 및 정리를 위해 **Spring Scheduler**를 도입합니다. 이러한 작업을 통해 사용자의 사용 경험을 개선하고, 시스템 내부 리소스 관리를 자동화하며, 운영 효율성을 높입니다.

각 항목의 주요 구현 내용은 아래와 같습니다.

### 📌 1. 인기 검색어, HOT 랭킹, 좋아요 순 랭킹 생성 (Spring Scheduler)

- **어떻게 구현할 건가요?**
    - `@Scheduler`를 활용한 정기 작업을 등록하여, **일정 주기(예: 매 30분 또는 1시간)** 마다 데이터 갱신
    - 실제 검색어 집계는 로그 기반 또는 **Redis** 기반으로 추적 후 인기 키워드를 정렬
    - `Show` 테이블에서 조회수 또는 좋아요 수를 기준으로 HOT/LIKE 랭킹 데이터를 계산 후 랭킹 테이블 및 캐시에 저장
    - 랭킹 데이터는 별도 API(`/api/v1/rankings/...`)를 통해 제공됨
- **어떤 방식으로 동작하나요?**
    - 유저가 생성한 행동 데이터(검색어, 좋아요, 조회수)를 기반으로 랭킹을 계산
    - 계산된 랭킹은 메모리 또는 **Redis**에 저장해 빠른 조회가 가능하도록 최적화

### 🔄 2. 공연, 티켓 상태 변경 (예매 시작/종료 반영)

### 📦 상태 관리 대상 요약

![](https://velog.velcdn.com/images/mk3701/post/8d18cf4d-5600-43ce-890d-4b8328d49d92/image.png)

- **공연(Show)**, **티켓(Ticket)** 은 시간 기반 상태 변화가 있으므로 `Scheduler`로 관리하는 게 적절합니다.
- **좌석(Seat)** 은 사용자 액션에 의해 상태가 바뀌므로 **Scheduler로 직접 관리하진 않지만**, 예외적 상황(예: 만료된 티켓이 좌석을 점유한 채로 방치될 경우)에 대해 정리하는 역할로는 사용될 수 있습니다.

> ✅ 따라서 공연(Show), **티켓(Ticket)**만 Scheduler로 관리할 예정입니다!
> 

---

### 🎯 구현 및 동작 원리

🎭 **공연 상태 변경 (Show Status)**

- **어떻게 구현할 건가요?**
    - 공연 시작일, 종료일을 기준으로 `@Scheduler` 작업을 통해 자동 상태 업데이트
        - 현재시간 < 예매시작일 → `RESERVATION_PENDING`
        - 예매 중 → `RESERVATION_ONGOING`
        - 예매 종료 → `RESERVATION_CLOSED`
        - 공연 중 → `PERFORMANCE_ONGOING`
        - 공연 종료 후 → `FINISHED`
- **어떤 방식으로 동작하나요?**
    - 하루 1회 이상 스케줄링으로 `ShowDate` 테이블 기준 상태 변경
        - 5분~10분에 한번씩 짧은 주기로
    - 상태 변경은 트랜잭션 내 처리되며 로그 기록

🎟️ **티켓 상태 변경 (Ticket Status)**

- **어떻게 구현할 건가요?**
    - 공연 시작일과 예매 시작일 기준으로 `@Scheduler` 작업을 통해 티켓 상태 자동 업데이트
        - 예매 시작 전 → `READY`
        - 예매 시작일 도달 시 → `OPEN`
        - 공연 시작 시점 → `CLOSED`
    - 공연 상태 `FINISHED`일 시 티켓 상태 `EXPIRED`로 변경
- **어떤 방식으로 동작하나요?**
    - 하루 1~2회 스케줄링으로 `ShowDate` 테이블에서 조건에 맞는 공연 조회 후 상태 업데이트
    - 상태 업데이트는 트랜잭션 내에서 수행하며, 변경 이력은 로그로 남김

💺 **좌석 상태 관리 (Seat Status)**

- **어떻게 구현할 건가요?**
    - 별도 스케줄링 없음 (사용자 또는 관리자 액션에 따라 상태 변경)
        - 기본 상태: `AVAILABLE`
        - 예매 시 → `RESERVED`
        - 좌석 삭제 → `DELETED`
- **어떤 방식으로 동작하나요?**
    - 예매 요청 또는 좌석 삭제 API 요청 시 즉시 상태 변경
        - 따라서 기본적으로 **Scheduler**를 사용하지는 않지만 추후 고아 상태 좌석 정리를 위해 `TICKET_EXPIRED` 시 Seat 상태 동기화 필요 시 추가 가능
    - 상태 변경은 실시간 트랜잭션으로 처리되며, 일부는 제약조건 존재 (예: 예약된 좌석은 삭제 불가)

---

## 🧩 배경 (Background)

**Spring Scheduler**는 시간 기반의 정기 작업을 자동화하기 위해 도입되었으며, **인기 검색어, HOT 랭킹, 좋아요 순 랭킹** 등 사용자의 활동 기반 데이터를 갱신하는 데 필요합니다. 또한, **공연 및 티켓의 상태**를 일정 시간 이후 자동 변경하기 위해 필요합니다.

---

## 🎯 목표 (Goals)

- `Spring Scheduler`를 통해 아래 항목들을 주기적으로 처리
    - 인기 검색어 집계 및 저장
    - HOT 쇼(조회수 기준) 랭킹 계산
    - 좋아요 순 랭킹 계산
    - 일정 조건의 티켓 상태 변경 (예: 판매 종료 등)

---

## 🚫 목표가 아닌 것 (Non-Goals)

- 랭킹 알고리즘 고도화
- 실시간 랭킹 반영
- 티켓 상태 변경에 대한 사용자 알림

---

## 📝 계획 (Plan)

### Spring Scheduler

- `@Scheduled` 어노테이션 기반으로 주기적인 작업 수행
- 대상 작업:
    - `PopularKeywordScheduler`: Redis 혹은 DB 기준으로 인기 검색어 랭킹 저장
    - `HotShowRankingScheduler`: 조회수 기준 랭킹 캐싱 (상위 N개 쇼)
    - `LikeRankingScheduler`: 좋아요 수 기준 랭킹 계산
    - `TicketStatusScheduler`: 현재 시간 기준 상태 변경 (예: 마감 상태 자동 반영)
- 필요 고려사항:
    - 트랜잭션 내 동작
    - 리소스 점유 최소화 (쿼리 최적화)
    - 작업 중복 방지 (분산 환경 대비)

---

## ⏹️ 시퀀스 다이어그램 (Sequence Diagram)

### 1. 인기 검색어 조회

![](https://velog.velcdn.com/images/mk3701/post/32e74efe-9fd5-4594-8573-27d17b427a8e/image.png)

```mermaid
sequenceDiagram
    actor Client
    participant Controller as RankingController
    participant Service as RankingService
    participant Redis as StringRedisTemplate
    participant DB as Database

    Client->>Controller: GET /api/v2/rankings/popular-keywords
    Controller->>Service: getPopularKeywords()
    Service->>Redis: range("ranking:popular_keywords", 0, -1)
    alt Redis 데이터 존재
        Redis-->>Service: JSON List
        Service->>Service: ObjectMapper.readValue(JSON, PopularKeyword)
        Service-->>Controller: List<PopularKeywordResponse>
        Controller-->>Client: 200 OK, List<PopularKeywordResponse>
    else Redis 데이터 없음
        Service->>DB: findTopKeywordsSince(now - 1 day)
        DB-->>Service: List<Object[]>
        Service->>Service: toEntity(Category, count)
        Service-->>Controller: List<PopularKeywordResponse>
        Controller-->>Client: 200 OK, List<PopularKeywordResponse>
    end

```

**1. 클라이언트 요청**

- 클라이언트가 `GET /api/v2/rankings/popular-keywords` 호출.
- `RankingController.getPopularKeywords`가 요청을 받아 `RankingService.getPopularKeywords` 호출.

**2. Redis 조회**

- `RankingService`가 Redis의 `ranking:popular_keywords` 키에서 데이터를 조회 (`range("ranking:popular_keywords", 0, -1)` -> List의 모든 요소 반환).
- 데이터가 있으면 JSON을 `PopularKeyword` 객체로 역직렬화
    - Redis에서 가져온 JSON 문자열(예: `{"category":"MUSICAL","keywordCount":100,"createdAt":"2025-04-21T10:00:00"}`)을 `PopularKeyword` 객체로 변환.

**3. 데이터베이스 폴백**

- Redis 데이터가 없거나 오류 발생 시 `SearchLogRepository.findTopKeywordsSince`로 최근 1일 간의 검색 로그를 조회.
- 결과를 `PopularKeyword`로 변환 후 응답.

**4. 응답**

- `RankingService`가 `List<PopularKeywordResponse>`를 반환.
- 컨트롤러가 HTTP 200 OK와 함께 클라이언트에 응답.

### 2. 인기 검색어 스케줄링

![](https://velog.velcdn.com/images/mk3701/post/1397acac-fcfd-4440-9bee-cf466cfb4751/image.png)

```mermaid
sequenceDiagram
    participant Scheduler as PopularKeywordScheduler
    participant Redis as StringRedisTemplate

    Scheduler->>Scheduler: updatePopularKeywords() [cron: hourly]
    Scheduler->>Redis: reverseRangeWithScores("search:keywords", 0, 9)
    Redis-->>Scheduler: Set<TypedTuple>
    Scheduler->>Scheduler: toEntity(Category, score)
    Scheduler->>Scheduler: ObjectMapper.writeValueAsString(PopularKeyword)
    Scheduler->>Redis: delete("ranking:popular_keywords")
    Scheduler->>Redis: rightPushAll("ranking:popular_keywords", JSONs)
    Scheduler->>Redis: trim("ranking:popular_keywords", -10, -1)
    Scheduler->>Redis: expire("ranking:popular_keywords", 1 hour)

```

**1. 스케줄러 실행**

- `PopularKeywordScheduler.updatePopularKeywords`가 매시간 실행 (`cron: 0 0 * * * ?`).
- `ShedLock`으로 중복 실행 방지.

**2. Redis 데이터 조회**

- `search:keywords` ZSet에서 상위 10개 카테고리 조회 (`reverseRangeWithScores`).

**3. 데이터 변환 및 저장**

- `PopularKeyword` 객체로 변환, JSON 직렬화.
- 기존 `ranking:popular_keywords` 키 삭제 후 새 데이터 저장.
- TTL 1시간 설정.

### 3. 조회수 랭킹 조회

![](https://velog.velcdn.com/images/mk3701/post/e7cc8535-6516-437e-8253-664b9e9acc77/image.png)

```mermaid
sequenceDiagram
    actor Client
    participant Controller as RankingController
    participant Service as RankingService
    participant Redis as StringRedisTemplate
    participant DB as Database

    Client->>Controller: GET /api/v2/rankings/hot-shows
    Controller->>Service: getHotShows()
    Service->>Redis: range("ranking:hot_shows", 0, -1)
    alt Redis 데이터 존재
        Redis-->>Service: JSON List
        Service->>Service: ObjectMapper.readValue(JSON, HotShow)
        Service-->>Controller: List<HotShowResponse>
        Controller-->>Client: 200 OK, List<HotShowResponse>
    else Redis 데이터 없음
        Service->>DB: findTop10ByStatusNotAndOrderByViewCountDesc(FINISHED)
        DB-->>Service: List<Show>
        Service->>Service: toEntity(id, title, viewCount, status)
        Service-->>Controller: List<HotShowResponse>
        Controller-->>Client: 200 OK, List<HotShowResponse>
    end

```

**1. 클라이언트 요청**

- 클라이언트가 `GET /api/v2/rankings/hot-shows` 호출.
- `RankingController.getHotShows`가 요청을 받아 `RankingService.getHotShows` 호출.

**2. Redis 조회**

- Redis의 `ranking:hot_shows`에서 JSON 데이터 조회.
- `HotShow` 객체로 역직렬화.

**3. 데이터베이스 폴백**

- Redis 데이터 부재 시, `ShowRepository.findTop10ByStatusNotAndOrderByViewCountDesc로 ShowStatus.FINISHED`가 아닌 상위 10개 공연 조회.
- `HotShow`로 변환.

**4. 응답**

- `List<HotShowResponse>` 반환, HTTP 200 OK.

### 4. 조회수 랭킹 스케줄러

![](https://velog.velcdn.com/images/mk3701/post/7d377ec5-1c0f-4e9c-a9de-c11d3287484e/image.png)

```mermaid
sequenceDiagram
    participant Scheduler as HotShowRankingScheduler
    participant DB as Database
    participant Redis as StringRedisTemplate

    Scheduler->>Scheduler: updateHotShowRanking() [cron: hourly]
    Scheduler->>DB: findTop10ByStatusNotAndOrderByViewCountDesc(FINISHED)
    DB-->>Scheduler: List<Show>
    Scheduler->>Scheduler: toEntity(id, title, viewCount, status)
    Scheduler->>Scheduler: ObjectMapper.writeValueAsString(HotShow)
    Scheduler->>Redis: delete("ranking:hot_shows")
    Scheduler->>Redis: rightPush("ranking:hot_shows", JSONs)
    Scheduler->>Redis: expire("ranking:hot_shows", 1 hour)

```

**1. 스케줄러 실행**

- `HotShowRankingScheduler.updateHotShowRanking`가 매시간 실행 (`cron: 0 0 * * * ?`).

**2. Redis 데이터 조회**

- `ShowRepository`에서 `ShowStatus.FINISHED` 제외, 조회수 상위 10개 공연 조회.

**3. 데이터 변환 및 저장**

- `HotShow`로 변환, JSON 직렬화.
- `ranking:hot_shows` 키 갱신, TTL 1시간.

### 5. 좋아요 랭킹 조회

![](https://velog.velcdn.com/images/mk3701/post/71b47162-b29d-4d7b-950c-d6940903a90a/image.png)

```mermaid
sequenceDiagram
    actor Client
    participant Controller as RankingController
    participant Service as RankingService
    participant Redis as StringRedisTemplate
    participant DB as Database

    Client->>Controller: GET /api/v2/rankings/like-shows
    Controller->>Service: getLikeShows()
    Service->>Redis: range("ranking:like_shows", 0, -1)
    alt Redis 데이터 존재
        Redis-->>Service: JSON List
        Service->>Service: ObjectMapper.readValue(JSON, LikeShow)
        Service-->>Controller: List<LikeShowResponse>
        Controller-->>Client: 200 OK, List<LikeShowResponse>
    else Redis 데이터 없음
        Service->>DB: findTop10ShowsByLikeCountAndStatusIn(ACTIVE_STATUSES)
        DB-->>Service: List<Object[]>
        Service->>Service: toEntity(id, title, likeCount, status)
        Service-->>Controller: List<LikeShowResponse>
        Controller-->>Client: 200 OK, List<LikeShowResponse>
    end

```

**1. 클라이언트 요청**

- `GET /api/v2/rankings/like-shows` 호출.
- `RankingController.getLikeShows`가 `RankingService.getLikeShows` 호출.

**2. Redis 조회**

- `ranking:like_shows`에서 JSON 데이터 조회, `LikeShow`로 역직렬화.

**3. 데이터베이스 폴백**

- Redis 데이터 부재 시, `LikeRepository.findTop10ShowsByLikeCountAndStatusIn`으로 활성 상태 공연(`FINISHED` 상태를 제외한 `RESERVATION_PENDING`, `RESERVATION_ONGOING`, `RESERVATION_CLOSED`, `PERFORMANCE_ONGOING`)의 좋아요 수 상위 10개 조회.
- `LikeShow`로 변환.

**4. 응답**

- `List<LikeShowResponse>` 반환, HTTP 200 OK.

### 6. 좋아요 랭킹 스케줄러

![](https://velog.velcdn.com/images/mk3701/post/a30f3aa3-b007-4a8a-aa5e-db2d4db70faa/image.png)

```mermaid
sequenceDiagram
    participant Scheduler as LikeRankingScheduler
    participant DB as Database
    participant Redis as StringRedisTemplate

    Scheduler->>Scheduler: updateLikeRanking() [cron: hourly]
    Scheduler->>DB: findTop10ShowsByLikeCountAndStatusIn(ACTIVE_STATUSES)
    DB-->>Scheduler: List<Object[]>
    Scheduler->>Scheduler: toEntity(id, title, likeCount, status)
    Scheduler->>Scheduler: ObjectMapper.writeValueAsString(LikeShow)
    Scheduler->>Redis: delete("ranking:like_shows")
    Scheduler->>Redis: rightPushAll("ranking:like_shows", JSONs)
    Scheduler->>Redis: trim("ranking:like_shows", -10, -1)
    Scheduler->>Redis: expire("ranking:like_shows", 1 hour)

```

**1. 스케줄러 실행**

- `LikeRankingScheduler.updateLikeRanking`가 매시간 실행 (`cron: 0 0 * * * ?`).

**2. Redis 데이터 조회**

- `LikeRepository`에서 `ShowStatus.FINISHED` 제외, 활성 상태 공연의 좋아요 수 상위 10개 조회.

**3. 데이터 변환 및 저장**

- `LikeShow`로 변환, JSON 직렬화.
- `ranking:like_shows` 키 갱신, TTL 1시간.

---

## ✅ API

[[Spring Scheduler](https://www.notion.so/1d42dc3ef51480c088f0e3f774105c77?pvs=21)](https://www.notion.so/1d42dc3ef51480c088f0e3f774105c77?pvs=21)

---

## 💡 이외 고려 사항들 (Other Considerations)

- 다중 서버 환경에서 작업 중복 방지를 위한 Lock 처리

---

## ⏱️ 마일스톤 (Milestones)

- ~ 4/15: 테크 스펙 피드백 및 수정
- ~ 4/17: 인기 검색어/조회수/좋아요 순 랭킹 스케줄러 개발 완료
- ~ 4/18: 티켓 상태 변경 스케줄러 적용
- ~ 4/21: QA 및 배포 준비

---