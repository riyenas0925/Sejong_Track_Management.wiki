
### 기능
> 세션이 종료 된 후에도 **자동으로 로그인** 할수있는 기능이다.  

이것은 **추가적인  쿠키**를 저장  하는데 , 그 기간(디폴트 2주) 을 정하면 2주동안은 로그인 하지 않고도 인증할수있게된다. 

쿠키는 username / expirationTime / password  / key 와  이것들을  MD5 hash 로 인코딩한 정보를  포함한다. 


### 2가지 방법으로 구현가능

1. 쿠키기반의 token의 안전을 보호하기위해 `hashing` 사용
2. 또는 `DB에 저장된 데이터를 이용해 쿠키를 이중 인증`하는 방법 (Persistent 기반)

두개의 구현방식은 Spring security UserDetailsService을 요구한다.

### 따라하기 참고자료
> https://codevang.tistory.com/274

![image](https://user-images.githubusercontent.com/30483337/81530516-02d64700-939c-11ea-8c4e-3f575e3ef354.png)


### 필요
![image](https://user-images.githubusercontent.com/30483337/81525684-740ffd00-9390-11ea-8fbc-c4aa1859ffce.png)

###### 출처 list
https://hamait.tistory.com/327 [HAMA 블로그]  
https://minwan1.github.io/2017/08/06/2017-08-06-spring-remember-me/