# [Part 1] 프로젝트 아키텍처 표준

> 프로젝트 구조, 규칙, 네이밍, 검증, 테스트, 워크플로우 — "우리는 이렇게 한다"

**Version: v1.4**

**"모든 규칙은 한 곳에. 개념은 각 Part에."**

> **요구 수준 키워드**: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

> **범위**: 본 문서는 DDD(Part 2), Hexagonal(Part 3), Spring Modulith(Part 4), CQRS(Part 5) 전반에 걸치는 **프로젝트 공통 규칙과 표준**을 정의한다. 각 개념의 상세 설명은 해당 Part를 참조한다.

> **대상 독자**: 개발자, AI 코딩 에이전트 모두. 규칙은 기계적으로 파싱 가능한 테이블 형식이다.

> **보일러플레이트 전략**: 순수주의 아키텍처의 매핑/Port/DTO 보일러플레이트는 AI 코딩 에이전트(Part 6 AI Coding Playbook)가 흡수한다. 이것은 비용이 아니라 아키텍처 경계의 물리적 증명이다.

---

## 1. 프로젝트 구조

> "우리 프로젝트는 이렇게 생겼다." — Identity / Notification / Audit 3개 BC 기준.

```
spring-vibe-boilerplate/
│
├── boilerplate/
│   │
│   ├── boilerplate-boot-api/                              ← 조립 (@Modulithic, BootJar)
│   ├── boilerplate-shared-event/                          ← Published Language (BC 간 Integration Event)
│   │
│   ├── identity/                                          ← BC #1: 사용자/인증 관리
│   │   ├── boilerplate-identity-domain/                   ← 순수 Java. 외부 의존 제로
│   │   ├── boilerplate-identity-application/              ← domain만 의존. Port, Service, DTO
│   │   ├── boilerplate-identity-configuration/            ← Bean 등록, TX 프록시, EventTranslator
│   │   ├── boilerplate-identity-adapter-input-api/        ← REST Controller
│   │   ├── boilerplate-identity-adapter-input-event/      ← BC 내 Aggregate 간 + BC 간 이벤트 수신
│   │   ├── boilerplate-identity-adapter-output-persist/   ← jOOQ, Flyway
│   │   └── boilerplate-identity-adapter-output-cache/     ← Caffeine 캐시 (선택)
│   │
│   ├── notification/                                      ← BC #2: 알림 발송
│   │   ├── boilerplate-notification-domain/
│   │   ├── boilerplate-notification-application/
│   │   ├── boilerplate-notification-configuration/
│   │   ├── boilerplate-notification-adapter-input-event/  ← @ApplicationModuleListener
│   │   ├── boilerplate-notification-adapter-output-persist/
│   │   └── boilerplate-notification-adapter-output-external/ ← Email, SMS API
│   │
│   └── audit/                                             ← BC #3: 감사 로그 (fan-in)
│       ├── boilerplate-audit-domain/
│       ├── boilerplate-audit-application/
│       ├── boilerplate-audit-configuration/
│       ├── boilerplate-audit-adapter-input-event/         ← 모든 BC 이벤트 수신
│       └── boilerplate-audit-adapter-output-persist/
│
├── gradle/libs.versions.toml                              ← 버전 카탈로그 (Part 4 §6)
├── config/checkstyle/checkstyle.xml                       ← Checkstyle 규칙 (Part 9 §5.1)
├── rewrite.yml                                            ← OpenRewrite 레시피 (Part 9 §5.3)
├── lefthook.yml                                           ← Git Hooks (Part 9 §2)
├── build.gradle.kts                                       ← convention plugin 기반 설정 (Part 4 §5)
├── build-logic/                                           ← convention plugins (Part 4 §5)
└── settings.gradle.kts                                    ← 커스텀 module() 함수 (Part 4 §4)
```

### 1.1 네이밍 규칙

모든 모듈은 **프로젝트명(`boilerplate`)을 접두어로 공유**한다.

```
boilerplate-{bc}-{layer}

예시:
  boilerplate-identity-domain
  boilerplate-notification-adapter-input-event
  boilerplate-audit-configuration
```

BC에 속하지 않는 공유 모듈:

```
boilerplate-boot-api          ← 전체 조립 (단일 JAR)
boilerplate-shared-event      ← Published Language
```

### 1.2 모듈 유형

| 유형 | 모듈명 패턴 | 역할 | convention plugin |
|------|-----------|------|------|
| **Domain** | `boilerplate-{bc}-domain` | 순수 Java. Entity, VO, Event, Exception | `java-conventions`, `coverage-gate-conventions` |
| **Application** | `boilerplate-{bc}-application` | Port, Service, DTO. domain만 의존 | `java-conventions`, `coverage-gate-conventions` |
| **Configuration** | `boilerplate-{bc}-configuration` | Bean 등록, TX 프록시, EventTranslator | `spring-conventions` |
| **Adapter Input API** | `boilerplate-{bc}-adapter-input-api` | REST Controller | `spring-conventions`, `mapstruct-conventions` |
| **Adapter Input Event** | `boilerplate-{bc}-adapter-input-event` | `@ApplicationModuleListener` 이벤트 수신 | `spring-conventions` |
| **Adapter Input WS** | `boilerplate-{bc}-adapter-input-ws` | WebSocket (필요 시) | `spring-conventions` |
| **Adapter Output Persist** | `boilerplate-{bc}-adapter-output-persist` | jOOQ, Flyway | `spring-conventions`, `jooq-conventions`, `mapstruct-conventions` |
| **Adapter Output Cache** | `boilerplate-{bc}-adapter-output-cache` | Caffeine (필요 시) | `spring-conventions` |
| **Adapter Output External** | `boilerplate-{bc}-adapter-output-external` | 외부 API 클라이언트 (필요 시) | `spring-conventions` |
| **Boot API** | `boilerplate-boot-api` | `@Modulithic`, BootJar, 전체 조립 | `spring-boot-app-conventions` |
| **Shared Event** | `boilerplate-shared-event` | Integration Event (Published Language) | `java-conventions` |

> **모든 BC가 모든 어댑터를 가질 필요는 없다.** BC의 역할에 맞게 선택한다. 단, **Aggregate Root가 2개 이상인 BC는 `adapter-input-event`가 필수**이다 — 같은 BC 내 다른 Aggregate의 Domain Event를 수신하여 별도 TX로 처리해야 하기 때문이다 (A-9: 1 TX = 1 Aggregate). 다른 BC의 Integration Event를 수신하는 경우에도 필요하다.

### 1.3 아키텍처 특성

> **하이브리드**: Gradle 멀티모듈(컴파일 타임 격리) + Spring Modulith(이벤트 기반 BC 간 통신). `boilerplate-boot-api`는 `@Modulithic`으로 선언되며, Outbox는 Modulith Event Publication Registry를 사용한다. `configuration` 모듈의 EventTranslator가 Domain Event → Integration Event 변환을 담당한다.

> **빌드 시스템**: Gradle 공식 `build-logic` (Convention Plugins). 모듈별 `build.gradle.kts`에는 convention plugin만 적용. settings.gradle.kts, convention plugin 정의, 버전 카탈로그 상세는 **Part 4 §4-6** 참조.

---

## 2. 아키텍처 규칙 총정리 (D-14 / A-11 / AD-7 / T-3 = 35조)

> 모든 MUST/MUST NOT 규칙이 **이 섹션 하나에** 있다. AI 에이전트는 이 섹션만 스캔하면 전체 규칙을 파악한다.

**업계 분류 범례:**

| 분류 | 의미 |
|------|------|
| **DDD 표준** | Evans/Vernon/Khononov 등 DDD 원전 저자 합의 |
| **헥사고날 표준** | Cockburn/Hombergs 등 헥사고날 커뮤니티 합의 |
| **CQRS 모범 관행** | Young/Vernon 등 CQRS 커뮤니티 관행 |
| **사실상 표준** | 업계 대다수 채택. 프레임워크/라이브러리 기본 지원 |
| **Java 모범 관행** | Java 커뮤니티 확산. JDK 공식 기능 활용 |
| **Vernon 관행** | Vernon IDDD에서 제시. 업계 일부 채택 |
| **순수주의 선택** | 본 프로젝트 고유. 업계 대다수와 다를 수 있음 |
| **프로젝트 규칙** | 본 프로젝트에서만 적용하는 규칙 |
| **의도된 타협** | 원전과 다른 선택. 근거가 명시되어 있음 |

### 2.1 Domain 계층 규칙

| # | 규칙 | 수준 | 업계 분류 |
|---|------|------|----------|
| D-1 | 외부 의존성 제로. `build.gradle.kts`의 `dependencies {}` 비어 있어야 함 | MUST NOT | 헥사고날 표준 (Hombergs) |
| D-2 | 프레임워크 어노테이션 금지. `@Entity`, `@Component`, `@Valid` 등 일체 금지 | MUST NOT | 순수주의 선택 (JPA 사용이 다수파) |
| D-3 | 로깅 프레임워크 금지. 상태 변화는 반환값, 예외, 이벤트로 표현 | MUST NOT | 순수주의 선택 |
| D-4 | 시스템 시계 금지. `Instant.now()` 금지. Application이 `Instant` 전달 | MUST NOT | Java 모범 관행 (테스트 가능성) |
| D-5 | Rich Domain Model 강제. 비즈니스 로직은 Entity/VO의 행위 메서드 내부 | MUST | DDD 표준 (Evans/Vernon/Khononov) |
| D-6 | Value Object는 `record` 강제. 예외 없음 | MUST | Java 모범 관행 (Java 16+) |
| D-7 | Primitive Obsession 금지. 모든 도메인 의미 값을 VO로 포장 | MUST NOT | DDD 표준 (Evans/Vernon) |
| D-8 | create() / reconstitute() 분리. public 생성자 금지 | MUST | Vernon 관행 |
| D-9 | Aggregate 간 객체 참조 금지. ID 참조만 허용 | MUST NOT | DDD 표준 (Vernon "작은 Aggregate") |
| D-10 | Domain에 Repository/Port 인터페이스 금지. Application의 Output Port가 유일 위치 | MUST NOT | 의도된 타협 (아래 설명) |
| D-11 | Domain Service → Port 호출 금지. 데이터는 Application이 파라미터로 전달 | MUST NOT | 순수주의 선택 (Evans/Vernon은 허용) |
| D-12 | 금지 접미사: `*Handler`, `*Processor`, `*Manager`, `*Helper`, `*Util`, `*VO`, `*Entity` | MUST NOT | 프로젝트 규칙 |
| D-13 | Domain Event는 Aggregate별 `sealed interface`, Exception은 `sealed class`로 그룹화 | MUST | Java 모범 관행 (Java 17+) |
| D-14 | Entity/Domain Service 파라미터는 `Objects.requireNonNull`로 null 거부 | MUST | Java 모범 관행 |

> **D-10 Evans 원전과의 차이**: Evans(2003)와 Vernon(2013)의 원전에서는 Repository 인터페이스가 Domain 계층에 위치하며, `UserRepository.findByEmail()`은 유비쿼터스 언어의 일부로 간주된다. 본 프로젝트는 도메인 모델의 순수성보다 **헥사고날 아키텍처의 포트 분리 원칙(DIP)을 실무적으로 우선**하는 의도된 선택이다. 이로써 Domain 모듈의 `dependencies {}`가 완전히 비어 있음을 보장하고, 영속성 기술 교체 시 Domain 코드 변경이 제로가 된다.

> **D-11 트레이드오프**: Evans/Vernon 원전에서는 Domain Service가 Repository를 호출하는 것이 정상이다. 본 규칙은 Domain 모듈이 Application 모듈에 의존하는 순환을 원천 차단한다. 대가로 Application Service가 데이터를 미리 로드해야 하나, 이는 Application의 4가지 허용 역할(변환, 조회, 위임, 저장) 범위 내이다. "읽기 전용 Query Port 주입" 예외도 허용하지 않는다 — 예외는 확산된다.

> **D-12 금지 접미사 상세:**
>
> | 금지 접미사 | 이유 | 대안 |
> |---|---|---|
> | `*Handler` | 기술 패턴 용어 | 행위를 표현하는 도메인 메서드 |
> | `*Processor` | 기술 패턴 용어 | Domain Service |
> | `*Manager` | 모호하고 책임 불명확 | 구체적 도메인 역할명 |
> | `*Helper` / `*Util` | 절차적 프로그래밍 잔재 | VO의 행위 메서드 |
> | `*VO` / `*Entity` | DDD 빌딩 블록을 접미사로 쓰는 건 중복 | 도메인 개념 그 자체를 이름으로 |

### 2.2 Application 계층 규칙

| # | 규칙 | 수준 | 업계 분류 |
|---|------|------|----------|
| A-1 | `domain` 모듈만 의존. Spring, jOOQ, Jackson 등 기술 의존 금지 | MUST NOT | 헥사고날 표준 |
| A-2 | Input Port 인터페이스 필수. "단순 CRUD라서 생략" 금지 | MUST | 순수주의 선택 (Hombergs 권장) |
| A-3 | Output Port 3분할. Load/Save/Query 분리 | MUST | CQRS 모범 관행 |
| A-4 | `@Transactional` 금지. TX는 Configuration에서 프록시 적용 | MUST NOT | 순수주의 선택 (Spring 공식은 허용) |
| A-5 | 비즈니스 판단 금지. if/else 비즈니스 분기는 Domain에서 수행 | MUST NOT | DDD 표준 |
| A-6 | EventPublisher 직접 호출 금지. `savePort.save(aggregate)`만 호출 | MUST NOT | Vernon 관행 |
| A-7 | Command/Query 필드는 원시 타입. Domain VO 사용 금지 | MUST | 헥사고날 모범 관행 (Hombergs) |
| A-8 | UseCase 간 직접 호출 금지 | MUST NOT | 순수주의 선택 |
| A-9 | 1 TX = 1 Aggregate. 다중 Aggregate → 이벤트 기반 분리 | MUST | DDD 표준 (Vernon) |
| A-10 | DTO는 `record` 강제 | MUST | Java 모범 관행 |
| A-11 | ScopedValue로 비즈니스 컨텍스트(userId, tenantId) 전파. traceId는 OTel 자동. ThreadLocal 금지 | MUST | Java 모범 관행 (Java 25 표준 API) |

> **A-4 프록시 누락 방지**: UseCase 10개 이상 규모에서는 Spring Boot 4의 `BeanRegistrar` API로 UseCase 인터페이스를 스캔하여 TX 프록시를 일괄 등록한다. 수동 등록 누락을 구조적으로 차단. 상세는 Part 3 §7 참조.

### 2.3 Adapter 계층 규칙

| # | 규칙 | 수준 | 업계 분류 |
|---|------|------|----------|
| AD-1 | Inbound Adapter → Domain 직접 참조 금지. Application Port에만 의존 | MUST NOT | 헥사고날 표준 |
| AD-2 | Adapter 간 직접 참조 금지. 순환 의존 원천 차단 | MUST NOT | 헥사고날 모범 관행 |
| AD-3 | SavePort 구현체가 이벤트 수거. `pullDomainEvents()` → Outbox/이벤트 발행, 같은 TX | MUST | Vernon 관행 |
| AD-4 | 수동 매핑. Domain ↔ 기술 구조 변환은 명시적 Mapper | MUST | 순수주의 선택 (Hombergs Full Mapping) |
| AD-5 | reconstitute() 사용. DB 로드 시 Aggregate.reconstitute() 호출 | MUST | Vernon 관행 |
| AD-6 | Adapter/Configuration에서 JSpecify `@Nullable`/`@NonNull` 적용. Domain/Application 금지 | SHOULD | Java 모범 관행 |
| AD-7 | SavePort UPDATE 시 `WHERE version = ?`. affected == 0 → OptimisticLockException | MUST | 사실상 표준 |

### 2.4 트랜잭션 규칙

| # | 규칙 | 수준 | 업계 분류 |
|---|------|------|----------|
| T-1 | UseCase = TX 경계 | MUST | 헥사고날 모범 관행 |
| T-2 | Controller에서 TX 시작 금지 | MUST NOT | 헥사고날 표준 |
| T-3 | Port 내부에서 독립 TX 시작 금지 | MUST NOT | 헥사고날 모범 관행 |

> **참고**: "1 TX = 1 Aggregate"는 A-9에서 정의. "다중 Aggregate → 이벤트 기반 분리"도 A-9에 통합.

> **A-9 수신측**: 이벤트를 수신하여 다른 Aggregate를 변경하는 핸들러는 `adapter-input-event` 모듈에 위치한다. 같은 BC 내 Domain Event든, 다른 BC의 Integration Event든 동일한 패턴이다: Event → Command(원시 타입) → UseCase 호출 → 별도 TX. 상세는 Part 4 §8 참조.

### 2.5 15대 헌법 — 규칙 요약 매핑

> 아래는 §2.1~2.4의 35개 규칙을 **15개 원칙으로 요약**한 것이다. 새로운 규칙이 아니라 위 규칙의 다른 표현이다.

| # | 원칙 | 규칙 매핑 |
|---|------|----------|
| 1 | 모든 비즈니스 로직은 Domain에. | D-5 |
| 2 | Application은 오케스트레이션만. | A-5 |
| 3 | Domain은 외부 기술을 모른다. | D-1~D-4 |
| 4 | Domain에 Repository 금지. Output Port만. | D-10 |
| 5 | 모든 UseCase는 Input Port 인터페이스. | A-2 |
| 6 | 모든 외부 자원 접근은 Output Port 인터페이스. | A-3 |
| 7 | Inbound Adapter는 Application Port에만 의존. | AD-1 |
| 8 | 1 TX = 1 Aggregate. | A-9 |
| 9 | Aggregate 간 객체 참조/TX 결합 금지. | D-9, A-9 |
| 10 | BC 간 소스 코드 직접 참조 금지. | Part 2 §4.4 |
| 11 | 모든 계층 경계에서 명시적 매핑. | AD-4 |
| 12 | Application에 @Transactional 금지. | A-4, T-1 |
| 13 | 이벤트: Outbox, 5필드, SavePort 수거. | AD-3, A-6, D-13 |
| 14 | 추적성(Trace ID) + 실패 격리(DLQ). | A-11, §7 |
| 15 | "단순 CRUD" 아키텍처 우회 금지. | A-2 |

---

## 3. ID 타입 전략

### 3.1 VO 래핑 기준

| 영역 | 판단 질문 | 전략 | 예시 |
|------|----------|------|------|
| **Core Domain** | 비즈니스 생명주기를 가지는 식별 대상인가? | `record` VO 래핑 | `UserId`, `Email`, `OrderId` |
| **Events & Infrastructure** | 과거의 사실 또는 인프라 추적 목적인가? | UUID 직접 사용 | `eventId`, `aggregateId` |

근거: 식별자는 생명주기와 고유성을 나타내는 도메인의 핵심 개념이다. 이벤트는 과거의 사실이며 인프라 경계에서 공통 타입으로 처리되므로 UUID를 직접 사용한다.

### 3.2 업계 비교

| 프레임워크 | aggregateId 타입 | 분류 |
|-----------|-----------------|------|
| Axon Framework | String | 사실 |
| CloudEvents (CNCF) | String (subject) | 사실 |
| EventStoreDB | String (stream name) | 사실 |
| jMolecules | 타입 미강제 | 사실 |
| 본 프로젝트 | UUID | 업계 사실상 표준(String/UUID) 내 선택 |

### 3.3 식별자 생성 전략

| 전략 | 순차성 | B-Tree 친화 | 표준 | 본 프로젝트 |
|------|:---:|:---:|------|:---:|
| UUIDv4 | ❌ 랜덤 | ❌ 단편화 | RFC 4122 | ❌ 금지 |
| **UUIDv7** | ✅ 시간 기반 | ✅ 순차 삽입 | RFC 9562 (2024) | ✅ 권장 |
| **ULID** | ✅ 시간 기반 | ✅ 순차 삽입 | 비표준 (사실상 표준) | ✅ 허용 |
| Auto Increment | ✅ | ✅ | — | ❌ 금지 |

**MUST**: Aggregate Root의 식별자는 **UUIDv7 또는 ULID**를 기본 표준으로 사용한다. UUIDv4는 B-Tree 인덱스 환경에서 페이지 분할에 의한 쓰기 성능 저하를 야기하므로 금지한다.

> **순수 Java UUIDv7 구현**: RFC 9562 §5.7 준수. 전체 코드는 Part 7 §1.1 참조. `SecureRandom`은 static final — 매 호출 초기화 금지. `System.currentTimeMillis()`는 정렬 힌트일 뿐 비즈니스 시각이 아니므로 D-4에 저촉되지 않는다.

> **Java 26 참고**: JDK 26 (2026.03.17 GA, 비LTS)에서 `UUID.ofEpochMillis(long)` 네이티브 API가 추가되었다. 본 프로젝트는 Java 25 LTS를 전제하므로 순수 Java 구현을 사용한다.

---

## 4. 네이밍 표준

### 4.1 전체 네이밍 테이블

| 계층 | 객체 구분 | 명명 규칙 | 예시 |
|------|-----------|-----------|------|
| **Adapter (In)** | Request DTO | `{Subject}Request` | `UserRegistrationRequest` |
| **Adapter (In)** | Response DTO | `{Subject}Response` | `UserDetailResponse` |
| **Core (In)** | Command | `{Verb}{Subject}Command` | `RegisterUserCommand` |
| **Core (In)** | Query | `{Verb}{Subject}Query` | `FindUserByIdQuery` |
| **Core (In)** | Command UseCase | `{Verb}{Subject}UseCase` | `RegisterUserUseCase` (인터페이스) |
| **Core (In)** | Query UseCase | `{Verb}{Subject}UseCase` | `FindUserByIdUseCase` (인터페이스) |
| **Core** | UseCase 구현체 | `{Verb}{Subject}Service` | `RegisterUserService` |
| **Core** | Domain Service | `{Subject}DomainService` | `UserDomainService` |
| **Core (Domain)** | Entity | `{Subject}` | `User` |
| **Core (Domain)** | Value Object | `{Subject}` | `Email`, `UserName` (record) |
| **Core (Domain)** | Domain Event | `{AggregateRoot}{PastTenseVerb}Event` | `UserRegisteredEvent` |
| **Core (Out)** | Load Port | `Load{Subject}Port` | `LoadUserPort` |
| **Core (Out)** | Save Port | `Save{Subject}Port` | `SaveUserPort` |
| **Core (Out)** | Query Port | `{Subject}QueryPort` | `UserQueryPort` |
| **Adapter (Out)** | Persistence 구현체 | `{Subject}PersistenceAdapter` | `UserPersistenceAdapter` |
| **Adapter (Out)** | Query 구현체 | `{Subject}QueryAdapter` | `UserQueryAdapter` |
| **Adapter (Out)** | Cache 구현체 | `{Infra}{Subject}Cache` | `RedisUserCache` |

### 4.2 Infra/Mechanism 접두어

| 접두어 | 용도 |
|--------|------|
| `Rdb` | RDBMS 전반 |
| `Redis` | Redis 캐시 |
| `Http` | 외부 HTTP API 호출 |
| `Grpc` | gRPC 클라이언트 |
| `InMemory` | 테스트용 인메모리 구현 |
| `Webhook` / `Mq` | 이벤트 외부 전파 |

---

## 5. 검증 책임 분리

| 계층 | 검증 유형 | 예시 |
|------|-----------|------|
| **Adapter (In)** | 프로토콜 유효성 | JSON 파싱, 인증 토큰 |
| **Command / Query** | 구조적 유효성 (Self-Validation) | null, 형식, 범위 |
| **UseCase** | 비즈니스 유효성 + VO 변환 | 이메일 중복, 권한 |
| **Domain VO** | 값 유효성 (Self-Validation) | Email 형식, 이름 길이 |
| **Domain Entity** | 불변식 + Null-Safety | 잔액 ≥ 0, 상태 전이 규칙 |

각 계층은 자신의 검증 범위만 책임지며, 하위 계층의 검증을 대행하지 않는다.

---

## 6. 예외 처리 원칙

| 계층 | 예외 유형 | 처리 |
|------|----------|------|
| Domain | 비즈니스 예외 (`DomainException`) | HTTP/기술 의존 절대 금지 |
| Adapter | 기술 예외 → 도메인/Application 예외로 변환 | 기술 예외가 Core까지 전파 금지 |
| Inbound Adapter | `@ControllerAdvice`로 RFC 9457 Problem Details 변환 | `ErrorCode`, `ErrorResponse`는 adapter-input에 위치 |

---

## 7. 추적성 원칙

### 7.1 추적 ID (traceId)

모든 외부 API 요청, 내부 도메인 처리, 발행된 이벤트에 동일한 traceId가 포함되어야 한다. **OpenTelemetry가 자동 전파**하므로 별도 구현 불필요.

- traceId는 OpenTelemetry가 MDC에 자동 주입한다
- 메시지 헤더(Kafka, RabbitMQ)에도 OpenTelemetry가 자동 전파한다
- Domain Event 페이로드에 포함하지 않는다

### 7.2 ScopedValue (Java 25) — 비즈니스 컨텍스트 전파

비즈니스 컨텍스트(userId, tenantId, permissions) 전파는 `ScopedValue`를 사용한다. `ThreadLocal` 금지. Virtual Thread 환경 안전.

```
Filter에서 JWT 파싱 → ScopedValue 바인딩(userId, tenantId, permissions)
  → Application Service 통과 (ScopedValue 자동 전파)
  → Adapter에서 읽기 (메시지 헤더 주입)
```

| 데이터 | 전파 수단 | 담당 |
|--------|----------|------|
| traceId, spanId | MDC (OpenTelemetry 자동) | 인프라 — 코드 불필요 |
| userId, tenantId, permissions | ScopedValue | Adapter(Filter)에서 바인딩 |
| SecurityContext | SecurityContextHolder (ThreadLocal) | Spring Security 관리 |

> **관측성 상세** (OpenTelemetry, 메트릭, 헬스체크, ScopedValue/SecurityContext 공존)는 Part 10(Observability Guide)에서 다룬다. **보안 상세** (RequestContext, 계층별 접근 규칙)는 Part 12(Security & Authorization)에서 다룬다.

---

## 8. 개발 워크플로우

### 8.1 코드 작성 순서 — Inside-Out

**도메인부터 시작하고, 바깥으로 나간다.** 절대 Controller나 DB 스키마부터 시작하지 않는다.

```
1. domain/model/       → Entity, VO, Aggregate
2. domain/event/       → Domain Event
3. domain/service/     → Domain Service (필요 시)
4. domain/exception/   → Domain Exception
5. application/port/   → Input Port, Output Port
6. application/dto/    → Command, Query, Result
7. application/service/ → Application Service
8. adapter/output/     → Persistence Adapter, Query Adapter
9. adapter/input/      → Controller, Mapper
10. configuration/     → Bean 등록, TX 프록시
```

### 8.2 기능 추가 시 워크플로우

Aggregate가 확립된 이후 새로운 UseCase를 추가할 때:

```
1. 용어 확인       → 유비쿼터스 언어에 새 용어가 필요한가?
2. 도메인 행위     → Aggregate Root에 행위 메서드 추가 (+ 이벤트 등록)
3. Domain 테스트   → 순수 Java 단위 테스트로 행위 검증
4. Input Port      → UseCase 인터페이스 정의
5. Command/Query   → DTO 정의 (원시 타입)
6. Application Service → 구현체 작성 (VO 변환 → 행위 위임 → 저장)
7. Application 테스트  → Mock으로 오케스트레이션 검증
8. Adapter 수정    → Port 구현체에 새 메서드 추가 (필요 시)
9. Controller      → Request → Command 변환, Input Port 호출
10. E2E 테스트     → 핵심 경로만
```

---

## 9. 테스트 & 방어선

> 테스트 작성법은 Part 8(Testing Cookbook), 테스트 인프라/도구는 Part 9(Harness Engineering) 참조.

### 9.1 비율

| 계층 | 비율 | 도구 | Spring Context |
|------|------|------|:---:|
| **Domain** | 70% | JUnit + AssertJ | ❌ 금지 |
| **Application** | 15% | JUnit + Mockito | ❌ 금지 |
| **Adapter** | 10% | Testcontainers + jOOQ | ✅ 최소 |
| **E2E** | 5% | RestTestClient + @SpringBootTest | ✅ 전체 |

### 9.2 5중 방어선

| 방어선 | 수단 | 시점 | 실패 시 |
|--------|------|------|--------|
| **0** | Lefthook (pre-commit/pre-push) | 로컬 | 커밋/푸시 거부 |
| **1** | Gradle 멀티모듈 | 컴파일 | 빌드 실패 |
| **2** | Error Prone + Checkstyle + Spotless | 컴파일 | 빌드 실패 |
| **3** | ArchUnit + JUnit + JaCoCo 80% | 테스트 | 테스트 실패 |
| **4** | PIT Mutation + AI Eval | CI | PR 차단 |

> 상세 설정 (Lefthook, Checkstyle, JaCoCo, PIT 등)은 Part 9 참조.

---

## 10. PR Review Checklist

모든 PR 생성 시 점검한다.

**Domain 순수성:**
- [ ] `domain` 모듈의 `build.gradle.kts`에 외부 의존성이 없는가? [D-1]
- [ ] `domain`에 로깅, 시스템 시계, 영속성 인터페이스가 없는가? [D-3, D-4, D-10]
- [ ] 비즈니스 로직이 Entity/VO 내부에 있는가? (Anemic Model 금지) [D-5]
- [ ] 모든 VO가 `record`인가? 원시 타입이 VO로 포장되었는가? [D-6, D-7]
- [ ] `create()`/`reconstitute()` 분리, public 생성자 없는가? [D-8]
- [ ] Domain에 금지 접미사가 없는가? [D-12]

**Port & Adapter:**
- [ ] 새 UseCase에 Input Port 인터페이스가 있는가? [A-2]
- [ ] Inbound Adapter가 Domain을 직접 참조하지 않는가? [AD-1]
- [ ] Adapter 간 직접 참조가 없는가? [AD-2]
- [ ] Application Service에 `@Transactional`이 없는가? [A-4]
- [ ] 모든 계층 경계에서 명시적 DTO 변환이 있는가? [AD-4]

**이벤트 & 동시성:**
- [ ] Domain Event에 5필드가 포함되었는가? [D-13]
- [ ] SavePort에 `pullDomainEvents()` → Outbox가 있는가? [AD-3]
- [ ] SavePort UPDATE에 `version` 조건절이 있는가? [AD-7]
- [ ] 1 TX = 1 Aggregate를 준수하는가? [A-9]

**테스트:**
- [ ] Domain 테스트가 Spring 없이 순수 Java인가?

---

## 11. 실용주의 대비 차이점 요약

| 항목 | 실용주의 (Pragmatic) | 순수주의 (본 프로젝트) |
|------|---------------------|---------------------|
| 모듈 구조 | 단일 모듈 허용 | 멀티 모듈 강제 |
| Input Port | 선택적 | 필수 |
| Presentation DTO → Application | 직접 전달 허용 | 명시적 매핑 강제 |
| Domain 의존성 | `jakarta.validation` 허용 | 외부 의존성 일체 금지 |
| Domain에 Repository | 존재 (Evans 스타일) | 금지. Output Port만 |
| 단순 CRUD 예외 | 우회 허용 | 예외 없음 |
| @Transactional | Application에 직접 | 금지. Configuration 프록시 |
| 계층 간 매핑 | 불필요 시 생략 | Command Side: 모든 경계에서 강제. **Query Side: DB→DTO 직접 프로젝션 허용** (Part 5 §4) |
| 아키텍처 강제 | ArchUnit = 1차 | 멀티 모듈 = 1차, ArchUnit = 2차 |

---

## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 0 — Series Index** | 시리즈 전체 목차, 기술 스택 전제 조건 |
| **Part 2 — DDD** | 전략/전술 설계, 안티패턴, 판단 규칙 |
| **Part 3 — Hexagonal Architecture** | Port/Adapter, 매핑, TX 패턴 |
| **Part 4 — Spring Modulith & 프로젝트 인프라** | settings.gradle.kts, build-logic, 버전 카탈로그, Event Publication |
| **Part 5 — CQRS** | Command/Query, 이벤트, Outbox |
| **Part 6 — AI Coding Playbook** | 스캐폴딩, 자기검증, CLAUDE.md |
| **Part 7 — Reference Implementation** | 전체 동작 코드 (정본), UUIDv7 구현 |
| **Part 8 — Testing Cookbook** | 테스트 작성법 |
| **Part 9 — Harness Engineering** | 5중 방어선, 품질 도구, CI 통합 |
| **Part 10 — Observability** | 관측성, ScopedValue, 메트릭 |
| **Part 11 — CI/CD Pipeline** | GitHub Actions, Docker, 배포 전략 |
| **Part 12 — Security & Authorization** | 인가 배치, Permission 모델, 토큰, ScopedValue 컨텍스트 |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v1.0** | **2026-04-11** | **신설. 구 Part 1-4에 흩어진 공통 규칙/규범을 단일 문서로 통합.** |
| **v1.1** | **2026-04-11** | **재구성. [1] §2에 D+A+AD+T 35개 규칙 통합. [2] 각 규칙에 '업계 분류' 컬럼 추가. [3] 15대 헌법을 §2.5 요약 매핑으로 축약. [4] D-10, D-11 blockquote를 테이블 밖으로 분리.** |
| **v1.2** | **2026-04-12** | **실제 프로젝트 기준 갱신. §1 프로젝트 구조를 8모듈 플랫 구조로 변경. linecorp recipe 참조 추가.** |
| **v1.3** | **2026-04-12** | **전체 점검 17건 수정. [E-1] 규칙 수 35로 통일(§2 제목·§2.5·변경이력). [E-2] A-4 blockquote를 Application 테이블 밖으로 이동(테이블 깨짐 수정). [E-3] 모듈 수 8→9개. [E-4] 3중→5중 방어선(Part 9 v1.2 반영). [E-5] §1.1~1.5 빈 스텁 삭제→Part 4 참조 한 줄로 대체. [E-6] 트리 정렬 수정. [E-7] 루트 경로 `io.github.ppzxc.boilerplate/`→`spring-vibe-boilerplate/`. [C-1] §2 제목에 규칙 분류별 수 명시. [C-2] §9 테스트를 Part 8·9 참조로 축약. [C-3] UUIDv7 코드 40줄→Part 7 참조로 축약. [O-1] §3·§4 교체(ID전략→네이밍 순서). [O-3] §8·§9 교체(워크플로우→테스트 순서). [P-1] 트리를 실제 중첩 구조(`boilerplate/boilerplate-*/`)로 변경.** |
| **v1.4** | **2026-05-07** | **build-logic 전환 반영. [1] §1 프로젝트 트리 build-logic/ 추가. [2] §1.2 모듈 유형 표 컬럼 "라벨" → "convention plugin", 값 갱신. [3] §1.3 빌드 시스템 설명 build-logic으로 변경. [4] cross-ref 표 갱신.** |
