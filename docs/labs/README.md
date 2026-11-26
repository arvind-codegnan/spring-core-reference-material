---
layout: default
title: Lab Manual
---

# Lab manual

These labs are design-and-code-fragment exercises. They do not ask learners to create a complete application, `main` method, web endpoint, or runnable repository. A trainer may use them on paper, in a Markdown answer, or in a separate scratch project.

## Lab rules

- Use Java 21 language conventions.
- Assume Spring Framework 6.2.19 and Maven 3.9.x.
- Stay within Spring Core Container modules.
- Show only the types and configuration needed to demonstrate the concept.
- Prefer constructor injection for required dependencies.
- Explain reasoning; annotations without explanation do not receive full credit.
- Attempt each lab before opening [solutions](solutions.md).

## Lab map

| Lab | Topic | Suggested time | Module |
|---:|---|---:|---|
| 1 | Manual dependency injection | 30 min | 1–2 |
| 2 | Container mental model | 25 min | 2–3 |
| 3 | Java configuration | 40 min | 4–5 |
| 4 | Scanning and stereotypes | 35 min | 6 |
| 5 | Candidate selection | 40 min | 7 |
| 6 | Collections, optional values, providers | 45 min | 7 |
| 7 | Scopes and lifetime mismatch | 35 min | 8 |
| 8 | Lifecycle callbacks | 40 min | 9 |
| 9 | Properties, profiles, and resources | 50 min | 10 |
| 10 | Events and i18n | 45 min | 11 |
| 11 | SpEL, conversion, and validation | 55 min | 12–13 |
| 12 | Troubleshooting and review | 45 min | 14–15 |

---

## Lab 1 — Separate construction from behavior

### Scenario

An `EnrollmentService` creates a `CourseCatalog` and `SeatPolicy` internally. Trainers want to replace policies without editing the service.

```java
public final class EnrollmentService {
    private final CourseCatalog catalog = new InMemoryCourseCatalog();
    private final SeatPolicy policy = new StandardSeatPolicy();

    public EnrollmentResult enroll(String learnerId, String courseCode) {
        // Assume business behavior exists here.
        return null;
    }
}
```

### Tasks

1. Introduce meaningful interfaces only where substitution is useful.
2. Refactor `EnrollmentService` to constructor injection without any Spring annotation.
3. Show two manual object graphs: standard policy and wait-list policy.
4. Identify the composition root in each fragment.
5. State three testability/design improvements and one thing DI does not solve.

### Constraints

- Required fields must be `final`.
- The service must not call a registry or container.
- Do not create an interface for `EnrollmentService` unless you can justify a caller need.

### Evidence of completion

- A small class/interface fragment.
- Two wiring fragments.
- A five-sentence explanation of IoC versus manual DI.

---

## Lab 2 — Explain the container accurately

### Scenario

A fresher says: “Spring scans every Java object, turns all classes into singletons, and stores them globally.”

### Tasks

1. Rewrite the statement accurately using the terms class, bean definition, bean instance, metadata, container, and scope.
2. Draw an input-process-output diagram for an annotation context.
3. Compare `BeanFactory` and `ApplicationContext` in a table with at least five rows.
4. Explain why calling `new CourseCatalog()` does not retrieve the managed bean.
5. Explain the benefit and cost of eager singleton initialization.

### Evidence of completion

- Corrected paragraph.
- Diagram.
- Comparison table.
- Two short examples of managed versus unmanaged instances.

---

## Lab 3 — Design explicit Java configuration

### Scenario

A training module contains these relationships:

```text
CourseService → CourseCatalog
CourseService → CourseCodePolicy
CertificateService → CourseService
CertificateService → Clock
```

`InMemoryCourseCatalog` and `StandardCourseCodePolicy` are application types. `Clock` is a JDK type.

### Tasks

1. Write two cohesive `@Configuration` classes and one root configuration using `@Import`.
2. Declare every object with `@Bean`; do not use scanning in this lab.
3. Use method parameters instead of calls between `@Bean` methods.
4. Give the `Clock` bean a semantic name and inject it with a qualifier.
5. State the default bean name for every remaining method.
6. Decide whether `proxyBeanMethods = false` is safe and justify the answer.

### Extension

Add a second `Clock` for reporting in `Asia/Kolkata`. Show how candidate ambiguity is prevented.

---

## Lab 4 — Control component scanning

### Scenario

The packages are:

```text
training.catalog
training.enrollment
training.experimental
training.shared
```

Only catalog, enrollment, and shared components should be registered.

### Tasks

1. Create marker interfaces in the intended package roots.
2. Define a configuration class using `basePackageClasses`.
3. Annotate a catalog repository-like in-memory component and an enrollment service with suitable stereotypes.
4. Use single-constructor injection without `@Autowired`.
5. Create a custom `@TrainingUseCase` stereotype and apply it to one class.
6. Explain how you would exclude types annotated `@Experimental` if the package layout could not change.
7. Predict default bean names.

### Mistake to diagnose

The `EnrollmentService` is annotated correctly but is still missing. List four configuration causes before suggesting code changes.

---

## Lab 5 — Resolve multiple candidates semantically

### Scenario

Three `CertificateFormat` implementations exist: PDF, plain text, and compact text. Most consumers should use PDF. `SmsCertificateService` must use compact text. `ExportService` needs every format in a defined order.

### Tasks

1. Define the interface and three focused component fragments.
2. Make PDF the normal default.
3. Create a custom semantic qualifier for compact output.
4. Inject the compact format into `SmsCertificateService`.
5. Inject all formats into `ExportService` as an immutable list.
6. Define deterministic ordering.
7. Explain why bean-name matching alone is more fragile.

### Questions

- What happens if two implementations are `@Primary`?
- Does `@Order` choose a single candidate for ordinary injection?
- What are map keys for `Map<String, CertificateFormat>`?

---

## Lab 6 — Model optional and repeated dependencies

### Scenario

`PreviewService` may use a watermark capability. `DraftService` needs a fresh `DraftDocument` on every `beginDraft()` call. `RuleEngine` applies every `EnrollmentRule` in order.

### Tasks

1. Model watermark absence in two ways: `Optional<Watermark>` and a no-op implementation.
2. Recommend one and explain the trade-off.
3. Declare `DraftDocument` as prototype metadata.
4. Inject `ObjectProvider<DraftDocument>` into the singleton `DraftService`.
5. Inject an ordered list of rules and make a defensive copy.
6. Explain why directly injecting one prototype into the singleton is insufficient.
7. Identify where Spring coupling enters the design.

### Extension

Replace `ObjectProvider` with a small application-owned `DraftFactory` interface. Compare the designs.

---

## Lab 7 — Reason about scope and thread safety

### Scenario

Review these proposed beans:

1. Immutable `CourseCodePolicy`.
2. `StatisticsService` with a mutable `HashMap` updated by concurrent calls.
3. Operation-specific `ReportBuilder`.
4. JDK `Clock`.
5. A short-lived `EnrollmentCommand` value.

### Tasks

1. Recommend singleton, prototype, or ordinary Java construction for each.
2. Explain why singleton scope does not make `StatisticsService` safe.
3. Propose two safe redesigns for statistics state.
4. Show two singleton definitions of the same `Clock` class and explain why this does not violate Spring singleton semantics.
5. State who destroys a prototype.

### Evidence

Provide a decision table with ownership, mutability, scope, and reason columns.

---

## Lab 8 — Trace lifecycle and choose callbacks

### Scenario

`TemplateStore` receives a `Resource`, loads templates after injection, and owns a closeable cache.

### Tasks

1. Show an annotation-based lifecycle design with `@PostConstruct` and `@PreDestroy`.
2. Show an external configuration alternative with `initMethod` and `destroyMethod` for an unmodifiable class.
3. Put these stages in order: constructor, dependency injection, aware callback, before-init processor, `@PostConstruct`, after-init processor, bean use, `@PreDestroy`.
4. Explain what changes for prototype scope.
5. Show how a closeable annotation context should be owned in a standalone experiment.
6. Explain where constructor validation is better than initialization validation.

### Extension

Predict the callback order if a bean implements `InitializingBean` and also has `@PostConstruct` plus a custom init method.

---

## Lab 9 — Externalize configuration and locate resources

### Scenario

A course catalog needs:

- `training.catalog.capacity` as a required positive integer;
- `training.catalog.refresh` as a duration defaulting to `PT10M`;
- an `offline` implementation and an `online` implementation;
- a template at `classpath:/templates/course-summary.txt`.

### Tasks

1. Show one `Environment`-based configuration method.
2. Show an alternative using `@Value` placeholders.
3. Register a placeholder configurer correctly in a standalone context.
4. Define profile-specific catalog beans without leaving an ambiguous candidate set.
5. Resolve the template as a `Resource` without converting it to `File`.
6. State when the stream is opened and who closes it.
7. Explain why the profile should not contain the numeric capacity.
8. List four security or operational rules for external properties/resources.

---

## Lab 10 — Use events and messages without hiding workflow

### Scenario

After a learner registers, audit and welcome-material preparation may react. The user-facing confirmation must support English and Hindi.

### Tasks

1. Create an immutable `LearnerRegistered` event.
2. Inject `ApplicationEventPublisher` into the registration service.
3. Create two listeners and define a reasoned order, or explain why no order should be required.
4. Explain default thread and exception behavior.
5. Decide which steps are mandatory business workflow and which are event reactions.
6. Define message keys and two bundle fragments.
7. Configure a `MessageSource` named correctly for an application context.
8. Resolve a message with a learner name argument and a supplied locale.

### Design challenge

If audit must succeed before registration is considered complete, should it remain a listener? Defend your answer.

---

## Lab 11 — Convert, validate, and constrain SpEL

### Scenario

External text describes a course code and capacity. A conditional listener should react only to high-priority alerts.

### Tasks

1. Define a `CourseCode` record with format invariant `AAA-999`.
2. Implement `Converter<String, CourseCode>` that normalizes case and whitespace.
3. Create a Spring `Validator` for a course draft: title required, capacity 1–100.
4. Use stable error codes and arguments.
5. Explain why `"-5"` can convert to an integer but still fail validation.
6. Write a short `@EventListener` SpEL condition for high priority.
7. Rewrite one unnecessarily complex SpEL expression as plain Java.
8. Give five controls for evaluating expressions safely.

### Binding security task

Given fields `title`, `capacity`, `internalApproval`, and `ownerId`, define an allowlist for learner-supplied values and justify excluded fields.

---

## Lab 12 — Diagnose a broken context

### Scenario A

```text
NoUniqueBeanDefinitionException:
expected single matching bean but found 2: standardPolicy,exportPolicy
```

### Scenario B

```text
BeanCreationException: Error creating bean 'templateStore'
caused by IllegalStateException: required template is missing
```

### Scenario C

```text
BeanCurrentlyInCreationException: courseService
```

### Tasks

1. Classify each failure as registration, ambiguity, construction/lifecycle, scope, or cycle.
2. Write a five-step diagnostic sequence for each.
3. Give two valid candidate-selection fixes for A and one invalid “fix.”
4. Identify where to inspect resource configuration for B.
5. Draw a possible dependency cycle for C and redesign it with a coordinator or event.
6. Review the following fragment and list at least eight issues:

```java
@Service
@Scope("singleton")
public class EverythingService {
    @Autowired private ApplicationContext context;
    private int currentUser;

    public void run() {
        var repository = context.getBean("repository");
        var helper = new Helper();
        // business work and resource loading
    }
}
```

7. Write a corrected design outline, not a complete implementation.

## Completion rubric

Each lab can be scored out of 10:

| Criterion | Marks |
|---|---:|
| Concept accuracy | 3 |
| Appropriate API/annotation use | 2 |
| Java design quality | 2 |
| Explanation and trade-offs | 2 |
| Scope compliance (no unrelated modules/application) | 1 |

[Open suggested solutions →](solutions.md)
