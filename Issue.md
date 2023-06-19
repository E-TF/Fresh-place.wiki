### #1. 엔티티 추가

ORM인 JPA를 사용했다. 스프링은 추상화를 통해 하이버네이트 프레임워크를 JPA 인터페이스를 둠으로서 편리하게 자동구성한다. 

내가 질문한 내용 : **왜 setter를 사용하면 안되는지?**

답변 내용 : setter를 통해 필드를 변경할때 public하게 열려 있으면 악의적인 목적에서 사용될 수 있다. update 메서드를 통해 객체가 서로에게 메시지를 보내는 형태를 두는게 좋은 방법일 수도 있음

- 불필요한 Wrapper타입 제거
- Setter가 필요한 부분에도 Setter를 안넣어서 문제가 발생하지 않는가?
- LAZY가 기본값임에도 추가 설정을 페치타입에 하지 않는지
- EAGER가 기본 값이 ferch type을 그대로 두면 문제가 발생하지 않는가?
- **idClass에서는 처음에 복합키때 사용했는데 @GeneratedValue를 사용하기위해 식별관계를 비식별 관계로 변경했음.**

1. BaseEntity는 추상 클래스임을 명시함으로서 객체 생성을 위하느 클래스가 아니라는것을 정확하게 명시함.

```
@Getter
@MappedSuperclass
@EntityListeners({AuditingEntityListener.class})
public abstract class BaseEntity {

    @CreatedDate
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}
```

1. @Data 어노테이션보다 반드시 필요한 어노테이션을 사용함.
2. DB의 컬럼이 notnull이면 굳이 래퍼 클래스보단 private타입을 사용함.
3. 기본 생성자가 없음(이땐 엔티티 생성 시 빌더를 사용하지 않았음.)

### #2. Spring Security JWT 인증/인가 구현

1. CORS 설정
2. 프로퍼티로 secret key값을 관리
3. static으로 변경되지 않는 예외 객체를 관리
4. else if 문은 if문으로 변경
5. **jackson라이브러리 사용가능한데 Gson으로 왜 사용했지? → 이건 당시 직렬화 문제때문에 사용한건데 정확하게 무슨 예외였는지 기억이 안난다.** 
6. 상수를 클래스 변수 위로 올리는 컨벤션 사용하기
7. **PasswordEncoder를 처음엔 BCryptPasswordEncoder인 구현체에 의존했지만 추상화에 의존해야 하기 때문에 변경 → SOLID 원칙을 지키기 위한 연습이라고 보면 됨.**

### #3. 프로필 관리하기

1. Restful한 네이밍으로 URL관리해야함
2. member ID 업데이트 부분에서 아이디 선점에 대한 동시성 문제가 발생함.
3. 생성자를 빌더 패턴 or 정적 팩토리 메서드로 변경해보는것은 어떰?
4. 컨트롤러 레벨로 엔티티 내리면 문제가 발생함.
5. **처음엔 Runnable을 받았지만 Supplier를 제시하여 두가지 사용함. 쿼리를 return받고 싶을 때가 있을수도 있으니까.** 

### #4. 배송지 관리하기

1. 트랜잭션 레벨 밖에서 즉 컨트롤러까지 엔티티 꺼내지마라.
2. 엔티티 dto등의 문제로 퍼사드를 적용하였고, 이를 통해 **트랜잭션 전파 레벨도 변경하**게 됐다.

### #6. 퍼사드

1. F 컨베션 클래스 네임
2. @transaction을 걸때 private 설정을 하지 못해서 public으로 열었지만 이 부분은 직접 호출되면 안되는 메서드 였음. 따라서 접근제어자를 변경하였음.
3. 출력용일땐 Object로 받지말고 String으로 정확하게 받아라. → 제네릭을 사용하는건 어떰? 고민해볼 문제.
4. **불필요한 log제거해라. → 자바 성능 튜닝 이야기에서 log를 예외용 외에 사용하면 나타나는 문제점에 대해 제시했음.** 

### #7. 상품조회 와 이미지 업로드

1. 카테고리 테이블을 삭제하고 **enum으로 관리**한 이유
2. 캐시를 처음으로 사용했고, 로컬캐시와 글로벌 캐시에 대한 차이점에 대해 생각한 결과 처음 **redis를 사용**함.
3. **MultipartFile에 대한 내용. 이땐 내부 스트림에서 한번 사용한걸 다시 사용할때 문제가 된거로 기억하는데 spring Boot 공식문서 읽다가 ViewResolver에서 MultipartResolver가 있다는것도 알게됨.**

### #8. 장바구니와 쿠키

1. 컨트롤러에서 비지니스 로직 수행할땐 서비스 말고도 Util을 사용할 수 있음. CookieUtils!
2. 매직넘버 절대 금지!

### #9. 카카오페이 API로 결제 구현하기

1. `PrincipalUtils` 을 만들자. → 비로그인 시 사용할때 예외처리해줌,
2. Jasypt로 인코딩시켜서 원격에 올리기
3. SecurityContext에 Authentication객체 없어도 NPE가 발생하지 않는 이유
    1. https://github.com/E-TF/Fresh-place/issues/23

### **#25 축소파일을 비동기로 업로드하기**

1. 비동기 작업 실패 시 failover처리를 어떻게 했더라? 메일 보내기
2. CompletableFuture를 사용해보자.

### #31 주문 요청에 대한 성공

1. 스레드 풀을 고정된 크기로 사용했을 때 문제점이 있다. 
2. Converter를 사용해서 상태코드를 DB에서 가져오기

### #32 주문 정보 조회하기

1. ResponseEntity를 사용하지 않은 이유
2. @ToString을 주의해서 사용해야 하는 이유

### #35. 주문 취소

1. 불변성을 위해 변수에 final을 붙여주자
2. MVC에서 상태 변경 메서드가 엔티티에 있으면 왜 안될까?
3. 트랜잭션 접근 제어자를 protected로 사용하면 안되는 이유
    1. https://github.com/E-TF/Fresh-place/issues/36

### #34. PNG를 JPEG로 변경

1. 무조건 JPEG로 변경하는것은 베스트가 아니다

### #43. 리프래시 토큰 도입기