### 좌석 / 예약 조회

#### 특정 이벤트에 대한 예약 가능 여부 (isBookingEventAvailable)
req : event id  
res : true / false  
남는 좌석 있으면 일단 true  

#### 이벤트 좌석 조회 (availableSeatsOfTheEvent)
req : event id  
res : 이벤트 좌석 시각적 표현 (일단 textual diagram)  

#### 이벤트 특정 좌석 조회 (isSpecificSeatAvailable)
req : event id, seat number  
res : true / false  

#### 특정 사용자에 대한 예약 조회 (inquiryUserReservations)
req : username, password  
res : Lists of (reservation id, reservation status)

### 유저 조회 및 생성

#### 유저 등록 유무 확인 (doesUserExist)
req : username  
res : true / false  

#### 유저 등록 (registeringUser)
req : username, password  
res : true / false  

#### 권한 성공 (isUserValid)
req : username, password  
res : true / false  


### 좌석 예약
#### 좌석 예약 (book)
req : username, password, event id, seat number  
res : true / false, reservation id (if true)  


### 결제 

#### 특정 예약 결제 (payForReservation)
req : username + password (권한 증명), reservation id  
res : true / false  
