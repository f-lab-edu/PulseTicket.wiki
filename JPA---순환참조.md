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

`http://localhost:8080/api/reservation/query/inquiryUserReservations?loginId=testUser`
로 postman 으로 테스트해보니 다음과 같은 결과가 나왔다.

<img width="875" height="543" alt="Screenshot 2025-11-20 at 5 00 15 AM" src="https://github.com/user-attachments/assets/b0b12daf-c680-44d5-9f76-46147085ecb3" />

맨처음에 Resevation 이 리턴되다가, Reservation 에 해당하는 User 가 리턴됬다가,  
그다음 User 에 해당하는 Reservation 이 리턴됬다가...  

### 원인

양방향 관계 데이터가 직렬화 과정에서 문제가 발생함. 

@RestController -> 엔드포인트에서 리턴시 HttpMessageConverter , 즉 Jackson 의 ObjectMapper 가  
해당 리턴값을 직렬화할때

Reservation -> Reservation의 모든 필드를 조회 -> Reservation.user 발견 -> Reservation.User 필드 조회  
-> Reservation.user 의 List<Reservation> 확인 -> 다시 user 의 Reservation 데이터 요구  

Lazy Fetching 설정이 되어 있기때문에 JPA 에서는 한번에 모든 데이터를 불러오지 않는다.  
일단은 List<Reservation> 데이터만 가져오고, 각 Reservation 의 User 데이터들은 프록시 객체로 실제 데이터가 들어있지 않다.  

하지만 ObjectMapper 가 직렬화를 수행할때 JPA 가 그제서야 User 데이터를 DB 로부터 가져오게 되며, 이것이 반복되어  
순환되어 조회되는 것.

만약 Lazy Fetch 가 아니고 Eager Fetch 이더라도 메모리 상으로는 관계가 순환하여 객체가 무한대로 생성되지 않고 (데이터를 계속 불러오지 않고)  
서로가 서로를 참조하는 형태가 되지만

직렬화 순간에 문제가 발생하게 되는 것. 

즉 자바 메모리 상에서는 순환 구조가 가능하지만 Jackson 에서는 불가능하다는 것.

### 해결 방법

#### 방법 1 : @JsonManagedReference / @JsonBackReference
-> 근데 이 방법은 Reservation 리턴시 user 필드가 json 에 포함되지 않음.
나중에 user 정보가 필요할 수 있으므로 다른 방법이 나을 것 같다.

#### 방법 2 : @JsonIgnore
한쪽 방향의 직렬화를 무시한다. 

```java
// User.java
@Entity
public class User extends BaseEntity {
    @OneToMany(mappedBy = "user")
    @JsonIgnore  // 이 필드는 JSON으로 변환되지 않음
    private List<Reservation> reservations = new ArrayList<>();
}
```
근데 이러면 나중에 User Repository 에서 Reservation 을 못가져오니 이것도 의미가 없다.

#### 방법3 : DTO 패턴 사용 

엔티티를 직접 리턴하지 않고 DTO 를 새로 만든다음   
JPA 에서 불러온 List<reservation> 를 가지고 그걸 DTO 로 변환하면  
순환이 거기서 끝나버린다. 

또 이 방법은 필요한 데이터만 가져올 수가 있다.  

이 방법이 제일 좋은 것 같다.





