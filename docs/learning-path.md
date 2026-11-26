---
layout: default
title: Learning Path
---

# Learning path

The material is ordered so that every Spring concept rests on an idea the learner already understands from Core Java.

![Learning path from Java objects to Spring container extension points](assets/diagrams/learning-path.svg)

## Recommended sequence

### Phase 1 — Establish the mental model

Read Modules 1–3. The learner should stop and verify these statements:

- A bean is still an ordinary Java object.
- The difference is who creates and manages it.
- A dependency is an object another object needs to do its work.
- Dependency injection does not remove object construction; it moves construction and assembly to a separate collaborator—the container.
- Configuration metadata tells the container what to create and how objects relate.

Complete Labs 1 and 2.

### Phase 2 — Define and connect beans

Read Modules 4–7. Compare explicit Java configuration with component scanning. Practise constructor injection first, then learn setter and optional injection as variations for specific needs.

Complete Labs 3–6.

### Phase 3 — Understand container behavior

Read Modules 8–10. Pay special attention to scope ownership, prototype cleanup, callback order, and the difference between properties and profiles.

Complete Labs 7–9.

### Phase 4 — Use supporting Core services

Read Modules 11–13. These chapters explain capabilities that are provided by the core container but are not themselves dependency injection.

Complete Labs 10 and 11.

### Phase 5 — Extend carefully and troubleshoot

Read Modules 14–15. These APIs are powerful; beginners should learn their purpose and risks before using them.

Complete Lab 12, the MCQs, and the interview question set.

## Suggested study loop

For each module:

1. Read the goals and key terms.
2. Redraw the diagram from memory.
3. Explain the concept aloud using a non-Spring Java example.
4. Trace every code fragment line by line.
5. Attempt the “Check your understanding” questions without looking back.
6. Complete the related lab before reading the solution.
7. Record one mistake or misconception corrected by the module.

## Prerequisite Java knowledge

A learner should be comfortable with:

- classes, objects, interfaces, constructors, and method calls;
- access modifiers, packages, annotations, and exceptions;
- collections and generics;
- enums, records, and basic lambda syntax;
- classpath basics and Maven coordinates;
- the difference between compile time and runtime.

The course does not require servlet, database, REST, Spring Boot, or microservice knowledge.
