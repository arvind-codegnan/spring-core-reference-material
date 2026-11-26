---
layout: default
title: 8. Bean Scopes
---

# 8. Bean scopes

## Goals

- Explain singleton and prototype scope precisely.
- Distinguish Spring singleton scope from the GoF Singleton pattern.
- Understand scope mismatch and provider/proxy options.

## 8.1 What scope controls

Scope controls the lifecycle and visibility of instances produced from a bean definition.

![Singleton and prototype bean definitions producing different instance counts](../assets/diagrams/bean-scopes.svg)

## 8.2 Singleton scope

Singleton is the default Spring scope.

```java
@Bean
CourseCatalog courseCatalog() {
    return new InMemoryCourseCatalog();
}
```

The container normally creates one instance for that bean definition in that bean factory and returns the same instance on repeated resolution.

Precise statement: **one shared instance per bean definition per container**.

It is not necessarily:

- one instance per JVM;
- one instance per class;
- globally accessible;
- implemented with a private constructor and static `getInstance()`.

Two bean definitions can use the same class and still produce two singleton instances:

```java
@Bean
Clock reportingClock() { return Clock.systemUTC(); }

@Bean
Clock schedulingClock() { return Clock.system(ZoneId.of("Asia/Kolkata")); }
```

## 8.3 Singleton thread safety

Singleton scope says nothing about thread safety. A shared mutable field can cause races:

```java
@Component
final class UnsafeCounter {
    private int value;

    int next() {
        return ++value;
    }
}
```

Prefer stateless services or correctly designed concurrency primitives. Scope does not repair unsafe state.

## 8.4 Prototype scope

```java
@Bean
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
DraftReport draftReport() {
    return new DraftReport();
}
```

Each container request creates a new instance. Spring performs construction, dependency injection, and initialization. It does **not** automatically track and destroy prototype instances when the context closes.

The receiver of a prototype should own cleanup when cleanup is required.

## 8.5 Scope mismatch

Suppose a singleton receives a prototype through its constructor:

```java
@Component
final class ReportCoordinator {
    private final DraftReport draft;

    ReportCoordinator(DraftReport draft) {
        this.draft = draft;
    }
}
```

The prototype is resolved once while the singleton is constructed. Reusing the singleton reuses that same injected prototype reference.

If a fresh draft is needed per operation, inject a provider:

```java
@Component
final class ReportCoordinator {
    private final ObjectProvider<DraftReport> drafts;

    ReportCoordinator(ObjectProvider<DraftReport> drafts) {
        this.drafts = drafts;
    }

    DraftReport begin() {
        return drafts.getObject();
    }
}
```

## 8.6 Scoped proxies

A scoped proxy injects a stable proxy into a longer-lived bean. The proxy resolves the appropriate target when used.

```java
@Bean
@Scope(
    value = ConfigurableBeanFactory.SCOPE_PROTOTYPE,
    proxyMode = ScopedProxyMode.TARGET_CLASS)
DraftReport draftReport() {
    return new DraftReport();
}
```

For prototype use, provider access often communicates “new instance now” more directly. Scoped proxies are common with web scopes, but web scopes are outside this course.

## 8.7 Other scopes

Spring Framework defines or supports additional scopes in suitable contexts:

- request;
- session;
- application;
- websocket;
- thread-local or custom scopes through extensions.

They require a context that activates them. Merely writing `@Scope("request")` in a plain core context does not create HTTP request semantics.

## 8.8 Custom scope recognition

A custom `Scope` implementation defines how scoped objects are stored, retrieved, removed, and destroyed. Creating a custom scope is advanced work; use it only when the lifecycle boundary is real and cannot be modeled more plainly.

## 8.9 Choosing scope

| Object characteristic | Usual scope/design |
|---|---|
| Stateless service | Singleton |
| Immutable policy/configuration | Singleton |
| Mutable operation-specific builder | Construct in method or prototype |
| Per-user/per-request web state | Web scope in a web course |
| Object holding external closeable resource | Explicit lifecycle ownership; do not choose by habit |

Many short-lived domain values should be created by ordinary Java code, not registered as prototype beans.

## Check your understanding

1. State Spring singleton scope precisely.
2. Does singleton imply thread safety?
3. Who destroys prototype objects?
4. Why does injecting a prototype into a singleton not automatically give a new object on every method call?
5. When might ordinary `new` be better than prototype scope?

## Summary

Scope controls instance creation and lifecycle boundaries. Singleton means one shared instance per definition per container; prototype means a new instance per retrieval, with cleanup left to the receiver. Choose scope from ownership and state, not from habit.

[← Previous](07-dependency-injection.md) | [Next: Bean lifecycle →](09-bean-lifecycle.md)
