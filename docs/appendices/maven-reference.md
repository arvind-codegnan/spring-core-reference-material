---
layout: default
title: Maven Dependency Reference
---

# Maven dependency reference

This page teaches Maven coordinates and version alignment. It is not a complete POM and this repository intentionally contains no buildable source tree.

## Baseline properties

```xml
<properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <spring.framework.version>6.2.19</spring.framework.version>
</properties>
```

`maven.compiler.release` asks `javac` to compile against the Java 21 language and documented platform API. It is normally safer than independently setting `source` and `target`.

## Smallest direct Spring dependency for these topics

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>${spring.framework.version}</version>
    </dependency>
</dependencies>
```

`spring-context` transitively supplies the Core Container foundation used by the lessons, including beans, core, expression, and logging integration artifacts.

## BOM-aligned form

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-framework-bom</artifactId>
            <version>${spring.framework.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
    </dependency>
</dependencies>
```

A BOM supplies compatible versions for Spring Framework modules. It does not add a dependency by itself; the `spring-context` dependency is still declared.

## Compiler plugin fragment

Apache Maven Compiler Plugin 3.15.0 is a current plugin line that supports the `release` setting:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.15.0</version>
            <configuration>
                <release>${maven.compiler.release}</release>
            </configuration>
        </plugin>
    </plugins>
</build>
```

The property is sufficient for common modern Maven projects, while the explicit plugin block makes the teaching baseline visible and repeatable.

## Optional annotation APIs

Lifecycle annotations are in Jakarta packages in Spring 6:

```xml
<dependency>
    <groupId>jakarta.annotation</groupId>
    <artifactId>jakarta.annotation-api</artifactId>
    <version><!-- choose an approved compatible version --></version>
</dependency>
```

Whether this must be declared directly depends on the learner project's full dependency graph. Do not copy an arbitrary version from training notes into production; align it through the project's platform or dependency policy.

Jakarta Bean Validation requires both an API and a provider. Those dependencies are mentioned in Module 13 but are not pinned here because this course does not build a runnable validation application.

## Direct versus transitive dependency

| Kind | Meaning |
|---|---|
| Direct | Declared by the current project's POM |
| Transitive | Reached through another declared dependency |
| Managed | Version supplied by dependency management/BOM |
| Optional | Not automatically propagated to downstream consumers |
| Test | Available only on the test classpath |

## Useful Maven inspection commands

In a separate learner-owned Maven project:

```text
mvn -version
mvn dependency:tree
mvn help:effective-pom
```

- `mvn -version` confirms Maven 3.9.x and its Java 21 runtime.
- `dependency:tree` explains why a JAR is present.
- `effective-pom` shows inherited and managed plugin/dependency configuration.

## Version consistency rules

- Do not mix arbitrary versions of `spring-core`, `spring-beans`, and `spring-context`.
- Prefer the Spring Framework BOM when declaring several modules directly.
- Do not add Spring Boot starters to this Core-only course.
- Do not use `LATEST` or version ranges for repeatable training.
- Inspect the dependency tree before excluding a transitive dependency.
- Keep the exact course baseline at Spring Framework 6.2.19.

## Why there is no `pom.xml` in this repository

A root POM plus source folders would imply a buildable example. The user-facing goal is a GitHub Pages reference site with focused snippets, so Maven content remains explanatory.
