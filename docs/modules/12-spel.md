---
layout: default
title: 12. Spring Expression Language
---

# 12. Spring Expression Language (SpEL)

## Goals

- Distinguish SpEL from property placeholders.
- Read common expression forms.
- Explain evaluation context and security boundaries.
- Prefer plain Java when expressions reduce clarity.

## 12.1 What SpEL is

SpEL is an expression language that can query and manipulate an object graph at runtime. It supports property access, method calls, operators, types, constructors, collections, selection, projection, and bean references depending on the evaluation context.

```java
ExpressionParser parser = new SpelExpressionParser();
Expression expression = parser.parseExpression("'Spring'.toUpperCase()");
String result = expression.getValue(String.class); // "SPRING"
```

This fragment demonstrates the API, not a repository program.

## 12.2 SpEL versus placeholders

| Syntax | Purpose | Example |
|---|---|---|
| `${...}` | Resolve a property value | `${training.capacity:25}` |
| `#{...}` | Evaluate an expression | `#{2 * 20}` |

Property placeholder:

```java
@Value("${training.region:IN}")
String region;
```

SpEL:

```java
@Value("#{T(java.time.Clock).systemUTC()}")
Clock clock;
```

Plain `@Bean` Java is usually clearer for object construction than a complex expression.

## 12.3 Root object and properties

```java
record Course(String title, int capacity) { }

Course course = new Course("Spring Core", 30);
EvaluationContext context = new StandardEvaluationContext(course);
Integer capacity = parser.parseExpression("capacity")
        .getValue(context, Integer.class);
```

The root object is the default target for property access.

## 12.4 Operators

SpEL supports relational, logical, arithmetic, string, matching, and conditional operators:

```text
capacity >= 20
active and capacity > 0
title matches 'Spring.*'
displayName ?: 'Anonymous'
score > 60 ? 'PASS' : 'REVIEW'
```

The Elvis operator `?:` supplies a fallback for null or empty-like evaluation cases supported by the expression semantics.

## 12.5 Safe navigation

```text
instructor?.address?.city
```

Safe navigation prevents a null dereference at that navigation step. It does not prove the entire expression is logically valid; consumers still need an appropriate fallback or nullable result type.

## 12.6 Collections, selection, and projection

```text
courses.?[capacity > 20]      // selection
courses.![title]              // projection
courses.^[active]             // first matching element
courses.$[active]             // last matching element
```

These features are compact but can hide significant logic in configuration. Prefer Java streams for complex transformations.

## 12.7 Bean references

Within a configured application context, expressions may resolve named beans:

```java
@Value("#{@coursePolicy.maximumCapacity()}")
int capacity;
```

This creates a dependency that is less visible than a constructor parameter. Prefer normal injection when a class truly depends on another bean.

## 12.8 Evaluation context

The evaluation context controls available variables, root objects, type conversion, method/property access, bean resolution, and other capabilities.

![Expression, parser, evaluation context, and typed result](../assets/diagrams/spel-evaluation.svg)

`StandardEvaluationContext` exposes powerful capabilities. `SimpleEvaluationContext` is designed for restricted data-binding-style needs and intentionally excludes some language features.

## 12.9 Security

Never evaluate untrusted expressions with a powerful context. Depending on configuration, expressions can access types, constructors, methods, or beans.

Security guidance:

- Treat expression text as code, not harmless data.
- Do not accept arbitrary user-supplied SpEL.
- Prefer `SimpleEvaluationContext` for restricted scenarios.
- Expose only required variables and accessors.
- Avoid remote or stored expression configuration unless it is trusted and governed.
- Keep Spring Framework patched; expression engines can be security-sensitive.

## 12.10 When SpEL is appropriate

Good uses:

- a short annotation condition;
- a simple derived configuration value;
- a framework feature whose contract explicitly uses expressions;
- controlled data binding with a restricted context.

Prefer Java for:

- multi-step business rules;
- logic needing refactoring, static analysis, or unit tests;
- complex object construction;
- code that benefits from IDE type checking.

## Check your understanding

1. How does `#{...}` differ from `${...}`?
2. What is a root object?
3. Why can bean references in SpEL hide dependencies?
4. When should `SimpleEvaluationContext` be preferred?
5. Why must untrusted expression text be treated as code?

## Summary

SpEL is a powerful runtime expression language. Use short, controlled expressions and restricted evaluation contexts; prefer type-safe Java when logic becomes substantial.

[← Previous](11-events-and-i18n.md) | [Next: Conversion and validation →](13-conversion-and-validation.md)
