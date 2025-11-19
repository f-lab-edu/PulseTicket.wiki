## JPA 리턴 객체 순환 참조 문제


```java
@GetMapping("inquiryUserReservations")  
public List<Reservation> inquiryUserReservations(@ModelAttribute ReservationBookingRequest request) {  
    return reservationQueryService.inquiryUserReservations(request);  
```

```java
public List<Reservation> inquiryUserReservations(ReservationBookingRequest request) {  
    return reservationRepository.findByUser_LoginId(request.getLoginId());  
}
```

```java
public interface ReservationRepository extends JpaRepository<Reservation, Long> {  
    List<Reservation> findByUser_LoginId(String loginId);  
}
```

```java
/**  
 * 예약 정보를 관리하는 엔티티  
 */  
public class Reservation extends BaseEntity {  
  ...
    /**  
     * 예약한 사용자  
     */  
    @ManyToOne(fetch = FetchType.LAZY)  
    @JoinColumn(name = "user_id", nullable = false)  
    private User user;  
  
    ...
```

```java
public class User extends BaseEntity {  
  
	  ...
  
    /**  
     * 사용자의 예약 목록  
     */  
    @Builder.Default  
    @OneToMany(mappedBy = "user")  
    private List<Reservation> reservations = new ArrayList<>();  
}
```

http://localhost:8080/api/reservation/query/inquiryUserReservations?loginId=testUser
로 postman 으로 테스트해보니 다음과 같은 결과가 나왔다.

<img width="875" height="543" alt="Screenshot 2025-11-20 at 5 00 15 AM" src="https://github.com/user-attachments/assets/b0b12daf-c680-44d5-9f76-46147085ecb3" />

맨처음에 Resevation 이 리턴되다가, Reservation 에 해당하는 User 가 리턴됬다가,
그다음 User 에 해당하는 Reservation 이 리턴됬다가...




