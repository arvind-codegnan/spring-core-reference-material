---
layout: default
title: 3. The Spring Container
---

# 3. The Spring container

## Goals

- Explain `BeanFactory` and `ApplicationContext`.
- Describe container input, startup, and bean retrieval.
- Distinguish bean definitions from bean instances.
- Understand eager singleton creation at a beginner level.

## 3.1 Container inputs and output

The container combines:

- compiled Java classes;
- configuration metadata;
- environment properties and active profiles;
- registered extension points.

It produces a managed object graph and provides services around those objects.

## 3.2 `BeanFactory`

`BeanFactory` is the foundational container contract. It can hold bean definitions, create beans, resolve dependencies, and return managed objects.

Conceptual use:

```java
BeanFactory factory = /* configured implementation */;
PricingService pricing = factory.getBean(PricingService.class);
```

Application code should usually not depend on this lookup style. It is shown to explain the container API.

## 3.3 `ApplicationContext`

`ApplicationContext` extends `BeanFactory` and adds application-oriented services, including:

- event publication;
- message resolution for internationalization;
- Resource loading;
- environment and profile access;
- convenient integration with annotation configuration;
- automatic detection of many container extension beans.

![ApplicationContext shown as a richer contract built on BeanFactory](../assets/diagrams/container-hierarchy.svg)

For most applications and training examples, use an `ApplicationContext` implementation rather than programming directly to `BeanFactory`.

## 3.4 Common context implementations

| Implementation | Typical metadata source |
|---|---|
| `AnnotationConfigApplicationContext` | Java configuration classes and component scanning |
| `ClassPathXmlApplicationContext` | XML files on the classpath |
| `FileSystemXmlApplicationContext` | XML at filesystem locations |
| `GenericApplicationContext` | Programmatic registration and reader-based composition |

This course emphasizes `AnnotationConfigApplicationContext` for understanding. The fragment below is illustrative and is not a repository entry point:

```java
try (var context = new AnnotationConfigApplicationContext(TrainingConfig.class)) {
    EnrollmentService service = context.getBean(EnrollmentService.class);
    // Observe or discuss the configured object graph.
}
```

Closing the context matters because it triggers destruction callbacks for eligible beans.

## 3.5 Bean definition versus bean instance

A **bean definition** is metadata—a recipe. A **bean instance** is the Java object created using that recipe.

| Definition may contain | Instance contains |
|---|---|
| Bean class or factory method | Runtime object state |
| Scope | References to injected collaborators |
| Constructor arguments | Values produced by construction |
| Property values | Behavior defined by its class |
| Lazy/eager flag | No knowledge of that flag unless designed to know |
| Lifecycle method names | Executed application methods |

One definition may produce one shared singleton instance or many prototype instances depending on scope.

## 3.6 Simplified refresh sequence

When an annotation context starts, Spring broadly:

1. registers configuration sources;
2. loads and processes bean definitions;
3. invokes factory-level post-processors;
4. registers bean post-processors;
5. initializes context services such as events and messages;
6. creates remaining non-lazy singleton beans;
7. publishes context refresh completion events.

This sequence is simplified. Its purpose is to show why some extension points act on metadata before ordinary beans exist.

## 3.7 Eager and lazy beans

By default, an `ApplicationContext` pre-instantiates singleton beans during startup. This behavior detects many configuration errors early.

```java
@Bean
@Lazy
ExpensiveCatalog expensiveCatalog() {
    return new ExpensiveCatalog();
}
```

`@Lazy` delays creation until the bean is first requested or needed. Use it for a measured reason, not to hide startup failures.

Important nuance: if a lazy bean is a dependency of an eager singleton, the eager singleton may still cause it to be created during startup unless a lazy proxy is injected.

## 3.8 `getBean()` and dependency injection

Container bootstrapping or infrastructure code sometimes calls `getBean()`. Business classes should generally receive dependencies through constructors instead.

```java
// Container-facing composition code
OrderService service = context.getBean(OrderService.class);

// Business class does not call the context
public final class OrderService {
    private final PricingPolicy pricingPolicy;

    public OrderService(PricingPolicy pricingPolicy) {
        this.pricingPolicy = pricingPolicy;
    }
}
```

Repeated lookups from business code create a Service Locator dependency and couple the class to Spring.

## 3.9 Parent and child contexts

Spring can arrange contexts in a hierarchy. A child can normally see beans from its parent; a parent cannot see child beans. Child definitions can shadow parent names.

This feature is important in some frameworks but is not needed for basic Core design. Remember the visibility direction rather than constructing a hierarchy for simple programs.

## 3.10 Container ownership

If Spring creates and manages a bean, Spring can apply scopes, injection, post-processors, initialization, and destruction callbacks. An object created manually with `new` is not automatically post-processed simply because the same class also appears as a bean.

```java
InvoiceFormatter managed = context.getBean(InvoiceFormatter.class);
InvoiceFormatter unmanaged = new InvoiceFormatter();
```

These two objects have the same class but different ownership and possibly different configuration.

## Check your understanding

1. Which contract is the foundation: `BeanFactory` or `ApplicationContext`?
2. Give three features added by `ApplicationContext`.
3. Why does eager singleton creation help during development?
4. What is the difference between a bean definition and an instance?
5. Why is manual construction not automatically container-managed?

## Summary

`BeanFactory` supplies the core container contract, while `ApplicationContext` adds application-level services and is the normal choice. Definitions are metadata recipes; instances are managed objects. Container ownership determines whether Spring services are applied.

[← Previous](02-ioc-and-di.md) | [Next: Beans and metadata →](04-beans-and-metadata.md)
