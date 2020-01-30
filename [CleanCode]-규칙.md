## 명명

1. 변수는 명사로 작성한다.(동사x)  
```int userName, Long univId```

2. 메소드는 동사로 작성한다.  
```expireAuthority(), addUniversity()```  

    - 부울값을 반환하는 메서드는 is/has로 시작한다.  
    ```isExpired(), hasNextMember()```

3. interface를 상속받은 클래스는 클래스명 뒤에 Impl을 추가.  
```insertImpl, deleteImpl 등```

4. 명명 글자수 제한은 없음

5. 약속하는 변수
```
tmp+대상: 임시변수
 i, iter: iterator(반복자) 줄임
univ: university 줄임
```
## 주석

- 코드 설명하는 주석은 다 제거한다.

- 이슈가 있으면 github 이슈에 올리고 주석에 남기지 않는다. (~kimhanui가 제일 못하는짓~)

## 메소드 기능 분화

- 하나의 메소드엔 하나의 기능만 넣는다. (반환과 출력 같이 쓰는것은 지향)

## for,if의 { 위치

```
for(){
~
}

if{
~
}
메소드, 클래스도 마찬가지
```

## 개행

- 변수 선언 후 개행삽입
    ```
    public void method1(){
      int a;
      
      return;
    }
    ```
