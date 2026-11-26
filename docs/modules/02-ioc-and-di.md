---
layout: default
title: 2. IoC and Dependency Injection
---

# 2. Inversion of Control and Dependency Injection

## Goals

- Define dependency, IoC, and DI in plain language.
- Distinguish dependency lookup from dependency injection.
- Compare constructor, setter, and field injection.
- Explain how interfaces help but are not required for DI.

## 2.1 What is a dependency?

If object A needs object B to perform its responsibility, B is a dependency of A.

```java
public final class RegistrationService {
    private final PasswordPolicy passwordPolicy;

    public RegistrationService(PasswordPolicy passwordPolicy) {
        this.passwordPolicy = passwordPolicy;
    }
}
```

The constructor makes the dependency visible. A caller cannot create a valid `RegistrationService` without deciding which `PasswordPolicy` to supply.

Dependencies may be:

- collaborating services;
- strategy implementations;
- repositories or gateways in later architectural layers;
- configuration values;
- collections of handlers;
- infrastructure abstractions such as clocks or resource loaders.

## 2.2 Inversion of Control

In plain Java, application code often controls construction:

```java
PasswordPolicy policy = new StrongPasswordPolicy();
RegistrationService service = new RegistrationService(policy);
```

With a container, configuration describes these choices and the container performs the assembly. Control over construction and wiring moves from the consumer to the container—hence **Inversion of Control**.

IoC is the broad principle. Dependency injection is the mechanism used here to realize it.

## 2.3 Dependency Injection

DI means an object receives dependencies from outside instead of constructing or locating them internally.

![Object construction controlled by application code compared with injection controlled by a container](../assets/diagrams/ioc-flow.svg)

### Constructor injection

```java
public final class OrderValidator {
    private final StockPolicy stockPolicy;
    private final CreditPolicy creditPolicy;

    public OrderValidator(StockPolicy stockPolicy, CreditPolicy creditPolicy) {
        this.stockPolicy = stockPolicy;
        this.creditPolicy = creditPolicy;
    }
}
```

Use for required dependencies. Advantages:

- a valid object can be created in one operation;
- fields can be `final`;
- dependencies are explicit;
- the class is easy to instantiate in a plain unit test;
- too many constructor parameters reveal excessive responsibility.

### Setter injection

```java
public final class ReportService {
    private ReportTheme reportTheme = ReportTheme.standard();

    public void setReportTheme(ReportTheme reportTheme) {
        this.reportTheme = Objects.requireNonNull(reportTheme);
    }
}
```

Use when a dependency is genuinely optional or reconfigurable. A sensible default helps keep the object valid.

### Field injection

```java
public final class ReportService {
    @Autowired
    private ReportFormatter formatter;
}
```

Spring supports this, but it is usually discouraged for application classes because:

- the dependency is hidden from the constructor API;
- the field cannot normally be `final`;
- direct construction produces an incomplete object;
- tests need Spring or reflection to set the field;
- the class appears to have a no-dependency constructor when it does not.

## 2.4 Interfaces and DI

DI works with concrete types:

```java
public ReceiptService(ReceiptNumberGenerator generator) { ... }
```

An interface is useful when it represents a meaningful variation or boundary:

```java
public interface NotificationChannel {
    void send(Message message);
}

public final class AlertService {
    private final NotificationChannel channel;

    public AlertService(NotificationChannel channel) {
        this.channel = channel;
    }
}
```

Do not create an interface only because Spring is present. Introduce one when callers benefit from a stable abstraction, alternate implementation, or architectural boundary.

## 2.5 DI versus Service Locator

### Service Locator style

```java
public final class AlertService {
    public void alert(Message message) {
        NotificationChannel channel =
                GlobalRegistry.get(NotificationChannel.class);
        channel.send(message);
    }
}
```

The class actively looks up its dependency and hides that requirement.

### Injection style

```java
public final class AlertService {
    private final NotificationChannel channel;

    public AlertService(NotificationChannel channel) {
        this.channel = channel;
    }
}
```

The required collaboration is visible in the type's API. Spring configuration remains outside the business class.

## 2.6 Configuration values are dependencies too

```java
public final class RetryPolicy {
    private final int maximumAttempts;
    private final Duration backoff;

    public RetryPolicy(int maximumAttempts, Duration backoff) {
        if (maximumAttempts < 1) {
            throw new IllegalArgumentException("maximumAttempts must be positive");
        }
        this.maximumAttempts = maximumAttempts;
        this.backoff = Objects.requireNonNull(backoff);
    }
}
```

The container may supply these values from configuration, but the class should still enforce its own invariants.

## 2.7 Circular dependencies

A circular dependency occurs when A requires B while B requires A.

```text
EnrollmentService → NotificationService → EnrollmentService
```

Constructor injection exposes the cycle early. A cycle often indicates mixed responsibilities or a missing mediator/event. Setter injection can sometimes make a cycle technically constructible, but that does not make the design healthy.

Possible redesigns:

- extract the shared responsibility into a third service;
- publish an event instead of making a reverse call;
- move orchestration to a higher-level coordinator;
- reconsider which direction the dependency should point.

## 2.8 IoC outside Spring

DI is not owned by Spring. Manual constructor wiring is still DI:

```java
Clock clock = Clock.systemUTC();
TokenPolicy policy = new TokenPolicy(clock);
TokenService service = new TokenService(policy);
```

Spring becomes useful when object graphs, configuration, lifecycle, and cross-cutting container services grow beyond convenient manual assembly.

## Design decision table

| Situation | Preferred technique |
|---|---|
| Required collaborator | Constructor injection |
| Optional behavior with a safe default | Setter or optional constructor value |
| Multiple strategies of the same interface | Qualifier, primary bean, or collection injection |
| Runtime value that changes per method call | Method parameter, not bean injection |
| Dependency creates a cycle | Redesign before seeking a container workaround |
| Class directly calls `ApplicationContext.getBean()` | Usually replace lookup with injection |

## Check your understanding

1. Why is DI a form of IoC rather than a synonym for every kind of IoC?
2. What does constructor injection communicate to a caller?
3. When can setter injection be appropriate?
4. Does an interface automatically create loose coupling?
5. Why can a circular constructor dependency be useful feedback?

## Summary

DI moves dependency supply outside a class. Constructor injection is the default for required collaborators because it makes valid construction and relationships explicit. Interfaces help when they model real substitution, while cycles usually signal a design problem.

[← Previous](01-spring-foundation.md) | [Next: The container →](03-container.md)
