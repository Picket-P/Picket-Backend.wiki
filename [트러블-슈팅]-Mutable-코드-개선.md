# Mutable 코드 개선

![image (24)](https://github.com/user-attachments/assets/03efc49f-0bca-4375-ac44-b51bb69158f8)

해당 메서드는 Redis를 통하여 좌석 선점 기능을 수행하는 메서드 입니다.

메서드 수행 시 마다 successfullyLockedSeats라는 새로운 리스트를 만듭니다.

좌석 선점에 성공한다면 add하고, for 문 수행 도중 좌석 선점에 실패한다면 successfullyLockedSeats 리스트에 담겼던 seatId들을 다시 선점 취소 하기 위해서 rollback 메서드의 파리미터로 successfullyLockedSeats를 넘기는 구조입니다.

이 메서드는 매번 실행 될 때마다 빈 리스트를 만듭니다.

그리고 add 작업을 통하여 for문을 돌면서 리스트의 내용이 계속 변화하는 상태입니다.

이러한 패턴을 가져간다면 리스트의 내부 상태를 외부에서 계속 변화를 주고 있는 상태가 됩니다.

즉, 지금은 successfullyLockedSeats 리스트에 add 작업으로만 변화를 주고 있지만 후에 로직이 복잡해져 다양한 곳에서 successfullyLockedSeats 리스트에 변화를 주는 작업이 추가될 수 있습니다.

그렇게 로직이 복잡해지면 후에 successfullyLockedSeats 리스트의 상태 추적이 어려우며 매우 복잡한 디버깅 과정을 거치게 될 수 있습니다. 또한 유지보수 측면에서도 어려운 코드가 될 것입니다.

따라서 Mutable 코드가 되지 않기 위해서 다음과 같이 리팩토링 하였습니다.

```java
@Transactional
public void seatHoldingLock(Long userId, Long showId, List<Long> seatIds) {
    checkSeatLimit(showId, seatIds);

    // 1. 선점 가능한 좌석만 필터링
    List<Long> lockedSeats = seatIds.stream()
            .filter(seatId -> {
                RBucket<String> seatLock = redissonClient.getBucket(KEY_PREFIX + seatId);
                boolean success = seatLock.setIfAbsent(userId.toString(), HOLDING_DURATION);
                return success;
            })
            .collect(Collectors.toList());

    // 2. 만약 하나라도 선점 실패했다면 롤백 및 예외 발생
    if (lockedSeats.size() != seatIds.size()) {
        // 이미 선점된 좌석을 rollback
        rollback(lockedSeats);
        throw new CustomException(CONFLICT, "이미 선점된 좌석입니다.");
    }

    // 3. 좌석 상태 업데이트
    lockedSeats.forEach(seatId ->
            seatQueryService.getSeat(seatId).updateSeatStatus(SeatStatus.OCCUPIED)
    );
}
```

Stream을 이용해서 Mutable 코드가 되지 않도록 리팩토링 하였습니다.

lockedSeats 리스트는 **Stream의 filter와 collect를 통해 한 번에 새로 생성됩니다**.

lockedSeats 리스트의 크기와 파라미터로 넘어온 seatIds 리스트의 크기가 다르다면 선점하고 싶은 모든 좌석을 선점하지 못한 것으로 lockedSeats 리스트에 담긴 seatId는 다시 선점 취소하도록 합니다.

이 코드에서는 **리스트가 생성된 이후에는 add, remove와 같은 작업이 없어** Immutable(= 가변적이지 않은)코드입니다.

**리스트의 내부 값은 stream pipeline이 끝난 시점에만 결정**되고 그 이후에는 바뀌지 않기 때문입니다.

또한 좌석 상태를 업데이트하는 코드도 이전에는 for문을 돌면서 했다면,

우선 for문 밖으로 꺼내고 forEach를 이용하면서 보다 깔끔하게 lockedSeats 리스트에 담긴 seatId에 대해서 좌석 상태를 업데이트합니다.

Mutable 코드는 데이터가 자유롭게 변경될 수 있습니다.

Mutable 객체는 여러 곳에서 참조될 수 있는데, 한 곳에서 상태가 바뀌면 다른 곳에서도 그 변경이 반영됩니다. 이로 인해 개발자가 의도하지 않은 상태 변경이 발생할 수 있으며 디버깅과 유지보수에서 어려워지는 결과를 초래합니다.

따라서 Mutable 패턴의 코드 작성을 지양하는 것을 배우게 된 계기였습니다.
