# DeadLock 해결하기

# 문제 상황

MVP 기능 구현 중 티켓을 예매하는 기능의 메서드 개발을 진행하고 있었습니다.

개발을 완료하고 동시성 문제를 테스트 하던 중 데드락이 발생했습니다.

![image (14)](https://github.com/user-attachments/assets/9c5261c9-d46e-4e10-a02a-005b9a124148)

예매 트랜잭션 안에서 show_dates 테이블의 availableSeatCount와 reservedSeatCount를 업데이트 하는 순간에 데드락이 발생된 것으로 보였습니다.

# 해결 과정

데드락이 왜 발생하였는지 테스트 해보기 위해서 1개의 스레드로 예매 메서드를 실행하는 시나리오, 2개의 스레드로 예매 메서드를 실행하는 시나리오로 구분 지어 테스트 해보았습니다.

![image (15)](https://github.com/user-attachments/assets/7345e203-71a6-4079-8e92-c0fbd0932fb9)

한 개의 스레드에선 문제 없이 동작하였으며 각각의 쿼리마다 DB에 어떻게 Lock이 걸리는지 그림을 그리면서 파악해 나갔습니다.

![image (16)](https://github.com/user-attachments/assets/7cf897e0-6bfb-4530-8a13-c1bbf251999b)

2개의 스레드로 실행하는 테스트에서 어떻게 DeadLock이 발생하였는지 발견할 수 있었습니다.

Thread B는 Thread A의 show_date_id=1인 레코드의 쓰기 Lock이 풀리길 대기하고, Thread A는 Thread B의 seat_id=1인 레코드의 읽기 Lock이 풀리길 대기하면서 "순환대기" 조건을 충족시켜버립니다.

 따라서 데드락이 일어나는 4가지 조건을 모두 만족시켜서 데드락이 발생하였던 것입니다.

이 문제를 해결하기 위해서 update를 먼저하고 insert를 나중에 실행시키는 방향으로 계획했습니다.

insert 시 부모테이블의 레코드에 읽기 락을 걸기 때문에 insert 쿼리 수행을 뒤로 미루어서 순환대기 조건을 방지하였습니다.

하지만 JPA의 쓰기지연 저장소에서 쿼리 실행 순서는 다음과 같습니다.

1. Inserts, in the order they were performed
2. Updates
3. Deletion of collection elements
4. Insertion of collection elements
5. Deletes, in the order they were performed

insert쿼리를 update쿼리보다 뒤로 실행하려해도 그렇게 할 수 없게 되어버리는 것입니다.

따라서 update 쿼리를 먼저 실행시켜 주기 위해

update 동작을 하는 함수를 실행 후 바로 flush()를 실행했습니다.

flush()를 실행하면 변경감지를 바로 실행하고 생겨난 update 쿼리를 바로 DB에 보냅니다.

결과적으로 update 쿼리를 먼저 실행하고 insert 쿼리를 나중에 실행할 수 있었습니다.

```java
@Service
@RequiredArgsConstructor
public class TicketCommandService {

	...
	private final EntityManager em; //엔티티 매니저 의존성 주입
	...
    
    @Transactional
    public Ticket createTicketV1(Long userId, UserRole userRole, Long seatId) {

        Seat foundSeat = getSeat(seatId); // SELECT seat, show_date, show 
        Show foundShow = foundSeat.getShowDate().getShow();
        User foundUser = getUser(userId); // user 조회
        BigDecimal foundPrice = foundSeat.getPrice();
        ShowDate foundShowDate = foundSeat.getShowDate();

        validateSeat(foundSeat); // 좌석 검증

        foundShowDate.updateCountOnBooking(1); // UPDATE show_date

        foundSeat.updateSeatStatus(SeatStatus.RESERVED); // UPDATE seat

        em.flush(); // UPDATE 쿼리 먼저 반영하기 위해서

        Ticket ticket = Ticket.toEntity(foundUser, foundShow, foundSeat, foundPrice, TicketStatus.TICKET_CREATED); 

        ticketRepository.save(ticket); // INSERT ticket

        return ticket;

    }
}
```

결과적으로 다음과 같이 데드락 발생을 해결하고 2개의 스레드로 코드를 실행 시 2개의 스레드 모두 티켓을 생성할 수 있었습니다.
![image (17)](https://github.com/user-attachments/assets/d7ee9369-ea03-465a-9454-56148a815f92)
![image (18)](https://github.com/user-attachments/assets/699bec33-166a-4f1e-9f72-fd29425d52e3)

