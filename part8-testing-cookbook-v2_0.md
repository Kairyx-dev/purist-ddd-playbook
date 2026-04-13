# [Part 8] Testing Cookbook — 모듈 유형별 테스트 전략

> DDD/헥사고날/Spring Modulith 멀티 모듈 프로젝트의 계층별·모듈별 테스트 전략, 안티패턴, AI 테스트 생성 지침

**Version: v2.0**

> **요구 수준 키워드**: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

> **범위**: 본 문서는 "각 모듈을 어떻게 테스트하는가"를 다룬다. 테스트 인프라(Base Test, Testcontainers Singleton, Fixture)는 Part 9 §3, ArchUnit 규칙은 Part 9 §4 참조.

> **예제 도메인**: Identity BC — User Aggregate. Part 7(Reference Implementation)의 코드와 시그니처가 일치한다.

---

## 목차

1. [테스트 전략 & 원칙](#1-테스트-전략--원칙) — 피라미드, 비율, 안티패턴
2. [Domain 테스트](#2-domain-테스트) — 순수 Java, Entity/VO/Event
3. [Domain Property-Based Testing](#3-domain-property-based-testing) — jqwik
4. [Application 테스트 — Mock Port](#4-application-테스트--mock-port) — Mockito
5. [Application 테스트 — In-Memory Adapter](#5-application-테스트--in-memory-adapter) — Huttunen 패턴
6. [Adapter Input API 테스트](#6-adapter-input-api-테스트) — @WebMvcTest / RestTestClient
7. [Adapter Input Event 테스트](#7-adapter-input-event-테스트) — @ApplicationModuleTest + Scenario
8. [Adapter Input WS 테스트](#8-adapter-input-ws-테스트) — WebSocket
9. [Adapter Output Persist 테스트](#9-adapter-output-persist-테스트) — Testcontainers + jOOQ
10. [Adapter Output External 테스트](#10-adapter-output-external-테스트) — WireMock
11. [Configuration 테스트](#11-configuration-테스트) — TX 프록시, EventTranslator
12. [Modulith 모듈 테스트](#12-modulith-모듈-테스트) — ApplicationModules.verify(), PublishedEvents
13. [E2E 테스트](#13-e2e-테스트) — @SpringBootTest, 핵심 경로만
14. [Contract Test](#14-contract-test) — Spring Cloud Contract
15. [AI 테스트 생성 지침](#15-ai-테스트-생성-지침) — 체크리스트, 안티패턴, 생성 순서

---

## 1. 테스트 전략 & 원칙

### 1.1 테스트 피라미드

| 계층 | 비율 | Spring Context | 도구 | 속도 |
|------|:---:|:---:|------|:---:|
| **Domain** | 70% | ❌ 금지 | JUnit + AssertJ + jqwik | ★★★ 최빠름 |
| **Application** | 15% | ❌ 금지 | JUnit + Mockito (또는 In-Memory) | ★★★ |
| **Adapter 통합** | 10% | ✅ 최소 | Testcontainers + jOOQ + WireMock | ★★ |
| **Modulith 모듈** | — | ✅ 모듈 단위 | @ApplicationModuleTest + Scenario | ★★ |
| **E2E** | 5% | ✅ 전체 | RestTestClient + @SpringBootTest | ★ 느림 |

### 1.2 핵심 원칙

| 원칙 | 근거 |
|------|------|
| **Domain 테스트에 Spring 금지** | `new`/`create()`로 객체 생성. D-1 |
| **Application 테스트에 Spring 금지** | Port를 Mock 또는 In-Memory 구현 |
| **Adapter는 실제 인프라로 테스트** | Testcontainers(DB), WireMock(외부 API). InMemory DB 금지 |
| **Instant.now() 금지** | 테스트에서도 고정 `Instant` 사용 (D-4) |
| **reconstitute() 사용** | Fixture에서 Aggregate 복원 시 `reconstitute()` (AD-5) |
| **Contract-First TDD** | 인간이 테스트(계약) 먼저 → AI가 구현. Part 6 §10 |

### 1.3 글로벌 안티패턴

```java
// ❌ BAD: Domain 테스트에서 Spring Boot 시작
@SpringBootTest  // 절대 금지
class UserTest { ... }

// ❌ BAD: Application 테스트에서 실제 DB 연결
@Autowired SaveUserPort savePort;  // Mock이어야 함

// ❌ BAD: 모든 곳에서 E2E 테스트
// "E2E가 확실하니까 단위 테스트 안 해도 되지?" → 아키텍처 붕괴의 시작

// ❌ BAD: H2 In-Memory DB로 Adapter 테스트
// H2는 PostgreSQL과 SQL 방언이 다름. 운영에서만 터지는 버그 발생

// ❌ BAD: Instant.now()
var user = User.create(name, email, pw, Instant.now());  // 비결정적 테스트

// ✅ GOOD: 고정 시각
private static final Instant NOW = Instant.parse("2026-01-01T00:00:00Z");
var user = User.create(name, email, pw, NOW);
```

---

## 2. Domain 테스트

> **원칙**: Spring 없이 순수 Java. `new`/`create()`로 객체 생성, AssertJ로 검증.

### 2.1 Aggregate 생성 + 이벤트 검증

```java
// boilerplate-identity-domain/src/test/java
class UserTest {

    private static final Instant NOW = Instant.parse("2026-01-01T00:00:00Z");

    @Test
    void create_정상_이벤트발행() {
        var user = User.create(
            new UserName("홍길동"), new Email("test@example.com"),
            new HashedPassword("hashed_pw"), NOW
        );
        assertThat(user.id()).isNotNull();
        assertThat(user.status()).isEqualTo(UserStatus.ACTIVE);

        var events = user.pullDomainEvents();
        assertThat(events).hasSize(1)
            .first().isInstanceOf(UserRegisteredEvent.class);

        var event = (UserRegisteredEvent) events.get(0);
        assertThat(event.aggregateId()).isEqualTo(user.id().value());
        assertThat(event.occurredAt()).isEqualTo(NOW);
        assertThat(event.aggregateVersion()).isEqualTo(0L);
    }

    @Test
    void create_null_파라미터_실패() {
        assertThatThrownBy(() -> User.create(null, new Email("a@b.com"), new HashedPassword("pw"), NOW))
            .isInstanceOf(NullPointerException.class);  // D-14
    }
}
```

### 2.2 VO 자체 검증

```java
class EmailTest {
    @Test
    void 유효한_이메일() {
        assertThat(new Email("user@example.com").value()).isEqualTo("user@example.com");
    }

    @Test
    void 잘못된_형식_거부() {
        assertThatThrownBy(() -> new Email("invalid"))
            .isInstanceOf(IllegalArgumentException.class);
    }
}
```

### 2.3 상태 전이 + 비정상 경로

```java
@Test
void 정지된_사용자_재정지_실패() {
    var user = User.create(new UserName("홍"), new Email("a@b.com"), new HashedPassword("p"), NOW);
    user.suspend(NOW.plusSeconds(1));

    assertThatThrownBy(() -> user.suspend(NOW.plusSeconds(2)))
        .isInstanceOf(UserAlreadySuspendedException.class);
}
```

### 2.4 Domain 테스트 안티패턴

```java
// ❌ BAD: reconstitute() 대신 create()로 Fixture 생성
var user = User.create(name, email, pw, NOW);  // 이벤트가 오염됨
user.pullDomainEvents();  // 이벤트 버리기... 왜?
user.suspend(NOW);
assertThat(user.pullDomainEvents()).hasSize(1);  // suspend 이벤트만? 불확실

// ✅ GOOD: reconstitute()로 깨끗한 상태에서 시작
var user = User.reconstitute(userId, name, email, pw, UserStatus.ACTIVE, List.of(), 0L);
user.suspend(NOW);
assertThat(user.pullDomainEvents()).hasSize(1)
    .first().isInstanceOf(UserSuspendedEvent.class);
```

---

## 3. Domain Property-Based Testing

> **jqwik**: VO 불변식을 랜덤 입력으로 검증. "내가 생각하지 못한 입력"을 자동 탐색.

```java
// boilerplate-identity-domain/src/test/java
class EmailPropertyTest {

    @Property
    void 유효한_이메일은_항상_생성_성공(@ForAll("validEmails") String email) {
        assertThatCode(() -> new Email(email)).doesNotThrowAnyException();
    }

    @Property
    void 골뱅이_없는_문자열은_항상_실패(@ForAll @StringLength(min = 1, max = 50) String input) {
        Assume.that(!input.contains("@"));
        assertThatThrownBy(() -> new Email(input))
            .isInstanceOf(IllegalArgumentException.class);
    }

    @Provide
    Arbitrary<String> validEmails() {
        return Combinators.combine(
            Arbitraries.strings().alpha().ofMinLength(1).ofMaxLength(10),
            Arbitraries.strings().alpha().ofMinLength(2).ofMaxLength(10)
        ).as((local, domain) -> local + "@" + domain + ".com");
    }
}
```

> **AI 주의**: Property-Based Testing은 VO 생성 규칙의 경계를 탐색하는 데 최적. 하지만 비즈니스 로직(상태 전이)에는 명시적 시나리오 테스트가 적합.

---

## 4. Application 테스트 — Mock Port

> **원칙**: Port를 Mockito Mock. 오케스트레이션만 검증. Spring Context 금지.

```java
// boilerplate-identity-application/src/test/java
class RegisterUserServiceTest {

    private final LoadUserPort loadPort = mock(LoadUserPort.class);
    private final SaveUserPort savePort = mock(SaveUserPort.class);
    private final Clock clock = Clock.fixed(Instant.parse("2026-01-01T00:00:00Z"), ZoneOffset.UTC);

    private final RegisterUserService sut = new RegisterUserService(loadPort, savePort, clock);

    @Test
    void 정상_등록() {
        when(loadPort.existsByEmail(any())).thenReturn(false);

        var command = new RegisterUserCommand("홍길동", "test@example.com", "hashedPw");
        var result = sut.execute(command);

        assertThat(result.userId()).isNotNull();
        verify(savePort).save(any(User.class));
    }

    @Test
    void 중복_이메일_거부() {
        when(loadPort.existsByEmail(any())).thenReturn(true);

        var command = new RegisterUserCommand("홍길동", "dup@example.com", "pw");
        assertThatThrownBy(() -> sut.execute(command))
            .isInstanceOf(DuplicateEmailException.class);
        verify(savePort, never()).save(any());
    }
}
```

### 4.1 Application 테스트 안티패턴

```java
// ❌ BAD: Application Service 내부에서 비즈니스 판단을 if/else로 테스트
@Test
void 잔액_부족_거부() {
    // Application에서 if (balance < amount) throw... → D-5, A-5 위반
    // 비즈니스 판단은 Domain 내부에서. Application 테스트에서 이런 분기를 보면 설계 오류

// ❌ BAD: Spring Context 로딩
@SpringBootTest  // Application 테스트에서 금지
class RegisterUserServiceTest { ... }

// ❌ BAD: 실제 DB 연결
@Autowired SaveUserPort realPort;  // Mock이어야 함
```

---

## 5. Application 테스트 — In-Memory Adapter

> **Huttunen 패턴**: Mock 대신 Port 인터페이스의 InMemory 구현을 사용. "행위 기반"이 아닌 "상태 기반" 검증.

```java
// boilerplate-identity-application/src/testFixtures/java
class InMemorySaveUserPort implements SaveUserPort {
    private final Map<UserId, User> store = new HashMap<>();

    @Override
    public void save(User user) {
        store.put(user.id(), user);
    }

    public Optional<User> findById(UserId id) {
        return Optional.ofNullable(store.get(id));
    }

    public int size() { return store.size(); }
}
```

```java
class RegisterUserServiceInMemoryTest {

    private final InMemoryLoadUserPort loadPort = new InMemoryLoadUserPort();
    private final InMemorySaveUserPort savePort = new InMemorySaveUserPort();
    private final Clock clock = Clock.fixed(Instant.parse("2026-01-01T00:00:00Z"), ZoneOffset.UTC);
    private final RegisterUserService sut = new RegisterUserService(loadPort, savePort, clock);

    @Test
    void 정상_등록_후_저장_확인() {
        var command = new RegisterUserCommand("홍길동", "test@example.com", "pw");
        var result = sut.execute(command);

        // 상태 기반 검증 (verify() 대신)
        assertThat(savePort.size()).isEqualTo(1);
        var saved = savePort.findById(new UserId(UUID.fromString(result.userId()))).orElseThrow();
        assertThat(saved.email().value()).isEqualTo("test@example.com");
    }
}
```

> **Mock vs In-Memory 비교**:

| 기준 | Mock (Mockito) | In-Memory Adapter |
|------|:---:|:---:|
| 행위 검증 (`verify(savePort).save()`) | ✅ 강점 | ❌ 불가 |
| 상태 검증 (`savePort.findById()`) | ❌ 불가 | ✅ 강점 |
| 구현 부담 | ★ 최소 | ★★ InMemory 구현 필요 |
| 테스트 현실성 | ★★ | ★★★ 실제 저장 흐름 반영 |
| 적합 시점 | 오케스트레이션 순서 검증 | 저장 후 데이터 정합성 검증 |

> **SHOULD**: 두 방식 모두 사용. Mock으로 오케스트레이션, In-Memory로 데이터 정합성.

---

## 6. Adapter Input API 테스트

> REST Controller 테스트. `@WebMvcTest`로 Controller만 로딩.

```java
// boilerplate-identity-adapter-input-api/src/test/java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired private MockMvc mockMvc;
    @MockitoBean private RegisterUserUseCase registerUseCase;
    @MockitoBean private DeleteUserUseCase deleteUseCase;

    @Test
    void 회원가입_201() throws Exception {
        when(registerUseCase.execute(any()))
            .thenReturn(new RegisterUserResult(UUID.randomUUID().toString()));

        mockMvc.perform(post("/api/identity/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"name": "홍길동", "email": "test@example.com", "password": "secure"}
                    """))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.userId").isNotEmpty());
    }

    @Test
    void 잘못된_요청_400() throws Exception {
        mockMvc.perform(post("/api/identity/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"name": "", "email": "invalid", "password": ""}
                    """))
            .andExpect(status().isBadRequest());
    }
}
```

### 6.1 Input API 안티패턴

```java
// ❌ BAD: Controller 테스트에서 실제 DB 연결
@SpringBootTest  // Controller만 테스트하면 되는데 전체 Context
class UserControllerTest { ... }

// ❌ BAD: Controller에서 Domain 객체 직접 반환
// Controller → User 반환 → JSON 직렬화 → Domain이 Jackson에 의존 (D-1 위반)

// ✅ GOOD: Controller → UseCase → Result DTO → JSON
```

---

## 7. Adapter Input Event 테스트

> **`@ApplicationModuleTest` + `Scenario` API**: Spring Modulith 이벤트 핸들러(`@ApplicationModuleListener`) 테스트.

```java
// boilerplate-notification-adapter-input-event/src/test/java
@ApplicationModuleTest
class UserEventHandlerTest {

    @Autowired private SendWelcomeNotificationUseCase useCase;

    @Test
    void Identity_이벤트_수신_시_알림_발송(Scenario scenario) {
        var event = new UserRegisteredIntegrationEvent(
            UUID.randomUUID(), Instant.parse("2026-01-01T00:00:00Z")
        );

        scenario.publish(event)
            .andWaitForStateChange(() -> /* 상태 변경 확인 */)
            .andVerify(result -> assertThat(result).isNotNull());
    }
}
```

### 7.1 PublishedEvents로 이벤트 발행 검증

```java
@ApplicationModuleTest
class IdentityModuleTest {

    @Autowired private RegisterUserUseCase registerUseCase;

    @Test
    void 회원가입_시_이벤트_발행(PublishedEvents events) {
        var command = new RegisterUserCommand("홍길동", "test@example.com", "pw");
        registerUseCase.execute(command);

        var matching = events.ofType(UserRegisteredIntegrationEvent.class)
            .matching(e -> e.userId() != null);
        assertThat(matching).hasSize(1);
    }
}
```

### 7.2 BC 내부 Aggregate 간 Domain Event 수신 테스트

같은 BC 내 다른 Aggregate의 Domain Event를 수신하는 핸들러 테스트. Integration Event가 아닌 **Domain Event를 직접 수신**한다.

```java
// boilerplate-identity-adapter-input-event/src/test/java
@ApplicationModuleTest
class TeamEventHandlerTest {

    @Test
    void User_팀가입_시_Team에_멤버추가(Scenario scenario) {
        // 같은 BC의 Domain Event (Integration Event가 아님)
        var event = new UserJoinedTeamEvent(
            UUID.randomUUID(),   // aggregateId (User)
            UUID.randomUUID(),   // teamId
            Instant.parse("2026-01-01T00:00:00Z"),
            0L                   // aggregateVersion
        );

        scenario.publish(event)
            .andWaitForStateChange(() -> /* Team Aggregate에 멤버 추가 확인 */)
            .andVerify(result -> assertThat(result).isNotNull());
    }
}
```

| 구분 | BC 간 (§7.0) | BC 내부 (§7.2) |
|------|:---:|:---:|
| 이벤트 | `UserRegisteredIntegrationEvent` | `UserJoinedTeamEvent` (Domain Event) |
| 발행자 | 다른 BC의 EventTranslator | **같은 BC의 다른 Aggregate** |
| 테스트 방식 | **동일**: `@ApplicationModuleTest` + `Scenario` | **동일** |

### 7.3 Event 테스트 안티패턴

```java
// ❌ BAD: 이벤트 핸들러를 직접 호출
handler.on(event);  // Spring 이벤트 메커니즘 우회. TX/비동기 동작 미검증

// ❌ BAD: Thread.sleep()으로 비동기 대기
Thread.sleep(3000);  // 비결정적. CI에서 랜덤 실패

// ✅ GOOD: Scenario API 또는 awaitility
scenario.publish(event).andWaitForStateChange(...);
await().atMost(Duration.ofSeconds(5)).untilAsserted(() -> ...);
```

---

## 8. Adapter Input WS 테스트

> WebSocket 어댑터 테스트.

```java
// boilerplate-identity-adapter-input-ws/src/test/java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class WebSocketAdapterTest {

    @LocalServerPort private int port;

    @Test
    void 웹소켓_연결_메시지_수신() throws Exception {
        var client = new StandardWebSocketClient();
        var handler = new TestWebSocketHandler();

        var session = client.execute(handler,
            "ws://localhost:" + port + "/ws/notifications").get(5, TimeUnit.SECONDS);

        session.sendMessage(new TextMessage("""
            {"type": "subscribe", "channel": "identity.user"}
            """));

        await().atMost(Duration.ofSeconds(5))
            .untilAsserted(() -> assertThat(handler.getMessages()).isNotEmpty());

        session.close();
    }
}
```

---

## 9. Adapter Output Persist 테스트

> **원칙**: Testcontainers + 실제 PostgreSQL. H2 금지. Flyway 마이그레이션 적용.

```java
// boilerplate-identity-adapter-output-persist/src/test/java
@Testcontainers
class UserPersistenceAdapterTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17")
        .withDatabaseName("app").withUsername("app").withPassword("app");

    private DSLContext dsl;
    private UserPersistenceAdapter adapter;

    @BeforeEach
    void setup() {
        var ds = new PGSimpleDataSource();
        ds.setUrl(postgres.getJdbcUrl());
        ds.setUser("app"); ds.setPassword("app");
        Flyway.configure().dataSource(ds).load().migrate();
        dsl = DSL.using(ds, SQLDialect.POSTGRES);
        adapter = new UserPersistenceAdapter(dsl, new UserPersistenceMapper(), event -> {});
    }

    @Test
    void save_and_load_왕복() {
        var user = User.create(new UserName("홍길동"), new Email("test@example.com"),
            new HashedPassword("hashed"), Instant.parse("2026-01-01T00:00:00Z"));
        adapter.save(user);

        var loaded = adapter.findById(user.id()).orElseThrow();
        assertThat(loaded.email()).isEqualTo(user.email());
        assertThat(loaded.pullDomainEvents()).isEmpty();  // reconstitute() → 이벤트 없음 (AD-5)
    }

    @Test
    void optimistic_lock_충돌() {
        var user = User.create(new UserName("홍"), new Email("lock@test.com"),
            new HashedPassword("p"), Instant.parse("2026-01-01T00:00:00Z"));
        adapter.save(user);

        var copy1 = adapter.findById(user.id()).orElseThrow();
        var copy2 = adapter.findById(user.id()).orElseThrow();
        copy1.suspend(Instant.parse("2026-01-01T00:00:01Z"));
        adapter.save(copy1);

        copy2.suspend(Instant.parse("2026-01-01T00:00:02Z"));
        assertThatThrownBy(() -> adapter.save(copy2))
            .isInstanceOf(OptimisticLockException.class);  // AD-7
    }
}
```

### 9.1 Persist 안티패턴

```java
// ❌ BAD: H2 InMemory로 테스트
// H2는 PostgreSQL의 JSON, ARRAY, INTERVAL 타입을 지원하지 않음
// 운영에서만 터지는 SQL 방언 버그 발생

// ❌ BAD: Testcontainers를 테스트마다 새로 생성
@Container PostgreSQLContainer<?> pg = new PostgreSQLContainer<>(...);
// 매 테스트 클래스마다 컨테이너 시작 → 느림

// ✅ GOOD: Singleton 패턴 (Part 9 §3.2)
// static final로 선언하여 전체 테스트 스위트가 하나의 컨테이너 공유
```

---

## 10. Adapter Output External 테스트

> **WireMock**: 외부 API를 Stub. 실제 외부 서비스 연결 금지.

```java
// boilerplate-notification-adapter-output-external/src/test/java
@WireMockTest(httpPort = 8089)
class EmailApiAdapterTest {

    private EmailApiAdapter adapter;

    @BeforeEach
    void setup() {
        adapter = new EmailApiAdapter("http://localhost:8089");
    }

    @Test
    void 이메일_발송_성공() {
        stubFor(post(urlEqualTo("/api/emails"))
            .willReturn(aResponse().withStatus(200)
                .withHeader("Content-Type", "application/json")
                .withBody("""
                    {"messageId": "msg-123", "status": "SENT"}
                    """)));

        var result = adapter.send("to@test.com", "Welcome!", "가입을 환영합니다");
        assertThat(result.status()).isEqualTo("SENT");
    }

    @Test
    void 외부_API_500_시_재시도_후_실패() {
        stubFor(post(urlEqualTo("/api/emails"))
            .willReturn(aResponse().withStatus(500)));

        assertThatThrownBy(() -> adapter.send("to@test.com", "Subject", "Body"))
            .isInstanceOf(ExternalApiException.class);
    }

    @Test
    void 타임아웃_시_실패() {
        stubFor(post(urlEqualTo("/api/emails"))
            .willReturn(aResponse().withStatus(200)
                .withFixedDelay(10_000)));  // 10초 지연

        assertThatThrownBy(() -> adapter.send("to@test.com", "Subject", "Body"))
            .isInstanceOf(ExternalApiException.class);
    }
}
```

### 10.1 External 안티패턴

```java
// ❌ BAD: 실제 외부 API에 연결
// CI에서 외부 API 장애 시 빌드 실패. 비결정적.
// 외부 API 호출 비용 발생 (SMS, Email 등)

// ❌ BAD: 외부 API 응답을 하드코딩
// 실제 API 스펙 변경 시 테스트가 통과하지만 운영에서 실패

// ✅ GOOD: WireMock + 실제 API 스펙 기반 Stub
// OpenAPI 스펙에서 WireMock 매핑 자동 생성 고려
```

---

## 11. Configuration 테스트

> TX 프록시와 EventTranslator가 올바르게 동작하는지 검증.

### 11.1 TX 프록시 검증

```java
// boilerplate-identity-configuration/src/test/java
@SpringBootTest
@Testcontainers
class TxProxyIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", postgres::getJdbcUrl);
    }

    @Autowired private RegisterUserUseCase registerUseCase;
    @Autowired private DSLContext dsl;

    @Test
    void UseCase_실행이_트랜잭션_내에서_완료() {
        var command = new RegisterUserCommand("TX테스트", "tx@test.com", "pw");
        registerUseCase.execute(command);

        // TX 커밋 후 DB에 데이터 존재
        var count = dsl.selectCount().from("users")
            .where(field("email").eq("tx@test.com")).fetchOne(0, int.class);
        assertThat(count).isEqualTo(1);
    }

    @Test
    void UseCase_실패_시_롤백() {
        // 중복 이메일로 실패 유도
        var cmd1 = new RegisterUserCommand("A", "rollback@test.com", "pw");
        registerUseCase.execute(cmd1);

        assertThatThrownBy(() -> registerUseCase.execute(
            new RegisterUserCommand("B", "rollback@test.com", "pw")));

        // 롤백되어 1건만 존재
        var count = dsl.selectCount().from("users")
            .where(field("email").eq("rollback@test.com")).fetchOne(0, int.class);
        assertThat(count).isEqualTo(1);
    }
}
```

### 11.2 EventTranslator 검증

```java
@SpringBootTest
@Testcontainers
class EventTranslatorTest {

    @Autowired private RegisterUserUseCase registerUseCase;
    @Autowired private DSLContext dsl;

    @Test
    void DomainEvent에서_IntegrationEvent로_변환() {
        registerUseCase.execute(new RegisterUserCommand("이벤트", "evt@test.com", "pw"));

        await().atMost(Duration.ofSeconds(5)).untilAsserted(() -> {
            var publications = dsl.selectFrom("event_publication")
                .where(field("event_type").like("%UserRegisteredIntegrationEvent%"))
                .fetch();
            assertThat(publications).isNotEmpty();
        });
    }
}
```

---

## 12. Modulith 모듈 테스트

> Spring Modulith 공식 테스트 도구.

### 12.1 모듈 구조 검증

```java
// boilerplate-boot-api/src/test/java
class ModulithStructureTest {

    static ApplicationModules modules = ApplicationModules.of(BoilerplateApplication.class);

    @Test
    void 모듈_구조_검증() {
        modules.verify();
    }

    @Test
    void 모듈_문서_생성() {
        new Documenter(modules)
            .writeModulesAsPlantUml()
            .writeIndividualModulesAsPlantUml();
    }
}
```

### 12.2 @ApplicationModuleTest — 모듈 격리

```java
@ApplicationModuleTest(mode = BootstrapMode.STANDALONE)
class IdentityModuleIsolationTest {

    @MockitoBean NotificationPort notificationPort;  // 다른 모듈 Mock

    @Autowired RegisterUserUseCase registerUseCase;

    @Test
    void Identity_모듈만_로딩하여_테스트() {
        var result = registerUseCase.execute(
            new RegisterUserCommand("격리", "isolated@test.com", "pw"));
        assertThat(result.userId()).isNotNull();
    }
}
```

> **BootstrapMode**: `STANDALONE`(해당 모듈만), `DIRECT_DEPENDENCIES`(직접 의존), `ALL_DEPENDENCIES`(전이 의존).

---

## 13. E2E 테스트

> **원칙**: @SpringBootTest + RestTestClient. 핵심 경로만. 전체 컨텍스트.

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@Testcontainers
class UserRegistrationE2ETest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", postgres::getJdbcUrl);
        r.add("spring.datasource.username", postgres::getUsername);
        r.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired private RestTestClient client;

    @Test
    void 회원가입_성공_201() {
        client.post().uri("/api/identity/users")
            .bodyValue(Map.of("name", "E2E", "email", "e2e@test.com", "password", "pw"))
            .exchange()
            .expectStatus().isCreated()
            .expectBody()
            .jsonPath("$.userId").isNotEmpty();
    }

    @Test
    void 중복_이메일_409() {
        client.post().uri("/api/identity/users")
            .bodyValue(Map.of("name", "A", "email", "dup@e2e.com", "password", "p"))
            .exchange().expectStatus().isCreated();

        client.post().uri("/api/identity/users")
            .bodyValue(Map.of("name", "B", "email", "dup@e2e.com", "password", "p"))
            .exchange().expectStatus().isEqualTo(409);
    }
}
```

### 13.1 E2E 안티패턴

```java
// ❌ BAD: E2E에서 내부 상태 직접 검증
@Autowired UserPersistenceAdapter adapter;
adapter.findById(...)  // E2E는 HTTP 응답만 검증. 내부 구현 결합 금지

// ❌ BAD: E2E로 모든 경우의 수 테스트
// 100개 E2E보다 70개 Domain 단위 + 15개 Application + 10개 Adapter + 5개 E2E가 효과적

// ✅ GOOD: E2E는 "핵심 시나리오가 끝까지 동작하는가?"만 검증
```

---

## 14. Contract Test

> **Spring Cloud Contract**: 소비자 주도 계약 테스트. BC 간 Integration Event 계약.

```java
// boilerplate-identity-adapter-input-api/src/test/java
@SpringBootTest
@AutoConfigureMockMvc
class UserApiContractTest {

    @Autowired private MockMvc mockMvc;

    @Test
    void 회원가입_API_계약() throws Exception {
        mockMvc.perform(post("/api/identity/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"name": "계약", "email": "contract@test.com", "password": "pw"}
                    """))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.userId").exists())
            .andExpect(jsonPath("$.status").value("ACTIVE"));
    }
}
```

> **이벤트 계약**: Notification BC가 Identity BC의 `UserRegisteredIntegrationEvent`를 소비한다면, 해당 이벤트의 스키마(필드, 타입)가 계약. 스키마 변경 시 소비자 테스트가 실패해야 한다.

---

## 15. AI 테스트 생성 지침

### 15.1 모듈별 테스트 위치

| 모듈 | 테스트 위치 | 도구 |
|------|-----------|------|
| `boilerplate-{bc}-domain` | `src/test/java/.../{Subject}Test.java` | JUnit + AssertJ |
| `boilerplate-{bc}-domain` | `src/test/java/.../{Subject}PropertyTest.java` | jqwik |
| `boilerplate-{bc}-application` | `src/test/java/.../{Verb}{Subject}ServiceTest.java` | Mockito |
| `boilerplate-{bc}-application` | `src/testFixtures/java/.../InMemory{Port}Port.java` | 수동 구현 |
| `boilerplate-{bc}-adapter-input-api` | `src/test/java/.../{Subject}ControllerTest.java` | @WebMvcTest |
| `boilerplate-{bc}-adapter-input-event` | `src/test/java/.../{Subject}EventHandlerTest.java` | @ApplicationModuleTest |
| `boilerplate-{bc}-adapter-output-persist` | `src/test/java/.../{Subject}PersistenceAdapterTest.java` | Testcontainers |
| `boilerplate-{bc}-adapter-output-external` | `src/test/java/.../{Subject}ApiAdapterTest.java` | WireMock |
| `boilerplate-{bc}-configuration` | `src/test/java/.../TxProxyIntegrationTest.java` | @SpringBootTest |
| `boilerplate-boot-api` | `src/test/java/.../ModulithStructureTest.java` | ApplicationModules |
| `boilerplate-boot-api` | `src/test/java/.../{Flow}E2ETest.java` | RestTestClient |

### 15.2 AI 마스터 체크리스트

```
[Domain — MUST]
□ create() 정상 + 이벤트 발행 (eventId, aggregateId, occurredAt, aggregateVersion)
□ create() null 파라미터 → NullPointerException (D-14)
□ 각 행위 메서드 정상 + 이벤트
□ 비정상 상태 → sealed DomainException
□ VO record 동등성 + 자체 검증 실패
□ VO @Property 테스트 (jqwik)
□ Fixture에서 reconstitute() 사용 (create() 금지)
□ Instant.now() 금지 — 고정 Instant

[Application — MUST]
□ Port를 Mockito mock (또는 In-Memory)
□ Clock.fixed()
□ 정상 → savePort.save() 호출
□ 비정상 → 예외, savePort 미호출
□ Spring Context 금지 — new로 Service 생성

[Adapter Input API — MUST]
□ @WebMvcTest — Controller만 로딩
□ UseCase Mock
□ HTTP 상태 코드 + 응답 JSON 검증
□ 유효성 검증 실패 → 400

[Adapter Input Event — MUST]
□ @ApplicationModuleTest
□ Scenario.publish(event) → 상태 변경 검증
□ PublishedEvents로 이벤트 발행 검증

[Adapter Output Persist — MUST]
□ Testcontainers + 실제 PostgreSQL
□ save → load 왕복
□ Optimistic Lock 충돌 (AD-7)
□ reconstitute() 검증 — pullDomainEvents() 빈 목록

[Adapter Output External — MUST]
□ WireMock
□ 성공/실패/타임아웃 시나리오

[Configuration — SHOULD]
□ TX 커밋/롤백 검증
□ EventTranslator → IntegrationEvent 변환

[Modulith — MUST]
□ ApplicationModules.of().verify()
□ @ApplicationModuleTest 모듈 격리

[E2E — MUST]
□ 핵심 경로만 (생성, 중복, 삭제)
□ HTTP 응답만 검증 (내부 상태 결합 금지)
```

### 15.3 AI 안티패턴 체크리스트

```
[AI가 절대 하면 안 되는 것]
✗ Domain 테스트에서 @SpringBootTest
✗ Application 테스트에서 @Autowired 실제 Port
✗ Adapter 테스트에서 H2 InMemory DB
✗ E2E에서 내부 Adapter/Port 직접 접근
✗ Instant.now() 사용
✗ Thread.sleep()으로 비동기 대기 (awaitility 사용)
✗ create()로 Fixture 생성 후 이벤트 버리기 (reconstitute() 사용)
✗ 실제 외부 API 호출 (WireMock 사용)
✗ Controller에서 Domain 객체 직접 반환
✗ Application에서 if/else 비즈니스 판단 테스트
```

### 15.4 AI 테스트 생성 순서

```
1. Part 7에서 대상 Aggregate 코드 읽기
2. create() 시그니처 → Domain 생성 테스트
3. 행위 메서드 → 상태 전이 테스트
4. sealed Exception → 비정상 경로 테스트
5. VO → Property-Based 테스트 (jqwik)
6. Application Service 생성자 → Mock 기반 테스트
7. Controller URI → @WebMvcTest
8. EventHandler → @ApplicationModuleTest + Scenario
9. PersistenceAdapter → Testcontainers
10. External API Adapter → WireMock
11. E2E → 핵심 경로만
12. §15.2 체크리스트로 자기검증
```

---

## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 1 — 아키텍처 표준** | §9 테스트 비율/방어선, 규칙 35조 |
| **Part 6 — AI Coding Playbook** | §5 자기검증, §10 Contract-First |
| **Part 7 — Reference Implementation** | 테스트 대상 코드 (정본) |
| **Part 9 — Harness Engineering** | §3 테스트 하네스(Base Test, Testcontainers Singleton), §4 ArchUnit(정본) |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v1.0** | **2026-04-11** | **초안. Domain/Application/Adapter/E2E 4계층 테스트 코드.** |
| **v1.1** | **2026-04-12** | **MariaDB→PostgreSQL, identity→boilerplate-identity, ArchUnit→Part 9 참조.** |
| **v2.0** | **2026-04-12** | **전면 재작성 (15개 섹션). [1] 모듈 유형별 테스트 구조 도입 — 11개 모듈 유형 각각의 테스트 방법. [2] §3 jqwik Property-Based Testing 추가. [3] §5 In-Memory Adapter(Huttunen 패턴) 추가 — Mock vs In-Memory 비교. [4] §6 @WebMvcTest Controller 테스트 분리. [5] §7 @ApplicationModuleTest + Scenario API + PublishedEvents 추가 (Spring Modulith 공식). [6] §8 WebSocket 테스트 추가. [7] §10 WireMock 외부 API 테스트 추가. [8] §11 Configuration 테스트(TX 프록시/EventTranslator) 추가. [9] §12 Modulith 모듈 테스트(ApplicationModules.verify, BootstrapMode) 추가. [10] §14 Spring Cloud Contract 추가. [11] 전 섹션에 ❌ BAD / ✅ GOOD 안티패턴 추가. [12] §15 AI 마스터 체크리스트 + 안티패턴 체크리스트 + 생성 순서 12단계.** |
