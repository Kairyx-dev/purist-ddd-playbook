# purist-ddd-playbook

![Java 25](https://img.shields.io/badge/Java-25_LTS-007396?logo=openjdk)
![Spring Boot 4](https://img.shields.io/badge/Spring_Boot-4.0.x-6DB33F?logo=springboot)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Java 25 + Spring Boot 4 환경에서 **순수주의 DDD/헥사고날/CQRS**를 적용하기 위한 엔지니어링 가이드라인 시리즈.

---

## 이 시리즈는 왜 존재하는가

"DDD를 한다"면서 Aggregate가 단순 getter/setter 덩어리가 되거나,
헥사고날이라면서 Service가 JPA Entity를 직접 참조하는 코드를 막기 위해 만들어졌습니다.

- **순수성(Purity)**: Domain/Application 모듈은 Spring·JPA에 의존하지 않는다
- **일관성(Consistency)**: 규칙 35조 + 네이밍 22행으로 전 팀이 같은 언어를 사용한다
- **자동화(Automation)**: ArchUnit·AI 자기검증·CI 5단계 게이트로 규칙 위반을 자동 차단한다

---

## 기술 스택 전제

| 기술 | 버전 | 비고 |
|------|------|------|
| Java | 25 LTS | ScopedValue, Virtual Threads |
| Spring Boot | 4.0.x | Spring Framework 7, BeanRegistrar |
| Spring Modulith | 2.0.x | Event Publication Registry |
| Gradle | 9.4.1 | Version Catalog (libs.versions.toml) |

> **안정 버전 대안**: Java 21 LTS + Spring Boot 3.4.x로 시작 가능.
> ScopedValue → ThreadLocal, BeanRegistrar → @Bean 수동 등록으로 대체.

---

## 시리즈 구성

| Part | 제목 | 버전 | 성격 |
|------|------|------|------|
| [0](part0-series-index-v1_3.md) | 시리즈 인덱스 | v1.3 | 총목차, 정본 매핑 |
| [1](part1-architecture-standards-v1_4.md) | 프로젝트 아키텍처 표준 | v1.4 | 규칙 35조, 네이밍, PR 체크리스트 |
| [2](part2-pure-ddd-v3_0.md) | Domain-Driven Design | v3.0 | 전략/전술, 안티패턴 |
| [3](part3-pure-hexagonal-v5_0.md) | Hexagonal Architecture | v5.0 | Port/Adapter, 멀티모듈 구조 |
| [4](part4-spring-modulith-v4_4.md) | Spring Modulith & 인프라 | v4.4 | 빌드, 이벤트, 조립 |
| [5](part5-pure-cqrs-v9_1.md) | CQRS | v9.1 | Command/Query, Outbox |
| [6](part6-ai-coding-playbook-v1_5.md) | AI Coding Playbook | v1.5 | AI 지시서, 자기검증 |
| [7](part7-reference-implementation-v2_3.md) | Reference Implementation | v2.3 | 3개 BC 전체 코드 |
| [8](part8-testing-cookbook-v2_0.md) | Testing Cookbook | v2.0 | 계층별 테스트 |
| [9](part9-harness-engineering-v1_2.md) | Harness Engineering | v1.2 | ArchUnit, CI 게이트 |
| [10](part10-observability-v1_1.md) | Observability | v1.1 | OpenTelemetry, 로깅 |
| [11](part11-cicd-pipeline-v1_0.md) | CI/CD Pipeline | v1.0 | GitHub Actions, 배포 |
| [12](part12-security-authorization-v0_1.md) | Security & Authorization | v0.1 | 인가 모델, ScopedValue |

---

## 읽는 순서

```
Part 1 (아키텍처 표준 — 규칙을 먼저)
  ↓
Part 2 (DDD) → Part 3 (Hexagonal) → Part 4 (Modulith) → Part 5 (CQRS)
  ↓
Part 6 (AI Coding Playbook)
  ↓
Part 7 (Reference Implementation) → Part 8 (Testing Cookbook)
  ↓
Part 9 (Harness Engineering)
  ↓
Part 10 (Observability) → Part 11 (CI/CD) → Part 12 (Security)
```

> 전체 목차와 Part별 상세 요약은 **[Part 0 시리즈 인덱스](part0-series-index-v1_3.md)** 참조.

---

## AI 에이전트 설정 (Claude Code)

```bash
# 플러그인 설치
claude plugin add ppzxc/engineering-guidelines
claude plugin add ppzxc/java-plugins
claude plugin add obra/superpowers
```

```bash
# 기본 활성화 스킬 (CLAUDE.md 또는 .claude/settings.json에 추가)
# - superpowers:test-driven-development  → TDD 워크플로우
# - dev:tidy                             → 커밋 전 코드 정리
```

> 상세 설정 방법은 **[Part 6 AI Coding Playbook](part6-ai-coding-playbook-v1_5.md)** 참조.

---

## 기여

오탈자, 오류, 개선 제안은 Issue 또는 PR로 환영합니다.

## 라이선스

[MIT License](LICENSE)
