# [Part 11] CI/CD Pipeline — 빌드·배포 파이프라인

> GitHub Actions, 컨테이너 이미지, 배포 전략, 보안 스캐닝, 환경 관리

**Version: v1.0**

**"CI는 자신감을 준다. CD는 속도를 준다." — Part 9(Harness)가 "무엇을 검증하는가"를 정의했다면, 본 문서는 "어떻게 빌드하고, 포장하고, 배포하는가"를 정의한다.**

> **요구 수준 키워드**: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

> **범위**: 본 문서는 CI(빌드·테스트·품질 게이트) + CD(이미지·배포·환경)를 다룬다. 품질 도구(Checkstyle, JaCoCo, PIT 등)의 상세 설정은 Part 9를 참조한다.

---

## 목차

1. [CI vs CD 경계](#1-ci-vs-cd-경계) — Part 9와의 관계
2. [CI 파이프라인 — GitHub Actions](#2-ci-파이프라인--github-actions) — 전체 워크플로우
3. [컨테이너 이미지 빌드](#3-컨테이너-이미지-빌드) — Jib vs Buildpacks vs Dockerfile 비교
4. [보안 스캐닝](#4-보안-스캐닝) — OWASP Dependency Check, CycloneDX SBOM
5. [CD 파이프라인 — 배포](#5-cd-파이프라인--배포) — 전략, 환경, Flyway
6. [환경 관리](#6-환경-관리) — dev / staging / production
7. [릴리스 관리](#7-릴리스-관리) — 버전, 태깅, 변경 로그

---

## 1. CI vs CD 경계

### 1.1 Part 9와의 관계

| 문서 | 범위 | 핵심 질문 |
|------|------|----------|
| **Part 9 (Harness)** | 품질 검증 **도구와 설정** | "무엇을 검증하는가?" (Checkstyle, JaCoCo, PIT, ArchUnit) |
| **Part 11 (본 문서)** | 빌드·포장·배포 **파이프라인** | "어떻게 실행하고 배포하는가?" (GitHub Actions, 이미지, 환경) |

### 1.2 전체 흐름

```
[개발자]
    │ git push
    ▼
[CI — GitHub Actions]
    ├── Gate 1: 포맷 + Checkstyle + 컴파일        ← Part 9 §5
    ├── Gate 2: 단위 테스트 + ArchUnit + JaCoCo    ← Part 9 §4, §6
    ├── Gate 3: 통합 테스트 (Testcontainers)       ← Part 8 §3
    ├── Gate 4: PIT Mutation                       ← Part 9 §6
    └── Gate 5: 보안 스캐닝 (OWASP + SBOM)        ← 본 문서 §4
            │
            ▼ PR 머지
[CD — 이미지 빌드 + 배포]
    ├── 컨테이너 이미지 빌드 (Jib)                 ← 본 문서 §3
    ├── 이미지 레지스트리 push
    ├── Flyway 마이그레이션                        ← 본 문서 §5
    └── 배포 (Rolling / Blue-Green / Canary)       ← 본 문서 §5
```

---

## 2. CI 파이프라인 — GitHub Actions

### 2.1 업계 비교

| CI 도구 | 채택 | 비용 | GitHub 통합 |
|---------|------|------|:---:|
| **GitHub Actions** | ★★★★ | Public 무료, Private 분당 과금 | ✅ 네이티브 |
| Jenkins | ★★★ | 자체 호스팅 (무료 + 인프라 비용) | 플러그인 |
| GitLab CI | ★★★ | GitLab SaaS 무료 tier | GitLab 전용 |
| CircleCI | ★★ | 분당 과금 | API |

> **채택**: GitHub Actions. 프로젝트가 GitHub에 호스팅되므로 네이티브 통합이 최적.

### 2.2 전체 워크플로우

```yaml
# .github/workflows/ci.yml
name: CI Pipeline
on:
  pull_request:
    branches: [main]

jobs:
  # ── Gate 1: 포맷 + Checkstyle + 컴파일 ──────────────────────
  format-and-compile:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '25'
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew spotlessCheck checkstyleMain compileJava

  # ── Gate 2: 단위 테스트 + ArchUnit + JaCoCo ─────────────────
  unit-tests:
    needs: format-and-compile
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew test -x :*:adapter-*:test -x :*:configuration:test
      - run: ./gradlew jacocoTestCoverageVerification

  # ── Gate 3: 통합 테스트 (Testcontainers) ─────────────────────
  integration-tests:
    needs: unit-tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew test

  # ── Gate 4: Mutation Testing ─────────────────────────────────
  mutation:
    needs: integration-tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew :boilerplate-identity-domain:pitest
      - run: ./gradlew :boilerplate-identity-application:pitest

  # ── Gate 5: 보안 스캐닝 ──────────────────────────────────────
  security:
    needs: integration-tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew dependencyCheckAnalyze
      - run: ./gradlew cyclonedxBom
      - uses: actions/upload-artifact@v4
        with:
          name: security-reports
          path: |
            build/reports/dependency-check-report.html
            build/reports/bom.json
```

### 2.3 Gradle 캐싱

```yaml
# gradle/actions/setup-gradle@v4는 자동 캐싱 제공
# 수동 설정 불필요. 아래는 참고용
- uses: gradle/actions/setup-gradle@v4
  with:
    cache-read-only: ${{ github.event_name == 'pull_request' }}
```

> **사실**: `gradle/actions/setup-gradle@v4`는 `~/.gradle/caches`와 `~/.gradle/wrapper`를 자동 캐싱한다. 별도 `actions/cache` 설정 불필요.

---

## 3. 컨테이너 이미지 빌드

### 3.1 업계 비교

| 방식 | Docker 필요 | 이미지 크기 | 빌드 속도 | 레이어 최적화 | 본 프로젝트 |
|------|:---:|------|------|:---:|:---:|
| **Jib** (Google) | ❌ 불필요 | ★★★ 최소 (~215MB) | ★★★ 최빠름 | ✅ 의존성/리소스/클래스 분리 | ✅ **채택** |
| **Buildpacks** (Paketo) | ✅ 필요 | ★★ (~320MB) | ★ 느림 | ✅ | — |
| **Dockerfile** | ✅ 필요 | ★~★★★ (자유) | ★★ | ❌ 수동 | — |

### 3.2 Jib 채택 근거

| 장점 | 설명 |
|------|------|
| **Docker 불필요** | CI 러너에 Docker 설치 없이 이미지 빌드 + 레지스트리 push |
| **레이어 최적화** | 의존성/리소스/클래스를 분리하여 코드 변경 시 최소 레이어만 재빌드 |
| **최소 이미지** | distroless 기본 베이스 이미지. 패키지 매니저 없음 → 보안 |
| **Gradle 플러그인** | 빌드 도구에 자연스럽게 통합 |

> **주장 (Executor)**: Java 전용 프로젝트에서 Jib이 최적. Buildpacks은 다중 언어 프로젝트에 적합하지만, 빌드 속도와 이미지 크기에서 Jib이 우위.

### 3.3 Gradle 설정

```kotlin
// build-logic/conventions/src/main/kotlin/spring-boot-app-conventions.gradle.kts 내부
plugins {
    alias(libs.plugins.com.google.cloud.tools.jib)
}

jib {
    from {
        image = "eclipse-temurin:25-jre-alpine"
    }
    to {
        image = "ghcr.io/ppzxc/boilerplate"
        tags = setOf("latest", project.version.toString())
    }
    container {
        jvmFlags = listOf(
            "-XX:+UseZGC",
            "-XX:+ZGenerational",
            "-Djava.security.egd=file:/dev/./urandom"
        )
        ports = listOf("8080")
        user = "1000:1000"
        creationTime.set("USE_CURRENT_TIMESTAMP")
    }
}
```

### 3.4 CD 워크플로우 — 이미지 빌드 + Push

```yaml
# .github/workflows/cd.yml
name: CD Pipeline
on:
  push:
    branches: [main]   # PR 머지 시 트리거

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew :boilerplate-boot-api:jib
        env:
          DOCKER_REGISTRY: ghcr.io
          DOCKER_USERNAME: ${{ github.actor }}
          DOCKER_PASSWORD: ${{ secrets.GITHUB_TOKEN }}
```

> **Docker 설치 불필요**: Jib은 Docker 데몬 없이 직접 레지스트리에 push.

---

## 4. 보안 스캐닝

### 4.1 업계 표준

| 도구 | 목적 | 표준 | 본 프로젝트 |
|------|------|------|:---:|
| **OWASP Dependency Check** | 알려진 취약점(CVE) 스캐닝 | OWASP Top 10 | ✅ 채택 |
| **CycloneDX** | SBOM(Software Bill of Materials) 생성 | CycloneDX / SPDX | ✅ 채택 |
| Snyk | SCA + 컨테이너 스캐닝 | 상용 | — |
| Trivy | 컨테이너 이미지 취약점 | CNCF | MAY |

> **사실**: 미국 행정명령 14028(2021)이 SBOM을 요구한 이후, SBOM 생성은 공급망 보안의 사실상 표준.

### 4.2 Gradle 설정

```kotlin
// libs.versions.toml에 이미 정의됨
// org-owasp-dependencycheck = "12.1.1"
// org-cyclonedx-bom = "2.3.0"

// build.gradle.kts
plugins {
    alias(libs.plugins.org.owasp.dependencycheck)
    alias(libs.plugins.org.cyclonedx.bom)
}

dependencyCheck {
    failBuildOnCVSS = 7.0f        // CVSS 7.0 이상 시 빌드 실패
    suppressionFile = "config/owasp-suppressions.xml"
    analyzers.apply {
        assemblyEnabled = false    // .NET 분석기 비활성화
    }
}
```

### 4.3 CI 게이트 정책

| 검사 | 실패 조건 | CI 게이트 |
|------|----------|:---:|
| OWASP | CVSS ≥ 7.0 (High/Critical) | ✅ PR 차단 |
| CycloneDX SBOM | 생성 실패 | ✅ PR 차단 |
| CVSS 4.0~6.9 (Medium) | — | ⚠️ 경고만 |

---

## 5. CD 파이프라인 — 배포

### 5.1 배포 전략 비교

| 전략 | 다운타임 | 롤백 속도 | 리소스 비용 | 복잡도 |
|------|:---:|:---:|:---:|:---:|
| **Rolling Update** | ❌ 없음 | ★★ | ★ 최소 | ★ 낮음 |
| **Blue-Green** | ❌ 없음 | ★★★ 즉각 | ★★★ 2배 | ★★ 중간 |
| **Canary** | ❌ 없음 | ★★★ 즉각 | ★★ | ★★★ 높음 |
| Recreate | ✅ 있음 | ★ | ★ | ★ 최소 |

> **채택**: 초기에는 **Rolling Update** (Kubernetes 기본값). 트래픽 규모 증가 시 **Blue-Green**으로 전환.

### 5.2 Flyway 마이그레이션 전략

| 시점 | 방식 | 근거 |
|------|------|------|
| **앱 시작 시** | `spring.flyway.enabled=true` (기본) | 단일 인스턴스 / 초기 단계에 적합 |
| **배포 전 별도 Job** | `./gradlew flywayMigrate` CI Job | 다중 인스턴스. 마이그레이션과 앱 시작 분리 |

> **MUST**: DDL 변경은 **Backward Compatible**이어야 한다. 컬럼 삭제/이름 변경은 2단계 마이그레이션(추가 → 데이터 이관 → 삭제)으로 수행. Rolling Update 중 구 버전과 신 버전이 동시에 실행되기 때문.

### 5.3 Backward Compatible DDL 패턴

```
V1: CREATE TABLE users (id UUID, name VARCHAR, email VARCHAR)
V2: ALTER TABLE users ADD COLUMN phone VARCHAR     ← 추가만 (호환)
V3: 앱 코드에서 phone 사용 시작
V4: ALTER TABLE users DROP COLUMN old_phone        ← 이전 컬럼 제거 (다음 릴리스)
```

> 컬럼 이름 변경 금지. 대신: 새 컬럼 추가 → 데이터 복사 → 구 컬럼 제거 (3단계).

---

## 6. 환경 관리

### 6.1 환경 구성

| 환경 | 목적 | DB | 관측성 | 배포 방식 |
|------|------|-----|--------|----------|
| **local** | 개발자 로컬 | Docker Compose (PostgreSQL) | Grafana LGTM (Docker) | `./gradlew bootRun` |
| **dev** | 통합 테스트 | 공유 PostgreSQL | Grafana LGTM | PR 머지 → 자동 배포 |
| **staging** | 운영 전 검증 | 운영과 동일 스펙 | 운영과 동일 | 수동 승인 → 배포 |
| **production** | 운영 | 관리형 PostgreSQL (RDS 등) | 조직 표준 (OTLP) | 수동 승인 → 배포 |

### 6.2 환경별 설정 분리

```yaml
# application.yml — 공통
spring:
  application:
    name: boilerplate
  flyway:
    enabled: true

# application-local.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/app

# application-production.yml
spring:
  datasource:
    url: ${DATABASE_URL}     # 환경 변수로 주입
management:
  tracing:
    sampling:
      probability: 0.1      # 운영: 10% 샘플링
```

> **MUST NOT**: 시크릿(DB 비밀번호, API 키)을 application.yml에 하드코딩하지 않는다. 환경 변수 또는 시크릿 매니저(Vault, AWS Secrets Manager) 사용.

### 6.3 GitHub Environments

```yaml
# .github/workflows/cd.yml (발췌)
deploy-staging:
  needs: build-and-push
  environment: staging       # 수동 승인 필요
  runs-on: ubuntu-latest
  steps:
    - run: echo "Deploy to staging..."

deploy-production:
  needs: deploy-staging
  environment: production    # 수동 승인 + 보호 규칙
  runs-on: ubuntu-latest
  steps:
    - run: echo "Deploy to production..."
```

---

## 7. 릴리스 관리

### 7.1 버전 전략

**Semantic Versioning** (semver.org):

```
MAJOR.MINOR.PATCH
  │     │      └── 버그 수정 (API 호환)
  │     └───────── 기능 추가 (API 호환)
  └─────────────── 호환 안 되는 변경
```

```kotlin
// build.gradle.kts
version = "1.0.0"
```

### 7.2 Git 태깅

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ['v*']

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '25' }
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew :boilerplate-boot-api:jib
      - uses: softprops/action-gh-release@v2
        with:
          generate_release_notes: true
```

### 7.3 변경 로그 자동화

| 도구 | 방식 | 채택 |
|------|------|:---:|
| **GitHub Release Notes** | PR 라벨 기반 자동 생성 | ✅ 권장 |
| Conventional Commits | 커밋 메시지 파싱 | MAY |
| Keep a Changelog | 수동 관리 | — |

---

## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 4 — Spring Modulith & 프로젝트 인프라** | Gradle 설정, build-logic, libs.versions.toml |
| **Part 8 — Testing Cookbook** | 테스트 작성법 |
| **Part 9 — Harness Engineering** | 5중 방어선, 품질 도구 설정, CI 게이트 상세 |
| **Part 10 — Observability** | OpenTelemetry, Docker Compose, 환경별 관측성 |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v1.0** | **2026-04-12** | **초안. [1] §1 CI vs CD 경계 — Part 9와의 관계, 전체 흐름. [2] §2 CI 파이프라인 — GitHub Actions 5단계 Gate 전체 YAML, Gradle 캐싱. [3] §3 컨테이너 이미지 — Jib vs Buildpacks vs Dockerfile 비교, Jib 채택 근거, Gradle 설정, CD 워크플로우. [4] §4 보안 스캐닝 — OWASP Dependency Check(CVSS 7.0 게이트), CycloneDX SBOM. [5] §5 배포 전략 비교(Rolling/Blue-Green/Canary), Flyway Backward Compatible DDL 패턴. [6] §6 환경 관리 — local/dev/staging/production, 설정 분리, GitHub Environments. [7] §7 릴리스 관리 — Semantic Versioning, Git 태깅, 변경 로그 자동화.** |
| **v1.0.1** | **2026-05-07** | **Part 4 build-logic 전환에 따른 cross-ref 및 inline 코드 주석 갱신 (§3.3, cross-ref 표).** |
