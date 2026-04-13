# [Part 6] AI Coding Playbook — AI 코딩 플레이북

> 순수주의 DDD & 헥사고날 — AI편: 프로젝트/Aggregate/UseCase 생성 템플릿, 자기검증 규칙, CLAUDE.md, .claude/rules, MADR ADR

**Version: v1.5**

**전제**: 본 문서는 **AI(Claude Code 등)가 직접 소비하는 실행 가능 문서**이다. 사람이 읽는 레퍼런스(Part 7)와 달리, 이 문서의 내용은 AI가 "새 프로젝트 만들어줘", "새 Aggregate 추가해줘"라는 명령을 받았을 때 **추측 없이 실행**할 수 있는 형태로 작성되었다.

---

> **요구 수준 키워드**: 본 문서의 MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다. 상세 정의는 Part 0 참조.

## 목차

1. [신규 프로젝트 생성 템플릿](#1-신규-프로젝트-생성-템플릿)
2. [신규 Aggregate 생성 템플릿](#2-신규-aggregate-생성-템플릿)
3. [신규 UseCase 추가 템플릿](#3-신규-usecase-추가-템플릿)
4. [신규 Aggregate 추가 체크리스트](#4-신규-aggregate-추가-체크리스트)
5. [AI 자기검증 규칙](#5-ai-자기검증-규칙)
6. [AI 에이전트 컨텍스트 3계층 구조](#6-ai-에이전트-컨텍스트-3계층-구조)
7. [.claude/CLAUDE.md + AGENTS.md 작성 가이드](#7-claudeclaudemd--agentsmd-작성-가이드)
8. [.claude/rules/* 파일 구조](#8-clauderules-파일-구조)
9. [docs/decisions/* MADR 4.0 ADR](#9-docsdecisions-madr-40-adr)
10. [Gemini crosscheck 스킬](#10-gemini-crosscheck-스킬)
11. [Contract-First AI Development Workflow](#11-contract-first-ai-development-workflow)

---

## 1. 신규 프로젝트 생성 템플릿

**입력**: `{project}` (프로젝트명), `{context}` (첫 번째 BC), `{base-package}` (루트 패키지)

**Step 1** — `settings.gradle.kts` 생성 (Part 1 §1.1)
**Step 2** — 루트 `build.gradle.kts` + `libs.versions.toml` 생성 (Part 1 §1.1)
**Step 3** — `{context}` BC 5개 모듈 디렉토리 트리 생성 (Part 1 §1.3)
**Step 4** — 각 모듈 `build.gradle.kts` 생성 (Part 1 §1.2)
**Step 5** — `boilerplate-{context}-domain`에 DomainEvent 인터페이스 생성 (Part 2 §8)
**Step 6** — `boilerplate-shared-event` 모듈 생성 — Integration Event record (Part 4 §4)
**Step 7** — `boilerplate-boot-api` 모듈 생성 — `@Modulithic`, `application.yml` (Part 4 §6)
**Step 8** — Docker Compose 생성 (Part 1 §1.5)
**Step 9** — Flyway 초기 DDL + `event_publication` (Part 1 §1.4)

> §2~§3 템플릿으로 첫 번째 Aggregate + UseCase를 생성한 뒤 `./gradlew build`로 검증.

---

## 2. 신규 Aggregate 생성 템플릿

**입력**: `{Subject}` (PascalCase), `{subject}` (소문자)

### 생성 순서 의존 그래프

```
[Phase 1: Domain — 외부 의존 없음]
{Subject}Id.java (VO)
    ↓
기타 VO들
    ↓
{Subject}Status.java (enum)
    ↓
{Subject}Event.java (sealed interface) ← DomainEvent 의존
    ↓
{Subject}CreatedEvent.java (record) ← {Subject}Event 의존
    ↓
{Subject}Exception.java (sealed class)
    ↓
하위 Exception들 (final class)
    ↓
{Subject}.java (Aggregate Root) ← 모든 VO, Event, Exception 의존

[Phase 2: Application — Phase 1 완료 후]
Load{Subject}Port.java ← {Subject}, {Subject}Id 의존
Save{Subject}Port.java ← {Subject} 의존
{Subject}QueryPort.java ← {Subject}Result 의존
    ↓
Create{Subject}Command.java (원시 타입)
{Subject}Result.java (원시 타입)
    ↓
Create{Subject}UseCase.java ← Command, Result 의존
    ↓
Create{Subject}Service.java ← UseCase, Port, Domain 의존

[Phase 3: Adapter — Phase 2 완료 후]
{Subject}PersistenceMapper.java ← Domain 의존
    ↓
{Subject}PersistenceAdapter.java ← Mapper, Port, Domain
{Subject}QueryAdapter.java ← QueryPort, Result
    ↓
{Subject}Controller.java ← UseCase, Command, Result (Domain 비의존!)

[Phase 4: Configuration]
BeanConfiguration에 Bean + TX 프록시

[Phase 5: DDL]
V{n}__create_{subject}.sql
```

### 파일별 코드 템플릿

**[1] {Subject}Id.java:**
```java
package {base-package}.{context}.domain.model;
import java.util.Objects; import java.util.UUID;
import java.security.SecureRandom;

public record {Subject}Id(UUID value) {
    private static final SecureRandom SECURE_RANDOM = new SecureRandom();

    public {Subject}Id { Objects.requireNonNull(value, "{Subject}Id must not be null"); }
    public static {Subject}Id generate() { return new {Subject}Id(uuidV7()); }

    /** RFC 9562 §5.7 UUIDv7 — Part 1 §4 참조 */
    private static UUID uuidV7() {
        long timestamp = System.currentTimeMillis();
        long msb = ((timestamp & 0x0000_FFFF_FFFF_FFFFL) << 16)
                 | (0x7L << 12)
                 | (SECURE_RANDOM.nextLong() & 0x0FFFL);
        long lsb = (0b10L << 62)
                 | (SECURE_RANDOM.nextLong() & 0x3FFF_FFFF_FFFF_FFFFL);
        return new UUID(msb, lsb);
    }
}
```

**[2] {Subject}Status.java:**
```java
package {base-package}.{context}.domain.model;
public enum {Subject}Status { /* DRAFT, ACTIVE, ... */ }
```

**[3] {Subject}Event.java:**
```java
package {base-package}.{context}.domain.event;
public sealed interface {Subject}Event extends DomainEvent
    permits {Subject}CreatedEvent /*, ... */ {}
```

**[4] {Subject}CreatedEvent.java:**
```java
package {base-package}.{context}.domain.event;
import java.time.Instant; import java.util.UUID;
public record {Subject}CreatedEvent(
    UUID eventId, String eventType, UUID aggregateId,
    Instant occurredAt, long aggregateVersion
    // 페이로드
) implements {Subject}Event {}
```

**[5] {Subject}Exception.java:**
```java
package {base-package}.{context}.domain.exception;
public sealed class {Subject}Exception extends RuntimeException
    permits {Subject}NotFoundException, OptimisticLockException {
    public {Subject}Exception(String message) { super(message); }
}
```

**[6] {Subject}NotFoundException.java:**
```java
public final class {Subject}NotFoundException extends {Subject}Exception {
    public {Subject}NotFoundException({Subject}Id id) { super("{Subject} not found: " + id.value()); }
}
```

**[7] OptimisticLockException.java:**
```java
public final class OptimisticLockException extends {Subject}Exception {
    public OptimisticLockException({Subject}Id id) { super("Optimistic lock conflict: " + id.value()); }
}
```

**[8] {Subject}.java (Aggregate Root):**
```java
public final class {Subject} {
    private final {Subject}Id id;
    private {Subject}Status status;
    private final long version;
    private final List<DomainEvent> domainEvents = new ArrayList<>();

    private {Subject}(/* all fields */) { this.id = Objects.requireNonNull(id); /* ... */ }

    public static {Subject} create(/* params, Instant now */) {
        var id = {Subject}Id.generate();
        var entity = new {Subject}(/* ... */);
        entity.registerEvent(new {Subject}CreatedEvent(
            {Subject}Id.generate().value(),  // eventId — UUIDv7
            "{Subject}CreatedEvent",
            id.value(), now, 0L /*, payload */));
        return entity;
    }

    public static {Subject} reconstitute(/* all fields + version */) { return new {Subject}(/* ... */); }

    private void registerEvent(DomainEvent e) { domainEvents.add(e); }
    public List<DomainEvent> pullDomainEvents() {
        var e = List.copyOf(domainEvents); domainEvents.clear(); return e;
    }
    public {Subject}Id id() { return id; }
    public long version() { return version; }
}
```

**[9-11] Application 템플릿:**
```java
// Create{Subject}UseCase.java
public interface Create{Subject}UseCase { {Subject}Result execute(Create{Subject}Command cmd); }

// Create{Subject}Command.java — 원시 타입만
public record Create{Subject}Command(/* String fields */) { public Create{Subject}Command { /* validation */ } }

// {Subject}Result.java
public record {Subject}Result(String id, String status /* ... */) {}
```

**[12-14] Port 템플릿:**
```java
public interface Load{Subject}Port { Optional<{Subject}> findById({Subject}Id id); }
public interface Save{Subject}Port { void save({Subject} entity); }
public interface {Subject}QueryPort { Optional<{Subject}Result> findSummaryById(String id); }
```

**[15] Service 템플릿:**
```java
public class Create{Subject}Service implements Create{Subject}UseCase {
    private final Save{Subject}Port savePort; private final Clock clock;
    // 1. Command → VO  2. Domain 행위  3. savePort.save()  4. Result
}
```

**[16] {Subject}PersistenceMapper.java (AD-4, AD-5):**
```java
package {base-package}.{context}.adapter.output.persistence;

class {Subject}PersistenceMapper {
    static {Subject}Record toRecord({Subject} entity) {
        return new {Subject}Record(
            entity.id().value(), entity.status().name(), entity.version()
        );
    }

    static {Subject} toDomain({Subject}Record record) {
        return {Subject}.reconstitute(   // AD-5: reconstitute() 사용
            new {Subject}Id(record.id()),
            {Subject}Status.valueOf(record.status()),
            record.version()
        );
    }
}
```

**[17] {Subject}PersistenceAdapter.java (AD-3, AD-7):**
```java
package {base-package}.{context}.adapter.output.persistence;
import org.jooq.DSLContext;

class {Subject}PersistenceAdapter implements Load{Subject}Port, Save{Subject}Port {
    private final DSLContext dsl;
    private final ApplicationEventPublisher eventPublisher; // Modulith

    @Override
    public Optional<{Subject}> findById({Subject}Id id) {
        return dsl.selectFrom({SUBJECT})
            .where({SUBJECT}.ID.eq(id.value()))
            .fetchOptional(r -> {Subject}PersistenceMapper.toDomain(r));
    }

    @Override
    public void save({Subject} entity) {
        // DB 저장 (Upsert + Optimistic Lock)
        int affected = dsl.update({SUBJECT})
            .set({SUBJECT}.STATUS, entity.status().name())
            .set({SUBJECT}.VERSION, entity.version() + 1)
            .where({SUBJECT}.ID.eq(entity.id().value()))
            .and({SUBJECT}.VERSION.eq(entity.version()))  // AD-7: WHERE version = ?
            .execute();
        if (affected == 0) {
            throw new OptimisticLockException(entity.id()); // AD-7
        }

        // 이벤트 수거 → Modulith 발행 (AD-3: 같은 TX)
        entity.pullDomainEvents().forEach(eventPublisher::publishEvent);
    }
}
```

**[18] {Subject}QueryAdapter.java:**
```java
package {base-package}.{context}.adapter.output.persistence;

class {Subject}QueryAdapter implements {Subject}QueryPort {
    private final DSLContext dsl;

    @Override
    public Optional<{Subject}Result> findSummaryById(String id) {
        return dsl.select({SUBJECT}.ID, {SUBJECT}.STATUS)
            .from({SUBJECT})
            .where({SUBJECT}.ID.eq(UUID.fromString(id)))
            .fetchOptional(r -> new {Subject}Result(
                r.get({SUBJECT}.ID).toString(),
                r.get({SUBJECT}.STATUS)
            ));  // Query Side: DB → DTO 직접 프로젝션
    }
}
```

**[19] Controller:**
```java
@RestController @RequestMapping("/api/{subjects}")
public class {Subject}Controller {
    private final Create{Subject}UseCase createUseCase;  // Input Port만
}
```

**[20] BeanConfiguration 추가:**
```java
// BeanConfiguration.java 내부
@Configuration
public class {Context}BeanConfiguration {

    // ... 기존 Bean ...

    // --- AI_ANCHOR: ADD_NEW_USECASE_BEANS_HERE ---

    @Bean public Create{Subject}UseCase create{Subject}UseCase(
            {Subject}PersistenceAdapter a, Clock c, PlatformTransactionManager tx) {
        return createTxProxy(new Create{Subject}Service(a, c), Create{Subject}UseCase.class, tx);
    }
}
```

> **Anchor Comment**: 새 UseCase Bean 추가 시 `// --- AI_ANCHOR: ADD_NEW_USECASE_BEANS_HERE ---` 바로 **아래에** 삽입한다. 기존 코드를 건드리지 않는다.

**[21] DDL:**
```sql
CREATE TABLE {subject} (
    id BINARY(16) NOT NULL PRIMARY KEY, status VARCHAR(20) NOT NULL,
    version BIGINT NOT NULL DEFAULT 0,
    created_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 3. 신규 UseCase 추가 템플릿

**입력**: `{Subject}` (기존 Aggregate), `{Verb}` (행위)

**생성 파일:**
```
[Application]
dto/command/{Verb}{Subject}Command.java
port/input/{Verb}{Subject}UseCase.java
service/{Verb}{Subject}Service.java

[Adapter]
{Subject}Controller.java ← 기존 파일에 엔드포인트 추가

[Configuration]
BeanConfiguration.java ← `// --- AI_ANCHOR: ADD_NEW_USECASE_BEANS_HERE ---` 아래에 Bean + TX 프록시 추가

[Domain — 필요 시]
{Subject}.java ← 행위 메서드 추가
{Subject}{PastTenseVerb}Event.java ← 이벤트 추가
{Subject}Event.java ← permits 추가 → 기존 switch에서 컴파일 에러(의도됨, D-13)
```

---

## 4. 신규 Aggregate 추가 체크리스트

> §2의 코드 템플릿과 함께 사용한다. 이 체크리스트는 "무엇을 만들 것인가"의 순서이고, §2는 "어떻게 생겨야 하는가"의 코드이다.

> Part 1 §9 Inside-Out 순서

| # | 모듈 | 파일 | 근거 |
|---|------|------|------|
| 1 | domain | `{Subject}Id.java` | D-6, D-7 |
| 2 | domain | 기타 VO들 | D-6 |
| 3 | domain | `{Subject}Status.java` | — |
| 4 | domain | `{Subject}Event.java` (sealed) | D-13 |
| 5 | domain | `{Subject}CreatedEvent.java` 등 | D-13, Part 2 §7 |
| 6 | domain | `{Subject}Exception.java` (sealed) | D-13 |
| 7 | domain | 하위 Exception들 | D-13 |
| 8 | domain | `{Subject}.java` (Aggregate Root) | D-5, D-8, D-14 |
| 9 | application | `Create{Subject}UseCase.java` | A-2 |
| 10 | application | `Create{Subject}Command.java` | A-7, A-10 |
| 11 | application | `{Subject}Result.java` | A-10 |
| 12 | application | `Load{Subject}Port.java` | A-3 |
| 13 | application | `Save{Subject}Port.java` | A-3, AD-3, AD-7 |
| 14 | application | `{Subject}QueryPort.java` | A-3, Part 5 §4 |
| 15 | application | `Create{Subject}Service.java` | A-1, A-5, A-6 |
| 16 | adapter-out | `{Subject}PersistenceMapper.java` | AD-4, AD-5 |
| 17 | adapter-out | `{Subject}PersistenceAdapter.java` | AD-3, AD-7 |
| 18 | adapter-out | `{Subject}QueryAdapter.java` | Part 5 §4 |
| 19 | adapter-in | `{Subject}Controller.java` | AD-1 |
| 20 | config | BeanConfiguration Bean + TX | A-4, T-1 |
| 21 | resources | `V{n}__create_{subject}.sql` | — |
| 22 | — | 테스트 | Part 8 참조 |

---

## 5. AI 자기검증 규칙

> **통합 마스터 체크리스트**: Part 1-5 규칙 기반으로 통합·중복 제거한 단일 검증 목록이다. AI 에이전트는 코드 생성 후 이 섹션만으로 전체 아키텍처 규칙을 자기검증한다.

### 모듈별 금지 import

```
[domain — 위반 시 즉시 수정]
MUST_NOT: org.springframework.*
MUST_NOT: org.jooq.*
MUST_NOT: com.fasterxml.*
MUST_NOT: org.slf4j.*
MUST_NOT: org.apache.logging.*
MUST_NOT: jakarta.*
MUST_NOT: org.jspecify.*
MUST_NOT: java.time.Clock
MUST_NOT: java.time.Instant.now()

[application — 위반 시 즉시 수정]
MUST_NOT: org.springframework.*
MUST_NOT: org.jooq.*
MUST_NOT: com.fasterxml.*
MUST_NOT: org.jspecify.*

[adapter-input — 위반 시 즉시 수정]
MUST_NOT: *.domain.model.*
MUST_NOT: *.domain.event.*
MUST_NOT: *.domain.service.*
MUST_NOT: *.domain.exception.*
```

### 필수 패턴 검증

```
[Aggregate Root]
MUST: private 생성자
MUST: create() static 팩토리 + registerEvent()
MUST: reconstitute() static 팩토리 + 이벤트 미발행
MUST: pullDomainEvents()
MUST: 모든 파라미터 Objects.requireNonNull
MUST: 비즈니스 로직 내부 캡슐화 — Getter/Setter만 있는 Anemic Model 금지 (D-5)
MUST_NOT: 다른 Aggregate를 객체로 참조 — ID 참조만 허용 (D-9)
MUST: UUIDv7 식별자 (Part 1 §4) — UUID.randomUUID() 금지

[Value Object]
MUST: record
MUST: Compact Constructor 자체 검증
MUST: 도메인 의미 있는 모든 원시 값은 VO 래핑 — Primitive Obsession 금지 (D-7)

[Domain Event]
MUST: sealed interface 그룹화
MUST: 5필드 (eventId, eventType, aggregateId, occurredAt, aggregateVersion)
MUST: eventId, aggregateId는 UUID 직접 사용 — VO 래핑 아님 (Part 1 §4 ID 타입 전략)
MUST: 필드 순서 occurredAt → aggregateVersion

[Domain Exception]
MUST: sealed class로 그룹화 — switch exhaustiveness check (D-13)

[Domain Service]
MUST_NOT: Port/Repository 주입 금지 — 데이터는 Application이 파라미터로 전달 (D-11)

[Domain 전체]
MUST_NOT: 금지 접미사 — *Handler, *Processor, *Manager, *Helper, *Util, *VO, *Entity (D-12)

[Application Service]
MUST: @Service, @Transactional, @Component 없음 (A-4)
MUST: eventPublisher.publish() 직접 호출 없음 (A-6)
MUST: if/else 비즈니스 판단 없음 — Domain 위임 (A-5)
MUST: 1 TX = 1 Aggregate — 하나의 UseCase에서 복수 Aggregate 변경 금지 (A-9)
MUST_NOT: 다른 UseCase 직접 호출 금지 (A-8)

[Input Port]
MUST: 모든 UseCase는 인터페이스로 정의 — "단순 CRUD라서 생략" 금지 (A-2)
MUST: 모든 조회도 UseCase 경유 — Controller→QueryPort 직접 호출(Bypass) 금지

[Output Port]
MUST: 3분할 — Load/Save/Query 분리 (A-3)
MUST: 조회 메서드 Optional 반환 — null 반환 금지
MUST: Domain 모듈에 repository 인터페이스 금지 — Output Port는 Application에만 위치 (D-10)

[Command/Query/DTO]
MUST: 원시 타입 필드만 — Domain VO 없음 (A-7)
MUST: Compact Constructor Self-Validation
MUST: 모든 DTO는 record 강제 (A-10)

[SavePort 구현체]
MUST: UPDATE WHERE version = ? (AD-7)
MUST: affected == 0 → OptimisticLockException (AD-7)
MUST: pullDomainEvents() → Outbox (Modulith: applicationEventPublisher.publishEvent()) (AD-3)
MUST: DB 로드 시 reconstitute() 사용 — public 생성자 금지 (AD-5)
MUST: 명시적 Mapper 사용 — Domain ↔ DB Record 직접 변환 금지 (AD-4)

[Controller / Adapter]
MUST: Input Port(UseCase)에만 의존 (AD-1)
MUST: domain.model.* import 없음 (AD-1)
MUST_NOT: Adapter 간 직접 참조 금지 (AD-2)
SHOULD: JSpecify @Nullable/@NonNull은 Adapter/Configuration에서만 (AD-6)

[트랜잭션]
MUST: UseCase = TX 경계 — Configuration 프록시 (T-1, A-4)
MUST_NOT: Controller에서 TX 시작 금지 (T-2)
MUST_NOT: Port 내부에서 독립 TX 시작 금지 (T-3)

[추적성]
MUST: 비즈니스 컨텍스트(userId, tenantId, permissions) 전파에 ScopedValue(Java 25) 사용. traceId는 OpenTelemetry 자동. ThreadLocal 금지 (A-11)
```

---

## 6. AI 에이전트 컨텍스트 3계층 구조

AI 코딩 에이전트가 프로젝트의 규칙과 결정 근거를 소비하는 방식을 3계층으로 분리한다.

```
.claude/CLAUDE.md            → 원본 진입점. 프로젝트 개요. Claude Code 자동 로드.
AGENTS.md                    → 크로스 툴 래퍼. .claude/CLAUDE.md를 참조.
.claude/rules/*.md           → 실행 규칙. 작업별 선택 로드. paths 매칭.
docs/decisions/NNNN-*.md      → 결정 근거. 필요 시 참조. MADR 4.0.
```

### 6.1 각 계층의 역할

| 계층 | 질문 | 읽는 시점 | 크기 제약 |
|------|------|----------|----------|
| `.claude/CLAUDE.md` | "이 프로젝트가 뭐고, 워크플로우가 어떤가" | 매 세션 시작 (자동) | 1페이지 이내 |
| `AGENTS.md` | (크로스 툴 래퍼) | 다른 도구가 읽음 | 포인터 + 핵심 규칙 3-5줄 |
| `.claude/rules/*` | "이 작업에서 뭘 해야 하고, 뭘 하면 안 되나" | 작업 컨텍스트별 선택적 로드 | 파일당 200줄 이내 |
| `docs/decisions/*` | "왜 이렇게 결정했나" | 규칙 충돌/엣지 케이스 시 | 제한 없음 |

### 6.2 계층 간 관계

```
.claude/CLAUDE.md            .claude/rules/*.md ──참조──→ docs/decisions/NNNN-*.md
(프로젝트 개요)               (뭘 해)                    (왜)
      │                            ▲       ◄── AI 자동 작성
      │                            │ paths 매칭 자동 로드
      │                       Claude Code 엔진
      └─ 자동 로드 ───────────┘

AGENTS.md ──포인터──→ .claude/CLAUDE.md
(크로스 툴 래퍼)       (원본)
```

| 방향 | 허용 | 방법 |
|------|------|------|
| rules → decisions | 허용 | `> 근거: ADR-NNNN` |
| decisions → rules | 금지 | — |
| CLAUDE.md → rules | 불필요 | Claude Code가 자동 발견 |
| AGENTS.md → CLAUDE.md | 허용 | 마크다운 링크로 포인터 |

### 6.3 핵심 제약

1. rules는 자족적이다. 외부 문서 없이 이 파일만 읽고 코드를 짤 수 있어야 한다.
2. rules에 "왜" 없음. decisions에 "뭘 해" 없음.
3. 중복 금지. 한 규칙은 한 곳에만.
4. 규칙을 창작하지 않는다.
5. AGENTS.md에 규칙을 중복으로 넣지 않는다. `.claude/CLAUDE.md`로의 포인터만.

### 6.4 AI 자동 유지보수 워크플로우

Vibe 코딩 도중 아키텍처에 영향을 주는 결정이 발생하면, AI가 rules와 MADR을 자동으로 작성한다.

**자동 작성 트리거:**

| 상황 | AI 행동 |
|------|--------|
| 새로운 아키텍처 패턴을 도입 | bare-minimal ADR 작성 → 관련 rules 파일에 규칙 추가 |
| 기존 규칙과 충돌하는 선택을 해야 함 | full ADR 작성 (대안 비교) → 기존 rules 수정 |
| 라이브러리/프레임워크 교체 | full ADR 작성 → 관련 rules 갱신 |
| AI가 같은 실수를 2회 이상 반복 | 해당 실수를 금지하는 규칙을 rules에 추가 |
| 새로운 모듈/계층 추가 | bare-minimal ADR 작성 → 해당 모듈용 rules 파일 신설 |
| 기존 decision을 폐기/대체 | 기존 ADR status를 `deprecated` 또는 `superseded by NNNN-*`으로 변경 |

**자동 작성 절차:**

```
1. 결정이 필요한 상황 감지
2. 코드 작업 중단
3. docs/decisions/NNNN-*.md 작성 (bare-minimal 우선, 대안 비교 시 full)
4. .claude/rules/ 해당 파일에 규칙 추가 (ADR 번호 참조 포함)
5. 사람에게 "ADR-NNNN과 rule을 추가했습니다. 검토해 주세요." 보고
6. 승인 후 코드 작업 재개
```

**AI 제약:**
- 기존 rules의 MUST/MUST NOT을 AI가 임의로 변경하지 않는다. 변경이 필요하면 ADR을 먼저 작성하고 사람 승인을 받는다.
- bare-minimal을 기본으로 한다 (80% 이상). full은 대안 비교가 명확히 필요한 경우에만.
- 규칙을 창작하지 않는다. 실제 코드에서 발생한 결정만 문서화한다.

### 6.5 시장 비교

| 접근법 | 구조 | "뭘 해" | "왜" | 도구 종속 |
|--------|------|---------|------|----------|
| **CLAUDE.md → rules → decisions** | 3계층 | rules | decisions (MADR) | Claude Code |
| **AGENTS.md** | 평면 1파일 | 전부 한 파일 | 없음 | 크로스 툴 표준 |
| **Spec-Driven** (Kiro, GitHub Spec Kit) | 3파일 | tasks.md | design.md | Kiro, GitHub |
| **Cursor Rules + Plans** | 2계층 | .cursorrules + plans | 없음 | Cursor |
| **Skills** | 동적 로드 | SKILL.md | 없음 | Claude Code, Cursor |

사실:
- `.claude/CLAUDE.md`는 `./CLAUDE.md`와 동등한 프로젝트 CLAUDE.md로 Claude Code가 자동 로드한다 (공식 문서 명시).
- AGENTS.md는 Claude Code가 자동 로드하지 않는다 (2026.04 기준). Cursor, Copilot, Codex 등 대부분의 타 도구가 지원.
- 3계층 구조를 이 형태로 명시한 공식 표준은 아직 없다. emerging pattern이다.

---

## 7. .claude/CLAUDE.md + AGENTS.md 작성 가이드

### .claude/CLAUDE.md — 원본 진입점

Claude Code가 자동 로드하는 프로젝트의 Single Source of Truth.

```markdown
# {project}

## 프로젝트 개요
{한 줄 설명}. Java 25 + Spring Boot 4 기반.

## 아키텍처
순수주의 DDD + 헥사고날 + CQRS Level 1.

## 모듈 구조
- `boilerplate-{context}-domain`: 순수 Java. 외부 의존 제로.
- `boilerplate-{context}-application`: domain만 의존. Port, Service.
- `boilerplate-{context}-adapter-input-api`: application만 의존. Controller.
- `boilerplate-{context}-adapter-output-persistence`: application+domain. jOOQ.
- `boilerplate-{context}-configuration`: 전체 조립. TX 프록시.

## 규칙
.claude/rules/index.md 참조.

## 결정 기록
docs/decisions/index.md 참조.

## 워크플로우
- 중요한 결정 발생 시 ADR + rule 자동 작성 (§6.4 절차)
```

### AGENTS.md — 크로스 툴 래퍼

프로젝트 루트에 위치. 규칙 중복 없이 `.claude/CLAUDE.md`로의 포인터만 둔다.

```markdown
# Project Instructions

This project uses `.claude/` for AI agent configuration.

- Project context: [.claude/CLAUDE.md](.claude/CLAUDE.md)
- Coding rules: `.claude/rules/*.md`
- Decision records: `docs/decisions/*.md`

If your tool supports reading these paths, follow them.
Otherwise, the essential constraints are:

- Domain module must have zero external dependencies (pure Java only)
- Application module depends only on domain
- All business logic must be inside domain entities, not in services
- 1 transaction = 1 aggregate, no exceptions
```

---

## 8. .claude/rules/* 파일 구조

### 로드 메커니즘

각 파일 상단 YAML front matter의 `paths`로 로드 조건을 제어한다.

```yaml
---
paths: "**/domain/**"     # 이 경로 작업 시에만 로드
---
```

- `paths` 지정 → 해당 경로 작업 시에만 선택적 로드
- `paths` 미지정 → 매 세션 항상 로드

### 파일 구조

```
.claude/
├── CLAUDE.md              # 프로젝트 진입점 (§7)
├── rules/
│   ├── index.md           # 전체 rules 인덱스 테이블. (항상 로드)
│   ├── domain.md          # Domain 모듈 규칙. paths: **/domain/**
│   ├── application.md     # Application 모듈 규칙. paths: **/application/**
│   ├── adapter.md         # Adapter 모듈 규칙. paths: **/adapter/**
│   ├── cqrs.md            # CQRS — 3분할 Port, Outbox, 이벤트 흐름. (항상 로드)
│   ├── scaffold.md        # 프로젝트/Aggregate/UseCase 템플릿. (항상 로드)
│   ├── validation.md      # 자기검증 REJECT/CHECK 목록. (항상 로드)
│   └── naming.md          # 네이밍 빠른 참조. (항상 로드)
├── settings.json          # 팀 공유
└── settings.local.json    # gitignore
```

### index.md 예시

```markdown
# Rules Index

| 파일 | 내용 | 로드 |
|------|------|------|
| domain.md | Aggregate, VO, Entity, Domain Event 규칙 | paths: `**/domain/**` |
| application.md | Port, Service 4역할, TX 금지 | paths: `**/application/**` |
| adapter.md | jOOQ, 매핑, Outbox 구현 | paths: `**/adapter/**` |
| testing.md | 계층별 테스트, 70/15/10/5 비율 | paths: `**/test/**` |
| modulith.md | Gradle 모듈, 빌드 레시피 | paths: `**/build.gradle*` |
| scaffold.md | Aggregate/UseCase 생성 템플릿 | 항상 |
| validation.md | 커밋 전 자기검증 체크리스트 | 항상 |
| naming.md | 네이밍 컨벤션 | 항상 |
| cqrs.md | Command/Query 분리, 3분할 Port | 항상 |
| security.md | 인가 배치, Permission, ScopedValue, RequestContext | paths: `**/security/**` 또는 항상 |
```

> 프로젝트 진행에 따라 rules 파일이 추가되면 index.md도 갱신한다.

> **jOOQ 생성 클래스 참조**: `adapter.md`에는 "jOOQ Adapter 코드 작성 전 `build/generated-sources/jooq/` 경로의 생성 클래스를 확인하고, 정확한 패키지/테이블/필드명을 사용하라"는 지시를 포함한다.

### 능동적 참조 지시문

모든 rules 파일 하단에 다음 fallback 지시문을 MUST 포함한다.

```markdown
---

> 위 규칙을 현재 상황에 적용하기 어렵거나 규칙 간 충돌이 발생하면,
> 명시된 ADR 번호(ADR-NNNN)에 해당하는 docs/decisions/ 파일을 직접 읽어
> 결정의 배경을 파악한 후 최적의 대안을 제안하라.
```

이 지시문은 AI가 규칙을 맹목적으로 따르다 엣지 케이스에서 깨지는 것을 방지한다.

---

## 9. docs/decisions/* MADR 4.0 ADR

> MADR 4.0(Markdown Architectural Decision Record) 형식. Vibe 코딩 도중 중요한 결정이 발생하면 AI가 자동으로 작성한다 (§6.4 참조).

### 형식 선택 — MADR 4.0을 사용하는 이유

| 형식 | 채택 규모 | 특징 |
|------|----------|------|
| **Nygard (2011)** | 1위 (723 repos) | Context, Decision, Consequences. 단순. |
| **MADR 4.0 (2024)** | 2위 (129 repos) | Nygard + Considered Options + Pros/Cons + YAML metadata |
| **Y-Statements** | 소수 | 한 문장 형식. |

MADR 4.0 채택 이유: YAML front matter로 상태를 기계적 관리 가능, Considered Options로 "왜 다른 걸 안 골랐는지" 구조적 기록, Nygard를 포함하는 상위 호환.

### 파일명 패턴

`NNNN-title-with-dashes.md` (0001부터 시작). 번호는 **파일명에만** 존재한다. 문서 제목(# 헤딩)에 번호를 넣지 않는다 (MADR ADR-0002 준수).

### 디렉토리 구조

```
docs/
└── decisions/
    ├── index.md                              # 전체 ADR 인덱스 테이블
    ├── 0001-use-hexagonal-architecture.md
    ├── 0002-use-modulith-hybrid-strategy.md
    └── ...
```

### index.md 예시

```markdown
# Decision Records Index

| ADR | 제목 | 상태 | 날짜 |
|-----|------|------|------|
| ADR-0001 | Use hexagonal architecture | accepted | 2026-04-12 |
| ADR-0002 | Use Modulith hybrid strategy | accepted | 2026-04-12 |
```

> ADR이 추가/변경될 때마다 index.md를 갱신한다.

### ADR 참조 방식

| 참조 위치 | 표기 | 예시 |
|-----------|------|------|
| rules 파일 내 근거 | `ADR-NNNNN` | `> 근거: ADR-0003` |
| ADR 간 상호 참조 | `ADR-NNNNN` | `관련 결정: ADR-0001` |
| CLAUDE.md | 경로 링크 | `docs/decisions/index.md 참조` |

AI는 `ADR-NNNNN`을 보면 `docs/decisions/` 에서 `NNNNN-*` glob 매칭으로 파일을 찾아 Read tool로 연다.

### 템플릿 선택

| 조건 | 템플릿 | 비율 목표 |
|------|--------|----------|
| 이미 확정된 원칙, 대안 비교 불필요 | bare-minimal | 80% 이상 |
| 기술 선택, 아키텍처 변경, 대안 비교 필요 | full | 20% 이하 |

### bare-minimal 템플릿

```markdown
---
status: "accepted"
date: {YYYY-MM-DD}
---
# {solved problem and found solution}

## Context and Problem Statement

{왜 이 결정이 필요했는가}

## Decision Outcome

{무엇을 결정했는가}
```

### full 템플릿

```markdown
---
status: "{proposed | accepted | deprecated | superseded by NNNN-*}"
date: {YYYY-MM-DD}
decision-makers: {목록}
---
# {solved problem and found solution}

## Context and Problem Statement

{왜 이 결정이 필요했는가}

## Decision Drivers

* {driver 1}
* {driver 2}

## Considered Options

* {option 1}
* {option 2}
* {option 3}

## Decision Outcome

Chosen option: "{option}", because {근거}.

### Consequences

* Good, because {긍정}
* Bad, because {부정}

### Confirmation

{이 결정의 준수를 어떻게 검증하는가 — ArchUnit, 테스트, 코드 리뷰 등}

## Pros and Cons of the Options

### {option 1}

* Good, because {장점}
* Neutral, because {중립}
* Bad, because {단점}

### {option 2}

* Good, because {장점}
* Bad, because {단점}

## More Information

{추가 근거, 팀 합의, 재검토 시점, 관련 decision 링크}
```

> **사용 시점**: §6.4 AI 자동 유지보수 워크플로우에 따라, Vibe 코딩 도중 아키텍처에 영향을 주는 결정 발생 시 AI가 자동 작성한다. 기존 MUST 규칙 변경 시 반드시 사람 승인을 먼저 받는다.

---

## 10. Gemini crosscheck 스킬

> `.claude/skills/gemini-crosscheck/`에 배포. Gemini Flash를 컨텍스트 압축에 활용하여 Claude Opus 토큰 비용 ~93% 절감.

사용 시점:
- 대규모 코드 리뷰 전 컨텍스트 요약
- Part 1-5 규칙 대비 위반 사항 사전 스캔
- 멀티 파일 변경 시 교차 영향 분석

---


## 11. Contract-First AI Development Workflow

> **근거**: GitHub Spec-Driven Development (2025.09), DORA 2025 Report (TDD + AI), Anthropic Claude Code TDD Guide

### 11.1 개요

**인간이 "무엇을 원하는지"를 테스트(계약)로 먼저 정의하고, AI가 "어떻게 구현할지"를 반복적으로 수행한다.** 테스트가 통과하면 구현이 올바른 것이고, 실패하면 AI가 스스로 수정한다.

```
[1] 인간: API 계약 테스트 작성 (입력 → 기대 출력 → DB 상태 → Outbox 상태)
[2] 인간: ArchUnit 아키텍처 테스트 작성 (의존성 방향, 금지 import)
[3] AI:   ./gradlew test 통과할 때까지 구현 → 수정 → 반복
[4] 인간: 모든 테스트 통과 후 최종 리뷰 (계약이 보장하므로 구조만 확인)
```

### 11.2 API 계약 테스트 예시 (Identity BC)

```java
// 인간이 먼저 작성하는 계약 — AI는 이 테스트를 통과하도록 구현
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class RegisterUserContractTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @Autowired RestTestClient restClient;
    @Autowired DSLContext dsl;

    @Test
    void 회원가입_성공시_201_응답_및_DB_저장_및_이벤트_발행() {
        // 입력 계약
        // 필드 타입 힌트: name(String, 2-50자), email(String, 이메일 형식), password(String, 8자 이상)
        var response = restClient.post()
            .uri("/api/identity/users")
            .bodyValue(Map.of(
                "name", "홍길동",
                "email", "hong@test.com",
                "password", "secure123"
            ))
            .exchange()
            .expectStatus().isCreated()
            .expectBody(Map.class)
            .returnResult()
            .getResponseBody();

        // 출력 계약
        var userId = (String) response.get("userId");
        assertThat(userId).isNotBlank();
        assertThat(response.get("name")).isEqualTo("홍길동");
        assertThat(response.get("status")).isEqualTo("ACTIVE");

        // DB 상태 계약
        var dbRecord = dsl.selectFrom("users")
            .where(field("public_id").eq(userId))
            .fetchOne();
        assertThat(dbRecord).isNotNull();
        assertThat(dbRecord.get("email")).isEqualTo("hong@test.com");

        // Modulith event_publication 계약
        await().atMost(Duration.ofSeconds(5)).untilAsserted(() -> {
            var publications = dsl.selectFrom("event_publication")
                .where(field("event_type").like("%UserRegisteredEvent%"))
                .fetch();
            assertThat(publications).isNotEmpty();
        });
    }

    @Test
    void 이메일_중복시_409_응답() {
        restClient.post()
            .uri("/api/identity/users")
            .bodyValue(Map.of("name", "첫번째", "email", "dup@test.com", "password", "pass"))
            .exchange()
            .expectStatus().isCreated();

        restClient.post()
            .uri("/api/identity/users")
            .bodyValue(Map.of("name", "두번째", "email", "dup@test.com", "password", "pass"))
            .exchange()
            .expectStatus().isEqualTo(409);
    }
}
```

### 11.3 Claude Code에 전달하는 명령

```
이 테스트를 전부 통과하도록 Identity BC의 
User Aggregate, RegisterUserUseCase, UserPersistenceAdapter, UserController를 구현해.

규칙:
- Part 1-5 아키텍처 문서의 모든 규칙을 따라
- Spring Modulith Event Publication Registry를 사용해
- ./gradlew test 가 전부 통과할 때까지 반복해
```

### 11.4 ArchUnit 계약 (아키텍처 가드레일)

```java
// 인간이 먼저 작성 — AI가 이 테스트도 통과해야 함
class ArchitectureContractTest {

    @Test
    void Domain_모듈은_외부_의존이_없다() {
        classes().that().resideInAPackage("..identity.domain..")
            .should().onlyDependOnClassesThat()
            .resideInAnyPackage("java..", "..identity.domain..")
            .check(importedClasses);
    }

    @Test
    void Application_모듈은_Domain만_의존한다() {
        classes().that().resideInAPackage("..identity.application..")
            .should().onlyDependOnClassesThat()
            .resideInAnyPackage("java..", "..identity.domain..", "..identity.application..")
            .check(importedClasses);
    }

    @Test
    void Adapter_Input은_Domain을_직접_참조하지_않는다() {
        noClasses().that().resideInAPackage("..adapter.input..")
            .should().dependOnClassesThat()
            .resideInAPackage("..domain..")
            .check(importedClasses);
    }
}
```

### 11.5 워크플로우 요약

| 단계 | 수행자 | 산출물 |
|------|--------|--------|
| 1. API 계약 테스트 작성 | **인간** | E2E 테스트 (입력/출력/DB/이벤트 검증) |
| 2. ArchUnit 계약 작성 | **인간** | 아키텍처 가드레일 테스트 |
| 3. 구현 | **AI** | Domain → Application → Adapter → Configuration |
| 4. `./gradlew test` | **자동** | 실패 → AI가 수정 → 재실행 (반복) |
| 5. 최종 리뷰 | **인간** | 계약이 보장하므로 구조와 네이밍만 확인 |


---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v1.0** | **2026-04-08** | **초안. AI 스캐폴딩 템플릿, 자기검증 규칙, CLAUDE.md, ADR.** |
| **v1.1** | **2026-04-08** | **파트 번호·제목 변경. "AI Coding Playbook"으로 확정.** |
| **v1.2** | **2026-04-10** | **예제 도메인 Tenant→Identity BC(User). §10 Contract-First 워크플로우 신설.** |
| **v1.3** | **2026-04-10** | **§5 자기검증 마스터 체크리스트 확장. Part 7(AI Scaffold) 통합.** |
| **v1.4** | **2026-04-11** | **Part 번호 재배치 반영 (Part 8→Part 6). Part 참조 15건 갱신. UUIDv7 템플릿 수정. 목차 §10 추가.** |
| **v1.5** | **2026-04-12** | **§6 신설 — AI 에이전트 컨텍스트 3계층 구조(.claude/CLAUDE.md 원본 + AGENTS.md 래퍼 + rules + decisions + AI 자동 유지보수 워크플로우). §7 CLAUDE.md를 index.md 링크 방식으로 교체. §8 rules/index.md 인덱스 신설, paths 자동 로드 + 능동적 참조 지시문 추가. §9 MADR 4.0 전면 교체(NNNN 4자리, bare-minimal/full, docs/decisions/index.md, ADR-NNNN 참조 표기). 구 §9-10 → §10-11로 번호 조정.** |
