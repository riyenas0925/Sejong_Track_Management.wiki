#### *Notice*
1. JPA가 아닌 Mybatis 사용중 -> 추후 JPA의 JPQL로 변경 예정
2. 전체 트랙 목록을 불러올때 AJAX(비동기 통신) 사용

#### 관련 파일
```
* Controller
controller/TrackAllController
controller/TrackAllRestController

* Service
service/TrackAllService
service/TrackAllServiceImpl

* Persistence
persistence_old/TrackAllDAO
persistence_old/TrackAllDAOImpl

* DTO
dto/TrackAllViewDto

* Mybatis mapper
mappers/trackAllMapper
```

#### 경로
```
GET - /trackAll                //trackAllController
GET - /trackAll/{univId}       //trackAllRestController
```