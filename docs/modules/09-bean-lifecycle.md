---
layout: default
title: 9. Bean Lifecycle
---

# 9. Bean lifecycle

## Goals

- Trace the major lifecycle stages.
- Compare callback annotations, interfaces, and `@Bean` method attributes.
- Understand destruction limits and post-processor position.

## 9.1 Simplified lifecycle

![Bean lifecycle from instantiation through dependency injection, callbacks, use, and destruction](../assets/diagrams/bean-lifecycle.svg)

For an ordinary singleton bean, a simplified sequence is:

1. Instantiate the object.
2. Populate properties and dependencies.
3. Invoke relevant `Aware` callbacks.
4. Run `BeanPostProcessor` methods before initialization.
5. Invoke initialization callbacks.
6. Run `BeanPostProcessor` methods after initialization.
7. Make the bean available for normal use.
8. On context shutdown, invoke destruction callbacks.

Some post-processors can return a wrapper or proxy, so the final exposed object may not be the raw instance.

## 9.2 Initialization with `@PostConstruct`

```java
public final class TemplateCache {
    private Map<String, Template> templates;

    @PostConstruct
    void loadTemplates() {
        templates = loadRequiredTemplates();
    }
}
```

In Spring 6, use `jakarta.annotation.PostConstruct`, not the old `javax.annotation` package.

Use initialization for work that requires injected dependencies and must complete before use. Avoid slow remote calls when possible because they delay startup and can make availability fragile.

## 9.3 Destruction with `@PreDestroy`

```java
public final class TrainingExecutor {
    private final ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

    @PreDestroy
    void stop() {
        executor.close();
    }
}
```

Destruction is called for managed beans whose scope and container lifecycle support it. A context must be closed for callbacks to run.

## 9.4 `InitializingBean` and `DisposableBean`

```java
public final class Index implements InitializingBean, DisposableBean {
    @Override
    public void afterPropertiesSet() {
        // Validate or prepare state.
    }

    @Override
    public void destroy() {
        // Release owned resources.
    }
}
```

These interfaces make the class depend directly on Spring. They are useful in infrastructure components but annotations or external method names usually keep application classes cleaner.

## 9.5 `@Bean` lifecycle methods

```java
@Bean(initMethod = "open", destroyMethod = "close")
TemplateStore templateStore() {
    return new FileTemplateStore();
}
```

This is useful for a class you cannot modify. Spring can also infer public `close` or `shutdown` methods for many `@Bean` definitions; specify the method when training material should be explicit.

## 9.6 Callback order when multiple mechanisms exist

Initialization order is broadly:

1. `@PostConstruct`;
2. `InitializingBean.afterPropertiesSet()`;
3. custom init method.

Destruction order is broadly:

1. `@PreDestroy`;
2. `DisposableBean.destroy()`;
3. custom destroy method.

Using all mechanisms on one bean is rarely necessary. Choose one clear style.

## 9.7 Validation timing

Constructor validation is best for invariants based only on constructor arguments:

```java
public RetryPolicy(int attempts) {
    if (attempts < 1) {
        throw new IllegalArgumentException("attempts must be positive");
    }
    this.attempts = attempts;
}
```

Initialization callbacks are useful when validation depends on setter-injected properties or container-provided state. Prefer constructor completeness so invalid objects do not exist even briefly.

## 9.8 Prototype lifecycle limitation

For prototype beans, Spring performs initialization but does not call destruction automatically. The client that requested the instance must release resources. This is one reason resource-owning prototypes require careful design.

## 9.9 Context shutdown

Use a closeable context or register a shutdown hook in standalone educational experiments:

```java
var context = new AnnotationConfigApplicationContext(TrainingConfiguration.class);
context.registerShutdownHook();
```

Try-with-resources gives clearer ownership:

```java
try (var context = new AnnotationConfigApplicationContext(TrainingConfiguration.class)) {
    // Inspect beans.
}
```

These fragments demonstrate lifecycle ownership; this repository does not include an executable main class.

## 9.10 Exceptions during initialization

If a required singleton fails to initialize, context refresh normally fails. The error often wraps the original cause. Diagnose from the deepest relevant `Caused by` message:

- invalid property;
- missing resource;
- duplicate registration;
- network dependency unavailable;
- exception in `@PostConstruct` or custom init.

Do not catch and ignore an exception that leaves a required bean unusable.

## Check your understanding

1. Does dependency injection happen before or after `@PostConstruct`?
2. Why might a post-processor return a different exposed object?
3. Name three initialization mechanisms in their order.
4. What must happen for singleton destruction callbacks to run?
5. Why are resource-owning prototypes risky?

## Summary

The container creates, injects, initializes, post-processes, exposes, and eventually destroys eligible beans. Pick one clear callback style, close the context, and remember that prototype destruction is not automatic.

[← Previous](08-bean-scopes.md) | [Next: Environment and resources →](10-environment-and-resources.md)
