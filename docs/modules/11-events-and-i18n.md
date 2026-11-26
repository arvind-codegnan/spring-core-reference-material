---
layout: default
title: 11. Application Events and Internationalization
---

# 11. Application events and internationalization

## Goals

- Publish and handle application events conceptually.
- Explain default synchronous delivery and its consequences.
- Resolve locale-specific messages through `MessageSource`.

## 11.1 Why application events exist

Direct collaboration is clearest when one service needs a result from another. Events are useful when one component announces that something happened and zero or more listeners may react.

```java
public record LearnerRegistered(
        UUID learnerId,
        Instant occurredAt) { }
```

Events should describe completed facts, usually in past tense.

## 11.2 Publishing an event

```java
@Service
public final class RegistrationService {
    private final ApplicationEventPublisher events;

    public RegistrationService(ApplicationEventPublisher events) {
        this.events = events;
    }

    public void register(RegistrationCommand command) {
        UUID learnerId = /* perform registration */;
        events.publishEvent(new LearnerRegistered(learnerId, Instant.now()));
    }
}
```

Spring accepts ordinary objects as events; extending `ApplicationEvent` is not required.

## 11.3 Listening with `@EventListener`

```java
@Component
public final class WelcomeMaterialListener {

    @EventListener
    public void prepare(LearnerRegistered event) {
        // React to the completed fact.
    }
}
```

The parameter type identifies the event handled.

![Publisher sends an event through ApplicationContext to two independent listeners](../assets/diagrams/application-events.svg)

## 11.4 Default delivery is synchronous

By default, listeners run in the publisher's thread as part of the publish call. Consequences:

- a slow listener delays the publisher;
- a listener exception can propagate to the publisher;
- listener ordering can be controlled but should not become hidden workflow logic;
- thread-local state is visible because the same thread is used.

Asynchronous event handling requires deliberate executor configuration and changes error, ordering, and context behavior. That is an advanced topic, not an automatic property of events.

## 11.5 When not to use an event

Use a direct method call when:

- the caller needs a return value;
- the action is required for the caller's operation to succeed;
- ordering is central to the business workflow;
- hiding the dependency would make the design harder to understand.

Events are not a way to avoid defining dependencies. They model one-to-many notification and decoupled reaction.

## 11.6 Event ordering

```java
@EventListener
@Order(20)
public void updateSearchIndex(LearnerRegistered event) { }
```

Lower order values run earlier in the default synchronous multicaster. Heavy dependence on listener order suggests that the steps belong in an explicit orchestrator.

## 11.7 Generic and conditional listeners

A condition can filter delivery:

```java
@EventListener(condition = "#root.event.priority() == 'HIGH'")
public void handleHighPriority(TrainingAlert event) { }
```

The condition uses SpEL. Keep it simple; complex business rules deserve normal Java code.

## 11.8 Message sources

`MessageSource` resolves a message code for a locale.

```java
String message = messageSource.getMessage(
        "training.welcome",
        new Object[]{learnerName},
        Locale.ENGLISH);
```

Possible bundles:

```properties
# messages.properties
training.welcome=Welcome, {0}!
```

```properties
# messages_hi.properties
training.welcome=स्वागत है, {0}!
```

The base bundle supplies defaults. Locale-specific files override matching keys.

## 11.9 Configuring a message source

```java
@Bean
MessageSource messageSource() {
    var source = new ResourceBundleMessageSource();
    source.setBasename("messages");
    source.setDefaultEncoding("UTF-8");
    return source;
}
```

An `ApplicationContext` looks for a bean conventionally named `messageSource` for its message-resolution capability.

## 11.10 Message codes are contracts

Prefer stable, descriptive codes:

```text
validation.course.code.required
validation.course.capacity.positive
training.enrollment.confirmed
```

Do not use full English sentences as keys. Codes should remain stable when wording changes.

## 11.11 Events versus messages

| Application event | Internationalized message |
|---|---|
| Announces something happened | Converts a stable code to human-readable text |
| Delivered to listeners | Resolved for a locale |
| Part of object collaboration | Part of user-facing or log-facing presentation |
| May carry structured data | May substitute arguments into a text template |

## Check your understanding

1. Must a Spring event extend `ApplicationEvent`?
2. In which thread do listeners run by default?
3. When is a direct call clearer than an event?
4. Why should message codes be stable?
5. What conventional bean name enables context message resolution?

## Summary

Application events support decoupled notification, with synchronous delivery by default. `MessageSource` maps stable codes to locale-sensitive text. Both are core context services, but they solve different problems.

[← Previous](10-environment-and-resources.md) | [Next: SpEL →](12-spel.md)
