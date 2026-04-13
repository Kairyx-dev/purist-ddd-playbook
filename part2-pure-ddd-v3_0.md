# [Part 2] Domain-Driven Design — 순수 DDD 가이드

> 도메인 주도 설계 — 용어, 전략/전술 설계, 안티패턴, 판단 규칙

**Version: v3.0**

**"코드는 비즈니스를 말해야 하고, 아키텍처는 비즈니스의 경계를 물리적으로 증명해야 한다."**

> **요구 수준 키워드**: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다. 상세 정의는 Part 0 참조.

> **범위**: 본 문서는 DDD(Domain-Driven Design) 자체에만 집중한다. 공통 규칙은 Part 1, 헥사고날은 Part 3, Spring Modulith는 Part 4, CQRS는 Part 5에서 다룬다.

---

## 목차

1. [DDD란](#1-ddd란) — DDD 정의, 원전 계보, 순수주의 철학
2. [업계 리더 비교](#2-업계-리더-비교) — Evans, Vernon, Khononov의 입장 차이
3. [핵심 용어 사전](#3-핵심-용어-사전) — 전략/전술 설계 용어 35개 빠른 참조
4. [전략적 설계](#4-전략적-설계) — Domain, Subdomain, Ubiquitous Language, BC, Context Map
5. [전술적 설계](#5-전술적-설계) — Entity, VO, Aggregate, Domain Event, Domain Service
6. [Aggregate 심화](#6-aggregate-심화) — 크기 논쟁, 생명주기, 불변식
7. [Domain Event 심화](#7-domain-event-심화) — 원전 부재, 메타데이터, 설계 원칙
8. [DomainEvent 인터페이스 (정본)](#8-domainevent-인터페이스) — 5필드, sealed 그룹화
9. [안티패턴 카탈로그](#9-안티패턴-카탈로그) — 10종 BAD/GOOD
10. [판단 규칙](#10-판단-규칙) — IF/THEN 결정론적 규칙

---

## 1. DDD란

### 1.1 DDD란 무엇인가

Domain-Driven Design(도메인 주도 설계)은 Eric Evans가 2003년에 제시한 소프트웨어 설계 접근법이다. 핵심 전제:

**소프트웨어의 복잡성은 기술이 아니라 비즈니스 도메인에서 온다.** 따라서 소프트웨어의 구조는 비즈니스 도메인의 구조를 반영해야 하며, 개발팀과 도메인 전문가는 같은 언어로 소통해야 한다.

DDD는 두 층위로 나뉜다.

**전략적 설계(Strategic Design)**: 시스템을 어떤 경계로 나눌 것인가. Bounded Context, Context Map, Subdomain.

**전술적 설계(Tactical Design)**: 각 경계 내부를 어떤 빌딩 블록으로 구성할 것인가. Entity, Value Object, Aggregate, Domain Event, Domain Service.

### 1.2 원전 계보

| 연도 | 저자 | 저서 | 별칭 | 핵심 기여 |
|------|------|------|------|----------|
| 2003 | Eric Evans | "Domain-Driven Design" | Blue Book | DDD 개념 창시. 전략/전술 설계 원형 |
| 2009 | Greg Young | CQRS + Event Sourcing 발표 | — | Domain Event를 1급 시민으로 격상 |
| 2013 | Vaughn Vernon | "Implementing Domain-Driven Design" | Red Book | Java 구현 체계화. Aggregate 설계 규칙 정립 |
| 2013 | Alberto Brandolini | Event Storming 발표 | — | 전략 설계를 워크숍 기법으로 실무화 |
| 2021 | Vladik Khononov | "Learning Domain-Driven Design" | — | Evans/Vernon을 현대적으로 재해석 |

### 1.3 순수주의 DDD의 철학

**원칙 1 — 도메인 모델은 기술을 모른다.** 프레임워크, 데이터베이스, 직렬화, 로깅, 시스템 시계 — 어떤 기술적 관심사도 도메인 모델에 진입하지 않는다.

**원칙 2 — 보일러플레이트는 비용이 아니라 계약이다.** 계층 간 매핑, Port 인터페이스, 팩토리 메서드 분리 — 이 모든 것은 아키텍처 경계를 물리적으로 증명하는 계약이다.

**원칙 3 — 편의적 타협은 부채가 된다.** "단순 CRUD라서 생략", "한 번만 예외" — 이런 타협은 시간이 지나면 반드시 확산되어 아키텍처를 잠식한다.

**원칙 4 — 초기 비용은 의도된 투자이다.** 최초 3-5개 Aggregate 세팅 시 상당한 보일러플레이트가 발생한다. 구조가 확립된 이후의 기능 추가 속도는 오히려 가속된다.

---

## 2. 업계 리더 비교

### 2.1 전략적 설계에 대한 입장

| 주제 | Evans (2003) | Vernon (2013) | Khononov (2021) |
|------|-------------|---------------|-----------------|
| Bounded Context 정의 | 유비쿼터스 언어의 적용 범위 | Evans + 물리적 분리 강조 | Evans + 팀 경계와 명시적 연계 |
| Subdomain 분류 | Core / Supporting / Generic | Evans 확장 + 투자 수준 상세화 | 경쟁 우위 + 복잡도 2축 매트릭스 |
| Context Map | 7가지 관계 패턴 정의 | Evans 패턴 구현 상세화 | 생명주기 관점 추가 — BC 관계는 시간에 따라 변화 |
| Event Storming | 미언급 (2003) | 언급하되 상세 미다룸 | Brandolini 기법을 전략 설계 도구로 적극 권장 |

### 2.2 전술적 설계에 대한 입장

| 주제 | Evans (2003) | Vernon (2013) | Khononov (2021) |
|------|-------------|---------------|-----------------|
| Entity | 식별자 + 생명주기 | Evans + 기반 클래스 제안 | "Entity를 책에서 제외하고 싶었다" — Aggregate에 흡수 |
| Value Object | 불변, 값 동등성 | Evans + Java 구현 패턴 | Evans와 동일 |
| Aggregate | 일관성 경계 | **"가능한 작게"** 규칙. 3부작 논문 | Evans보다 작은 Aggregate 선호 |
| Domain Event | **원전에 없음** | DDD의 핵심 빌딩 블록으로 격상 | Evans의 부재를 지적 + Vernon 지지 |
| Domain Service | Stateless, 여러 Aggregate 조율 | Evans + Port 호출 금지(순수) | Evans와 동일 |
| Repository 위치 | Domain에 위치 | Domain에 위치 | 위치 미지정 |

### 2.3 본 프로젝트의 선택

| 주제 | 선택 | 근거 |
|------|------|------|
| Aggregate 크기 | Vernon — "가능한 작게" | 락 경합 최소화, 이벤트 기반 확장성 |
| Domain Event | Vernon — 1급 시민 | 이벤트 기반 BC 간 통신의 기반 |
| Repository 위치 | **Domain이 아닌 Application** | 헥사고날 Output Port로 대체 (Part 2) |
| VO 구현 | **Java `record` 강제** | 언어 수준 불변성/동등성 보장 |
| Entity 독립성 | Khononov 동조 — Aggregate Root에 집중 | 외부에서 내부 Entity 직접 접근 금지 |

---

## 3. 핵심 용어 사전

> 전체 용어 빠른 참조. 상세 정의는 §4, §5에서 다룬다.

| 용어 | 한 줄 정의 | 분류 |
|------|-----------|------|
| **Domain** | 소프트웨어가 해결하려는 비즈니스 문제 영역 전체 | 전략 |
| **Subdomain** | 도메인을 비즈니스 가치 기준으로 나눈 하위 영역 (Core / Supporting / Generic) | 전략 |
| **Ubiquitous Language** | 개발팀과 도메인 전문가가 공유하는 단일 언어 | 전략 |
| **Bounded Context** | 유비쿼터스 언어가 일관되게 적용되는 명시적 경계 | 전략 |
| **Context Map** | BC 간 관계를 시각화한 전체 지도 | 전략 |
| **ACL** | 외부 모델을 내부 모델로 번역하는 격리층 | 전략 |
| **Entity** | 고유 식별자를 가지며 상태가 변하는 도메인 객체 | 전술 |
| **Value Object (VO)** | 식별자 없이 값 자체가 의미인 불변 객체. Java `record` 강제 | 전술 |
| **Aggregate** | 데이터 일관성의 최소 단위이자 트랜잭션의 경계. 1 TX = 1 Aggregate | 전술 |
| **Aggregate Root** | 외부에서 Aggregate에 접근하는 유일한 진입점 Entity | 전술 |
| **Domain Event** | 비즈니스적으로 의미 있는 사건. `sealed interface` + `record` | 전술 |
| **Domain Service** | 단일 Aggregate로 표현할 수 없는 비즈니스 로직. Stateless | 전술 |
| **Domain Exception** | 비즈니스 규칙 위반. `sealed class`. HTTP/기술 의존 금지 | 전술 |
| **Application Service** | 오케스트레이터. 4가지 역할만(변환, 조회, 위임, 저장) | 응용 |
| **create()** | Aggregate 신규 생성 팩토리. 불변식 검증 + 이벤트 발행 | 생명주기 |
| **reconstitute()** | Aggregate DB 복원 팩토리. 이벤트 미발행 | 생명주기 |
| **pullDomainEvents()** | Aggregate 내부 이벤트 수거. SavePort Adapter가 호출 | 생명주기 |
| **Optimistic Lock** | version 필드로 동시성 충돌 감지 | 동시성 |

---

## 4. 전략적 설계

### 4.1 도메인 (Domain)

소프트웨어가 해결하려는 비즈니스 문제 영역 전체.

### 4.2 서브도메인 (Subdomain)

| 유형 | 설명 | 투자 수준 | 예시 |
|------|------|-----------|------|
| **Core** | 비즈니스 차별화의 핵심. 경쟁 우위의 원천. | 최고 (DDD 전면 적용) | 인증/인가(IdP), 과금 엔진 |
| **Supporting** | Core를 지원하지만 차별화 요소는 아님. | 중간 (DDD 선택 적용) | 알림 발송, 감사 로그 |
| **Generic** | 범용 기능. 구매/오픈소스 활용이 합리적. | 최소 (외부 솔루션 우선) | 이메일 전송, 파일 저장 |

Core Subdomain에만 DDD 전술적 설계를 전면 적용한다. Generic Subdomain에 DDD를 적용하는 것은 과잉 엔지니어링이다.

### 4.3 유비쿼터스 언어 (Ubiquitous Language)

개발팀과 도메인 전문가가 공유하는 **단일 언어**.

| 규칙 | 설명 |
|------|------|
| 코드가 곧 용어 | 클래스명, 메서드명이 유비쿼터스 언어를 그대로 반영 |
| 번역 금지 | "사용자 정지" → `User.suspend()`. "disable", "deactivate" 금지 |
| 컨텍스트별 독립 | 같은 단어가 다른 컨텍스트에서 다른 의미 가능 |
| 용어집 유지 | 프로젝트 초기에 작성하고 지속 갱신 |

### 4.4 바운디드 컨텍스트 (Bounded Context)

유비쿼터스 언어가 일관되게 적용되는 **명시적 경계**.

- 다른 Context의 Domain 객체를 직접 import하지 않음
- 데이터 전달은 Published Language 또는 도메인 이벤트로만 수행
- 외부 Context로부터 수신한 데이터는 반드시 ACL을 통해 번역

경계를 너무 작게 자르지 마라. BC 간 통신은 비용이다. 의심스러우면 합치고, 복잡성이 증가하면 분리한다.

### 4.5 컨텍스트 맵 (Context Map)

| 패턴 | 설명 | 적용 상황 |
|------|------|-----------|
| Partnership | 두 팀이 대등하게 협력 | 긴밀한 협업 팀 |
| Shared Kernel | 공유하는 작은 모델 | 최소한의 공유 불가피 시 |
| Customer-Supplier | 상류가 하류 요구를 반영 | API 제공자-소비자 |
| Conformist | 하류가 상류 모델을 그대로 수용 | 변경 불가능한 외부 시스템 |
| ACL | 외부 모델을 내부 모델로 번역 | 레거시 통합, 외부 API |
| Open Host Service | 명확한 프로토콜로 서비스 공개 | 여러 하류에 서비스 제공 |
| Published Language | 공유 스키마로 소통 | BC 간 데이터 교환 |
| Separate Ways | 통합하지 않음 | 통합 비용 > 중복 비용 |

Big Ball of Mud 관계는 절대 허용하지 않는다.

### 4.6 전략적 설계 프로세스

```
[1] 도메인 이해         → 비즈니스 문제 파악
[2] 유비쿼터스 언어 정의 → 용어집 작성
[3] 서브도메인 식별      → Core / Supporting / Generic 분류
[4] 바운디드 컨텍스트    → 경계 설정
[5] 컨텍스트 맵         → BC 간 관계 문서화
```

---

## 5. 전술적 설계

### 5.1 Entity

고유 식별자(Identity)를 가지며, 생명주기 동안 상태가 변할 수 있는 도메인 객체.

| 특성 | 설명 | 요구 수준 |
|------|------|----------|
| 식별자 | UUID 등 사전 생성. DB Auto Increment 비의존 | MUST |
| 동일성 | Identity 기반 | MUST |
| 가변성 | 행위 메서드를 통해서만 상태 변경. Setter MUST NOT | MUST |
| 행위 | Rich Domain Model — 비즈니스 로직 내부 캡슐화 | MUST |

> **규칙:**
> - MUST: 식별자는 애플리케이션에서 사전 생성한다 (UUIDv7/ULID). DB Auto Increment에 의존하지 않는다.
> - MUST: 상태 변경은 행위 메서드를 통해서만 수행한다 (Rich Domain Model).
> - MUST NOT: public Setter를 노출한다.

### 5.2 Value Object

식별자 없이 **값 자체가 의미**인 불변 객체. **Java `record` 강제. 예외 없음.**

```java
public record Email(String value) {
    public Email {
        if (value == null || !value.contains("@")) {
            throw new IllegalArgumentException("Invalid email: " + value);
        }
    }
}
```

> **규칙:**
> - MUST: Value Object는 Java `record`로 구현한다. 예외 없음.
> - MUST: Compact Constructor에서 자기 검증(Self-Validation)을 수행한다.
> - MUST: 컬렉션 필드는 Compact Constructor에서 `List.copyOf()` / `Set.copyOf()`로 방어적 복사한다.
> - MUST: 도메인 의미를 가지는 모든 원시 값을 VO로 포장한다 (Primitive Obsession 금지).
> - MUST NOT: VO에 Setter나 상태 변경 메서드를 둔다.

### 5.3 Aggregate

데이터 일관성의 최소 단위이자 트랜잭션의 경계.

| 규칙 | 설명 |
|------|------|
| 1 TX = 1 Aggregate | 예외 없음. 여러 Aggregate 변경 시 이벤트 기반 분리 |
| ID 참조 강제 | 다른 Aggregate를 참조할 때 ID만 사용. 객체 참조 금지 |
| 크기 최소화 | 락 경합 최소화 |
| 불변식 보호 | Root가 내부 Entity/VO의 일관성 책임 |
| 식별자 사전 생성 | UUIDv7/ULID (§8.3). DB Auto Increment 비의존 |

> **규칙:**
> - MUST: 1 트랜잭션 = 1 Aggregate. 예외 없음.
> - MUST: 다른 Aggregate를 참조할 때 ID(VO)만 사용한다.
> - MUST: Aggregate Root만 public 행위 메서드를 노출한다. 내부 Entity는 Root를 통해서만 변경한다.
> - MUST: Aggregate Root 클래스에 `final` 키워드를 붙인다.
> - MUST NOT: 다른 Aggregate 객체를 직접 참조(필드로 보유)한다.
> - MUST NOT: 하나의 UseCase에서 2개 이상의 Aggregate를 동일 트랜잭션으로 변경한다.

### 5.4 Domain Event

도메인에서 발생한 비즈니스적으로 의미 있는 사건. 불변 `record`.

| 특성 | 설명 |
|------|------|
| 과거형 네이밍 | `{AggregateRoot}{PastTenseVerb}Event` |
| 필수 5필드 | `eventId`, `eventType`, `aggregateId`, `occurredAt`, `aggregateVersion` |
| sealed 그룹화 | Aggregate별 `sealed interface`로 컴파일 타임 누락 방지 |
| 생성 주체 | Aggregate Root의 행위 메서드 내부 |

> **규칙:**
> - MUST: Domain Event는 `record`로 구현한다 (불변).
> - MUST: 과거형으로 네이밍한다 (`UserRegisteredEvent`, `UserSuspendedEvent`).
> - MUST: 필수 5필드(`eventId`, `eventType`, `aggregateId`, `occurredAt`, `aggregateVersion`)를 포함한다.
> - MUST: Aggregate별 `sealed interface`로 그룹화한다.
> - MUST: Aggregate Root의 행위 메서드 내부에서만 생성한다.
> - MUST NOT: Application Service나 Adapter에서 Domain Event를 직접 생성한다.

```java
public sealed interface UserEvent extends DomainEvent
    permits UserRegisteredEvent, UserSuspendedEvent, UserDeletedEvent {}

public record UserRegisteredEvent(
    UUID eventId, String eventType, UUID aggregateId,
    Instant occurredAt, long aggregateVersion,
    String userName
) implements UserEvent {}
```

### 5.5 Domain Service

단일 Aggregate로 표현할 수 없는 비즈니스 로직. Stateless.

| 규칙 | 설명 |
|------|------|
| Port/Repository 호출 금지 | 필요한 데이터는 Application Service가 파라미터로 전달 |
| 기술 의존 금지 | 순수 Java. 프레임워크, 로깅, 시스템 시계 사용 금지 |
| 네이밍 | `{Subject}DomainService` |

> **규칙:**
> - MUST: Stateless로 구현한다. 필드에 상태를 보유하지 않는다.
> - MUST: 필요한 데이터는 Application Service가 파라미터로 전달한다.
> - MUST: 순수 Java로 구현한다. `{Subject}DomainService`로 네이밍한다.
> - MUST NOT: Port, Repository를 주입받거나 호출한다.
> - MUST NOT: 읽기 전용 Query Port도 예외 없이 주입 금지한다.
> - MUST NOT: 프레임워크 어노테이션, 로깅, 시스템 시계(`Instant.now()`, `Clock`)를 사용한다.

> **D-11 제약의 트레이드오프**: Evans(2003)와 Vernon(2013) 원전에서는 Domain Service가 Repository를 호출하는 것이 정상이다. 본 프로젝트의 D-11 금지 규칙은 헥사고날 순수주의의 선택이며, Domain 모듈이 Application 모듈에 의존하는 순환을 원천 차단한다.
>
> 대가로 Application Service가 "이메일 중복 검증"처럼 DB 조회가 필요한 비즈니스 규칙을 위해 데이터를 미리 로드해야 한다. 이것이 Application 비대화(Service Orchestration Overload)로 느껴질 수 있으나, Application의 역할은 "데이터를 로드하여 Domain에 전달하는 것"이므로 4가지 허용 역할(§5.6) 범위 내이다.
>
> **읽기 전용 Query Port 주입 예외를 허용하지 않는 이유**: "읽기 전용이면 괜찮다"는 예외는 시간이 지나면 "이 경우도 읽기니까..."로 확산된다. 예외 없는 규칙이 장기적으로 아키텍처를 보호한다.

### 5.6 Application Service

오케스트레이터. 비즈니스 판단 금지. **4가지 역할만:**

1. 입력 변환 — Command 원시 타입 → Domain VO
2. 조회 — Output Port로 Aggregate 로드
3. 위임 — 도메인 객체의 행위 메서드 호출
4. 저장 — SavePort.save(aggregate)

> **규칙:**
> - MUST: 위 4가지 역할만 수행한다. 예외 없음.
> - MUST NOT: 비즈니스 정책 판단(if/else 비즈니스 분기)을 Application Service에 둔다.
> - MUST NOT: EventPublisher를 직접 호출한다. 이벤트 수거·발행은 Adapter 책임.
> - MUST NOT: 기술 키워드(HttpServletRequest, @Transactional 등)를 사용한다.

---

## 6. Aggregate 심화

### 6.1 생명주기 — create / reconstitute

모든 Aggregate Root는 두 팩토리 메서드를 분리한다. **public 생성자 금지.**

| 메서드 | 용도 | 이벤트 발행 | 호출자 |
|--------|------|:---:|--------|
| `create()` | 신규 생성 | O | Application Service |
| `reconstitute()` | DB 복원 | **X** | Adapter의 PersistenceMapper |

> **규칙:**
> - MUST: Aggregate Root의 생성자는 `private`으로 선언한다.
> - MUST: 신규 생성은 `create()` 정적 팩토리 메서드만 사용한다. 이벤트를 발행한다.
> - MUST: DB 복원은 `reconstitute()` 정적 팩토리 메서드만 사용한다. 이벤트를 발행하지 않는다.
> - MUST NOT: `new` 키워드로 외부에서 Aggregate Root를 직접 생성한다.
> - MUST NOT: `reconstitute()`에서 이벤트를 발행한다.

```java
// 간략 예시 — 전체 동작 코드는 Part 7 §1.9 정본 참조
public final class User {
    private User(...) { /* private */ }

    public static User create(UserName name, Email email, Instant now) {
        var user = new User(UserId.generate(), name, UserStatus.ACTIVE, email, 0L);
        user.registerEvent(new UserRegisteredEvent(...));
        return user;
    }

    public static User reconstitute(UserId id, UserName name,
                                       UserStatus status, Email email,
                                       long version) {
        return new User(id, name, status, email, version);
    }
}
```

### 6.2 이벤트 수거 패턴

Aggregate Root는 내부에 이벤트 목록을 유지하고, 행위 메서드 실행 시 이벤트를 등록한다.

```java
private final List<DomainEvent> domainEvents = new ArrayList<>();

private void registerEvent(DomainEvent event) { domainEvents.add(event); }

public List<DomainEvent> pullDomainEvents() {
    var events = List.copyOf(domainEvents);
    domainEvents.clear();
    return events;
}
```

> **규칙:**
> - MUST: Application Service는 `savePort.save(aggregate)`만 호출한다. 이벤트 수거·발행은 Adapter(SavePort 구현체)가 수행한다.
> - MUST: `pullDomainEvents()`는 호출 시 내부 목록을 비운다 (한 번만 수거).
> - MUST NOT: Application Service에서 `pullDomainEvents()`를 직접 호출한다.
> - MUST NOT: Application Service에서 EventPublisher를 직접 호출한다.

### 6.3 Null-Safety

> **규칙:**
> - MUST: Entity/Domain Service의 행위 메서드 파라미터는 `Objects.requireNonNull`로 null을 거부한다.
> - MUST: JSpecify 없이 순수 Java로 Null-Safety를 보장한다.

---

## 7. Domain Event 심화

### 7.1 원전 비교

| 저자 | Domain Event 입장 |
|------|------------------|
| Evans (2003) | **원전에 없음.** 후속 강연에서 추가 인정 |
| Vernon (2013) | DDD의 **핵심 빌딩 블록**으로 격상 |
| Young (2009) | Event Sourcing의 기반. 모든 상태 변경을 이벤트로 표현 |
| Khononov (2021) | Vernon 지지. "시간 모델링"의 핵심 |

### 7.2 필수 메타데이터 5필드

| 필드 | 역할 | 예시 |
|------|------|------|
| `eventId` | 멱등성 키 — 컨슈머 중복 감지 | UUID |
| `eventType` | 역직렬화 판별자 | `"UserRegisteredEvent"` |
| `aggregateId` | 파티셔닝 키 — 순서 보장 | UUID |
| `occurredAt` | 발생 시각 (Application이 전달) | `2026-04-07T09:30:00Z` |
| `aggregateVersion` | Aggregate 버전 — 순서 검증 | `0` |

> **규칙:**
> - MUST: 모든 Domain Event에 5필드를 포함한다. 예외 없음.
> - MUST: `occurredAt`은 Application 계층에서 `Clock`을 통해 얻은 `Instant`를 Domain 행위 메서드의 파라미터로 전달받는다.
> - MUST NOT: Domain 내부에서 `Instant.now()`를 직접 호출하여 `occurredAt`을 채운다.

### 7.3 이벤트 발행 여부 판단

| IF | THEN |
|----|------|
| 다른 Aggregate가 이 변경에 반응해야 한다 | **발행** |
| 외부 시스템에 알려야 한다 | **발행** |
| 감사 로그가 필요하다 | **발행** |
| create() / 주요 상태 전이 / delete() | **발행** |
| 순수 내부 상태 변경, 외부 영향 없음 | **미발행** |
| 판단이 불분명하다 | **내부 Domain Event로 수집한다. 외부 브로커 발행(Integration Event)은 보류한다.** |

> **규칙:**
> - MUST: `create()`, 주요 상태 전이, `delete()`에 대해 Domain Event를 발행한다.
> - MUST: Domain Event(내부 수집)와 Integration Event(외부 전파)를 2단계로 분리한다. Domain Event는 적극 발행하되, Integration Event는 외부 컨슈머가 확정될 때 시작한다.
> - SHOULD: "이벤트가 필요 없다"는 판단은 명시적으로 내린다 (Event Amnesia 방지).

> **2단계 분리 원칙**: Domain Event(Aggregate 내부 수집)는 적극 발행한다 — 이것은 도메인의 사실 기록이며 비용이 낮다. 그러나 Integration Event(외부 브로커 전파)는 명확한 외부 컨슈머 또는 감사(Audit) 요구사항이 확정될 때 시작한다. 이벤트는 일종의 공개 API(Published Language)이자 계약(Contract)이다. 한 번 컨슘된 이벤트는 함부로 제거하기 어려우며, 브로커 부하와 스키마 버전 관리의 기술 부채로 돌아올 수 있다 (YAGNI 원칙).
>
> 아키텍처적으로, Part 4의 EventTranslator에 등록하지 않은 Domain Event는 외부로 전파되지 않으므로 이 2단계 분리가 자연스럽게 구현된다.

### 7.4 페이로드 설계

**기본은 Thin Event** (ID + 사실만). 컨슈머가 추가 정보 필요 시 원본 BC의 API를 호출.

> **규칙:**
> - MUST: 기본은 Thin Event로 설계한다. ID + 핵심 사실만 포함.
> - MUST NOT: 변경 전/후 전체 스냅샷(Fat Event)을 포함한다. Fat Event는 Event Sourcing 전용이며 본 프로젝트 범위 외.
> - MUST NOT: userId, tenantId 등 요청 컨텍스트를 이벤트 페이로드에 포함한다. 메시지 헤더로 전달한다 (Adapter 책임).
> - MAY: 비즈니스 인과관계가 중요한 이벤트(정지 사유, 거절 근거 등)에는 `reason` 등 핵심 의도 필드를 포함한다.

---



## 8. DomainEvent 인터페이스 (정본)

> **본 코드가 DomainEvent 인터페이스의 정본(canonical)이다.** 각 BC의 domain 모듈에 독립 정의. BC 간 공유하지 않음.

> **규칙:**
> - MUST: 각 BC의 domain 모듈에 DomainEvent 인터페이스를 독립 정의한다.
> - MUST NOT: DomainEvent 인터페이스를 BC 간 공유 모듈로 추출한다.

### 8.1 ID 타입 전략

> 정본: Part 1 §4.

| 영역 | 전략 | 예시 |
|------|------|------|
| Core Domain | `record` VO 래핑 | `UserId`, `Email` |
| Events & Infrastructure | UUID 직접 | `eventId`, `aggregateId` |

### 8.2 인터페이스 정의

```java
package io.github.ppzxc.boilerplate.identity.domain.event;
import java.time.Instant; import java.util.UUID;

public interface DomainEvent {
    UUID eventId();
    String eventType();
    UUID aggregateId();
    Instant occurredAt();
    long aggregateVersion();
}
```

> **규칙:**
> - MUST: DomainEvent 인터페이스는 각 BC의 domain 모듈에 독립 정의한다.
> - MUST NOT: DomainEvent 인터페이스를 BC 간 공유 모듈에 둔다.
> - MUST: Core Domain의 ID는 record VO로 래핑(`UserId`, `Email`), Events/Infrastructure의 ID는 UUID 직접 사용(`eventId`, `aggregateId`).

---

## 9. 안티패턴 카탈로그

### 9.1 Anemic Domain Model (빈혈 도메인 모델)

**증상**: Entity가 Getter/Setter만 가지고, 비즈니스 로직이 Application Service에 있음.

```java
// ❌ Anemic — Entity는 데이터 구조일 뿐
public class User {
    private UserStatus status;
    public void setStatus(UserStatus status) { this.status = status; }
}

// Application Service에 비즈니스 로직
public class SuspendUserService {
    public void execute(SuspendUserCommand cmd) {
        var user = loadPort.findById(cmd.userId());
        if (user.getStatus() != UserStatus.ACTIVE) {  // ← 비즈니스 판단이 여기에!
            throw new UserNotActiveException();
        }
        user.setStatus(UserStatus.SUSPENDED);  // ← Setter로 직접 변경
        savePort.save(user);
    }
}
```

```java
// ✅ Rich Domain Model — Entity 내부에 비즈니스 로직
public class User {
    private UserStatus status;

    public void suspend(Instant now) {
        if (this.status != UserStatus.ACTIVE) {
            throw new UserNotActiveException(this.id);
        }
        this.status = UserStatus.SUSPENDED;
        registerEvent(new UserSuspendedEvent(...));
    }
}

// Application Service는 위임만
public class SuspendUserService {
    public void execute(SuspendUserCommand cmd) {
        var user = loadPort.findById(new UserId(cmd.userId()));
        user.suspend(clock.instant());  // ← 도메인에 위임
        savePort.save(user);
    }
}
```

### 9.2 God Aggregate (신 애그리거트)

**증상**: Aggregate가 너무 크다. 수십 개의 Entity와 수백 개의 필드를 포함. 모든 변경에 전체 Aggregate를 로드해야 함.

**원인**: 불변식 분석 없이 "관련 있어 보이는" 데이터를 모두 한 Aggregate에 넣음.

**해결**: 불변식을 다시 분석하여 Aggregate를 분리. "항상 함께 일관되어야 하는가?"가 아닌 것은 ID 참조로 분리하고 이벤트로 연결.

### 9.3 Primitive Obsession (원시 타입 집착)

**증상**: `String email`, `String name`, `long amount` — 도메인 의미가 있는 값을 원시 타입으로 전달.

```java
// ❌ BAD — 원시 타입. email과 name을 바꿔 넣어도 컴파일 에러 없음
public static User create(String name, String email) {
    // name과 email이 뒤바뀌어도 모름
}

// ✅ GOOD — record VO. 타입이 다르므로 컴파일 에러
public static User create(UserName name, Email email) {
    // UserName과 Email을 바꾸면 컴파일 에러
}
```

**해결**: 모든 도메인 의미 값을 `record` VO로 포장. 예외 없음. [D-6, D-7]

### 9.4 Leaky Abstraction (추상화 누수)

**증상**: Domain Entity에 기술 어노테이션이 붙어 있음.

```java
// ❌ BAD — Domain이 JPA를 알고 있음
@Entity
@Table(name = "users")
public class User {
    @Id @GeneratedValue
    private Long id;
    @Column(nullable = false)
    private String name;
    protected User() {} // JPA 기본 생성자 강제
}

// ✅ GOOD — 순수 Java. 어노테이션 없음
public final class User {
    private final UserId id;
    private UserName name;
    private User(...) { /* private */ }
    public static User create(...) { ... }
    public static User reconstitute(...) { ... }
}
// Adapter의 Mapper가 User ↔ jOOQ Record 변환
```

**해결**: Domain은 순수 Java만. 기술 매핑은 Adapter의 Mapper에서 수동 수행. [D-1, D-2]

### 9.5 Service Orchestration Overload (서비스 과적)

**증상**: Application Service에 비즈니스 로직이 있음.

```java
// ❌ BAD — Application Service에 비즈니스 판단
public class SuspendUserService implements SuspendUserUseCase {
    public void execute(SuspendUserCommand cmd) {
        var user = loadPort.findById(new UserId(cmd.userId())).orElseThrow();
        if (user.status() != UserStatus.ACTIVE) {     // ← 비즈니스 판단이 여기에
            throw new UserNotActiveException(user.id());
        }
        user.setStatus(UserStatus.SUSPENDED);          // ← Setter로 직접 변경
        savePort.save(user);
    }
}

// ✅ GOOD — Application은 위임만, 비즈니스 로직은 Entity 내부
public class SuspendUserService implements SuspendUserUseCase {
    public void execute(SuspendUserCommand cmd) {
        var user = loadPort.findById(new UserId(cmd.userId())).orElseThrow();
        user.suspend(cmd.reason(), clock.instant());     // ← Entity에 위임
        savePort.save(user);
    }
}
```

**해결**: 비즈니스 로직을 Entity/VO/Domain Service로 이동. Application Service는 4가지 역할만. [A-5, D-5]

### 9.6 Cross-Aggregate Transaction (교차 Aggregate 트랜잭션)

**증상**: 하나의 UseCase에서 2개 이상의 Aggregate를 동일 트랜잭션으로 변경.

```java
// ❌ 두 Aggregate를 한 TX에서 변경
public void execute(TransferCommand cmd) {
    var source = loadAccountPort.findById(cmd.sourceId());
    var target = loadAccountPort.findById(cmd.targetId());
    source.withdraw(cmd.amount());
    target.deposit(cmd.amount());
    saveAccountPort.save(source);
    saveAccountPort.save(target);  // 같은 TX에서 두 Aggregate 변경
}
```

**해결**: 이벤트 기반 분리. 첫 번째 Aggregate 변경 → 이벤트 발행 → 두 번째 Aggregate는 이벤트 핸들러에서 별도 TX로 변경. 이벤트 핸들러는 `adapter-input-event` 모듈에 위치한다 (같은 BC 내에서도 동일 패턴). 상세는 Part 4 §8 참조.

### 9.7 Bypass Architecture (아키텍처 우회)

**증상**: Controller에서 UseCase 없이 직접 Port를 호출.

```java
// ❌ BAD — Controller가 QueryPort를 직접 호출 (Bypass)
@RestController
public class UserController {
    private final UserQueryPort queryPort;  // Output Port 직접 주입
    @GetMapping("/api/users")
    public List<UserSummary> list() {
        return queryPort.findAll();            // UseCase 없음
    }
}

// ✅ GOOD — 모든 조회도 UseCase(Input Port) 경유
@RestController
public class UserController {
    private final ListUsersUseCase useCase;  // Input Port에만 의존
    @GetMapping("/api/users")
    public List<UserSummary> list() {
        return mapper.toResponse(useCase.execute(new ListUsersQuery()));
    }
}
```

**해결**: 예외 없음. 단순 조회도 UseCase(Input Port) 경유. [A-2]

### 9.8 Shotgun Parsing (산탄총 파싱)

**증상**: 입력 검증이 여러 계층에 흩어져 있음.

```java
// ❌ BAD — 검증이 Controller, UseCase, Entity에 산재
@PostMapping
public ResponseEntity<?> create(@RequestBody RegisterUserRequest req) {
    if (req.name() == null) throw new BadRequestException();  // Controller에서 일부
    var cmd = new RegisterUserCommand(req.name());
    // UseCase에서 또 검증...
    // Entity에서 또 검증...
}

// ✅ GOOD — 계층별 검증 책임 분리
// Command: 구조적 유효성 (원시 타입 수준)
public record RegisterUserCommand(String name) {
    public RegisterUserCommand {
        if (name == null || name.isBlank()) throw new IllegalArgumentException();
    }
}
// VO: 도메인 수준 값 유효성
public record UserName(String value) {
    public UserName {
        Objects.requireNonNull(value);
        if (value.length() > 100) throw new IllegalArgumentException();
    }
}
// Entity: 불변식
public void suspend(String reason, Instant now) {
    Objects.requireNonNull(reason);
    if (this.status != UserStatus.ACTIVE) throw new UserNotActiveException();
}
```

**해결**: Command → 구조적 유효성, VO → 값 유효성, Entity → 불변식, UseCase → 비즈니스 규칙(중복 체크, 권한). [§9 검증 책임 참조]

### 9.9 Event Amnesia (이벤트 건망증)

**증상**: Aggregate 상태를 변경하면서 Domain Event를 발행하지 않음. 나중에 "이 변경을 다른 시스템에 알려야 했는데..."

**해결**: 모든 `create()`, 주요 상태 전이, `delete()`에 대해 이벤트 발행을 기본으로 한다. "이벤트가 필요 없다"는 판단은 명시적으로 내린다.

**컴파일 타임 방어 (sealed interface + switch 패턴 매칭, Java 17+/21+)**:

```java
// Aggregate별 sealed interface
public sealed interface UserEvent extends DomainEvent
    permits UserRegisteredEvent, UserSuspendedEvent, UserDeletedEvent {}

// 이벤트 핸들러에서 switch — 새 이벤트 추가 시 컴파일 에러
public void handle(UserEvent event) {
    switch (event) {
        case UserRegisteredEvent e -> onCreated(e);
        case UserSuspendedEvent e -> onSuspended(e);
        case UserDeletedEvent e -> onDeleted(e);
        // 새 이벤트를 permits에 추가하면 여기서 컴파일 에러 → 핸들링 누락 원천 차단
    }
}
```

### 9.10 Aggregate Identity Crisis (Aggregate 정체성 혼란)

**증상**: Aggregate Root가 무엇인지 불분명. 여러 Entity가 외부에서 직접 접근/변경됨.

**문제**: 불변식 보호가 불가능. 어떤 객체를 통해 변경해야 하는지 혼란.

**해결**: "외부에서 이 Aggregate에 접근할 때 반드시 거쳐야 하는 객체"가 Root. Root만 public 행위 메서드를 노출하고, 내부 Entity는 Root를 통해서만 변경.

---

## 10. 판단 규칙

### 10.1 Entity vs Value Object

| IF | THEN |
|----|------|
| 고유 식별이 필요하다 | **Entity** |
| 값 자체가 의미다 | **Value Object (record)** |
| 불분명하다 | **VO로 만든다.** VO→Entity 승격이 역방향보다 쉽다 |

### 10.2 같은 Aggregate vs 분리

| IF | THEN |
|----|------|
| 반드시 동시에 일관되어야 한다 | **같은 Aggregate** |
| Eventually Consistent로 충분하다 | **분리 + 이벤트** |
| 불분명하다 | **분리한다.** 합치기가 쪼개기보다 쉽다 |

### 10.3 Entity vs Domain Service

| IF | THEN |
|----|------|
| 단일 Aggregate 내부 로직이다 | **Entity 행위 메서드** |
| 여러 Aggregate의 읽기 전용 정보가 필요하다 | **Domain Service** |
| 불분명하다 | **Entity에 넣는다.** 필요 시 추출 |

### 10.4 이벤트 기반 분리 후 실패 복구

| IF | THEN |
|----|------|
| 이벤트 기반으로 분리한 두 번째 Aggregate 변경이 최종 실패했다 | **보상(Compensation) 행위 메서드 + 보상 이벤트를 도메인 모델에 정의한다.** Saga/Process Manager 패턴은 Part 5 §6 참조. |

> **수신 모듈**: 이벤트 핸들러는 `adapter-input-event` 모듈에 위치한다. Spring Modulith의 `@ApplicationModuleListener`를 사용하면 실패 시 `event_publication` 테이블에 미완료로 남아 자동 재시도된다. 최종 실패 시 보상 로직 또는 DLQ가 필요하다.

---

## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 1 — 아키텍처 표준** | 규칙 35조, ID 전략, 네이밍, 테스트, PR Checklist |
| **Part 3 — Hexagonal Architecture** | Port/Adapter, 매핑, TX 패턴 |
| **Part 4 — Spring Modulith & 프로젝트 인프라** | Event Publication, 마이크로서비스 전환 |
| **Part 5 — CQRS** | Command/Query 분리, 이벤트 흐름, Outbox |
| **Part 7 — Reference Implementation** | 전체 동작 코드 (정본) |
| **Part 6 — AI Coding Playbook** | AI 자기검증, 템플릿, CLAUDE.md |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v1.0~v1.7** | **2026-04-07~10** | **(구) DDD+헥사고날 혼합 문서. 상세 이력은 구 Part 1 참조.** |
| **v2.0** | **2026-04-11** | **순수 DDD 문서로 재구성. 헥사고날/CQRS/Spring 내용을 Part 2/3/4로 분리. [1] §2 업계 리더 비교(Evans/Vernon/Khononov) 신설. [2] §6 Aggregate 심화, §7 Domain Event 심화 통합(구 Part 2 §5, Part 3 §5에서 추출). [3] §8 ID 타입 전략 정본 위치 확정. [4] 헥사고날 원론(구 §1.5~1.6)을 Part 2로 이관.** |
| **v2.1** | **2026-04-11** | **Gemini 세컨드 오피니언 4건 반영. [1] §10.1 D-10에 Evans 원전 차이("의도된 타협") 명시. [2] §7.3 이벤트 발행 판단 규칙 보수화 — "불분명하면 발행" → "내부 Domain Event로 수집, 외부 Integration Event는 보류" (2단계 분리 원칙, YAGNI). [3] §5.5에 D-11(Domain Service→Port 금지) 트레이드오프 근거 추가 — "왜 Query Port 예외를 허용하지 않는가". [4] §8.3 신설 — UUIDv7/ULID 기본 표준 강제, 순수 Java UUIDv7 구현 코드, D-4 저촉 안 함 근거.** |
| **v3.0** | **2026-04-13** | **§5-§8 MUST/MUST NOT 명시적 마킹 추가 (1건→약 50건). 산문 속 암묵적 규칙을 규칙 블록으로 추출: Entity(3건), Value Object(5건), Aggregate(6건), Domain Event(6건), Domain Service(6건), Application Service(4건), 생명주기 create/reconstitute(5건), 이벤트 수거(4건), Null-Safety(2건), 페이로드 설계(4건), DomainEvent 인터페이스(2건). Part 12 정합 반영: 이벤트 페이로드에 userId/tenantId MUST NOT(메시지 헤더로 전달).** |
