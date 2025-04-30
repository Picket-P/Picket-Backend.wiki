## 배경

Picket의 **랭킹 시스템**을 구현할 때, 반환 타입을 `List<Object[]>`를 사용했습니다. 예를 들어 `RankingService`의 `getPopularKeywords` 메서드에서 아래 코드를 사용했습니다.

```java
List<Object[]> topKeywords = searchLogRepository.findTopKeywordsSince(LocalDateTime.now().minusDays(1));
List<PopularKeywordResponse> fallbackKeywords = topKeywords.stream()
                    .map(row -> PopularKeyword.create(
                            (Category) row[0],
                            (Long) row[1],
                            LocalDateTime.now()
                    ))
                    .map(PopularKeywordResponse::of)
                    .toList();
```

이 코드에서 `searchLogRepository.findTopKeywordsSince`는 최근 1일 동안의 상위 키워드(카테고리와 검색 횟수)를 조회합니다. 반환 타입이 `List<Object[]>`인데, 각 `Object[]`는 `[Category, Long]` 형태로 키워드와 횟수를 담습니다. `[Category.MUSICAL, 100L]`

<br>

처음 구현할 때 `Object[]`를 사용한 이유는 다음과 같습니다.

Spring Data JPA에서 `@Query`로 커스텀 쿼리를 작성할 때, `SELECT category, COUNT(*) FROM SearchLog` 같은 쿼리는 여러 필드(카테고리, 횟수)를 반환합니다. 그리고 Spring Data JPA에서 `@Query`로 복합 데이터를 반환할 때 DTO나 엔티티로 매핑하지 않으면 기본적으로 `Object[]`로 반환합니다. 초기엔 쿼리 결과가 간단해서 `Object[]`를 그대로 받아서 처리하는게 간단해 보였습니다. 별도의 DTO 클래스를 만들지 않고 빠르게 구현할 수도 있었습니다. 게다가 당시엔 쿼리 결과 구조가 바뀔 가능성이 낮다고 판단했습니다. 

<br>


## 문제

하지만 `Object[]`는 요즘 많이 안 쓰이는 추세입니다. 이유는 현대 Java와 Spring Boot에서 `Object[]`의 단점이 두드러지기 때문입니다. `Object[]`의 단점은 다음과 같습니다. 

- **타입 안정성 부족**: `Object[]`는 컴파일 타임에 타입을 보장하지 않습니다. `row[0]`이 `Category`인지, `row[1]`이 `Long`인지 런타임에 캐스팅해야 해서 `ClassCastException` 위험이 있습니다. 예를 들어, 쿼리 결과가 바뀌면 코드가 깨질 수 있습니다.
- **가독성 문제**: 배열의 각 인덱스가 어떤 필드를 의미하는지 코드 상에서 명확하지 않아 코드 가독성과 유지보수가 어렵습니다. 예를 들어 `row[0]`, `row[1]`은 필드 이름이 없어서 코드가 직관적이지 않습니다. `category`, `count` 같은 명시적 이름이 있으면 읽기 쉬운데, `Object[]`는 인덱스로 접근해야 해서 가독성이 떨어집니다.
- **사용시 불편함**: 배열 요소에 접근할 때마다 인덱스를 사용하고 타입 캐스팅을 해야 합니다.
- **유지보수 어려움**: 쿼리에 새 필드가 추가되면 인덱스를 수정해야 해서 유지보수가 어렵습니다. 즉, 쿼리 결과 순서가 변경되면 배열 인덱스도 바뀌므로 코드 전체를 수정해야 합니다.

<br>


## 해결

따라서 이러한 `Object[]`의 단점으로 `Object[]`를 제거하고 `DTO` 클래스를 추가하였습니다.

```java
@Getter
public class KeywordCount {
    private final String keyword;
    private final Long count;
    
    private KeywordCount (String keyword, Long count) {
        this.keyword = keyword;
        this.count = count;
    }
    
    public static create(String keyword, Long count) {
	    return new KeywordCount(keyword, count);
    }
}
```

```java
List<KeywordCount> topKeywords = searchLogRepository.findTopKeywordsSince(LocalDateTime.now().minusDays(1));
List<PopularKeywordResponse> fallbackKeywords = topKeywords.stream()
    .map(dto -> PopularKeyword.create(
        dto.category(),
        dto.count(),
        LocalDateTime.now()
    ))
    .map(PopularKeywordResponse::of)
    .toList();
```

```java
@Query("SELECT new com.example.picket.domain.ranking.dto.KeywordCountDto(sl.category, COUNT(sl) as count) " +
       "FROM SearchLog sl " +
       "WHERE sl.createdAt >= :since " +
       "GROUP BY sl.category " +
       "ORDER BY count DESC")
List<KeywordCount> findTopKeywordsSince(@Param("since") LocalDateTime since);
```

<br>


## 결과

`Object[]` 배열 대신 `DTO`를 도입하여 타입 안정성을 확보하고, 코드 가독성을 높이며, 유지보수를 간편하게 만들었습니다. Spring Data JPA와 같은 최신 프레임워크는 쿼리 결과를 안전하고 효율적으로 매핑하는 기능을 제공하므로, 이를 적극 활용하는 것이 유용하다는 점을 알게 되었습니다.