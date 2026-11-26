---
layout: default
title: Tool Setup
---

# Tool setup and verification

This page describes the training baseline. The repository itself does not need Maven to render because GitHub Pages publishes Markdown.

## Required versions

| Tool | Required baseline | Purpose in the course |
|---|---|---|
| JDK | Java 21 | Language and runtime used in snippets and labs |
| Maven | 3.9.x | Dependency and build vocabulary used in explanations |
| Spring Framework | 6.2.19 | Core API baseline |
| Git | Any maintained version | Clone, edit, commit, and publish the material |

Spring Framework 6 requires Java 17 or later; Java 21 therefore satisfies the framework baseline.

## Verification commands

```text
java -version
javac -version
mvn -version
git --version
```

Expected observations:

- `java` and `javac` report version 21.
- Maven reports a 3.9.x version and shows Java 21 as its runtime.
- The Maven Java home points to the intended JDK.

## Why Maven appears in a non-runnable repository

Spring Framework is distributed as a set of JARs. Maven coordinates are the clearest way to identify exact modules and versions. This material therefore includes POM fragments to teach dependency declarations, transitive dependencies, the BOM, and Java release configuration. It does not provide a complete buildable source tree.

## Common setup problems

| Symptom | Likely cause | Check |
|---|---|---|
| Maven shows an older Java version | `JAVA_HOME` or `PATH` points to another JDK | Run `mvn -version` and inspect “Java home” |
| `release version 21 not supported` | Maven is running with an older JDK | Correct `JAVA_HOME`; Maven must invoke JDK 21's compiler |
| Spring types cannot be resolved | Dependency fragment was not placed in a real learner project | Add `spring-context:6.2.19` in that project |
| `javax.*` examples fail | Spring 6 moved applicable enterprise APIs to `jakarta.*` | Use current documentation and imports |
| Pages site displays raw text incorrectly | GitHub Pages source is not `/docs` | Configure Pages for the branch and `/docs` folder |

## IDE guidance

An IDE is optional for reading the repository. For lab work in a separate learner-owned scratch project:

- select JDK 21 as both project SDK and language level;
- import the project as Maven when a POM is used;
- enable annotation processing only when a separate library actually needs it—Spring's core annotations themselves do not require compile-time code generation;
- avoid generating a Spring Boot project, because Boot is outside this course.
