---
layout: default
title: 4. Beans and Configuration Metadata
---

# 4. Beans and configuration metadata

## Goals

- Explain what a bean definition describes.
- Understand bean names, aliases, types, dependencies, and ambiguity.
- Compare the three main metadata styles without mixing them accidentally.

## 4.1 What makes an object a bean?

A bean is an object whose creation and configuration are managed by a Spring container. A class does not become a bean merely because it has `@Component` written on it; a compatible context must discover or register that class.

## 4.2 Sources of configuration metadata

Spring supports several styles:

1. Java configuration with `@Configuration` and `@Bean`.
2. Annotation-based component scanning with stereotypes such as `@Component`.
3. XML bean definitions.
4. Programmatic functional registration through context APIs.

This course prioritizes the first two. XML is included as recognition knowledge because many existing enterprise systems still contain it.

![Java configuration, component scanning, and XML producing bean definitions consumed by one container](../assets/diagrams/configuration-styles.svg)

## 4.3 A bean definition contains metadata

Conceptually, a definition can specify:

- a class, supplier, or factory method;
- a bean name and aliases;
- scope;
- constructor arguments and property values;
- autowire candidate status;
- primary or priority hints;
- lazy initialization;
- initialization and destruction callbacks;
- dependencies that must initialize first.

Not every bean needs every setting.

## 4.4 Bean names

Every bean has at least one name in its factory.

```java
@Bean("courseCatalog")
Catalog catalog() {
    return new InMemoryCatalog();
}
```

The explicit bean name is `courseCatalog`; the method name would otherwise be the default.

Multiple aliases can be declared:

```java
@Bean(name = {"courseCatalog", "catalog", "trainingCatalog"})
Catalog catalog() {
    return new InMemoryCatalog();
}
```

Aliases can help migration, but too many names make configuration harder to understand.

## 4.5 Type-based resolution

When a constructor requires `TaxPolicy`, Spring searches for matching candidate beans.

```java
public FeeService(TaxPolicy taxPolicy) {
    this.taxPolicy = taxPolicy;
}
```

Outcomes:

| Candidates | Outcome |
|---:|---|
| 0 | Unsatisfied dependency error, unless the dependency is optional |
| 1 | Candidate is injected |
| More than 1 | Ambiguity unless selection metadata resolves it |

## 4.6 Resolving multiple candidates

### `@Primary`

```java
@Bean
@Primary
TaxPolicy standardTaxPolicy() {
    return new StandardTaxPolicy();
}

@Bean
TaxPolicy exportTaxPolicy() {
    return new ExportTaxPolicy();
}
```

`@Primary` is the default preference among type matches.

### `@Qualifier`

```java
public FeeService(@Qualifier("exportTaxPolicy") TaxPolicy taxPolicy) {
    this.taxPolicy = taxPolicy;
}
```

A qualifier narrows candidates at a particular injection point. It may be a bean name or a semantic qualifier annotation.

### Custom qualifier

```java
@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface OfflineMode { }
```

```java
@Bean
@OfflineMode
Catalog cachedCatalog() {
    return new CachedCatalog();
}
```

Semantic qualifiers survive method renaming better than string-based bean names.

## 4.7 Bean aliases versus qualifiers

- An **alias** is another name for the same bean definition.
- A **qualifier** filters matching candidates for injection.
- `@Primary` declares a preferred candidate when no stronger selection exists.

They solve related but different problems.

## 4.8 Dependencies between beans

The strongest way to express a dependency is a constructor parameter:

```java
@Bean
EnrollmentService enrollmentService(StudentRepository repository) {
    return new EnrollmentService(repository);
}
```

`@DependsOn` controls initialization order when one bean has an indirect side effect dependency not represented by a Java reference:

```java
@Bean
@DependsOn("sharedCacheInitializer")
Catalog catalog() {
    return new CachedCatalog();
}
```

Prefer normal constructor relationships. `@DependsOn` is for unusual lifecycle ordering, not ordinary collaboration.

## 4.9 Bean definition overriding

Registering two definitions with the same name can create an override or an error depending on context settings. Beginners should use unique, intentional names rather than relying on override behavior.

## 4.10 Inner beans and XML recognition

Legacy XML may embed an unnamed bean inside another definition:

```xml
<bean id="feeService" class="training.FeeService">
    <constructor-arg>
        <bean class="training.StandardTaxPolicy"/>
    </constructor-arg>
</bean>
```

The inner bean exists only as part of the containing metadata and is not independently addressable by a normal name.

## 4.11 Metadata should communicate intent

Good configuration answers:

- Which implementation is selected?
- Why are there multiple candidates?
- Which values vary by environment?
- Who owns lifecycle?
- What is required versus optional?

Configuration that relies on surprising names, hidden side effects, or broad scanning forces readers to reverse-engineer those answers.

## Check your understanding

1. Is `@Component` alone sufficient to create a bean?
2. What happens when two beans match one required type?
3. How does an alias differ from a qualifier?
4. When should `@DependsOn` be considered?
5. Why are semantic custom qualifiers useful?

## Summary

Bean definitions are metadata recipes. Names identify definitions; types and qualifiers drive dependency resolution. Constructor parameters should express normal dependencies, while ordering hints and aliases are specialized tools.

[← Previous](03-container.md) | [Next: Java configuration →](05-java-configuration.md)
