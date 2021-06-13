## 개요
- 2021.06.07 ~ 06.13

<br>

## Spring Data JPA 소개

**Spring Data JPA는 Spring Framework에서 JPA를 편리하게 사용할 수 있도록 지원하는 프로젝트**다. 이 프로젝트는 데이터 접근 계층(Data Access Layer) 을 개발할 때 지루하게 반복되는 CRUD 문제를 세련된 방법으로 해결한다. CRUD를 처리하기 위한 공통 인터페이스인 `JpaRepository` 를 제공해 Repository를 개발할 때 인터페이스만 작성하면 실행 시점에 Spring Data JPA가 구현 객체를 동적으로 생성해서 주입해준다.  따라서 데이터 접근 계층을 개발할 때 구현 클래스 없이 인터페이스만 작성해도 개발을 완료할 수 있다. 

```java
public interface MemberRepository extends JpaRepository<Member, Long> {
    Member findByUsername(String username);
}

public interface ItemRepository extends JpaRepository<Item, Long> {
}
```

<br>





<br>

## 참고 자료
- 자바 ORM 표준 JPA 프로그래밍