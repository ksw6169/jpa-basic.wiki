## 개요
- 2021.06.07 ~ 06.13

<br>

## Spring Data JPA 소개

**Spring Data JPA는 Spring Framework에서 JPA를 편리하게 사용할 수 있도록 지원하는 프로젝트**다. 이 프로젝트는 데이터 접근 계층(Data Access Layer) 을 개발할 때 지루하게 반복되는 CRUD 문제를 세련된 방법으로 해결한다. 

CRUD를 처리하기 위한 공통 인터페이스인 `JpaRepository` 를 제공해 Repository를 개발할 때 인터페이스만 작성하면 실행 시점에 Spring Data JPA가 구현 객체를 동적으로 생성해서 주입해준다.  따라서 데이터 접근 계층을 개발할 때 구현 클래스 없이 인터페이스만 작성해도 개발을 완료할 수 있다. 

```java
public interface MemberRepository extends JpaRepository<Member, Long> {
    Member findByUsername(String username);
}

public interface ItemRepository extends JpaRepository<Item, Long> {
}
```

일반적인 CRUD 메소드는 `JpaRepository` 가 공통으로 제공한다. `MemberRepository.findByUsername(...)` 처럼 직접 작성한 공통으로 처리할 수 없는 메소드는 Spring Data JPA가 메소드 이름을 분석해서 JPQL을 실행한다.

```java
select m from Member m where username =:username
```

<br>

## Spring Data Project

Spring Data JPA는 Spring Data Project의 하위 프로젝트 중 하나다. Spring Data Project는 JPA, MongoDB와 같은 다양한 데이터 저장소에 대한 접근을 추상화해서 개발자 편의를 제공하고 지루하게 반복하는 데이터 접근 코드를 줄여준다. 여기서 Spring Data JPA는 JPA에 특화된 기능을 제공한다. 

<br>

## Spring Data JPA 설정

`spring-data-jpa` dependency 추가

```java
dependencies {
    implementation "org.springframework.boot:spring-boot-starter-data-jpa:2.4.5"
    ...
}
```

Repository를 검색할 base-package 지정

```java
@Configuration
@EnableJpaRepositories(basePackages = "com.corgi.jpastudy.repository")
public class SpringDataJpaConfiguration {
}
```

Spring Data JPA는 Application을 실행할 때 `basePackages` 에 있는 Repository 인터페이스들을 찾아서 해당 인터페이스를 구현한 클래스를 동적으로 생성한 다음 Bean으로 등록한다. 따라서 개발자가 직접 구현 클래스를 만들지 않아도 된다.

<br>

## 공통 인터페이스 기능

`JpaRepository` 를 상속 받은 인터페이스를 생성하고 제네릭에 엔티티 클래스와 엔티티 클래스가 사용하는 식별자 타입을 지정하면 된다.

```java
public interface JpaRepository<T, ID> 
    extends PagingAndSortingRepository<T, ID>, QueryByExampleExecutor<T> {
    ...
}
```

```java
public interface MemberRepository extends JpaRepository<Member, Long> {
}
```

Spring Data module 안에 `Repository, CrudRepository, PagingAndSortingRepository` 가 있는데 이것은 Spring Data Project가 공통으로 사용하는 인터페이스다. Spring Data JPA가 제공하는 `JpaRepository` 는 여기에 추가로 JPA에 특화된 기능을 제공한다.

<br>

## JpaRepository 상속 시 사용할 수 있는 주요 메소드

`save(S)`
- 새로운 엔티티는 저장하고 이미 있는 엔티티는 수정한다.
- 엔티티에 식별자 값이 없으면 `EntityManager.persist()` 를 호출하고, 있으면 `EntityManager.merge()` 를 호출한다.
- 필요하다면 Spring Data JPA의 기능을 확장해서 신규 엔티티 판단 전략을 변경할 수 있다.

`delete(T)` : 엔티티 하나를 삭제한다. 내부에서 `EntityManager.remove()` 를 호출한다.

`findOne(ID)` : 엔티티 하나를 조회한다. 내부에서 `EntityManager.find()` 를 호출한다.

`getOne(ID)` : 엔티티를 프록시로 조회한다. 내부에서 `EntityManager.getReference()` 를 호출한다.

`findAll(...)` : 모든 엔티티를 조회한다. 정렬(Sort)이나 페이징(Pageable) 조건을 파라미터로 제공할 수 있다.

<br>

## 쿼리 메소드 기능

**인터페이스에 메소드만 선언하면 해당 메소드의 이름으로 적절한 JPQL을 생성해서 실행시켜주는 기능**이다. Spring Data JPA가 제공하는 쿼리 메소드 기능은 크게 3가지가 있다. 

- 메소드 이름으로 쿼리 생성
- 메소드 이름으로 JPA Named Query 호출
- `@Query` 어노테이션을 사용해서 `Repository` 인터페이스에 쿼리 직접 정의

<br>

### (1) 메소드 이름으로 쿼리 생성

```java
/**
 * 이메일과 이름으로 회원을 조회하기 위한 메소드 정의
 */
public interface MemberRepository extends JpaRepository<Member, Long> {
    List<Member> findByEmailAndName(String email, String name);
}
```

Spring Data JPA의 정해진 규칙에 따라 메소드 이름을 지어야 한다. 참고로 엔티티의 필드명이 변경되면 인터페이스에 정의한 메소드 이름도 꼭 함께 변경해야 한다. 그렇지 않으면 애플리케이션을 시작하는 시점에 오류가 발생한다. 

<br>

### (2) JPA Named Query

메소드 이름으로 JPA Named Query를 호출하는 기능을 제공한다. 

```java
@Entity
@NamedQuery(
        name = "Member.findByUsername",
        query = "select m from Member m where m.username = :username")
public class Member {
    ...
}
```

정의한 Named Query를 Spring data JPA에서는 메소드 이름만으로 호출할 수 있다. Spring data JPA는 선언한 `{도메인 클래스}.{메소드 이름}` 으로 Named Query를 찾아서 실행한다. 실행할 Named Query가 없으면 메소드 이름으로 쿼리 생성 전략을 사용한다. (필요하면 전략 변경 가능)

```java
// Member.findByUsername 이라는 Named 쿼리를 찾아서 실행함
public interface MemberRepository extends JpaRepository<Member, Long> {
    List<Member> findByUsername(@Param("username") String username);
}
```

<br>

### (3) @Query, Repository 메소드에 쿼리 정의

Repository 메소드에 직접 쿼리를 정의하려면 `@Query` 어노테이션을 사용한다. 이 방법은 실행할 메소드에 정적 쿼리를 직접 작성하므로 이름 없는 Named Query라 할 수 있다. 또한 JPA Named Query처럼 애플리케이션 실행 시점에 문법 오류를 발견할 수 있는 장점이 있다. 

```java
@Query("select m from Member m where m.username = ?1")
Member findByUsername(String username);
```

Native SQL을 사용하려면 `@Query(nativeQuery = true)` 로 설정하면 된다. 

```java
@Query(value = "SELECT * FROM MEMBER WHERE USERNAME = ?0", nativeQuery = true)
Member findByUsername(String username);
```

<br>

### 파라미터 바인딩

Spring data JPA는 위치 기반, 이름 기반 파라미터 바인딩을 모두 지원한다. 

```java
select m from Member m where m.username = ?1    // 위치 기반
select m from Member m where m.username = :name // 이름 기반
```

default는 위치 기반 바인딩을 사용한다. 이름 기반 바인딩을 사용하려면 `@Param` 을 사용하면 된다. 코드 가독성과 유지보수를 위해 이름 기반 바인딩을 사용하는 것이 좋다.

```java
@Query("select m from Member m where m.username = :name")
Member findByUsername(@Param("name") String username);
```

<br>

### 벌크성 수정 쿼리

```java
// JPA를 사용한 벌크성 수정 쿼리
int bulkPriceUp(String stockAmount) {
    String qlString = "update Product p set p.price = p.price * 1.1 where p.stockAmount < :stockAmount";

    int resultCount = em.createQuery(qlString)
            .setParameter("stockAmount", stockAmount)
            .executeUpdate();
}
```

Spring Data JPA에서 벌크성 수정, 삭제 쿼리는 `@Modifying` 을 사용하면 된다. 벌크성 쿼리를 실행하고 나서 영속성 컨텍스트를 초기화하고 싶으면 `clearAutomatically = true` 로 설정하면 된다.

```java
// Spring Data JPA를 사용한 벌크성 수정 쿼리
@Modifying
@Query("update product p set p.price = p.price * 1.1 where p.stockAmount < :stockAmount")
int bulkPriceUp(@Param("stockAmount") String stockAmount);
```

<br>

### 반환 타입

Spring Data JPA는 유연한 반환 타입을 지원하는데 결과가 한 건 이상이면 컬렉션 인터페이스를 사용하고, 단건이면 반환 타입을 지정한다.

```java
List<Member> findByName(String name);  // 컬렉션
Member findByEmail(String email);      // 단건
```

조회 결과가 없으면 컬렉션은 빈 컬렉션을 반환하고, 단건은 null을 반환한다. 단건을 기대하고 반환 타입을 지정했는데 결과가 2건 이상 조회되면 예외가 발생한다.

참고로 단건으로 지정한 메소드를 호출하면 내부에서 JPQL의 `Query.getSingleResult()` 를 호출한다. 이 메소드를 호출했을 때 조회 결과가 없으면 `javax.persistence.NoResultException` 이 발생하는데 Spring Data JPA는 단건을 조회할 때 이 예외가 발생하면 예외를 무시하고 대신에 null을 반환한다.

<br>

## 페이징과 정렬

Spring Data JPA는 쿼리 메소드에 페이징과 정렬 기능을 사용할 수 있도록 2가지 파라미터를 제공한다. 

- `org.springframework.data.domain.Sort` : 정렬 기능
- `org.springframework.data.domain.Pageable` : 페이징 기능(내부에 Sort 포함)

다음과 같이 파라미터에 `Pageable` 을 사용하면 반환 타입으로 `List` 나 `Page` 를 사용할 수 있다. 반환 타입으로 `Page` 를 사용하면 Spring Data JPA는 페이징 기능을 제공하기 위해 검색된 전체 데이터 건수를 조회하는 count 쿼리를 추가로 호출한다.

```java
// count 쿼리 사용
Page<Member> findByName(String name, Pageable pageable);

// count 쿼리 사용 안함
List<Member> findByName(String name, Pageable pageable);

List<Member> findByName(String name, Sort sort);
```

<br>

**(페이징, 정렬 예제 코드)**

- **검색 조건** : 이름이 김으로 시작하는 회원
- **정렬 조건** : 이름으로 내림차순
- **페이징 조건** : 첫 번째 페이지, 페이지당 보여줄 데이터는 10건

```java
public interface MemberRepository extends JpaRepository<Member, Long> {
    Page<Member> findByNameStartingWith(String name, Pageable pageable);
}
```

```java
/**
 * 페이징 조건과 정렬 조건 설정
 * Page는 인터페이스이므로 실제 사용할 때는 Page 구현체인 PageRequest를 사용한다.
 */
PageRequest pageRequest = PageRequest.of(0, 10, Sort.by(Sort.Direction.DESC, "name"));

Page<Member> result = memberRepository.findByNameStartingWith("김", pageRequest);

List<Member> members = result.getContent();     // 조회된 데이터
int totalPages = result.getTotalPages();        // 전체 페이지 수
boolean hasNextPage = result.hasNext();         // 다음 페이지 존재 여부
```

<br>

### 힌트

JPA 쿼리 힌트를 사용하려면 `@QueryHints` 를 사용하면 된다. 참고로 SQL 힌트가 아니라 JPA 구현체에게 제공하는 힌트다.

```java
@QueryHints(value = { @QueryHint(name = "org.hibernate.readOnly", value = "true") },
        forCounting = true)
Page<Member> findByName(String name, Pageable pageable);
```

`forCounting` 속성은 반환 타입으로 Page 인터페이스를 설정하면 추가로 호출되는 페이징을 위한 count 쿼리에도 쿼리 힌트를 적용할지를 설정하는 옵션이다. (default : true)

<br>

### Lock

쿼리 시 락을 걸려면 `@Lock` 을 사용하면 된다.

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
List<Member> findByName(String name);
```

<br>

## 명세(Specification)

도메인 주도 설계라는 책은 명세라는 개념을 소개하는데, Spring Data JPA는 JPA Criteria 로 이 개념을 사용할 수 있도록 지원한다. 명세를 이해하기 위한 핵심 단어는 술어(Predicate) 인데 이것은 단순히 참이나 거짓으로 평가된다. 그리고 이것은 AND, OR 같은 연산자로 조합할 수 있다. 예를 들어 데이터를 검색하기 위한 제약 조건 하나하나를 술어라 할 수 있다. 이 술어를 Spring Data JPA는 `Specification` 클래스로 정의했다.

`Specification` 은 컴포지트 패턴으로 구성되어 있어서 여러 `Specification` 을 조합할 수 있다. 따라서 다양한 검색 조건을 조립해서 새로운 검색 조건을 쉽게 만들 수 있다.

명세 기능을 사용하려면 `Repository` 클래스에서 `JpaSpecificationExecutor` 인터페이스를 상속받으면 된다.

```java
public interface OrderRepository 
    extends JpaRepository<Order, Long>, JpaSpecificationExecutor<Order> {
}
```

```java
public interface JpaSpecificationExecutor<T> {
    Optional<T> findOne(@Nullable Specification<T> spec);
    List<T> findAll(@Nullable Specification<T> spec);
    Page<T> findAll(@Nullable Specification<T> spec, Pageable pageable);
    List<T> findAll(@Nullable Specification<T> spec, Sort sort);
    long count(@Nullable Specification<T> spec);
}
```

`JpaSpecificationExecutor` 의 메소드들은 `Specification` 을 파라미터로 받아서 검색 조건으로 사용한다. `Specifications` 는 명세들을 조립할 수 있도록 도와주는 클래스인데 `where(), and(), or(), not()` 메소드를 제공한다.

```java
/**
 * 명세 사용 코드
 * 회원 이름 명세(memberName)와 주문 상태 명세(isOrderStatus)를 and로 조합해서 검색 조건으로 사용한다.
 */
public List<Order> findOrders(String name) {
    List<Order> result = orderRepository.findAll(Specification.where(memberName(name)).and(isOrderStatus()));
    return result;
}
```

명세를 정의하려면 `Specification` 인터페이스를 구현하면 된다. 명세를 정의할 때는 `toPredicate()` 메소드만 구현하면 되는데 JPA Criteria의 `Root, CriteriaQuery, CriteriaBuilder` 클래스가 모두 파라미터로 주어진다. 이 파라미터들을 활용해서 적절한 검색 조건을 반환하면 된다.

```java
/**
 * 명세 정의 코드
 */
public class OrderSpec {

    public static Specification<Order> memberName(final String memberName) {
        return new Specification<Order>() {
            @Override
            public Predicate toPredicate(Root<Order> root,
                                         CriteriaQuery<?> query,
                                         CriteriaBuilder builder) {

                if (StringUtils.isEmpty(memberName))
                    return null;

                Join<Order, Member> m = root.join("member", JoinType.INNER);

                return builder.equal(m.get("name"), memberName);
            }
        };
    }

    public static Specification<Order> isOrderStatus() {
        return new Specification<Order>() {
            @Override
            public Predicate toPredicate(Root<Order> root,
                                         CriteriaQuery<?> query,
                                         CriteriaBuilder builder) {

                return builder.equal(root.get("status"), OrderStatus.ORDER);
            }
        };
    }
}
```

<br>

## 사용자 정의 Repository 구현

Spring Data JPA로 Repository를 개발하면 인터페이스만 정의하고 구현체는 만들지 않는다. 하지만 다양한 이유로 메소드를 직접 구현해야 할 때도 있다. 그렇다고 리포지토리를 직접 구현하면 공통 인터페이스가 제공하는 기능까지 모두 구현해야 한다. Spring Data JPA는 이런 문제를 우회해서 필요한 메소드만 구현할 수 있는 방법을 제공한다. 

먼저 직접 구현할 메소드를 위한 사용자 정의 인터페이스를 작성해야 한다. (이 때 인터페이스 이름은 자유롭게 지으면 된다.)

```java
public interface MemberRepositoryCustom {
    public List<Member> findMemberCustom();
}
```

사용자 정의 인터페이스를 구현할 클래스를 작성한다. 이 때 클래스 이름을 짓는 규칙이 있는데 `리포지토리 인터페이스 이름 + Impl` 로 지어야 한다. 이렇게 하면 Spring Data JPA가 사용자 정의 구현 클래스로 인식한다.

```java
public class MemberRepositoryImpl implements MemberRepositoryCustom {

    @Override
    public List<Member> findMemberCustom() {
        /* 사용자 정의 구현 */
    }
}
```

마지막으로 리포지토리 인터페이스에서 사용자 정의 인터페이스를 상속 받으면 된다.

```java
public interface MemberRepository
    extends JpaRepository<Member, Long>, MemberRepositoryCustom {
}
```

만약 사용자 정의 구현 클래스 이름 끝에 Impl 대신 다른 이름을 붙이고 싶다면 `repository-impl-postfix` 속성을 변경하면 된다. 참고로 `Impl` 이 기본값이다.

```java
// Java Configuration에서는 repositoryImplementationPostfix로 설정
@EnableJpaRepositories(basePackages = "com.corgi.jpastudy.repository",
        repositoryImplementationPostfix = "Impl")
```

<br>

## Web 확장

Spring Data project는 Spring MVC에서 사용할 수 있는 편리한 기능을 제공한다. 식별자로 도메인 클래스를 바로 바인딩해주는 도메인 클래스 컨버터 기능과 페이징, 정렬 기능을 알아보자.

<br>

### 설정

Spring Data가 제공하는 Web 확장 기능을 활성화하려면 `SpringDataWebConfiguration` 을 Bean으로 등록하면 된다. 혹은 JavaConfig 를 사용하여 `@EnableSpringDataWebSupport` 를 사용하면 된다.

```java
@Configuration
@EnableWebMvc
@EnableSpringDataWebSupport
public class WebAppConfig {
    ...
}
```

설정을 완료하면 도메인 클래스 컨버터와 페이징과 정렬을 위한 `HandlerMethodArgumentResolver` 가 Bean으로 등록된다. 여기서 등록되는 도메인 클래스 컨버터는 `DomainClassConverter` 다.

<br>

### 도메인 클래스 컨버터 기능

도메인 클래스 컨버터는 HTTP 파라미터로 넘어온 엔티티의 아이디로 엔티티 객체를 찾아서 바인딩해준다. 예를 들어 특정 회원을 수정하는 화면을 보여주려면 Controller는 HTTP 요청으로 넘어온 회원의 아이디를 사용해서 Repository를 통해 회원 엔티티를 조회해야 한다. 

```java
@RequiredArgsConstructor
@Controller
public class MemberController {

    private final MemberRepository memberRepository;

    @RequestMapping(value = "/member/memberUpdateForm")
    public String memberUpdateForm(@RequestParam("id") Long id, Model model) {

        Member member = memberRepository.findOne(id);
        model.addAttribute("member", member);
        return "member/memberSaveForm";
    }
}
```

도메인 클래스 컨버터를 적용하면 HTTP 요청으로 회원 id를 받지만 도메인 클래스 컨버터가 중간에 동작해서 회원 엔티티를 객체로 변환해서 넘겨준다. 따라서 컨트롤러를 다음과 같이 단순하게 사용할 수 있다. 참고로 도메인 클래스 컨버터는 해당 엔티티와 관련된 Repository를 사용해서 엔티티를 찾는다. 

```java
@RequiredArgsConstructor
@Controller
public class MemberController {

    private final MemberRepository memberRepository;

    @RequestMapping(value = "/member/memberUpdateForm")
    public String memberUpdateForm(@RequestParam("id") Member member, Model model) {
        model.addAttribute("member", member);
        return "member/memberSaveForm";
    }
}
```

<br>

> **주의사항**<br><br>
> 도메인 클래스를 통해 넘어온 회원 엔티티를 컨트롤러에서 직접 수정해도 실제 DB에는 반영되지 않는다. 참고로 이것은 Spring Data와는 관련이 없고 순전히 영속성 컨텍스트의 동작 방식과 관련이 있다.
>    - OSIV를 사용하지 않으면 조회한 엔티티는 준영속 상태다. 따라서 변경 감지 기능이 동작하지 않는다. 만약 수정한 내용을 DB에 반영하고 싶으면 병합(merge)을 사용해야 한다.
>    - OSIV를 사용하면 조회한 엔티티는 영속 상태다. OSIV의 특성상 컨트롤러와 뷰에서는 영속성 컨텍스트를 플러시하지 않는다. 따라서 수정한 내용을 DB에 반영하지 않는다. 만약 수정한 내용을 DB에 반영하고 싶으면 트랜잭션을 시작하는 서비스 계층을 호출해야 한다.

<br>

### 페이징과 정렬 기능

Spring Data가 제공하는 페이징과 정렬 기능을 Spring MVC에서 편리하게 사용할 수 있도록 `HandlerMethodArgumentResolver` 를 제공한다. 

- **페이징 기능** : `PageableHandlerMethodArgumentResolver`
- **정렬 기능** : `SortHandlerMethodArgumentResolver`

```java
@RequiredArgsConstructor
@Controller
public class MemberController {

    private final MemberService memberService;

    @RequestMapping(value = "/members", method = RequestMethod.GET)
    public String list(Pageable pageable, Model model) {

        Page<Member> page = memberService.findMembers(pageable);
        model.addAttribute("members", page.getContent());
        return "members/memberList";
    }
}
```

파라미터로 `Pageable` 을 받은 것을 확인할 수 있다. `Pageable` 을 사용하면 `page, size, sort` 같은 파라미터를 받아 페이징과 정렬을 처리할 수 있다.

```java
/members?page=0&size=20&sort=name,desc&sort=address.city
```

<br>

### 접두사

사용해야 할 페이징 정보가 둘 이상이면 접두사를 사용해서 구분할 수 있다. 접두사는 Spring이 제공하는 `@Qualifier` 를 사용한다. 그리고 `{접두사명}_` 로 구분한다.

```java
public String list(
    @Qualifier("member") Pageable memberPageable,
    @Qualifier("order") Pageable orderPageable, ...)
```

```java
/members?member_page=0&order_page=1
```

<br>

### 기본값

`Pageable` 의 기본값은 page=0, size=20이다. 만약 기본값을 변경하고 싶으면 `@PageableDefault` 를 사용하면 된다.

```java
@RequestMapping(value = "/members_page", method = RequestMethod.GET)
public String list(@PageableDefault(size = 12, sort = "name", direction = Sort.Direction.DESC) Pageable pageable) {
    ...
}
```

<br>

## Spring Data JPA가 사용하는 구현체

Spring Data JPA가 제공하는 공통 인터페이스는 `SimpleJpaRepository` 클래스가 구현한다.

```java
@Repository
@Transactional(readOnly = true)
public class SimpleJpaRepository<T, ID> implements JpaRepositoryImplementation<T, ID> {

    @Transactional
    @Override
    public <S extends T> S save(S entity) {

        Assert.notNull(entity, "Entity must not be null.");

        if (entityInformation.isNew(entity)) {
            em.persist(entity);
            return entity;
        } else {
            return em.merge(entity);
        }
    }
}
```

<br>

**@Repository 적용**

JPA 예외를 스프링이 추상화한 예외로 변환한다.

<br>

**@Transactional 트랜잭션 적용**

JPA의 모든 변경은 트랜잭션 안에서 이루어져야 한다. Spring Data JPA가 제공하는 공통 인터페이스를 사용하면 데이터를 변경(등록, 수정, 삭제)하는 메소드에 `@Transactional` 로 트랜잭션 처리가 되어 있다. 따라서 서비스 계층에서 트랜잭션을 시작하지 않으면 Repository에서 트랜잭션을 시작한다. 물론 서비스 계층에서 트랜잭션을 시작했으면 Repository도 해당 트랜잭션을 전파받아서 그대로 사용한다.

<br>

**@Transactional(readOnly = true)**

데이터를 조회하는 메소드에는 `readOnly = true` 옵션이 적용되어 있다. 데이터를 변경하지 않는 트랜잭션에서 `readOnly = true` 를 사용하면 플러시를 생략해서 약간의 성능 향상을 얻을 수 있다. 

<br>

**save()**

저장할 엔티티가 새로운 엔티티면 저장(persist)하고 이미 있는 엔티티면 병합(merge)한다. 새로운 엔티티를 판단하는 기본 전략은 엔티티의 식별자로 판단한다. 식별자가 객체일 때 null, 자바 기본 타입일 때 숫자 0 값이면 새로운 엔티티로 판단한다.

<br>

## Spring Data JPA와 QueryDSL 통합

Spring Data JPA는 2가지 방법으로 QueryDSL을 지원한다. 

- `QueryDslPredicateExecutor`
- `QueryDslRepositorySupport`

<br>

### (1) QueryDslPredicateExecutor

다음처럼 Repository에서 `QueryDslPredicateExecutor` 를 상속받으면 ItemRepository에서 QueryDSL을 사용할 수 있다.

```java
public interface ItemRepository
        extends JpaRepository<Item, Long>, QuerydslPredicateExecutor<Item> {
}
```

```java
QItem item = QItem.item;
Iterable<Item> result = itemRepository.findAll(
    item.name.contains("장난감").and(item.price.between(10000, 20000))
);
```

`QueryDslPredicateExecutor` 인터페이스에는 QueryDSL을 검색 조건으로 사용하면서 Spring Data JPA가 제공하는 페이징과 정렬 기능도 함께 사용할 수 있다. 하지만 `QueryDslPredicateExecutor`는 join, fetch를 함께 사용할 수 없어 QueryDSL이 제공하는 다양한 기능을 사용하려면 `QueryDslRepositorySupport` 를 사용해야 한다.

<br>

### (2) QueryDslRepositorySupport

QueryDSL의 모든 기능을 사용하려면 JPAQuery 객체를 직접 생성해서 사용하면 된다. 이 때 Spring Data JPA가 제공하는 `QueryDslRepositorySupport` 를 상속 받아 사용하면 조금 더 편리하게 QueryDSL을 사용할 수 있다.

```java
public interface CustomOrderRepository {
    public List<Order> search(OrderSearch orderSearch);
}
```

Spring Data JPA가 제공하는 공통 인터페이스는 직접 구현할 수 없기 때문에 사용자 정의 Repository를 만들었다. `QueryDslRepositorySupport` 를 사용하는 코드는 다음과 같다.

```java
public class OrderRepositoryImpl
        extends QuerydslRepositorySupport implements CustomOrderRepository {

    public OrderRepositoryImpl() {
        super(Order.class);
    }

    @Override
    public List<Order> search(OrderSearch orderSearch) {

        QOrder order = QOrder.order;
        QMember member = QMember.member;

        JPQLQuery query = from(order);

        if (StringUtils.hasText(orderSearch.getMemberName())) {
            query.leftJoin(order.member, member)
                    .where(member.name.contains(orderSearch.getMemberName()));
        }

        if (orderSearch.getOrderStatus() != null) {
            query.where(order.status.eq(orderSearch.getOrderStatus()));
        }

        return query.list(order);
    }
}
```

`QueryDslRepositorySupport` 의 핵심 기능은 다음과 같다.

```java
@Repository
public abstract class QuerydslRepositorySupport {

    // 엔티티 매니저 반환
    protected EntityManager getEntityManager() {
        return entityManager;
    }

    // from 절 반환
    protected JPQLQuery<Object> from(EntityPath<?>... paths) {
        return getRequiredQuerydsl().createQuery(paths);
    }

    // QueryDSL delete 절 반환
    protected DeleteClause<JPADeleteClause> delete(EntityPath<?> path) {
        return new JPADeleteClause(getRequiredEntityManager(), path);
    }

    // QueryDSL update 절 반환
    protected UpdateClause<JPAUpdateClause> update(EntityPath<?> path) {
        return new JPAUpdateClause(getRequiredEntityManager(), path);
    }

    // Spring Data JPA가 제공하는 QueryDSL을 편하게 사용하도록 돕는 헬퍼 객체 반환
    @Nullable
    protected Querydsl getQuerydsl() {
        return this.querydsl;
    }
}
```

<br>

## 참고 자료
- 자바 ORM 표준 JPA 프로그래밍