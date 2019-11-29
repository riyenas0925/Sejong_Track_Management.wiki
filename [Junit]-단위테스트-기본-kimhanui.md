# 목차
[1. 의존성 추가(Maven)](#1-의존성-추가)  
[2. 테스트 코드 구조 (예제)](#2-테스트-코드-구조-예제)  
[3. junit 어노테이션 (예제)](#3-junit-어노테이션-예제)  
[4. junit assert 주요 메서드 (예제)](#4-junit-assert-주요-메서드-예제)    
[5. 스프링boot 에서 단위테스트](#5-스프링boot-에서-단위테스트)

## 1. 의존성 추가
### pom.xml에 JUnit dependency추가
```xml
<dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.12</version>
      <scope>test</scope>
</dependency>
```

### test 문서의 위치?
```java
src/main/java
          ㄴ com.XXX.XXX
                ㄴBasicController.java
                ㄴHardController.java
                ㄴUser.java
ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ
src/test/java
          ㄴ com.XXX.XXX (위와 동일)
                ㄴBasicTest.java
                ㄴHardTest.java
                ㄴUserTest.java  (테스트클래스명 + Test를 붙여주는게 일반적이다.)
```

## 2. 테스트 코드 구조 (예제)
src/main/java/Calculator.java 에 클래스 생성
```java
package com.my.example;

public class Calcurator {
    public double sum(double a, doubleb){
        return a + b;
    }
}
```

src/**test**/java/CaluratorTest.java 에 클래스 생성
```java
package com.my.example;

import org.junit.Test;
import static org.junit.Assert.*;

public class CaluratorTest {                ← [1]
    @Test                                   ← [2]
    public void testSum(){                                                        
        Calculator c = new Calcurator();
        double result = c.sum(10, 50);       ← [3]
        assertEquals(60, result, 0);         ← [4]
    }
}
```
[1] 테스트 클래스는 반드시 public으로 선언해야하고 '테스트클래명 + Test'를 붙여주는게 일반적이다.  
보통 컨트롤러단위로 생성한다고 한다.  
[2] @Test : 테스트를 수행하는 메서드에 붙여준다. 밑에서 다룰거지만 @Before, @After같은 더 많은 어노테이션이 있다.  
[3] 로직 부분이다. 여기선 Calculator c의 sum을 이용해 더하기 연산을 해주었다.  
[4] assertEquals() : junit 프레임워크(~이것도 프레임워크구나!~)의 Assert 클래스의 정적메소드이다.   
테스트 결과값을 확인하는데 쓰이고 밑에서 다룰거지만 assertTrue(), assertSame()같은 몇가지 메서드가 더 있다.
 
## 3. junit 어노테이션 (예제)
### @Test 
테스트를 수행하겠다
* 메서드 수행시간 제한  
```@Test(timeout=5000)```
단위는 ms, 이 메서드가 결과를 반환하는데 5초를 넘긴다면 테스트는 실패한다.  
* 예외 발생 테스트   
```@Test(expected=RuntimeException.class)```
해당 메서드는 RuntimeException이 발생해야한다. 만약 RuntimeException이 발생하지 않으면 테스트는 실패한다.
### @Before / @After 
@Test 달린 메서드 수행하기 전과 후**마다** 실행하겠다   
@Before : 해당 테스트 클래스의 인스턴스, 객체를 초기하 하는 작업   
@After : 테스트 실행 후 실행   

### @BeforeClass / @AfterClass
테스트 **클래스** 실행 시 한번만 실행됨.

메서드 실행 순서 ( 전체적인 흐름을 아는것이 목적이기때문에 @Test외에 메서드 내용은 생략했지만 있다고 가정하자 )
```java
package com.my.example;

import org.junit.Test;
import static org.junit.Assert.*;

public class CaluratorTest {    

    @BeforeClass
    @Before
    @Test                                 
    public void t1(){                                                        
        Calculator c = new Calcurator();
        assertEquals(60, c.sum(10, 50), 0);       
    }

    @Test
    public void t2(){                                                        
        Calculator c = new Calcurator();
        assertEquals(50, c.sum(10, 50), 0);       
    }

    @After
    @AfterClass
}
```
@BeforeClass -> @Before -> **@Test(t1)** -> @After -> @Before -> **@Test(t2)** -> @After  @AfterClass

# 🔔 잠깐! 🔔
@Test가 여러개일 때 실행될 메서드의 **순서**는 정해진게 없다는것같다.   
순서를 정하려면 JUnit 4.11버전 부터 사용이 가능한 @FixMethodOrder를 쓰면 된다.
(메소드명 순으로 정렬)
```java
@FixMethodOrder(MethodSorters.NAME_ASCENDING) //이런식으로 클래스선언부 위에 쓴다.
public class CalculatorTest(){
```

### @Ignore 
테스트 건너뛰기

## 4. junit assert 주요 메서드 (예제)
### assertArrayEquals(a, b);
배열 A와 B가 일치함을 확인.
```java
String student1[] = {"kim","33"};
String student2[] = {"kim","33"};
assertArrayEquals(student1, student2);
```
### assertEquals(a, b);
객체 A와 B가 일치함을 확인  **assertEquals(예상값, 실제값, 허용오차)**
```java
Student t1 = new Student("simon");
Student t2 = new Student("simon");
assertEquals(t1,t2);
```
### assertSame(a, b);
객체 A와 B가 같은 객체인가.(== 연산자, _assertEquals 메서드는 두 객체의 **값**이 같은가_)
```java
Student t1 = new Student("simon");
Student t2 = new Student("simon");
assertEquals(t1,t2);       //동일 하지 않으므로 틀림
```
### assertTrue(a);
조건 A가 참인지
```java
Animal a1 = new Animal();
a1.name = "tiger";
Animal b1;
assertTrue(a1.name=="tiger);
assertNotNull(b1); //b1은 null이므로 틀림
```
### assertNotNull(a);
객체 A가 null이 아님을 확인

## 5. 스프링boot 에서 단위테스트
### https://brunch.co.kr/@springboot/207