---
layout: default
title: Spring Core Quick Reference
---

# Spring Core quick reference

## Core annotations

| Annotation | Purpose | Beginner guidance |
|---|---|---|
| `@Configuration` | Java source of bean definitions | Keep classes cohesive; wiring only |
| `@Bean` | Declare object returned by a factory method as a bean | Receive dependencies as method parameters |
| `@Import` | Compose configurations | Prefer explicit module composition |
| `@ComponentScan` | Register stereotype candidates from package roots | Use narrow marker-class roots |
| `@Component` | General component candidate | Use only for container-owned classes |
| `@Service` | Service-role component | Communicates application-service intent |
| `@Autowired` | Request dependency resolution | Omit on a single constructor |
| `@Qualifier` | Narrow candidate selection | Prefer semantic custom qualifiers |
| `@Primary` | Preferred candidate among matches | Use for a genuine normal default |
| `@Lazy` | Defer creation or target resolution | Do not use to hide broken graphs |
| `@Scope` | Select instance scope | Default singleton usually fits stateless services |
| `@Profile` | Conditional definition registration | Use for coherent configuration variants |
| `@Value` | Inject placeholder or expression result | Keep simple and validate final values |
| `@PropertySource` | Add a properties resource | Understand precedence and placeholder processing |
| `@PostConstruct` | Initialization callback | Import from `jakarta.annotation` |
| `@PreDestroy` | Destruction callback | Context must close; prototype excluded from automatic cleanup |
| `@EventListener` | Handle application events | Synchronous by default |
| `@Order` | Define order among multiple components/listeners | Lower value means higher precedence |

## Selection flow for one required dependency

1. Find beans assignable to the required type.
2. Apply generic type and autowire-candidate constraints.
3. Apply qualifiers at the injection point.
4. If one candidate remains, inject it.
5. If several remain, use primary/priority/name fallback rules where applicable.
6. If still zero or several, report a resolution error.

## Scope summary

| Scope | Instance policy | Destruction ownership |
|---|---|---|
| Singleton | One per definition per container | Container on shutdown |
| Prototype | New per retrieval | Receiver/client |
| Web scopes | Per request/session/application/websocket | Web-aware context |

## Lifecycle summary

1. Construct.
2. Inject.
3. Aware callbacks.
4. Before-init post-processing.
5. `@PostConstruct` → `afterPropertiesSet()` → custom init.
6. After-init post-processing.
7. Use.
8. `@PreDestroy` → `destroy()` → custom destroy.

## Common decision table

| Question | Preferred starting point |
|---|---|
| Required collaborator? | Constructor parameter |
| Optional behavior? | No-op strategy or explicit optionality |
| Several implementations? | Semantic qualifier / primary / collection |
| Fresh instance each operation? | Ordinary factory or provider-backed prototype |
| Third-party/JDK type? | `@Bean` method |
| Application-owned component? | Stereotype + controlled scan or explicit `@Bean` |
| Value varies by environment? | Property |
| Whole implementation set varies? | Profile where coherent |
| Caller needs result? | Direct method call |
| Zero or more reactions to a fact? | Application event |
| Human-facing locale text? | `MessageSource` |
| Complex condition? | Plain Java, not large SpEL |

## Error-to-first-check map

| Error | First checks |
|---|---|
| `NoSuchBeanDefinitionException` | Registration, scan root, profile, qualifier, type |
| `NoUniqueBeanDefinitionException` | Candidate list, primary, qualifiers, collection intent |
| `BeanCreationException` | Deepest cause, constructor, conversion, init callback, resource |
| `BeanCurrentlyInCreationException` | Dependency cycle or re-entrant creation |
| `ScopeNotActiveException` | Correct context and active scope |
| `BeanDefinitionOverrideException` | Duplicate bean names/registrations |

## Technology baseline fragment

```xml
<properties>
    <maven.compiler.release>21</maven.compiler.release>
    <spring.framework.version>6.2.19</spring.framework.version>
</properties>
```

See the [Maven dependency reference](maven-reference.md) for coordinates and explanation.
