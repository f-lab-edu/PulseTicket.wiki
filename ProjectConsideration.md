### 내 프로젝트에 세션이 필요할까?

내 프로젝트는 REST API 기반으로 , 즉 stateless 하게 가자.  
짧은 순간에 request 가 몰릴때 처리하는 방법은 서버 인스턴스를 늘리는 방법이 있으며,  
이는 나중에 kubernetes 로 사용해야 하고   
이때 stateless 해야 여러 요청을 서로 다른 서버가 처리할 수 있음.  


### PostgreSQL MVCC ?
PostgreSQL 이 MVCC 때문에 동시성에 강하다던데  
MVCC 는 무엇이길래?


### DB - User Table 의 id에 BIGSERIAL 을 쓴 이유
| 관점 | BIGSERIAL | UUIDv4 | UUIDv7 |
|------|-----------|--------|---------|
| 성능 (INSERT) | 빠름 | 느림 (-2.5%) | 비슷 |
| 저장소 | 8 bytes | 16 bytes | 16 bytes |
| 인덱싱 효율 | 최고 (sequential) | 최악 (random scatter) | 최고 (temporal ordering) |
| 분산 시스템 | 어려움 (중앙 조정 필요) | 쉬움 (collision 확률 무시) | 쉬움 |
| 범위 (고갈 시간) | 175년+ | 거의 무한 | 거아 무한 |  

BIGSERIAL 의 경우 단일 primary database에서 centralized sequence로 관리되므로 충돌 없이 최고 성능을 제공하기 때문.
UUIDv7 의 경우 충돌에서 완전히 자유로워지지만 replica DB 를 쓰지 않는 환경에서는 쓰는게 무의미하다.

### 좌석 예약 및 조회
   좌석 예약 컨트롤러 따로  
   좌석 조회 컨트롤러 따로  -> SOLID !! Segregation of Concern !


### Reservation 이 expired 되면서 seats 가 availble 하게 업데이트 할때의 방법

1. Redis TTL 자동 만료   
2. Spring Scheduler  
3. Lazy Expiration  
  -> 좌석 조회시






