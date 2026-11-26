---
layout: default
title: 15. Practices and Troubleshooting
---

# 15. Practices and troubleshooting

## Goals

- Apply consistent design rules to beginner Spring code.
- Diagnose common container failures systematically.
- Explain what Spring should and should not manage.

## 15.1 Recommended defaults

1. Use constructor injection for required collaborators.
2. Keep beans stateless or explicitly thread-safe when singleton-scoped.
3. Keep configuration classes focused on object composition.
4. Use narrow component-scan roots.
5. Prefer type-safe Java configuration over complex SpEL.
6. Use semantic qualifiers when multiple implementations are meaningful.
7. Validate external configuration at startup.
8. Close standalone contexts so destruction callbacks run.
9. Treat events as notifications, not hidden mandatory workflow.
10. Introduce extension points only for infrastructure needs.

## 15.2 What should be a bean?

Good bean candidates:

- stateless application services;
- policies and strategies shared by services;
- gateways or infrastructure adapters;
- configuration-derived immutable objects;
- resources with clear container-owned lifecycle;
- framework integration components.

Usually not bean candidates:

- every entity or value object;
- short-lived method results;
- request-specific data in a non-web context;
- collections created for one calculation;
- objects whose construction is naturally owned by an aggregate or factory.

Not every `new` is a failure of DI.

## 15.3 Package structure

Prefer feature-oriented packages when the domain is large enough:

```text
training.catalog
  CatalogConfiguration
  CourseCatalog
  CourseSearch

training.enrollment
  EnrollmentConfiguration
  EnrollmentService
  EnrollmentPolicy
```

Avoid one global package containing every `Service`, another containing every interface, and another containing every implementation when that separation hides feature cohesion.

## 15.4 Reading a nested Spring exception

Spring exceptions often wrap lower-level causes. Read from the outside for context, then find the deepest relevant cause.

```text
BeanCreationException: Error creating bean 'courseService'
  caused by UnsatisfiedDependencyException: constructor parameter 0
    caused by NoSuchBeanDefinitionException: no bean of type CourseCatalog
```

Interpretation:

1. `courseService` could not be created.
2. Its first constructor dependency failed.
3. No `CourseCatalog` candidate was registered.

Likely checks:

- Is the implementation annotated or declared with `@Bean`?
- Is it inside the scan root?
- Is its profile active?
- Is the required type correct?

## 15.5 Common exceptions

### `NoSuchBeanDefinitionException`

Meaning: no matching bean definition exists for a lookup or dependency.

Checks: registration, scan root, profile, qualifier, generic type, context hierarchy.

### `NoUniqueBeanDefinitionException`

Meaning: several candidates match and selection is ambiguous.

Fix: express intent with `@Primary`, `@Qualifier`, collection injection, or a clearer type boundary.

### `BeanCreationException`

Meaning: definition was found, but construction or initialization failed.

Check the nested cause: constructor exception, invalid property, lifecycle callback, missing resource, conversion error.

### `BeanCurrentlyInCreationException`

Often indicates a circular dependency or re-entrant creation. Redesign the cycle before using lazy workarounds.

### `BeanDefinitionOverrideException`

Two definitions attempt to use the same name while overriding is disallowed. Rename or remove the accidental duplicate.

### `ScopeNotActiveException`

A scoped bean is requested outside the context that activates its scope. Request/session scopes require a web-aware lifecycle.

## 15.6 Troubleshooting flow

```text
1. Identify the failing bean name and type.
2. Classify: missing, ambiguous, construction, lifecycle, or scope.
3. Read the deepest relevant cause.
4. Inspect definition registration and scan boundaries.
5. Inspect constructor parameters and qualifiers.
6. Check active profiles and required properties.
7. Reduce the configuration to the smallest failing graph.
8. Fix the design or metadata; do not mask the exception.
```

## 15.7 Logging for learning

Spring uses its JCL bridge for infrastructure logging. In a real learner scratch project, a supported logging backend can reveal definition registration and dependency resolution. Do not depend on debug logs as the primary explanation; first understand the object graph.

Avoid logging secrets from properties or full sensitive objects.

## 15.8 Anti-patterns

### Container everywhere

```java
class BillingService {
    BillingService(ApplicationContext context) { ... }
}
```

This grants broad lookup access and hides real dependencies. Inject the specific collaborators.

### Static context holder

A global static `ApplicationContext` recreates Service Locator behavior, complicates tests, and hides lifetime boundaries.

### Annotation-driven domain model

Placing Spring annotations on every domain value makes simple values container-dependent. Keep domain construction ordinary unless container management provides a real service.

### Field injection

Field injection hides required construction and makes isolated testing awkward.

### Profile explosion

Dozens of profiles for independent flags produce combinatorial configurations. Use properties for values and reserve profiles for coherent variants.

### Lazy as error suppression

Lazy initialization can move a failure from startup to the first user operation. Use it because deferred cost is valuable, not because the graph is broken.

## 15.9 Code review questions

- Can every required dependency be seen in the constructor?
- Is each bean's scope compatible with its mutable state?
- Are multiple candidates resolved semantically?
- Does configuration contain business decisions that belong elsewhere?
- Is a direct call clearer than an event?
- Will resources be closed by the correct owner?
- Can a missing property fail with a clear message?
- Is SpEL small, trusted, and necessary?
- Are validation and conversion kept distinct?
- Is an extension point actually required?

## 15.10 Final mental model

Spring Core is an object-assembly and lifecycle system:

```text
metadata defines → container creates → DI connects → lifecycle prepares
→ application uses → container destroys eligible beans
```

The best Spring code is still understandable as Java code. Container features should make wiring and infrastructure clearer, not hide business design.

## Check your understanding

1. Why should not every object become a bean?
2. What is the first diagnostic value in a wrapped exception?
3. Which exception normally signals ambiguity?
4. Why is a static context holder harmful?
5. State three default design rules you would enforce in a code review.

## Summary

Use Spring to express a clear object graph, not as a global registry. Diagnose errors by classifying the failure and following the nested cause. Good container configuration reinforces good Java design.

[← Previous](14-extension-points.md) | [Return to course home](../index.md)
