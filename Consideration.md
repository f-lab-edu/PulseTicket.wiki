### 내 프로젝트에 세션이 필요할까?

내 프로젝트는 REST API 기반으로 , 즉 stateless 하게 가자.  
짧은 순간에 request 가 몰릴때 처리하는 방법은 서버 인스턴스를 늘리는 방법이 있으며,  
이는 나중에 kubernetes 로 사용해야 하고   
이때 stateless 해야 여러 요청을 서로 다른 서버가 처리할 수 있음.  


### PostgreSQL MVCC ?
PostgreSQL 이 MVCC 때문에 동시성에 강하다던데  
MVCC 는 무엇이길래?