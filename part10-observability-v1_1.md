# [Part 10] Observability — 관측성 가이드

> OpenTelemetry, Grafana LGTM, 구조화 로깅, 메트릭, 헬스체크, 컨텍스트 전파

**Version: v1.1**

**"Hope is not a production strategy." — 운영 중인 시스템의 내부 상태를 로그, 트레이스, 메트릭으로 관측할 수 없다면, 장애는 발견이 아니라 고객 문의로 알게 된다.**

> **요구 수준 키워드**: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

> **범위**: 본 문서는 애플리케이션 수준의 관측성(Observability)에 집중한다. 인프라 수준 모니터링(노드, 네트워크)은 범위 외. DDD 규칙은 Part 1, 이벤트 흐름은 Part 5, CI 파이프라인은 Part 11에서 다룬다.

---

## 목차

1. [관측성이란](#1-관측성이란) — 3대 신호, 업계 표준
2. [OpenTelemetry — 프로토콜 표준](#2-opentelemetry--프로토콜-표준) — CNCF, OTLP, Spring Boot 4 통합
3. [백엔드 스택](#3-백엔드-스택) — Grafana LGTM vs ELK vs SaaS 비교
4. [Spring Boot 4 설정](#4-spring-boot-4-설정) — 의존성, application.yml, Docker Compose
5. [분산 트레이싱](#5-분산-트레이싱) — W3C Trace Context, 자동 계측, @Observed
6. [구조화된 로깅](#6-구조화된-로깅) — 네이티브 ECS, traceId 상관, PII 보호
7. [메트릭](#7-메트릭) — Micrometer, 비즈니스 메트릭, SLO
8. [헬스체크](#8-헬스체크) — Actuator, Kubernetes Probes, 커스텀 HealthIndicator
9. [컨텍스트 전파](#9-컨텍스트-전파) — ScopedValue, MDC, SecurityContext 공존
10. [헥사고날 아키텍처와의 관계](#10-헥사고날-아키텍처와의-관계) — 관측성 코드의 위치

---

## 1. 관측성이란

### 1.1 3대 신호 (Three Pillars)

| 신호 | 질문 | 예시 |
|------|------|------|
| **로그 (Logs)** | 무슨 일이 일어났는가? | `"User hong@test.com registered"` |
| **트레이스 (Traces)** | 요청이 어떤 경로로 흘렀는가? | Controller → Service → DB → EventPublisher (각 구간 소요 시간) |
| **메트릭 (Metrics)** | 얼마나, 얼마나 자주? | 요청 수, 응답 시간 P99, 에러율 |

세 신호가 **상관(correlation)**될 때 비로소 관측성이 달성된다. 로그에서 traceId를 클릭하면 트레이스로, 트레이스에서 메트릭 대시보드로 점프할 수 있어야 한다.

### 1.2 업계 표준 변천

| 시기 | 트레이싱 | 메트릭 | 로그 | 통합 |
|------|---------|--------|------|------|
| ~2018 | Zipkin, Jaeger (각자 프로토콜) | Prometheus, StatsD | ELK | 분리 |
| 2019-2023 | OpenTracing + OpenCensus → **OpenTelemetry** 합병 | Micrometer (Spring) | 구조화 JSON | 부분 통합 |
| **2024~** | **OpenTelemetry (CNCF 졸업)** | **Micrometer → OTLP export** | **OTLP 로그** | **완전 통합** |

**사실**: OpenTelemetry는 2024년 CNCF 졸업(Graduated) 프로젝트. Kubernetes, Prometheus와 동급. 업계 사실상 표준.

---

## 2. OpenTelemetry — 프로토콜 표준

### 2.1 왜 OpenTelemetry인가

| 특성 | 설명 |
|------|------|
| **벤더 중립** | OTLP 프로토콜로 어떤 백엔드든 교체 가능. 코드 변경 없음 |
| **단일 표준** | 메트릭, 트레이스, 로그를 하나의 SDK/프로토콜로 통합 |
| **CNCF 졸업** | Kubernetes급 거버넌스. 장기 지원 보장 |
| **자동 계측** | HTTP, JDBC, JMS 등 자동 계측. 코드 변경 최소 |

### 2.2 Spring Boot 4 통합 방식 비교

| 방식 | 설명 | Spring Boot 4 권장 |
|------|------|:---:|
| **`spring-boot-starter-opentelemetry`** | Spring 팀 공식. Micrometer → OTLP 자동 export | ✅ **권장** |
| OTel Java Agent (`-javaagent`) | 바이트코드 계측. 코드 변경 제로 | ❌ 버전 호환성 이슈 |
| OTel Spring Boot Starter (3rd-party) | `io.opentelemetry.instrumentation:opentelemetry-spring-boot-starter` | ❌ Boot 4 충돌 가능 |

**핵심 원칙**: "프로토콜(OTLP)이 중요하지, 라이브러리가 아니다." — Spring 공식 블로그 (Moritz Halbritter, 2025.11)

### 2.3 작동 구조

```
Application Code
    │
    ├── @Observed / ObservationRegistry ──→ Micrometer Observation API
    │                                           │
    │                                    ┌──────┼──────┐
    │                                    ▼      ▼      ▼
    │                                 Metrics Traces  Logs
    │                                    │      │      │
    └── spring-boot-starter-opentelemetry ──→ OTLP Export
                                                │
                                         ┌──────┼──────┐
                                         ▼      ▼      ▼
                                      Mimir   Tempo   Loki
                                         └──────┼──────┘
                                              Grafana
```

---

## 3. 백엔드 스택

### 3.1 업계 비교

| 스택 | 구성 | 비용 모델 | OTLP 지원 | 채택 추세 |
|------|------|----------|:---:|---------|
| **Grafana LGTM** | Loki + Grafana + Tempo + Mimir | 오픈소스. 오브젝트 스토리지 (S3/GCS) | ✅ | ★★★★ 급성장 |
| **ELK/EFK** | Elasticsearch + Logstash/Fluentd + Kibana | SSPL 라이선스. 인프라 비용 높음 | ✅ | ★★★ 유지 |
| **Datadog** | SaaS | 호스트/로그 볼륨 과금 | ✅ | ★★★ 기업 |
| **New Relic** | SaaS | 인제스트 볼륨 과금 | ✅ | ★★ |
| **AWS (X-Ray + CloudWatch)** | AWS 네이티브 | AWS 종속 | ✅ | ★★ AWS 전용 |

### 3.2 본 프로젝트 선택

| 환경 | 백엔드 | 근거 |
|------|--------|------|
| **개발** | **Grafana LGTM** (Docker Compose) | Spring Boot 4가 OTel 의존성 감지 시 자동 구성 |
| **운영** | 조직 선택 (OTLP 벤더 중립) | 애플리케이션 코드 변경 없이 백엔드 교체 |

> **사실**: Spring Boot 4의 Docker Compose 지원이 `spring-boot-starter-opentelemetry` 감지 시 Grafana LGTM 컨테이너를 자동 구성한다.

---

## 4. Spring Boot 4 설정

### 4.1 의존성

```kotlin
// boilerplate-boot-api/build.gradle.kts
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-opentelemetry")
    implementation("org.springframework.boot:spring-boot-starter-actuator")

    // 로그 상관 (traceId → 로그 자동 주입)
    implementation("io.opentelemetry.instrumentation:opentelemetry-logback-appender-1.0:2.21.0-alpha")
}
```

> **MUST**: `spring-boot-starter-opentelemetry` 사용. 3rd-party OTel 스타터 금지.

> **4.0.1+ 필수**: Spring Boot 4.0.0에서 로그 export에 Actuator 모듈이 필요한 버그가 있었다. **4.0.1 이상**을 사용한다.

### 4.2 application.yml

```yaml
spring:
  application:
    name: boilerplate

management:
  tracing:
    sampling:
      probability: 1.0   # 개발: 100%. 운영: 0.1 (10%) 권장
  otlp:
    metrics:
      export:
        url: http://localhost:4318/v1/metrics
    tracing:
      export:
        url: http://localhost:4318/v1/traces
    logging:
      export:
        url: http://localhost:4318/v1/logs

# 구조화된 로깅 — ECS 포맷
logging:
  structured:
    format:
      console: ecs
```

> Port `4318`은 OTLP HTTP 엔드포인트. gRPC는 `4317`.

### 4.3 Docker Compose (개발 환경)

```yaml
# docker/docker-compose.yml
services:
  postgres:
    image: postgres:17
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app

  # Grafana LGTM — All-in-One
  lgtm:
    image: grafana/otel-lgtm:latest
    ports:
      - "3000:3000"    # Grafana UI
      - "4317:4317"    # OTLP gRPC
      - "4318:4318"    # OTLP HTTP
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
```

> **Spring Boot 4 Docker Compose 자동 지원**: `spring-boot-docker-compose` 의존성 추가 시, `docker-compose.yml`의 LGTM 컨테이너를 자동 감지하여 OTLP 엔드포인트를 자동 설정한다.

---

## 5. 분산 트레이싱

### 5.1 W3C Trace Context

Spring Boot 4는 **W3C Trace Context** 표준을 기본 사용한다. HTTP 헤더 `traceparent`와 `tracestate`로 분산 트레이스를 자동 전파한다.

```
traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
```

### 5.2 자동 계측 (Zero Code)

`spring-boot-starter-opentelemetry` 추가만으로 자동 계측되는 항목:

| 대상 | 트레이스 | 메트릭 |
|------|:---:|:---:|
| Tomcat HTTP 요청 | ✅ | ✅ |
| RestClient / WebClient | ✅ | ✅ |
| JDBC (jOOQ 포함) | ✅ | ✅ |
| Spring Modulith 이벤트 | ✅ | — |
| Caffeine 캐시 | — | ✅ |

### 5.3 @Observed — 커스텀 계측

```java
// Application Service 또는 Domain Service에서는 사용하지 않는다 (D-1, A-1)
// Configuration 또는 Adapter 모듈에서만 사용

// boilerplate-identity-configuration
@Configuration
public class IdentityObservationConfig {

    @Bean
    public ObservationRegistryCustomizer<ObservationRegistry> customizer() {
        return registry -> registry.observationConfig()
            .observationHandler(new DefaultMeterObservationHandler(registry));
    }
}
```

> **MUST NOT**: `@Observed`를 Domain/Application 모듈에 사용하지 않는다. 이는 Micrometer 의존성이며 D-1(외부 의존 제로), A-1(domain만 의존) 위반이다. Configuration 또는 Adapter에서 AOP로 적용한다.

---

## 6. 구조화된 로깅

### 6.1 Spring Boot 네이티브 구조화 로깅

Spring Boot 3.4+에서 `logging.structured.format.console` 한 줄로 활성화.

```yaml
logging:
  structured:
    format:
      console: ecs    # Elastic Common Schema
```

출력 예시:
```json
{
  "@timestamp": "2026-04-12T10:30:45.123Z",
  "log": {"level": "INFO", "logger": "c.e.RegisterUserService"},
  "process": {"pid": 39599, "thread": {"name": "main"}},
  "service": {"name": "boilerplate"},
  "message": "User registered",
  "traceId": "0af7651916cd43dd8448eb211c80319c",
  "spanId": "b7ad6b7169203331",
  "ecs": {"version": "8.11"}
}
```

### 6.2 지원 포맷 비교

| 포맷 | 표준 | 호환 백엔드 | 본 프로젝트 |
|------|------|-----------|:---:|
| **ECS** | Elastic Common Schema | Loki, Elasticsearch, Datadog | ✅ 채택 |
| Logstash | 사실상 표준 | Logstash, Loki | — |
| GELF | Graylog Extended Log Format | Graylog | — |

> **ECS 채택 근거**: Grafana Loki와 Elasticsearch 모두 ECS를 지원한다. 백엔드 교체 시에도 로그 포맷 변경이 불필요.

### 6.3 traceId — 로그↔트레이스 상관

OTel 자동 계측이 MDC에 `traceId`, `spanId`를 자동 주입한다. 구조화된 로그에 이 필드가 포함되므로, Grafana에서 **로그 → 트레이스 → 메트릭** 점프가 가능하다.

### 6.4 PII 보호

> **규칙:**
> - MUST NOT: 로그에 PII(개인 식별 정보), 비밀번호, API 키를 기록한다.
> - MUST: 로그에는 ID 값만 기록한다. `toString()`에 민감 정보가 포함될 수 있으므로 객체 전체를 로깅하지 않는다.
> - MUST: Domain 모듈은 로깅 금지(D-3). 이벤트와 반환값으로 상태를 표현한다.

```java
// ❌ BAD
log.info("User registered: {}", user);  // toString()에 email, password 포함 가능

// ✅ GOOD
log.info("User registered: id={}", user.id().value());
```

> Domain 모듈은 로깅 금지(D-3). 이벤트와 반환값으로 상태를 표현한다. Adapter/Configuration에서만 로깅한다.

---

## 7. 메트릭

### 7.1 자동 수집 메트릭

Spring Boot Actuator + OTel 스타터가 자동 수집하는 메트릭:

| 카테고리 | 메트릭 예시 |
|---------|-----------|
| JVM | `jvm.memory.used`, `jvm.gc.pause`, `jvm.threads.live` |
| HTTP | `http.server.requests` (count, duration, status) |
| DB Connection Pool | `hikaricp.connections.active`, `hikaricp.connections.idle` |
| jOOQ | `jooq.query.duration` |

### 7.2 비즈니스 메트릭 — ObservationRegistry

```java
// boilerplate-identity-configuration — TX 프록시와 함께 적용
@Bean
public RegisterUserUseCase registerUserUseCase(..., ObservationRegistry registry) {
    var service = new RegisterUserService(loadPort, savePort, clock);
    // TX 프록시 + Observation 래핑
    return observed(txProxy(service, RegisterUserUseCase.class, txManager),
                    "identity.user.register", registry);
}
```

> Application Service 코드 자체에는 Micrometer 의존 없음. Configuration에서 AOP/프록시로 적용.

### 7.3 SLO 기반 알람

| SLI | SLO | 알람 조건 |
|-----|-----|----------|
| HTTP 응답 시간 P99 | < 500ms | P99 > 500ms 5분 연속 |
| HTTP 에러율 (5xx) | < 1% | 5xx > 1% 3분 연속 |
| Event Publication 미처리 | 0건 | completion_date IS NULL > 0 5분 초과 |

---

## 8. 헬스체크

### 8.1 Actuator 엔드포인트

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
  endpoint:
    health:
      show-details: when-authorized
      probes:
        enabled: true    # liveness + readiness 엔드포인트 활성화
```

### 8.2 Kubernetes Probes 매핑

| Probe | 엔드포인트 | 의미 |
|-------|----------|------|
| **Liveness** | `/actuator/health/liveness` | 앱이 살아 있는가? 실패 시 재시작 |
| **Readiness** | `/actuator/health/readiness` | 트래픽을 받을 준비가 되었는가? 실패 시 트래픽 차단 |
| **Startup** | `/actuator/health/liveness` | 앱이 시작 완료되었는가? 실패 시 대기 |

### 8.3 커스텀 HealthIndicator

모든 Outbound Adapter(DB, 외부 API, 캐시)에 대해 HealthIndicator를 구현한다.

```java
// boilerplate-identity-configuration
@Component
public class DatabaseHealthIndicator implements HealthIndicator {
    private final DSLContext dsl;

    @Override
    public Health health() {
        try {
            dsl.selectOne().fetch();
            return Health.up().build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

> **MUST**: Outbound Adapter별 HealthIndicator. DB, 캐시, 외부 API 각각 독립적으로 상태를 보고한다.

---

## 9. 컨텍스트 전파

### 9.1 3가지 전파 메커니즘

> **규칙:**
> - MUST: traceId/spanId는 OpenTelemetry가 MDC에 자동 주입한다. 별도 코드 불필요.
> - MUST: ScopedValue로 전파하는 데이터는 비즈니스 컨텍스트(userId, tenantId)에 한정한다.
> - MUST: SecurityContext는 Spring Security의 ThreadLocal을 유지한다. ScopedValue로 교체하지 않는다.

| 메커니즘 | 표준 | 범위 | 용도 |
|---------|------|------|------|
| **W3C Trace Context** | W3C 표준 | HTTP 헤더 (서비스 간) | 분산 트레이스 |
| **MDC** | SLF4J 사실상 표준 | 스레드/Virtual Thread 내 | 로그 컨텍스트 (traceId, spanId) |
| **ScopedValue** | Java 25 표준 API | JVM 내부 | 비즈니스 컨텍스트 전파 (userId, tenantId) |

### 9.2 ScopedValue와 Spring Security 공존

> **규칙:**
> - MUST: traceId는 OpenTelemetry가 MDC에 자동 주입한다. ScopedValue에 넣지 않는다.
> - MUST: userId, tenantId, permissions는 ScopedValue로 전파한다.
> - MUST: SecurityContext는 Spring Security의 ThreadLocal(SecurityContextHolder)을 유지한다.
> - MUST NOT: ScopedValue에 correlationId를 별도로 넣는다 (traceId가 대체).
> - MUST NOT: CompletableFuture, @Async 등 비구조적 비동기에서 ScopedValue를 사용한다 (바인딩 유실).

| 관심사 | 전파 수단 | 상태 |
|--------|----------|------|
| `traceId`, `spanId` | **MDC** (OTel 자동 주입) | Spring Boot 4 자동 |
| `userId`, `tenantId`, `permissions` | **ScopedValue** (Java 25) | Part 12 §5 정의 |
| `SecurityContext` | **SecurityContextHolder** (ThreadLocal) | Spring Security 7 기본 |

```
HTTP Request (traceparent 헤더)
    │
    ├── OTel: W3C Trace Context 파싱 → traceId, spanId → MDC 자동 주입
    ├── Controller: ScopedValue.where(CORRELATION_ID, uuid).run(...)
    │       → Application Service 통과 (ScopedValue 자동 전파)
    │       → Adapter에서 ScopedValue 읽기 → Outbox 컬럼 기록
    └── Spring Security: SecurityContextHolder → 인증 정보 전파
```

> **사실**: Spring Security 7에 ScopedValue 기반 `SecurityContextHolderStrategy`는 아직 없다. Boot 4에서 `spring.threads.virtual.enabled=true` 시 Virtual Thread 환경에서 SecurityContext를 자동 전파한다. ScopedValue 전환 시점은 Spring Security 로드맵을 모니터링한다.

### 9.3 traceId — Domain Event에 미포함

> **규칙:**
> - MUST: traceId는 Domain Event 페이로드에 포함하지 않는다. OpenTelemetry가 메시지 헤더로 자동 전파한다.
> - MUST: userId, tenantId는 Adapter가 메시지 헤더로 주입한다 (Part 12 §5.4 방안 B).
> - MUST NOT: Domain Event에 요청 컨텍스트(userId, tenantId, traceId)를 비즈니스 페이로드로 포함한다.

---

## 10. 헥사고날 아키텍처와의 관계

### 10.1 관측성 코드의 위치

> **규칙:**
> - MUST: 관측성 코드(로깅, 메트릭, 트레이싱)는 Configuration 또는 Adapter에서만 사용한다.
> - MUST: Domain의 관측은 Domain Event, 반환값, 예외, TX 프록시 래핑으로 수행한다.
> - MUST NOT: Domain 모듈에서 로깅/메트릭 코드를 사용한다 (D-1, D-3).
> - MUST NOT: Application 모듈에서 `@Observed`, Micrometer API를 사용한다 (A-1).

| 관측성 요소 | 위치 | 근거 |
|------------|------|------|
| `@Observed` / `ObservationRegistry` | **Configuration** | Micrometer 의존. D-1, A-1 위반 방지 |
| 구조화 로깅 설정 | **Configuration** (application.yml) | 인프라 설정 |
| HealthIndicator | **Configuration** 또는 **Adapter** | 외부 자원 상태 확인 |
| ScopedValue 바인딩 | **Adapter (In)** — Filter | 요청 진입점 |
| MDC | **자동** (OTel 자동 주입) | 코드 변경 없음 |
| Domain 모듈 | **사용 금지** | D-3 (로깅 금지), D-1 (외부 의존 제로) |
| Application 모듈 | **사용 금지** | A-1 (domain만 의존) |

### 10.2 Domain의 "관측" 방법

Domain에 로깅/메트릭 코드를 넣지 않으면서 Domain의 행위를 관측하는 방법:

| 방법 | 설명 |
|------|------|
| **Domain Event** | 비즈니스적으로 의미 있는 사건을 이벤트로 발행. Adapter에서 로깅/메트릭 수집 |
| **반환값** | UseCase의 Result DTO를 기반으로 Configuration에서 메트릭 기록 |
| **예외** | Domain Exception을 Adapter(ControllerAdvice)에서 로깅 + 메트릭 |
| **TX 프록시** | Configuration의 TX 프록시에 Observation 래핑 추가 |

---

## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 1 — 아키텍처 표준** | D-1(외부 의존 제로), D-3(로깅 금지), A-11(ScopedValue), §7(추적성) |
| **Part 4 — Spring Modulith & 프로젝트 인프라** | Docker Compose, application.yml |
| **Part 5 — CQRS** | 이벤트 흐름, CloudEvents 매핑, traceId 전파 |
| **Part 9 — Harness Engineering** | 5중 방어선, CI 통합 |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v0.1** | **2026-04-11** | **Placeholder. 구 Part 2 §9 내용 이관.** |
| **v1.0** | **2026-04-12** | **초안. [1] §1 관측성 정의 — 3대 신호, 업계 표준 변천(Zipkin/Jaeger→OTel). [2] §2 OpenTelemetry — CNCF 졸업, OTLP, Spring Boot 4 통합 방식 비교(공식 스타터 vs Agent vs 3rd-party). [3] §3 백엔드 스택 비교(Grafana LGTM/ELK/Datadog/AWS). [4] §4 Spring Boot 4 설정 — 의존성, application.yml(OTLP endpoints, ECS 로깅), Docker Compose(PostgreSQL + LGTM). [5] §5 분산 트레이싱 — W3C Trace Context, 자동 계측 대상, @Observed 위치 제약. [6] §6 구조화된 로깅 — 네이티브 ECS, traceId 상관, PII 보호. [7] §7 메트릭 — 자동 수집, 비즈니스 메트릭(ObservationRegistry), SLO 알람. [8] §8 헬스체크 — Actuator, K8s Probes, 커스텀 HealthIndicator. [9] §9 컨텍스트 전파 — ScopedValue/MDC/SecurityContext 공존, correlationId Domain Event 미포함 근거. [10] §10 헥사고날 관계 — 관측성 코드의 위치(Configuration/Adapter만), Domain "관측" 4가지 방법.** |
| **v1.1** | **2026-04-13** | **§6, §9, §10 MUST/MUST NOT 명시적 마킹 추가 (5건→22건). Part 12 정합 반영: §9.1 ScopedValue 용도를 비즈니스 컨텍스트(userId, tenantId)로 한정. §9.2 correlationId→traceId(OpenTelemetry) 대체, CompletableFuture/@Async MUST NOT. §9.3 Domain Event에 요청 컨텍스트 미포함(메시지 헤더 방안 B). §10.1 관측성 코드 위치 규칙 명시화. §6.4 PII 보호 규칙 보강.** |
