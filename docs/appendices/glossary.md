---
layout: default
title: Glossary
---

# Glossary

| Term | Meaning in this course |
|---|---|
| Alias | An additional name for the same bean definition |
| Application context | Rich Spring container contract extending `BeanFactory` |
| Application event | Object published through the context to matching listeners |
| `@Autowired` | Spring annotation requesting dependency resolution at a constructor, method, field, or parameter |
| Aware interface | Callback contract through which a bean receives container infrastructure |
| Bean | Object managed by the Spring IoC container |
| Bean definition | Metadata recipe describing creation and management of a bean |
| Bean factory | Foundational registry and IoC container contract |
| Bean name | Identifier of a bean definition in a factory |
| Bean post-processor | Extension that processes bean instances around initialization |
| Binding | Applying external property values to an object |
| BOM | Maven Bill of Materials aligning dependency versions |
| Candidate | Bean eligible to satisfy an injection point |
| Classpath | Locations from which the JVM loads classes and packaged resources |
| Component | Class marked as a candidate for component scanning |
| Component scan | Discovery process that registers definitions for candidate classes |
| Composition root | Boundary where an object graph is created and connected |
| Configuration metadata | Instructions describing beans and their relationships |
| Constructor injection | Supplying dependencies as constructor arguments |
| Container | Infrastructure that creates, connects, configures, and manages beans |
| Conversion | Transforming a value from one type to another |
| Converter | Spring strategy implementing a typed source-to-target transformation |
| Circular dependency | A dependency path that returns to an object already being constructed |
| Dependency | Object or value another object needs to perform its role |
| Dependency Injection | Supplying dependencies from outside the consumer |
| Destruction callback | Method invoked when the container shuts down an eligible bean |
| Eager initialization | Creating a bean during context startup |
| Environment | Spring abstraction for profiles and property sources |
| Evaluation context | SpEL runtime context defining roots, variables, access, conversion, and capabilities |
| Event listener | Bean method/object that reacts to a published event |
| Factory bean | Spring bean whose product is exposed by normal name lookup |
| Factory method | Method used by a bean definition to create an instance |
| Factory post-processor | Extension that processes bean definition/factory metadata before normal creation |
| Field injection | Injecting directly into a field, usually discouraged for application classes |
| Formatter | Locale-aware parse/print strategy |
| Full configuration | Proxied `@Configuration` semantics supporting intercepted bean-method calls |
| Generic type resolution | Use of parameterized type metadata when identifying candidates |
| Initialization callback | Method invoked after dependencies are supplied and before normal bean use |
| Injection point | Constructor, parameter, method, or field at which a dependency is requested |
| Internationalization (i18n) | Resolving user-facing text for locale/language |
| IoC | Inversion of Control; framework/container owns selected control flow |
| Java configuration | Bean metadata declared with Java classes and `@Bean` methods |
| Lazy initialization | Delaying bean creation until first need |
| Lite configuration | `@Bean` methods without full cross-method proxy semantics |
| Managed object | Object under container ownership |
| Marker class | Type used to identify a package in refactor-safe scanning configuration |
| Message code | Stable key resolved by a `MessageSource` |
| Message source | Strategy for locale-sensitive message resolution |
| Metadata | Data describing configuration rather than a runtime business object |
| No-op implementation | Strategy implementing valid “do nothing” behavior |
| Object graph | Runtime objects and the references connecting them |
| Object provider | Spring API for lazy, optional, repeated, or iterable bean access |
| Post-processor | Container extension acting on definitions or bean instances |
| Primary bean | Preferred candidate when multiple beans match by type |
| Profile | Named condition controlling registration of definitions |
| Property placeholder | `${...}` expression resolving a configured value |
| Property source | Named source of key/value configuration entries |
| Prototype scope | New bean instance for each container retrieval |
| Qualifier | Metadata narrowing candidates for an injection point |
| Resource | Uniform Spring abstraction over content locations |
| Resource loader | Strategy resolving a location string to a `Resource` |
| Scope | Policy controlling bean instance lifecycle and visibility |
| Scoped proxy | Proxy resolving the current target of another scope |
| Service Locator | Pattern in which consumers actively look up hidden dependencies |
| Setter injection | Supplying a dependency through a setter method |
| Singleton scope | One shared instance per bean definition per container |
| SpEL | Spring Expression Language |
| Stereotype | Annotation marking a class's Spring component role |
| Type conversion | Conversion between source and target Java types |
| Unmanaged object | Object not created/processed under the container's definition lifecycle |
| Validation | Determining whether a value/object satisfies rules |
| Validator | Strategy that reports validation errors for supported target types |
