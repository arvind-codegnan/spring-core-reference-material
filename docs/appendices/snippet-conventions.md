---
layout: default
title: Snippet Conventions
---

# Snippet conventions

Code blocks in this repository isolate one concept. Read them as teaching fragments, not complete compilation units.

## What may be omitted

- package declarations;
- imports;
- obvious getters or small method bodies;
- checked-exception handling unrelated to the concept;
- context bootstrapping;
- Maven project layout;
- logging configuration;
- test framework setup.

Ellipses (`...`) and comments such as `/* perform registration */` mean that unrelated implementation is intentionally absent.

## Java 21 conventions

- Use records for immutable event/value examples when their semantics fit.
- Use `var` only when the initializer makes the type obvious.
- Use `List.copyOf` or `Map.copyOf` when consumers retain injected collections.
- Use `Objects.requireNonNull` when a fragment needs to emphasize a constructor invariant.
- Use `Duration`, `Instant`, `Clock`, and `ZoneId` rather than legacy date/time types.
- Use try-with-resources for closeable contexts and streams.
- Do not use preview features in baseline course material.

## Spring conventions

- Constructor injection is the default recommendation.
- A single constructor normally omits `@Autowired`.
- Java configuration receives dependencies as method parameters.
- Scanning uses marker classes instead of package-name strings when practical.
- Custom qualifiers express semantic variants.
- `@PostConstruct` and `@PreDestroy` imports are from `jakarta.annotation`.
- `@Value` is used sparingly; groups of values are assembled into an immutable settings object.
- Application services do not depend on `ApplicationContext` for lookup.

## How to turn a fragment into a learner experiment

In a separate scratch project—not in this documentation repository—a learner would normally:

1. create packages and add imports;
2. add the Maven coordinates from the dependency reference;
3. supply omitted method bodies and collaborators;
4. create an annotation context with a configuration class;
5. close the context after observation;
6. write assertions for object identity, resolution, and lifecycle behavior.

The trainer should decide when execution supports the learning goal. Reading and reasoning must come first.
