# [Part 3] Hexagonal Architecture — 순수 헥사고날 가이드

> 헥사고날 아키텍처 — 원전 분석, 유사 아키텍처 비교, 멀티모듈 구조, 계층 통제, 매핑, 테스트, PR Checklist

**Version: v5.0**

**"비즈니스의 의도는 도메인으로 모델링하고, 기술의 오염은 헥사고날로 완벽히 차단하며, 어떠한 편의적 타협도 허용하지 않는다."**

> **요구 수준 키워드**: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

> **범위**: 본 문서는 헥사고날 아키텍처(Ports & Adapters) 자체에만 집중한다. DDD 전술 설계는 Part 2, CQRS는 Part 5, Spring Modulith는 Part 4에서 다룬다.

---

## 목차

1. [헥사고날 아키텍처란](#1-헥사고날-아키텍처란) — 원전, 핵심 구조
2. [유사 아키텍처 비교](#2-유사-아키텍처-비교) — Clean, Onion, Hexagonal 차이점
3. [왜 DDD와 함께 사용하는가](#3-왜-ddd와-함께-사용하는가) — 상호 보완 관계
4. [멀티 모듈 구조 표준](#4-멀티-모듈-구조-표준) — 모듈 레이아웃, 의존성 매트릭스
5. [계층별 통제](#5-계층별-통제) — Domain, Application, Adapter, Configuration
6. [매핑 전략](#6-매핑-전략) — 4종 데이터 구조, 업계 비교
7. [트랜잭션 관리](#7-트랜잭션-관리) — Configuration 프록시, 업계 비교
8. [예외 처리 원칙](#8-예외-처리-원칙) — 계층별 예외 변환
9. [테스트 전략](#9-테스트-전략) — 70/15/10/5 비율, 격리, 아키텍처 강제
10. [Adapter 규칙](#10-adapter-규칙) — AD-1~AD-7
11. [PR Review Checklist](#11-pr-review-checklist)
12. [15대 절대 헌법](#12-15대-절대-헌법)

---

## 1. 헥사고날 아키텍처란

### 1.1 원전

헥사고날 아키텍처(Hexagonal Architecture)는 Alistair Cockburn이 2005년에 발표한 아키텍처 패턴이다. 정식 명칭은 **Ports & Adapters**.

핵심 아이디어: **애플리케이션의 핵심 로직(Core)을 바깥 세계(기술 인프라)로부터 완전히 격리한다.** Core와 바깥 세계는 오직 Port(인터페이스)를 통해서만 소통하고, 기술적 구현은 Adapter가 담당한다.

```
          Inbound Adapter             Outbound Adapter
         (Controller, CLI,           (DB, MQ, HTTP Client,
          Message Consumer)           File System)
               │                            ▲
               ▼                            │
          Inbound Port                 Outbound Port
         (Input 인터페이스)            (Output 인터페이스)
               │                            ▲
               ▼                            │
          ┌─────────────────────────────────┐
          │            Core                 │
          │    (비즈니스 로직, 기술 무관)      │
          └─────────────────────────────────┘
```

**Inbound(Driving)**: 외부에서 Core를 호출. Controller가 UseCase를 호출.
**Outbound(Driven)**: Core가 외부 자원을 사용. UseCase가 SavePort를 통해 DB 저장.
**의존 방향**: Adapter → Core. Core는 Adapter를 모른다. **Dependency Inversion의 아키텍처 수준 적용.**

### 1.2 보장하는 것

바깥의 기술을 교체해도 Core는 변경되지 않는다. DB를 PostgreSQL에서 MongoDB로 바꾸면 Outbound Adapter만 교체. REST를 gRPC로 바꾸면 Inbound Adapter만 교체. Core의 비즈니스 로직은 한 줄도 수정하지 않는다.

---

## 2. 유사 아키텍처 비교

### 2.1 Hexagonal vs Clean vs Onion

| 항목 | Hexagonal (Cockburn, 2005) | Clean Architecture (Uncle Bob, 2012) | Onion (Palermo, 2008) |
|------|---------------------------|--------------------------------------|----------------------|
| **핵심 개념** | Port & Adapter | 동심원 계층 (Entities → Use Cases → Interface Adapters → Frameworks) | 동심원 계층 (Domain Model → Domain Services → Application Services → Infrastructure) |
| **의존 방향** | 바깥 → 안쪽 | 바깥 → 안쪽 (Dependency Rule) | 바깥 → 안쪽 |
| **인터페이스 정의 위치** | Core (Port) | Use Cases 계층 | Domain Services 계층 |
| **Controller 위치** | Inbound Adapter | Interface Adapters | Infrastructure |
| **DB 접근** | Outbound Adapter | Interface Adapters | Infrastructure |
| **차이점** | Port/Adapter라는 명시적 메타포. "안쪽-바깥쪽" 2분법 | 4개 동심원. 의존 규칙이 더 세분화 | 3-4개 동심원. DDD와 직접 연계 |
| **공통점** | **의존 방향 역전. 비즈니스 로직이 기술에 의존하지 않음.** | 동일 | 동일 |

**업계 현황**: 세 아키텍처의 핵심 원칙은 사실상 동일하다. 업계에서는 이를 혼용하거나 "Ports & Adapters / Clean Architecture"를 동의어처럼 사용한다. 본 문서는 Cockburn의 원전 용어(Port, Adapter)를 채택한다.

### 2.2 Tom Hombergs의 Java 실무 패턴

Tom Hombergs는 "Get Your Hands Dirty on Clean Architecture"(2019, 2판 2023)에서 헥사고날의 Java 구현 패턴을 구체화했다. 멀티모듈 분리, UseCase 중심 Port 설계, 계층별 테스트 전략 등 현재 업계에서 통용되는 패턴의 대부분이 이 책에서 유래했다.

### 2.3 Vernon이 이 조합을 체계화

Vaughn Vernon은 IDDD(2013)에서 Evans의 Layered Architecture 대신 헥사고날을 채택하고, DDD의 전술적 빌딩 블록을 헥사고날 구조 위에 배치했다. 이것이 "DDD + 헥사고날" 조합이 업계에 퍼진 계기이다.

---

## 3. 왜 DDD와 함께 사용하는가

Evans Layered Architecture(UI → Application → Domain → Infrastructure)에서 Domain은 Infrastructure에 의존한다. JPA `@Entity`, 기본 생성자 강제 등 기술 제약이 Domain에 침투한다.

헥사고날은 의존 방향을 역전시킨다. Infrastructure(Adapter)가 Core(Domain + Application)에 의존하지, Core가 Infrastructure를 모른다.

| 질문 | DDD의 답 | 헥사고날의 답 |
|------|---------|-------------|
| Core에 무엇을 넣는가 | Entity, VO, Aggregate, Domain Event | 규정하지 않음 |
| 기술 오염을 어떻게 막는가 | "Domain은 기술을 몰라야 한다" (원칙) | Port/Adapter로 물리적 격리 (구조) |
| 의존 방향은 | 규정하지 않음 | 바깥 → 안쪽 (강제) |

**DDD가 선언하는 원칙을 헥사고날이 물리적으로 강제한다.**

---

## 4. 멀티 모듈 구조 표준

### 4.1 멀티 모듈은 유일한 선택지

> **규칙:**
> - MUST: 멀티 모듈 구조를 사용한다. 단일 모듈 구조는 허용하지 않는다.
> - MUST: 컴파일 타임에 아키텍처 위반을 원천 차단한다. ArchUnit 같은 런타임 검사 도구는 보조 수단일 뿐, 1차 방어선이 될 수 없다.

### 4.2 범용 공통 모듈 금지

> **규칙:**
> - MUST NOT: `common`, `shared`, `util` 류의 범용 모듈을 생성한다.
> - MUST: 여러 모듈에서 필요한 타입은 그것이 속해야 할 계층을 판단하여 해당 모듈에 배치한다.

| 타입 | 올바른 위치 | 근거 |
|------|-----------|------|
| `ErrorCode` enum | `adapter-input-web` | HTTP 응답 매핑 전용 |
| `ErrorResponse` (RFC 9457) | `adapter-input-web` | HTTP 직렬화 구조체 |
| `TraceContext` | `configuration` | 인프라 횡단 관심사 |
| `CursorPageResult` | `application` (dto) | 조회 결과 DTO |

### 4.3 모듈 레이아웃 (상세 패키지 트리)

```text
boilerplate/                                        # Root Project
├── build.gradle.kts
├── settings.gradle.kts
├── gradle/
│   └── libs.versions.toml
│
│ ── [Hexagon Core] boilerplate-identity-domain ──────────────────────
│    순수 비즈니스 모듈 — 외부 의존성 0%, 예외 없음
│    허용: 순수 Java/Kotlin만
│    금지: Spring, jOOQ, Jackson, Lombok, jakarta.validation,
│           SLF4J, Log4j, java.util.logging,
│           어떠한 프레임워크/라이브러리 어노테이션도 금지
│    금지: Instant.now(), LocalDateTime.now(), System.currentTimeMillis()
│           (시스템 시계 직접 호출 금지 — Application이 Instant 파라미터로 전달)
│
├── boilerplate-identity-domain/
│   ├── build.gradle.kts                          # dependencies {} 블록 비어 있어야 함
│   └── src/main/java/io/github/ppzxc/boilerplate/
│       └── domain/
│           ├── model/                            # Aggregate Root, Entity, Value Object
│           │   ├── User.java                   # Aggregate Root (불변 POJO, 자체 검증)
│           │   ├── UserId.java                 # VO — 식별자 (UUID 래퍼)
│           │   ├── UserStatus.java             # VO — enum
│           │   ├── UserName.java               # VO — 자체 검증 포함 (null, 길이 등)
│           │   └── OwnerId.java                  # VO — 다른 Aggregate의 ID 참조
│           │
│           ├── service/                          # Domain Service
│           │   └── UserDomainService.java      # 여러 Aggregate 간 순수 비즈니스 조율
│           │                                     # Repository/Port 직접 호출 금지
│           │                                     # 필요한 데이터는 파라미터로 전달받음
│           │
│           ├── event/                            # Domain Event
│           │   ├── DomainEvent.java              # 필수 필드 계약 인터페이스
│           │   ├── UserRegisteredEvent.java       # 불변 record, implements DomainEvent
│           │   └── UserSuspendedEvent.java
│           │
│           └── exception/                        # Domain Exception
│               ├── DomainException.java          # 추상 베이스 (HTTP/기술 의존 절대 금지)
│               ├── UserNotFoundException.java
│               └── UserAlreadyExistsException.java
│
│ ── [Application Core] boilerplate-identity-application ─────────────
│    유스케이스 모듈 — Port 정의 + Application Service
│    의존성: boilerplate-identity-domain만 허용
│    금지: Spring, jOOQ, 어떠한 인프라 기술도 금지
│    금지: @Transactional (트랜잭션은 Configuration 모듈에서 프록시로 적용)
│
├── boilerplate-identity-application/
│   ├── build.gradle.kts                          # implementation(project(":boilerplate-identity-domain"))만
│   └── src/main/java/io/github/ppzxc/boilerplate/
│       └── application/
│           ├── port/
│           │   ├── input/                        # Input Port (Use Case 인터페이스) — 필수
│           │   │   ├── RegisterUserUseCase.java   # 모든 유스케이스는 반드시 인터페이스
│           │   │   ├── SuspendUserUseCase.java
│           │   │   ├── GetUserUseCase.java      # 조회도 예외 없이 Port 정의
│           │   │   └── ListUsersUseCase.java
│           │   │
│           │   └── output/                       # Output Port — 필수, 영속성 추상화 유일 위치
│           │       ├── LoadUserPort.java         # 조회 전용 (findById, findByName 등)
│           │       ├── SaveUserPort.java         # 저장 + 이벤트 수거·Outbox (Adapter가 수행)
│           │       ├── UserEventPublisher.java   # Outbox Poller(별도 프로세스)가 외부 전파 시 사용. Application Service는 호출하지 않음.
│           │       ├── UserQueryPort.java        # CQRS 조회
│           │       └── ExternalIdpClient.java      # 외부 시스템 연동
│           │
│           ├── service/                          # Application Service (Input Port 구현체)
│           │   ├── RegisterUserService.java       # implements RegisterUserUseCase
│           │   ├── SuspendUserService.java      # implements SuspendUserUseCase
│           │   ├── GetUserService.java          # implements GetUserUseCase
│           │   └── ListUsersService.java        # implements ListUsersUseCase
│           │
│           └── dto/                              # Application DTO (계층 간 전달 전용)
│               ├── command/                      # Command DTO (불변 record 강제)
│               │   ├── RegisterUserCommand.java   # public record (Setter 금지)
│               │   └── SuspendUserCommand.java
│               ├── query/                        # Query DTO (불변 record 강제)
│               │   ├── UserInfo.java
│               │   ├── UserSummary.java
│               │   └── CursorPageResult.java     # 커서 기반 + RFC 8288 Link 호환
│               └── result/                       # Result DTO (불변 record 강제)
│                   └── UserResult.java          # 유스케이스 실행 결과
│
│ ── [Inbound Adapter] boilerplate-identity-adapter-input-api ───────────
│    REST API 어댑터 — Controller만 위치
│    의존성: boilerplate-identity-application만 허용 (domain 직접 참조 금지)
│    역할: HTTP 요청 → Command/Query 변환 → Input Port 호출 → 응답 변환
│
├── boilerplate-identity-adapter-input-api/
│   ├── build.gradle.kts
│   └── src/main/java/io/github/ppzxc/boilerplate/
│       └── adapter/
│           └── input/
│               └── web/
│                   ├── UserController.java      # Input Port(UseCase)에만 의존
│                   ├── UserAdminController.java
│                   ├── dto/
│                   │   ├── request/
│                   │   │   ├── RegisterUserRequest.java   # Web 전용 DTO
│                   │   │   └── UpdateUserRequest.java
│                   │   └── response/
│                   │       ├── UserResponse.java
│                   │       └── UserListResponse.java
│                   ├── mapper/                    # Web DTO ↔ Application Command/Query 변환
│                   │   └── UserWebMapper.java   # 명시적 매핑 필수
│                   ├── advice/                    # 글로벌 예외 처리 + 에러 코드
│                   │   ├── GlobalExceptionHandler.java
│                   │   ├── ErrorCode.java         # enum: ERR-IAM-001 등 (HTTP 매핑 전용)
│                   │   └── ErrorResponse.java     # RFC 9457 Problem Details 호환
│                   └── config/
│                       └── WebConfig.java
│
│ ── [Inbound Adapter] boilerplate-identity-adapter-input-event ─────
│    이벤트 수신 어댑터 — @ApplicationModuleListener
│    역할: (1) 같은 BC 내 다른 Aggregate의 Domain Event 수신 (A-9: 1TX=1Aggregate)
│          (2) 다른 BC의 Integration Event 수신 (BC 간 Eventual Consistency)
│    의존성: boilerplate-identity-application만 허용
│    패턴: Event → Command(원시 타입) → UseCase 호출 → 별도 TX
│
├── boilerplate-identity-adapter-input-event/
│   ├── build.gradle.kts
│   └── src/main/java/io/github/ppzxc/boilerplate/
│       └── adapter/
│           └── input/
│               └── messaging/
│                   ├── UserEventConsumer.java    # 메시지 → Command 변환 → Input Port 호출
│                   └── mapper/
│                       └── UserMessageMapper.java
│
│ ── [Outbound Adapter] boilerplate-identity-adapter-output-persist ────
│    jOOQ 영속성 어댑터 — Output Port 구현체
│    의존성: boilerplate-identity-application + boilerplate-identity-domain
│    금지: Spring Web, 다른 adapter 모듈 직접 참조
│
├── boilerplate-identity-adapter-output-persist/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/java/io/github/ppzxc/boilerplate/
│       │   └── adapter/
│       │       └── output/
│       │           └── persistence/
│       │               └── jooq/
│       │                   ├── UserPersistenceAdapter.java
│       │                   │   # implements LoadUserPort, SaveUserPort
│       │                   │   # 동일 기술(jOOQ) 기반 Port 복수 구현 허용
│       │                   │
│       │                   ├── UserQueryAdapter.java
│       │                   │   # implements UserQueryPort
│       │                   │
│       │                   ├── mapper/
│       │                   │   └── UserPersistenceMapper.java
│       │                   │       # Domain Model ↔ jOOQ Record 수동 매핑
│       │                   │       # toDomain(): Aggregate.reconstitute() 호출
│       │                   │       # toRecord(): Aggregate → jOOQ Record 변환
│       │                   │
│       │                   ├── outbox/
│       │                   │   ├── OutboxEntry.java
│       │                   │   ├── OutboxPersistenceAdapter.java
│       │                   │   └── OutboxRelayScheduler.java
│       │                   │
│       │                   └── config/            # 이 모듈 전용 설정만 위치
│       │                       └── FlywayConfig.java
│       │
│       └── main/resources/
│           └── db/migration/
│               ├── V001__create_user.sql
│               ├── V002__create_outbox.sql
│               └── V003__add_version_column.sql
│
│ ── [Outbound Adapter] boilerplate-identity-adapter-output-external ──
│    메시지 발행 어댑터
│    의존성: boilerplate-identity-application + boilerplate-identity-domain
│
├── boilerplate-identity-adapter-output-external/
│   ├── build.gradle.kts
│   └── src/main/java/io/github/ppzxc/boilerplate/
│       └── adapter/
│           └── output/
│               └── messaging/
│                   └── rabbitmq/
│                       ├── UserEventPublisherAdapter.java
│                       │   # implements UserEventPublisher
│                       └── mapper/
│                           └── UserEventMessageMapper.java
│
│ ── [Outbound Adapter] boilerplate-identity-adapter-output-external ────
│    외부 IdP 연동 어댑터
│    의존성: boilerplate-identity-application
│
├── boilerplate-identity-adapter-output-external/
│   ├── build.gradle.kts
│   └── src/main/java/io/github/ppzxc/boilerplate/
│       └── adapter/
│           └── output/
│               └── external/
│                   └── idp/
│                       ├── IdpClientAdapter.java
│                       │   # implements ExternalIdpClient
│                       ├── mapper/
│                       │   └── IdpResponseMapper.java
│                       └── config/                # 이 모듈 전용 설정만 위치
│                           └── IdpClientConfig.java
│
│ ── [Configuration] boilerplate-identity-configuration ──────────────
│    Spring Boot 실행 + DI 조립 + 트랜잭션 프록시 + 공유 인프라 Bean
│    모든 모듈을 의존하여 Bean 와이어링만 수행
│    비즈니스 로직 절대 금지
│
└── boilerplate-identity-configuration/
    ├── build.gradle.kts                          # 모든 adapter 모듈 의존
    └── src/main/java/io/github/ppzxc/boilerplate/
        └── configuration/
            ├── BoilerplateApplication.java       # @SpringBootApplication
            └── config/
                ├── BeanConfiguration.java        # 수동 Bean 등록 + 트랜잭션 프록시
                ├── JooqConfig.java               # DSLContext Bean (공유 인프라)
                ├── JacksonConfig.java            # ObjectMapper Bean (공유 인프라)
                ├── SecurityConfig.java
                ├── CorsConfig.java
                └── TraceConfig.java              # TraceContext, Correlation ID 설정
```

### 4.4 의존성 방향 매트릭스

| 모듈 | 허용 의존 | 금지 |
|------|----------|------|
| `domain` | 없음 (`dependencies {}` 비어 있음) | 모든 외부 라이브러리 |
| `application` | `domain` | Spring, jOOQ, @Transactional |
| `adapter-input-*` | `application` | `domain` 직접 참조, 다른 adapter |
| `adapter-output-*` | `application`, `domain` | Spring Web, 다른 adapter |
| `configuration` | 모든 모듈 | 비즈니스 로직 |

### 4.5 업계 비교 — 모듈 분리 전략

| 접근 | 모듈 수 | 대표 사례 | 장점 | 단점 |
|------|--------|----------|------|------|
| **2모듈** (application + infrastructure) | 2 | Arho Huttunen, coffeeshop 예제 | 단순 | adapter 간 격리 부족 |
| **5모듈** (domain/app/adapter-in/adapter-out/config) | 5 | 본 프로젝트, Hombergs 확장 | 컴파일 타임 격리 완전 | 설정 복잡 |
| **Spring Modulith** (패키지 기반) | 1 (논리적 N) | Spring Modulith | 설정 최소 | 컴파일 타임 강제 없음 |

---

## 5. 계층별 통제

### 5.1 Domain Layer

> 도메인 계층의 전술적 설계 상세(Entity, VO, Aggregate 등)는 **Part 2**를 참조한다. 여기서는 헥사고날 관점의 격리 규칙만 다룬다.

> **규칙:**
> - MUST: `build.gradle.kts`의 `dependencies {}`가 비어 있어야 한다. 외부 의존성 제로.
> - MUST: 상태 변화는 반환값, 예외, 이벤트로만 표현한다.
> - MUST: `Instant` 등 시간 정보는 Application이 파라미터로 전달한다.
> - MUST NOT: 프레임워크 어노테이션(`@Entity`, `@Component`, `@Valid`, `@JsonProperty` 등)을 사용한다.
> - MUST NOT: 로깅 프레임워크(SLF4J, Log4j)를 사용한다.
> - MUST NOT: 시스템 시계(`Instant.now()`, `Clock`)를 직접 호출한다.
> - MUST NOT: Domain에 repository 패키지를 둔다. Output Port는 Application에만 위치한다.

#### 5.1.1 도메인 순수성 코드 예시

> **패턴 설명용 간략 예시.** 필드 구성은 설명 목적으로 단순화되었다. 전체 동작 코드(Credential 내부 Entity 포함)는 **Part 7 §1.9**(Identity BC User Aggregate)를 정본(canonical)으로 참조한다.

```java
// Aggregate Root — 어떠한 어노테이션도 없음 (패턴 설명용 간략 버전)
public final class User {
    private final UserId id;
    private UserName name;
    private UserStatus status;
    private final OwnerId ownerId;
    private final long version;
    private final List<DomainEvent> domainEvents = new ArrayList<>();

    // private 생성자 — 팩토리 메서드를 통해서만 생성
    private User(UserId id, UserName name, UserStatus status,
                   OwnerId ownerId, long version) {
        this.id = Objects.requireNonNull(id, "UserId must not be null");
        this.name = Objects.requireNonNull(name, "UserName must not be null");
        this.status = Objects.requireNonNull(status, "UserStatus must not be null");
        this.ownerId = Objects.requireNonNull(ownerId, "OwnerId must not be null");
        this.version = version;
    }

    // 1. 신규 생성 — 비즈니스 행위, 이벤트 발행
    public static User create(UserName name, OwnerId ownerId, Instant now) {
        var user = new User(
            UserId.generate(), name, UserStatus.ACTIVE, ownerId, 0L
        );
        user.registerEvent(new UserRegisteredEvent(
            UUID.randomUUID(), "UserRegisteredEvent", user.id.value(), now, 0L, name.value()
        ));
        return user;
    }

    // 2. DB 재구성 — 기술적 복원, 이벤트 미발행
    public static User reconstitute(UserId id, UserName name,
                                       UserStatus status, OwnerId ownerId,
                                       long version) {
        return new User(id, name, status, ownerId, version);
    }

    // 비즈니스 행위 — 도메인 로직이 여기에 캡슐화
    public void suspend(String reason, Instant occurredAt) {
        if (this.status != UserStatus.ACTIVE) {
            throw new UserNotActiveException(this.id.value().toString());
        }
        this.status = UserStatus.SUSPENDED;
        registerEvent(new UserSuspendedEvent(
            UUID.randomUUID(), "UserSuspendedEvent", this.id.value(), occurredAt, this.version, reason
        ));
    }

    private void registerEvent(DomainEvent event) {
        this.domainEvents.add(event);
    }

    public List<DomainEvent> pullDomainEvents() {
        var events = List.copyOf(this.domainEvents);
        this.domainEvents.clear();
        return events;
    }

    // ID 참조만 허용 — 다른 Aggregate 객체 직접 참조 금지
    public OwnerId ownerId() { return this.ownerId; }
    public UserId id() { return this.id; }
    public UserName name() { return this.name; }
    public UserStatus status() { return this.status; }
    public long version() { return this.version; }
}
```


### 5.2 Application Layer

> **규칙:**
> - MUST: 모든 UseCase는 Input Port 인터페이스로 정의한다. "단순 CRUD라서 생략" 금지.
> - MUST: 모든 외부 자원 접근은 Output Port 인터페이스로 정의한다.
> - MUST: 4가지 역할만 수행한다 — 입력 변환, 조회, 위임, 저장.
> - MUST: Command, Query, Result 모두 `record`로 정의한다. Setter 금지.
> - MUST NOT: 비즈니스 정책 판단(if/else 비즈니스 분기)을 둔다.
> - MUST NOT: 기술 키워드(`DSLContext`, `WebClient` 등)를 사용한다.
> - MUST NOT: `@Transactional`을 직접 부착한다. TX는 Configuration에서 프록시로 적용.
> - MUST NOT: Presentation DTO(Web Request/Response)를 직접 참조한다.

#### 5.2.1 Application Service 코드 예시

```java
// Input Port — 반드시 인터페이스로 정의
public interface RegisterUserUseCase {
    UserResult execute(RegisterUserCommand command);
}

// Application Service — Input Port 구현, 순수 Java 클래스 (Spring 어노테이션 없음)
public class RegisterUserService implements RegisterUserUseCase {
    private final LoadUserPort loadUserPort;
    private final SaveUserPort saveUserPort;
    private final Clock clock;

    public RegisterUserService(LoadUserPort loadUserPort,
                                SaveUserPort saveUserPort,
                                Clock clock) {
        this.loadUserPort = loadUserPort;
        this.saveUserPort = saveUserPort;
        this.clock = clock;
    }

    @Override
    public UserResult execute(RegisterUserCommand command) {
        var now = clock.instant();

        // 1. Command → Domain 변환
        var name = new UserName(command.name());
        var ownerId = new OwnerId(command.ownerId());

        // 2. 비즈니스 규칙 검증 (LoadPort 사용)
        if (loadUserPort.existsByName(name)) {
            throw new UserAlreadyExistsException(name.value());
        }

        // 3. 도메인 행위 위임
        var user = User.create(name, ownerId, now);

        // 4. 저장 (이벤트 수거·Outbox 기록은 Adapter가 수행)
        saveUserPort.save(user);

        // 5. 결과 변환 (Application DTO)
        return new UserResult(user.id().value().toString(), user.name().value());
    }
}
```

**DTO 불변성 강제** — Command, Query, Result 모두 `record`. Setter 금지.

### 5.3 Inbound Adapter Layer

> **규칙:**
> - MUST: Input Port(UseCase 인터페이스) 타입에만 의존한다. 구현체 직접 참조 금지.
> - MUST: Web Request DTO → Application Command DTO 변환은 명시적 Mapper로 수행한다.
> - MUST NOT: `domain` 패키지의 어떤 클래스도 import한다.

### 5.4 Outbound Adapter Layer

> **규칙:**
> - MUST: Output Port 구현체만 위치한다.
> - MUST: SavePort 구현체가 `pullDomainEvents()` → Outbox/이벤트 발행을 수행한다.
> - MUST: Domain ↔ 기술 구조(jOOQ Record 등) 변환은 명시적 Mapper로 수동 수행한다.
> - MUST: DB 로드 시 `Aggregate.reconstitute()`를 호출한다.
> - MUST: 구현체 네이밍 — `{Subject}PersistenceAdapter`(LoadPort+SavePort), `{Subject}QueryAdapter`(QueryPort).

### 5.5 Configuration Layer

> **규칙:**
> - MUST: 조립(Bean 와이어링, 프로파일 설정)만 수행한다.
> - MUST: TX 프록시를 Configuration에서 적용한다 (§7 참조).
> - SHOULD: `@Bean` 명시적 조립 또는 `BeanRegistrar`(Spring Boot 4) 사용. `@ComponentScan` 최소화.
> - MUST NOT: 비즈니스 로직을 포함한다.


## 6. 매핑 전략

### 6.1 전체 계층 매핑 흐름

```
[HTTP Request]
    ↓ WebMapper.toCommand()
[Command]  (Application DTO — record, 원시 타입)
    ↓ Application Service: VO 생성 + Aggregate.create()
[Domain Model]
    ↓ PersistenceMapper.toRecord()
[jOOQ Record]
    ↓ DB 저장/조회
    ↓ PersistenceMapper.toDomain() → Aggregate.reconstitute()
[Domain Model]
    ↓ Application Service: Result DTO 생성
[Result]  (Application DTO — record)
    ↓ WebMapper.toResponse()
[HTTP Response]
```

### 6.2 4종 데이터 구조

| 구조 | 위치 | 목적 |
|------|------|------|
| Web DTO (Request/Response) | adapter-input-web | HTTP 직렬화/역직렬화 |
| Application DTO (Command/Query/Result) | application | 계층 간 전달 (record, 원시 타입) |
| Domain Model | domain | 비즈니스 로직 (순수 Java) |
| DB Record (jOOQ Record 등) | adapter-output-persistence | DB 매핑 |

### 6.3 업계 비교 — 매핑 전략

| 전략 | 설명 | 대표 사례 | 본 프로젝트 |
|------|------|----------|-----------|
| **No Mapping** | 모든 계층이 같은 모델 사용 | 소규모 CRUD | ❌ 금지 |
| **Two-Way** | Domain ↔ DTO 변환만 | 많은 실무 프로젝트 | ❌ 불충분 |
| **Full Mapping** | 모든 경계에서 명시적 변환 | Hombergs 권장, 본 프로젝트 | ✅ 채택 |
| **One-Way** | 상태를 불변 Command로 전달 | 함수형 스타일 | ❌ |

> **규칙:**
> - MUST: Full Mapping 전략을 채택한다. 모든 계층 경계에서 명시적 변환을 수행한다.
> - MUST: 4종 데이터 구조를 분리한다 — Web DTO, Application DTO, Domain Model, DB Record.
> - MUST NOT: No Mapping(전 계층 동일 모델)을 사용한다.

---

## 7. 트랜잭션 관리

### 7.1 Configuration 프록시 방식

> **규칙:**
> - MUST: 트랜잭션 경계는 Configuration 모듈에서 프록시(AOP) 또는 데코레이터 패턴으로 외부에서 적용한다.
> - MUST: Application Service 코드에 Spring `import`가 단 하나도 없어야 한다.
> - MUST NOT: Application Service 클래스에 `@Transactional` 또는 트랜잭션 관련 어노테이션을 직접 부착한다.
> - MUST NOT: Application 모듈의 `build.gradle.kts`에 `spring-tx` 의존성을 포함한다.

```java
// boilerplate-identity-configuration 모듈
@Configuration
public class BeanConfiguration {

    @Bean
    public RegisterUserUseCase registerUserUseCase(
            LoadUserPort loadPort,
            SaveUserPort savePort,
            Clock clock,
            PlatformTransactionManager txManager) {

        // 순수 Java 인스턴스 생성
        var service = new RegisterUserService(loadPort, savePort, clock);

        // 트랜잭션 프록시를 감싸서 반환
        var proxyFactory = new TransactionProxyFactoryBean();
        proxyFactory.setTarget(service);
        proxyFactory.setTransactionManager(txManager);

        var txAttr = new Properties();
        txAttr.setProperty("execute*", "PROPAGATION_REQUIRED");
        proxyFactory.setTransactionAttributes(txAttr);

        proxyFactory.afterPropertiesSet();
        return (RegisterUserUseCase) proxyFactory.getObject();
    }
}
```

이 방식의 핵심:
* Application Service 코드에는 Spring `import`가 **단 하나도 없습니다.**
* `RegisterUserService`는 순수 Java 클래스이며, 트랜잭션은 Configuration 모듈이 조립 시점에 프록시로 입힙니다.
* Application 모듈의 테스트에서 트랜잭션 없이 순수 단위 테스트가 가능합니다.

### 7.2 업계 비교 — TX 위치

| 접근 | 위치 | 대표 사례 | 장점 | 단점 |
|------|------|----------|------|------|
| **Application Service 직접** | `@Transactional` on Service | Spring 공식 예제 대부분 | 단순 | Spring 의존성 침투 |
| **Configuration 프록시** | ProxyFactoryBean / AOP | 본 프로젝트, 순수주의 | Application 순수 Java | 설정 복잡 |
| **Use Case Decorator** | Decorator 패턴 | Hombergs | 프레임워크 무관 | 클래스 증가 |

### 7.3 TX 프록시 자동화 (UseCase 10개 이상)

UseCase가 증가하면 수동 Bean 정의의 보일러플레이트가 급증한다. Spring Boot 4의 `BeanRegistrar` API를 활용한 일괄 등록을 권장한다.

---


## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 1 — 아키텍처 표준** | 규칙 35조, Gradle, Flyway, Docker, 네이밍, 테스트 |
| **Part 2 — DDD** | 전술적 설계(Entity, VO, Aggregate, Event, Service) 상세 |
| **Part 4 — Spring Modulith & 프로젝트 인프라** | Event Publication, 마이크로서비스 전환 |
| **Part 5 — CQRS** | Command/Query 분리, 이벤트 흐름, Outbox |
| **Part 12 — Security & Authorization** | 인가 배치, RequestContext 계층별 접근, ScopedValue |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v1.0~v3.8** | **2026-04-07~10** | **(구) DDD 전술+헥사고날+CQRS 혼합 문서. 상세 이력은 구 Part 2 참조.** |
| **v4.0** | **2026-04-11** | **순수 헥사고날 문서로 재구성. [1] DDD 전술 설계(구 §5)를 Part 1로 이관. [2] CQRS 조회 전략(구 §6)을 Part 3로 이관. [3] §2 유사 아키텍처 비교(Clean/Onion/Hexagonal) 신설. [4] §7 TX 관리 업계 비교 추가. [5] §6 매핑 전략 업계 비교 추가. [6] 15대 헌법에 Part 1 규칙 번호 매핑.** |
| **v5.0** | **2026-04-13** | **§4-§7 MUST/MUST NOT 명시적 마킹 추가 (5건→42건). 모듈 규칙(4건), Domain Layer(7건), Application Layer(8건), Inbound Adapter(3건), Outbound Adapter(5건), Configuration(4건), 매핑 전략(3건), TX 프록시(4건).** |
