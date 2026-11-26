---
layout: default
title: Knowledge Review Checklists
---

# Knowledge review checklists

Use these statements for self-assessment. Mark an item complete only when you can explain it without reading the module and give a small Java example.

## Foundation

- [ ] I can distinguish the Spring ecosystem, Spring Framework, and Spring Boot.
- [ ] I can list the modules included in this course.
- [ ] I can define bean, container, metadata, dependency, and object graph.
- [ ] I can explain why not every object should be a Spring bean.
- [ ] I can explain what Spring does not replace in Java design.

## IoC and DI

- [ ] I can explain IoC in terms of construction and assembly control.
- [ ] I can show manual DI without Spring.
- [ ] I can compare constructor, setter, and field injection.
- [ ] I can distinguish injection from Service Locator lookup.
- [ ] I can explain why a constructor cycle is valuable design feedback.

## Container

- [ ] I can distinguish `BeanFactory` and `ApplicationContext`.
- [ ] I can name a suitable annotation context implementation.
- [ ] I can distinguish a bean definition from an instance.
- [ ] I understand default eager singleton initialization.
- [ ] I can explain why a manually created object is not managed.

## Metadata and configuration

- [ ] I can identify Java configuration, scanning, and XML as metadata styles.
- [ ] I know the default name of an `@Bean` method.
- [ ] I can use `@Import` to compose configuration.
- [ ] I prefer `@Bean` method parameters over sibling calls or context lookup.
- [ ] I understand the consequence of `proxyBeanMethods = false`.

## Scanning

- [ ] I can configure a narrow scan with marker classes.
- [ ] I know that a stereotype alone does not register a bean.
- [ ] I can use a single constructor without `@Autowired`.
- [ ] I can create and justify a custom stereotype.
- [ ] I can diagnose a component that was not discovered.

## Dependency resolution

- [ ] I can explain zero, one, and multiple candidate outcomes.
- [ ] I can distinguish `@Primary` from `@Qualifier`.
- [ ] I can inject ordered lists and named maps of strategies.
- [ ] I can model genuine optionality.
- [ ] I can explain when `ObjectProvider` is useful and what coupling it adds.

## Scope and lifecycle

- [ ] I can state singleton scope precisely.
- [ ] I know that singleton does not imply thread safety.
- [ ] I understand prototype creation and destruction ownership.
- [ ] I can explain a singleton–prototype scope mismatch.
- [ ] I can order construction, injection, initialization, use, and destruction.

## Environment and resources

- [ ] I can distinguish property sources, placeholders, SpEL, and profiles.
- [ ] I can read a required typed property.
- [ ] I can explain why a factory-level placeholder configurer may be static.
- [ ] I can select a resource with an explicit prefix.
- [ ] I do not assume every resource is a file.

## Events and messages

- [ ] I can publish and listen for an ordinary object event.
- [ ] I know event delivery is synchronous by default.
- [ ] I can decide when a direct call is clearer than an event.
- [ ] I can configure and use a message source.
- [ ] I use stable message codes rather than full sentences as keys.

## SpEL, conversion, and validation

- [ ] I can distinguish `${...}` and `#{...}`.
- [ ] I treat expression text as code and restrict untrusted evaluation.
- [ ] I can implement a focused `Converter<S,T>`.
- [ ] I can distinguish conversion, formatting, binding, and validation.
- [ ] I can use allowed fields to reduce mass-assignment risk.

## Extension points and troubleshooting

- [ ] I can distinguish factory and bean post-processors by input and timing.
- [ ] I understand `FactoryBean` product lookup and the `&` prefix.
- [ ] I prefer narrow constructor injection over broad aware callbacks.
- [ ] I can classify missing, ambiguous, creation, scope, and cycle errors.
- [ ] I can read a wrapped Spring exception from bean context to deepest relevant cause.

## Final teach-back

Prepare a ten-minute explanation that includes:

1. one manual DI example;
2. one Java configuration example;
3. one candidate ambiguity and its fix;
4. one scope/lifecycle warning;
5. one troubleshooting walkthrough.

If the explanation depends on Spring Boot vocabulary, revise it to use only Core Framework concepts.
