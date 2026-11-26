---
layout: default
title: 7. Dependency Injection in Depth
---

# 7. Dependency injection in depth

## Goals

- Resolve required, optional, named, and multiple dependencies.
- Understand collection injection and provider-based lookup.
- Recognize nullability and circular-dependency risks.

## 7.1 Required constructor dependencies

```java
@Service
public final class CertificateService {
    private final TemplateRepository templates;
    private final CertificateNumberGenerator numbers;

    public CertificateService(
            TemplateRepository templates,
            CertificateNumberGenerator numbers) {
        this.templates = Objects.requireNonNull(templates);
        this.numbers = Objects.requireNonNull(numbers);
    }
}
```

The constructor is both a DI point and part of the class contract. Spring resolves its parameters when creating the bean.

## 7.2 Selecting among candidates

Assume two beans implement `ScorePolicy`:

```java
@Component
@Qualifier("strict")
final class StrictScorePolicy implements ScorePolicy { }

@Component
@Qualifier("lenient")
final class LenientScorePolicy implements ScorePolicy { }
```

Select one at the injection point:

```java
public AssessmentService(
        @Qualifier("strict") ScorePolicy scorePolicy) {
    this.scorePolicy = scorePolicy;
}
```

If one implementation is the normal default, mark it `@Primary`; use a qualifier where the consumer requires a specific semantic choice.

## 7.3 Injecting all implementations

Spring can inject all matching beans:

```java
public final class SubmissionPipeline {
    private final List<SubmissionCheck> checks;

    public SubmissionPipeline(List<SubmissionCheck> checks) {
        this.checks = List.copyOf(checks);
    }
}
```

Ordering can be controlled with `@Order` or the `Ordered` interface:

```java
@Component
@Order(10)
final class FormatCheck implements SubmissionCheck { }
```

Lower order values have higher priority. Do not make business correctness depend on undocumented scan order.

Map injection uses bean names as keys:

```java
public GradingRouter(Map<String, GradingStrategy> strategies) {
    this.strategies = Map.copyOf(strategies);
}
```

## 7.4 Optional dependencies

Optionality must be intentional.

### `Optional<T>`

```java
public ReportService(Optional<ReportWatermark> watermark) {
    this.watermark = watermark;
}
```

### Nullable value

```java
public ReportService(@Nullable ReportWatermark watermark) {
    this.watermark = watermark;
}
```

### Optional setter

```java
@Autowired(required = false)
public void setWatermark(ReportWatermark watermark) {
    this.watermark = watermark;
}
```

Constructor `Optional<T>` makes absence explicit but can spread container-oriented optional semantics into the domain. Sometimes a no-op implementation is clearer:

```java
@Bean
@Primary
ReportWatermark noWatermark() {
    return report -> report;
}
```

## 7.5 Lazy and provider-based access

`ObjectProvider<T>` allows controlled, on-demand access to a candidate:

```java
public final class PreviewService {
    private final ObjectProvider<HeavyRenderer> rendererProvider;

    public PreviewService(ObjectProvider<HeavyRenderer> rendererProvider) {
        this.rendererProvider = rendererProvider;
    }

    public Preview createPreview() {
        HeavyRenderer renderer = rendererProvider.getObject();
        return renderer.render();
    }
}
```

Provider access is useful for:

- delayed retrieval;
- optional fallback through `getIfAvailable()`;
- obtaining prototype instances repeatedly;
- iterating ordered candidates.

It also couples the class to Spring. Use it at an integration boundary, not as a default replacement for constructor injection.

`@Lazy` on an injection point can inject a proxy that resolves the target later:

```java
public PreviewService(@Lazy HeavyRenderer renderer) {
    this.renderer = renderer;
}
```

The proxy changes timing, not the logical dependency.

## 7.6 Injecting simple values

```java
public TokenPolicy(
        @Value("${training.token.length:8}") int length,
        @Value("${training.token.ttl:PT15M}") Duration ttl) {
    this.length = length;
    this.ttl = ttl;
}
```

Spring resolves placeholders and converts strings to target types when conversion support is available. Validate the final values in the receiving type.

## 7.7 Generic types

Generic arguments can help narrow candidates:

```java
interface Store<T> { }

final class CourseStore implements Store<Course> { }
final class LearnerStore implements Store<Learner> { }

public CourseService(Store<Course> courseStore) {
    this.courseStore = courseStore;
}
```

Spring's type resolution can use generic information, though proxies and erased or overly general declarations can reduce what is available.

## 7.8 Circular references

```java
@Service
final class A {
    A(B b) { }
}

@Service
final class B {
    B(A a) { }
}
```

Neither constructor can run first. The container reports a circular dependency. Do not “fix” this automatically by adding setters or `@Lazy`; first ask which responsibility or direction is wrong.

## 7.9 Self-injection and self-calls

A bean injecting itself is usually a design smell. It often appears when developers expect container interception on self-invocation. Since AOP is outside this course, the beginner rule is simple: extract the collaborating responsibility into another bean rather than injecting the current bean into itself.

## 7.10 Decision guide

| Need | Technique | Caution |
|---|---|---|
| Exactly one required bean | Constructor parameter | Error if zero or ambiguous |
| Preferred default among several | `@Primary` | Only one meaningful primary per type set |
| Specific semantic variant | `@Qualifier` | Prefer semantic custom qualifier |
| Every strategy | `List<T>` / `Map<String,T>` | Define ordering intentionally |
| Truly optional capability | `Optional<T>` / no-op implementation | Avoid silent missing critical behavior |
| Repeated prototype access | `ObjectProvider<T>` | Spring coupling |
| Defer expensive target | `@Lazy` or provider | Can move failure from startup to runtime |

## Check your understanding

1. How does `@Primary` differ from `@Qualifier`?
2. What keys appear in `Map<String, Strategy>` injection?
3. Why might a no-op implementation be better than `Optional<T>`?
4. What does `ObjectProvider` solve?
5. Why should `@Lazy` not be the first response to a circular dependency?

## Summary

Spring resolves dependencies by type and then applies candidate-selection rules. Collections, providers, and optional forms support advanced cases, but required constructor injection remains the clearest default.

[← Previous](06-annotations-and-scanning.md) | [Next: Bean scopes →](08-bean-scopes.md)
