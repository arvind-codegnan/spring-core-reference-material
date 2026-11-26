---
layout: default
title: MCQ Answer Key
---

# MCQ answer key with rationales

| Q | Answer | Rationale |
|---:|:---:|---|
| 1 | C | A Spring bean is an object created and managed using container metadata. |
| 2 | B | DI supplies a class's dependencies from an external assembler rather than hiding lookup or construction inside the consumer. |
| 3 | C | Dependency injection is Spring's principal mechanism for implementing Inversion of Control. |
| 4 | B | Constructor injection makes required collaborators explicit and supports complete, immutable construction. |
| 5 | C | Field injection hides the dependency from the public construction contract and complicates direct testing. |
| 6 | C | Spring can inject concrete types; interfaces are valuable when they model genuine substitution or boundaries. |
| 7 | B | An object graph is the runtime structure of objects and their references. |
| 8 | C | `BeanFactory` defines the foundational IoC container operations. |
| 9 | B | `ApplicationContext` extends `BeanFactory` and adds events, messages, environment, resources, and integration conveniences. |
| 10 | B | Eager singleton creation exposes missing dependencies and initialization failures during context startup. |
| 11 | B | A definition is metadata—a recipe—not the runtime object itself. |
| 12 | C | An `@Bean` method uses its method name as the default bean name. |
| 13 | B | `@Import` composes Java configuration classes and other supported configuration selectors/registrars. |
| 14 | A | `@Bean` lets configuration create types that cannot or should not carry application stereotype annotations. |
| 15 | C | Method parameters make configuration dependencies explicit and avoid service lookup. |
| 16 | B | Lite configuration does not intercept direct sibling method calls; Java call semantics apply. |
| 17 | B | `@DependsOn` is for indirect initialization ordering, not a substitute for constructor dependencies. |
| 18 | A | An alias adds another name for the same bean, not another object. |
| 19 | B | The method name is used unless names are explicitly supplied. |
| 20 | C | Configuration composes objects; multi-step business behavior belongs in application classes. |
| 21 | A | A stereotype is only candidate metadata; an enabled scan or explicit registration must process it. |
| 22 | B | Core Java configuration uses `@ComponentScan`; Boot's composed startup annotation is outside scope. |
| 23 | B | A marker class creates a compiler/refactoring-visible package reference instead of a fragile string. |
| 24 | C | Spring can select a component's single constructor without `@Autowired`. |
| 25 | B | `@Service` is a specialization of `@Component` conveying service-layer intent. |
| 26 | A | Spring annotations can be composed on a custom annotation as meta-annotations. |
| 27 | B | A required unresolved dependency prevents the bean from being created. |
| 28 | C | Multiple matching candidates require selection metadata or collection injection. |
| 29 | A | `@Primary` marks the preferred candidate when type matching finds several beans. |
| 30 | B | A qualifier narrows the candidate set for a particular dependency. |
| 31 | B | A semantic annotation states why a variant is needed and is safer than coupling to a generated name string. |
| 32 | B | A collection dependency gathers all beans assignable to the element type. |
| 33 | C | `@Order` and `Ordered` provide supported ordering metadata. |
| 34 | B | Spring uses matching bean names as keys for typed map injection. |
| 35 | B | Optional injection is appropriate only for true optionality; a no-op strategy can sometimes preserve a simpler contract. |
| 36 | B | `ObjectProvider` supports lazy, optional, repeated, and iterable resolution patterns. |
| 37 | C | Singleton is Spring's default bean scope. |
| 38 | B | Spring's singleton boundary is a bean definition within a container, not the entire JVM or class. |
| 39 | C | Shared mutable state must still be made thread-safe; scope is not synchronization. |
| 40 | B | A prototype definition creates a new object for each explicit container resolution. |
| 41 | B | Spring initializes prototypes but the receiving client owns destruction and cleanup. |
| 42 | A | Constructor resolution happens once during creation of the singleton, so the injected prototype reference is reused. |
| 43 | B | The instance must be constructed before dependencies, callbacks, or post-processing can be applied. |
| 44 | B | Spring 6 aligns with Jakarta namespaces; lifecycle annotations are in `jakarta.annotation`. |
| 45 | A | Destruction callbacks are tied to container shutdown, so a standalone context must be closed. |
| 46 | B | Spring's `Environment` exposes profiles and ordered property sources. |
| 47 | A | `getRequiredProperty` reports absence instead of returning null or a default. |
| 48 | B | Placeholder syntax resolves the key and uses the text after `:` as a default. |
| 49 | B | `#{...}` denotes a Spring Expression Language expression. |
| 50 | A | Placeholder configurers modify definition values early and should be registered without forcing premature configuration instantiation. |
| 51 | A | `@Profile` controls whether a definition is registered for the active profile expression. |
| 52 | B | A timeout is a variable configuration value; a profile is better for a coherent configuration variant. |
| 53 | B | A classpath resource may be a JAR entry and therefore have no ordinary filesystem `File`. |
| 54 | B | `classpath:` explicitly requests classpath resource resolution. |
| 55 | A | The code that opens the stream owns closing it, normally with try-with-resources. |
| 56 | B | Spring can publish arbitrary objects as events; extending `ApplicationEvent` is optional. |
| 57 | A | The default multicaster invokes listeners synchronously in the publishing thread. |
| 58 | C | Required request/response collaboration should normally be an explicit method call. |
| 59 | A | `@EventListener` marks a method as an application event listener. |
| 60 | A | `MessageSource` maps stable message codes to locale-sensitive text. |
| 61 | B | A stable hierarchical code remains valid as wording and locales change. |
| 62 | A | SpEL parses and evaluates runtime expressions against an evaluation context. |
| 63 | B | Safe navigation avoids a null dereference at the navigation operation; it does not replace validation. |
| 64 | A | A bean reference embedded in text is less visible and less type-safe than an explicit constructor parameter. |
| 65 | B | `SimpleEvaluationContext` intentionally offers a restricted subset suitable for controlled binding scenarios. |
| 66 | A | `Converter<S,T>` models one typed source-to-target transformation. |
| 67 | B | `Formatter` parses and prints a type using a supplied `Locale`. |
| 68 | A | Syntax/type conversion can succeed while a domain constraint rejects the resulting value. |
| 69 | A | `supports` identifies target classes for which the validator is applicable. |
| 70 | A | Allowed fields prevent mass assignment of authority-bearing or internal properties. |
| 71 | A | Factory post-processors inspect or change bean definitions before ordinary instances are created. |
| 72 | B | Bean post-processors receive bean instances before and after initialization callbacks. |
| 73 | A | Premature instances can bypass not-yet-registered post-processors and normal lifecycle behavior. |
| 74 | B | The `&` dereference prefix asks the factory for the `FactoryBean`, not its product. |
| 75 | A | Narrow constructor dependencies preserve visible design; broad context access encourages hidden lookups. |
| 76 | A | `NoUniqueBeanDefinitionException` reports that more than one candidate matches a single required value. |
| 77 | A | `BeanCurrentlyInCreationException` commonly appears during circular or re-entrant construction. |
| 78 | B | The outer exception names the context; the nested cause explains the actual failure. |
| 79 | C | A per-call immutable command has natural caller ownership and normally needs no container service. |
| 80 | C | Spring should clarify assembly and lifecycle around a sound object design, not become a global object registry. |

## Suggested scoring bands

| Score | Interpretation | Next action |
|---:|---|---|
| 72–80 | Strong beginner mastery | Attempt labs without reference notes |
| 60–71 | Good foundation | Review incorrect topic groups |
| 44–59 | Partial understanding | Revisit Modules 2–10 and repeat labs |
| 0–43 | Foundation not secure | Restart with the learning path and trainer discussion |

[← Return to question bank](mcqs.md)
