---
layout: default
title: Delivery Guide
---

# Instructor delivery guide

## Teaching principles for zero-experience learners

### Begin with plain Java

Before showing an annotation, ask learners to wire two objects manually. Spring DI is easier to understand when it is seen as automation around a familiar constructor relationship.

### Separate three layers of thought

1. **Java design:** What does this class need?
2. **Metadata:** How is the dependency choice declared?
3. **Container behavior:** When is the object created, injected, and destroyed?

Most beginner confusion comes from mixing these layers.

### Use prediction before execution

For each snippet ask:

- Which definitions are registered?
- How many instances are created?
- Which constructor is selected?
- Which candidate wins and why?
- When does a callback run?
- Who owns cleanup?

The repository contains no runnable app so the learner must first reason about behavior.

## Misconceptions to surface deliberately

| Misconception | Corrective prompt |
|---|---|
| “Every object is a bean.” | Who created this particular instance? |
| “Singleton means one per JVM.” | What if two definitions use the same class? |
| “`@Component` works by itself.” | Which context registered the scan? |
| “Events are asynchronous.” | Which executor was configured? |
| “`@Autowired` is always required.” | How many constructors exist? |
| “Prototype cleanup is automatic.” | Which owner retains the instance? |
| “`@Primary` and `@Order` are the same.” | Are we selecting one or sorting many? |
| “Conversion proves validity.” | Is `-5` an integer and also a valid capacity? |

## Whiteboard prompts

- Draw the object graph before writing Spring metadata.
- Circle objects that need container services.
- Label each arrow “required,” “optional,” or “collection.”
- Mark scope and owner next to each node.
- Trace creation order and shutdown order.
- Replace a hidden lookup with a constructor parameter.

## Code review rubric

### Excellent

- Dependencies and ownership are explicit.
- Configuration is cohesive and small.
- Candidate selection communicates domain intent.
- State matches scope and concurrency expectations.
- Lifecycle and resource cleanup have clear owners.
- Explanation is framework-accurate.

### Developing

- Annotations are mostly correct but reasoning is incomplete.
- Bean names are used as accidental qualifiers.
- Optional dependencies hide missing configuration.
- Context access appears in application code.
- Scope/lifecycle claims are imprecise.

### Needs intervention

- Field injection everywhere.
- Global/static container lookup.
- Every class made a bean.
- Circular dependencies masked with `@Lazy`.
- Mandatory workflow hidden in events.
- External expressions or binding left unrestricted.

## Suggested viva prompts

1. Explain the same dependency with manual DI and Spring metadata.
2. Show how two beans of one type become ambiguous.
3. State the exact singleton boundary.
4. Trace `@PostConstruct` relative to injection.
5. Explain why a classpath resource may not be a file.
6. Choose between direct call and event for a required audit step.
7. Diagnose a missing bean without adding random annotations.

## Keeping the scope disciplined

If a learner asks about controllers, repositories backed by a database, auto-configuration, security, or transactions, record the question in a “later modules” list. Answer only enough to locate the topic and return to Core Container fundamentals.

## GitHub Pages delivery

- Use the course home as the navigation anchor.
- Share lab links without the solution page first.
- Use permalinks from GitHub Pages for reading assignments.
- Accept learner answers as Markdown pull requests if desired.
- Keep executable experiments in a separate training repository so this reference remains stable and non-application-oriented.
