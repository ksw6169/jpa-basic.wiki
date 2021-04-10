## 개요
- 2021.03.28 ~ 04.03

<br>

## JPA의 장점

- JPA는 자바 진영의 ORM(Object-Relational Mapping) 기술 표준으로 반복적인 CRUD SQL을 알아서 작성해준다.
- 객체 모델링과 RDB 사이의 차이점을 해결해준다. (SQL 중심의 설계에서 객체지향적인 설계가 가능하도록 해줌)
- 애플리케이션을 SQL이 아닌 객체 중심으로 개발하게 되어 생산성과 유지보수 향상 및 테스트 작성이 편리해진다.
- DB 변경에 따른 코드 변경이 별도로 필요하지 않아 유연하게 대처가 가능하다.

<br>

## SQL을 직접 다룰 때 발생하는 문제점

- 객체를 DB에 CRUD 하려면 너무 많은 SQL과 JDBC API 코드를 반복 작성해야 한다.
- DB의 변경에 따라 많은 코드가 변경되어야 한다.
- 진정한 의미의 계층 분할이 어렵다.
- 엔티티를 신뢰할 수 없다.
- SQL에 의존적인 개발을 피하기 어렵다.

<br>

## JPA가 제공하는 CRUD API

`저장 기능`

- `persist()` 메소드는 객체를 DB에 저장한다.  이 메소드를 호출하면 JPA가 객체와 매핑 정보를 보고 적절한 INSERT SQL을 생성해서 DB에 전달한다.
- 여기서 매핑 정보(어노테이션)는 어떤 객체를 어떤 테이블에서 관리할지 정의한 정보를 말한다.

```java
jpa.persist(member);  // 저장
```

<br>

`조회 기능`

- `find()` 메소드는 객체 하나를 DB에서 조회한다. 이 메소드를 호출하면 JPA가 객체와 매핑 정보를 보고 적절한 SELECT SQL을 생성해서 DB에 전달하고 그 결과로 Member 객체를 생성하고 반환한다.

```java
String memberId = "helloId";
Member member = jpa.find(Member.class, memberId);  // 조회
```

<br>

`수정 기능`

- JPA는 별도의 수정 메소드를 제공하지 않는다. 대신에 객체를 조회해서 값을 변경만 하면 트랜잭션을 커밋할 때 DB에 적절한 UPDATE SQL이 전달된다.

```java
Member member = jpa.find(Member.class, memberId);
member.setName("이름변경");  // 수정
```

<br>

`연관된 객체 조회`

- JPA는 연관된 객체를 사용하는 시점에 적절한 SELECT SQL을 실행한다. 따라서 JPA를 사용하면 연관된 객체를 마음껏 조회할 수 있다.

```java
Member member = jpa.find(Member.class, memberId);
Team team = member.getTeam();  // 연관된 객체 조회
```

<br>

## 패러다임의 불일치

- RDBMS는 데이터 중심으로 구조화되어 있고 집합적인 사고를 요구한다. 또한 객체지향에서 이야기하는 추상화, 상속, 다형성과 같은 개념이 없다. 객체와 RDB는 지향하는 목적이 서로 다르므로 둘의 기능과 표현 방법도 다르다. 이것을 객체와 RDB의 패러다임 불일치 문제라 한다. 따라서 객체를 테이블 구조에 맞춰 저장하는 데는 한계가 있다.
- 애플리케이션을 객체지향 언어로 개발하고 데이터는 RDB에 저장해야 된다면, 개발자가 중간에서 패러다임의 불일치 문제를 해결해야 한다. 문제는 이런 객체와 RDB 사이의 패러다임 불일치 문제를 해결하는 데 너무 많은 시간과 코드를 소비하는 데 있다.

<br>

## 패러다임의 불일치로 생기는 문제

### 1. 상속

- 객체는 상속 기능을 제공하지만 테이블은 상속 기능이 없다. DB 모델링에서 이야기하는 슈퍼타입-서브타입 관계를 사용하면 객체 상속과 유사한 형태로 테이블을 설계할 수는 있지만 이 과정에서 패러다임의 불일치 문제 해결을 위해 소비해야 하는 비용이 만만치 않다.

<br>

### JPA와 상속

- JPA는 상속과 관련된 패러다임의 불일치 문제를 개발자 대신 해결해준다. 개발자는 마치 자바 컬렉션에 객체를 저장하듯이 JPA에게 객체를 저장하면 된다.

```java
// Item을 상속한 Album 객체 저장
jpa.persist(album);
```

- JPA는 위 구문을 다음의 SQL로 변환해서 DB에 저장한다.

```java
INSERT INTO ITEM ...
INSERT INTO ALBUM ...
```

<br>

### 2. 연관관계

- 객체는 참조를 사용해서 연관된 다른 객체를 조회한다. 반면에 테이블은 외래키를 사용해서 연관된 테이블을 조회한다. JPA는 연관관계에 대한 패러다임 불일치 문제를 해결해준다.

<br>

### 객제지향 모델링

- 연관관계를 가지는 두 객체를 단순히 테이블에 맞추어 모델링하면 연관된 객체를 참조를 통해 조회할 수 없으며 객체지향적인 특징을 잃어버리게 된다. 객체는 참조를 통해서 관계를 맺기 때문에 연관된 객체는 다음과 같이 참조를 사용하도록 모델링해야 한다.

```java
class Member {
    String id;
    String username;
    Team team;    // 참조로 연관관계를 맺는다.

    public Team getTeam() {
        return team;
    }
}

class Team {
    Long id;
    String name;
}
```

<br>

### JPA와 연관관계

- JPA는 연관관계와 관련된 패러다임의 불일치 문제를 해결해준다. 회원과 팀의 관계를 설정하고 회원 객체를 저장하기만 하면 JPA는 team의 참조를 외래키로 변환해서 적절한 INSERT SQL을 DB에 전달한다.

```java
member.setTeam(team);   // 회원과 팀 연관관계 설정
jpa.persist(member);    // 회원과 연관관계 함께 저장
```

- 객체를 조회할 때 외래키를 참조로 변환하는 일도 JPA가 처리해준다.

```java
Member member = jpa.find(Member.class, memberId);
Team team = member.getTeam();
```

<br>

### 3. 객체 그래프 탐색

- **참조를 사용해서 연관된 객체를 찾는 것을 객체 그래프 탐색**이라 한다.

```java
member.getTeam();
```

- 객체는 마음껏 그래프를 탐색할 수 있어야 한다. SQL을 직접 다루면 실행하는 SQL에 따라 객체 그래프를 어디까지 탐색할 수 있는지 정해지는데, 코드만 보고는 어디까지 탐색이 가능한지 예측하기 어렵기 때문에 결국 DAO를 열어서 SQL을 직접 확인해야 한다.

```java
class MemberService {
    ...
    public void process() {
        Member member = memberDAO.find(memberId);
        member.getTeam();    // member -> team 객체 그래프 탐색이 가능한가?
        member.getOrder().getDelivery();    // ????
    }
}
```

<br>

### JPA와 객체 그래프 탐색

- JPA는 연관된 객체를 사용하는 시점에 적절한 SELECT SQL을 실행하므로 JPA를 사용하면 객체 그래프를 신뢰하고 마음껏 조회할 수 있다.
- 이 기능은 **실제 객체를 사용하는 시점까지 DB 조회를 미룬다고 해서 지연 로딩**이라 한다.
- JPA에서는 지연 로딩을 별도의 설정 없이 투명(transparent) 하게 처리해준다.
- JPA는 지연 로딩 여부를 간단한 설정으로 정의할 수 있다.

```java
/**
 * 지연 로딩 예제 코드
 */
Member member = jpa.find(Member.class, memberId);    // 처음 조회 시점에 SELECT MEMBER SQL 실행

Order order = member.getOrder();
order.getOrderDate();    // Order를 사용하는 시점에 SELECT ORDER SQL 실행
```

<br>

### 4. 비교

- 테이블의 row를 구분하는 방법과 객체를 구분하는 방법에는 차이가 있다.
- DB는 PK 값으로 각 row를 구분한다.
- 반면에 객체는 동일성(identity) 비교와 동등성(equality) 비교라는 두 가지 비교 방법이 있다.
    - `동일성 비교` : 객체의 주소 값을 비교한다. (== 비교)
    - `동등성 비교` : 객체 내부의 값을 비교한다. (equals 비교)
- RDB를 사용하는 애플리케이션에서 PK 값이 같은 회원 객체를 두 번 조회했을 때, 동일성 비교를 수행하면 false가 반환된다. (memberDAO.getMember() 를 호출할 때마다 객체가 새로 생성된다.)

```java
String memberId = "100";
Member member1 = memberDAO.getMember(memberId);
Member member2 = memberDAO.getMember(memberId);

System.out.println(member1 == member2);    // false
```

<br>

### JPA와 비교

- JPA는 같은 트랜잭션일 때 같은 객체가 조회되는 것을 보장한다.

```java
String memberId = "100";
Member member1 = jpa.find(Member.class, memberId);
Member member2 = jpa.find(Member.class, memberId);

System.out.println(member1 == member2);    // true
```

<br>

## JPA란 무엇인가?

- JPA(Java Persistence API)는 자바 진영의 ORM 기술 표준으로 애플리케이션과 JDBC 사이에서 동작한다.
- ORM(Object-Relational Mapping)은 이름 그대로 객체와 RDB를 매핑한다는 뜻으로 객체와 테이블을 매핑해서 패러다임의 불일치 문제를 개발자 대신 해결해준다.
- 예를 들어 ORM 프레임워크를 사용하면 INSERT SQL을 직접 작성하는 것이 아니라 객체를 컬렉션에 저장하듯이 ORM 프레임워크에 저장하면 된다.
- 객체 측면에서는 정교한 객체 모델링을 할 수 있고 RDB는 DB에 맞게 모델링하면 된다. 덕분에 개발자는 데이터 중심인 RDB를 사용해도 객체지향 애플리케이션 개발에 집중할 수 있다.
- 자바 진영에도 다양한 ORM 프레임워크들이 있는데 그중에서 Hibernate가 가장 많이 사용된다.

<br>

## JPA를 사용해야 하는 이유

### 1. 생산성

- SQL을 작성해 JDBC API를 사용하는 반복적인 코드 작업을 JPA가 대신 처리해주므로 생산성이 향상된다. 또한 DB 설계 중심의 패러다임을 객체 설계 중심으로 역전시킬 수 있다.

<br>

### 2. 유지보수

- SQL을 직접 다루면 엔티티에 필드를 하나만 추가해도 관련된 SQL과 결과를 매핑하기 위한 JDBC API 코드를 모두 변경해야 한다. 반면에 JPA를 사용하면 이런 과정을 JPA가 대신 처리해주므로 필드의 변경에 따라 유지보수해야 하는 코드 수가 줄어든다.

<br>

### 3. 패러다임의 불일치 해결

- JPA는 상속, 연관관계, 객체 그래프 탐색, 비교하기와 같은 패러다임의 불일치 문제를 해결해준다.

<br>

### 4. 성능

- JPA는 애플리케이션과 DB 사이에서 다양한 성능 최적화 기회를 제공한다.
- 예를 들어, 같은 트랜잭션 안에서 같은 회원을 두 번 조회하는 코드를 JPA를 이용한다면 첫 번째에만 SQL이 수행되고, 두 번째 코드에서는 앞서 조회한 회원 객체를 재사용한다. (캐싱)

```java
String memberId = "helloId";
Member member1 = jpa.find(memberId);    // SELECT MEMBER SQL 수행
Member member2 = jpa.find(memberId);    // 앞서 조회한 member를 재사용
```

<br>

### 5. 데이터 접근 추상화와 벤더 독립성
- JPA는 애플리케이션과 DB 사이에 추상화 데이터 접근 계층을 제공해서 애플리케이션이 특정 DB 기술에 종속되지 않도록 한다. 만약 DB를 변경하면 JPA에게 다른 DB를 사용한다고 알려주기만 하면 된다. (Dialect 변경)

<br>

### 6. 표준
- JPA는 자바 진영의 ORM 기술 표준으로 표준을 사용하면 다른 구현 기술로 손쉽게 변경할 수 있다.

<br>

## 기타
- 비즈니스 요구사항을 모델링한 객체를 엔티티라고 한다. 

<br>

## 참고 자료
- 자바 ORM 표준 JPA 프로그래밍