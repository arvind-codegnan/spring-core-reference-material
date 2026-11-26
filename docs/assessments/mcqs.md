---
layout: default
title: MCQ Bank
---

# Multiple-choice question bank

Choose the single best answer unless the question explicitly says otherwise. Answers and rationales are on a [separate page](mcq-answer-key.md).

## Section A — Foundation, IoC, and container

### 1. What makes an ordinary Java object a Spring bean?

A. It extends `SpringObject`  
B. It has getter and setter methods  
C. It is created and managed by a Spring container  
D. It is declared in a Maven project

### 2. Which statement best describes Dependency Injection?

A. A class finds dependencies in a global registry  
B. A class receives dependencies from an external assembler  
C. A class creates all dependencies in its constructor  
D. Maven downloads all transitive dependencies

### 3. DI is a specialized form of which broader principle?

A. Encapsulation  
B. Serialization  
C. Inversion of Control  
D. Reflection

### 4. Which injection style is normally preferred for required dependencies?

A. Static field injection  
B. Constructor injection  
C. Public mutable field injection  
D. Service Locator lookup

### 5. Which is a key drawback of field injection?

A. Spring cannot perform it  
B. It requires every dependency to be primitive  
C. It hides required dependencies from the constructor contract  
D. It forces the class to be immutable

### 6. Which statement about interfaces and DI is correct?

A. Spring DI works only with interfaces  
B. Every Spring bean requires an interface  
C. Interfaces are useful for meaningful substitution but are not required  
D. Interfaces make circular dependencies impossible

### 7. What is an object graph?

A. A Maven dependency tree only  
B. Objects and the references connecting them  
C. A UML class diagram only  
D. A list of packages scanned by Spring

### 8. Which contract is the foundation of Spring's IoC container?

A. `ApplicationEventPublisher`  
B. `ResourceLoader`  
C. `BeanFactory`  
D. `MessageSource`

### 9. `ApplicationContext` is best described as:

A. A replacement for the Java compiler  
B. A richer container contract extending `BeanFactory`  
C. A Spring Boot-only interface  
D. A web server

### 10. Why are singleton beans generally created eagerly by an `ApplicationContext`?

A. To make every class globally accessible  
B. To discover many configuration errors at startup  
C. To prevent constructor injection  
D. To disable lifecycle callbacks

## Section B — Bean metadata and Java configuration

### 11. A bean definition is primarily:

A. The runtime state of a Java object  
B. Metadata describing how a bean should be created and managed  
C. A compiled class file  
D. A log message

### 12. What is the default bean name for this method?

```java
@Bean
CourseCatalog currentCatalog() { ... }
```

A. `CourseCatalog`  
B. `courseCatalog`  
C. `currentCatalog`  
D. `catalogBean`

### 13. Which annotation imports another Java configuration class?

A. `@Include`  
B. `@Import`  
C. `@Autowired`  
D. `@DependsOnType`

### 14. Why is an `@Bean` method useful for a JDK or third-party class?

A. You may not be able to add a stereotype annotation to that class  
B. JDK types cannot be constructor-injected  
C. Spring cannot call third-party constructors  
D. It converts the class into source code

### 15. Which is the clearest way for one `@Bean` definition to declare another bean dependency?

A. Read a static global variable  
B. Call `new` for the collaborator  
C. Accept the collaborator as a method parameter  
D. Search every bean name manually

### 16. With `@Configuration(proxyBeanMethods = false)`, a direct call to another `@Bean` method is:

A. Always intercepted by the container  
B. An ordinary Java method call  
C. A compile-time error  
D. Automatically asynchronous

### 17. What does `@DependsOn` primarily express?

A. Normal constructor collaboration  
B. An unusual initialization-order dependency  
C. A bean's Maven artifact  
D. A prototype's destruction callback

### 18. An alias is:

A. A second name for the same bean  
B. A second instance of the bean  
C. A qualifier that always wins  
D. A profile expression

### 19. If no explicit name is supplied, an `@Bean` method's default bean name comes from:

A. Its return type's package  
B. Its method name  
C. Its first parameter  
D. The active profile

### 20. Which content belongs least in a configuration method?

A. Choosing an implementation  
B. Constructing a third-party type  
C. Multi-step business workflow  
D. Supplying a configuration value

## Section C — Scanning and dependency resolution

### 21. What is required for a class annotated `@Service` to become a bean?

A. It must be discovered or registered by the context  
B. It must extend `ApplicationContext`  
C. It must be public and static  
D. It must contain a `main` method

### 22. Which annotation directly enables package scanning in Core Framework Java configuration?

A. `@ScanAll`  
B. `@ComponentScan`  
C. `@SpringBootApplication`  
D. `@EnableBeans`

### 23. Why can `basePackageClasses` be preferable to a package string?

A. It disables dependency injection  
B. It is more refactor-safe  
C. It scans the entire classpath  
D. It activates every profile

### 24. With one constructor, a scanned component normally:

A. Requires `@Autowired` on every parameter  
B. Requires field injection  
C. Can use that constructor without `@Autowired`  
D. Cannot receive dependencies

### 25. Which stereotype communicates service-layer intent?

A. `@Bean`  
B. `@Service`  
C. `@Value`  
D. `@Lazy`

### 26. A custom stereotype usually combines Spring annotations using:

A. A meta-annotation  
B. A Maven profile  
C. XML entity replacement  
D. A JVM agent

### 27. What happens when no bean matches a required constructor parameter?

A. Spring silently injects `null`  
B. The container normally reports an unsatisfied dependency  
C. Spring creates an interface instance  
D. The parameter is removed

### 28. What happens when two beans match a required type and no selection rule applies?

A. The oldest bean wins  
B. The first scanned file wins  
C. Dependency resolution is ambiguous  
D. Both beans are merged

### 29. What does `@Primary` express?

A. A preferred candidate among type matches  
B. A bean that cannot be destroyed  
C. A JVM-wide singleton  
D. The first lifecycle callback

### 30. What does `@Qualifier` do at an injection point?

A. Changes the Java type  
B. Narrows candidate selection  
C. Makes the bean prototype-scoped  
D. Starts component scanning

### 31. What is a benefit of a custom semantic qualifier?

A. It removes all annotations at runtime  
B. It expresses purpose without depending on a fragile bean-name string  
C. It makes every candidate primary  
D. It changes Maven dependency scope

### 32. Injecting `List<Rule>` normally supplies:

A. No rules unless a bean named `list` exists  
B. All matching `Rule` beans  
C. Only the primary rule  
D. A prototype list that Spring destroys

### 33. What controls deterministic order in an injected list of components?

A. Class file timestamp  
B. Package alphabetical order  
C. `@Order` or `Ordered`  
D. Bean scope only

### 34. For `Map<String, Formatter>`, the keys are normally:

A. Class names only  
B. Bean names  
C. Profile names  
D. Random UUIDs

### 35. Which statement about `Optional<T>` injection is best?

A. It should hide every missing critical dependency  
B. It can model intentional absence, but a no-op implementation may be clearer  
C. It forces prototype scope  
D. It is unavailable in Java 21

## Section D — Providers, scopes, and lifecycle

### 36. `ObjectProvider<T>` is useful when a consumer needs:

A. Compile-time annotation processing  
B. On-demand or repeated bean access  
C. A global static variable  
D. XML validation only

### 37. What is the default Spring bean scope?

A. Prototype  
B. Request  
C. Singleton  
D. Thread

### 38. Spring singleton scope means:

A. One object per class per JVM  
B. One shared instance per bean definition per container  
C. One object per thread  
D. A private constructor is required

### 39. Does singleton scope guarantee thread safety?

A. Yes, always  
B. Only for classes annotated `@Service`  
C. No; thread safety depends on state and implementation  
D. Only when Maven uses Java 21

### 40. Prototype scope normally creates:

A. One instance at JVM startup  
B. A new instance for each container retrieval  
C. One instance per classloader forever  
D. No instances

### 41. Who normally owns destruction of a prototype instance?

A. Spring automatically, at context shutdown  
B. The client that receives it  
C. Maven  
D. The garbage collector invokes `@PreDestroy`

### 42. A prototype injected directly into a singleton constructor is normally resolved:

A. Once, when the singleton is created  
B. On every singleton method call  
C. Only at context shutdown  
D. Never

### 43. Which lifecycle stage occurs first?

A. `@PostConstruct`  
B. Constructor invocation  
C. After-initialization post-processing  
D. `@PreDestroy`

### 44. Which package supplies `@PostConstruct` for Spring 6 code?

A. `javax.annotation`  
B. `jakarta.annotation`  
C. `java.lang.annotation`  
D. `org.springframework.boot`

### 45. What must normally happen for singleton destruction callbacks to execute in a standalone context?

A. The context must be closed  
B. The bean must be field-injected  
C. The bean must be prototype-scoped  
D. Maven must run `clean`

## Section E — Environment, properties, and resources

### 46. `Environment` represents which two main concerns?

A. Logging and transactions  
B. Profiles and properties  
C. Web requests and sessions  
D. Compilation and packaging

### 47. Which call clearly fails when a property is missing?

A. `getRequiredProperty(...)`  
B. `toString()`  
C. `containsBean(...)`  
D. `publishEvent(...)`

### 48. What does `${training.size:25}` mean?

A. Evaluate a SpEL multiplication  
B. Resolve `training.size`, defaulting to `25`  
C. Activate a profile named `25`  
D. Create 25 beans

### 49. What does `#{2 * 20}` represent?

A. A property placeholder  
B. A SpEL expression  
C. A Maven variable  
D. A bean alias

### 50. Why is a static `@Bean` method often used for `PropertySourcesPlaceholderConfigurer`?

A. It is a factory-level processor that should be registered early  
B. Static methods are required for every bean  
C. It makes properties global to the JVM  
D. It enables Spring Boot

### 51. Which annotation makes a bean definition conditional on an active profile?

A. `@Profile`  
B. `@Order`  
C. `@Scope`  
D. `@ResourceLoader`

### 52. Which is the best use of a property rather than a profile?

A. Selecting a coherent offline implementation set  
B. Choosing a timeout of five seconds  
C. Defining a container hierarchy  
D. Marking a class for scanning

### 53. Why should code avoid assuming every `Resource` is a `File`?

A. Files cannot contain text  
B. A classpath resource may be inside a JAR  
C. `Resource` supports only databases  
D. Spring deletes all files

### 54. Which prefix explicitly requests classpath lookup?

A. `bean:`  
B. `classpath:`  
C. `scope:`  
D. `profile:`

### 55. Who should close an `InputStream` opened from a `Resource`?

A. The code that opens/owns the stream  
B. The compiler  
C. The active profile  
D. The bean name generator

## Section F — Events, messages, and SpEL

### 56. Must a modern Spring application event extend `ApplicationEvent`?

A. Yes, always  
B. No; an ordinary object can be published  
C. Only with Java 21  
D. Only in Spring Boot

### 57. By default, application event listeners execute:

A. In the publisher's thread  
B. In a new virtual thread  
C. In a scheduled executor  
D. At JVM shutdown

### 58. Which use is least suitable for an event?

A. Optional analytics reaction  
B. Notification to zero or more independent listeners  
C. Mandatory calculation whose return value the caller needs  
D. Announcing a completed fact

### 59. Which annotation can declare an event-listener method?

A. `@EventListener`  
B. `@BeanFactory`  
C. `@MessageCode`  
D. `@EventThread`

### 60. Which context service resolves locale-specific text?

A. `MessageSource`  
B. `BeanPostProcessor`  
C. `ObjectProvider`  
D. `ConversionService`

### 61. What is a good message-bundle key?

A. `Welcome to the training course, dear learner!`  
B. `training.enrollment.confirmed`  
C. `message1final2`  
D. The current date

### 62. What is SpEL primarily?

A. A runtime expression language  
B. A Maven repository  
C. A Java compiler replacement  
D. A bean scope

### 63. What does safe navigation help prevent?

A. Every business validation error  
B. A null dereference at a navigation step  
C. Bean ambiguity  
D. Maven dependency conflict

### 64. Why can `@Value("#{@policy.limit()}")` be less clear than constructor injection?

A. It hides a bean dependency inside expression text  
B. It creates no value  
C. SpEL cannot call methods  
D. Constructors cannot accept integers

### 65. Which evaluation option is designed for restricted data-binding-style expression needs?

A. `GlobalEvaluationContext`  
B. `SimpleEvaluationContext`  
C. `ServletEvaluationContext`  
D. `UnsafeEvaluationContext`

## Section G — Conversion, validation, and extension points

### 66. What does `Converter<S,T>` represent?

A. A source-to-target type transformation  
B. A bean destruction policy  
C. A component scan filter only  
D. A message bundle

### 67. A `Formatter<T>` differs from a general converter because it:

A. Cannot parse text  
B. Supports locale-aware parse and print operations  
C. Creates bean definitions  
D. Always uses XML

### 68. Converting `"-5"` to integer `-5` succeeds. Why may validation still reject it?

A. Conversion and business acceptability are different concerns  
B. Java integers cannot be negative  
C. Spring cannot validate integers  
D. The bean must be prototype

### 69. What is the purpose of `Validator.supports(Class<?>)`?

A. State which target types the validator can validate  
B. Start the application context  
C. Sort errors alphabetically  
D. Activate profiles

### 70. Why should data binding use allowed fields?

A. To prevent changes to properties the caller must not control  
B. To make all fields public  
C. To disable validation  
D. To force field injection

### 71. `BeanFactoryPostProcessor` primarily works with:

A. Bean definition metadata before normal beans are created  
B. HTTP requests  
C. Finished user interface pages  
D. Prototype destruction

### 72. `BeanPostProcessor` primarily works with:

A. Maven POM files  
B. Bean instances around initialization  
C. Operating-system processes  
D. Message bundles only

### 73. Why should a factory post-processor avoid creating ordinary beans early?

A. They may miss later post-processing and normal lifecycle setup  
B. Java forbids constructors at startup  
C. It converts every bean to prototype  
D. It disables Maven

### 74. Requesting `&codeGenerator` by name returns:

A. The product of the `FactoryBean`  
B. The `FactoryBean` itself  
C. Every bean in the context  
D. A new application context

### 75. Which is usually preferable to `ApplicationContextAware` in an application service?

A. Inject the specific required collaborator  
B. Use a static context holder  
C. Perform string-based lookup  
D. Make every method static

## Section H — Practices and troubleshooting

### 76. Which exception normally indicates multiple unresolved candidates?

A. `NoUniqueBeanDefinitionException`  
B. `IOException`  
C. `NumberFormatException`  
D. `ScopeNotActiveException`

### 77. Which exception often points to a circular creation path?

A. `BeanCurrentlyInCreationException`  
B. `MessageSourceException`  
C. `CompilerException`  
D. `AliasException`

### 78. When diagnosing a nested `BeanCreationException`, what should be inspected?

A. Only the first line  
B. The deepest relevant cause and failing bean context  
C. Only Maven's version output  
D. Only the class name length

### 79. Which object is least likely to need Spring bean management?

A. A stateless shared service  
B. A configured `Clock`  
C. A short-lived immutable command created per method call  
D. A lifecycle-owned infrastructure adapter

### 80. Which statement best summarizes good Spring Core design?

A. Business classes should call the context whenever they need an object  
B. Every class should be component-scanned  
C. Container configuration should make a sound Java object graph clearer  
D. Lazy initialization should hide startup errors

[Open answer key and rationales →](mcq-answer-key.md)
