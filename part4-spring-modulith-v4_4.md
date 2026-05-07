# [Part 4] Spring Modulith & 프로젝트 인프라

> Spring Modulith 하이브리드 전략, 빌드 시스템(build-logic), 버전 카탈로그, 이벤트 발행, 마이크로서비스 전환

**Version: v4.4**

> **요구 수준 키워드**: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

> **범위**: 본 문서는 **Spring Modulith 자체**에만 집중한다. 프로젝트 공통 규칙은 Part 1, DDD는 Part 2, 헥사고날은 Part 3, CQRS는 Part 5에서 다룬다.

**전제**: 단일 BC(boilerplate)로 시작하여, BC 분리 시 모듈을 추가하는 점진적 확장 전략.

---

## 목차

1. [Spring Modulith란](#1-spring-modulith란)
2. [Modulith vs 멀티모듈 비교](#2-modulith-vs-멀티모듈-비교)
3. [본 프로젝트의 하이브리드 전략](#3-본-프로젝트의-하이브리드-전략)
4. [프로젝트 구조 & 모듈 등록](#4-프로젝트-구조--모듈-등록) — settings.gradle.kts, 커스텀 module() 함수
5. [빌드 시스템 — build-logic](#5-빌드-시스템--build-logic) — convention plugin
6. [버전 카탈로그](#6-버전-카탈로그) — gradle/libs.versions.toml
7. [boilerplate-shared-event 모듈 (Published Language)](#7-boilerplate-shared-event-모듈)
8. [이벤트 발행 & 수신 (Modulith)](#8-이벤트-발행--수신-modulith)
9. [boilerplate-boot-api 조립](#9-boilerplate-boot-api-조립)
10. [마이크로서비스 전환 경로](#10-마이크로서비스-전환-경로)

---

## 1. Spring Modulith란

### 1.1 개요

Spring Modulith는 Oliver Drotbohm이 설계한 **모듈형 모놀리스(Modular Monolith)** 툴킷이다. Spring Boot 애플리케이션 내에서 도메인 기반 모듈 경계를 정의하고, 모듈 간 통신을 이벤트 기반으로 수행한다.

핵심 기능:
- **모듈 구조 검증**: `ApplicationModules.of().verify()` — 모듈 간 의존성 위반 감지
- **Event Publication Registry**: 트랜잭셔널 Outbox 패턴 자동 구현 — `event_publication` 테이블
- **@ApplicationModuleListener**: 모듈 간 비동기 이벤트 수신
- **@ApplicationModuleTest**: 모듈 단위 통합 테스트
- **문서 자동 생성**: 모듈 관계 C4 다이어그램

### 1.2 버전

| 버전 | 출시일 | 비고 |
|------|--------|------|
| Spring Modulith 2.0 | 2025.11.21 (Spring Boot 4 다음날) | runtime verification 추가 |
| Spring Modulith 2.0.1 | 2025.12.20 | 현재 안정 버전 |

---

## 2. Modulith vs 멀티모듈 비교

### 2.1 업계 비교

| 항목 | Spring Modulith (패키지 기반) | Gradle 멀티모듈 (빌드 기반) |
|------|------------------------------|---------------------------|
| **격리 수준** | 런타임 검증 (테스트/CI 시점) | 컴파일 타임 강제 |
| **설정 비용** | 낮음 (의존성 추가 + 패키지 구조) | 높음 (build.gradle.kts × 모듈 수) |
| **IntelliJ 지원** | ✅ Spring Modulith 플러그인 (Ultimate) | ✅ Gradle 네이티브 |
| **리소스 분리** | ❌ 공유 (src/main/resources) | ✅ 모듈별 독립 |
| **Outbox 지원** | ✅ Event Publication Registry 내장 | ❌ 직접 구현 |
| **마이크로서비스 전환** | EventExternalization 설정 추가 | JAR 분리 + MQ 연동 |
| **학습 곡선** | 낮음 | 중간 |

출처: Bootify.io "Spring Modulith vs Multi-Module projects" (2025.08)

### 2.2 업계 채택 현황

| 접근 | 채택 빈도 | 대표 사례 |
|------|----------|----------|
| **Spring Modulith 단독** | ★★★ | Spring 공식 예제, xsreality/spring-modulith-with-ddd |
| **Gradle 멀티모듈 단독** | ★★★ | Hombergs coffeeshop, naspredam/hexagonal-multi-project |
| **하이브리드** (본 프로젝트) | ★★ | 사내 프레임워크에서 채택 사례 존재 |

---

## 3. 본 프로젝트의 하이브리드 전략

### 3.1 채택 근거

| 관심사 | 담당 | 근거 |
|--------|------|------|
| **모듈 구조 격리** | Gradle 멀티모듈 (1차 방어선) | Part 3 §4.1 "멀티 모듈은 유일한 선택지" — 컴파일 타임 강제 |
| **BC 간 이벤트 발행** | Spring Modulith Event Publication Registry | 트랜잭셔널 Outbox 자동화 |
| **모듈 내부 패키지 검증** | ArchUnit (2차 방어선) | 모듈 내부 패키지 간 의존성 방향 검증 |
| **모듈 구조 문서화** | `ApplicationModules.of().verify()` (보조) | 모듈 관계 시각화 |

### 3.2 트레이드오프

- Gradle 8+개 모듈 + Modulith 패키지 인식의 이중 관리 오버헤드
- `ApplicationModules.of().verify()`가 Gradle 서브모듈 경계를 인식하는 방식은 `@Modulithic(sharedModules = ...)` 설정에 의존
- 이 비용을 감수하는 이유: 순수주의 DDD의 컴파일 타임 격리 + Modulith의 Outbox 자동화를 동시 확보

### 3.3 Part 1 Outbox 규칙과 Modulith 매핑

| Part 1 규칙 (수동 Outbox 기준) | Modulith 환경 |
|-----------------------------|--------------|
| AD-3: SavePort가 `pullDomainEvents()` → outbox INSERT | SavePort가 `pullDomainEvents()` → `applicationEventPublisher.publishEvent()` |
| outbox 테이블 수동 DDL | `event_publication` 테이블 자동 생성 |
| Outbox Poller / CDC | Modulith 재시작 시 미처리 이벤트 자동 재발행 |
| EventPublisher Port (별도 프로세스) | Configuration의 EventTranslator가 Domain→Integration 변환 |

> **핵심**: SavePort Adapter의 "이벤트 수거 → 발행" 패턴은 동일하다. Vernon 스타일 유지.

---

## 4. 프로젝트 구조 & 모듈 등록

### 4.1 settings.gradle.kts — 커스텀 module() 함수

```kotlin
pluginManagement {
    repositories {
        maven("https://repo.spring.io/milestone")
        gradlePluginPortal()
        mavenCentral()
    }
}

rootProject.name = "boilerplate"

fun module(name: String, path: String) {
    include(name)
    project(name).projectDir = file("$rootDir/$path")
}

// ── Apps (실행 가능한 애플리케이션) ────────────────────────────────────
module(name = ":boilerplate-boot-api", path = "boilerplate/boilerplate-boot-api")

// ── Core (도메인 모듈) ──────────────────────────────────────────────────
module(name = ":boilerplate-identity-domain", path = "boilerplate/identity/boilerplate-identity-domain")
module(name = ":boilerplate-identity-application", path = "boilerplate/identity/boilerplate-identity-application")
module(name = ":boilerplate-identity-configuration", path = "boilerplate/identity/boilerplate-identity-configuration")

// ── Adapters ───────────────────────────────────────────────────────────
module(name = ":boilerplate-identity-adapter-input-api", path = "boilerplate/identity/boilerplate-identity-adapter-input-api")
module(name = ":boilerplate-identity-adapter-input-ws", path = "boilerplate/identity/boilerplate-identity-adapter-input-ws")
module(name = ":boilerplate-identity-adapter-output-persist", path = "boilerplate/identity/boilerplate-identity-adapter-output-persist")
module(name = ":boilerplate-identity-adapter-output-cache", path = "boilerplate/identity/boilerplate-identity-adapter-output-cache")
module(name = ":boilerplate-identity-adapter-output-external", path = "boilerplate/identity/boilerplate-identity-adapter-output-external")
```

> `module()` 호출 시점에 `include(...)` 와 `project(...).projectDir = ...` 가 즉시 실행되므로, 별도의 후행 일괄 처리(`forEach`)나 보관용 컬렉션이 필요하지 않다. Gradle settings 스크립트는 동일 함수 안에서 `include` 직후 `project(name)` lookup이 안전하다.

### 4.2 모듈 구조

```
boilerplate/
├── boilerplate-boot-api/                  ← 조립 (Spring Boot main, BootJar)
├── boilerplate-identity-domain/                    ← 순수 Java. 외부 의존 제로
├── boilerplate-identity-application/               ← domain만 의존. Port, Service, DTO
├── boilerplate-identity-configuration/ ← Bean 등록, TX 프록시
├── boilerplate-identity-adapter-input-api/         ← REST Controller
├── boilerplate-identity-adapter-input-ws/          ← WebSocket
├── boilerplate-identity-adapter-output-persist/    ← jOOQ, Flyway
├── boilerplate-identity-adapter-output-cache/      ← Caffeine 캐시
└── boilerplate-identity-adapter-output-external/   ← 외부 API 클라이언트
```

### 4.3 의존성 방향

> **규칙:**
> - MUST: 의존성은 항상 안쪽(Domain)을 향한다. 역방향 의존 금지.
> - MUST: `domain` 모듈은 어떤 모듈도 의존하지 않는다.
> - MUST: `application` 모듈은 `domain`만 의존한다.
> - MUST NOT: `adapter` 모듈이 다른 `adapter` 모듈을 의존한다.

| 모듈 | 허용 의존 | convention plugin |
|------|----------|------|
| `domain` | 없음 | `java-conventions`, `coverage-gate-conventions` |
| `application` | `domain` | `java-conventions`, `coverage-gate-conventions` |
| `configuration` | `application` + `domain` + 전체 adapter | `spring-conventions` |
| `adapter-input-api` | `application` | `spring-conventions`, `mapstruct-conventions` |
| `adapter-input-ws` | `application` | `spring-conventions` |
| `adapter-output-persist` | `application` + `domain` | `spring-conventions`, `jooq-conventions`, `mapstruct-conventions` |
| `adapter-output-cache` | `application` | `spring-conventions` |
| `adapter-output-external` | `application` | `spring-conventions` |
| `boilerplate-boot-api` | `configuration` | `spring-boot-app-conventions` |

### 4.4 BC 추가 시 확장 패턴

새 BC(예: `notification`) 추가 시, `settings.gradle.kts`에 모듈 등록만 추가:

```kotlin
// ── Notification BC ───────────────────────────────────────────────────
module(name = ":notification-domain",      path = "notification/notification-domain")
module(name = ":notification-application", path = "notification/notification-application")
module(name = ":boilerplate-notification-configuration", path = "notification/notification-configuration")
module(name = ":notification-adapter-input-event", path = "notification/notification-adapter-input-event")
module(name = ":notification-adapter-output-persist", path = "notification/notification-adapter-output-persist")
```

각 모듈의 `build.gradle.kts`에는 convention plugin만 적용 (§5 참조).

---

## 5. 빌드 시스템 — build-logic

### 5.1 개요

**Gradle 공식 권장 방식인 `build-logic` (Convention Plugins)**을 채택한다. 라벨 문자열 매칭 대신 명시적인 convention plugin을 각 모듈이 선언하는 방식으로 전환하여 ① 빌드 캐시 효율 향상 ② 모듈별 의도가 코드에 직접 드러남 ③ Hexagonal "domain은 framework-free" 원칙 준수 ④ Gradle 공식 도구만 사용 (외부 의존 제거) 의 이점을 얻는다.

특히 v4.3까지 사용하던 LINE `build-recipe-plugin`의 `configureByLabel("java")` 블록은 `org.springframework.boot` 플러그인을 모든 java 라벨 모듈에 적용했는데, 이는 domain/application 모듈에도 `bootJar` 태스크를 생성하고 Spring 빌드 도구에 결합시켰다. v4.4에서는 `java-conventions`에서 Spring Boot 플러그인을 제거하고, BOM 매칭만 `platform(SpringBootPlugin.BOM_COORDINATES)`로 처리하여 domain/application의 framework-free 특성을 코드 수준에서 보장한다.

> Version Catalog의 typesafe 접근자(`libs.spring.boot.starter`)를 convention plugin 안에서 사용하기 위해 [`typesafe-conventions-gradle-plugin`](https://github.com/radoslaw-panuszewski/typesafe-conventions-gradle-plugin) 을 settings 플러그인으로 적용한다.

### 5.2 build-logic 디렉터리 구조

```
project-root/
├── build-logic/
│   ├── settings.gradle.kts
│   └── conventions/
│       ├── build.gradle.kts
│       └── src/main/kotlin/
│           ├── java-conventions.gradle.kts
│           ├── spring-conventions.gradle.kts
│           ├── spring-boot-app-conventions.gradle.kts
│           ├── mapstruct-conventions.gradle.kts
│           ├── coverage-gate-conventions.gradle.kts
│           └── jooq-conventions.gradle.kts
├── settings.gradle.kts                      ← pluginManagement { includeBuild("build-logic") }
├── gradle/libs.versions.toml
└── ...
```

`build-logic`은 독립된 Gradle 빌드이므로 자체 settings/repositories/version-catalog를 갖는다. convention 파일이 5개 이상으로 늘어나거나 그룹별 변경 빈도가 다르면 `java-conventions/`, `spring-conventions/` 등 서브프로젝트로 분리할 수 있다.

### 5.3 build-logic/settings.gradle.kts

```kotlin
plugins {
    // settings 플러그인 — convention plugin 안에서 libs.* 타입세이프 접근자 활성화
    id("dev.panuszewski.typesafe-conventions") version "0.10.1"
}

pluginManagement {
    repositories {
        gradlePluginPortal()
    }
}

@Suppress("UnstableApiUsage")
dependencyResolutionManagement {
    repositories {
        gradlePluginPortal()  // pluginMarker artifact 해석에 필요
        mavenCentral()
    }
    versionCatalogs {
        create("libs") {
            from(files("../gradle/libs.versions.toml"))
        }
    }
}

rootProject.name = "build-logic"
include("conventions")
```

> ⚠️ `typesafe-conventions`는 **settings 플러그인**이다. `conventions/build.gradle.kts`의 `kotlin-dsl` 옆에 같이 두면 동작하지 않는다.

### 5.4 build-logic/conventions/build.gradle.kts

```kotlin
import dev.panuszewski.gradle.pluginMarker

plugins {
    `kotlin-dsl`
}

dependencies {
    // 메인 프로젝트가 사용하는 모든 외부 Gradle 플러그인을 pluginMarker로 등록.
    // 이 좌표가 있어야 convention plugin 안에서 alias(libs.plugins....) 가 가능하다.
    implementation(pluginMarker(libs.plugins.org.springframework.boot))
    implementation(pluginMarker(libs.plugins.io.spring.dependency.management))
    implementation(pluginMarker(libs.plugins.com.diffplug.spotless))
    implementation(pluginMarker(libs.plugins.net.ltgt.errorprone))
    implementation(pluginMarker(libs.plugins.org.openrewrite.rewrite))
    implementation(pluginMarker(libs.plugins.org.jooq.codegen.gradle))
}
```

> `pluginMarker(libs.plugins.X)`는 Gradle Plugin Portal에 자동 게시되는 `{pluginId}:{pluginId}.gradle.plugin:{version}` 좌표로 alias를 변환한다. 실제 jar의 group/artifact를 몰라도 plugin ID만으로 의존성을 선언할 수 있다.

### 5.5 convention plugin 정의

#### java-conventions.gradle.kts — Java 25 + 공통 품질 도구 (framework-free)

```kotlin
import com.diffplug.gradle.spotless.SpotlessExtension
import org.gradle.api.plugins.quality.CheckstyleExtension
import org.openrewrite.gradle.RewriteExtension
import org.springframework.boot.gradle.plugin.SpringBootPlugin

plugins {
    java
    `java-library`
    `java-test-fixtures`
    alias(libs.plugins.net.ltgt.errorprone)
    alias(libs.plugins.com.diffplug.spotless)
    checkstyle
    alias(libs.plugins.org.openrewrite.rewrite)
    jacoco
    `jacoco-report-aggregation`
    // ⚠️ org.springframework.boot, io.spring.dependency-management 는 적용하지 않음
    //    → domain/application 모듈을 Spring framework로부터 독립적으로 유지
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(25))
    }
}

repositories {
    mavenCentral()
}

dependencies {
    // BOM은 적용하지만 dependency-management 플러그인은 적용하지 않음.
    // Spring Boot 빌드 결합 없이 의존성 버전만 정렬.
    val springBootBom = platform(SpringBootPlugin.BOM_COORDINATES)
    implementation(springBootBom)
    testImplementation(springBootBom)
    annotationProcessor(springBootBom)

    errorprone(libs.com.google.errorprone.core)
    errorprone(libs.com.uber.nullaway)
    compileOnly(libs.org.jspecify)

    testImplementation("org.junit.jupiter:junit-jupiter")
    testImplementation("org.assertj:assertj-core")
    testImplementation("org.mockito:mockito-core")
    testImplementation(libs.org.awaitility)
    testImplementation(libs.com.tngtech.archunit.junit5)
    testFixturesImplementation(libs.com.navercorp.fixture.monkey.starter)
}

// Spotless — Google Java Format
configure<SpotlessExtension> {
    java {
        googleJavaFormat(libs.versions.com.google.googlejavaformat.get())
        targetExclude("**/build/generated/**", "**/build/generated-sources/**")
    }
}

// Checkstyle
configure<CheckstyleExtension> {
    toolVersion = libs.versions.com.puppycrawl.tools.checkstyle.get()
    configFile = rootProject.file("config/checkstyle/checkstyle.xml")
    isIgnoreFailures = false
    maxErrors = 0
    maxWarnings = 100
}

// Error Prone + NullAway
tasks.withType<JavaCompile>().configureEach {
    options.errorprone.enabled.set(true)
    options.errorprone.disableWarningsInGeneratedCode.set(true)
    options.errorprone {
        option("NullAway:AnnotatedPackages", "io.github.ppzxc.boilerplate")
        excludedPaths.set(".*/build/generated/.*")
    }
}
tasks.compileJava { options.errorprone.error("NullAway") }

// OpenRewrite
configure<RewriteExtension> {
    configFile = rootProject.file("rewrite.yml")
    activeRecipe("io.github.ppzxc.boilerplate.CodeQuality")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

#### spring-conventions.gradle.kts — Spring Boot 공통 의존성

```kotlin
plugins {
    id("java-conventions")
}

dependencies {
    implementation(libs.org.springframework.boot.starter)
    implementation(libs.org.springframework.boot.starter.validation)
    implementation(libs.org.springframework.boot.starter.json)
    testImplementation(libs.org.springframework.boot.starter.test)
}
```

#### spring-boot-app-conventions.gradle.kts — 실행 모듈 (BootJar)

```kotlin
import org.springframework.boot.gradle.tasks.bundling.BootJar

plugins {
    id("spring-conventions")
    alias(libs.plugins.org.springframework.boot)
    alias(libs.plugins.io.spring.dependency.management)
}

tasks.withType<BootJar> { enabled = true }
```

#### mapstruct-conventions.gradle.kts — MapStruct + Lombok 바인딩

```kotlin
plugins {
    id("java-conventions")
}

dependencies {
    implementation(libs.org.mapstruct)
    annotationProcessor(libs.org.projectlombok.mapstruct.binding)
    annotationProcessor(libs.org.mapstruct.processor)
}
```

#### coverage-gate-conventions.gradle.kts — JaCoCo 80% LINE 게이트

```kotlin
plugins {
    id("java-conventions")
}

tasks.jacocoTestCoverageVerification {
    dependsOn(tasks.jacocoTestReport)
    violationRules {
        rule { limit { counter = "LINE"; minimum = "0.80".toBigDecimal() } }
    }
}
tasks.named("check") { dependsOn(tasks.jacocoTestCoverageVerification) }
```

#### jooq-conventions.gradle.kts — jOOQ Codegen + H2

```kotlin
plugins {
    id("java-conventions")
    alias(libs.plugins.org.jooq.codegen.gradle)
}

dependencies {
    "jooqCodegen"(libs.org.jooq.meta.extensions)
    "jooqCodegen"(libs.com.h2database.h2)
    implementation(libs.org.springframework.boot.starter.jooq)
}
```

> `spring-boot-starter-jooq`는 Spring 의존을 끌어들이지만, 이 convention이 적용되는 `adapter-output-persist` 모듈은 항상 `spring-conventions`도 함께 적용되므로 무방하다.

### 5.6 모듈 build.gradle.kts (convention 적용)

```kotlin
// boilerplate-identity-domain/build.gradle.kts
plugins {
    id("java-conventions")
    id("coverage-gate-conventions")
}
```

```kotlin
// boilerplate-identity-adapter-output-persist/build.gradle.kts
plugins {
    id("spring-conventions")
    id("jooq-conventions")
    id("mapstruct-conventions")
}
dependencies {
    implementation(project(":boilerplate-identity-application"))
    implementation(project(":boilerplate-identity-domain"))
}
```

```kotlin
// boilerplate-boot-api/build.gradle.kts
plugins {
    id("spring-boot-app-conventions")
}
dependencies {
    implementation(project(":boilerplate-identity-configuration"))
}
```

### 5.7 convention-모듈 매핑

| 모듈 | java-conv | spring-conv | spring-boot-app-conv | mapstruct-conv | coverage-gate-conv | jooq-conv |
|------|:---:|:---:|:---:|:---:|:---:|:---:|
| domain | ✅ | | | | ✅ | |
| application | ✅ | | | | ✅ | |
| configuration | | ✅ | | | | |
| adapter-input-api | | ✅ | | ✅ | | |
| adapter-input-ws | | ✅ | | | | |
| adapter-output-persist | | ✅ | | ✅ | | ✅ |
| adapter-output-cache | | ✅ | | | | |
| adapter-output-external | | ✅ | | | | |
| boilerplate-boot-api | | | ✅ | | | |

> `spring-conventions`/`spring-boot-app-conventions`는 `java-conventions`를 plugin으로 포함하므로, 표에서 java-conv 컬럼은 root convention만 표시한다.

### 5.8 루트 settings.gradle.kts — includeBuild

루트 settings 파일에 build-logic을 composite build로 포함한다.

```kotlin
pluginManagement {
    includeBuild("build-logic")  // ← 핵심: pluginManagement 안에 위치
    repositories {
        maven("https://repo.spring.io/milestone")
        gradlePluginPortal()
        mavenCentral()
    }
}

rootProject.name = "boilerplate"

fun module(name: String, path: String) {
    include(name)
    project(name).projectDir = file("$rootDir/$path")
}

// (§4.1과 동일하게 module(...) 호출)
```

> **주의**: `includeBuild("build-logic")`은 반드시 `pluginManagement` **안**에 둔다. 바깥에 두면 모듈에서 `id("java-conventions")` 호출 시 플러그인을 찾지 못한다.

---

## 6. 버전 카탈로그

### 6.1 위치

`gradle/libs.versions.toml` — Gradle 7.4+ 표준 위치. **루트가 아닌 `gradle/` 폴더 내.**

### 6.2 libs.versions.toml

```toml
[versions]
# plugins
org-springframework-boot = "4.0.5"
com-diffplug-spotless = "8.4.0"
org-openrewrite-rewrite = "7.29.0"
com-fizzpod-lefthook = "0.4.0"
io-spring-dependency-management = "1.1.7"
dev-panuszewski-typesafe-conventions = "0.10.1"
net-ltgt-errorprone = "5.1.0"
com-google-protobuf-plugin = "0.9.6"

# tools
com-google-googlejavaformat = "1.35.0"
com-puppycrawl-tools-checkstyle = "10.21.4"

# openrewrite recipes
org-openrewrite-recipe-static-analysis = "2.31.0"
org-openrewrite-recipe-migrate-java = "3.31.1"
org-openrewrite-recipe-spring = "6.28.2"

org-owasp-dependencycheck = "12.1.1"
org-cyclonedx-bom = "2.3.0"

# jooq
org-jooq-codegen-gradle = "3.19.30"

# mapstruct
org-mapstruct = "1.6.3"
org-projectlombok-mapstruct-binding = "0.2.0"

# libs
org-awaitility = "4.3.0"
org-testcontainers-bom = "2.0.4"
com-navercorp-fixture-monkey = "1.1.19"
com-google-errorprone-core = "2.48.0"
com-uber-nullaway = "0.12.3"
com-tngtech-archunit = "1.4.1"
org-jspecify = "1.0.0"
org-springdoc-openapi = "2.8.6"
io-github-resilience4j = "2.2.0"
net-jqwik = "1.9.2"
info-solidsoft-pitest = "1.19.0"
spring-cloud-contract = "5.0.2"
io-rest-assured = "5.5.7"
io-grpc = "1.80.0"
com-google-protobuf = "4.34.1"
io-github-springwolf = "1.12.0"

[libraries]
# (주요 항목만 — 전체는 리포지토리 참조)
org-springframework-boot-starter = { group = "org.springframework.boot", name = "spring-boot-starter" }
org-springframework-boot-starter-web = { group = "org.springframework.boot", name = "spring-boot-starter-web" }
org-springframework-boot-starter-jooq = { group = "org.springframework.boot", name = "spring-boot-starter-jooq" }
org-springframework-boot-starter-test = { group = "org.springframework.boot", name = "spring-boot-starter-test" }
com-google-errorprone-core = { group = "com.google.errorprone", name = "error_prone_core", version.ref = "com-google-errorprone-core" }
com-uber-nullaway = { group = "com.uber.nullaway", name = "nullaway", version.ref = "com-uber-nullaway" }
org-jspecify = { group = "org.jspecify", name = "jspecify", version.ref = "org-jspecify" }
com-tngtech-archunit-junit5 = { group = "com.tngtech.archunit", name = "archunit-junit5", version.ref = "com-tngtech-archunit" }
org-testcontainers-bom = { group = "org.testcontainers", name = "testcontainers-bom", version.ref = "org-testcontainers-bom" }
org-testcontainers-postgresql = { group = "org.testcontainers", name = "testcontainers-postgresql" }
com-navercorp-fixture-monkey-starter = { group = "com.navercorp.fixturemonkey", name = "fixture-monkey-starter", version.ref = "com-navercorp-fixture-monkey" }
org-mapstruct = { group = "org.mapstruct", name = "mapstruct", version.ref = "org-mapstruct" }
org-awaitility = { group = "org.awaitility", name = "awaitility", version.ref = "org-awaitility" }
org-jooq-meta-extensions = { group = "org.jooq", name = "jooq-meta-extensions", version.ref = "org-jooq-codegen-gradle" }
com-h2database-h2 = { group = "com.h2database", name = "h2" }
org-postgresql-postgresql = { group = "org.postgresql", name = "postgresql" }

[plugins]
org-springframework-boot = { id = "org.springframework.boot", version.ref = "org-springframework-boot" }
dev-panuszewski-typesafe-conventions = { id = "dev.panuszewski.typesafe-conventions", version.ref = "dev-panuszewski-typesafe-conventions" }
com-diffplug-spotless = { id = "com.diffplug.spotless", version.ref = "com-diffplug-spotless" }
org-openrewrite-rewrite = { id = "org.openrewrite.rewrite", version.ref = "org-openrewrite-rewrite" }
com-fizzpod-lefthook = { id = "com.fizzpod.lefthook", version.ref = "com-fizzpod-lefthook" }
net-ltgt-errorprone = { id = "net.ltgt.errorprone", version.ref = "net-ltgt-errorprone" }
org-jooq-codegen-gradle = { id = "org.jooq.jooq-codegen-gradle", version.ref = "org-jooq-codegen-gradle" }
pitest = { id = "info.solidsoft.pitest", version.ref = "info-solidsoft-pitest" }
```

### 6.3 주요 버전 정리

| 기술 | 버전 | 비고 |
|------|------|------|
| **Spring Boot** | 4.0.5 | GA 2025.11.20, 최신 패치 |
| **Java** | 25 | `java.toolchain.languageVersion` |
| **jOOQ** | 3.19.30 | Codegen + H2 |
| **PostgreSQL** | Spring 관리 | 운영 DB |
| **H2** | Spring 관리 | jOOQ Codegen 전용 |
| **Testcontainers** | 2.0.4 | BOM 관리 |
| **ArchUnit** | 1.4.1 | — |
| **Error Prone** | 2.48.0 | — |
| **NullAway** | 0.12.3 | — |
| **Google Java Format** | 1.35.0 | Spotless 경유 |
| **Checkstyle** | 10.21.4 | — |
| **PIT** | 1.19.0 | Mutation Testing |
| **MapStruct** | 1.6.3 | — |
| **Fixture Monkey** | 1.1.19 | Naver |

---

## 7. boilerplate-shared-event 모듈 (Published Language)

BC 간 통신에 사용되는 **Integration Event**의 계약을 정의한다. DDD 원전의 Published Language 패턴.

> "Integration Event"는 Microsoft의 .NET Microservices Architecture Guide에서 대중화된 업계 사실상 표준 용어이다.

> **규칙:**
> - MUST: Integration Event는 순수 Java `record`로 정의한다. 기술 의존 없음.
> - MUST: BC별 하위 패키지로 분리한다 (`shared/event/{bc명}/`).
> - MUST NOT: Domain Event를 BC 간 통신에 직접 사용한다. Integration Event로 변환한다.

```java
// boilerplate-shared-event — 순수 Java, 기술 의존 없음
public record UserRegisteredIntegrationEvent(UUID userId, Instant occurredAt) {}
public record UserDeletedIntegrationEvent(UUID userId, Instant occurredAt) {}
public record NotificationSentIntegrationEvent(UUID notificationId, String channel, Instant occurredAt) {}
```

패키지 구조: `boilerplate-shared-event/.../shared/event/{bc명}/` — BC별 하위 패키지로 분리.

---

## 8. 이벤트 발행 & 수신 (Modulith)

### 8.1 Modulith Outbox

Spring Modulith는 `event_publication` 테이블을 자동 생성하여 트랜잭셔널 Outbox를 구현한다.

```
event_publication
├── id                 (PK)
├── listener_id        (어떤 리스너가 처리해야 하는지)
├── event_type         (이벤트 클래스명)
├── serialized_event   (JSON)
├── publication_date   (발행 시각)
└── completion_date    (처리 완료 — NULL이면 미처리)
```

### 8.2 Domain Event → Integration Event 변환

> **규칙:**
> - MUST: Domain Event → Integration Event 변환은 Configuration 모듈의 EventTranslator에서 수행한다.
> - MUST: EventTranslator는 `@TransactionalEventListener`로 Domain Event를 수신하고, Integration Event를 `ApplicationEventPublisher`로 재발행한다.
> - MUST NOT: `@Externalized` 어노테이션을 Domain Event에 직접 붙인다 (Part 1 D-2 위반).
>
> `@TransactionalEventListener`는 **Configuration 모듈**에서 사용하므로 A-4(@Transactional 금지) 위반이 아니다. A-4는 Application 모듈에 대한 제약이다.

```java
// boilerplate-identity-configuration — EventTranslator
@Component
class IdentityEventTranslator {
    private final ApplicationEventPublisher publisher;
    IdentityEventTranslator(ApplicationEventPublisher publisher) { this.publisher = publisher; }

    @TransactionalEventListener
    void on(UserRegisteredEvent event) {
        publisher.publishEvent(new UserRegisteredIntegrationEvent(
            event.aggregateId(), event.occurredAt()
        ));
    }
}
```

### 8.3 Integration Event 수신

> **규칙:**
> - MUST: 이벤트 핸들러는 `{bc}-adapter-input-event` 모듈에 위치한다.
> - MUST: `@ApplicationModuleListener`를 사용한다 (실패 시 `event_publication` 테이블에 미완료로 남아 자동 재시도).
> - MUST: 이벤트 데이터를 Command(원시 타입)로 변환하여 UseCase를 호출한다.

```java
// notification-adapter-input-event
@Component
class UserEventHandler {
    private final SendWelcomeNotificationUseCase useCase;

    @ApplicationModuleListener
    void on(UserRegisteredIntegrationEvent event) {
        useCase.execute(new SendWelcomeNotificationCommand(
            event.userId().toString(), event.occurredAt().toString()
        ));
    }
}
```

### 8.4 BC 내부 Aggregate 간 이벤트 수신

같은 BC 내에 Aggregate Root가 2개 이상이면, A-9(1 TX = 1 Aggregate) 준수를 위해 **같은 BC의 `adapter-input-event`**에서 Domain Event를 수신한다. Integration Event가 아닌 **Domain Event를 직접 수신**하는 점이 BC 간 통신과 다르다.

> **규칙:**
> - MUST: BC 내부 Aggregate 간 통신도 이벤트 기반으로 분리한다 (1 TX = 1 Aggregate).
> - MUST: BC 내부에서는 Domain Event를 직접 수신한다 (Integration Event 변환 불필요).
> - MUST: 이벤트 핸들러는 같은 BC의 `adapter-input-event` 모듈에 위치한다.
> - MUST: Domain Event → Command(원시 타입) → UseCase 호출 패턴을 따른다. 별도 TX.

```java
// identity-adapter-input-event — 같은 BC 내 Aggregate 간
@Component
class TeamEventHandler {
    private final AddTeamMemberUseCase useCase;

    @ApplicationModuleListener
    void on(UserJoinedTeamEvent event) {
        // Domain Event → Command(원시 타입) → UseCase → 별도 TX
        useCase.execute(new AddTeamMemberCommand(
            event.teamId().toString(),
            event.aggregateId().toString()
        ));
    }
}
```

| 구분 | BC 간 (§8.3) | BC 내부 (§8.4) |
|------|:---:|:---:|
| 이벤트 타입 | Integration Event (shared-event) | **Domain Event** (같은 BC) |
| 변환 필요 | EventTranslator 필요 | **불필요** (직접 수신) |
| 모듈 | `{bc}-adapter-input-event` | `{bc}-adapter-input-event` **(동일)** |
| TX | 별도 TX | 별도 TX |
| 어노테이션 | `@ApplicationModuleListener` | `@ApplicationModuleListener` **(동일)** |

---

## 9. boilerplate-boot-api 조립

### 9.1 build.gradle.kts

```kotlin
// boilerplate-boot-api/build.gradle.kts
plugins {
    id("spring-boot-app-conventions")
}

dependencies {
    implementation(project(":boilerplate-identity-configuration"))

    // Spring Modulith
    implementation("org.springframework.modulith:spring-modulith-starter-jdbc")
    implementation("org.springframework.modulith:spring-modulith-events-api")

    // DB
    runtimeOnly(rootProject.libs.org.postgresql.postgresql)

    // 테스트
    testImplementation(rootProject.libs.org.testcontainers.postgresql)
    testImplementation(rootProject.libs.org.testcontainers.junit.jupiter)
}
```

### 9.2 Application 클래스

```java
// boilerplate-boot-api/.../BoilerplateApplication.java
package io.github.ppzxc.boilerplate;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.modulith.Modulithic;

@Modulithic(
    systemName = "Boilerplate",
    sharedModules = "shared.event"  // Published Language 모듈
)
@SpringBootApplication
public class BoilerplateApplication {
    public static void main(String[] args) {
        SpringApplication.run(BoilerplateApplication.class, args);
    }
}
```

### 9.3 application.yml

```yaml
spring:
  application:
    name: boilerplate
  datasource:
    url: jdbc:postgresql://localhost:5432/app
    username: app
    password: app
  modulith:
    events:
      jdbc-schema-initialization:
        enabled: true           # event_publication 테이블 자동 생성
      completion-mode: delete   # 처리 완료 시 즉시 삭제 (성능 우선)
    republish-outstanding-events-on-restart: true  # 앱 재시작 시 미처리 이벤트 재발행
```

---

## 10. 마이크로서비스 전환 경로

| 현재 (Modulith) | 전환 후 (Microservice) | 변경 범위 |
|----------------|----------------------|----------|
| 단일 JAR | BC별 독립 JAR | boilerplate-boot-api 분리 |
| `ApplicationEventPublisher` | RabbitMQ/Kafka | Configuration의 externalization 설정 추가 |
| `@ApplicationModuleListener` | `@RabbitListener` / `@KafkaListener` | adapter-input-event 교체 |
| `event_publication` 단일 DB | BC별 독립 DB + MQ | 인프라 분리 |
| `boilerplate-shared-event` Gradle 의존 | Maven Central / 사내 Nexus 배포 | 배포 방식 변경 |

**Domain, Application 모듈은 일절 변경 없음.** Adapter와 Configuration만 교체. 이것이 헥사고날의 핵심 가치.

```java
// 마이크로서비스 전환 시에만 추가
@Bean
EventExternalizationConfiguration externalization() {
    return EventExternalizationConfiguration.externalizing()
        .select(UserRegisteredIntegrationEvent.class)
        .route(UserRegisteredIntegrationEvent.class,
            it -> RoutingTarget.forTarget("identity.user.registered"))
        .build();
}
```

---

## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 1 — 아키텍처 표준** | 규칙 35조, Gradle 설정, BC별 의존성, Flyway, Docker, 디렉토리 트리 |
| **Part 2 — DDD** | DomainEvent 인터페이스 정본, 안티패턴, 전술 설계 |
| **Part 3 — Hexagonal** | 모듈 구조, 계층 통제, TX 프록시 |
| **Part 5 — CQRS** | Command/Query 분리, Outbox 패턴 비교, 이벤트 흐름 |
| **Part 7 — Reference Implementation** | 전체 동작 코드 (정본) |
| **Part 12 — Security & Authorization** | 이벤트 헤더 전파, 토큰 비대화, ScopedValue |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v1.0~v2.1** | **2026-04-08~10** | **(구) DDD 규칙+헥사고날 구조+Modulith 혼합 문서.** |
| **v3.0** | **2026-04-11** | **순수 Spring Modulith 문서로 재구성.** |
| **v4.0** | **2026-04-11** | **Part 번호 오류 수정, JPA 설정 삭제, 순서 재편.** |
| **v4.1** | **2026-04-11** | **Modulith 무관 6건 이동. Gradle/BC별 의존성/디렉토리 트리/Flyway/Docker → Part 1. DomainEvent 인터페이스 → Part 2. 7개 섹션 Modulith 전용 구조.** |
| **v4.2** | **2026-04-12** | **실제 프로젝트(build.gradle.kts) 기준 전면 갱신. [1] §4 신설 — settings.gradle.kts 커스텀 module() 함수, 8모듈 플랫 구조, BC 확장 패턴. [2] §5 신설 — linecorp build-recipe-plugin 라벨 기반 빌드(java/spring/boot/mapstruct/coverage-gate/jooq), 모듈별 라벨 태깅 예시, 라벨-모듈 매핑 테이블. [3] §6 신설 — gradle/libs.versions.toml 전체 버전 카탈로그(Spring Boot 4.0.5, jOOQ 3.19.30, Testcontainers 2.0.4 등). [4] DB MariaDB→PostgreSQL 전환. [5] boilerplate-app→boilerplate-boot-api 모듈명 변경. [6] 3BC(identity/notification/audit)→단일BC(boilerplate) 전제 변경.** |
| **v4.3** | **2026-04-13** | **§4, §7, §8 MUST/MUST NOT 명시적 마킹 추가 (2건→18건). 의존성 방향(4건), shared-event(3건), Domain→Integration 변환(3건), Integration Event 수신(3건), BC 내부 이벤트(4건).** |
| **v4.4** | **2026-05-07** | **빌드 시스템 build-logic 전환. [1] §5 전면 재작성 — LINE build-recipe-plugin → Gradle 공식 build-logic (Convention Plugins) + typesafe-conventions. 6개 convention(java/spring/spring-boot-app/mapstruct/coverage-gate/jooq) 정의. [2] Hexagonal 정합성 — java-conventions에서 Spring Boot 플러그인 제거, BOM은 platform(SpringBootPlugin.BOM_COORDINATES)로 처리하여 domain/application의 framework-free 보장. spring-boot-app-conventions만 BootJar/dependency-management 적용. [3] §4.1 module() 함수 단순화 — Module data class + MutableList + forEach 제거, 인라인 등록. [4] §4.3 의존성 표 컬럼 "라벨" → "convention plugin". [5] §6.2 toml 항목 com-linecorp-build-recipe-plugin 제거, dev-panuszewski-typesafe-conventions 추가. [6] §9.1 boot-api 예시 갱신.** |
