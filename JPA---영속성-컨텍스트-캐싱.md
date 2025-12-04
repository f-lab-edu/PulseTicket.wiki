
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


이 코드는 이 문제를 살펴볼 테스트코드인데, 나중에 차근차근 이해해야겠다.

```java
/**
 * JPA 1차 캐시 동작 증명 테스트
 * Reservation.reserve()로 생성한 엔티티는 user, seat, event가 NULL인 상태로 영속화됨
 * findById()로 FETCH JOIN을 해도 1차 캐시 때문에 NULL 상태 유지됨
 * EntityManager.clear() 후에는 제대로 로드됨
 */
@DataJpaTest
@ActiveProfiles("test")
@EntityScan("personnel.jupitorsendsme.pulseticket.entity")
@EnableJpaRepositories("personnel.jupitorsendsme.pulseticket.repository")
@RequiredArgsConstructor(onConstructor_ = @Autowired)
public class ReservationFirstLevelCacheTest {

	private final UserRepository userRepository;
	private final EventRepository eventRepository;
	private final SeatRepository seatRepository;
	private final ReservationRepository reservationRepository;
	private final EntityManager entityManager;

	private User testUser;
	private Event testEvent;
	private Seat testSeat;
	private Long savedReservationId;

	@BeforeEach
	void setUp() {
		// 테스트 데이터 초기화
		reservationRepository.deleteAll();
		seatRepository.deleteAll();
		eventRepository.deleteAll();
		userRepository.deleteAll();

		// 테스트 사용자 생성
		testUser = userRepository.save(
			User.builder()
				.loginId("test-user")
				.passwordHash("test-hash")
				.build()
		);

		// 테스트 이벤트 생성
		testEvent = eventRepository.save(
			Event.builder()
				.name("Test Event")
				.totalSeats(10)
				.ticketPrice(BigDecimal.valueOf(50000))
				.build()
		);

		// 테스트 좌석 생성
		testSeat = seatRepository.save(
			Seat.builder()
				.event(testEvent)
				.eventId(testEvent.getId())
				.seatNumber(1)
				.status(Seat.SeatStatus.AVAILABLE)
				.build()
		);
	}

	@Test
	@DisplayName("1차 캐시 문제 증명: save() 후 findById()로 조회해도 연관관계 NULL")
	void testFirstLevelCache_RelationsAreNull() {
		// Reservation 생성 및 저장 (user, seat, event는 NULL로 저장됨)
		Reservation reservation = Reservation.reserve(testUser, testSeat);

		// 저장 전 상태 확인
		assertThat(reservation.getUser()).isNull();
		assertThat(reservation.getEvent()).isNull();
		assertThat(reservation.getSeat()).isNull();

		// 저장
		Reservation savedReservation = reservationRepository.save(reservation);
		savedReservationId = savedReservation.getId();

		// 저장 후에도 user, seat, event는 NULL
		assertThat(savedReservation.getId()).isNotNull();
		assertThat(savedReservation.getUser()).isNull();
		assertThat(savedReservation.getEvent()).isNull();
		assertThat(savedReservation.getSeat()).isNull();

		System.out.println("\n========== FETCH JOIN 쿼리 실행 예정 ==========");

		// FETCH JOIN으로 조회
		Reservation foundReservation = reservationRepository.findById(savedReservationId)
			.orElseThrow();

		System.out.println("========== FETCH JOIN 쿼리 실행 완료 ==========\n");

		// 1차 캐시 때문에 여전히 NULL!
		assertThat(foundReservation.getId()).isEqualTo(savedReservationId);
		assertThat(foundReservation.getUser()).as("1차 캐시 때문에 user는 여전히 NULL").isNull();
		assertThat(foundReservation.getEvent()).as("1차 캐시 때문에 event는 여전히 NULL").isNull();
		assertThat(foundReservation.getSeat()).as("1차 캐시 때문에 seat는 여전히 NULL").isNull();

		// FK는 제대로 저장됨
		assertThat(foundReservation.getUserId()).isEqualTo(testUser.getId());
		assertThat(foundReservation.getEventId()).isEqualTo(testEvent.getId());
		assertThat(foundReservation.getSeatId()).isEqualTo(testSeat.getId());
	}

	@Test
	@DisplayName("1차 캐시 clear() 후 조회하면 연관관계 제대로 로드됨")
	void testFirstLevelCache_RelationsLoadedAfterClear() {
		// Reservation 생성 및 저장
		Reservation reservation = Reservation.reserve(testUser, testSeat);
		Reservation savedReservation = reservationRepository.save(reservation);
		savedReservationId = savedReservation.getId();

		// 저장 직후에는 NULL
		assertThat(savedReservation.getEvent()).isNull();
		assertThat(savedReservation.getSeat()).isNull();

		System.out.println("\n========== EntityManager.clear() 실행 ==========");

		// 1차 캐시 비우기
		entityManager.clear();

		System.out.println("========== FETCH JOIN 쿼리 실행 예정 ==========");

		// 다시 조회
		Reservation foundReservation = reservationRepository.findById(savedReservationId)
			.orElseThrow();

		System.out.println("========== FETCH JOIN 쿼리 실행 완료 ==========\n");

		// clear() 후에는 제대로 로드됨!
		assertThat(foundReservation.getId()).isEqualTo(savedReservationId);
		assertThat(foundReservation.getUser()).as("clear() 후에는 user가 로드됨").isNotNull();
		assertThat(foundReservation.getEvent()).as("clear() 후에는 event가 로드됨").isNotNull();
		assertThat(foundReservation.getSeat()).as("clear() 후에는 seat가 로드됨").isNotNull();

		// 실제 값도 확인
		assertThat(foundReservation.getUser().getId()).isEqualTo(testUser.getId());
		assertThat(foundReservation.getEvent().getId()).isEqualTo(testEvent.getId());
		assertThat(foundReservation.getSeat().getId()).isEqualTo(testSeat.getId());
		assertThat(foundReservation.getEvent().getName()).isEqualTo("Test Event");
	}

	@Test
	@DisplayName("ID 필드는 save() 후 즉시 업데이트되는 이유: 미초기화 상태였기 때문")
	void testIdField_UpdatedImmediatelyAfterSave() {
		// Reservation 생성 (id는 null이지만 "미초기화" 상태)
		Reservation reservation = Reservation.reserve(testUser, testSeat);

		// 저장 전 ID는 NULL
		assertThat(reservation.getId()).isNull();

		// 저장
		Reservation savedReservation = reservationRepository.save(reservation);

		// 저장 후 ID는 즉시 업데이트됨 (같은 객체 인스턴스)
		assertThat(savedReservation.getId()).isNotNull();
		assertThat(reservation.getId()).as("같은 객체 인스턴스이므로 원본 객체의 ID도 업데이트됨")
			.isEqualTo(savedReservation.getId());

		// 하지만 연관관계는 여전히 NULL (명시적으로 NULL로 초기화되었기 때문)
		assertThat(savedReservation.getEvent()).isNull();
		assertThat(savedReservation.getSeat()).isNull();
	}

	@Test
	@DisplayName("같은 트랜잭션 내에서 여러 번 조회해도 같은 인스턴스 반환 (1차 캐시 동작)")
	void testFirstLevelCache_SameInstanceReturned() {
		// Reservation 생성 및 저장
		Reservation reservation = Reservation.reserve(testUser, testSeat);
		reservationRepository.save(reservation);
		savedReservationId = reservation.getId();

		// 첫 번째 조회
		Reservation first = reservationRepository.findById(savedReservationId)
			.orElseThrow();

		// 두 번째 조회
		Reservation second = reservationRepository.findById(savedReservationId)
			.orElseThrow();

		// 같은 인스턴스 반환 (1차 캐시)
		assertThat(first).isSameAs(second);
		assertThat(first.getEvent()).isNull();
		assertThat(second.getEvent()).isNull();

		// clear() 후 조회
		entityManager.clear();
		Reservation third = reservationRepository.findById(savedReservationId)
			.orElseThrow();

		// 다른 인스턴스이며, 연관관계가 제대로 로드됨
		assertThat(first).isNotSameAs(third);
		assertThat(third.getEvent()).isNotNull();
		assertThat(third.getSeat()).isNotNull();
	}
}
```


어쨌든 이 일의 발단은 어떤 엔티티가 다른 엔티티를 멤버로 가져서 참조할때,
그 엔티티의 id 를 불러올때 쿼리가 생기느냐 였다.

근데 프록시에서 id 자체만 가져오는 건 따로 select 문이 생성되지 않았다. 테스트 결과.
테스트 코드는 다음과 같다.

```java
@DataJpaTest
@ActiveProfiles("test")
@RequiredArgsConstructor(onConstructor_ = @Autowired)
public class ProxyTest {

	private final TestEntityManager entityManager;
	private final EventRepository eventRepository;
	private final SeatRepository seatRepository;

	/**
	 * getId() 호출 시 프록시가 초기화되는지 확인
	 */
	@Test
	void testProxyGetId() {
		// 준비
		Event event = eventRepository.save(Event.builder()
			.name("Test Event")
			.totalSeats(10)
			.ticketPrice(BigDecimal.valueOf(10000))
			.build());

		Seat seat = seatRepository.save(Seat.builder()
			.event(event)
			.seatNumber(1)
			.build());

		entityManager.flush();
		entityManager.clear();

		// 실행
		Seat foundSeat = seatRepository.findById(seat.getId()).get();

		System.out.println("=== Seat 조회 완료 ===");
		System.out.println("Event 프록시 클래스: " + foundSeat.getEvent().getClass());

		System.out.println("=== getId() 호출 시작 ===");
		Long eventId = foundSeat.getEvent().getId();
		System.out.println("=== getId() 호출 완료 ===");
		System.out.println("Event ID: " + eventId);
		System.out.println("=== getTotalSeats() 호출 시작 ===");
		foundSeat.getEvent().getTotalSeats();
		System.out.println("=== getTotalSeats() 호출 완료 ===");

		assertThat(eventId).isEqualTo(event.getId());
	}
}


```

실행 결과를 보면

<img width="828" height="616" alt="Screenshot 2025-12-04 at 11 45 21 AM" src="https://github.com/user-attachments/assets/3b38b7cb-e776-4df3-ac77-ac089800becf" />

그렇다. getId 만 하면 호출이 안된다.
그러니까 내가 맨처음에 걱정한 성능 걱정은 적어도 이 부분에서는 안해도 되는 것이었다...


