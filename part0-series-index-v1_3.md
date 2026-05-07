# [Part 0] Series Index — 순수주의 DDD/헥사고날/CQRS 가이드라인

> 시리즈 총목차, 기술 스택 전제, 문서 구조, 정본 매핑

**Version: v1.3**

---

## 요구 수준 키워드 (RFC 2119)

본 시리즈의 모든 문서에서 대문자로 표기된 MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

| 키워드 | 의미 | 위반 시 | 한국어 대응 |
|--------|------|--------|------------|
| **MUST** / REQUIRED | 절대적 요구사항 | 아키텍처 비준수 | 강제, 필수, 예외 없음 |
| **MUST NOT** / SHALL NOT | 절대적 금지 | 아키텍처 비준수 | 금지, 절대 금지 |
| **SHOULD** / RECOMMENDED | 강한 권장. 정당한 이유가 있으면 예외 가능 | ADR로 근거 기록 | 권장, 선호 |
| **SHOULD NOT** / NOT RECOMMENDED | 강한 비권장 | ADR로 근거 기록 | 비권장 |
| **MAY** / OPTIONAL | 선택 사항. 구현 자유 | — | 고려, 가능, 선택적 |

**코드 예시의 `❌ BAD` / `✅ GOOD`**: 안티패턴 vs 올바른 패턴의 시각적 대조. RFC 2119 심각도와 무관.

**AI 자기검증 규칙 (Part 6)**: `MUST:` / `MUST_NOT:` 접두사. AI가 기계적으로 파싱하는 이진 판단 규칙.

### 강제 수준 Tier

| Tier | 강제 수단 | 적용 규칙 예시 | 실패 시 |
|------|----------|--------------|--------|
| **Tier 1: CI 자동** | Gradle 의존성 검사 + ArchUnit | D-1, D-2, D-3, A-1, A-4, AD-1, AD-2 | 빌드 실패 |
| **Tier 2: AI 자기검증** | import 스캔, 패턴 매칭 (Part 6 §5) | D-4, D-6, D-8, D-13, D-14, A-2, A-3, A-6, A-7, A-9, A-10, AD-3, AD-5, AD-7 | AI 자동 수정 |
| **Tier 3: 사람 리뷰** | PR Checklist (Part 1 §10) | D-5, D-9, D-11, D-12, A-5, A-8, AD-4, AD-6 | 리뷰 반려 |

---

## 시리즈 개요

Java 25 + Spring Boot 4 환경에서 순수주의 DDD/헥사고날/CQRS 아키텍처를 적용하기 위한 엔지니어링 가이드라인 시리즈.

### 기술 스택 전제 조건

| 기술 | GA 출시일 | 최신 안정 버전 (2026.04) | 비고 |
|------|----------|------------------------|------|
| **Java 25 LTS** | 2025.09.16 | JDK 25 | ScopedValue, Flexible Constructor Bodies, Virtual Threads |
| **Java 26** | 2026.03.17 | JDK 26 (비LTS) | `UUID.ofEpochMillis()` UUIDv7 네이티브. 본 프로젝트는 Java 25 유지 |
| **Spring Boot 4** | 2025.11.20 | 4.0.5 | Spring Framework 7, BeanRegistrar, RestTestClient |
| **Spring Modulith 2.0** | 2025.11.21 | 2.0.1 | Event Publication Registry, runtime verification |

> **안정 버전 대안**: Java 25 / Spring Boot 4 도입이 시기상조인 프로젝트는 **Java 21 LTS + Spring Boot 3.4.x**로 시작. ScopedValue → ThreadLocal, BeanRegistrar → @Bean 수동 등록으로 대체 가능.

### 기술 스택 활용 기능

| 도입 버전 | 활용 기능 | 반영 Part |
|----------|----------|----------|
| **Java 16+** | `record` — VO, Command, Query, Domain Event | Part 1 D-6, A-10 |
| **Java 17+** | `sealed interface/class` — Event·Exception 그룹화 | Part 1 D-13 |
| **Java 21+** | Pattern Matching `switch` — sealed 핸들링 누락 방지 | Part 2 §9.9 |
| **Java 21+** | Virtual Threads — ScopedValue 근거 | Part 1 A-11 |
| **Java 25** | `ScopedValue` — 비즈니스 컨텍스트(userId, tenantId) 전파 | Part 1 §7, Part 12 §5 |
| **Java 25** | Flexible Constructor Bodies (JEP 513) | Entity/VO 생성자 |
| **Spring Boot 4** | `BeanRegistrar` — TX 프록시 일괄 등록 | Part 3 §7 |
| **Spring Boot 4** | `spring-boot-starter-opentelemetry` | Part 10 |
| **Spring Boot 4** | `RestTestClient` — E2E 테스트 | Part 1 §9 |
| **독립** | JSpecify `@Nullable`/`@NonNull` — Adapter/Config 전용 | Part 1 AD-6 |

> **Domain/Application 모듈의 순수성 원칙은 불변.** Java 언어 기능은 모든 모듈에서 사용 가능하지만, Spring/JSpecify 등은 Adapter/Configuration에서만 사용.

---

## 문서 구조

| 구분 | Part | 성격 |
|------|------|------|
| **표준** | Part 1 | "우리는 이렇게 한다" — 규칙, 규범, 프로젝트 구조 |
| **개념** | Part 2-5 | "이 기술/패턴은 이런 것이다" — 업계 비교 포함 |
| **자동화** | Part 6 | "AI가 어떻게 만드나" — AI 코딩 지시서 |
| **구현** | Part 7-8 | "코드와 테스트" — 레퍼런스 구현, 테스트 쿡북 |
| **도구** | Part 9 | "품질 검증" — 하네스 엔지니어링 |
| **운영** | Part 10-11 | "어떻게 관찰하고 배포하는가" |

### 읽는 순서

```
Part 1 (표준)
  ↓ "규칙을 알았으니 개념을 배우자"
Part 2 (DDD) → Part 3 (Hexagonal) → Part 4 (Modulith) → Part 5 (CQRS)
  ↓ "AI가 어떻게 만드는지 알자"
Part 6 (AI Coding Playbook)
  ↓ "완성된 코드와 테스트를 보자"
Part 7 (Reference Impl) → Part 8 (Testing Cookbook)
  ↓ "품질을 자동 검증하자"
Part 9 (Harness Engineering)
  ↓ "운영하자"
Part 10 (Observability) → Part 11 (CI/CD)
```

---

## 전체 Part 요약

### 표준 (Standards)

| Part | 제목 | 버전 | 상태 |
|------|------|------|------|
| **1** | **프로젝트 아키텍처 표준** | v1.3 | ✅ |

### 개념 (Concepts)

| Part | 제목 | 버전 | 상태 |
|------|------|------|------|
| **2** | **Domain-Driven Design** | v3.0 | ✅ |
| **3** | **Hexagonal Architecture** | v5.0 | ✅ |
| **4** | **Spring Modulith & 프로젝트 인프라** | v4.4 | ✅ |
| **5** | **CQRS** | v9.0 | ✅ |

### AI & 구현 (AI & Implementation)

| Part | 제목 | 버전 | 상태 |
|------|------|------|------|
| **6** | **AI Coding Playbook** | v1.4 | ✅ |
| **7** | **Reference Implementation** | v2.3 | ✅ |
| **8** | **Testing Cookbook** | v2.0 | ✅ |

### 검증 (Verification)

| Part | 제목 | 버전 | 상태 |
|------|------|------|------|
| **9** | **Harness Engineering** | v1.2 | ✅ |

### 운영 (Operations)

| Part | 제목 | 버전 | 상태 |
|------|------|------|------|
| **10** | **Observability Guide** | v1.0 | ✅ |
| **11** | **CI/CD Pipeline** | v1.0 | ✅ |

### 외부 참조

본 시리즈와 함께 사용하는 엔지니어링 가이드라인. **Claude Code 마켓플레이스 플러그인** 형태로 제공되며, 2개 리포지토리에서 독립 버전 관리.

#### ppzxc/engineering-guidelines

> `https://github.com/ppzxc/engineering-guidelines`

| 플러그인 | 스킬 | SKILL.md 경로 | 설명 |
|---------|------|-------------|------|
| **api** | `restful-guidelines` | `plugins/api/skills/restful-guidelines/SKILL.md` | RFC 9457 Problem Details, 페이지네이션, API Versioning, HTTP 상태 코드 |
| **dev** | `tidy` | `plugins/dev/skills/tidy/SKILL.md` | 코드 정리 |
| **docs** | `adr`, `madr` | `plugins/docs/skills/{name}/SKILL.md` | ADR 작성 |
| **git** | `clean`, `commit`, `issue`, `merge`, `pull-request`, `review` | `plugins/git/skills/{name}/SKILL.md` | Git 워크플로우 |
| **workflow** | `gemini-crosscheck` | `plugins/workflow/skills/gemini-crosscheck/SKILL.md` | Gemini 세컨드 오피니언 (Part 6 §9) |

#### ppzxc/java-plugins

> `https://github.com/ppzxc/java-plugins`

| 플러그인 | 스킬 | SKILL.md 경로 | 설명 |
|---------|------|-------------|------|
| **java** | `spring` | `plugins/java/skills/spring/SKILL.md` | Java 25 + Spring Boot 4 코딩 규약, Google Java Style |
| **java** | `coder` | `plugins/java/skills/coder/SKILL.md` | Clean Code, Refactoring 등 서적 통합 코딩 가이드 |
| **java** | `reviewer` | `plugins/java/skills/reviewer/SKILL.md` | 코드 리뷰 가이드 |
| **java** | `tester` | `plugins/java/skills/tester/SKILL.md` | 테스트 작성 가이드 |

#### obra/superpowers

> `https://github.com/obra/superpowers`

| 스킬 | SKILL.md 경로 | 설명 |
|------|-------------|------|
| **test-driven-development** | `skills/test-driven-development/SKILL.md` | TDD 워크플로우 (기본 활성화) |
| writing-plans | `skills/writing-plans/SKILL.md` | 계획 작성 |
| executing-plans | `skills/executing-plans/SKILL.md` | 계획 실행 |
| systematic-debugging | `skills/systematic-debugging/SKILL.md` | 체계적 디버깅 |
| verification-before-completion | `skills/verification-before-completion/SKILL.md` | 완료 전 검증 |
| subagent-driven-development | `skills/subagent-driven-development/SKILL.md` | 서브에이전트 기반 개발 |
| receiving-code-review | `skills/receiving-code-review/SKILL.md` | 코드 리뷰 수신 |

#### 본 시리즈와의 관계

| 스킬 | 적용 대상 모듈 | 참조하는 Part |
|------|-------------|-------------|
| `restful-guidelines` | `adapter-input-api` (Controller) | Part 3 §4 (Adapter 역할), Part 7 §3 (Controller 코드), Part 8 §6 (Controller 테스트) |
| `spring` | 전 모듈 (Adapter, Configuration) | Part 1 §4 (네이밍), Part 9 §5 (Spotless, Checkstyle) |
| `coder` | 전 모듈 (특히 Domain) | Part 2 (DDD 전술), Part 6 §5 (AI 자기검증) |
| `tester` | 전 모듈 | Part 8 (Testing Cookbook) |
| `reviewer` | 전 모듈 | Part 1 §10 (PR Review Checklist) |
| `gemini-crosscheck` | — | Part 6 §9 (Gemini 세컨드 오피니언) |

#### AI 에이전트 설정

```bash
# Claude Code 마켓플레이스에서 설치
claude plugin add ppzxc/engineering-guidelines
claude plugin add ppzxc/java-plugins
claude plugin add obra/superpowers
```

#### 기본 활성화 스킬

아래 스킬은 **모든 개발 세션에서 기본 활성화**한다.

| 스킬 | 플러그인 | 역할 |
|------|---------|------|
| `superpowers:test-driven-development` | `obra/superpowers` | TDD 워크플로우. 테스트 먼저 → 구현 → 리팩토링 |
| `dev:tidy` | `ppzxc/engineering-guidelines` | 코드 정리. 불필요한 import, 미사용 변수, 포맷 자동 정리 |

```bash
# 프로젝트 .claude/settings.json 또는 CLAUDE.md에서 기본 활성화
# superpowers:test-driven-development → Contract-First TDD (Part 6 §10, Part 8)
# dev:tidy → 커밋 전 코드 정리 (Part 9 §2 Lefthook pre-commit과 연계)
```

> **역할 분리**: 본 시리즈(Part 0-11)는 **"어떻게 설계하고 구현하는가"** (아키텍처). 외부 플러그인은 **"어떤 코딩 규약과 API 계약을 따르는가"** (컨벤션). 아키텍처가 컨벤션을 참조하지만, 컨벤션은 아키텍처에 독립적이다.

---

## 정본(Canonical) 매핑

여러 Part에 같은 내용이 등장할 때 정본 위치를 우선한다.

| 대상 | 정본 | 다른 Part에서의 역할 |
|------|------|-------------------|
| **규칙 35조 (D/A/AD/T)** | Part 1 §2 | Part 2-5: "Part 1 참조" |
| **15대 헌법** | Part 1 §2.5 | 규칙의 요약 매핑 |
| **네이밍 테이블 (22행)** | Part 1 §4 | — |
| **ID 타입 전략 + UUIDv7** | Part 1 §4 | Part 4: "Part 1 §4 참조" |
| **PR Review Checklist** | Part 1 §10 | — |
| **DomainEvent 인터페이스** | Part 2 §8 | Part 7: 구현체 |
| **용어 정의** | Part 2 §3 | Part 3/5 서두: 빠른 참조 |
| **User Aggregate 전체 코드** | Part 7 §1.9 | Part 2/3: 패턴 예시, Part 8: 테스트 |
| **AI 자기검증 마스터 체크리스트** | Part 6 §5 | Part 2-5: "Part 6 참조" |

---

## 각 Part 상세

### Part 1 — 프로젝트 아키텍처 표준 (v1.3)

> 모든 규칙이 이 한 곳에. "우리는 이렇게 한다."

| § | 내용 |
|---|------|
| 1 | 프로젝트 구조 (멀티 BC, boilerplate-{bc}-{layer} 네이밍) |
| 2 | 규칙 35조 (D-14 + A-11 + AD-7 + T-3) + 업계 분류 컬럼 + 15대 헌법 매핑 |
| 3 | ID 타입 전략 + UUIDv7 RFC 9562 |
| 4 | 네이밍 표준 (전체 22행 + Infra 접두어) |
| 5 | 검증 책임 분리 (5계층) |
| 6 | 예외 처리 원칙 |
| 7 | 추적성 원칙 (traceId=OpenTelemetry, ScopedValue=비즈니스 컨텍스트) |
| 8 | 개발 워크플로우 (Inside-Out + 기능 추가) |
| 9 | 테스트 (70/15/10/5) + 5중 방어선 |
| 10 | PR Review Checklist |
| 11 | 실용주의 vs 순수주의 비교 |

### Part 2 — Domain-Driven Design (v3.0)

> DDD 순수 개념. 원전 계보, 업계 리더 비교, 전략/전술, 안티패턴.

| § | 내용 |
|---|------|
| 1 | DDD 정의, 원전 계보 (Evans/Vernon/Khononov), 순수주의 철학 |
| 2 | 업계 리더 비교 — 전략/전술 각 입장 |
| 3 | 핵심 용어 사전 |
| 4 | 전략적 설계 (Domain, Subdomain, BC, Context Map) |
| 5 | 전술적 설계 (Entity, VO, Aggregate, Event, Service) |
| 6 | Aggregate 심화 (생명주기, 이벤트 수거) |
| 7 | Domain Event 심화 (메타데이터, 2단계 분리, 페이로드) |
| 8-10 | 용어 사전, 안티패턴 10종 BAD/GOOD, 판단 규칙 |

### Part 3 — Hexagonal Architecture (v5.0)

> 헥사고날 순수 개념. 원전, 유사 아키텍처 비교, Port/Adapter.

| § | 내용 |
|---|------|
| 1 | 헥사고날 원전 (Cockburn 2005), 보장하는 것 |
| 2 | 유사 아키텍처 비교 (Hexagonal vs Clean vs Onion) |
| 3 | 왜 DDD와 함께 사용하는가 |
| 4 | 멀티모듈 구조 표준 + 패키지 트리 + 의존성 매트릭스 |
| 5 | 계층별 통제 (Domain/App/Adapter/Config) + 코드 예시 |
| 6 | 매핑 전략 (4종, 업계 비교) |
| 7 | TX 관리 패턴 (Configuration 프록시, 업계 비교) |

### Part 4 — Spring Modulith & 프로젝트 인프라 (v4.4)

> Modulith 전용. 하이브리드 전략, 이벤트 발행/수신, 조립, 전환 경로.

| § | 내용 |
|---|------|
| 1-3 | Modulith 개요, Modulith vs 멀티모듈 비교, 하이브리드 전략 |
| 4 | 프로젝트 구조 & 모듈 등록 (settings.gradle.kts, 커스텀 module()) |
| 5 | 빌드 시스템 — build-logic (convention plugin) |
| 6 | 버전 카탈로그 (gradle/libs.versions.toml) |
| 7 | boilerplate-shared-event 모듈 (Published Language) |
| 8 | 이벤트 발행 & 수신 (EventTranslator, @ApplicationModuleListener) |
| 9 | boilerplate-boot-api 조립 (@Modulithic, application.yml) |
| 10 | 마이크로서비스 전환 경로 |

### Part 5 — CQRS (v9.0)

> CQRS 순수 개념. CQS 원전, Level, Command/Query, Outbox, 프레임워크 비교.

| § | 내용 |
|---|------|
| 1-2 | CQRS 원전 (Young/Meyer), Level 1-3, 업계 리더 비교 |
| 3 | 입력 계층 — Command/Query 분리, Self-Validation |
| 4 | 출력 계층 — 3분할 Port (Load/Save/Query) + Output Port 설계 원칙 |
| 5 | Query UseCase 경유 원칙 |
| 6 | 트랜잭션 경계 + 동시성 제어 (Optimistic Lock) |
| 7 | 이벤트 흐름 (Outbox, CloudEvents, 2단계 분리) |
| 8-10 | 네이밍 표준, 전체 흐름 다이어그램 |
| 11-12 | Outbox 패턴 비교, 업계 프레임워크 비교 (Axon/Eventuate/Marten) |

### Part 6 — AI Coding Playbook (v1.4)

> AI 코딩 에이전트의 설정, 지시, 자기검증 실행 지침서.

| § | 내용 |
|---|------|
| 1-3 | 신규 프로젝트/Aggregate/UseCase 생성 템플릿 |
| 4 | Aggregate 추가 체크리스트 22단계 |
| 5 | AI 자기검증 — 통합 마스터 체크리스트 |
| 6 | CLAUDE.md 작성 가이드 |
| 7 | .claude/rules/* 파일 구조 |
| 8 | MADR ADR 템플릿 + 확정 ADR |
| 9 | Gemini crosscheck 스킬 |
| 10 | Contract-First AI Development Workflow |

### Part 7 — Reference Implementation (v2.3)

> Identity/Notification/Audit 3개 BC의 전체 동작 코드. "모범답안."

| § | 내용 |
|---|------|
| 1 | Identity BC — Domain (VO, Aggregate, Event, Exception) |
| 2 | Identity BC — Application (Port, Command, Service) |
| 3 | Identity BC — Adapter (Persistence, Controller) |
| 4 | Identity BC — Configuration (EventTranslator, TX 프록시) |
| 5 | boilerplate-shared-event — Integration Event |
| 6 | Notification BC |
| 7 | Audit BC |
| 8 | Flyway DDL |

### Part 8 — Testing Cookbook (v2.0)

> Part 7 코드의 계층별 테스트. "모범답안의 시험지."

| § | 내용 |
|---|------|
| 1 | 테스트 전략 & 원칙 — 피라미드, 비율, 글로벌 안티패턴 |
| 2-3 | Domain 테스트 + Property-Based Testing (jqwik) |
| 4-5 | Application 테스트 — Mock Port + In-Memory Adapter |
| 6-8 | Adapter Input 테스트 — API(@WebMvcTest), Event(@ApplicationModuleTest), WS |
| 9-10 | Adapter Output 테스트 — Persist(Testcontainers), External(WireMock) |
| 11-12 | Configuration(TX/EventTranslator) + Modulith 모듈(verify, PublishedEvents) |
| 13-14 | E2E + Contract Test (Spring Cloud Contract) |
| 15 | AI 테스트 생성 지침 — 마스터 체크리스트, 안티패턴, 12단계 생성 순서

### Part 9 — Harness Engineering (v1.2)

> 코드 품질 검증 인프라. "시험장, 채점 시스템, 감독관."

| § | 내용 |
|---|------|
| 1 | 5중 방어선 아키텍처 (방어선 0: Lefthook ~ 방어선 4: CI) |
| 2 | 로컬 Git Hooks — Lefthook (pre-commit, pre-push) |
| 3 | 테스트 하네스 — Base Test, Testcontainers Singleton, Fixture |
| 4 | 아키텍처 하네스 — ArchUnit 규칙 코드 전체 |
| 5 | 품질 하네스 — Checkstyle, Spotless(Google), OpenRewrite, Error Prone + NullAway |
| 6 | 커버리지 & Mutation — JaCoCo 80% + PIT |
| 7 | AI Eval 하네스 — promptfoo, LLM-as-Judge |
| 8 | CI 통합 — GitHub Actions 5단계 게이트 |

### Part 10 — Observability Guide (v1.0)

> 관측성, 메트릭, 추적, ScopedValue/SecurityContext 공존.

| § | 내용 |
|---|------|
| 1 | 관측성 정의 — 3대 신호, 업계 표준 변천 |
| 2 | OpenTelemetry — CNCF, OTLP, Spring Boot 4 통합 |
| 3 | 백엔드 스택 — Grafana LGTM vs ELK vs SaaS |
| 4 | Spring Boot 4 설정 — 의존성, yml, Docker Compose |
| 5 | 분산 트레이싱 — W3C Trace Context, @Observed |
| 6 | 구조화된 로깅 — 네이티브 ECS, PII 보호 |
| 7 | 메트릭 — Micrometer, SLO 알람 |
| 8 | 헬스체크 — Actuator, K8s Probes |
| 9 | 컨텍스트 전파 — ScopedValue/MDC/SecurityContext |
| 10 | 헥사고날 관계 — 관측성 코드의 위치

### Part 11 — CI/CD Pipeline (v1.0)

| § | 내용 |
|---|------|
| 1 | CI vs CD 경계 — Part 9와의 관계 |
| 2 | CI 파이프라인 — GitHub Actions 5단계 Gate |
| 3 | 컨테이너 이미지 — Jib vs Buildpacks vs Dockerfile |
| 4 | 보안 스캐닝 — OWASP Dependency Check, CycloneDX SBOM |
| 5 | 배포 전략 — Rolling / Blue-Green / Canary, Flyway DDL |
| 6 | 환경 관리 — local / dev / staging / production |
| 7 | 릴리스 관리 — Semantic Versioning, Git 태깅

### Part 12 — Security & Authorization (v0.1)

| § | 내용 |
|---|------|
| 1 | BC별 인가 배치 — Identity BC(Domain) vs 다른 BC(Output Port) |
| 2 | Permission 모델 — OAuth2 Scope ≈ Role, resource:scope ≈ Permission |
| 3 | Domain 모델 — User, Role, Client, Permission, OAuthScope |
| 4 | 토큰 발급 — 교집합 원칙, GrantType 분기, 토큰 비대화 방어, 외부 RS 갱신 |
| 5 | ScopedValue 컨텍스트 전파 — RequestContext, 비동기 경계, DomainEvent 헤더 |
| 6 | Resource Server 인가 판단 — 2단계(Scope→Permission), Policy Port |
| 7 | 업계 표준 비교 — IDP별 모델, DDD 인가 배치, ABAC 라이브러리 |


## 문서 간 관계도

```
Part 1 (표준 — 규칙 35조, 네이밍, 테스트, PR)
  ↓ 규칙의 개념적 근거
Part 2 (DDD) + Part 3 (Hexagonal) + Part 4 (Modulith) + Part 5 (CQRS)
  ↓ 보안/인가 설계
Part 12 (Security & Authorization)  ←── Part 2 (Domain Event), Part 10 (ScopedValue)
  ↓ AI가 코드 생성
Part 6 (AI Playbook — 템플릿, 체크리스트, 자기검증)
  ↓ 모범답안과 비교
Part 7 (Reference Impl)  ←── Part 1 (Gradle/Flyway)
  ↓ 테스트 작성
Part 8 (Testing Cookbook)  ←── Part 9 §2 (테스트 하네스)
  ↓ 품질 검증
Part 9 (Harness)  ←── Part 9 §3 (ArchUnit) + §5 (AI Eval)
  ↓ 운영
Part 10 (Observability) + Part 11 (CI/CD) ←── Part 9 §6 (CI 통합)
```

---

## 파트 번호 이력

| 현재 Part | 이전 Part | 변경 이유 |
|----------|----------|----------|
| **1 프로젝트 아키텍처 표준** | (신설) | 구 Part 1-3 공통 규칙 통합 |
| **2 DDD** | 1 | 순수 DDD 개념 분리 |
| **3 Hexagonal** | 2 | 순수 헥사고날 개념 분리 |
| **4 Spring Modulith** | 4 | Modulith 전용 |
| **5 CQRS** | 3 | CQRS 전용 |
| **6 AI Coding Playbook** | 9 → 8 → 6 | AI 지시서를 개념(Part 5) 바로 뒤로 배치 |
| **7 Reference Implementation** | 5 → 6 → 7 | 코드 모범답안 |
| **8 Testing Cookbook** | (신설) | Part 7 코드의 계층별 테스트 |
| **9 Harness Engineering** | 7 → 8 → 9 | 품질 검증 인프라 |
| **10 Observability** | 9 → 10 | 관측성 |
| **11 CI/CD Pipeline** | 10 → 11 | 빌드/배포 |

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v0.1~v0.6** | **2026-04-08~10** | **(구) 이론(Part 1-3)/실무(Part 4-8)/운영(Part 9-10) 구조. 상세 이력 생략.** |
| **v1.0** | **2026-04-11** | **전면 재작성. [1] 신 Part 1(프로젝트 아키텍처 표준) 신설 — 구 Part 1-3의 공통 규칙/규범 통합. [2] Part 2-5 순수 개념 분리: DDD/Hexagonal/Modulith/CQRS. [3] Modulith(Part 4)를 CQRS(Part 5) 앞에 배치. [4] 구 Part 5-10 → 신 Part 6-11로 +1 이동. [5] Part 10 Observability v0.1 placeholder 반영. [6] 정본 매핑 테이블을 신규 Part 번호로 전면 갱신. [7] 기술 스택에 Java 26 UUIDv7 네이티브 안내 추가 (프로젝트는 Java 25 유지). [8] 읽는 순서 다이어그램 재작성: 표준→개념→구현→도구→운영.** |
| **v1.1** | **2026-04-12** | **실제 프로젝트 기준 전파 갱신. [1] 버전 테이블: Part 1 v1.2, Part 4 v4.2, Part 6 v1.4, Part 8 v1.1, Part 9 v1.2. [2] Part 1 상세: 17모듈 3BC → 8모듈 단일BC. [3] Part 4 상세: §4-6 신설 반영 (settings/linecorp/libs.versions.toml). [4] Part 9 상세: 5중 방어선, Lefthook/JaCoCo/Checkstyle/OpenRewrite 반영.** |
| **v1.3** | **2026-05-07** | **Part 4 build-logic 전환 반영. [1] L112 Part 4 버전 셀 v4.2 → v4.4 (stale 일괄 정정). [2] L283 Part 4 절 헤더 v4.2 → v4.4. [3] L291 §5 TOC linecorp recipe → build-logic.** |
