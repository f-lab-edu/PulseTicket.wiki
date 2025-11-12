### 좌석 / 예약 조회

#### 이벤트 좌석 조회
req : event id  
res : 이벤트 좌석 시각적 표현 (일단 textual diagram)  

#### 이벤트 특정 좌석 조회
req : event id, seat number  
res : true / false  

#### 특정 사용자에 대한 예약 조회
req : username, password  
res : reservation id, reservation status  

### 유저 조회 및 생성

#### 유저 존재 유무 확인
req : username  
res : true / false  

#### 유저 존재 유무 확인 + 생성
req : username, password  
res : true / false  

#### 권한 성공
req : username, password  
res : true / false  


### 좌석 예약
req : username, password, event id, seat number  
res : true / false, reservation id (if true)  


### 결제 

#### 특정 예약 결제
req : username + password (권한 증명), reservation id  
res : true / false  
