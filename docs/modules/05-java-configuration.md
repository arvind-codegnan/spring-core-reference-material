---
layout: default
title: 5. Java-based Configuration
---

# 5. Java-based configuration

## Goals

- Use `@Configuration`, `@Bean`, `@Import`, and method parameters correctly.
- Explain full and lite configuration modes at a basic level.
- Keep configuration modular and intention-revealing.

## 5.1 Configuration class

```java
@Configuration
public class TrainingConfiguration {

    @Bean
    CourseCatalog courseCatalog() {
        return new InMemoryCourseCatalog();
    }

    @Bean
    EnrollmentService enrollmentService(CourseCatalog courseCatalog) {
        return new EnrollmentService(courseCatalog);
    }
}
```

`@Configuration` marks the class as a source of bean definitions. Each `@Bean` method describes an object managed by the container. Method parameters are resolved like other injection points.

## 5.2 Why method-parameter injection is clear

```java
@Bean
InvoiceService invoiceService(
        InvoiceNumberGenerator numberGenerator,
        TaxPolicy taxPolicy) {
    return new InvoiceService(numberGenerator, taxPolicy);
}
```

The signature exposes the definition's dependencies. It is preferable to calling `applicationContext.getBean()` inside configuration.

## 5.3 Bean name and return type

```java
@Bean("standardClock")
Clock clock() {
    return Clock.systemUTC();
}
```

- Default name: method name, `clock`.
- Explicit name: `standardClock`.
- Exposed type: the method return type contributes to type prediction and resolution.

Returning a meaningful interface can communicate the intended abstraction. Returning an overly general `Object` reduces useful type information.

## 5.4 Cross-method calls

Classic full configuration allows one `@Bean` method to call another while preserving container semantics:

```java
@Configuration
public class BillingConfiguration {

    @Bean
    TaxPolicy taxPolicy() {
        return new StandardTaxPolicy();
    }

    @Bean
    BillingService billingService() {
        return new BillingService(taxPolicy());
    }
}
```

Spring enhances a normal `@Configuration` class so the `taxPolicy()` call can resolve the managed bean rather than blindly create another object.

However, method-parameter injection is clearer and works consistently with **lite** configuration:

```java
@Bean
BillingService billingService(TaxPolicy taxPolicy) {
    return new BillingService(taxPolicy);
}
```

## 5.5 `proxyBeanMethods`

```java
@Configuration(proxyBeanMethods = false)
public class BillingConfiguration {
    // @Bean methods use lite semantics.
}
```

With `proxyBeanMethods = false`, direct Java calls between `@Bean` methods are ordinary method calls and can create new instances. Use parameter injection instead. Lite mode avoids configuration-class method interception and is suitable when bean methods do not rely on cross-calls.

Beginner rule: **inject bean method parameters instead of calling sibling `@Bean` methods**. The configuration remains clear in either mode.

## 5.6 Importing configuration

```java
@Configuration
@Import({CatalogConfiguration.class, BillingConfiguration.class})
public class TrainingRootConfiguration { }
```

`@Import` composes configuration classes explicitly. Organize by cohesive capability, not by creating one class per bean.

```java
@Configuration
class CatalogConfiguration {
    @Bean
    CourseCatalog courseCatalog() { ... }

    @Bean
    CourseSearch courseSearch(CourseCatalog catalog) { ... }
}
```

## 5.7 External values

```java
@Bean
RetryPolicy retryPolicy(
        @Value("${training.retry.max-attempts:3}") int maxAttempts,
        @Value("${training.retry.backoff:PT1S}") Duration backoff) {
    return new RetryPolicy(maxAttempts, backoff);
}
```

The placeholder after `:` is a default. For many related values, centralize binding or value creation rather than scattering strings throughout configuration. Core Framework alone offers property resolution, while Spring Boot's `@ConfigurationProperties` convenience is outside this course.

## 5.8 Factory methods and third-party classes

`@Bean` is useful when you cannot annotate a class—for example, a JDK or third-party type:

```java
@Bean
Clock trainingClock() {
    return Clock.system(ZoneId.of("Asia/Kolkata"));
}
```

It is also useful when object creation requires explicit logic:

```java
@Bean
CodePolicy codePolicy(Environment environment) {
    int length = environment.getRequiredProperty(
            "training.code.length", Integer.class);
    return new CodePolicy(length, CharacterSet.ALPHANUMERIC);
}
```

Avoid complex business workflows in configuration methods. Their job is composition.

## 5.9 Static `@Bean` methods

Factory-level post-processors should often be declared with static `@Bean` methods so Spring can create them without instantiating the configuration class too early.

```java
@Bean
static PropertySourcesPlaceholderConfigurer placeholders() {
    return new PropertySourcesPlaceholderConfigurer();
}
```

This is an advanced container detail, but the warning messages are common enough that beginners should recognize it.

## 5.10 Java configuration versus scanning

| Java configuration | Component scanning |
|---|---|
| Explicit list of bean factories | Discovers annotated classes in packages |
| Ideal for third-party types | Convenient for application components |
| Selection logic is visible | Less configuration code |
| Easy to group external values | Scan boundaries must be controlled |

They can be combined. The goal is clarity, not loyalty to one style.

## Common mistakes

- Instantiating collaborators with `new` inside every `@Bean` method instead of receiving them as parameters.
- Returning `null` to disable a bean; use conditional registration patterns or profiles intentionally.
- Putting mutable business state in a configuration class.
- Calling a sibling `@Bean` method while `proxyBeanMethods = false`.
- Using a single enormous configuration class.

## Check your understanding

1. What is the default bean name of a `@Bean` method?
2. Why is method-parameter injection preferred over `getBean()` in configuration?
3. What changes when `proxyBeanMethods = false`?
4. When is `@Bean` better than annotating the target class?
5. What problem does `@Import` solve?

## Summary

Java configuration makes object creation and assembly explicit. Prefer method parameters for dependencies, use `@Import` to compose cohesive configurations, and treat configuration as wiring—not as a home for business logic.

[← Previous](04-beans-and-metadata.md) | [Next: Annotations and scanning →](06-annotations-and-scanning.md)
