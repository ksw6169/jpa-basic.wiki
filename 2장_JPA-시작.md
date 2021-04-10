## 개요
- 2021.03.28 ~ 04.03

<br>

## 객체 매핑 시작

- SQL을 실행해서 예제에서 사용할 회원 테이블을 생성해보자.

```sql
CREATE TABLE MEMBER (
    ID VARCHAR(255) NOT NULL,    -- 아이디(PK)
    NAME VARCHAR(255),           -- 이름
    AGE INTEGER,                 -- 나이
    PRIMARY KEY (ID)
);
```

- 애플리케이션에서 사용할 회원 클래스를 만들자.

```java
@Getter
@Setter
public class Member {
    private String id;
    private String username;
    private Integer age;
}
```

- JPA를 사용하려면 가장 먼저 회원 클래스와 회원 테이블을 매핑해야 한다.

```java
import javax.persistence.*;

@Entity
@Table(name = "MEMBER")
@Getter
@Setter
public class Member {

    @Id
    @Column(name = "id")
    private String id;

    @Column(name = "name")
    private String username;
    
    // 매핑 정보가 없는 필드
    private Integer age;
}
```

- 매핑 정보를 표시하는 어노테이션에는 `@Entity`, `@Table`, `@Column` 등이 있다.
- JPA는 매핑 어노테이션을 분석해서 어떤 객체가 어떤 테이블과 관계가 있는지를 알아낸다.

<br>

`@Entity`

- 이 클래스를 테이블과 매핑한다고 JPA에게 알려준다.
- 이 어노테이션이 설정된 클래스를 엔티티 클래스라 한다.

<br>

`@Table`

- 엔티티 클래스에 매핑할 테이블 정보를 알려준다.
- 이 어노테이션을 생략하면 클래스 이름(=엔티티 이름)을 테이블 이름을 매핑한다.

<br>

`@Id`

- 엔티티 클래스의 필드를 테이블의 PK에 매핑한다.
- `@Id` 가 사용된 필드를 식별자 필드라 한다.

<br>

`@Column`

- 필드를 컬럼에 매핑한다.

<br>

`매핑 정보가 없는 필드`

- 매핑 어노테이션을 생략하면 필드명을 사용해서 컬럼명으로 매핑한다.
- 대소문자를 구분하는 DB를 사용하면 `@Column(name = "AGE")` 처럼 명시적으로 매핑해줘야 한다.

<br>

## persistence.xml 설정

- JPA는 `persistence.xml` 을 사용해서 필요한 설정 정보를 관리한다. 이 설정 파일이 `META-INF/persistence.xml` 클래스 패스 경로에 있으면 별도의 설정 없이 JPA가 인식할 수 있다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence
    version="2.2"
    xmlns="http://xmlns.jcp.org/xml/ns/persistence"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence http://xmlns.jcp.org/xml/ns/persistence">

    <persistence-unit name="test">
        <class>com.corgi.jpastudy.example.cascade.Child</class>
        <class>com.corgi.jpastudy.example.cascade.Parent</class>

        <properties>
            <!-- 필수 속성 -->
            <property name="javax.persistence.jdbc.driver" value="com.mysql.jdbc.Driver"/>
            <property name="javax.persistence.jdbc.user" value="root"/>
            <property name="javax.persistence.jdbc.password" value="root"/>
            <property name="javax.persistence.jdbc.url" value="jdbc:mysql://localhost/jpadb?serverTimezone=UTC"/>
            <property name="hibernate.dialect" value="org.hibernate.dialect.MySQL55Dialect"/>

            <!-- 옵션 -->
            <property name="hibernate.show_sql" value="true"/>
            <property name="hibernate.format_sql" value="true"/>
            <property name="hibernate.use_sql_comments" value="true"/>
            <property name="hibernate.jdbc.batch_size" value="10"/>
            <property name="hibernate.hbm2ddl.auto" value="update"/>    <!-- create, create-drop, update, validate, none -->
        </properties>
    </persistence-unit>
</persistence>
```

<br>

- 설정 파일은 persistence로 시작한다. 이곳에 XML 네임스페이스와 사용할 버전을 지정한다.
- JPA 2.1을 사용하려면 이 xmlns와 version을 명시하면 된다.

```xml
<persistence xmlns="http://xmlns.jcp.org/xml/ns/persistence" version="2.1">
```

<br>

- JPA 설정은 영속성 유닛(persistence-unit) 이라는 것부터 시작하는데 일반적으로 연결할 DB당 하나의 영속성 유닛을 등록한다. 그리고 영속성 유닛에는 고유한 이름을 부여해야 한다. (여기서는 jpabook 사용)

```xml
<persistence-unit name="jpabook">
```

<br>

- 설정 파일에서 사용한 속성은 다음과 같다.
- JPA 표준 속성 : 이름이 `javax.persistence`로 시작하는 속성으로 특정 구현체에 종속되지 않는다.
    - `javax.persistence.jdbc.driver` : JDBC 드라이버
    - `javax.persistence.jdbc.user` :DB 접속 아이디
    - `javax.persistence.jdbc.password` : DB 접속 비밀번호
    - `javax.persistence.jdbc.url` : DB 접속 URL

- Hibernate 속성 : Hibernate 전용 속성으로 Hibernate에서만 사용할 수 있다.
    - `hibernate.dialect` : DB 방언(Dialect) 설정
    - `hibernate.show_sql` : Hibernate가 실행한 SQL을 출력한다.
    - `hibernate.format_sql` : Hibernate가 실행한 SQL을 출력할 때 보기 쉽게 정렬한다.
    - `hibernate.user_sql_comments` : 쿼리를 출력할 때 주석도 함께 출력한다.
    - `hibernate.id.new_generator_mappings` : JPA 표준에 맞춘 새로운 키 생성 전략을 사용한다.

```xml
<properties>
	<property name="javax.persistence.jdbc.driver" value="org.h2.Driver"/>
  ...
```

<br>

## 데이터베이스 방언

- JPA는 특정 DB에 종속되지 않아 다른 DB로 손쉽게 교체할 수 있다. 그런데 각 DB가 제공하는 SQL 문법과 함수가 조금씩 다르다는 문제점이 있다. (데이터 타입, 다른 함수명, 페이징 처리 등)
- 이처럼 SQL 표준을 지키지 않거나 특정 DB만의 고유한 기능을 JPA에서는 방언(Dialect) 이라 한다. 개발자가 특정 DB에 종속되는 기능을 많이 사용하면 나중에 DB를 교체하기가 어렵다.
- Hibernate를 포함한 대부분의 JPA 구현체들은 이런 문제를 해결하기 위해 다양한 DB 방언 클래스를 제공한다.
- JPA가 제공하는 표준 문법에 맞춰 JPA를 사용하면 특정 DB에 의존적인 SQL은 DB 방언이 처리해준다. 따라서 DB가 변경되어도 애플리케이션의 코드 변경 없이 DB 방언만 교체하면 된다.
- Hibernate는 다양한 DB 방언을 제공한다.
    - `H2` : `org.hibernate.dialect.H2Dialect`
    - `Oracle 10g` : `org.hibernate.dialect.Oracle10gDialect`
    - `MySQL` : `org.hibernate.dialect.MySQL5InnoDBDialect`

<br>

## 애플리케이션 개발

- 애플리케이션을 시작하는 코드는 다음과 같다.

```java
public class JpaMain {
    public static void main(String[] args) {
        // 엔티티 매니저 팩토리 생성
        EntityManagerFactory emf = Persistence.createEntityManagerFactory("jpabook");

        // 엔티티 매니저 생성
        EntityManager em = emf.createEntityManager();

        // 트랜잭션 획득
        EntityTransaction tx = em.getTransaction();

        try {
            tx.begin(); // 트랜잭션 시작
        } catch (Exception e) {
            tx.rollback();  // 트랜잭션 롤백
        } finally {
            em.close(); // 엔티티 매니저 종료
        }

        emf.close();    // 엔티티 매니저 팩토리 종료
    }

    // 비즈니스 로직
    private static void logic(EntityManager em) { ... }
}
```

<br>

### 1. 엔티티 매니저 설정

`엔티티 매니저 팩토리 생성`

```java
EntityManagerFactory emf = Persistence.createEntityManagerFactory("jpabook");
```

- JPA를 시작하려면 우선 `persistence.xml` 의 설정 정보를 사용해서 엔티티 매니저 팩토리를 생성해야 한다. 이 때, Persistence 클래스를 사용하는 데 이 클래스는 엔티티 매니저 팩토리를 생성해서 JPA를 사용할 수 있게 준비한다. 이렇게 하면 `META-INF/persistence.xml` 에서 이름이 jpabook 인 영속성 유닛을 찾아서 엔티티 매니저 팩토리를 생성한다.
- 엔티티 매니저 팩토리는 JPA를 동작시키기 위한 기반 객체를 만들고 JPA 구현체에 따라서는 DB Connection pool도 생성하므로 엔티티 매니저 팩토리를 생성하는 비용은 아주 크다. 따라서 엔티티 매니저 팩토리는 애플리케이션 전체에서 딱 한 번만 생성하고 공유해서 사용해야 한다.

<br>

`엔티티 매니저 생성`

```java
EntityManager em = emf.createEntityManager();
```

- 엔티티 매니저 팩토리에서 엔티티 매니저를 생성한다.
- JPA의 기능 대부분은 엔티티 매니저가 제공한다. (엔티티 매니저를 사용해서 엔티티를 DB에 CRUD 할 수 있음)
- 엔티티 매니저는 내부에 `DataSource` (DB Connection)를 유지하면서 DB와 통신한다.
- 엔티티 매니저는 DB Connection과 밀접한 관계가 있으므로 스레드 간에 공유하거나 재사용하면 안된다.

<br>

`종료`

```java
em.close();  // 엔티티 매니저 종료
```

- 사용이 끝난 엔티티 매니저는 반드시 종료해야 한다.
- 애플리케이션을 종료할 때 엔티티 매니저 팩토리도 종료해야 한다.

<br>

## 트랜잭션 관리

- JPA를 사용하면 항상 트랜잭션 안에서 데이터를 변경해야 한다. 트랜잭션 없이 데이터를 변경하면 예외가 발생한다.
- 트랜잭션을 시작하려면 엔티티 매니저에서 트랜잭션 API를 이용해 트랜잭션을 받아와야 한다.
- 비즈니스 로직이 정상 동작하면 트랜잭션 API를 이용해 트랜잭션을 커밋하고 예외가 발생하면 롤백한다.

```java
EntityTransaction tx = em.getTransaction();  // 트랜잭션 API

try {
    tx.begin();    // 트랜잭션 시작
    logic(em);     // 비즈니스 로직
    tx.commit();   // 트랜잭션 커밋
} catch (Exception e) {
    tx.rollback(); // 트랜잭션 롤백
}
```

<br>

## 비즈니스 로직

```java
public static void main(String args) {
    String id = "id1";
    Member member = new Member();
    member.setId(id);
    member.setUsername("지한");
    member.setAge(2);

    // 등록
    em.persist(member);
		
    // 수정
    member.setAge(20);

    // 한 건 조회
    Member findMemeber = em.find(Member.class, id);
    
    // 목록 조회
    List<Member> members = em.createQuery("select m from Member m", Member.class).getResultList();
    
    // 삭제
    em.remove(member);
}
```

<br>

### 저장

- 엔티티를 저장하려면 엔티티 매니저의 `persist()` 메소드에 저장할 엔티티를 넘겨주면 된다.
- `persist()` 를 실행하면 엔티티의 매핑 정보(어노테이션)를 분석해 SQL을 만들고 DB에 전달한다.

<br>

### 수정

- JPA는 어떤 엔티티가 변경되었는지 추적하는 기능을 갖추고 있어 엔티티의 값만 변경하면 UPDATE문을 생성해 DB의 값을 변경한다.

<br>

## JPQL

```java
// 목록 조회 
TypedQuery<Member> query = em.createQuery("SELECT m FROM Member m", Member.class);
List<Member> members = query.getResultList();
```

- 애플리케이션이 필요한 데이터만 DB에서 불러오려면 검색 조건이 포함된 SQL을 사용해야 하는데, JPA는 JPQL(Java Persistence Query Language) 라는 쿼리 언어로 이런 문제를 해결한다.
- JPA는 SQL을 추상화한 JPQL 이라는 객체지향 쿼리 언어를 제공한다. JPQL은 SQL과 문법이 거의 유사해서 SELECT, FROM, WHERE, GROUP BY, HAVING, JOIN 등을 사용할 수 있다.
- JPQL과 SQL의 가장 큰 차이점은 다음과 같다.
    - JPQL은 엔티티 객체를 대상으로 쿼리한다. 즉, 클래스와 필드를 대상으로 쿼리한다.
    - SQL은 데이터베이스 테이블을 대상으로 쿼리한다.
- JPQL을 만들어 실행하면 JPA는 JPQL을 분석해 SQL을 만들고 DB에서 데이터를 조회한다.
- SQL은 관례상 대소문자를 구분하지 않고 사용하는 경우가 많지만 JPQL은 대소문자를 명확하게 구분한다.

<br>

## 기타

- JPA 구현체들은 보통 엔티티 클래스를 자동으로 인식하지만, 환경에 따라 인식하지 못할 때도 있다. 그때는 `persistence.xml` 에 `<class>` 를 사용해서 JPA에서 사용할 엔티티 클래스를 지정하면 된다.

```xml
<persistence-unit name="jpabook">

    <class>jpabook.start.Member</class>
    <properties>
    ...
```

<br>

## 참고 자료
- 자바 ORM 표준 JPA 프로그래밍
