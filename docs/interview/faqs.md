---
layout: default
title: Frequently Asked Questions
---

# Frequently asked questions

## 1. Is Spring Core the same as Spring Boot?

No. Spring Core refers to foundational Spring Framework modules such as core, beans, context, and expression. Spring Boot builds on Framework and adds auto-configuration, starter dependencies, application startup, and operational conventions. This repository intentionally does not use Boot.

## 2. Is a Spring bean different from a Java object?

A bean is still a Java object. The difference is ownership: a Spring container creates or obtains it using a bean definition, injects dependencies, and applies eligible scope and lifecycle services.

## 3. Does every class need `@Component`?

No. Many domain values and short-lived objects should be created by ordinary Java code. A bean may also be declared through an `@Bean` method, XML, or programmatic registration.

## 4. Does `@Component` immediately create an object?

No. It marks the class as a component candidate. A configured scan or another registration mechanism must process it, after which scope and lazy/eager rules determine instance creation.

## 5. Is `@Autowired` required on constructors?

Not when a Spring-managed class has one constructor. Spring can select that constructor automatically. With multiple constructors, selection must be unambiguous.

## 6. Why prefer constructor injection?

It makes required dependencies visible, supports `final` fields, ensures valid construction, simplifies plain unit tests, and reveals classes with too many responsibilities.

## 7. Is setter injection always wrong?

No. It can be appropriate for an optional or deliberately reconfigurable collaborator, especially when a safe default leaves the object valid. Required dependencies normally belong in the constructor.

## 8. Why is field injection discouraged?

It hides dependencies from the constructor API, prevents normal final fields, makes direct construction incomplete, and usually requires a container or reflection during tests.

## 9. Do I need an interface for every service?

No. Create an interface when it expresses a genuine boundary, contract, or implementation variation. An interface created only to satisfy a habit adds indirection without meaning.

## 10. Is using `new` forbidden in Spring?

No. Objects must be created somewhere, and domain values should often use ordinary construction. The design concern is whether a class hard-codes a collaborator that ought to be supplied from outside.

## 11. What is the difference between `BeanFactory` and `ApplicationContext`?

`BeanFactory` is the foundational IoC container contract. `ApplicationContext` extends it with events, internationalization, resources, environment/profiles, and convenient extension integration. Most application code uses an application context.

## 12. Why should business code avoid `getBean()`?

Repeated lookup hides real dependencies and couples the class to Spring's container API, recreating the Service Locator pattern. Inject the specific dependency instead.

## 13. What is configuration metadata?

It is the set of instructions telling the container which beans exist, how they are created, what they depend on, their names/scopes, and lifecycle behavior. Java configuration, scanned annotations, and XML can all contribute metadata.

## 14. What is the default name of an `@Bean`?

The method name, unless one or more names are supplied in the annotation.

## 15. What is the default name of a scanned component?

Normally the short class name with an initial lowercase transformation according to JavaBeans rules—for example, `EnrollmentService` becomes `enrollmentService`. Explicit names and custom name generators can change this.

## 16. Should I use `@Bean` or `@Component`?

Use `@Component`/a stereotype when an application-owned class can be discovered naturally. Use `@Bean` when construction should be explicit, the class is third-party/JDK-owned, or configuration chooses parameters and implementations. They can coexist.

## 17. What is full versus lite configuration?

A standard `@Configuration` class may proxy `@Bean` method calls to preserve managed-bean semantics. Lite configuration—including `proxyBeanMethods = false`—uses normal Java calls. Method-parameter injection works clearly in both styles.

## 18. Why did a direct `@Bean` method call create two objects?

The configuration likely used lite semantics, such as `proxyBeanMethods = false`, so the call was an ordinary Java method invocation. Receive the dependency as a bean-method parameter instead.

## 19. What is the difference between `@Primary` and `@Qualifier`?

`@Primary` marks a general preferred candidate among type matches. `@Qualifier` narrows candidates for a specific semantic need at an injection point. A qualifier is more specific than a generic default preference.

## 20. Does `@Order` select a single bean?

It primarily orders a collection of candidates or ordered processing. It is not the normal way to resolve one ambiguous dependency; use `@Primary` or `@Qualifier`.

## 21. Why did Spring report `NoUniqueBeanDefinitionException`?

More than one bean matched a required single-value dependency and selection metadata did not identify the intended candidate. Add semantic selection, inject all candidates, or refine the type design.

## 22. What does `Optional<T>` injection mean?

The dependency may legitimately be absent. It should not be used to suppress an accidentally missing required bean. A no-op implementation can sometimes produce a clearer non-optional service contract.

## 23. What is `ObjectProvider<T>`?

It is a Spring provider API for lazy, optional, repeated, or iterable resolution. It is useful for prototype retrieval and integration boundaries but couples the consumer to Spring.

## 24. What exactly is a Spring singleton?

One shared instance per bean definition per container. It is not necessarily one object per class or JVM and does not require the GoF Singleton pattern.

## 25. Are singleton beans thread-safe?

Not automatically. A singleton is shared, so mutable state needs correct concurrency design. Stateless or immutable services are the safest default.

## 26. Why is my prototype reused inside a singleton?

The prototype was resolved once when the singleton was constructed. Use a provider/factory or an appropriate scoped proxy when the singleton needs a new instance repeatedly.

## 27. Does Spring destroy prototype beans?

Spring performs creation and initialization but does not automatically call prototype destruction callbacks. The receiver owns cleanup.

## 28. What is the initialization callback order?

When all mechanisms apply: `@PostConstruct`, then `InitializingBean.afterPropertiesSet()`, then a custom init method. Usually one mechanism is enough.

## 29. Why did `@PreDestroy` not run?

Common causes are: the context was not closed, the object was not container-managed, the bean was prototype-scoped, or the process ended without an orderly shutdown path.

## 30. What is the difference between a profile and a property?

A profile selects a coherent set of bean definitions; a property supplies a value. Use a property for timeouts or capacities and a profile for a meaningful configuration variant such as offline versus online.

## 31. What is the difference between `${...}` and `#{...}`?

`${...}` resolves a property placeholder. `#{...}` evaluates a SpEL expression. Combining them is possible but should not obscure configuration.

## 32. Why can a classpath resource fail when converted to `File`?

The resource may be packaged inside a JAR rather than stored as a standalone filesystem file. Consume it through the `Resource` stream or URL abstraction appropriate to the location.

## 33. Are Spring application events asynchronous?

Not by default. The standard application event multicaster invokes listeners in the publishing thread unless asynchronous behavior is explicitly configured.

## 34. Can a listener exception affect the publisher?

Yes, with default synchronous delivery an exception can propagate through the publish call. Required business workflow should normally be modeled explicitly rather than hidden in listeners.

## 35. Must events extend `ApplicationEvent`?

No. Spring can publish ordinary object instances.

## 36. What is a `MessageSource`?

It resolves stable message codes and arguments to locale-specific text. An application context conventionally uses a bean named `messageSource`.

## 37. Is SpEL safe for user input?

Arbitrary SpEL is code-like and can expose powerful operations depending on the evaluation context. Do not evaluate untrusted expression text; use restricted contexts and minimal capabilities where expressions are necessary.

## 38. When should I avoid SpEL?

Avoid it for multi-step business rules, complex construction, logic needing static typing/refactoring, and user-supplied expressions. Plain Java is usually clearer and easier to test.

## 39. What is the difference between conversion and validation?

Conversion changes representation or type. Validation decides whether the converted value is allowed. Text `-5` converts to an integer successfully but may violate a positive-capacity rule.

## 40. Why restrict fields during data binding?

To prevent callers from changing sensitive or authority-bearing properties they should not control. Purpose-specific input models and field allowlists reduce mass-assignment risk.

## 41. What is a `BeanPostProcessor`?

An infrastructure extension that can inspect or replace bean instances before and after initialization. Many framework annotation and proxy features rely on post-processing.

## 42. What is a `BeanFactoryPostProcessor`?

An extension that operates on bean definitions and factory metadata before ordinary beans are created. It should not eagerly create application beans.

## 43. What is `FactoryBean`?

A container contract for a bean whose main purpose is to produce another object. Normal lookup returns the product; `&name` returns the factory itself.

## 44. Is `FactoryBean` the same as a factory class?

No. A factory class is a general design pattern. `FactoryBean` is a Spring-specific contract integrated into bean name lookup and product lifecycle semantics.

## 45. Why avoid `ApplicationContextAware` in services?

It grants broad container access and encourages hidden string/type lookups. Inject narrower collaborators such as `Environment`, `ResourceLoader`, or the actual business dependency.

## 46. How should I read a Spring startup exception?

Identify the failing bean and phase from the outer message, then follow nested causes to the deepest relevant exception. Classify the problem as missing registration, ambiguity, construction/lifecycle failure, scope, or circular creation.

## 47. What usually causes `BeanCurrentlyInCreationException`?

A circular or re-entrant creation path. Draw the dependency graph and redesign the responsibility direction before adding setters or lazy proxies.

## 48. Can two definitions of the same class both be singleton beans?

Yes. Singleton is scoped to each bean definition and container. Each definition can hold its own single shared instance.

## 49. Does Maven 3.9 create the Spring container?

No. Maven resolves artifacts and runs build plugins. Spring Framework APIs create and operate the container at runtime in a real project.

## 50. Why does this repository contain POM snippets but no project?

The snippets teach exact module coordinates and Java 21 configuration without turning the reference material into a runnable application. Learners can transfer the fragment to their own scratch environment if a trainer wants execution.
