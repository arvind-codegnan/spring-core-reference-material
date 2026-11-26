---
layout: default
title: 1. Spring Foundation
---

# 1. Spring foundation

## Goals

By the end of this module, a learner should be able to explain what the Spring Framework is, why object wiring becomes a design concern, and which Spring modules this course includes.

## 1.1 From individual objects to object graphs

A Java class rarely works alone. A billing service may require a tax calculator, an invoice formatter, and an audit writer. The set of objects and their references is an **object graph**.

```java
public final class BillingService {
    private final TaxCalculator taxCalculator;
    private final InvoiceFormatter invoiceFormatter;

    public BillingService(
            TaxCalculator taxCalculator,
            InvoiceFormatter invoiceFormatter) {
        this.taxCalculator = taxCalculator;
        this.invoiceFormatter = invoiceFormatter;
    }
}
```

`BillingService` declares what it needs but does not decide which concrete implementations to create. That separation is ordinary object-oriented design; Spring automates the assembly.

### Without a separate assembler

```java
public final class BillingService {
    private final TaxCalculator taxCalculator = new IndiaTaxCalculator();
    private final InvoiceFormatter invoiceFormatter = new PdfInvoiceFormatter();
}
```

This version hard-codes policy decisions inside the consumer:

- `BillingService` is coupled to concrete classes.
- Replacing the formatter requires changing the service.
- Isolated testing is harder because collaborators cannot be supplied.
- Object construction spreads across business classes.

The problem is not the `new` keyword itself. Every object must be constructed somewhere. The design problem is **who owns construction and assembly decisions**.

## 1.2 What Spring Framework provides

Spring Framework is a modular Java framework. At its center is a container that:

1. reads configuration metadata;
2. creates selected objects;
3. supplies their dependencies;
4. applies container services such as lifecycle callbacks;
5. makes the managed object graph available for use.

Objects managed by the container are called **beans**. A bean is not a special Java language feature and does not have to extend a Spring base class.

```java
public final class TaxCalculator {
    public BigDecimal calculate(BigDecimal taxableAmount) {
        // Focused teaching fragment: calculation intentionally omitted.
        return BigDecimal.ZERO;
    }
}
```

This class can become a bean through configuration even though it contains no Spring import.

## 1.3 Framework, library, and container

| Term | Practical meaning |
|---|---|
| Library | Your code calls reusable library code when needed |
| Framework | Supplies an overall model and calls configured application code at defined points |
| Container | Creates, configures, connects, and manages selected objects |
| Bean | An object managed by the Spring container |
| Metadata | Instructions describing bean creation and relationships |

The boundary is not absolute, but it helps explain “inversion”: application code no longer coordinates every construction step itself.

## 1.4 Spring ecosystem versus Spring Framework

The Spring ecosystem includes Spring Framework, Spring Boot, Spring Data, Spring Security, Spring Cloud, and many other projects. They have separate responsibilities and release cycles.

This course uses only core framework capabilities. It does not teach Boot's auto-configuration, web controllers, repositories, security filters, or distributed-system patterns.

## 1.5 Core module responsibilities

- `spring-core`: low-level utilities and the Resource abstraction.
- `spring-beans`: IoC container foundation and bean manipulation.
- `spring-context`: application context, annotations, events, messages, and environment.
- `spring-expression`: SpEL parser and evaluation model.
- `spring-jcl`: framework infrastructure logging bridge.

In Maven, `spring-context` is often the single direct dependency used for Core Container learning because it depends on the necessary underlying modules.

## 1.6 What Spring does not replace

Spring does not replace:

- Java language fundamentals;
- object-oriented design;
- clear interfaces and domain models;
- build tools or source control;
- explicit decisions about ownership, mutability, error handling, and concurrency.

The container can wire a poor design just as easily as a good design. Dependency injection makes relationships visible; it does not automatically make them sensible.

## 1.7 First mental model

![Configuration metadata and application classes entering a container that produces managed beans](../assets/diagrams/container-overview.svg)

Think of the container as an assembler:

```text
class definitions + configuration metadata → container → managed object graph
```

The class definitions describe possible objects. Metadata tells Spring which objects to create and how to connect them. The resulting instances are beans.

## Common misconceptions

**“Every Java object is a bean.”**  
No. Only objects managed by the container are Spring beans. Domain objects created with `new` may remain ordinary objects.

**“A bean must be a JavaBean.”**  
No. Spring's use of “bean” means a container-managed object. Setters and a no-argument constructor are not universal requirements.

**“Spring Boot and Spring Framework are the same.”**  
No. Boot builds on Framework and adds opinionated configuration and operational conventions.

**“Dependency injection means no constructors.”**  
No. Constructor injection is the recommended form for required dependencies.

## Check your understanding

1. Why is object construction not itself the problem?
2. What extra characteristic turns an ordinary object into a Spring bean?
3. Name two responsibilities that belong to `spring-context`.
4. Why is a Spring Boot application outside this course?
5. Does using Spring guarantee loose coupling? Explain.

## Summary

Spring Core helps assemble and manage an object graph. Application classes remain normal Java classes, while configuration metadata tells the container which instances to create and how to connect them. Good design remains the developer's responsibility.

[Next: IoC and DI →](02-ioc-and-di.md)
