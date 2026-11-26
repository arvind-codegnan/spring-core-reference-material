---
layout: default
title: 10. Environment, Properties, Profiles, and Resources
---

# 10. Environment, properties, profiles, and resources

## Goals

- Distinguish a property source from a profile.
- Read required and optional values safely.
- Explain placeholder resolution and type conversion.
- Use Spring's Resource abstraction conceptually.

## 10.1 The `Environment` abstraction

`Environment` represents two related concerns:

- profiles that control conditional registration;
- properties drawn from ordered property sources.

```java
@Bean
RetryPolicy retryPolicy(Environment environment) {
    int attempts = environment.getRequiredProperty(
            "training.retry.max-attempts", Integer.class);
    return new RetryPolicy(attempts);
}
```

`getRequiredProperty` fails clearly when the value is absent. `getProperty` can provide a default:

```java
Duration timeout = environment.getProperty(
        "training.timeout", Duration.class, Duration.ofSeconds(5));
```

## 10.2 Property sources

A property source is a named source of key-value pairs. Common sources include:

- JVM system properties;
- operating-system environment variables;
- registered `.properties` files;
- test or programmatically added maps.

Property sources have precedence. If the same key exists in several sources, the higher-priority source wins.

Do not assume an operating-system environment variable maps to every dotted property name identically in plain Spring Core. Spring Boot adds relaxed binding behavior that is outside this course.

## 10.3 `@PropertySource`

```java
@Configuration
@PropertySource("classpath:training.properties")
class PropertyConfiguration { }
```

This adds a properties resource to the environment. A traditional placeholder configurer may be declared when needed for `${...}` resolution in a standalone context:

```java
@Bean
static PropertySourcesPlaceholderConfigurer propertyPlaceholders() {
    return new PropertySourcesPlaceholderConfigurer();
}
```

Static declaration helps ensure this factory-level processor is registered early.

## 10.4 Placeholders and SpEL are different

```java
@Value("${training.batch-size:25}")
int batchSize;
```

`${...}` is a property placeholder.

```java
@Value("#{2 * 20}")
int capacity;
```

`#{...}` is a SpEL expression.

They can sometimes be combined, but learners should first understand each mechanism separately.

## 10.5 Profiles

Profiles make bean definitions conditional:

```java
@Bean
@Profile("offline")
CourseCatalog offlineCatalog() {
    return new CachedCourseCatalog();
}

@Bean
@Profile("online")
CourseCatalog onlineCatalog() {
    return new RemoteCourseCatalog();
}
```

Activate a profile before refresh:

```java
var context = new AnnotationConfigApplicationContext();
context.getEnvironment().setActiveProfiles("offline");
context.register(TrainingConfiguration.class);
context.refresh();
```

This fragment shows ordering only; it is not a runnable repository entry point.

Profile expressions can include `!`, `&`, and `|` with appropriate grouping:

```java
@Profile("training & !production")
```

## 10.6 Properties versus profiles

| Need | Use |
|---|---|
| Change timeout from 3 to 5 seconds | Property |
| Choose local versus remote implementation | Possibly profile |
| Enable a small feature flag | Often a property/conditional registration design |
| Describe an environment family | Profile |
| Store secrets | External secret mechanism; never commit values |

Avoid creating a profile for every setting. A profile selects a coherent configuration set; a property supplies a value.

## 10.7 Resource abstraction

Spring's `Resource` interface gives a consistent view of content that may come from the classpath, filesystem, URL, byte array, or other source.

![ResourceLoader resolving classpath, filesystem, and URL locations to Resource objects](../assets/diagrams/resource-abstraction.svg)

Common implementations include:

- `ClassPathResource`;
- `FileSystemResource`;
- `UrlResource`;
- `ByteArrayResource`;
- `InputStreamResource`.

```java
Resource handbook = new ClassPathResource("handbook/policy.txt");
```

Use the abstraction rather than converting every resource to a `File`. A classpath resource inside a JAR may not have a normal filesystem path.

## 10.8 `ResourceLoader`

```java
public final class TemplateReader {
    private final ResourceLoader resourceLoader;

    public TemplateReader(ResourceLoader resourceLoader) {
        this.resourceLoader = resourceLoader;
    }

    Resource locate(String location) {
        return resourceLoader.getResource(location);
    }
}
```

Location prefixes influence resolution:

| Prefix | Meaning |
|---|---|
| `classpath:` | Classpath lookup |
| `file:` | Filesystem URL |
| `https:` | Network URL resource |
| none | Depends on the loader/context implementation |

For repeatability, use an explicit prefix when source semantics matter.

## 10.9 Resource patterns

`ResourcePatternResolver` supports patterns such as `classpath*:` and Ant-style paths:

```java
Resource[] templates = resolver.getResources(
        "classpath*:/templates/**/*.txt");
```

Pattern results can vary with classpath layout and JAR packaging. Treat broad classpath scanning as an integration concern and test the packaging form used in deployment.

## 10.10 Security and robustness

- Do not commit credentials in `.properties` examples.
- Validate externally supplied locations before loading them.
- Close streams opened from a resource.
- Avoid assuming `resource.exists()` guarantees a later read; external content can change.
- Use timeouts and allowlists when remote resources are truly required.
- Prefer immutable configuration objects after startup.

## Check your understanding

1. What two concerns does `Environment` represent?
2. How does a placeholder differ from SpEL?
3. Why should `@PropertySource` placeholder infrastructure often use a static bean method?
4. When is a profile more suitable than a property?
5. Why is converting every `Resource` to a `File` incorrect?

## Summary

The environment exposes ordered properties and active profiles. Properties supply values; profiles select configuration sets. Spring's Resource abstraction lets code consume content without assuming that it is a normal file.

[← Previous](09-bean-lifecycle.md) | [Next: Events and i18n →](11-events-and-i18n.md)
