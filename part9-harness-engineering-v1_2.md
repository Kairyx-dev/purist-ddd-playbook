# [Part 9] Harness Engineering — 테스트·품질·아키텍처 검증 인프라

> 5중 방어선, 테스트 하네스, ArchUnit, Checkstyle, Spotless, OpenRewrite, JaCoCo, PIT, Lefthook, AI Eval, CI 통합

**Version: v1.2**

**"테스트는 Part 8이 정의한다. 이 문서는 테스트가 실행될 인프라와, 코드 품질을 자동 검증할 도구 체인을 정의한다."**

> **요구 수준 키워드**: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

> **Part 8과의 경계**: Part 8(Testing Cookbook)은 "무엇을 테스트하고 어떻게 작성하는가"를 다룬다. 본 문서(Part 9)는 "테스트와 품질 검증이 실행되는 인프라와 도구"를 다룬다.

---

## 목차

1. [5중 방어선 아키텍처](#1-5중-방어선-아키텍처) — 전체 그림, 게이트 흐름
2. [로컬 Git Hooks — Lefthook](#2-로컬-git-hooks--lefthook) — pre-commit, pre-push
3. [테스트 하네스](#3-테스트-하네스) — Base Test, Testcontainers Singleton, DB 클린업, Clock 제어, Fixture
4. [아키텍처 하네스](#4-아키텍처-하네스) — ArchUnit 규칙 코드 전체
5. [품질 하네스](#5-품질-하네스) — Checkstyle, Spotless(Google Java Format), OpenRewrite, Error Prone + NullAway
6. [커버리지 & Mutation](#6-커버리지--mutation) — JaCoCo 80% 게이트 + PIT
7. [AI Eval 하네스](#7-ai-eval-하네스) — promptfoo, LLM-as-Judge, Golden Dataset
8. [CI 통합](#8-ci-통합) — GitHub Actions, 게이트 순서

---

## 1. 5중 방어선 아키텍처

### 1.1 전체 그림

Part 1 §9.2의 방어선을 확장하여 **5중 방어선**을 구성한다.

```
[방어선 0] 로컬 Git Hooks — Lefthook
  │  pre-commit: Spotless + Checkstyle → 포맷/네이밍 위반 커밋 차단
  │  pre-push: 단위 테스트 + ArchUnit → 테스트 실패 푸시 차단
  ↓  실패 시: 커밋/푸시 거부 (즉각, 로컬)
[방어선 1] 컴파일 타임 — Gradle 멀티모듈
  │  domain의 dependencies {} 비어 있음 → Spring/jOOQ import 자체 불가
  │  adapter-input은 domain 의존 없음 → Domain 직접 참조 불가
  ↓  실패 시: 빌드 실패 (즉각)
[방어선 2] 정적 분석 — Error Prone + NullAway + Spotless + Checkstyle + OpenRewrite
  │  컴파일러 플러그인 수준 버그/null 검출, 포맷 강제, 네이밍/패턴 강제, 자동 리팩토링
  ↓  실패 시: 빌드 실패 (즉각)
[방어선 3] 테스트 타임 — ArchUnit + JUnit + JaCoCo 80% 게이트
  │  모듈 내부 패키지 의존 방향, 금지 패턴, 행위 검증, 라인 커버리지 임계치
  ↓  실패 시: 테스트 실패
[방어선 4] CI 게이트 — PIT Mutation + AI Eval
  │  테스트 품질(변이 사살률), AI 생성 코드 품질, 임계치 미달 시 PR 차단
  ↓  실패 시: PR 머지 차단
```

### 1.2 규칙-방어선 매핑

| 규칙 (Part 1 §2) | 방어선 | 수단 |
|-------------------|--------|------|
| D-1 (외부 의존 제로) | 1 | Gradle: `dependencies {}` 비어 있음 |
| D-2 (프레임워크 어노테이션 금지) | 1+4 | Gradle + ArchUnit |
| D-3 (로깅 금지) | 1+4 | Gradle + ArchUnit import 검사 |
| D-4 (시스템 시계 금지) | 2+4 | Checkstyle(`Instant.now()`) + ArchUnit |
| D-12 (금지 접미사) | 2 | Checkstyle: `*Handler`, `*Processor` 등 자동 차단 |
| A-1 (domain만 의존) | 1 | Gradle |
| A-4 (@Transactional 금지) | 1+4 | Gradle + ArchUnit |
| AD-1 (Adapter→Domain 금지) | 1 | Gradle |
| AD-2 (Adapter 간 참조 금지) | 1 | Gradle |
| D-6 (VO는 record) | 4 | ArchUnit: `DescribedPredicate` |
| D-8 (create/reconstitute) | 4 | ArchUnit: public 생성자 금지 |
| D-13 (sealed 그룹화) | 4 | ArchUnit: DomainEvent 구현체 검사 |
| 코드 포맷 | 0+2 | Lefthook(pre-commit) + Spotless(Google Java Format) |
| 커버리지 80% | 3 | JaCoCo `coverage-gate` 라벨 |
| 변이 사살률 | 4 | PIT mutation score |

---

## 2. 로컬 Git Hooks — Lefthook

### 2.1 개요

Lefthook은 **Git hooks 관리자**이다. CI(원격) 전에 **로컬에서** 품질 검사를 실행하여, 위반 코드가 커밋/푸시되기 전에 차단한다. Go 바이너리로 Node.js 의존 없음.

### 2.2 Gradle 플러그인

```kotlin
// build.gradle.kts
plugins {
    alias(libs.plugins.com.fizzpod.lefthook)
}
```

`./gradlew lefthookInstall`로 Git hooks 자동 설치. `git clone` → `./gradlew build` 한 번이면 hooks 활성화.

### 2.3 lefthook.yml

```yaml
# lefthook.yml
pre-commit:
  jobs:
    - name: spotless-check
      run: ./gradlew spotlessCheck
    - name: checkstyle
      glob: "*.java"
      run: ./gradlew checkstyleMain

pre-push:
  jobs:
    - name: unit-tests
      run: ./gradlew test -x :*:adapter-*:test -x :*:configuration:test
    - name: archunit
      run: ./gradlew test --tests "*ArchitectureTest*"
```

### 2.4 피드백 루프 비교

| 시점 | Lefthook 없이 | Lefthook 있을 때 |
|------|-------------|----------------|
| 포맷 위반 | CI 실패 (수 분 후) | **pre-commit 차단** (수 초) |
| 네이밍 위반 | CI 실패 (수 분 후) | **pre-commit 차단** (수 초) |
| 테스트 실패 | CI 실패 (수 분 후) | **pre-push 차단** (수 십 초) |

> **SHOULD**: `lefthook.yml`은 리포지토리에 버전 관리. 팀 전원 동일 hooks. 로컬 오버라이드가 필요하면 `lefthook-local.yml`(gitignore).

---

## 3. 테스트 하네스

> 테스트가 실행되는 기반 인프라. Part 8은 이 하네스 위에서 테스트를 작성한다.

### 3.1 Base Test — Domain

Domain 테스트의 공통 기반. **Spring Context 절대 금지.**

```java
// test-support/src/main/java/.../DomainTestBase.java
public abstract class DomainTestBase {

    protected static final Instant NOW = Instant.parse("2026-01-15T10:00:00Z");
    protected static final Instant LATER = NOW.plusHours(1);

    /** 테스트용 고정 UUIDv7 — 시간순 정렬 보장 */
    protected static UUID fixedUuidV7(long epochMillis) {
        long msb = (epochMillis << 16) | 0x7000L | 0x0001L;
        long lsb = 0x8000000000000001L;
        return new UUID(msb, lsb);
    }
}
```

### 3.2 Base Test — Adapter (Testcontainers Singleton)

모든 Adapter 통합 테스트가 공유하는 **단일 PostgreSQL 컨테이너**.

```java
// test-support/src/main/java/.../AdapterTestBase.java
@SpringBootTest
@Testcontainers
public abstract class AdapterTestBase {

    @Container
    static final PostgreSQLContainer<?> POSTGRES = new PostgreSQLContainer<>("postgres:17")
        .withDatabaseName("app")
        .withUsername("app")
        .withPassword("app")
        .withCommand(
            "--character-set-server=utf8mb4",
            "--collation-server=utf8mb4_unicode_ci",
            "--default-time-zone=+00:00"
        );

    @DynamicPropertySource
    static void overrideProps(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", POSTGRES::getJdbcUrl);
        registry.add("spring.datasource.username", POSTGRES::getUsername);
        registry.add("spring.datasource.password", POSTGRES::getPassword);
    }
}
```

> **Singleton 패턴**: `@Container` + `static`으로 테스트 클래스 간 컨테이너 재사용. 전체 Adapter 테스트 스위트가 하나의 PostgreSQL 인스턴스를 공유한다.

### 3.3 DB 클린업

테스트 격리를 위해 **각 테스트 메서드 전에 데이터를 초기화**.

```java
// AdapterTestBase에 추가
@Autowired DSLContext dsl;

@BeforeEach
void cleanDatabase() {
    // FK 비활성화 → TRUNCATE → FK 재활성화
    dsl.execute("SET FOREIGN_KEY_CHECKS = 0");
    dsl.meta().getTables().stream()
        .filter(t -> !t.getName().equals("flyway_schema_history"))
        .filter(t -> !t.getName().equals("event_publication"))
        .forEach(t -> dsl.truncate(t).execute());
    dsl.execute("SET FOREIGN_KEY_CHECKS = 1");
    // event_publication은 completion_date IS NOT NULL인 것만 삭제
    dsl.deleteFrom(table("event_publication"))
        .where(field("completion_date").isNotNull())
        .execute();
}
```

### 3.4 Clock 제어

Domain은 `Instant.now()` 금지(D-4). 테스트에서는 Application이 주입하는 `Clock`을 고정.

```java
// Configuration에서
@Bean Clock clock() { return Clock.systemUTC(); }

// 테스트에서
@Bean Clock clock() { return Clock.fixed(Instant.parse("2026-01-15T10:00:00Z"), ZoneOffset.UTC); }
```

### 3.5 Fixture Factory

```java
// test-support/.../UserFixture.java
public final class UserFixture {
    private UserFixture() {}

    public static User activeUser() {
        return User.create(
            new UserName("홍길동"),
            new Email("hong@test.com"),
            Instant.parse("2026-01-15T10:00:00Z")
        );
    }

    public static User suspendedUser() {
        var user = activeUser();
        user.suspend(Instant.parse("2026-01-15T11:00:00Z"));
        return user;
    }
}
```

### 3.6 application-test.yml

```yaml
spring:
  modulith:
    events:
      jdbc-schema-initialization.enabled: true
      completion-mode: delete
    republish-outstanding-events-on-restart: false  # 테스트에서 재발행 금지
  jooq:
    sql-dialect: POSTGRES
logging:
  level:
    org.jooq.tools.LoggerListener: DEBUG  # SQL 로깅
    org.springframework.modulith: DEBUG
```

### 3.7 test-support 모듈

```kotlin
// test-support/build.gradle.kts
dependencies {
    api(libs.junit.jupiter)
    api(libs.assertj.core)
    api(libs.mockito.core)
    api(libs.testcontainers.postgresql)
    api(libs.awaitility)
    api(project(":boilerplate-identity-domain"))  // Fixture에서 사용
}
```

> **MUST**: 모든 BC의 테스트는 `test-support` 모듈을 `testImplementation`으로 의존. 하네스 코드 중복 금지.

---

## 4. 아키텍처 하네스

> **정본**. ArchUnit 규칙 코드, 규칙-방어선 매핑, Gradle 설정 모두 이 섹션에 위치한다. Part 8 §6에서 참조한다.

### 4.1 Gradle 설정

```kotlin
// test-support/build.gradle.kts
dependencies {
    api("com.tngtech.archunit:archunit-junit5:1.3.0")
}
```

### 4.2 Domain 계층 규칙

```java
@AnalyzeClasses(packages = "io.github.ppzxc.boilerplate.domain")
class DomainArchitectureTest {

    @ArchTest
    static final ArchRule domain_must_not_depend_on_spring =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAPackage("org.springframework..");

    @ArchTest
    static final ArchRule domain_must_not_depend_on_jooq =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAPackage("org.jooq..");

    @ArchTest
    static final ArchRule domain_must_not_depend_on_jackson =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAPackage("com.fasterxml..");

    @ArchTest
    static final ArchRule domain_must_not_depend_on_logging =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("org.slf4j..", "org.apache.logging..");

    @ArchTest
    static final ArchRule domain_must_not_depend_on_jakarta =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAPackage("jakarta..");

    @ArchTest
    static final ArchRule domain_must_not_call_instant_now =
        noClasses().that().resideInAPackage("..domain..")
            .should().callMethod(Instant.class, "now")
            .orShould().callMethod(Instant.class, "now", Clock.class);
}
```

### 4.3 Application 계층 규칙

```java
@AnalyzeClasses(packages = "io.github.ppzxc.boilerplate.application")
class ApplicationArchitectureTest {

    @ArchTest
    static final ArchRule application_must_not_depend_on_spring =
        noClasses().that().resideInAPackage("..application..")
            .should().dependOnClassesThat()
            .resideInAPackage("org.springframework..");

    @ArchTest
    static final ArchRule application_must_not_depend_on_jooq =
        noClasses().that().resideInAPackage("..application..")
            .should().dependOnClassesThat()
            .resideInAPackage("org.jooq..");

    @ArchTest
    static final ArchRule application_must_only_depend_on_domain =
        classes().that().resideInAPackage("..application..")
            .should().onlyDependOnClassesThat()
            .resideInAnyPackage(
                "java..", "..application..", "..domain.."
            );

    @ArchTest
    static final ArchRule application_must_not_use_transactional =
        noClasses().that().resideInAPackage("..application..")
            .should().beAnnotatedWith("org.springframework.transaction.annotation.Transactional")
            .because("@Transactional은 Configuration에서 프록시로 적용 (A-4)");
}
```

### 4.4 Adapter 계층 규칙

```java
@AnalyzeClasses(packages = "io.github.ppzxc.boilerplate")
class AdapterArchitectureTest {

    @ArchTest
    static final ArchRule adapter_input_must_not_access_domain =
        noClasses().that().resideInAPackage("..adapter.input..")
            .should().dependOnClassesThat()
            .resideInAPackage("..domain..");

    @ArchTest
    static final ArchRule adapters_must_not_depend_on_each_other =
        noClasses().that().resideInAPackage("..adapter.input..")
            .should().dependOnClassesThat()
            .resideInAPackage("..adapter.output..");

    @ArchTest
    static final ArchRule no_cycles =
        slices().matching("..boilerplate.(*)..")
            .should().beFreeOfCycles();
}
```

### 4.5 DDD 패턴 규칙

```java
class DddPatternTest {

    @ArchTest
    static final ArchRule aggregate_root_must_have_private_constructor =
        constructors().that().areDeclaredInClassesThat()
            .resideInAPackage("..domain.model..")
            .and().areDeclaredInClassesThat().areNotRecords()
            .should().bePrivate()
            .because("Aggregate Root는 create()/reconstitute() 팩토리만 사용 (D-8)");

    @ArchTest
    static final ArchRule value_objects_must_be_records =
        classes().that().resideInAPackage("..domain.model..")
            .and().haveSimpleNameEndingWith("Id")
            .should().beRecords()
            .because("VO는 record 강제 (D-6)");

    @ArchTest
    static final ArchRule domain_events_must_be_records =
        classes().that().resideInAPackage("..domain.event..")
            .and().implement(DomainEvent.class)
            .should().beRecords()
            .because("Domain Event는 불변 record");
}
```

---

## 5. 품질 하네스

### 5.1 Checkstyle — 네이밍 + 금지 패턴

ArchUnit이 테스트 시점에 검증하는 것과 달리, Checkstyle은 `./gradlew checkstyleMain` 단계에서 네이밍/패턴 위반을 즉시 검출한다.

```kotlin
// build-logic/conventions/src/main/kotlin/java-conventions.gradle.kts 내부
plugins { checkstyle }
configure<CheckstyleExtension> {
    toolVersion = versionCatalog.findVersion("com-puppycrawl-tools-checkstyle")
        .get().requiredVersion
    configFile = rootProject.file("config/checkstyle/checkstyle.xml")
    isIgnoreFailures = false
    maxErrors = 0        // 에러 1건이라도 빌드 실패
    maxWarnings = 100
}
```

> **MUST**: `maxErrors = 0`. Checkstyle 에러는 예외 없이 빌드를 실패시킨다.

### 5.2 Spotless — Google Java Format

**MUST**: 코드 포맷터는 **Google Java Format**을 사용한다.

```kotlin
// build-logic/conventions/src/main/kotlin/java-conventions.gradle.kts 내부
plugins { alias(libs.plugins.com.diffplug.spotless) }
configure<SpotlessExtension> {
    java {
        googleJavaFormat(
            versionCatalog.findVersion("com-google-googlejavaformat").get().requiredVersion
        )
        targetExclude("**/build/generated/**", "**/build/generated-sources/**")
    }
}
```

> **MUST**: `./gradlew spotlessCheck`는 CI 첫 번째 게이트. 포맷 불일치 시 빌드 실패. `./gradlew spotlessApply`로 자동 수정.

### 5.3 OpenRewrite — 자동 코드 리팩토링

OpenRewrite는 감지만 하는 게 아니라 **자동으로 수정**하는 코드 리팩토링 엔진이다.

```kotlin
// build-logic/conventions/src/main/kotlin/java-conventions.gradle.kts 내부
plugins { alias(libs.plugins.org.openrewrite.rewrite) }
configure<RewriteExtension> {
    configFile = rootProject.file("rewrite.yml")
    activeRecipe("io.github.ppzxc.boilerplate.CodeQuality")
}
dependencies {
    add("rewrite", libs.org.openrewrite.recipe.static.analysis)
    add("rewrite", libs.org.openrewrite.recipe.migrate.java)
    add("rewrite", libs.org.openrewrite.recipe.spring)
}
```

| 레시피 | 역할 | 예시 |
|--------|------|------|
| `static-analysis` | 일반 코드 품질 | 불필요 import 제거, `final` 추가, 빈 블록 제거 |
| `migrate-java` | Java 버전 마이그레이션 | Java 25 API 활용, deprecated API 교체 |
| `spring` | Spring 마이그레이션 | Spring Boot 4 API 변경 자동 적용 |

실행: `./gradlew rewriteDryRun`(미리보기) → `./gradlew rewriteRun`(자동 수정).

### 5.4 Error Prone + NullAway

Error Prone은 Google의 Java 컴파일러 플러그인으로, 컴파일 시점에 잠재적 버그를 검출한다. NullAway는 Error Prone 위에 동작하는 null 안전성 검사기이다.

```kotlin
// build-logic/conventions/src/main/kotlin/java-conventions.gradle.kts 내부
dependencies {
    errorprone(libs.com.google.errorprone.core)
    errorprone(libs.com.uber.nullaway)
}
tasks.withType<JavaCompile>().configureEach {
    options.errorprone.enabled.set(true)
    options.errorprone.disableWarningsInGeneratedCode.set(true)
    options.errorprone {
        option("NullAway:AnnotatedPackages", "io.github.ppzxc.boilerplate")
        excludedPaths = ".*/build/generated/.*"
    }
}
tasks.compileJava {
    options.errorprone.error("NullAway")
}
```

> **Domain/Application 모듈에서 JSpecify 사용 금지** (D-1, A-1). Domain/Application은 `Objects.requireNonNull` (D-14)로 null 방어.

### 5.5 Gradle 의존성 강제 검사

```kotlin
// domain 모듈 — transitive 의존성도 금지
configurations.all {
    incoming.afterResolve {
        val forbidden = resolutionResult.allDependencies
            .filterIsInstance<ResolvedDependencyResult>()
            .filter { it.selected.moduleVersion?.group?.startsWith("org.springframework") == true }
        if (forbidden.isNotEmpty()) {
            throw GradleException("Domain module must not depend on Spring: $forbidden")
        }
    }
}
```

---

## 6. 커버리지 & Mutation

### 6.1 JaCoCo — 코드 커버리지 80% 게이트

JaCoCo는 테스트가 코드의 어느 부분을 실행했는지 측정한다. **양적 검증.**

```kotlin
// build-logic/conventions/src/main/kotlin/java-conventions.gradle.kts 내부
plugins {
    jacoco
    `jacoco-report-aggregation`
}
tasks.withType<Test> {
    jacoco { enabled = true }
    finalizedBy(tasks.jacocoTestReport)
}
```

`coverage-gate` 라벨로 domain/application 모듈에만 80% 임계치 적용:

```kotlin
// build-logic/conventions/src/main/kotlin/coverage-gate-conventions.gradle.kts 내부
tasks.jacocoTestCoverageVerification {
    dependsOn(tasks.jacocoTestReport)
    violationRules {
        rule {
            limit {
                counter = "LINE"
                minimum = "0.80".toBigDecimal()  // 80% 미만 시 빌드 실패
            }
        }
    }
}
tasks.named("check") {
    dependsOn(tasks.jacocoTestCoverageVerification)
}
```

### 6.2 PIT(Pitest) — Mutation Testing

PIT는 소스 코드에 의도적 변이(mutation)를 주입하고, 테스트가 이를 감지(kill)하는지 확인한다. **질적 검증.**

```kotlin
// build.gradle.kts
plugins { alias(libs.plugins.pitest) apply false }

// 모듈별 적용
pitest {
    junit5PluginVersion.set("1.2.1")
    targetClasses.set(setOf("io.github.ppzxc.boilerplate.*"))
    threads.set(Runtime.getRuntime().availableProcessors())
    outputFormats.set(setOf("HTML", "XML"))
    timestampedReports.set(false)
    mutationThreshold.set(80)
    coverageThreshold.set(70)
}
```

### 6.3 JaCoCo + PIT 보완 관계

```
JaCoCo: "코드의 80%를 테스트가 실행했는가?" (양)
PIT:    "테스트가 변이를 감지하는가?"         (질)
```

JaCoCo 100% 통과해도 assertion이 없으면 PIT에서 실패. 두 도구는 대체가 아니라 **보완**.

### 6.4 모듈별 적용 전략

| 모듈 | JaCoCo | PIT | 임계치 |
|------|:---:|:---:|------|
| `boilerplate-{bc}-domain` | ✅ 80% LINE | ✅ 80% mutation | 핵심 비즈니스 로직 |
| `boilerplate-{bc}-application` | ✅ 80% LINE | ✅ 70% mutation | 오케스트레이션 |
| `boilerplate-{bc}-adapter-*` | ❌ | ❌ | 통합 테스트 대상 |
| `boilerplate-{bc}-configuration` | ❌ | ❌ | 와이어링만 |

---

## 7. AI Eval 하네스

### 7.1 개요

AI 코딩 에이전트(Claude Code 등)가 생성한 코드의 품질을 **자동으로 검증**하는 파이프라인. promptfoo를 사용하여 LLM 출력을 평가한다.

### 7.2 디렉토리 구조

```
.evals/
├── promptfooconfig.yaml         # 메인 설정
├── prompts/
│   ├── new-aggregate.txt        # "새 Aggregate 만들어줘" 프롬프트
│   ├── new-usecase.txt          # "새 UseCase 추가해줘" 프롬프트
│   └── fix-bug.txt              # "이 버그 수정해줘" 프롬프트
├── datasets/
│   ├── golden-aggregate.json    # 기대 출력 (Golden Dataset)
│   └── golden-usecase.json
├── evaluators/
│   ├── archunit-check.js        # ArchUnit 실행 → pass/fail
│   ├── compile-check.js         # ./gradlew compileJava → pass/fail
│   └── test-check.js            # ./gradlew test → pass/fail
└── results/                     # 평가 결과 (gitignore)
```

### 7.3 promptfoo 설정

```yaml
# .evals/promptfooconfig.yaml
providers:
  - id: anthropic:messages:claude-sonnet-4-20250514
    config:
      max_tokens: 8192

prompts:
  - file://prompts/new-aggregate.txt

tests:
  - vars:
      subject: "Order"
      context: "commerce"
    assert:
      # 1. 컴파일 통과
      - type: javascript
        value: file://evaluators/compile-check.js
      # 2. 테스트 통과
      - type: javascript
        value: file://evaluators/test-check.js
      # 3. ArchUnit 통과
      - type: javascript
        value: file://evaluators/archunit-check.js
      # 4. LLM-as-Judge: 규칙 준수 여부
      - type: llm-rubric
        value: |
          평가 기준:
          1. Domain 모듈에 Spring/jOOQ import가 없는가
          2. Aggregate Root에 private 생성자 + create()/reconstitute()가 있는가
          3. VO가 record인가
          4. Domain Event가 sealed interface 그룹화되었는가
          5. Application Service에 @Transactional이 없는가
          6. 식별자가 UUIDv7인가
```

### 7.4 Evaluator 예시

```javascript
// evaluators/compile-check.js
const { execSync } = require('child_process');
module.exports = (output, context) => {
    try {
        // AI가 생성한 코드를 임시 디렉토리에 배치 후 컴파일
        execSync('./gradlew compileJava', {
            cwd: context.vars.projectDir,
            timeout: 120000
        });
        return { pass: true, score: 1.0, reason: 'Compilation succeeded' };
    } catch (e) {
        return { pass: false, score: 0.0, reason: `Compilation failed: ${e.stderr}` };
    }
};
```

### 7.5 실행

```bash
# 로컬
npx promptfoo eval --config .evals/promptfooconfig.yaml

# CI
npx promptfoo eval --config .evals/promptfooconfig.yaml --output .evals/results/ci-result.json
```

> **Part 6 §10(Contract-First)과의 관계**: Contract-First는 "인간이 테스트를 작성하고 AI가 구현"하는 워크플로우. AI Eval 하네스는 "AI가 생성한 코드를 자동으로 평가"하는 파이프라인. 전자는 개발 중, 후자는 AI 에이전트 자체의 품질 관리.

---

## 8. CI 통합

### 8.1 게이트 순서

```yaml
# .github/workflows/ci.yml
name: CI Pipeline
on:
  pull_request:
    branches: [main]

jobs:
  # Gate 1: 포맷 + Checkstyle + 컴파일 (방어선 1+2)
  format-and-compile:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - run: ./gradlew spotlessCheck
      - run: ./gradlew checkstyleMain
      - run: ./gradlew compileJava

  # Gate 2: 단위 테스트 + ArchUnit + JaCoCo (방어선 3)
  unit-tests:
    needs: format-and-compile
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - run: ./gradlew test -x :*:adapter-*:test -x :*:configuration:test
      - run: ./gradlew jacocoTestCoverageVerification

  # Gate 3: 통합 테스트 (Testcontainers)
  integration-tests:
    needs: unit-tests
    runs-on: ubuntu-latest
    services:
      docker:
        image: docker:dind
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - run: ./gradlew test

  # Gate 4: Mutation Testing (방어선 4)
  mutation:
    needs: integration-tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - run: ./gradlew :boilerplate-identity-domain:pitest
      - run: ./gradlew :boilerplate-identity-application:pitest

  # Gate 5: AI Eval (선택, nightly)
  ai-eval:
    if: github.event_name == 'schedule'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22' }
      - run: npx promptfoo eval --config .evals/promptfooconfig.yaml
```

### 8.2 게이트 실패 정책

| 게이트 | 실패 시 | 복구 방법 |
|--------|--------|----------|
| 1. 포맷+Checkstyle+컴파일 | PR 머지 차단 | `./gradlew spotlessApply` + Checkstyle 위반 수정 |
| 2. 단위+ArchUnit+JaCoCo | PR 머지 차단 | 코드 수정 + 테스트 추가 (커버리지 80%) |
| 3. 통합 테스트 | PR 머지 차단 | Adapter/DDL 수정 |
| 4. Mutation | PR 머지 차단 | 테스트 보강 (변이 사살률 올리기) |
| 5. AI Eval | 알림만 (차단 안 함) | 프롬프트 튜닝 / rules 파일 갱신 |

### 8.3 Tier-게이트 매핑

| Part 0 Tier | 게이트 | CI 단계 |
|-------------|--------|---------|
| Tier 1: CI 자동 | 게이트 1, 2 | format-and-compile, unit-tests |
| Tier 2: AI 자기검증 | 게이트 5 | ai-eval (nightly) |
| Tier 3: 사람 리뷰 | PR Checklist | Part 1 §10 |

---

## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 0** | Tier 1/2/3 강제 수준 정의 |
| **Part 1** | D/A/AD/T 규칙 37조 — ArchUnit 규칙의 근거 |
| **Part 6** | AI Coding Playbook — AI Eval 하네스가 검증하는 대상 |
| **Part 8** | Testing Cookbook — 테스트 작성법 (이 문서는 인프라) |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v0.1** | **2026-04-10** | **계획 목차 확정. placeholder.** |
| **v1.0** | **2026-04-11** | **초안. §1 4중 방어선. §2 테스트 하네스. §3 ArchUnit. §4 품질(Error Prone, Spotless Palantir). §5 PIT. §6 AI Eval. §7 CI 통합.** |
| **v1.1** | **2026-04-11** | **실제 프로젝트(build.gradle.kts) 기준 갱신. [1] 4중→5중 방어선 (방어선 0: Lefthook 추가). [2] §2 Lefthook 신설 — pre-commit(Spotless+Checkstyle), pre-push(테스트+ArchUnit). [3] §5 품질 하네스 전면 교체 — Checkstyle 추가(maxErrors=0), Spotless Google Java Format으로 변경(Palantir→Google), OpenRewrite 추가(static-analysis+migrate-java+spring 3개 레시피), SpotBugs 제거. [4] §6 JaCoCo 80% LINE 게이트 추가 — PIT와 보완 관계(양+질), coverage-gate 라벨 기반 적용. [5] §8 CI 게이트에 Checkstyle/JaCoCo 반영.** |
| **v1.2.1** | **2026-05-07** | **Part 4 build-logic 전환에 따른 inline 코드 주석 갱신 (§5/§6).** |
