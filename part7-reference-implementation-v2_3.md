# [Part 7] Reference Implementation — 레퍼런스 구현체

> 순수주의 DDD & 헥사고날 — 구현체편: Identity/Notification/Audit 3개 BC의 전체 동작 코드. Part 1-5 규칙 + Part 4 Spring Modulith 구조의 시연.

**Version: v2.3**

**전제**: 본 문서는 Part 1-5 규칙을 **코드로 증명**한다. 실제 프로젝트는 단일 BC(boilerplate) 8모듈로 시작하지만, 본 레퍼런스는 **멀티 BC 간 Spring Modulith 이벤트 통신 패턴**을 시연하기 위해 Identity/Notification/Audit 3개 BC를 사용한다.

> **실제 프로젝트와의 관계**: 실제 프로젝트 구조(단일 BC, build-logic, PostgreSQL)는 Part 4 §4-6 참조. 본 문서의 코드 패턴은 BC 수와 무관하게 동일하게 적용된다.

---

> **요구 수준 키워드**: 본 문서의 MUST, MUST NOT, SHOULD, SHOULD NOT, MAY는 [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)에 따라 해석한다.

## 목차

1. [Identity BC — Domain 모듈](#1-identity-bc--domain-모듈)
2. [Identity BC — Application 모듈](#2-identity-bc--application-모듈)
3. [Identity BC — Adapter 모듈](#3-identity-bc--adapter-모듈)
4. [Identity BC — Configuration 모듈](#4-identity-bc--configuration-모듈)
5. [boilerplate-shared-event 모듈](#5-shared-event-모듈)
6. [Notification BC — 전체 코드](#6-notification-bc--전체-코드)
7. [Audit BC — 전체 코드](#7-audit-bc--전체-코드)
8. [boilerplate-boot-api 모듈](#8-boilerplate-boot-api-모듈)
9. [이벤트 흐름 시연](#9-이벤트-흐름-시연)

---

## 1. Identity BC — Domain 모듈

> **근거**: Part 1 D-1~D-14, Part 2 §5

### 1.1 Value Object — UserId

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

import java.util.Objects;
import java.util.UUID;

public record UserId(UUID value) {
    private static final java.security.SecureRandom SECURE_RANDOM = new java.security.SecureRandom();

    public UserId {
        Objects.requireNonNull(value, "UserId must not be null");
    }

    public static UserId generate() {
        return new UserId(uuidV7());
    }

    public static UserId of(UUID value) {
        return new UserId(value);
    }

    /** RFC 9562 §5.7 UUIDv7 — Part 1 §4 */
    private static UUID uuidV7() {
        long ts = System.currentTimeMillis();
        long msb = ((ts & 0x0000_FFFF_FFFF_FFFFL) << 16) | (0x7L << 12) | (SECURE_RANDOM.nextLong() & 0x0FFFL);
        long lsb = (0b10L << 62) | (SECURE_RANDOM.nextLong() & 0x3FFF_FFFF_FFFF_FFFFL);
        return new UUID(msb, lsb);
    }
}
```

### 1.2 Value Object — Email

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

import java.util.Objects;

public record Email(String value) {
    public Email {
        Objects.requireNonNull(value, "Email must not be null");
        if (!value.contains("@")) {
            throw new IllegalArgumentException("Invalid email format: " + value);
        }
        if (value.length() > 255) {
            throw new IllegalArgumentException("Email must not exceed 255 characters");
        }
    }
}
```

### 1.3 Value Object — UserName

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

import java.util.Objects;

public record UserName(String value) {
    public UserName {
        Objects.requireNonNull(value, "UserName must not be null");
        if (value.isBlank()) {
            throw new IllegalArgumentException("UserName must not be blank");
        }
        if (value.length() > 100) {
            throw new IllegalArgumentException("UserName must not exceed 100 characters");
        }
    }
}
```

### 1.4 Value Object — HashedPassword, CredentialId, CredentialType

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

import java.util.Objects;

public record HashedPassword(String value) {
    public HashedPassword {
        Objects.requireNonNull(value, "HashedPassword must not be null");
        if (value.isBlank()) {
            throw new IllegalArgumentException("HashedPassword must not be blank");
        }
    }
}
```

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

import java.util.Objects;
import java.util.UUID;

public record CredentialId(UUID value) {
    public CredentialId {
        Objects.requireNonNull(value, "CredentialId must not be null");
    }

    public static CredentialId generate() {
        return new CredentialId(UserId.generate().value()); // UUIDv7 재사용
    }
}
```

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

public enum CredentialType {
    PASSWORD, OTP, PASSKEY
}
```

### 1.5 Enum — UserStatus

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

public enum UserStatus {
    ACTIVE, SUSPENDED, DELETED
}
```

### 1.6 내부 Entity — Credential

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

import java.time.Instant;
import java.util.Objects;

// User Aggregate 내부 Entity — 외부에서 직접 접근 금지
public final class Credential {

    private final CredentialId id;
    private final CredentialType type;
    private final HashedPassword secretValue;
    private final Instant createdAt;

    private Credential(CredentialId id, CredentialType type,
                       HashedPassword secretValue, Instant createdAt) {
        this.id = Objects.requireNonNull(id);
        this.type = Objects.requireNonNull(type);
        this.secretValue = Objects.requireNonNull(secretValue);
        this.createdAt = Objects.requireNonNull(createdAt);
    }

    static Credential create(CredentialType type, HashedPassword secretValue, Instant now) {
        return new Credential(CredentialId.generate(), type, secretValue, now);
    }

    static Credential reconstitute(CredentialId id, CredentialType type,
                                    HashedPassword secretValue, Instant createdAt) {
        return new Credential(id, type, secretValue, createdAt);
    }

    public CredentialId id() { return id; }
    public CredentialType type() { return type; }
    public HashedPassword secretValue() { return secretValue; }
    public Instant createdAt() { return createdAt; }
}
```

> **MUST**: Credential의 `create()`, `reconstitute()`는 package-private. User를 통해서만 생성.

### 1.7 Sealed Event Group

> **DomainEvent 인터페이스 정본**: Part 2 §8. 아래는 Identity BC의 구현체.

```java
package io.github.ppzxc.boilerplate.identity.domain.event;

import java.time.Instant;
import java.util.UUID;

public interface DomainEvent {
    UUID eventId();
    String eventType();
    UUID aggregateId();
    Instant occurredAt();
    long aggregateVersion();
}
```

```java
package io.github.ppzxc.boilerplate.identity.domain.event;

public sealed interface UserEvent extends DomainEvent
    permits UserRegisteredEvent, UserProfileChangedEvent,
            UserSuspendedEvent, UserDeletedEvent,
            UserJoinedTeamEvent,
            CredentialAddedEvent, CredentialRevokedEvent {}
```

```java
package io.github.ppzxc.boilerplate.identity.domain.event;

import java.time.Instant;
import java.util.UUID;

public record UserRegisteredEvent(
    UUID eventId,
    String eventType,
    UUID aggregateId,
    Instant occurredAt,
    long aggregateVersion,
    String email,
    String userName
) implements UserEvent {
    public UserRegisteredEvent(UUID userId, String email, String userName,
                                long version, Instant now) {
        this(UserId.generate().value(), "UserRegisteredEvent",
             userId, now, version, email, userName);
    }
}
```

```java
package io.github.ppzxc.boilerplate.identity.domain.event;

import java.time.Instant;
import java.util.UUID;

public record UserDeletedEvent(
    UUID eventId, String eventType, UUID aggregateId,
    Instant occurredAt, long aggregateVersion
) implements UserEvent {
    public UserDeletedEvent(UUID userId, long version, Instant now) {
        this(UserId.generate().value(), "UserDeletedEvent",
             userId, now, version);
    }
}
```

> 나머지 이벤트(UserProfileChangedEvent, UserSuspendedEvent, CredentialAddedEvent, CredentialRevokedEvent)도 동일 패턴.

```java
package io.github.ppzxc.boilerplate.identity.domain.event;

import java.time.Instant;
import java.util.UUID;

// 같은 BC 내 다른 Aggregate(Team) 연계를 위한 Domain Event
public record UserJoinedTeamEvent(
    UUID eventId, String eventType, UUID aggregateId,
    Instant occurredAt, long aggregateVersion,
    UUID teamId
) implements UserEvent {
    public UserJoinedTeamEvent(UUID userId, UUID teamId, long version, Instant now) {
        this(UUID.randomUUID(), "UserJoinedTeamEvent",
             userId, now, version, teamId);
    }
}
```

### 1.8 Sealed Exception Group

```java
package io.github.ppzxc.boilerplate.identity.domain.exception;

public sealed class UserException extends RuntimeException
    permits UserNotFoundException, UserAlreadyExistsException,
            UserNotActiveException, InvalidCredentialException {
    protected UserException(String message) { super(message); }
}

public final class UserNotFoundException extends UserException {
    public UserNotFoundException(String userId) {
        super("User not found: " + userId);
    }
}

public final class UserAlreadyExistsException extends UserException {
    public UserAlreadyExistsException(String email) {
        super("User already exists with email: " + email);
    }
}

public final class UserNotActiveException extends UserException {
    public UserNotActiveException(String userId) {
        super("User is not active: " + userId);
    }
}

public final class InvalidCredentialException extends UserException {
    public InvalidCredentialException(String credentialId) {
        super("Invalid credential: " + credentialId);
    }
}
```

### 1.9 Aggregate Root — User

> **정본(Canonical)**: 본 코드가 User Aggregate의 유일한 정본이다. Part 2/3의 User 코드는 패턴 설명용 간략 예시이며, 필드 구성이 본 코드와 다를 수 있다.

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

import io.github.ppzxc.boilerplate.identity.domain.event.*;
import io.github.ppzxc.boilerplate.identity.domain.exception.*;
import java.time.Instant;
import java.util.*;

public final class User {

    private final UserId id;
    private UserName name;
    private Email email;
    private UserStatus status;
    private final List<Credential> credentials;
    private long version;

    private final List<UserEvent> domainEvents = new ArrayList<>();

    private User(UserId id, UserName name, Email email,
                 UserStatus status, List<Credential> credentials, long version) {
        this.id = Objects.requireNonNull(id);
        this.name = Objects.requireNonNull(name);
        this.email = Objects.requireNonNull(email);
        this.status = Objects.requireNonNull(status);
        this.credentials = new ArrayList<>(Objects.requireNonNull(credentials));
        this.version = version;
    }

    // === 팩토리 메서드 ===

    /** 신규 생성 — 비즈니스 행위, 이벤트 발행 */
    public static User create(UserName name, Email email,
                               HashedPassword password, Instant now) {
        var user = new User(
            UserId.generate(), name, email,
            UserStatus.ACTIVE, List.of(), 0L
        );
        var credential = Credential.create(CredentialType.PASSWORD, password, now);
        user.credentials.add(credential);
        user.registerEvent(new UserRegisteredEvent(
            user.id.value(), email.value(), name.value(), user.version, now
        ));
        return user;
    }

    /** DB 복원 — 기술적 복원, 이벤트 미발행 */
    public static User reconstitute(UserId id, UserName name, Email email,
                                     UserStatus status, List<Credential> credentials,
                                     long version) {
        return new User(id, name, email, status, credentials, version);
    }

    // === 행위 메서드 ===

    public void changeProfile(UserName newName, Instant now) {
        Objects.requireNonNull(newName);
        requireActive();
        this.name = newName;
        registerEvent(new UserProfileChangedEvent(
            id.value(), newName.value(), version, now
        ));
    }

    public void suspend(Instant now) {
        requireActive();
        this.status = UserStatus.SUSPENDED;
        registerEvent(new UserSuspendedEvent(id.value(), version, now));
    }

    public void delete(Instant now) {
        if (this.status == UserStatus.DELETED) {
            throw new UserNotActiveException(id.value().toString());
        }
        this.status = UserStatus.DELETED;
        registerEvent(new UserDeletedEvent(id.value(), version, now));
    }

    public void addCredential(CredentialType type, HashedPassword secret, Instant now) {
        Objects.requireNonNull(type);
        Objects.requireNonNull(secret);
        requireActive();
        var credential = Credential.create(type, secret, now);
        this.credentials.add(credential);
        registerEvent(new CredentialAddedEvent(
            id.value(), credential.id().value(), type.name(), version, now
        ));
    }

    public void revokeCredential(CredentialId credentialId, Instant now) {
        Objects.requireNonNull(credentialId);
        requireActive();
        boolean removed = credentials.removeIf(c -> c.id().equals(credentialId));
        if (!removed) {
            throw new InvalidCredentialException(credentialId.value().toString());
        }
        registerEvent(new CredentialRevokedEvent(
            id.value(), credentialId.value(), version, now
        ));
    }

    // 같은 BC 내 다른 Aggregate(Team) 연계 — A-9: 1TX=1Aggregate
    // User 측에서 "팀에 가입했다"를 기록하고 이벤트 발행
    // Team 측의 "멤버 추가"는 adapter-input-event에서 별도 TX로 처리
    public void joinTeam(TeamId teamId, Instant now) {
        Objects.requireNonNull(teamId);
        requireActive();
        registerEvent(new UserJoinedTeamEvent(id.value(), teamId.value(), version, now));
    }

    // === 이벤트 수거 ===

    public List<UserEvent> pullDomainEvents() {
        var events = List.copyOf(domainEvents);
        domainEvents.clear();
        return events;
    }

    // === private ===

    private void requireActive() {
        if (this.status != UserStatus.ACTIVE) {
            throw new UserNotActiveException(id.value().toString());
        }
    }

    private void registerEvent(UserEvent event) {
        domainEvents.add(event);
    }

    // === Getter ===

    public UserId id() { return id; }
    public UserName name() { return name; }
    public Email email() { return email; }
    public UserStatus status() { return status; }
    public List<Credential> credentials() { return Collections.unmodifiableList(credentials); }
    public long version() { return version; }
}
```

---

### 1.10 Team Aggregate — Value Objects

> **같은 BC 내 두 번째 Aggregate Root.** User와 Team은 ID 참조만 (D-9). 1 TX = 1 Aggregate (A-9).

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

public record TeamId(UUID value) {
    public TeamId { Objects.requireNonNull(value, "TeamId must not be null"); }
    public static TeamId generate() { return new TeamId(UserId.uuidV7()); }
}
```

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

public record TeamName(String value) {
    public TeamName {
        Objects.requireNonNull(value);
        if (value.isBlank() || value.length() > 50)
            throw new IllegalArgumentException("TeamName must be 1~50 chars");
    }
}
```

### 1.11 Team Aggregate Root

```java
package io.github.ppzxc.boilerplate.identity.domain.model;

import io.github.ppzxc.boilerplate.identity.domain.event.*;
import io.github.ppzxc.boilerplate.identity.domain.exception.*;
import java.time.Instant;
import java.util.*;

public class Team {

    private TeamId id;
    private TeamName name;
    private final List<UserId> memberIds = new ArrayList<>();
    private int maxMembers;
    private long version;
    private final List<TeamEvent> domainEvents = new ArrayList<>();

    private Team() {}

    // === Factory ===

    public static Team create(TeamName name, int maxMembers, Instant now) {
        Objects.requireNonNull(name);
        Objects.requireNonNull(now);
        var team = new Team();
        team.id = TeamId.generate();
        team.name = name;
        team.maxMembers = maxMembers;
        team.version = 0L;
        team.registerEvent(new TeamCreatedEvent(team.id.value(), name.value(), team.version, now));
        return team;
    }

    public static Team reconstitute(TeamId id, TeamName name, List<UserId> memberIds,
                                     int maxMembers, long version) {
        var team = new Team();
        team.id = id;
        team.name = name;
        team.memberIds.addAll(memberIds);
        team.maxMembers = maxMembers;
        team.version = version;
        return team;
    }

    // === 행위 ===

    // adapter-input-event의 TeamEventHandler가 UserJoinedTeamEvent 수신 후 호출
    public void addMember(UserId userId, Instant now) {
        Objects.requireNonNull(userId);
        if (memberIds.contains(userId)) {
            throw new DuplicateTeamMemberException(userId.value().toString());
        }
        if (memberIds.size() >= maxMembers) {
            throw new TeamFullException(id.value().toString(), maxMembers);
        }
        memberIds.add(userId);
        registerEvent(new MemberAddedEvent(id.value(), userId.value(), version, now));
    }

    // === 이벤트 수거 ===

    public List<TeamEvent> pullDomainEvents() {
        var events = List.copyOf(domainEvents);
        domainEvents.clear();
        return events;
    }

    private void registerEvent(TeamEvent event) { domainEvents.add(event); }

    // === Getter ===

    public TeamId id() { return id; }
    public TeamName name() { return name; }
    public List<UserId> memberIds() { return Collections.unmodifiableList(memberIds); }
    public int maxMembers() { return maxMembers; }
    public long version() { return version; }
}
```

### 1.12 Sealed TeamEvent

```java
package io.github.ppzxc.boilerplate.identity.domain.event;

public sealed interface TeamEvent extends DomainEvent
    permits TeamCreatedEvent, MemberAddedEvent {}
```

```java
package io.github.ppzxc.boilerplate.identity.domain.event;

import java.time.Instant;
import java.util.UUID;

public record TeamCreatedEvent(
    UUID eventId, String eventType, UUID aggregateId,
    Instant occurredAt, long aggregateVersion,
    String teamName
) implements TeamEvent {
    public TeamCreatedEvent(UUID teamId, String teamName, long version, Instant now) {
        this(UUID.randomUUID(), "TeamCreatedEvent", teamId, now, version, teamName);
    }
}
```

```java
package io.github.ppzxc.boilerplate.identity.domain.event;

import java.time.Instant;
import java.util.UUID;

public record MemberAddedEvent(
    UUID eventId, String eventType, UUID aggregateId,
    Instant occurredAt, long aggregateVersion,
    UUID userId
) implements TeamEvent {
    public MemberAddedEvent(UUID teamId, UUID userId, long version, Instant now) {
        this(UUID.randomUUID(), "MemberAddedEvent", teamId, now, version, userId);
    }
}
```

### 1.13 Sealed TeamException

```java
package io.github.ppzxc.boilerplate.identity.domain.exception;

public sealed class TeamException extends RuntimeException
    permits TeamNotFoundException, TeamFullException, DuplicateTeamMemberException {
    protected TeamException(String message) { super(message); }
}

public final class TeamNotFoundException extends TeamException {
    public TeamNotFoundException(String teamId) { super("Team not found: " + teamId); }
}
public final class TeamFullException extends TeamException {
    public TeamFullException(String teamId, int max) { super("Team " + teamId + " is full (max=" + max + ")"); }
}
public final class DuplicateTeamMemberException extends TeamException {
    public DuplicateTeamMemberException(String userId) { super("Already a member: " + userId); }
}
```

---

## 2. Identity BC — Application 모듈

> **근거**: Part 1 A-1~A-11, Part 3 §5

### 2.1 Output Port (3분할)

```java
package io.github.ppzxc.boilerplate.identity.application.port.output;

import io.github.ppzxc.boilerplate.identity.domain.model.Email;
import io.github.ppzxc.boilerplate.identity.domain.model.User;
import io.github.ppzxc.boilerplate.identity.domain.model.UserId;
import java.util.Optional;

public interface LoadUserPort {
    Optional<User> findById(UserId id);
    Optional<User> findByEmail(Email email);
    boolean existsByEmail(Email email);
}
```

```java
package io.github.ppzxc.boilerplate.identity.application.port.output;

import io.github.ppzxc.boilerplate.identity.domain.model.User;

public interface SaveUserPort {
    void save(User user);
}
```

```java
package io.github.ppzxc.boilerplate.identity.application.port.output;

import java.util.Optional;

public interface UserQueryPort {
    Optional<UserSummaryResult> findSummaryById(String userId);
}
```

### 2.2 Input Port + Command + Result

```java
package io.github.ppzxc.boilerplate.identity.application.port.input;

import io.github.ppzxc.boilerplate.identity.application.dto.command.RegisterUserCommand;
import io.github.ppzxc.boilerplate.identity.application.dto.result.UserResult;

public interface RegisterUserUseCase {
    UserResult execute(RegisterUserCommand command);
}
```

```java
package io.github.ppzxc.boilerplate.identity.application.dto.command;

// 원시 타입만 — Part 1 A-7
public record RegisterUserCommand(
    String name,
    String email,
    String rawPassword
) {}
```

```java
package io.github.ppzxc.boilerplate.identity.application.dto.result;

public record UserResult(
    String userId,
    String name,
    String email,
    String status
) {}
```

### 2.3 Application Service — RegisterUserService

```java
package io.github.ppzxc.boilerplate.identity.application.service;

import io.github.ppzxc.boilerplate.identity.application.dto.command.RegisterUserCommand;
import io.github.ppzxc.boilerplate.identity.application.dto.result.UserResult;
import io.github.ppzxc.boilerplate.identity.application.port.input.RegisterUserUseCase;
import io.github.ppzxc.boilerplate.identity.application.port.output.LoadUserPort;
import io.github.ppzxc.boilerplate.identity.application.port.output.SaveUserPort;
import io.github.ppzxc.boilerplate.identity.domain.exception.UserAlreadyExistsException;
import io.github.ppzxc.boilerplate.identity.domain.model.*;
import java.time.Clock;

public class RegisterUserService implements RegisterUserUseCase {

    private final LoadUserPort loadUserPort;
    private final SaveUserPort saveUserPort;
    private final Clock clock;

    public RegisterUserService(LoadUserPort loadUserPort,
                                SaveUserPort saveUserPort,
                                Clock clock) {
        this.loadUserPort = loadUserPort;
        this.saveUserPort = saveUserPort;
        this.clock = clock;
    }

    @Override
    public UserResult execute(RegisterUserCommand command) {
        // 1. 원시 타입 → VO 변환
        var email = new Email(command.email());
        var name = new UserName(command.name());
        var password = new HashedPassword(command.rawPassword()); // 실제: 해싱 처리

        // 2. 중복 체크 (Application이 수행 — Part 1 D-11)
        if (loadUserPort.existsByEmail(email)) {
            throw new UserAlreadyExistsException(email.value());
        }

        // 3. 도메인 행위 위임
        var user = User.create(name, email, password, clock.instant());

        // 4. 저장 (이벤트는 Adapter가 pullDomainEvents()로 수거)
        saveUserPort.save(user);

        return new UserResult(
            user.id().value().toString(),
            user.name().value(),
            user.email().value(),
            user.status().name()
        );
    }
}
```

> **MUST NOT**: `@Transactional` 금지 (Part 1 A-4). TX는 Configuration 프록시에서 적용.

### 2.4 Application Service — DeleteUserService

```java
package io.github.ppzxc.boilerplate.identity.application.service;

import io.github.ppzxc.boilerplate.identity.application.dto.command.DeleteUserCommand;
import io.github.ppzxc.boilerplate.identity.application.port.input.DeleteUserUseCase;
import io.github.ppzxc.boilerplate.identity.application.port.output.LoadUserPort;
import io.github.ppzxc.boilerplate.identity.application.port.output.SaveUserPort;
import io.github.ppzxc.boilerplate.identity.domain.exception.UserNotFoundException;
import io.github.ppzxc.boilerplate.identity.domain.model.UserId;
import java.time.Clock;
import java.util.UUID;

public class DeleteUserService implements DeleteUserUseCase {

    private final LoadUserPort loadUserPort;
    private final SaveUserPort saveUserPort;
    private final Clock clock;

    public DeleteUserService(LoadUserPort loadUserPort,
                              SaveUserPort saveUserPort, Clock clock) {
        this.loadUserPort = loadUserPort;
        this.saveUserPort = saveUserPort;
        this.clock = clock;
    }

    @Override
    public void execute(DeleteUserCommand command) {
        var userId = UserId.of(UUID.fromString(command.userId()));
        var user = loadUserPort.findById(userId)
            .orElseThrow(() -> new UserNotFoundException(command.userId()));

        user.delete(clock.instant());
        saveUserPort.save(user);
    }
}
```

### 2.5 Team Port (3분할)

```java
package io.github.ppzxc.boilerplate.identity.application.port.output;

import io.github.ppzxc.boilerplate.identity.domain.model.Team;
import io.github.ppzxc.boilerplate.identity.domain.model.TeamId;
import java.util.Optional;

public interface LoadTeamPort {
    Optional<Team> findById(TeamId id);
}
```

```java
package io.github.ppzxc.boilerplate.identity.application.port.output;

import io.github.ppzxc.boilerplate.identity.domain.model.Team;

public interface SaveTeamPort {
    void save(Team team);
}
```

### 2.6 JoinTeamUseCase — User 측 (TX1)

> User가 팀에 가입. User Aggregate만 수정. Team은 이벤트로 비동기 처리 (A-9).

```java
package io.github.ppzxc.boilerplate.identity.application.port.input;

public interface JoinTeamUseCase {
    void execute(JoinTeamCommand command);
}
```

```java
package io.github.ppzxc.boilerplate.identity.application.dto.command;

public record JoinTeamCommand(String userId, String teamId) {}
```

```java
package io.github.ppzxc.boilerplate.identity.application.service;

public class JoinTeamService implements JoinTeamUseCase {

    private final LoadUserPort loadUserPort;
    private final SaveUserPort saveUserPort;
    private final Clock clock;

    // 생성자 생략 (Part 1 D-2: @Inject 금지, Configuration에서 주입)

    @Override
    public void execute(JoinTeamCommand command) {
        var userId = new UserId(UUID.fromString(command.userId()));
        var teamId = new TeamId(UUID.fromString(command.teamId()));

        var user = loadUserPort.findById(userId)
            .orElseThrow(() -> new UserNotFoundException(command.userId()));

        user.joinTeam(teamId, clock.instant());
        // → UserJoinedTeamEvent 발행
        saveUserPort.save(user);
        // TX1 COMMIT → Modulith가 UserJoinedTeamEvent를 adapter-input-event로 디스패치
    }
}
```

### 2.7 AddTeamMemberUseCase — Team 측 (TX2, 이벤트 수신 후)

> adapter-input-event의 TeamEventHandler가 호출. 별도 TX.

```java
package io.github.ppzxc.boilerplate.identity.application.port.input;

public interface AddTeamMemberUseCase {
    void execute(AddTeamMemberCommand command);
}
```

```java
package io.github.ppzxc.boilerplate.identity.application.dto.command;

public record AddTeamMemberCommand(String teamId, String userId) {}
```

```java
package io.github.ppzxc.boilerplate.identity.application.service;

public class AddTeamMemberService implements AddTeamMemberUseCase {

    private final LoadTeamPort loadTeamPort;
    private final SaveTeamPort saveTeamPort;
    private final Clock clock;

    @Override
    public void execute(AddTeamMemberCommand command) {
        var teamId = new TeamId(UUID.fromString(command.teamId()));
        var userId = new UserId(UUID.fromString(command.userId()));

        var team = loadTeamPort.findById(teamId)
            .orElseThrow(() -> new TeamNotFoundException(command.teamId()));

        team.addMember(userId, clock.instant());
        // → MemberAddedEvent 발행
        saveTeamPort.save(team);
        // TX2 COMMIT
    }
}
```

---

## 3. Identity BC — Adapter 모듈

### 3.1 PersistenceAdapter (SaveUserPort + LoadUserPort 구현)

```java
package io.github.ppzxc.boilerplate.identity.adapter.output.persistence;

import io.github.ppzxc.boilerplate.identity.application.port.output.LoadUserPort;
import io.github.ppzxc.boilerplate.identity.application.port.output.SaveUserPort;
import io.github.ppzxc.boilerplate.identity.domain.event.UserEvent;
import io.github.ppzxc.boilerplate.identity.domain.exception.OptimisticLockException;
import io.github.ppzxc.boilerplate.identity.domain.model.*;
import org.jooq.DSLContext;
import org.springframework.context.ApplicationEventPublisher;
import java.util.Optional;

public class UserPersistenceAdapter implements SaveUserPort, LoadUserPort {

    private final DSLContext dsl;
    private final UserPersistenceMapper mapper;
    private final ApplicationEventPublisher eventPublisher;

    public UserPersistenceAdapter(DSLContext dsl,
                                   UserPersistenceMapper mapper,
                                   ApplicationEventPublisher eventPublisher) {
        this.dsl = dsl;
        this.mapper = mapper;
        this.eventPublisher = eventPublisher;
    }

    @Override
    public void save(User user) {
        // 1. Entity → DB 저장 (jOOQ)
        var record = mapper.toRecord(user);
        int affected = dsl.insertInto(USERS)
            .set(record)
            .onDuplicateKeyUpdate()
            .set(record)
            // Part 1 AD-7: version 조건절 필수
            .where(USERS.VERSION.eq(user.version()))
            .execute();

        if (affected == 0 && user.version() > 0) {
            throw new OptimisticLockException("User", user.id().value().toString());
        }

        // 2. Credential 저장
        mapper.saveCredentials(dsl, user);

        // 3. Domain Event → Spring ApplicationEvent 발행
        //    Modulith Event Publication Registry가 같은 TX에서 event_publication에 저장
        for (UserEvent event : user.pullDomainEvents()) {
            eventPublisher.publishEvent(event);
        }
    }

    @Override
    public Optional<User> findById(UserId id) {
        // jOOQ 조회 → reconstitute()로 복원
        return dsl.selectFrom(USERS)
            .where(USERS.PUBLIC_ID.eq(id.value()))
            .fetchOptional()
            .map(record -> {
                var credentials = mapper.loadCredentials(dsl, record.get(USERS.ID));
                return mapper.toDomain(record, credentials);
            });
    }

    @Override
    public Optional<User> findByEmail(Email email) {
        return dsl.selectFrom(USERS)
            .where(USERS.EMAIL.eq(email.value()))
            .fetchOptional()
            .map(record -> {
                var credentials = mapper.loadCredentials(dsl, record.get(USERS.ID));
                return mapper.toDomain(record, credentials);
            });
    }

    @Override
    public boolean existsByEmail(Email email) {
        return dsl.fetchExists(
            dsl.selectFrom(USERS).where(USERS.EMAIL.eq(email.value()))
        );
    }
}
```

> **핵심 변경**: `pullDomainEvents()` 후 `eventPublisher.publishEvent(event)`로 발행. Spring Modulith가 `event_publication` 테이블에 같은 TX로 저장한다.

### 3.2 UserPersistenceMapper (AD-4, AD-5)

```java
package io.github.ppzxc.boilerplate.identity.adapter.output.persistence;

import io.github.ppzxc.boilerplate.identity.domain.model.*;
import org.jooq.DSLContext;
import org.jooq.Record;
import java.util.List;
import java.util.UUID;

class UserPersistenceMapper {

    // === Domain → DB (AD-4: 명시적 매핑) ===

    org.jooq.Record toRecord(User user) {
        var r = new UsersRecord();
        r.setId(user.id().value());
        r.setName(user.name().value());
        r.setEmail(user.email().value());
        r.setStatus(user.status().name());
        r.setVersion(user.version() + 1);  // DB 저장 시 version 증가
        return r;
    }

    // === DB → Domain (AD-5: reconstitute() 사용) ===

    User toDomain(Record record, List<Credential> credentials) {
        return User.reconstitute(
            new UserId(record.get(USERS.ID)),
            new UserName(record.get(USERS.NAME)),
            new Email(record.get(USERS.EMAIL)),
            UserStatus.valueOf(record.get(USERS.STATUS)),
            credentials,
            record.get(USERS.VERSION)
        );
    }

    // === Credential 하위 Entity ===

    void saveCredentials(DSLContext dsl, User user) {
        for (Credential cred : user.credentials()) {
            dsl.insertInto(CREDENTIALS)
                .set(CREDENTIALS.ID, cred.id().value())
                .set(CREDENTIALS.USER_ID, user.id().value())
                .set(CREDENTIALS.TYPE, cred.type().name())
                .set(CREDENTIALS.HASHED_VALUE, cred.hashedPassword().value())
                .onDuplicateKeyIgnore()
                .execute();
        }
    }

    List<Credential> loadCredentials(DSLContext dsl, UUID userId) {
        return dsl.selectFrom(CREDENTIALS)
            .where(CREDENTIALS.USER_ID.eq(userId))
            .fetch(r -> Credential.reconstitute(
                new CredentialId(r.get(CREDENTIALS.ID)),
                CredentialType.valueOf(r.get(CREDENTIALS.TYPE)),
                new HashedPassword(r.get(CREDENTIALS.HASHED_VALUE))
            ));
    }
}
```

> **AD-4 준수**: Domain ↔ DB 변환은 Mapper가 전담. PersistenceAdapter에 변환 로직 금지.
> **AD-5 준수**: DB 로드 시 `User.reconstitute()`, `Credential.reconstitute()` 호출. public 생성자/create() 금지.

### 3.3 Controller

```java
package io.github.ppzxc.boilerplate.identity.adapter.input.web;

import io.github.ppzxc.boilerplate.identity.application.dto.command.RegisterUserCommand;
import io.github.ppzxc.boilerplate.identity.application.dto.command.DeleteUserCommand;
import io.github.ppzxc.boilerplate.identity.application.port.input.RegisterUserUseCase;
import io.github.ppzxc.boilerplate.identity.application.port.input.DeleteUserUseCase;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.net.URI;
import java.util.Map;

@RestController
@RequestMapping("/api/identity/users")
class UserController {

    private final RegisterUserUseCase registerUser;
    private final DeleteUserUseCase deleteUser;

    UserController(RegisterUserUseCase registerUser, DeleteUserUseCase deleteUser) {
        this.registerUser = registerUser;
        this.deleteUser = deleteUser;
    }

    @PostMapping
    ResponseEntity<?> register(@RequestBody Map<String, String> body) {
        var result = registerUser.execute(new RegisterUserCommand(
            body.get("name"), body.get("email"), body.get("password")
        ));
        return ResponseEntity
            .created(URI.create("/api/identity/users/" + result.userId()))
            .body(result);
    }

    @DeleteMapping("/{userId}")
    ResponseEntity<?> delete(@PathVariable String userId) {
        deleteUser.execute(new DeleteUserCommand(userId));
        return ResponseEntity.noContent().build();
    }
}
```

### 3.4 adapter-input-event — 같은 BC 내 Aggregate 간 이벤트 수신

> **A-9**: 1 TX = 1 Aggregate. User의 `UserJoinedTeamEvent`를 수신하여 Team Aggregate를 별도 TX로 갱신.

```java
package io.github.ppzxc.boilerplate.identity.adapter.input.event;

import io.github.ppzxc.boilerplate.identity.application.dto.command.AddTeamMemberCommand;
import io.github.ppzxc.boilerplate.identity.application.port.input.AddTeamMemberUseCase;
import io.github.ppzxc.boilerplate.identity.domain.event.UserJoinedTeamEvent;
import org.springframework.modulith.events.ApplicationModuleListener;
import org.springframework.stereotype.Component;

@Component
class TeamEventHandler {

    private final AddTeamMemberUseCase addTeamMemberUseCase;

    TeamEventHandler(AddTeamMemberUseCase addTeamMemberUseCase) {
        this.addTeamMemberUseCase = addTeamMemberUseCase;
    }

    @ApplicationModuleListener
    void on(UserJoinedTeamEvent event) {
        // Domain Event → Command(원시 타입) → UseCase → 별도 TX
        addTeamMemberUseCase.execute(new AddTeamMemberCommand(
            event.teamId().toString(),
            event.aggregateId().toString()
        ));
    }
}
```

> **MUST**: `@ApplicationModuleListener`는 adapter-input-event 모듈에서만 사용. Domain Event → Command(원시 타입) → UseCase 호출. Adapter가 Domain을 직접 참조하지 않는다 (AD-1).

> **BC 내부 vs BC 간 차이**: 이 핸들러는 **같은 BC의 Domain Event**(`UserJoinedTeamEvent`)를 직접 수신한다. BC 간 통신은 EventTranslator를 거쳐 Integration Event(shared-event)를 수신한다.

---

## 4. Identity BC — Configuration 모듈

> **핵심 패턴**: Domain Event → Integration Event 변환

### 4.1 Bean Configuration + TX 프록시

```java
package io.github.ppzxc.boilerplate.identity.configuration;

import io.github.ppzxc.boilerplate.identity.application.port.input.*;
import io.github.ppzxc.boilerplate.identity.application.port.output.*;
import io.github.ppzxc.boilerplate.identity.application.service.*;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.interceptor.*;
import java.time.Clock;
import java.util.Properties;

@Configuration
class IdentityBeanConfiguration {

    @Bean
    Clock identityClock() {
        return Clock.systemUTC();
    }

    @Bean
    RegisterUserUseCase registerUserUseCase(
            LoadUserPort loadUserPort, SaveUserPort saveUserPort,
            Clock identityClock, PlatformTransactionManager txManager) {
        var service = new RegisterUserService(loadUserPort, saveUserPort, identityClock);
        return createTxProxy(service, RegisterUserUseCase.class, txManager);
    }

    @Bean
    DeleteUserUseCase deleteUserUseCase(
            LoadUserPort loadUserPort, SaveUserPort saveUserPort,
            Clock identityClock, PlatformTransactionManager txManager) {
        var service = new DeleteUserService(loadUserPort, saveUserPort, identityClock);
        return createTxProxy(service, DeleteUserUseCase.class, txManager);
    }

    private <T> T createTxProxy(Object target, Class<T> iface,
                                 PlatformTransactionManager txManager) {
        var source = new MatchAlwaysTransactionAttributeSource();
        var props = new Properties();
        props.setProperty("*", "PROPAGATION_REQUIRED");
        source.setProperties(props);
        var interceptor = new TransactionInterceptor(txManager, source);
        var factory = new org.springframework.aop.framework.ProxyFactory(target);
        factory.addInterface(iface);
        factory.addAdvice(interceptor);
        return iface.cast(factory.getProxy());
    }
}
```

### 4.2 EventTranslator — Domain Event → Integration Event 변환

```java
package io.github.ppzxc.boilerplate.identity.configuration;

import io.github.ppzxc.boilerplate.identity.domain.event.UserDeletedEvent;
import io.github.ppzxc.boilerplate.identity.domain.event.UserRegisteredEvent;
import io.github.ppzxc.boilerplate.shared.event.identity.UserDeletedIntegrationEvent;
import io.github.ppzxc.boilerplate.shared.event.identity.UserRegisteredIntegrationEvent;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionalEventListener;

@Component
class IdentityEventTranslator {

    private final ApplicationEventPublisher publisher;

    IdentityEventTranslator(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    @TransactionalEventListener
    void on(UserRegisteredEvent event) {
        publisher.publishEvent(new UserRegisteredIntegrationEvent(
            event.aggregateId(),
            event.occurredAt()
        ));
    }

    @TransactionalEventListener
    void on(UserDeletedEvent event) {
        publisher.publishEvent(new UserDeletedIntegrationEvent(
            event.aggregateId(),
            event.occurredAt()
        ));
    }
}
```

> **흐름**: `User.create()` → `UserRegisteredEvent`(Domain) → `ApplicationEventPublisher` → Modulith가 `event_publication`에 저장 → TX 커밋 후 `IdentityEventTranslator`가 감지 → `UserRegisteredIntegrationEvent`(Integration) 발행 → Modulith가 다시 `event_publication`에 저장 → Notification/Audit BC가 수신

---

## 5. boilerplate-shared-event 모듈

> Part 4 §4에서 정의한 Integration Event. 여기서는 참조만.

```java
// io.github.ppzxc.boilerplate.shared.event.identity
public record UserRegisteredIntegrationEvent(UUID userId, Instant occurredAt) {}
public record UserDeletedIntegrationEvent(UUID userId, Instant occurredAt) {}

// io.github.ppzxc.boilerplate.shared.event.notification
public record NotificationSentIntegrationEvent(UUID notificationId, String channel, Instant occurredAt) {}
```

---

## 6. Notification BC — 전체 코드

### 6.1 Domain — Notification Aggregate

> Notification BC도 자체 DomainEvent 인터페이스를 독립 정의한다 (Part 2 §8 참조).

```java
package io.github.ppzxc.boilerplate.notification.domain.event;

import java.time.Instant;
import java.util.UUID;

public sealed interface NotificationEvent
    permits NotificationCreatedEvent, NotificationSentEvent, NotificationFailedEvent {
    UUID eventId();
    String eventType();
    UUID aggregateId();
    Instant occurredAt();
}

public record NotificationCreatedEvent(
    UUID eventId, String eventType, UUID aggregateId, Instant occurredAt
) implements NotificationEvent {}

public record NotificationSentEvent(
    UUID eventId, String eventType, UUID aggregateId, Instant occurredAt,
    String channel
) implements NotificationEvent {}

public record NotificationFailedEvent(
    UUID eventId, String eventType, UUID aggregateId, Instant occurredAt,
    String channel
) implements NotificationEvent {}
```

```java
package io.github.ppzxc.boilerplate.notification.domain.model;

import io.github.ppzxc.boilerplate.notification.domain.event.*;
import java.time.Instant;
import java.util.*;

public final class Notification {

    private final NotificationId id;
    private final Channel channel;
    private final Recipient recipient;
    private final NotificationContent content;
    private NotificationStatus status;

    private final List<NotificationEvent> domainEvents = new ArrayList<>();

    private Notification(NotificationId id, Channel channel, Recipient recipient,
                         NotificationContent content, NotificationStatus status) {
        this.id = Objects.requireNonNull(id);
        this.channel = Objects.requireNonNull(channel);
        this.recipient = Objects.requireNonNull(recipient);
        this.content = Objects.requireNonNull(content);
        this.status = Objects.requireNonNull(status);
    }

    public static Notification create(Channel channel, Recipient recipient,
                                       NotificationContent content, Instant now) {
        var notification = new Notification(
            NotificationId.generate(), channel, recipient, content,
            NotificationStatus.PENDING
        );
        notification.domainEvents.add(new NotificationCreatedEvent(
            notification.id.value(), channel.name(), now
        ));
        return notification;
    }

    public void markSent(Instant now) {
        this.status = NotificationStatus.SENT;
        domainEvents.add(new NotificationSentEvent(id.value(), channel.name(), now));
    }

    public void markFailed(Instant now) {
        this.status = NotificationStatus.FAILED;
        domainEvents.add(new NotificationFailedEvent(id.value(), channel.name(), now));
    }

    public static Notification reconstitute(NotificationId id, Channel channel,
                                             Recipient recipient, NotificationContent content,
                                             NotificationStatus status) {
        return new Notification(id, channel, recipient, content, status);
    }

    public List<NotificationEvent> pullDomainEvents() {
        var events = List.copyOf(domainEvents);
        domainEvents.clear();
        return events;
    }

    public NotificationId id() { return id; }
    public Channel channel() { return channel; }
    public NotificationStatus status() { return status; }
}
```

### 6.2 Application — SendWelcomeNotificationService

```java
package io.github.ppzxc.boilerplate.notification.application.service;

import io.github.ppzxc.boilerplate.notification.application.dto.command.SendWelcomeNotificationCommand;
import io.github.ppzxc.boilerplate.notification.application.port.input.SendWelcomeNotificationUseCase;
import io.github.ppzxc.boilerplate.notification.application.port.output.SaveNotificationPort;
import io.github.ppzxc.boilerplate.notification.domain.model.*;
import java.time.Clock;

public class SendWelcomeNotificationService implements SendWelcomeNotificationUseCase {

    private final SaveNotificationPort savePort;
    private final Clock clock;

    public SendWelcomeNotificationService(SaveNotificationPort savePort, Clock clock) {
        this.savePort = savePort;
        this.clock = clock;
    }

    @Override
    public void execute(SendWelcomeNotificationCommand command) {
        var notification = Notification.create(
            Channel.EMAIL,
            new Recipient(command.userId()),
            new NotificationContent("환영합니다! 회원가입이 완료되었습니다."),
            clock.instant()
        );

        // 실제 이메일 발송 로직은 별도 Output Port로 분리 가능
        notification.markSent(clock.instant());
        savePort.save(notification);
    }
}
```

### 6.3 adapter-input-event — UserEventHandler

```java
package io.github.ppzxc.boilerplate.notification.adapter.input.event;

import io.github.ppzxc.boilerplate.notification.application.dto.command.SendWelcomeNotificationCommand;
import io.github.ppzxc.boilerplate.notification.application.dto.command.SendDeletionConfirmationCommand;
import io.github.ppzxc.boilerplate.notification.application.port.input.SendWelcomeNotificationUseCase;
import io.github.ppzxc.boilerplate.notification.application.port.input.SendDeletionConfirmationUseCase;
import io.github.ppzxc.boilerplate.shared.event.identity.UserRegisteredIntegrationEvent;
import io.github.ppzxc.boilerplate.shared.event.identity.UserDeletedIntegrationEvent;
import org.springframework.modulith.events.ApplicationModuleListener;
import org.springframework.stereotype.Component;

@Component
class UserEventHandler {

    private final SendWelcomeNotificationUseCase sendWelcome;
    private final SendDeletionConfirmationUseCase sendDeletion;

    UserEventHandler(SendWelcomeNotificationUseCase sendWelcome,
                     SendDeletionConfirmationUseCase sendDeletion) {
        this.sendWelcome = sendWelcome;
        this.sendDeletion = sendDeletion;
    }

    @ApplicationModuleListener
    void on(UserRegisteredIntegrationEvent event) {
        sendWelcome.execute(new SendWelcomeNotificationCommand(
            event.userId().toString(),
            event.occurredAt().toString()
        ));
    }

    @ApplicationModuleListener
    void on(UserDeletedIntegrationEvent event) {
        sendDeletion.execute(new SendDeletionConfirmationCommand(
            event.userId().toString(),
            event.occurredAt().toString()
        ));
    }
}
```

> **MUST**: `@ApplicationModuleListener`는 adapter-input-event 모듈에서만. Integration Event(boilerplate-shared-event) → Command(원시 타입) → UseCase 호출. Adapter가 Domain을 직접 참조하지 않는다.

---

## 7. Audit BC — 전체 코드

### 7.1 Domain — AuditLog Aggregate (append-only)

```java
package io.github.ppzxc.boilerplate.audit.domain.model;

import java.time.Instant;
import java.util.Objects;
import java.util.UUID;

public final class AuditLog {

    private final AuditLogId id;
    private final ActorId actorId;
    private final Action action;
    private final ResourceType resourceType;
    private final ResourceId resourceId;
    private final Instant occurredAt;

    private AuditLog(AuditLogId id, ActorId actorId, Action action,
                     ResourceType resourceType, ResourceId resourceId,
                     Instant occurredAt) {
        this.id = Objects.requireNonNull(id);
        this.actorId = Objects.requireNonNull(actorId);
        this.action = Objects.requireNonNull(action);
        this.resourceType = Objects.requireNonNull(resourceType);
        this.resourceId = Objects.requireNonNull(resourceId);
        this.occurredAt = Objects.requireNonNull(occurredAt);
    }

    /** append-only: 생성만 있고 수정/삭제 없음. 이벤트 발행 없음. */
    public static AuditLog create(ActorId actorId, Action action,
                                   ResourceType resourceType, ResourceId resourceId,
                                   Instant occurredAt) {
        return new AuditLog(
            new AuditLogId(AuditLogId.generate().value()), // UUIDv7
            actorId, action, resourceType, resourceId, occurredAt
        );
    }

    public static AuditLog reconstitute(AuditLogId id, ActorId actorId, Action action,
                                         ResourceType resourceType, ResourceId resourceId,
                                         Instant occurredAt) {
        return new AuditLog(id, actorId, action, resourceType, resourceId, occurredAt);
    }

    public AuditLogId id() { return id; }
    public ActorId actorId() { return actorId; }
    public Action action() { return action; }
    public ResourceType resourceType() { return resourceType; }
    public ResourceId resourceId() { return resourceId; }
    public Instant occurredAt() { return occurredAt; }
}
```

> **특징**: Domain Event 없음. Audit BC는 **소비만 하는 BC**. 다른 BC에 알릴 일이 없다.

### 7.2 Application — RecordAuditLogService

```java
package io.github.ppzxc.boilerplate.audit.application.service;

import io.github.ppzxc.boilerplate.audit.application.dto.command.RecordAuditLogCommand;
import io.github.ppzxc.boilerplate.audit.application.port.input.RecordAuditLogUseCase;
import io.github.ppzxc.boilerplate.audit.application.port.output.SaveAuditLogPort;
import io.github.ppzxc.boilerplate.audit.domain.model.*;

public class RecordAuditLogService implements RecordAuditLogUseCase {

    private final SaveAuditLogPort savePort;

    public RecordAuditLogService(SaveAuditLogPort savePort) {
        this.savePort = savePort;
    }

    @Override
    public void execute(RecordAuditLogCommand command) {
        var log = AuditLog.create(
            new ActorId(command.actorId()),
            new Action(command.action()),
            new ResourceType(command.resourceType()),
            new ResourceId(command.resourceId()),
            java.time.Instant.parse(command.occurredAt())
        );
        savePort.save(log);
    }
}
```

### 7.3 adapter-input-event — Fan-in 핸들러

```java
package io.github.ppzxc.boilerplate.audit.adapter.input.event;

import io.github.ppzxc.boilerplate.audit.application.dto.command.RecordAuditLogCommand;
import io.github.ppzxc.boilerplate.audit.application.port.input.RecordAuditLogUseCase;
import io.github.ppzxc.boilerplate.shared.event.identity.*;
import io.github.ppzxc.boilerplate.shared.event.notification.*;
import org.springframework.modulith.events.ApplicationModuleListener;
import org.springframework.stereotype.Component;

@Component
class AuditEventHandler {

    private final RecordAuditLogUseCase recordAuditLog;

    AuditEventHandler(RecordAuditLogUseCase recordAuditLog) {
        this.recordAuditLog = recordAuditLog;
    }

    @ApplicationModuleListener
    void on(UserRegisteredIntegrationEvent event) {
        recordAuditLog.execute(new RecordAuditLogCommand(
            event.userId().toString(),        // actorId
            "USER_REGISTERED",                // action
            "User",                           // resourceType
            event.userId().toString(),        // resourceId
            event.occurredAt().toString()
        ));
    }

    @ApplicationModuleListener
    void on(UserDeletedIntegrationEvent event) {
        recordAuditLog.execute(new RecordAuditLogCommand(
            event.userId().toString(),
            "USER_DELETED",
            "User",
            event.userId().toString(),
            event.occurredAt().toString()
        ));
    }

    @ApplicationModuleListener
    void on(NotificationSentIntegrationEvent event) {
        recordAuditLog.execute(new RecordAuditLogCommand(
            "system",                              // actorId (시스템 이벤트)
            "NOTIFICATION_SENT",
            "Notification",
            event.notificationId().toString(),
            event.occurredAt().toString()
        ));
    }
}
```

> **Fan-in 패턴**: 모든 BC의 Integration Event를 수신하여 불변 감사 로그로 기록.

---

## 8. boilerplate-boot-api 모듈

```java
package io.github.ppzxc.boilerplate;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.modulith.Modulithic;

@Modulithic(
    systemName = "Boilerplate",
    sharedModules = "shared.event"
)
@SpringBootApplication
public class BoilerplateApplication {
    public static void main(String[] args) {
        SpringApplication.run(BoilerplateApplication.class, args);
    }
}
```

---

## 9. 이벤트 흐름 시연

### 회원가입 시 전체 흐름

```
[1] POST /api/identity/users { "name": "홍길동", "email": "hong@test.com", "password": "..." }
      ↓
[2] UserController → RegisterUserCommand → RegisterUserService
      ↓
[3] User.create(name, email, hashedPassword, now)
      → User 내부: credentials.add(Credential.create(PASSWORD, ...))
      → User 내부: registerEvent(UserRegisteredEvent)
      ↓
[4] saveUserPort.save(user)
      → UserPersistenceAdapter:
        a. INSERT users + INSERT credentials (jOOQ)
        b. user.pullDomainEvents() → UserRegisteredEvent
        c. eventPublisher.publishEvent(UserRegisteredEvent)
        d. Modulith: INSERT event_publication (같은 TX)
      → TX COMMIT
      ↓
[5] IdentityEventTranslator.on(UserRegisteredEvent)
      → new UserRegisteredIntegrationEvent(userId, occurredAt)
      → eventPublisher.publishEvent(UserRegisteredIntegrationEvent)
      → Modulith: INSERT event_publication (Integration Event)
      ↓
[6] Notification BC: UserEventHandler.on(UserRegisteredIntegrationEvent)
      → SendWelcomeNotificationCommand → SendWelcomeNotificationService
      → Notification.create(EMAIL, ...) → markSent()
      → saveNotificationPort.save(notification)
      → NotificationSentEvent → Modulith Outbox
      ↓
[7] Notification Configuration: NotificationEventTranslator.on(NotificationSentEvent)
      → NotificationSentIntegrationEvent → Modulith Outbox
      ↓
[8] Audit BC: AuditEventHandler.on(UserRegisteredIntegrationEvent)
      → RecordAuditLogCommand → RecordAuditLogService
      → AuditLog.create(...) → saveAuditLogPort.save(log)
      ↓
[9] Audit BC: AuditEventHandler.on(NotificationSentIntegrationEvent)
      → RecordAuditLogCommand → RecordAuditLogService
      → AuditLog.create(...) → saveAuditLogPort.save(log)
```

### 팀 가입 시 BC 내부 이벤트 흐름 — 같은 BC, 다른 Aggregate (A-9)

```
[1] POST /api/identity/users/{userId}/teams/{teamId}
      ↓
[2] UserController → JoinTeamCommand → JoinTeamService
      ↓
[3] User.joinTeam(teamId, now)
      → User 내부: registerEvent(UserJoinedTeamEvent)
      ↓
[4] saveUserPort.save(user)       ← TX1: User Aggregate만 수정
      → UserPersistenceAdapter:
        a. UPDATE users (version++)
        b. user.pullDomainEvents() → UserJoinedTeamEvent
        c. eventPublisher.publishEvent(UserJoinedTeamEvent)
        d. Modulith: INSERT event_publication (같은 TX)
      → TX1 COMMIT
      ↓
[5] TeamEventHandler.on(UserJoinedTeamEvent)   ← adapter-input-event, 별도 TX2
      → AddTeamMemberCommand → AddTeamMemberService
      ↓
[6] Team.addMember(userId, now)   ← TX2: Team Aggregate만 수정
      → Team 내부: registerEvent(MemberAddedEvent)
      → saveTeamPort.save(team)
      → TX2 COMMIT
```

> **핵심**: TX1(User)과 TX2(Team)은 **별도 트랜잭션**. 1 TX = 1 Aggregate (A-9). EventTranslator를 거치지 않고 **Domain Event를 직접 수신**. 같은 BC 내부이므로 Integration Event 변환 불필요.

---

## 관련 문서

| 문서 | 참조 시점 |
|------|-----------|
| **Part 1 — 아키텍처 표준** | 규칙 35조 — 본 코드가 준수하는 규칙의 정본 |
| **Part 2 — DDD** | DomainEvent 인터페이스 정본, 전술 설계 |
| **Part 3 — Hexagonal** | 계층 통제, 매핑, TX 프록시 |
| **Part 4 — Spring Modulith & 프로젝트 인프라** | boilerplate-shared-event, Event Publication, boilerplate-boot-api |
| **Part 5 — CQRS** | 3분할 Port, Query Side 직접 프로젝션 |
| **Part 6 — AI Coding Playbook** | 본 코드의 생성 템플릿 + 자기검증 규칙 |
| **Part 8 — Testing Cookbook** | 본 코드의 계층별 테스트 |

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| **v1.0** | **2026-04-08** | **(구) Product 단일 도메인 레퍼런스. Domain/Application/Adapter/Configuration 4계층.** |
| **v2.0** | **2026-04-10** | **Identity/Notification/Audit 3개 BC 전면 재작성. [1] Identity BC — User Aggregate(Credential 내부 Entity), sealed UserEvent/UserException, RegisterUser/DeleteUser UseCase, PersistenceAdapter(Modulith Outbox), Controller. [2] Identity Configuration — EventTranslator(Domain→Integration Event 변환), TX 프록시. [3] boilerplate-shared-event — UserRegisteredIntegrationEvent, UserDeletedIntegrationEvent, NotificationSentIntegrationEvent. [4] Notification BC — Notification Aggregate, SendWelcomeNotification UseCase, adapter-input-event(@ApplicationModuleListener). [5] Audit BC — AuditLog Aggregate(append-only, 이벤트 없음), fan-in 핸들러. [6] §9 이벤트 흐름 시연(회원가입 9단계).** |
| **v2.1** | **2026-04-10** | **[C-02] DomainEvent 인터페이스 ID 타입 String→UUID 통일. 이벤트 record(UserRegisteredEvent, UserDeletedEvent) 필드 타입 String→UUID. EventTranslator에서 UUID.fromString() 제거. ID 타입 전략: Core Domain은 VO 래핑, Events&Infrastructure는 UUID 직접. [M-07] Notification BC에 sealed NotificationEvent + record 3종(Created/Sent/Failed) 정의 추가.** |
| **v2.2** | **2026-04-12** | **실제 프로젝트 기준 갱신. [1] 서두에 실제 프로젝트(단일 BC)와 레퍼런스(3 BC)의 관계 명시. [2] §4 Configuration→Configuration 모듈명/패키지명 변경. [3] §8 boilerplate-app→boilerplate-boot-api. [4] 관련 문서 테이블 갱신.** |
| **v2.3.1** | **2026-05-07** | **Part 4 build-logic 전환에 따른 cross-ref 갱신 (§0 컨텍스트 노트).** |
