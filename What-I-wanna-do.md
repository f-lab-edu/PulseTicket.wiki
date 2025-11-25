- [x] Factory method pattern 으로 Controller 에서 사용할 service 구현체 설정하기 
- [x] Factory 에서 어떤 서비스를 사용할지와 어떤 db 를 사용할지 설정할 수 있게 만들기  
   -> XXX 하나의 서비스에서 다른 db 를 쓴다는게 말이 잘 안된다.  
   -> 차라리 그럴바에 상위 서비스를 두어서 특정 db 를 쓰는 하위 서비스를 만들게 하는게 나을듯 싶은데  
   -> 지금은 어떻게 해야할지 잘 모르겠다  

- [ ] 필요한 json property 만 리턴해주는 gson? 이라는게 있다고 들었는데. 지금은 class 에 정의된 모든 프로퍼티가 다 넘어가서 좀 별로인 것 같다.  
   -> 다 넘어가는게 맞나? 

- [x] Docker 의 특정 컨테이너 로그를 잘 보게 해주는 프로그램은 없나 ?
   -> Grafana + Loki + Promtail

- [ ] log.info 기능을 가지는 AOP 설정 (메서드 실행 자동 로깅)
```
  >>> [ENTER] UserManagementService.getValidUser
  >>> [ENTER] UserRepository.findByLoginId
  <<< [EXIT] UserRepository.findByLoginId
  <<< [EXIT] UserManagementService.getValidUser
```