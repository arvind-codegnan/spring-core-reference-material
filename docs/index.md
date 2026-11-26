---
layout: default
title: Spring Core Basics
---

# Spring Core Basics

<span class="badge">Java 21</span> <span class="badge">Maven 3.9.x</span> <span class="badge">Spring 6.2.19</span>

This site is a structured reference for a Java fresher meeting the Spring Framework for the first time. It begins with plain Java object relationships, introduces IoC and dependency injection, then gradually explains how Spring creates, connects, configures, and manages objects.

> **Important:** this is teaching material, not a runnable application. Code blocks are intentionally focused fragments and may omit packages, imports, bootstrapping, or unrelated members.

## Learning outcomes

After completing the material, a learner should be able to:

1. Explain IoC, DI, bean, container, configuration metadata, scope, and lifecycle.
2. Distinguish `BeanFactory` from `ApplicationContext`.
3. Define beans with `@Configuration`/`@Bean` and with component scanning.
4. Select constructor, setter, field, collection, optional, and qualified injection appropriately.
5. Reason about singleton and prototype behavior without confusing Spring singleton scope with the GoF Singleton pattern.
6. Describe initialization and destruction callbacks in the correct order.
7. Use the Environment, profiles, properties, Resource abstraction, application events, i18n, and SpEL at a basic level.
8. Explain type conversion, formatting, validation, `BeanPostProcessor`, and `FactoryBean` without overusing them.
9. Diagnose common container errors from their messages and likely causes.
10. Answer entry-level Spring Core interview questions with concrete reasoning.

## Modules

| # | Module | Main idea |
|---:|---|---|
| 1 | [Spring foundation](modules/01-spring-foundation.md) | Why Spring exists and what “Core” means |
| 2 | [IoC and DI](modules/02-ioc-and-di.md) | Control is inverted; dependencies are supplied |
| 3 | [The container](modules/03-container.md) | `BeanFactory`, `ApplicationContext`, metadata |
| 4 | [Beans and metadata](modules/04-beans-and-metadata.md) | Bean definitions, names, aliases, dependencies |
| 5 | [Java configuration](modules/05-java-configuration.md) | `@Configuration`, `@Bean`, `@Import` |
| 6 | [Annotations and scanning](modules/06-annotations-and-scanning.md) | Stereotypes, scanning, bean names, filters |
| 7 | [Dependency injection in depth](modules/07-dependency-injection.md) | Constructor, setter, qualifiers, optional values |
| 8 | [Bean scopes](modules/08-bean-scopes.md) | Singleton, prototype, and scope boundaries |
| 9 | [Bean lifecycle](modules/09-bean-lifecycle.md) | Creation, post-processing, callbacks, shutdown |
| 10 | [Environment and resources](modules/10-environment-and-resources.md) | Profiles, properties, placeholders, resources |
| 11 | [Events and i18n](modules/11-events-and-i18n.md) | Decoupled notification and messages |
| 12 | [Spring Expression Language](modules/12-spel.md) | Safe use of expressions in configuration |
| 13 | [Conversion and validation](modules/13-conversion-and-validation.md) | Convert, format, bind, validate |
| 14 | [Extension points](modules/14-extension-points.md) | Post-processors, aware callbacks, factory beans |
| 15 | [Practices and troubleshooting](modules/15-practices-and-troubleshooting.md) | Design guidance and error diagnosis |

## Practice and assessment

- [Lab manual](labs/README.md) — twelve progressive, non-application exercises
- [Lab solutions](labs/solutions.md) — explanations and suggested fragments
- [MCQs](assessments/mcqs.md) — eighty questions
- [MCQ answer key](assessments/mcq-answer-key.md) — answers with rationales
- [Knowledge checklists](assessments/review-checklists.md) — self-assessment by topic
- [FAQs](interview/faqs.md) — beginner doubts answered directly
- [Interview questions](interview/interview-questions.md) — questions with model answers

## Instructor resources

- [Suggested session plan](instructor/session-plan.md)
- [Delivery and facilitation guide](instructor/delivery-guide.md)

## Reference pages

- [Tool setup and verification](setup.md)
- [Scope and module boundaries](module-boundaries.md)
- [Maven dependency reference](appendices/maven-reference.md)
- [Spring Core quick reference](appendices/quick-reference.md)
- [Snippet conventions](appendices/snippet-conventions.md)
- [Glossary](appendices/glossary.md)
- [Official references](appendices/references.md)
