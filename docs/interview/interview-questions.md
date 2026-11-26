---
layout: default
title: Interview Questions and Model Answers
---

# Spring Core interview questions and model answers

The model answers are intentionally concise enough for an interview while still showing reasoning. Learners should adapt the wording rather than memorize it mechanically.

## Foundation questions

### 1. What is the Spring Framework?

Spring Framework is a modular Java framework. Its foundation is an IoC container that creates and assembles configured objects and offers core services such as lifecycle management, events, resources, messages, environment access, conversion, and validation integration.

### 2. What is IoC?

Inversion of Control means control over an operation—here, object construction and assembly—is moved from application consumers to an external framework/container. Application classes declare what they need; configuration and the container decide how those needs are supplied.

### 3. What is dependency injection?

DI is a form of IoC in which an object's dependencies are supplied from outside through constructors, factory methods, or properties. The object does not construct or look up those collaborators itself.

### 4. Can DI be used without Spring?

Yes. `new OrderService(new StandardPricePolicy())` is manual constructor injection. Spring automates object graph assembly, configuration, scope, and lifecycle around the same design principle.

### 5. What is a Spring bean?

A Spring bean is an object created or obtained and managed according to a bean definition in a Spring container. It remains an ordinary Java object; container ownership is the differentiator.

### 6. What is the difference between a JavaBean and a Spring bean?

A JavaBean follows conventions such as properties and accessors. A Spring bean simply means a container-managed object; it need not have setters or a no-argument constructor.

### 7. What is an object graph?

It is a set of object instances and the references connecting collaborators. The container builds a configured object graph by resolving dependencies between bean definitions.

### 8. What are the main Core Container modules?

`spring-core`, `spring-beans`, `spring-context`, and `spring-expression`, with `spring-jcl` providing framework logging support. `spring-context` builds on the lower-level modules.

### 9. What does Spring not solve automatically?

It does not guarantee good object-oriented design, correct business rules, thread safety, secure configuration, sensible transaction boundaries, or proper ownership. It can assemble a poor design as readily as a good one.

### 10. What is the Service Locator anti-pattern in Spring code?

A business class calls `ApplicationContext.getBean()` or a static registry to find dependencies. This hides requirements and couples the class to the container; constructor injection is clearer.

## Container and configuration questions

### 11. Compare `BeanFactory` and `ApplicationContext`.

`BeanFactory` is the foundational bean-definition, creation, and lookup contract. `ApplicationContext` extends it with application events, i18n messages, resource loading, environment/profiles, and automatic integration of many extension beans. `ApplicationContext` is the normal choice.

### 12. What is a bean definition?

Metadata describing a bean's class or factory, name, scope, dependencies, values, lazy state, and lifecycle callbacks. It is a recipe, not the runtime instance.

### 13. What metadata styles does Spring support?

Java configuration with `@Configuration`/`@Bean`, annotation-based component scanning, XML definitions, and programmatic/functional registration. They all ultimately register bean definitions.

### 14. What does `@Configuration` do?

It marks a class as a source of bean definitions. In full mode, Spring can enhance it so calls between `@Bean` methods respect container-managed semantics.

### 15. What does `@Bean` do?

It registers the object returned by a configuration method as a bean definition. The method name is the default bean name, and parameters are resolved as dependencies.

### 16. What is `proxyBeanMethods = false`?

It opts a configuration class into lite semantics without intercepting calls between bean methods. Direct sibling calls are normal Java calls, so parameter injection should be used to reference other beans.

### 17. When would you prefer `@Bean` over `@Component`?

For third-party or JDK types, explicit construction logic, configuration-derived factory decisions, or when I want bean creation visible in one configuration module.

### 18. What does `@Import` do?

It composes configuration by importing other configuration classes or supported selectors/registrars. For basics, it lets a root configuration assemble cohesive module configurations.

### 19. What is `@DependsOn`?

It expresses an initialization-order dependency not represented by a normal object reference. Ordinary collaboration should use constructor or bean-method parameters instead.

### 20. What is lazy initialization?

It delays bean creation until first use. It can reduce startup work but also moves configuration failures to runtime and may not delay a bean that an eager singleton immediately needs.

## Scanning and DI questions

### 21. What is component scanning?

The container searches configured package roots for classes with component stereotypes and registers bean definitions from their metadata. It does not scan every classpath package automatically in plain Core Framework.

### 22. Name Spring stereotype annotations.

`@Component` is the general stereotype. `@Service`, `@Repository`, and `@Controller` specialize it to communicate architectural roles; `@Configuration` is also component metadata with configuration semantics.

### 23. Is `@Autowired` required on a single constructor?

No. Spring can choose the sole constructor of a managed class. With multiple constructors, I make selection explicit and review why multiple construction paths exist.

### 24. Compare constructor, setter, and field injection.

Constructor injection is best for required dependencies and complete immutable construction. Setter injection fits optional/reconfigurable collaborators with safe defaults. Field injection hides dependencies and makes direct tests and final fields difficult, so I avoid it in application code.

### 25. How does Spring resolve an injection point?

It finds candidates assignable to the required type, considers generic type information and autowire-candidate metadata, applies qualifiers and primary/priority rules, then injects one value or reports missing/ambiguous resolution. Collection injection gathers matching beans.

### 26. Compare `@Primary` and `@Qualifier`.

`@Primary` is a general default preference among several type matches. `@Qualifier` expresses a specific semantic requirement at an injection point and narrows the candidate set.

### 27. How do you inject all implementations of an interface?

Inject `List<Interface>` or `Map<String, Interface>`. Define order with `@Order`/`Ordered`, and copy the collection if the consumer should keep an immutable view.

### 28. What are the keys in typed map injection?

Bean names. For `Map<String, Strategy>`, each entry maps the candidate's bean name to its instance.

### 29. How do you model an optional dependency?

Possibilities include `Optional<T>`, `@Nullable`, an optional setter, `ObjectProvider.getIfAvailable()`, or a no-op implementation. I first confirm that absence is valid rather than masking missing configuration.

### 30. What is `ObjectProvider`?

A Spring API for lazy, optional, repeated, and iterable dependency resolution. It is especially useful for retrieving a new prototype from a singleton, but it creates direct Spring coupling.

### 31. What is a circular dependency?

A dependency cycle such as A requiring B while B requires A. Constructor injection exposes it because neither object can be constructed first. I normally redesign responsibilities, introduce a coordinator, or change a reverse call to a suitable event.

### 32. Why are interfaces not mandatory for Spring DI?

Spring can resolve and inject concrete classes. Interfaces should model a useful abstraction or substitution, not exist merely to satisfy framework folklore.

## Scope and lifecycle questions

### 33. Explain Spring singleton scope precisely.

One shared instance per bean definition per container. Two definitions using the same class can produce two singleton instances, and another container can have another instance.

### 34. Compare Spring singleton scope with the GoF Singleton pattern.

GoF Singleton usually enforces one class-controlled global instance through static access/private construction. Spring singleton is container-controlled instance scope and does not require static access or a private constructor.

### 35. Is a singleton bean thread-safe?

Scope does not guarantee thread safety. Shared mutable state needs synchronization, concurrent structures, confinement, or redesign. Stateless and immutable singleton services are the safest default.

### 36. What is prototype scope?

The container creates a new instance for each explicit retrieval. It performs injection and initialization, but the receiver owns destruction and cleanup.

### 37. Why does a prototype injected into a singleton appear reused?

The prototype dependency is resolved once during singleton construction. Use a provider/application factory or scoped proxy when the singleton needs a new instance for each operation.

### 38. Describe the simplified bean lifecycle.

Instantiate, inject dependencies, invoke aware callbacks, run before-initialization post-processors, run initialization callbacks, run after-initialization post-processors, expose/use the bean, then invoke eligible destruction callbacks during context shutdown.

### 39. Compare lifecycle callback styles.

`@PostConstruct`/`@PreDestroy` are annotation-based and non-Spring-specific Jakarta APIs. `InitializingBean`/`DisposableBean` couple the class to Spring. `@Bean(initMethod, destroyMethod)` configures external or unmodifiable types.

### 40. Why might `@PreDestroy` not run?

The context might not close, the object may be unmanaged, the bean may be prototype-scoped, or shutdown may be abrupt. Lifecycle ownership must be explicit.

## Environment and core services questions

### 41. What does `Environment` provide?

Access to active/default profiles and ordered property sources, including typed required/optional property lookup.

### 42. Compare a property with a profile.

A property is a key/value input such as capacity or timeout. A profile conditionally registers a coherent configuration variant such as offline versus online.

### 43. Compare `${...}` and `#{...}`.

`${...}` resolves a property placeholder; `#{...}` evaluates SpEL. The first retrieves configuration, while the second computes against an evaluation context.

### 44. What is Spring's Resource abstraction?

`Resource` provides a uniform API over classpath entries, files, URLs, byte arrays, and other content sources. Code should not assume a resource always maps to a filesystem file.

### 45. How do application events work by default?

The publisher sends an event object through the application context's event multicaster. Matching listeners execute synchronously in the publishing thread unless a different executor is configured.

### 46. When should you not use an event?

When the caller needs a result, the action is mandatory for success, or ordering is central to the workflow. In those cases a direct dependency and method call are clearer.

### 47. What is `MessageSource`?

A strategy for resolving stable message codes, arguments, and locale into human-readable text. Locale-specific bundles can override a default bundle.

### 48. What are the risks of SpEL?

Complex expressions hide dependencies and business logic, reduce compile-time safety, and can be security-sensitive if untrusted text is evaluated with powerful type/method/bean access. I use short trusted expressions and restricted contexts.

## Conversion, validation, extension, and troubleshooting

### 49. Compare converter, formatter, binder, and validator.

A converter changes a source type to a target type. A formatter parses/prints with locale. A binder applies external property values to an object. A validator reports whether the resulting object is acceptable.

### 50. What is the difference between `BeanFactoryPostProcessor` and `BeanPostProcessor`?

A factory post-processor works with definition metadata before ordinary beans are created. A bean post-processor works with bean instances around initialization and may return wrappers or proxies.

### 51. What is `FactoryBean`?

A Spring container contract for a bean that produces another object. Normal name lookup returns the product; prefixing the name with `&` retrieves the factory.

### 52. What are `Aware` interfaces?

Callback contracts through which a bean receives infrastructure such as its name, factory, application context, environment, or resource loader. I prefer injecting the narrow required interface and avoid broad context awareness in business services.

### 53. How do you diagnose `NoSuchBeanDefinitionException`?

Check whether the definition was declared or scanned, the scan root, profile conditions, qualifier and generic type, context hierarchy, and whether the target object is container-managed.

### 54. How do you diagnose `NoUniqueBeanDefinitionException`?

List matching candidates and decide whether one should be primary, the consumer needs a qualifier, all should be injected as a collection, or the type boundary should be refined. Do not rely on accidental scan order.

### 55. What is your general Spring Core troubleshooting method?

Identify the failing bean and phase, classify the failure, follow nested causes, inspect registration and candidate rules, verify profiles/properties/resources, draw the smallest dependency graph, and fix metadata or design rather than masking the error.

## Scenario questions

### 56. A singleton service increments an `int` field for each request. What is wrong?

The shared increment is not atomic and can race. Scope does not synchronize access. Make the service stateless, use appropriate atomic/concurrent state with defined semantics, or move state to a dedicated thread-safe store.

### 57. Two `PaymentPolicy` beans exist; one consumer needs the export policy. What would you do?

Define a semantic qualifier such as `@Export`, mark the export bean with it, and place the qualifier on the consumer's constructor parameter. Use `@Primary` only for the general default.

### 58. A bean reads a template in `@PostConstruct` and startup fails. How do you investigate?

Read the nested initialization cause, verify the exact resource prefix/path and packaging, check active profiles and placeholder values, confirm stream handling, and decide whether the template is truly required. Do not mark the bean lazy merely to hide the failure.

### 59. A class calls `context.getBean()` inside every method. How would you refactor it?

List the looked-up collaborators, place required ones in the constructor, use a narrow factory/provider only where repeated dynamic resolution is essential, and remove the application context dependency from the business class.

### 60. A team wants every domain record to be prototype-scoped. What would you advise?

Most domain records are short-lived values with natural caller ownership; create them with ordinary constructors or factories. Prototype scope is useful only when container injection/initialization adds value and cleanup ownership is clear.
