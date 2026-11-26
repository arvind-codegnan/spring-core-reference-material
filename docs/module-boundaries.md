---
layout: default
title: Scope and Module Boundaries
---

# Scope and module boundaries

“Spring” can refer to an ecosystem containing many projects. This course focuses on the foundation of the Spring Framework, specifically the Core Container and closely related core services.

![Spring ecosystem with the Core Container highlighted and other projects out of scope](assets/diagrams/spring-scope.svg)

## Included JAR modules

| Module | What learners use it for |
|---|---|
| `spring-core` | Fundamental utilities, resource abstraction, type resolution, metadata support |
| `spring-beans` | Bean definitions, bean factories, property access, type conversion integration |
| `spring-context` | `ApplicationContext`, annotation configuration, events, i18n, environment |
| `spring-expression` | Spring Expression Language (SpEL) |
| `spring-jcl` | Spring's internal logging bridge |

Declaring `spring-context` normally brings the other required core artifacts transitively. The modules are shown separately so learners understand responsibilities rather than assuming Spring is one giant JAR.

## Included concepts

- IoC and dependency injection
- Bean creation, naming, aliases, dependencies, scopes, and lifecycle
- Java-based and annotation-based configuration
- Component scanning and stereotype annotations
- Profiles, properties, and resource loading
- Application events and message sources
- SpEL, conversion, formatting, and validation
- Selected extension points such as post-processors and `FactoryBean`

## Explicitly excluded

| Area | Reason for exclusion |
|---|---|
| Spring Boot | Adds opinionated auto-configuration and application startup concerns |
| Spring MVC / WebFlux | Web request processing is a separate module and course |
| Spring Data / ORM / JDBC | Persistence and transactions require their own foundation |
| Spring Security | Authentication and authorization are separate concerns |
| Spring AOP | Proxy and cross-cutting behavior are not needed for Core basics |
| Spring Cloud / microservices | Distributed-system patterns build on multiple later skills |
| Jakarta Servlet / application servers | This repository is not a web application |

## A useful dependency picture

```text
spring-context
  uses spring-beans
  uses spring-core
  uses spring-expression
  uses spring-jcl through spring-core
```

This is a conceptual dependency picture, not a complete artifact graph. Maven may show additional details for a particular release.

## Version position

The course pins Spring Framework 6.2.19 for repeatable training. Spring's official June 2026 announcement describes 6.2.19 as likely the final open-source 6.2.x release and recommends considering 7.0.x for future upgrades. Pinning a version makes the exercises stable; it is not a claim that every new production system should remain on that line forever.
