# [Part 12] Security & Authorization — 보안 & 인가

> 순수주의 DDD & 헥사고날 — 보안편: OAuth2.1/OIDC 1.0 생태계, Permission 모델, BC별 인가 배치, ScopedValue 컨텍스트 전파

**Version: v0.1**

**전제**: 본 문서는 이 보일러플레이트가 **IDP(Identity Provider) 서버이면서 동시에 Resource Server**임을 전제로 한다. Identity BC가 Core Domain이며, Role/Permission/Client/Token이 비즈니스 로직이다.

---

> **요구 수준 키워드**: 본 문서의 MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

## 목차

1. [BC별 인가 배치 원칙](#1-bc별-인가-배치-원칙)
2. [Permission 모델](#2-permission-모델)
3. [Domain 모델 설계](#3-domain-모델-설계)
4. [토큰 발급과 교집합 원칙](#4-토큰-발급과-교집합-원칙)
5. [ScopedValue 컨텍스트 전파](#5-scopedvalue-컨텍스트-전파)
6. [Resource Server에서의 인가 판단](#6-resource-server에서의-인가-판단)
7. [업계 표준 및 비교](#7-업계-표준-및-비교)

---

## 1. BC별 인가 배치 원칙

인가(Authorization)가 어느 계층에 위치하는지는 **BC의 성격**에 따라 달라진다.

### 1.1 Identity BC — 인가가 Core Domain

Identity BC에서는 Role, Permission, Policy가 **Aggregate이자 비즈니스 로직**이다. 인가를 Domain 밖으로 빼면 Core Domain이 비게 된다.

```
Identity BC:
  Domain:       User, Role, Permission, Client, OAuthScope ← 이것이 비즈니스
  Application:  RegisterUserUseCase, AssignRoleUseCase, IssueTokenUseCase
  Adapter:      REST API, Token Endpoint, jOOQ Persistence
```

### 1.2 다른 BC — 인가를 소비만

Notification, Audit 등 다른 BC에서는 Identity BC가 발급한 권한을 **소비**만 한다. Domain에 인가 개념을 넣으면 순수성이 오염된다.

```
Notification BC:
  Domain:       Notification, Template ← 인가 개념 없음
  Application:  AuthorizationPolicy (Output Port) ← Identity BC 권한 소비
  Adapter:      ScopedValueAuthorizationPolicy ← ScopedValue에서 권한 읽기
```

### 1.3 배치 규칙

| BC | 인가 위치 | 패턴 | MUST/SHOULD |
|----|----------|------|-------------|
| **Identity BC** | Domain 계층 | Aggregate 행위 (Role.grantPermission, User.hasPermission) | MUST |
| **다른 BC** | Application 계층 → Output Port | AuthorizationPolicy 인터페이스, Adapter에서 구현 | MUST |
| **다른 BC** | Domain 계층 | 인가 개념 포함 금지 | MUST NOT |

### 1.4 요청자(Requester) vs 대상(Target) 구분

IDP에서는 userId가 Domain 개념이다. 하지만 **같은 UUID가 두 가지 의미**로 사용된다.

| | 요청자 (Requester) | 대상 (Target) |
|---|---|---|
| 질문 | "누가 요청했는가" | "누구에 대한 작업인가" |
| 위치 | RequestContext (ScopedValue) | Command 필드 |
| 계층 | Application에서 인가 판단 | Domain으로 전달 |
| 예시 | admin-001이 요청 | user-123을 비활성화 |

```
시나리오: 관리자가 다른 사용자를 비활성화
  요청자 (RequestContext.userId): admin-001  → Application이 인가 판단
  대상 (Command.targetUserId):   user-123   → Domain이 비즈니스 처리
```

자기 자신에 대한 작업(예: 프로필 수정)에서는 요청자와 대상이 **우연히 같은 값**이다. Domain은 이 우연을 모른다.

```java
// Command — 대상만 (비즈니스 데이터)
public record DeactivateUserCommand(UUID targetUserId) {}

// Application — 요청자(인가) + 대상(비즈니스) 분리
public class DeactivateUserService implements DeactivateUserUseCase {
    private final AuthorizationPolicy policy;

    public void execute(DeactivateUserCommand cmd) {
        policy.checkPermission("user:deactivate");              // 요청자 판단
        var user = loadPort.load(new UserId(cmd.targetUserId())); // 대상 로드
        user.deactivate(clock.instant());                        // Domain은 대상만 앎
        savePort.save(user);
    }
}

// Domain — "누가 요청했는지" 모름. "누구를"에 대한 비즈니스만.
public void deactivate(Instant now) {
    if (this.status == UserStatus.DEACTIVATED)
        throw UserException.alreadyDeactivated(this.id);
    this.status = UserStatus.DEACTIVATED;
    registerEvent(new UserDeactivatedEvent(...));
}
```

소유권 검증("자기 프로필만 수정 가능")도 Application 계층에서 처리한다.

```java
// Application — "요청자 == 대상" 검증은 Application 책임
public void execute(UpdateProfileCommand cmd) {
    var requesterId = RequestScope.CTX.get().userId();
    if (!requesterId.value().equals(cmd.targetUserId()))
        throw new AccessDeniedException("자기 프로필만 수정 가능");

    var user = loadPort.load(new UserId(cmd.targetUserId()));
    user.updateProfile(cmd.name(), cmd.email(), clock.instant());
    savePort.save(user);
}
```

### 1.5 계층별 RequestContext 접근 규칙

RequestContext는 아규먼트로 전달하지 않는다. ScopedValue로 필요한 계층에서 직접 접근한다.

| 계층 | RequestContext 접근 | 방법 | MUST/MUST NOT |
|------|-------------------|------|---------------|
| **Filter (Adapter Input)** | 바인딩 | `ScopedValue.where(CTX, ctx).run(...)` | MUST |
| **Controller (Adapter Input)** | 안 씀 | Command에 비즈니스 데이터만 담아 UseCase 호출 | — |
| **Application** | 필요 시 읽기 | `RequestScope.CTX.get()` — 인가 판단, 소유권 검증 | MAY |
| **Domain** | **접근 불가** | ScopedValue import 금지. 요청 컨텍스트 개념 자체를 모른다. | MUST NOT |
| **Persistence Adapter (Output)** | 필요 시 읽기 | `RequestScope.CTX.get()` — 메시지 헤더 주입 | MAY |

---

## 2. Permission 모델

### 2.1 RBAC vs ABAC

| | RBAC | ABAC |
|---|------|------|
| 판단 기준 | 역할 (admin, editor) | 속성 (소유자, 부서, 시간, IP) |
| 질문 | "이 사용자가 admin인가?" | "이 사용자가 이 리소스의 소유자이고, 근무시간인가?" |
| 복잡도 | 낮음 | 높음 |
| 이 프로젝트 | MUST 지원 | MAY (확장 시) |

본 프로젝트는 **RBAC를 기본**으로 한다. ABAC는 Identity BC의 Policy 확장으로 대응 가능하되, 초기 보일러플레이트에서는 RBAC만 구현한다.

### 2.2 두 계층의 Permission

OAuth2.1/OIDC 1.0 생태계에서 IDP와 Resource Server가 동시에 동작하려면, Permission을 **두 계층**으로 관리해야 한다.

```
OAuth2 Scope  ≈  Role        (거친 단위 — "이 앱이 API 어디까지")
Resource:Scope ≈  Permission  (세밀한 단위 — "이 사용자가 이 리소스에 뭘")
```

| 계층 | 소비자 | 예시 | 역할 |
|------|--------|------|------|
| **OAuth2 Scope** | 클라이언트 앱 (외부) | `read`, `write`, `openid`, `admin` | Permission의 Named Group — 앱용 |
| **Resource:Scope Permission** | 사용자 (사람) | `user:create`, `role:assign` | 최소 인가 단위 |

**Role과 OAuthScope는 본질적으로 같은 것 — Permission의 Named Group**이다. 차이는 소비자(사람 vs 앱)뿐.

### 2.3 resource:scope 패턴

Permission의 값은 `resource:scope` 형식을 MUST 따른다.

```
{resource}:{scope}

resource = 도메인 리소스 타입 (소문자, 단수형)
scope    = 행위 (소문자, 동사형)
```

예시:

```
Resource: user       → Scopes: view, create, update, delete, deactivate
Resource: role       → Scopes: view, create, update, delete, assign
Resource: permission → Scopes: view, create, update, delete, grant, revoke
Resource: client     → Scopes: view, create, update, delete, register
Resource: token      → Scopes: issue, revoke, introspect
```

scope는 동사형으로 재사용한다. `viewUser`가 아니라 `user:view`로 표기하여 scope 이름을 짧고 일관되게 유지한다.

### 2.4 확장 원칙

**멀티 테넌시**: Permission 문자열(`resource:scope`)에 테넌트를 넣지 않는다. 멀티 테넌시 확장 시 TenantId는 **Aggregate 수준에서 격리**한다 (예: `Role`이 특정 Tenant에 소속). 도메인 순수성을 유지하면서 테넌트 간 권한 격리를 보장한다. JWT에는 `tid` claim으로 테넌트를 식별한다 (Microsoft Entra 선례).

**Instance-Level 권한**: `resource:scope:instanceId` 패턴을 MUST NOT 사용한다. Permission이 인스턴스 수만큼 폭발한다. 특정 리소스 인스턴스에 대한 접근 제어(예: "내가 작성한 문서만 수정")는 **인가(Authorization)가 아니라 Domain 비즈니스 규칙(소유권 검증)**으로 처리한다.

**JWT claim vs Java 필드 네이밍**: JWT claim은 토큰 사이즈 최적화를 위해 짧게(`sub`, `tid`, `iss`), Java 코드는 가독성을 위해 풀네임(`userId`, `tenantId`, `issuer`)으로 매핑한다. 이는 OAuth2 표준 claim(`sub` → userId)과 동일한 패턴이다.

---

## 3. Domain 모델 설계

### 3.1 Aggregate 구조

```
Identity BC Domain:
├── User (Aggregate Root)
│   ├── UserId (VO)
│   ├── Email (VO)
│   ├── Credential (VO)
│   └── Set<RoleId> — Role 참조 (ID만, Aggregate 경계 준수)
│
├── Role (Aggregate Root)
│   ├── RoleId (VO)
│   ├── RoleName (VO)
│   └── Set<Permission> — Permission VO 직접 포함
│
├── Client (Aggregate Root)  — OAuth2 클라이언트 앱
│   ├── ClientId (VO)
│   ├── ClientSecret (VO)
│   ├── Set<OAuthScope> — 허용 범위
│   └── Set<GrantType> (VO) — authorization_code, client_credentials 등
│
├── Permission (Value Object)
│   └── String value — "resource:scope" 패턴
│
└── OAuthScope (Value Object)
    ├── String name — "read", "write", "openid"
    └── Set<Permission> — 이 scope가 포함하는 Permission 목록
```

### 3.2 핵심 코드 스켈레톤

```java
// Value Object — 최소 인가 단위
public record Permission(String value) {
    public Permission {
        Objects.requireNonNull(value);
        if (!value.matches("[a-z]+:[a-z]+"))
            throw new IllegalArgumentException("Permission must be resource:scope format");
    }
    public String resource() { return value.split(":")[0]; }
    public String scope()    { return value.split(":")[1]; }
}

// Value Object — OAuth2 Scope (Permission의 Named Group, 앱용)
public record OAuthScope(String name, Set<Permission> permissions) {
    public OAuthScope {
        Objects.requireNonNull(name);
        permissions = Set.copyOf(permissions);
    }
}

// Aggregate Root — Role (Permission의 Named Group, 사람용)
public final class Role {
    private final RoleId id;
    private final RoleName name;
    private final Set<Permission> permissions;
    private final long version;
    private final List<DomainEvent> domainEvents = new ArrayList<>();

    public void grantPermission(Permission permission, Instant now) {
        if (permissions.contains(permission))
            throw RoleException.permissionAlreadyGranted(id, permission);
        permissions.add(permission);
        registerEvent(new PermissionGrantedEvent(...));
    }

    public void revokePermission(Permission permission, Instant now) {
        if (!permissions.remove(permission))
            throw RoleException.permissionNotFound(id, permission);
        registerEvent(new PermissionRevokedEvent(...));
    }

    public boolean hasPermission(Permission permission) {
        return permissions.contains(permission);
    }

    public Set<Permission> permissions() {
        return Set.copyOf(permissions);
    }
}
```

---

## 4. 토큰 발급과 교집합 원칙

### 4.1 원칙

토큰에 포함되는 Permission은 **GrantType에 따라** 결정된다.

**Authorization Code / Password (사용자 개입):**

```
grantedPermissions = intersect(
    client.scopePermissions(),   // 이 앱이 허용된 범위
    user.rolePermissions()       // 이 사용자가 가진 권한
)
```

앱이 `write` scope를 가져도 사용자가 `user:delete` 권한이 없으면 발급되지 않는다. 사용자가 `user:delete` 권한이 있어도 앱의 scope에 없으면 발급되지 않는다.

**Client Credentials (M2M, 사용자 없음):**

```
grantedPermissions = client.scopePermissions()   // Client 자체 권한만
```

서비스 간 통신(예: Notification BC → Identity BC API 호출)에서는 User가 존재하지 않는다. 교집합 연산을 생략하고 Client에 부여된 Scope/Permission만으로 토큰을 발급한다.

### 4.2 흐름

```
1. Client App이 scope=write로 토큰 요청
2. IDP가 Client의 OAuthScope("write") → Permission 집합 조회
3. IDP가 User의 Role → Permission 집합 조회
4. 교집합 계산
5. 토큰에 sub, tid, scope + permissions 포함하여 발급
6. Resource Server가 tid로 테넌트 격리, scope로 API 접근 1차 허용
7. Resource Server가 permission으로 리소스 단위 2차 판단
```

### 4.3 Application 계층

```java
public class IssueTokenService implements IssueTokenUseCase {
    private final LoadUserPort loadUserPort;
    private final LoadClientPort loadClientPort;
    private final LoadRolePort loadRolePort;

    public TokenResult execute(IssueTokenCommand cmd) {
        var client = loadClientPort.load(cmd.clientId());
        var clientPermissions = client.scopes().stream()
            .flatMap(scope -> scope.permissions().stream())
            .collect(toSet());

        Set<Permission> granted;
        if (cmd.grantType() == GrantType.CLIENT_CREDENTIALS) {
            // M2M — Client 자체 권한만
            granted = clientPermissions;
        } else {
            // Authorization Code 등 — 교집합
            var user = loadUserPort.load(cmd.userId());
            var userPermissions = user.roleIds().stream()
                .map(loadRolePort::load)
                .flatMap(role -> role.permissions().stream())
                .collect(toSet());
            granted = new HashSet<>(userPermissions);
            granted.retainAll(clientPermissions);
        }

        return tokenService.issue(cmd.grantType(), client, granted);
    }
}
```

### 4.4 토큰 비대화 방어

엔터프라이즈 환경에서 한 사용자의 Permission이 수백 개에 달하면, JWT에 전부 담을 경우 HTTP Header Size Limit(8KB)을 초과하여 `431 Request Header Fields Too Large`가 발생한다.

**원칙**: JWT에는 거친 수준의 OAuthScope만 담고, 세밀한 Permission은 별도 채널로 전달한다.

| 방안 | JWT 내용 | Permission 조회 | 적합한 상황 |
|------|---------|----------------|-----------|
| **A. Introspection** | scope만 | Resource Server가 `/introspect` 호출 또는 Redis 캐시 | Permission 수가 많고, 실시간 권한 변경이 필요 |
| **B. Opaque Token** | 토큰 자체에 정보 없음 | 매 요청마다 IDP에 조회 | 보안 최우선, 토큰 탈취 위험 최소화 |
| **C. Permission이 적은 경우** | scope + permissions 둘 다 | 불필요 | Permission 수십 개 이하, 단순한 서비스 |

본 보일러플레이트는 **방안 A를 기본**으로 한다:

```
JWT Claims:
{
  "sub": "user-123",
  "tid": "tenant-abc",           ← 멀티테넌트 식별 (Microsoft Entra 선례)
  "scope": "read write",         ← 거친 수준만
  "client_id": "mobile-app"
}

Resource Server:
1. JWT의 scope로 1차 필터
2. Permission이 필요하면 IDP의 /introspect 또는 캐시에서 조회
3. 세밀한 permission으로 2차 판단
```

### 4.5 외부 Resource Server 권한 갱신 전략

외부 Resource Server는 다른 JVM이므로 Spring Modulith 이벤트가 닿지 않는다. 외부 큐(Kafka 등) 없이 OAuth2 자체 메커니즘으로 권한 갱신을 처리한다.

**짧은 Access Token TTL + Refresh 순환 (기본):**

```
Access Token TTL: 5~15분
Refresh Token: 장기 유효

1. Resource Server가 Access Token 검증 → 만료됨
2. Client가 Refresh Token으로 새 Access Token 요청
3. IDP가 그 시점의 최신 Permission으로 새 토큰 발급
4. 권한이 박탈되었으면 새 토큰에 해당 Permission 없음
→ 최대 지연 = Access Token TTL
```

**Token Revocation (긴급 — 강제 로그아웃, 권한 박탈):**

```
1. 관리자가 IDP에서 권한 박탈 또는 강제 로그아웃 실행
2. IDP가 해당 토큰을 Revocation List에 등록
3. Resource Server가 매 요청 시 /introspect 호출 (또는 Revocation List 확인)
4. 즉시 차단
```

**프로젝트 성장 단계별 전략:**

| 단계 | 인프라 | 내부 BC 간 | 외부 Resource Server |
|------|--------|----------|-------------------|
| **초기** | Spring Modulith만 | Modulith 이벤트 (in-process) | 짧은 TTL + Revocation |
| **성장기** | + Redis | Modulith 이벤트 + Redis pub/sub | Redis 캐시 + 이벤트 무효화 |
| **확장기** | + Kafka | Modulith Externalization → Kafka | Kafka 구독 또는 OpenID CAEP |

> 코드 변경 없이 인프라만 교체된다. Modulith Event Externalization은 설정만 바꾸면 in-process → Kafka/RabbitMQ로 전환.
> 외부 서비스에 대한 실시간 보안 이벤트 전파(세션 무효화 등)가 필요하면 OpenID CAEP(Continuous Access Evaluation Protocol)를 검토한다.

---

## 5. ScopedValue 컨텍스트 전파

### 5.1 공존 전략

Spring Security의 SecurityContextHolder(ThreadLocal)와 Java 25 ScopedValue를 공존시킨다. Spring이 관리하는 것은 Spring에 맡기고, 비즈니스 컨텍스트만 ScopedValue로 전파한다.

| 데이터 | 메커니즘 | 이유 |
|--------|---------|------|
| SecurityContext (Spring Security) | SecurityContextHolder (ThreadLocal) | Spring Security 7 기본. 건드리지 않음. |
| traceId | OpenTelemetry (자동) | W3C Trace Context 표준. ScopedValue에 넣지 않음. |
| userId | ScopedValue | Filter에서 바인딩. Domain/Application에서 읽기. |
| tenantId | ScopedValue | JWT `tid` claim에서 추출. 멀티테넌트 격리. |
| permissions | ScopedValue | Filter에서 토큰 파싱 후 바인딩. |

### 5.2 구현

```java
// 컨텍스트 정의 — 비즈니스 컨텍스트만. traceId는 OpenTelemetry가 자동 관리.
public record RequestContext(
    UserId userId,
    TenantId tenantId,
    Set<Permission> permissions
) {}

public final class RequestScope {
    public static final ScopedValue<RequestContext> CTX = ScopedValue.newInstance();
    private RequestScope() {}
}

// Adapter — Filter에서 바인딩 (JWT claim → Java 풀네임 매핑)
public class SecurityFilter implements Filter {
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) {
        var token = extractToken(req);
        var ctx = new RequestContext(
            new UserId(token.getClaim("sub")),           // sub → userId
            new TenantId(token.getClaim("tid")),         // tid → tenantId
            token.permissions()
        );
        ScopedValue.where(RequestScope.CTX, ctx)
            .run(() -> chain.doFilter(req, res));
    }
}

// Application — 어디서든 접근
var ctx = RequestScope.CTX.get();
var userId = ctx.userId();
var tenantId = ctx.tenantId();
var permissions = ctx.permissions();
// traceId가 필요하면? → Application에서 필요 없음. OpenTelemetry가 인프라에서 자동 처리.
```

### 5.3 제약

- ScopedValue는 **불변**이다. 바인딩 후 변경 불가.
- StructuredTaskScope로 생성된 자식 스레드에 **자동 상속**된다.
- Spring Security의 SecurityContextHolder를 ScopedValue로 교체하지 않는다 (Spring 공식 미지원, 2026.04 기준).
- 비동기 처리는 **StructuredTaskScope 기반의 구조적 동시성만 허용**한다. `CompletableFuture`, `@Async`, `ExecutorService.submit()` 등 비구조적 백그라운드 스레드에서는 ScopedValue 바인딩이 유실된다. MUST NOT 사용.

### 5.4 비동기 경계 전파와 DomainEvent

ScopedValue는 **동일 스레드 트리 내에서만** 자동 전파된다. 메시지 큐, 이벤트 버스, 비동기 I/O 경계를 넘을 때는 자동 전파되지 않는다.

#### DomainEvent — 비즈니스 페이로드만

DomainEvent 필수 5필드는 **비즈니스 관심사**만 담는다 (정본: Part 2 §8).

```java
public interface DomainEvent {
    UUID eventId();           // 멱등성 키 — 소비자 중복 처리 방지
    String eventType();       // 라우팅 키 — 역직렬화 대상 결정, 메시지 큐 라우팅
    UUID aggregateId();       // 파티셔닝 키 — 동일 Aggregate 이벤트 순서 보장
    Instant occurredAt();     // 발생 시각 — 시간순 정렬, 감사
    long aggregateVersion();  // 낙관적 락 — 동시성 제어, 이벤트 누락 감지
}
```

다음은 DomainEvent **페이로드에 포함하지 않는다**:

| 데이터 | 이유 | 전달 방식 |
|--------|------|----------|
| userId (요청자) | 요청 컨텍스트. 비즈니스 페이로드 아님. | 메시지 헤더 (Adapter) |
| tenantId | 요청 컨텍스트. 비즈니스 페이로드 아님. | 메시지 헤더 (Adapter) |
| traceId | 인프라 관심사. | 메시지 헤더 (OpenTelemetry 자동) |

#### 메시지 헤더 전파 — Adapter 책임

Persistence Adapter가 `pullDomainEvents()` → Outbox 저장 시, ScopedValue에서 요청 컨텍스트를 추출하여 **메시지 헤더**에 주입한다.

```java
// Adapter — Outbox 저장 시 헤더 주입
public class UserPersistenceAdapter implements SaveUserPort {
    public void save(User user) {
        var events = user.pullDomainEvents();
        var ctx = RequestScope.CTX.get();

        for (var event : events) {
            outboxRepository.save(new OutboxEntry(
                event,                              // 비즈니스 페이로드 (5필드 + 도메인 데이터)
                Map.of(                             // 메시지 헤더 (요청 컨텍스트)
                    "userId", ctx.userId().value().toString(),
                    "tenantId", ctx.tenantId().value().toString()
                )
                // traceId는 OpenTelemetry가 자동 주입 — 명시 불필요
            ));
        }
    }
}
```

#### 소비자 측 — 헤더에서 컨텍스트 복원

다른 BC(또는 외부 서비스)가 이벤트를 수신할 때, 메시지 헤더에서 컨텍스트를 복원한다.

```java
// 소비자 Adapter — 이벤트 수신 시 헤더에서 컨텍스트 복원
public class NotificationEventListener {
    public void onUserRegistered(Message message) {
        var userId = new UserId(UUID.fromString(message.header("userId")));
        var tenantId = new TenantId(message.header("tenantId"));
        var permissions = Set.<Permission>of(); // 이벤트 소비자는 권한 불필요

        var ctx = new RequestContext(userId, tenantId, permissions);
        ScopedValue.where(RequestScope.CTX, ctx)
            .run(() -> handleEvent(message.payload()));
    }
}
```

#### 전파 경로 요약

```
ScopedValue 자동 전파:
  StructuredTaskScope.fork()  → ✅ 자동 상속
  Virtual Thread 내부 호출     → ✅ 자동 상속

메시지 헤더로 명시적 변환 (Adapter 책임):
  Outbox → 메시지 큐 (Kafka, RabbitMQ)  → userId, tenantId 헤더 주입
  Modulith EventPublication              → 메타데이터에 포함
  외부 HTTP 호출                          → HTTP 헤더에 userId, tenantId 주입

OpenTelemetry 자동 전파:
  traceId → 모든 경계에서 자동 주입 (별도 구현 불필요)
```

이 규칙은 Part 10(Observability)의 컨텍스트 전파 전략과 동일하다.

---

## 6. Resource Server에서의 인가 판단

### 6.1 2단계 판단

IDP가 아닌 다른 BC(또는 외부 서비스)가 Resource Server로 동작할 때:

```
1단계 (Scope):     "이 앱의 토큰에 write scope가 있는가?" → Filter/Interceptor
2단계 (Permission): "이 사용자가 user:create 권한이 있는가?" → Application 계층
```

### 6.2 다른 BC에서의 Policy Port 패턴

```java
// Notification BC — Application 계층 Output Port
public interface AuthorizationPolicy {
    void checkPermission(String action);
}

// Notification BC — Adapter 계층
public class ScopedValueAuthorizationPolicy implements AuthorizationPolicy {
    public void checkPermission(String action) {
        var permissions = RequestScope.CTX.get().permissions();
        if (permissions.stream().noneMatch(p -> p.value().equals(action))) {
            throw new AccessDeniedException(action);
        }
    }
}

// Notification BC — Application 계층 UseCase
public class SendNotificationService implements SendNotificationUseCase {
    private final AuthorizationPolicy policy;

    public void execute(SendNotificationCommand cmd) {
        policy.checkPermission("notification:send");
        // 비즈니스 로직 실행
    }
}
```

---

## 7. 업계 표준 및 비교

### 7.1 사실

| 항목 | 표준/현황 |
|------|----------|
| 인증 프로토콜 | OAuth 2.1 (RFC 9126 등) + OIDC 1.0 — 공식 표준 |
| IDP 기본 인가 모델 | OAuth2 Scope + RBAC — 모든 IDP가 기본 지원 |
| 세밀한 인가 모델 | Resource + Scope — Keycloak Authorization Services가 가장 완성된 구현체 |
| Permission 패턴 | `resource:scope` (예: `user:create`) — 사실상 표준 |
| Java ABAC 라이브러리 | 공식 표준: XACML 3.0. 실무: Spring Security SpEL, jCasbin, OPA, Cedar — 지배적 단일 도구 없음 |
| Spring Security + ScopedValue | Spring 공식 미지원 (2026.04). 커뮤니티 POC 존재. |

### 7.2 업계 IDP 비교

| IDP | 기본 모델 | 세밀한 인가 |
|-----|---------|-----------|
| Keycloak | RBAC (Realm/Client Roles) | Authorization Services (Resource + Scope + Policy) |
| Auth0 | RBAC | OpenFGA 통합 (ReBAC) |
| Okta | RBAC (Groups + Scopes) | 제한적 (OAuth Scope 기반) |
| AWS Cognito | RBAC (Groups) | 제한적 (Lambda 확장) |
| **본 프로젝트** | **RBAC (Role + Permission)** | **Resource:Scope Permission (Domain 내장)** |

### 7.3 DDD 인가 배치 비교

| 접근법 | 인가 위치 | 채택 사례 |
|--------|----------|----------|
| Domain 내부 Authorizer | Domain 계층 | Vaughn Vernon 영향권, IDP 서버 |
| UseCase 진입부 RBAC + Output Port ABAC | Application 계층 | Cargo Tracking Revisited |
| Controller/Filter에서 처리 | Adapter 계층 | Vernon의 일부 실무자 |
| **본 프로젝트** | **Identity BC = Domain, 다른 BC = Output Port** | — |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v0.1** | **2026-04-13** | **초안. BC별 인가 배치(§1.4 요청자 vs 대상 분리, §1.5 계층별 접근 규칙). Permission 모델(resource:scope, §2.4 멀티테넌시/소유권/네이밍 원칙). Domain 모델(User, Role, Client, Permission, OAuthScope). 토큰 발급(§4.1 GrantType별 분기 — Authorization Code 교집합, Client Credentials M2M. §4.4 토큰 비대화 Introspection. §4.5 외부 RS 권한 갱신 — 짧은 TTL + Revocation + 성장 단계별 전략). ScopedValue 공존(§5 correlationId 제거/OpenTelemetry, tenantId 추가. §5.3 CompletableFuture/@Async MUST NOT. §5.4 DomainEvent 5필드 비즈니스만, 메시지 헤더 방안 B). 업계 비교.** |
