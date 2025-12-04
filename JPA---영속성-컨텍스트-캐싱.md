
# 문제의 발단

```java
@DataJpaTest  
@ActiveProfiles("test")  
@RequiredArgsConstructor(onConstructor_ = @Autowired)  
@Import({PayManagementService.class, HashingServiceArgon2id.class, ReservationQueryService.class,  
    UserManagementService.class, EventManagementService.class})  
@TestInstance(TestInstance.Lifecycle.PER_CLASS)  
public class PayManagementServiceTest {  
  
	  ...
  
    @BeforeEach  
    void setUp() {  
       ...
       
       this.testReservation = this.reservationRepository.save(  
	       Reservation.reserve(this.testUser, this.testSeat)  
	   );
	   
	   ... 
    }    
    /**  
     * 예약 결제 - 유효하지 않는 사용자  
     */  
    @Test  
    void payReservation_userNotFound() {  
       ReservationRequest request = createValidReservationRequest();  
       request.setLoginId("notValid");  
       request.setPassword("notValid");
  
       assertThatThrownBy(() -> payManagementService.payReservation(request))  
          .isInstanceOf(UserNotFoundException.class);  
    }  
  
    @Test  
    void payReservation_unauthorizedUser() {  
       ReservationRequest request = createValidReservationRequest();  
       request.setLoginId(testUserLoginId);  
       request.setPassword("notValid");  
  
       assertThatThrownBy(() -> payManagementService.payReservation(request))  
          .isInstanceOf(InvalidCredentialException.class);  
    }  
  
    /**  
     * 예약 결제 - 예약 정보가 유효하지 않을때  
     */  
    @Test  
    void payReservation_invalidReservation() {  
       ReservationRequest request = createValidReservationRequest();  
       request.setReservationId(-1L);  
  
       assertThatThrownBy(() -> payManagementService.payReservation(request))  
          .isInstanceOf(ReservationNotFoundException.class);  
    }  
  
    /**  
     * 예약 결제 - 이미 결제 된 경우  
     */  
    @Test  
    void payReservation_alreadyPaid() {  
       testReservation.confirm();  
  
       assertThatThrownBy(() -> payManagementService.payReservation(validRequest))  
          .isInstanceOf(AlreadyPaidReservationException.class);  
    }  
  
    /**  
     * 예약 결제 - 이미 취소된 예약  
     */  
    @Test  
    void payReservation_cancelledReservation() {  
       testReservation.cancel();  
  
       assertThatThrownBy(() -> payManagementService.payReservation(validRequest))  
          .isInstanceOf(CancelledReservationException.class);  
    }  
  
    /**  
     * 예약 결제 - 이미 만료된 예약  
     */  
    @Test  
    void payReservation_expiredReservation() {  
       testReservation.expire();  
  
       assertThatThrownBy(() -> payManagementService.payReservation(validRequest))  
          .isInstanceOf(ExpiredReservationException.class);  
    }  
  
    /**  
     * 예약 결제 - 티켓 값이 모자랄때  
     */  
    @Test  
    void payReservation_notEnoughMoney() {  
       // event 로딩을 위해 clear 필요  
       testSeat.proceed();  
  
       ReservationRequest request = createValidReservationRequest();  
       request.setPaymentAmount(BigDecimal.valueOf(-10000));  
  
       assertThatThrownBy(() -> payManagementService.payReservation(request))  
          .isInstanceOf(InsufficientPaymentException.class);  
    }  
  
    /**  
     * 예약 결제 기본 테스트  
     */  
    @Test  
    void payReservation_success() {  
       // event 로딩을 위해 clear 필요, 좌석 상태 변경 (AVAILABLE -> RESERVED)       testSeat.proceed();  
  
       // 메서드 실행  
       payManagementService.payReservation(validRequest);  
  
       // 예약 상태 업데이트 확인  
       Reservation reservation = reservationRepository.findById(validRequest.getReservationId())  
          .orElseThrow(() -> new ReservationNotFoundException(validRequest));  
       assertThat(reservation.getStatus()).isEqualTo(Reservation.ReservationStatus.CONFIRMED);  
  
       // 좌석 상태 업데이트 확인  
       Seat updatedSeat = seatRepository.findByEvent_IdAndSeatNumber(validRequest.getEventId(),  
             validRequest.getSeatNumber())  
          .orElseThrow(  
             () -> new SeatNotFoundException(validRequest)  
          );  
       assertThat(updatedSeat.getStatus()).isEqualTo(Seat.SeatStatus.SOLD);  
    }  
}
```

위 코드의 테스트 결과는

<img width="376" height="238" alt="Screenshot 2025-12-02 at 1 58 55 PM" src="https://github.com/user-attachments/assets/456915db-9bcc-4741-88fe-b3636b55642e" />
  
즉, payReservation_success, payReservation_notEnoughMoney 가 둘다 실패.  
왜?
  
<img width="1104" height="244" alt="Screenshot 2025-12-02 at 2 01 38 PM" src="https://github.com/user-attachments/assets/59a605cd-41a3-49d1-bb14-85fea8da40cd" />  

 
Reservation 안에 있는 Event 가 null 이다.
로그가 둘 다 똑같다.


```java
public Reservation getReservation(ReservationRequest request) {  
    return reservationRepository.findById(request.getReservationId())  
       .orElseThrow(() -> new ReservationNotFoundException(request));  
}
```

Reservation 은 위와 같이 가져오는데, 
디버깅을 해보면

<img width="925" height="762" alt="Screenshot 2025-12-02 at 3 22 30 PM" src="https://github.com/user-attachments/assets/208c83d1-d5c2-4108-9c02-a9a621bd6901" />


그리고 Reservation 의 Event 관련 정의는

```java
@Entity  
@Table(name = "reservations")  
@Getter  
@Builder  
@AllArgsConstructor  
@NoArgsConstructor  
public class Reservation extends BaseEntity {  
  
	  ...
	  
    /**  
     * 예약 대상 이벤트  
     */  
    @ManyToOne(fetch = FetchType.LAZY)  
    @JoinColumn(name = "event_id", insertable = false, updatable = false)  
    private Event event;  
    
    /**  
     * 예약 대상 이벤트의 id  
     */    @Column(name = "event_id", nullable = false)  
    private Long eventId;  
    
    ...
}
```

분명 코드는 문제 없어보이는데, findById 로 가져온 reservation 에 Event, Seat 아무것도 안불러오고 있다.
나는 쿼리 문제인줄 알아서 Jpql 을 써보았다.

```java
@Query("SELECT r FROM Reservation r "
		+ "LEFT JOIN FETCH r.event "
		+ "LEFT JOIN FETCH r.seat "
		+ "WHERE r.id = :id")
Optional<Reservation> findByIdWithRelations(@Param("id") Long reservationId);
```

여전히 문제는 동일했다.

도대체 왜 그럴까??


# JPA 1차 캐시 동작

setUp 에서
```java
this.testReservation = this.reservationRepository.save(
	Reservation.reserve(this.testUser, this.testSeat)
);
```
이 부분에서 먼저 testReservation 에 User, Event, Null 이 비어진 상태로 생성이 된다.


---

지금 할게 아닌 것 같다.

한 f key column 을 따로 관리하는 전략을 쓰지 말고 (물론 나중에 최적화를 위해서 쓸 수도 있겠지만)

일단은 당장에는 원래 상태로, 그러니까 엔티티를 저장해서 id 를 가져오는 방향으로 해야겠다.


