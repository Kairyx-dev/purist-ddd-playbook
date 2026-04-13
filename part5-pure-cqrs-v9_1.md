# [Part 5] CQRS — 순수 명령/조회 분리 가이드

> 대칭적 CQRS — Command/Query 분리, 3분할 Port, 이벤트 흐름, Outbox

**Version: v9.1**

> **요구 수준 키워드**: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

> **범위**: 본 문서는 CQRS(Command Query Responsibility Segregation) 자체에만 집중한다. DDD 전술 설계는 Part 2, 헥사고날 구조는 Part 3, Spring Modulith는 Part 4에서 다룬다.

---

## 목차

1. [CQRS란](#1-cqrs란) — 원전, CQS와의 관계, Level 구분
2. [업계 리더 비교](#2-업계-리더-비교) — Young, Meyer, Vernon, Dahan
3. [입력 계층: Command & Query](#3-입력-계층-command--query) — 분리 원칙, Self-Validation, 멱등성
4. [출력 계층: 3분할 Port](#4-출력-계층-3분할-port) — Load/Save/Query
5. [Query UseCase 경유 원칙](#5-query-usecase-경유-원칙) — Bypass 금지
6. [트랜잭션 경계](#6-트랜잭션-경계) — 1TX=1Aggregate, 다중 Aggregate
7. [이벤트 흐름](#7-이벤트-흐름) — 5필드, Outbox, sealed 그룹화, 네이밍
8. [전체 흐름 다이어그램](#8-전체-흐름-다이어그램) — Command Side / Query Side
9. [Outbox 패턴 비교](#9-outbox-패턴-비교) — Polling vs CDC vs Modulith
10. [업계 프레임워크 비교](#10-업계-프레임워크-비교) — Axon, Eventuate, Marten

---

## 1. CQRS란

### 1.1 원전

CQRS는 **Bertrand Meyer의 CQS(Command Query Separation)** 원칙의 아키텍처 수준 확장이다.

| 개념 | 창시자 | 수준 | 핵심 |
|------|--------|------|------|
| **CQS** | Bertrand Meyer (1988) | 메서드 수준 | "질문하는 것은 답을 바꾸지 않아야 한다" — 메서드는 상태를 변경하거나 조회하거나 둘 중 하나만 |
| **CQRS** | Greg Young (2010) | 아키텍처 수준 | 상태 변경(Write)과 상태 조회(Read)의 **모델/경로를 분리** |

### 1.2 CQRS Level

| Level | 설명 | 본 문서 |
|-------|------|---------|
| Level 0 | 단일 모델(CRUD) | — |
| **Level 1** | **Command/Query 클래스 분리, 동일 DB** | **기본 적용** |
| Level 2 | 별도 Read Model/Store (Projection) | 확장 시 적용 |
| Level 3 | Event Sourcing | 범위 외 |

Level 2 확장 시: QueryPort 구현체를 Cache, Read-Replica, 또는 별도 Projection Store로 교체. SavePort/LoadPort/QueryPort 분리 구조가 그대로 유지되며, QueryPort 어댑터만 교체.

---

## 2. 업계 리더 비교

| 주제 | Greg Young | Udi Dahan | Vernon (2013) |
|------|-----------|-----------|---------------|
| CQRS 수준 | Level 3(Event Sourcing) 지향 | Level 1-2. "CQRS는 ES 없이도 유용" | Level 1-2. DDD Aggregate와 결합 |
| Read Model | 별도 Projection Store 강력 권장 | 사용 사례에 따라 선택 | QueryPort로 추상화, 구현체 교체 |
| 이벤트 | Event Sourcing의 핵심 | 비동기 메시징 기반 | Domain Event + Outbox |
| 복잡도 견해 | "CQRS 자체는 단순. ES가 복잡성을 추가" | "대부분의 시스템은 Level 1이면 충분" | Level 1로 시작, 필요 시 확장 |

**업계 사실상 표준**: Level 1(클래스 분리, 동일 DB)이 가장 널리 채택됨. Level 3(Event Sourcing)은 특수 도메인(금융, 감사)에서만 정당화됨.

---

## 3. 입력 계층: Command & Query

### 3.1 분리 원칙

외부 요청(Request)을 시스템의 상태를 **변경하는 Command**와 상태를 **조회하는 Query**로 분리하여 처리한다. Command와 Query를 받아서 처리하는 UseCase는 반드시 **Input Port 인터페이스**로 정의한다.

> **규칙:**
> - MUST: 외부 요청을 Command(상태 변경)와 Query(상태 조회)로 분리한다.
> - MUST: Command/Query를 처리하는 UseCase는 Input Port 인터페이스로 정의한다.

### 3.2 왜 분리하는가

- **의도의 명확성**: 이 작업이 시스템을 바꾸는 것(Write)인지, 보여주는 것(Read)인지 즉각 인지할 수 있다.
- **보안 및 정합성**: Command 경로에만 강력한 트랜잭션과 비즈니스 검증을 집중할 수 있다.

### 3.3 비교

| 구분 | BAD ❌ | GOOD ✅ |
|------|--------|---------|
| 명칭 | `UpdateUserRequest`를 서비스에 직접 전달 | `UpdateUserCommand`로 변환 후 전달 |
| 조회 | `GetUserCommand` (명칭 모순) | `FindUserQuery` |
| AI 인식 | 기술 어노테이션과 로직이 섞여 분석 오류 발생 | 순수한 의도(Command)만 전달되어 정확도 향상 |

### 3.4 Command / Query 필드 타입 원칙

> **규칙:**
> - MUST: Command와 Query의 필드는 원시 타입(String, Long, UUID 등)으로 정의한다.
> - MUST: Domain VO로의 변환은 UseCase(Application Service)가 수행한다.
> - MUST NOT: Domain Value Object를 Command/Query 필드 타입으로 사용한다.

Command의 Self-Validation은 원시 타입 수준의 구조적 유효성을 보장한다. Application Service에서 Command의 원시 타입 필드를 Domain Value Object로 변환할 때, VO의 생성자가 도메인 수준의 값 유효성을 추가 검증한다.

### 3.5 Command 자가 검증 (Self-Validation)

Command 객체는 **생성 시점에 항상 유효한 상태**를 보장해야 한다. 유효하지 않은 Command가 UseCase에 도달하는 것을 원천 차단한다.

> **규칙:**
> - MUST: Command는 생성자(또는 Compact Constructor)에서 필수 필드 검증을 수행하고, 실패 시 즉시 예외를 던진다.
> - MUST: 검증 책임 분리 — Command는 구조적 유효성, VO는 도메인 값 유효성, Entity는 불변식.
> - MUST NOT: UseCase 내부에서 Command 필드를 일일이 null 체크한다.

| BAD ❌ | GOOD ✅ |
|--------|---------|
| UseCase 내부에서 Command 필드를 일일이 null 체크 | Command 생성자에서 검증 완료, UseCase는 비즈니스 로직에만 집중 |
| 유효하지 않은 Command가 도메인 계층까지 침투 | 잘못된 입력은 Command 생성 시점에서 즉시 실패 |

```
[Command 생성 흐름]

Adapter(In): Request → Command 변환 (원시 타입 → 원시 타입, Self-Validation)
    ↓  ✅ 유효한 Command만 통과
Core: UseCase에서 Command → Domain VO 변환 (원시 타입 → record VO)
    ↓  VO Compact Constructor가 도메인 수준 값 검증
Core: Domain Entity 행위 호출
```

### 3.6 Command / Query 진화 원칙

Core에 정의된 Command와 Query는 **하위 호환성(Backward Compatibility)**을 유지해야 한다.

| 허용 | 금지 |
|------|------|
| 필드 **추가** (Optional, 기본값 포함) | 기존 필드 **제거** |
| 새로운 Command/Query 타입 신설 | 기존 필드의 **타입 변경** |
| — | 기존 필드의 **의미(Semantics) 변경** |

> **규칙:**
> - MUST: Command/Query는 하위 호환성을 유지한다.
> - MUST: 외부 API 스펙 변경은 Adapter(In)에서 흡수한다.
> - MUST NOT: 기존 필드를 제거, 타입 변경, 의미 변경한다.
> - MUST NOT: Core의 Command/Query에 `V1`, `V2` 접미사 버저닝을 사용한다.

### 3.7 Command 멱등성 원칙

네트워크 재시도, 중복 요청 등으로 인해 동일한 Command가 2회 이상 실행될 수 있다. **상태를 변경하는 Command는 멱등성(Idempotency)을 고려해야 한다.**

> **규칙:**
> - MUST: 상태를 변경하는 Command는 멱등성을 고려한다.
> - SHOULD: 생성형 Command(결제, 주문 등)에는 Idempotency Key를 적용한다.

멱등성 보장 전략은 도메인 특성에 따라 UseCase 또는 SavePort 계층에서 선택한다.

| 전략 | 동작 방식 | 적합한 상황 |
|------|-----------|-------------|
| **자연 멱등** | 동일 입력 → 동일 결과 (UPSERT 등) | 상태 덮어쓰기형 Command |
| **Idempotency Key** | 클라이언트가 고유 키를 전송, DB Unique Constraint로 중복 차단 | 생성형 Command (결제, 주문 등) |
| **조건부 실행** | 현재 상태(버전, 상태값)를 확인 후 실행 | 상태 전이형 Command (Optimistic Lock) |

> **구현 세부 사항**(Idempotency Key 저장소, TTL 등)은 프로젝트별로 결정한다. 본 문서는 "멱등성을 고려해야 한다"는 **원칙**을 정의한다.

### 3.8 Command 동시성 제어 원칙

멱등성이 "동일 요청의 중복 실행"을 방어한다면, 동시성 제어는 **"서로 다른 요청이 동일 리소스를 동시에 변경하려 할 때"**의 경합을 방어한다. 두 문제는 독립적이며, Command는 양쪽 모두를 고려해야 한다.

| 전략 | 동작 방식 | 적합한 상황 |
|------|-----------|-------------|
| **Optimistic Lock** | Entity에 version 필드를 두고, 갱신 시 version 불일치면 실패 | 충돌 빈도가 낮은 일반적인 경우 (기본 권장) |
| **Pessimistic Lock** | DB 레코드를 `SELECT ... FOR UPDATE`로 잠금 | 충돌 빈도가 높고 반드시 순차 처리가 필요한 경우 |
| **Compare-And-Set** | 상태 전이 조건을 WHERE 절에 포함하여 원자적 갱신 | 상태 머신 기반 전이 (예: `PENDING → APPROVED`) |

**기본 권장은 Optimistic Lock이다.** Pessimistic Lock은 데드락 위험이 있으므로 반드시 근거를 명시한다.

> **규칙:**
> - MUST: 모든 SavePort 구현체는 UPDATE 시 Aggregate의 `version` 필드를 WHERE 조건에 포함한다.
> - MUST: 영향 행이 0이면 도메인 예외를 발생시킨다 (Optimistic Lock 실패).
> - MUST: Pessimistic Lock 사용 시 근거를 ADR에 명시한다.
> - SHOULD: Optimistic Lock을 기본으로 선택한다.

---

## 4. 출력 계층: 3분할 Port

### 4.1 Load / Save / Query 분리

| 포트 | 역할 | Side | 반환 타입 |
|------|------|------|-----------|
| `Load{Subject}Port` | 도메인 객체 로드 | Command | Domain Entity. `Optional` 강제 |
| `Save{Subject}Port` | Aggregate 저장 + 이벤트 수거 | Command | void / Entity |
| `{Subject}QueryPort` | DTO 직접 반환. Aggregate 비경유 | Query | DTO |

### 4.2 Command Side 흐름

```java
// ❌ BAD — Command에서 직접 VO 사용
var user = loadPort.findById(command.userId());  // command 필드가 VO

// ✅ GOOD — Application Service에서 원시 타입 → VO 변환
var userId = new UserId(UUID.fromString(command.userId()));
var user = loadPort.findById(userId).orElseThrow();
user.suspend(clock.instant());
savePort.save(user);  // Adapter 내부에서 pullDomainEvents() → Outbox
```

### 4.3 Query Side 흐름

```java
// Query Side — Domain Entity를 거치지 않음
public class FindUserByIdService implements FindUserByIdUseCase {
    private final UserQueryPort queryPort;

    @Override
    public UserSummary execute(FindUserByIdQuery query) {
        return queryPort.findSummaryById(query.userId())
            .orElseThrow(() -> new UserNotFoundException(query.userId()));
    }
}
```

Query Side는 화면/API에 최적화된 **Read Model(DTO)**을 직접 반환. Domain Entity에 구속되지 않으며, 조인/집계/프로젝션을 자유롭게 수행.

### 4.4 Output Port 설계 원칙 (CQRS 관점)

> Port의 위치, 네이밍, Optional 반환 등 공통 규칙은 **Part 1 §2** (AD-3~AD-7) 참조.

> **규칙:**
> - MUST: Command Port와 Query Port를 분리한다. 하나의 인터페이스가 두 역할을 겸하는 것을 금지.
> - MUST: Command Side는 `Load{Subject}Port` + `Save{Subject}Port`로 분리한다. Domain Entity를 반환.
> - MUST: Query Side는 `{Subject}QueryPort`로 정의한다. DTO를 직접 반환. Aggregate를 경유하지 않는다.
> - MUST: SavePort 구현체가 `pullDomainEvents()`로 이벤트를 수거하여 Outbox에 저장한다.


---

## 5. Query UseCase 경유 원칙

> **규칙:**
> - MUST: 모든 조회는 UseCase(Input Port)를 경유한다.
> - MUST: Query UseCase가 단순 위임(`return queryPort.findAll()`)만 수행하더라도 Input Port 정의를 생략하지 않는다.
> - MUST NOT: Controller에서 QueryPort(Output Port)를 직접 호출한다 (Bypass 금지).

```java
// ❌ BAD — Bypass
@RestController
public class UserController {
    private final UserQueryPort queryPort;  // Output Port 직접
    @GetMapping("/users") public List<UserSummary> list() { return queryPort.findAll(); }
}

// ✅ GOOD — UseCase 경유
@RestController
public class UserController {
    private final ListUsersUseCase useCase;  // Input Port
    @GetMapping("/users") public List<UserSummary> list() {
        return useCase.execute(new ListUsersQuery());
    }
}
```

Query UseCase가 단순 위임(`return queryPort.findAll()`)만 수행하더라도 Input Port 정의를 생략하지 않는다.

---

## 6. 트랜잭션 경계

### 6.1 1 TX = 1 Aggregate

하나의 UseCase에서 복수 Aggregate 변경을 금지한다. 여러 Aggregate 변경이 필요하면 이벤트 기반 분리:

```
[1st TX] Aggregate A 변경 → Event 발행
[2nd TX] Event 핸들러 → Aggregate B 변경 (별도 TX)
```

> **수신 모듈**: Event 핸들러는 `adapter-input-event` 모듈에 위치한다. 같은 BC 내 Aggregate 간에도 동일 패턴. Event → Command(원시 타입) → UseCase 호출. 상세는 Part 4 §8.4 참조.

### 6.2 TX 적용

> TX 프록시 방식(Configuration에서 적용, @Transactional 금지)은 **Part 3 §7** 참조. CQRS에서의 구분:

- Command UseCase: R/W TX
- Query UseCase: R/O TX

### 6.3 동시성 제어

> Optimistic Lock의 BAD/GOOD 코드(jOOQ), reconstitute() 패턴은 **Part 1 AD-7** 및 **Part 2 §6** 참조.

CQRS Command Side에서의 원칙:
- **기본 권장은 Optimistic Lock.** version 필드 기반.
- 모든 SavePort UPDATE 시 `WHERE version = ?` 필수. 영향 행 0 → 도메인 예외.
- Pessimistic Lock은 데드락 위험이 있으므로 근거를 ADR에 명시.

---
## 7. 이벤트 흐름

> **2단계 분리 원칙**: Domain Event(Aggregate 내부 수집)는 항상 발행. Integration Event(외부 브로커 전파)는 명확한 컨슈머 확정 시에만 발행. 상세 판단 규칙은 **Part 2 §7.3** 참조.

Command 처리 후 발생하는 도메인 이벤트의 전파 경로를 정의한다.

```
Request → Command → UseCase → Domain Entity
                       ↓              ↓
                   SavePort      Domain Event (내부 목록에 등록)
                       ↓
                  Adapter 내부:
                    ├─ Entity → DB 저장
                    └─ pullDomainEvents() → Outbox 저장
                       (같은 TX)
                  COMMIT
                       ↓ (별도 프로세스)
                  Outbox Poller / CDC
                       ↓
                  EventPublisher Adapter
                  ┌──────────┼──────────┐
             In-Process   Webhook     Message Queue
             (동기)       (HTTP)       (비동기)
```

### 핵심 규칙

> **규칙:**
> - MUST: EventPublisher는 Output Port(인터페이스)로 코어에 정의한다.
> - MUST: Domain Entity는 이벤트를 생성만 하고, 이벤트 수거 및 Outbox 저장은 SavePort 구현체(Adapter)가 수행한다.
> - MUST: 상태 변경(Entity)과 이벤트 저장(Outbox)은 동일 트랜잭션으로 원자성을 보장한다.
> - MUST: 이벤트 컨슈머는 at-least-once 수신을 전제하고 중복 수신을 방어한다.
> - MUST NOT: Application Service에서 EventPublisher를 직접 호출한다. Outbox Poller/릴레이가 외부 전파 시 사용한다.

1. **EventPublisher**는 Output Port(인터페이스)로 코어에 정의한다. 단, **Application Service에서 직접 호출하지 않는다.** Outbox Poller/릴레이가 외부 전파 시 사용한다.
2. 구현체(Adapter)는 인프라 계층에서 전파 방식(In-Process, HTTP Webhook, MQ 등)을 결정한다.
3. Domain Entity는 이벤트를 **생성만** 하고, 이벤트 수거 및 Outbox 저장은 **SavePort 구현체(Adapter)**가 수행한다. Application Service는 `savePort.save(aggregate)`만 호출한다.
4. **상태 변경과 이벤트 저장의 원자성**: 상태 변경(Entity)과 이벤트 저장(Outbox)은 SavePort 구현체(Adapter) 내부에서 동일 트랜잭션으로 원자성이 보장되어야 한다.
5. **이벤트 컨슈머는 at-least-once 수신을 전제한다.** 네트워크 장애, Poller 재시작 등으로 동일 이벤트가 2회 이상 전달될 수 있다. 모든 이벤트 컨슈머는 중복 수신을 방어해야 하며, 방어 전략(Event ID 기반 중복 체크, 멱등한 핸들러 설계 등)은 컨슈머 측에서 책임진다.

### 원자성 보장 전략

| 전략 | 동작 방식 | 적합한 상황 |
|------|-----------|-------------|
| **Transactional Outbox** | 이벤트를 동일 DB의 Outbox 테이블에 저장 → 별도 Polling/CDC로 전파 | Webhook, 외부 MQ 등 외부 시스템 전파 시 (권장) |
| **동일 트랜잭션 내 동기 발행** | DB 저장과 이벤트 핸들러를 같은 트랜잭션으로 묶음 | In-Process 이벤트, 동일 DB 내 후처리 |
| **Saga / 보상 트랜잭션** | 실패 시 보상 로직으로 롤백 | 분산 시스템 간 장기 트랜잭션 |

```
[Transactional Outbox 흐름 — §4 트랜잭션 경계 내에서]

UseCase ──── (TX 경계, Configuration Proxy)
    └─ SavePort.save(aggregate)
         ↓
       Adapter 내부:
         ├─ Entity → DB 저장
         └─ aggregate.pullDomainEvents() → Outbox 저장
COMMIT
    ↓ (별도 프로세스, 별도 TX)
Outbox Poller / CDC
    ↓
EventPublisher Adapter → Webhook / MQ 전파
```

> **구현 세부 사항**(Outbox 테이블 스키마, Polling 주기, CDC 설정, 재시도 정책, DLQ 등)은 프로젝트별 ADR로 분리한다. 본 문서는 원자성 보장과 at-least-once 전제라는 **원칙**을 정의한다.

> **Spring Modulith 환경**: 수동 Outbox + Poller 대신 Event Publication Registry를 사용하는 경우, `pullDomainEvents()` → `ApplicationEventPublisher.publishEvent()`로 발행하고 Modulith가 `event_publication` 테이블에 같은 TX로 자동 저장한다. 원칙(원자성, at-least-once)은 동일하며, 구현 메커니즘만 변경된다. 상세 매핑은 **Part 4 §5**를 참조한다.

### Domain Event 페이로드 설계 원칙

Domain Event는 발행 시점부터 외부 시스템(Consumer)과의 **계약(Contract)**이 된다. 페이로드 설계와 진화 규칙을 다음과 같이 정의한다.

#### 페이로드 유형 선택

| 유형 | 구성 | 장점 | 단점 | 적합한 상황 |
|------|------|------|------|-------------|
| **Thin Event** | 이벤트 메타데이터 + 이벤트 고유 필드(최소) | 페이로드 작음, 순서 역전 안전 | 컨슈머가 최신 상태를 별도 조회해야 함 | 컨슈머가 동일 시스템 내 QueryPort에 접근 가능할 때 (기본 권장) |
| **Fat Event** | 이벤트 메타데이터 + 변경 시점의 상태 전체 | 컨슈머 자급자족 가능, API 호출 불필요 | 페이로드 크기 증가, 이벤트 순서 역전 시 과거 데이터 덮어쓰기 위험 | 외부 시스템 전파, 컨슈머가 QueryPort에 접근 불가할 때 |

**기본 권장은 Thin Event이다.** Fat Event가 필요한 경우 프로젝트별 ADR에서 근거를 명시한다.

#### 이벤트 필수 메타데이터

모든 Domain Event는 다음 5개 필드를 반드시 포함한다.

| 필드 | 설명 | 예시 |
|------|------|------|
| `eventId` | 이벤트 고유 식별자 (UUID) — 멱등성 키 | `550e8400-e29b-41d4-a716-446655440000` |
| `eventType` | 이벤트 타입 — 역직렬화 판별자 | `UserRegisteredEvent` |
| `aggregateId` | 대상 Aggregate 식별자 — 파티셔닝 키 | `550e8400-e29b-41d4-a716-446655440000` |
| `occurredAt` | 이벤트 발생 시각 (ISO 8601, UTC). Application Service가 `Clock`에서 얻은 `Instant`를 전달한다. Domain이 `Instant.now()`를 직접 호출하지 않는다. | `2026-04-07T09:30:00Z` |
| `aggregateVersion` | Aggregate 버전 — 순서 검증 | `0` |

> 각 이벤트 구현체의 고유 필드(예: `userName`)가 곧 페이로드이다. 별도의 `payload` 추상 메서드를 DomainEvent 인터페이스에 정의하지 않는다. DomainEvent 인터페이스를 구현하는 이벤트는 **Aggregate별 `sealed interface`로 그룹화**한다(Java 17+). 이벤트 핸들러에서 switch 패턴 매칭의 exhaustiveness check로 핸들링 누락을 컴파일 타임에 방지한다.

#### CloudEvents 매핑

CloudEvents v1.0 스펙을 채택하는 경우, Outbound Adapter(Outbox Poller → MQ/Webhook 전파 시점)에서 CE envelope으로 래핑한다. Domain Event 인터페이스는 변경하지 않는다.

| DomainEvent 필드 | CloudEvents 속성 | 비고 |
|------------------|-----------------|------|
| `eventId` | `id` (필수) | |
| `eventType` | `type` (필수) | |
| `aggregateId` | `subject` (선택→필수) | |
| `occurredAt` | `time` (선택→필수) | |
| `aggregateVersion` | `ext-aggregateversion` (확장) | CE에 없는 필드 |
| — | `source` (필수) | Adapter가 서비스 식별자 부착 |
| — | `specversion` (필수) | Adapter가 `"1.0"` 부착 |
| traceId (Outbox 메타/OTel 자동) | `ext-traceid` (확장) | Domain Event 인터페이스에 미포함. OpenTelemetry 자동 전파. |

#### 이벤트 진화 원칙

Domain Event는 Command/Query와 동일한 하위 호환성 규칙을 따른다.

| 허용 | 금지 |
|------|------|
| 이벤트 고유 필드 **추가** (Optional, 기본값 포함) | 기존 필드 **제거** |
| 새로운 Event 타입 신설 | 기존 필드의 **타입 변경** |
| — | 기존 필드의 **의미(Semantics) 변경** |
| — | `eventType` 이름 변경 (새 타입을 신설할 것) |

> **규칙:**
> - MUST: Domain Event는 하위 호환성을 유지한다.
> - MUST: 하위 호환 불가능한 변경이 필요하면 새 Event 타입을 신설하고 컨슈머 마이그레이션 기간을 확보한다.
> - MUST NOT: 기존 이벤트의 필드를 제거, 타입 변경, 의미 변경한다.
> - MUST NOT: 기존 `eventType` 이름을 변경한다.

### 이벤트 네이밍

| 계층 | 객체 | 명명 규칙 | 예시 |
|------|------|-----------|------|
| Core (Domain) | Domain Event | `{AggregateRoot} + {PastTenseVerb} + Event` | `UserRegisteredEvent` |
| Core (Out) | Publisher Port | `{Subject} + EventPublisher` | `UserEventPublisher` |
| Adapter (Out) | Publisher 구현체 | `{Mechanism} + {Subject} + EventPublisher` | `WebhookUserEventPublisher` |

> EventPublisher Port는 Outbox Poller/릴레이가 외부 전파 시 사용한다. Application Service에서 직접 호출하지 않는다. 외부 HTTP Webhook 전파 시 Spring Boot 4의 HTTP Service Client(`@HttpExchange` 인터페이스)를 Adapter 구현에 활용할 수 있다.

---


## 8. 전체 흐름 다이어그램

| 구분 | 명령 흐름 (Command Side) | 조회 흐름 (Query Side) |
|------|--------------------------|------------------------|
| 진입점 | `POST`, `PUT`, `PATCH`, `DELETE` | `GET` |
| Input | `Command` (self-validated, 원시 타입 필드, 멱등성·동시성 고려) | `Query` (self-validated, 원시 타입 필드) |
| Input Port | UseCase 인터페이스 (Command) | UseCase 인터페이스 (Query) |
| 트랜잭션 | Configuration Proxy에서 R/W TX | Configuration Proxy에서 R/O TX |
| Application | UseCase Service (순수 Java, VO 변환 + 오케스트레이션) | UseCase Service (순수 Java) |
| Domain | Entity + Value Object (Rich Domain Model, `record` VO, Primitive Obsession 금지) | — (Aggregate 비경유) |
| Output Port | `LoadPort` + `SavePort` | `QueryPort` |
| Event | Adapter가 SavePort.save() 내부에서 Outbox 저장 (원자성 보장, at-least-once) | — |
| 추적 | traceId 전파 (OpenTelemetry 자동) + userId/tenantId 메시지 헤더 (Adapter) | traceId 전파 (OpenTelemetry 자동) |
| Aggregate 제약 | 1 TX = 1 Aggregate | — |
| 모델 구속 | Aggregate 불변식에 의해 결정 | 화면/API 요구사항에 의해 결정 |

### 전체 흐름 다이어그램

```
[Command Side]                                [Query Side]

HTTP Request (traceparent)                    HTTP Request (traceparent)
    ↓                                             ↓
Adapter(In): Controller ── (NO TX) ──         Adapter(In): Controller ── (NO TX) ──
    ↓                                             ↓
    ↓  Request → Command 변환                      ↓  Request → Query 변환
    ↓  (원시 타입 → 원시 타입)                       ↓  (원시 타입 → 원시 타입)
    ↓  (Self-Validation)                           ↓  (Self-Validation)
    ↓                                             ↓
Core(In): RegisterUserUseCase (인터페이스)     Core(In): FindUserByIdUseCase (인터페이스)
    ↓                                             ↓
[Configuration TX Proxy] ── (TX START) ──    [Configuration TX Proxy] ── (R/O TX) ──
    ↓                                             ↓
Core: RegisterUserService (순수 Java)         Core: FindUserByIdService (순수 Java)
    ↓  Command → Domain VO 변환                    ↓
    ↓  (원시 타입 → record VO)                      ↓
    ↓                                             ↓
    ↓ (LoadPort)                                  ↓ (QueryPort)
    ↓ (Domain Entity 행위 호출)                     ↓
    ↓ (1 TX = 1 Aggregate)                        ↓
    ↓                                             ↓
Adapter(Out):                                 Adapter(Out):
SavePort 구현체 내부:                           QueryPort 구현체:
    ├─ Entity → DB 저장                          DB → Read Model(DTO) 반환
    └─ pullDomainEvents()
       → Outbox 저장
       (userId/tenantId 메시지 헤더)
    ↓
   [DB 저장 + Outbox 저장]                     ── (TX END) ──
    └───── TX COMMIT ─────┘
                  ↓
          (별도 프로세스)
       Outbox Poller / CDC
                  ↓
       EventPublisher Adapter
          (OTel traceId 자동 전파)
                  ↓                            Consumer는
          [Webhook / MQ 전파]            ←── at-least-once 전제,
                                              중복 수신 방어 책임
```

---

## 9. Outbox 패턴 비교

| 패턴 | 메커니즘 | 장점 | 단점 | 대표 사례 |
|------|---------|------|------|----------|
| **Polling** | SELECT ... FOR UPDATE SKIP LOCKED | 단순 | 지연, DB 부하 | 자체 구현 |
| **CDC (Change Data Capture)** | Debezium + Kafka Connect | 실시간, DB 부하 없음 | 인프라 복잡 | Debezium |
| **Spring Modulith** | event_publication 테이블 자동 | 설정 최소, 자동 재발행 | 단일 JVM | Spring Modulith 2.0 |
| **Transactional Listen** | @TransactionalEventListener | Spring 내장 | 재시작 시 유실 가능 | Spring Framework |

---

## 10. 업계 프레임워크 비교

| 기능 | Axon Framework | Eventuate | Spring Modulith | Marten (.NET) | 본 프로젝트 |
|------|---------------|-----------|-----------------|---------------|-----------|
| CQRS Level | 1-3 | 1-3 | 1-2 | 1-3 | 1 (기본) |
| Event Sourcing | ✅ 내장 | ✅ 내장 | ❌ | ✅ 내장 | ❌ (범위 외) |
| Outbox | ✅ 내장 | ✅ 내장 | ✅ Event Publication | ❌ | ✅ Modulith |
| Saga/Process Manager | ✅ 내장 | ✅ 내장 | ❌ | ❌ | ❌ |
| DomainEvent 인터페이스 | 강제 (Axon API) | 강제 | 미강제 (POJO) | 미강제 | 자체 정의 |
| aggregateId 타입 | String | String | 없음 | Guid (UUID) | UUID |
| 프레임워크 침투 | 높음 (@Aggregate 등) | 중간 | 낮음 | 낮음 | 없음 (순수 Java) |

---

## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 1 — 아키텍처 표준** | 규칙 35조, ID 타입 전략, 네이밍 |
| **Part 2 — DDD** | Domain Event 상세, Aggregate 규칙, 안티패턴 |
| **Part 3 — Hexagonal** | 모듈 구조, 계층 통제, 매핑 전략, TX 프록시 |
| **Part 4 — Spring Modulith & 프로젝트 인프라** | Outbox(Event Publication Registry), 프로젝트 뼈대 |
| **Part 12 — Security & Authorization** | DomainEvent 헤더 전파, 토큰 교집합, 외부 RS 갱신 |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v1.0~v7.8** | **2026-04-07~10** | **(구) CQRS+헥사고날+DDD 혼합 문서. 상세 이력은 구 Part 3 참조.** |
| **v8.0** | **2026-04-11** | **순수 CQRS 문서로 재구성. [1] DDD 전술(구 §5)을 Part 1로 이관. [2] 헥사고날 구조 규칙을 Part 2로 이관. [3] §2 업계 리더 비교(Young/Dahan/Vernon) 신설. [4] §11 Outbox 패턴 비교(Polling/CDC/Modulith) 신설. [5] §12 업계 프레임워크 비교(Axon/Eventuate/Modulith/Marten) 신설.** |
| **v8.1** | **2026-04-11** | **Gemini 세컨드 오피니언 반영. §7에 2단계 분리 원칙 참조 추가.** |
| **v9.0** | **2026-04-11** | **CQRS 전용 재편. [1] CQRS 아닌 내용 제거: §6.3 jOOQ 코드→Part 1 참조, §4.4 축약, 네이밍→Part 1 참조. [2] 목차/번호 갱신: §8/§9(추적성/검증) 삭제, §10→§8, §11→§9, §12→§10. [3] Part 참조 오류 4건 수정. [4] §3 하위 섹션 번호화.** |
| **v9.1** | **2026-04-13** | **§3-§7 MUST/MUST NOT 명시적 마킹 추가 (1건→33건). 산문 속 암묵적 규칙을 규칙 블록으로 추출: Command/Query 분리(2건), 필드 타입(3건), 자가 검증(3건), 진화 원칙(4건), 멱등성(1건), 동시성(4건), 3분할 Port(4건), Query 경유(3건), 이벤트 핵심(5건), 이벤트 진화(4건).** |
