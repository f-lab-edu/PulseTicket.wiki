
## USERS
| 컬럼명        | 데이터 타입                       | 설명                       |
|---------------|-----------------------------------|----------------------------|
| id            | BIGSERIAL PK                      | 사용자 고유 식별자         |
| username      | VARCHAR(50) UNIQUE NOT NULL       | REST API 인증용 로그인명   |
| password_hash | VARCHAR(255) NOT NULL             | bcrypt/Argon2 해싱 비밀번호|
| created_at    | TIMESTAMP DEFAULT CURRENT_TIMESTAMP | 계정 생성 시간           |

***

## EVENTS
| 컬럼명     | 데이터 타입                          | 설명                  |
|------------|--------------------------------------|------------------------|
| id         | BIGSERIAL PK                         | 이벤트 고유 식별자    |
| name       | VARCHAR(255) NOT NULL                | 공연명/영화명         |
| total_seats| INT NOT NULL                         | 전체 좌석 수          |
| created_at | TIMESTAMP DEFAULT CURRENT_TIMESTAMP   | 이벤트 생성 시간      |

***

## SEATS
| 컬럼명        | 데이터 타입                          | 설명                                      |
|---------------|--------------------------------------|--------------------------------------------|
| id            | BIGSERIAL PK                         | 좌석 고유 식별자                            |
| event_id      | BIGINT NOT NULL FK → Events(id)      | 이벤트 참조                                 |
| seat_number   | INT NOT NULL                         | 좌석 번호 (1~total_seats)                   |
| status        | VARCHAR(20) DEFAULT 'AVAILABLE'      | 좌석 상태: AVAILABLE, RESERVED, SOLD        |
| reserved_until| TIMESTAMP NULL                       | 예약 만료 시간 (임시 예약 기간)              |
| created_at    | TIMESTAMP DEFAULT CURRENT_TIMESTAMP  | 생성 시간                                   |
| updated_at    | TIMESTAMP DEFAULT CURRENT_TIMESTAMP  | 마지막 상태 변경 시간                       |
| UNIQUE(event_id, seat_number) | 복합 인덱스 | 같은 이벤트에서 동일 좌석 번호 중복 방지    |

***

## RESERVATIONS
| 컬럼명        | 데이터 타입                          | 설명                                                    |
|---------------|--------------------------------------|---------------------------------------------------------|
| id            | BIGSERIAL PK                         | 예약 고유 식별자                                        |
| user_id       | BIGINT NOT NULL FK → Users(id)       | 예약자 참조                                             |
| seat_id       | BIGINT NOT NULL FK → Seats(id) UNIQUE| 좌석 참조, 한 좌석 = 한 예약(중복방지)                  |
| status        | VARCHAR(20) DEFAULT 'PENDING'        | 예약 상태(PENDING, CONFIRMED, CANCELLED, EXPIRED)       |
| created_at    | TIMESTAMP DEFAULT CURRENT_TIMESTAMP  | 예약 생성 시간                                          |
| expires_at    | TIMESTAMP NOT NULL                   | 예약 만료 시간 (결제 미완료 시)                         |
| confirmed_at  | TIMESTAMP NULL                       | 결제 완료 시간                                          |
| cancelled_at  | TIMESTAMP NULL                       | 취소 시간                                               |
