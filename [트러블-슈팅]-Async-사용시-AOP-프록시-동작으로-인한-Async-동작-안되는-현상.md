# Async 사용시 AOP 프록시 동작으로 인한 Async 동작 안되는 현상

## 개요

공연 조회수 어뷰징 방지 기능을 구현한 후에, 단순 조회와 어뷰징 방지 로직을 구분하기 위해 **@Async**를 사용하여 로직을 분리하려 했습니다.

그러나 **@Async** 기능을 사용하여도 비동기적으로 동작하지 않는 문제를 확인할 수 있었습니다.

## 배경

```java
@Service
@RequiredArgsConstructor
public class ShowService {

    private final ShowRepository showRepository;

    private final StringRedisTemplate redisTemplate;

    // 공연 단건 조회
    public ShowDetailResponse getShow(AuthUser authUser, Long showId) {
        ShowDetailResponse response = showRepository.getShowDetailResponseById(showId)
            .orElseThrow(() -> new CustomException(NOT_FOUND, "해당 공연을 찾을 수 없습니다."));
        try {
            Integer updateViewCount = incrementViewCount(authUser, showId)
                .get(3, TimeUnit.SECONDS);

            if (updateViewCount != null) {
                response.updateViewCount(updateViewCount);
            }

        } catch (InterruptedException | ExecutionException | TimeoutException e) {
            throw new CustomException(INTERNAL_SERVER_ERROR, e.getMessage());
        }

        return response;
    }

    @Async
    @Transactional
    public CompletableFuture<Integer> incrementViewCount(AuthUser authUser, Long showId) {
        if (authUser == null) {
            return CompletableFuture.completedFuture(null);
        }

        String key = String.format(VIEW_KEY_FORMAT, showId, authUser.getId());

        try {
            String hasViewed = redisTemplate.opsForValue().get(key);

            if (hasViewed == null) {
                Show show = showRepository.findById(showId)
                    .orElseThrow(() -> new CustomException(NOT_FOUND, "해당 공연을 찾을 수 없습니다."));

                show.incrementViewCount();
                redisTemplate.opsForValue().set(key, "viewed", getSecondsUntilMidnight());

                return CompletableFuture.completedFuture(show.getViewCount());
            }

            return CompletableFuture.completedFuture(null);
        } catch (Exception e) {
            rollBackRedis(key);
            throw new CustomException(INTERNAL_SERVER_ERROR, e.getMessage());
        }
    }
}
```

위와 같이 하나의 **Class** 내부에서 **@Async** 기능을 사용하려 했습니다.

그러나 데이터 또한 예상한대로 조회수 증가가 되지 않았고, API 응답 시간 또한 개선되지 않는 문제점을 확인했습니다.

## 발단

**@Async**와 **@Transactional**이 동작하지 않는 이유는 **Spring**의 프록시 기반 **AOP** 동작 방식 때문이었습니다.

### Self-Invocation 문제

기존에 예시로 `showService.getShow()`를 호출하면 이 때 **showService**는 프록시로 동작하게 됩니다.

`Proxy.getShow()`처럼 동작하게 됩니다.

그러나 `showService.getShow()` 메서드 내부에서 같은 클래스 내부의 다른 메서드인 `incrementViewCount()` 를 호출하게 되면 이 때는 `Proxy.incrementViewCount()` 가 아닌 `this.incrementViewCount()` 형태로 동작하게 됩니다.

따라서 **Spring**의 **AOP**는 프록시를 기반으로 동작하기에 정상 작동하지 않는 결과가 나오게 되었습니다.

## 절정

위와 같은 이유로 제가 채택한 방식은 다른 **Service**로 분리해주는 방식을 선택하였습니다.

기존 `ShowService` 내부에 있던 `incrementViewCount()` 메서드를 `ShowViewService` 로 분리하여 `ShowService`에서 `ShowViewService`를 **DI** 해주어 사용해주는 방식으로 수정하였습니다.

## 결말

위의 절정 내용대로 수정해준 후 테스트 결과 정상적으로 동작하는 것을 확인할 수 있었습니다.