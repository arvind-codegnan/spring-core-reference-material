---
layout: default
title: 6. Annotation Configuration and Scanning
---

# 6. Annotation configuration and component scanning

## Goals

- Explain how scanning turns annotated classes into bean definitions.
- Distinguish stereotypes from dependency annotations.
- Control scan boundaries and bean naming.
- Resolve common annotation-driven ambiguities.

## 6.1 Stereotype annotations

`@Component` marks a class as a candidate for component scanning.

```java
@Component
public final class CourseCatalog {
    // Focused teaching type.
}
```

Specialized stereotypes include:

- `@Service` — service-layer intent;
- `@Repository` — persistence component intent and, in supported contexts, exception translation;
- `@Controller` — presentation component intent, outside this course's web scope;
- `@Configuration` — configuration source.

For Core basics, `@Component` and `@Service` are most relevant. Specialized stereotypes communicate architectural meaning; they do not magically make a class well-designed.

## 6.2 Enabling scanning

```java
@Configuration
@ComponentScan(basePackageClasses = TrainingModuleMarker.class)
public class TrainingConfiguration { }
```

Using a marker class is refactor-safe compared with a string package:

```java
package training.catalog;

public interface TrainingModuleMarker { }
```

When the context processes `@ComponentScan`, it searches the selected packages, reads class metadata, and registers definitions for candidates.

## 6.3 Scanning does not scan everything automatically

Spring Framework Core does not assume a root package. A class annotated with `@Service` is not registered unless:

- it lies under an enabled scan package;
- it is imported explicitly; or
- it is registered through another configuration mechanism.

Spring Boot's default package scanning behavior is outside this course.

## 6.4 Default bean names

```java
@Service
public final class EnrollmentService { }
```

The default name is normally `enrollmentService`: the short class name with an initial lowercase transformation according to JavaBeans naming rules.

An explicit name is possible:

```java
@Service("standardEnrollmentService")
public final class EnrollmentService { }
```

Prefer type-based injection and meaningful qualifiers. Avoid depending on default string names unnecessarily.

## 6.5 Constructor injection with scanned components

```java
@Service
public final class EnrollmentService {
    private final CourseCatalog catalog;
    private final EnrollmentPolicy policy;

    public EnrollmentService(CourseCatalog catalog, EnrollmentPolicy policy) {
        this.catalog = catalog;
        this.policy = policy;
    }
}
```

If a bean class has one constructor, Spring can use it without `@Autowired`.

With multiple constructors, selection must be unambiguous:

```java
@Service
public final class ImportService {
    private final Parser parser;

    @Autowired
    public ImportService(Parser parser) {
        this.parser = parser;
    }

    public ImportService() {
        this.parser = Parser.defaultParser();
    }
}
```

Multiple construction paths deserve design scrutiny. The no-argument path may create a different validity model.

## 6.6 `@Autowired`

`@Autowired` requests dependency resolution by type, with qualifier and candidate rules applied as needed. It can be placed on constructors, methods, fields, and parameters.

Recommended order for application code:

1. one unannotated constructor for required dependencies;
2. an explicitly annotated constructor when multiple constructors exist;
3. a setter for a genuinely optional dependency;
4. avoid field injection in normal application classes.

## 6.7 `@Inject` and `@Named`

Spring also supports Jakarta Dependency Injection annotations when the relevant API is present:

```java
public final class EnrollmentService {
    private final CourseCatalog catalog;

    @Inject
    public EnrollmentService(@Named("currentCatalog") CourseCatalog catalog) {
        this.catalog = catalog;
    }
}
```

`@Inject` is similar to required `@Autowired`, while `@Named` can name a component or candidate. Spring-specific annotations offer richer options such as `required`, `@Primary`, and semantic `@Qualifier` conventions.

## 6.8 Include and exclude filters

```java
@ComponentScan(
    basePackageClasses = TrainingModuleMarker.class,
    excludeFilters = @ComponentScan.Filter(
        type = FilterType.ANNOTATION,
        classes = Experimental.class))
class TrainingConfiguration { }
```

Filters can target annotations, assignable types, patterns, or custom logic. Broad, clever filters reduce predictability. Prefer clear package boundaries and small scan roots.

## 6.9 Meta-annotations

A custom annotation can compose Spring annotations:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Service
public @interface TrainingUseCase { }
```

```java
@TrainingUseCase
public final class RegisterLearner { }
```

This communicates project-specific intent. Use it only when the shared meaning is real, not to hide familiar annotations without benefit.

## 6.10 Java configuration and scanning together

```java
@Configuration
@ComponentScan(basePackageClasses = TrainingModuleMarker.class)
class TrainingConfiguration {

    @Bean
    Clock trainingClock() {
        return Clock.systemUTC();
    }
}
```

Application-owned services can be scanned; third-party or explicitly selected objects can be declared with `@Bean`.

## 6.11 Common failures

| Symptom | Likely cause |
|---|---|
| No qualifying bean | Class lies outside scan root, lacks definition, or profile is inactive |
| More than one candidate | Multiple implementations without qualifier/primary selection |
| Duplicate bean name | Two scanned classes produce the same default or explicit name |
| Annotation appears ignored | Object was created manually rather than by the container |
| Unexpected component included | Scan root is too broad or filter is incorrect |

## Check your understanding

1. What two steps are needed for a `@Service` class to become a bean?
2. Why is a marker-class scan safer than a package string?
3. Is `@Autowired` required on a single constructor?
4. When is a custom stereotype useful?
5. Why should scan roots be narrow?

## Summary

Stereotypes mark candidate classes; component scanning registers their bean definitions. Keep scan boundaries explicit, prefer constructor injection, and combine scanning with `@Bean` where explicit construction is clearer.

[← Previous](05-java-configuration.md) | [Next: Dependency injection in depth →](07-dependency-injection.md)
