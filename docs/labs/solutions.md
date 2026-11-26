---
layout: default
title: Lab Solutions
---

# Suggested lab solutions

These are model answers, not the only correct designs. Evaluate the learner's reasoning as well as annotation syntax. Imports, packages, method bodies, and bootstrapping are intentionally omitted where they do not teach the target concept.

## Solution 1 — Manual dependency injection

```java
public interface CourseCatalog {
    Course findByCode(String code);
}

public interface SeatPolicy {
    EnrollmentDecision decide(Course course);
}

public final class EnrollmentService {
    private final CourseCatalog catalog;
    private final SeatPolicy policy;

    public EnrollmentService(CourseCatalog catalog, SeatPolicy policy) {
        this.catalog = Objects.requireNonNull(catalog);
        this.policy = Objects.requireNonNull(policy);
    }
}
```

Two composition fragments:

```java
CourseCatalog catalog = new InMemoryCourseCatalog();
EnrollmentService standard =
        new EnrollmentService(catalog, new StandardSeatPolicy());
```

```java
CourseCatalog catalog = new InMemoryCourseCatalog();
EnrollmentService waitListed =
        new EnrollmentService(catalog, new WaitListSeatPolicy());
```

The code that creates and connects the objects is the composition root. This is manual DI: dependencies come from outside the service. Spring is not required for the pattern. DI improves visible relationships, substitution, and isolated testing; it does not decide whether `SeatPolicy` contains correct business rules.

## Solution 2 — Container mental model

Corrected statement:

> A configured Spring container registers bean definitions from selected metadata sources. It creates bean instances according to their definitions and scopes, injects dependencies, and manages eligible lifecycle callbacks. Only registered, container-owned objects are Spring beans; the container is not a JVM-global store.

Comparison:

| Concern | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| Bean definitions and lookup | Yes | Yes |
| Dependency injection | Yes | Yes |
| Events | No general application event service | Yes |
| Message source/i18n | No | Yes |
| Resource loading convenience | Basic integrations vary | Yes |
| Environment/profiles | Not the application-facing contract | Yes |
| Typical learner choice | Background concept | Recommended |

`new CourseCatalog()` creates an object outside the container. The container cannot retroactively apply definition metadata or callbacks to it. Eager singleton creation finds missing dependencies and initialization errors early, but increases startup work and constructs beans that may never be used.

## Solution 3 — Java configuration

```java
@Configuration(proxyBeanMethods = false)
class CourseConfiguration {
    @Bean
    CourseCatalog courseCatalog() {
        return new InMemoryCourseCatalog();
    }

    @Bean
    CourseCodePolicy courseCodePolicy() {
        return new StandardCourseCodePolicy();
    }

    @Bean
    CourseService courseService(
            CourseCatalog courseCatalog,
            CourseCodePolicy courseCodePolicy) {
        return new CourseService(courseCatalog, courseCodePolicy);
    }
}
```

```java
@Configuration(proxyBeanMethods = false)
class CertificateConfiguration {
    @Bean("certificateClock")
    Clock certificateClock() {
        return Clock.systemUTC();
    }

    @Bean
    CertificateService certificateService(
            CourseService courseService,
            @Qualifier("certificateClock") Clock clock) {
        return new CertificateService(courseService, clock);
    }
}
```

```java
@Configuration(proxyBeanMethods = false)
@Import({CourseConfiguration.class, CertificateConfiguration.class})
class TrainingRootConfiguration { }
```

Default names are `courseCatalog`, `courseCodePolicy`, `courseService`, and `certificateService`; the explicit clock name is `certificateClock`. Lite mode is safe because no bean method calls another directly; dependencies arrive as parameters.

Extension:

```java
@Bean("reportingClock")
Clock reportingClock() {
    return Clock.system(ZoneId.of("Asia/Kolkata"));
}
```

Every `Clock` injection now requires a qualifier unless one is primary or the consuming configuration exposes a narrower wrapper type.

## Solution 4 — Component scanning

```java
package training.catalog;
public interface CatalogModule { }
```

```java
package training.enrollment;
public interface EnrollmentModule { }
```

```java
package training.shared;
public interface SharedModule { }
```

```java
@Configuration
@ComponentScan(basePackageClasses = {
        CatalogModule.class,
        EnrollmentModule.class,
        SharedModule.class
})
class TrainingConfiguration { }
```

```java
@Component
final class InMemoryCourseCatalog implements CourseCatalog { }

@Service
final class EnrollmentService {
    private final CourseCatalog catalog;

    EnrollmentService(CourseCatalog catalog) {
        this.catalog = catalog;
    }
}
```

Custom stereotype:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Service
public @interface TrainingUseCase { }
```

An exclusion filter can target a runtime `@Experimental` annotation. Before changing `EnrollmentService`, check whether its package is scanned, the configuration is registered, an active profile excludes it, or a filter rejects it. Default names are normally `inMemoryCourseCatalog` and `enrollmentService`.

## Solution 5 — Candidate selection

```java
interface CertificateFormat {
    String format(Certificate certificate);
}

@Target({ElementType.TYPE, ElementType.METHOD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
@interface Compact { }
```

```java
@Component
@Primary
@Order(10)
final class PdfCertificateFormat implements CertificateFormat { }

@Component
@Order(20)
final class PlainTextCertificateFormat implements CertificateFormat { }

@Component
@Compact
@Order(30)
final class CompactTextCertificateFormat implements CertificateFormat { }
```

```java
final class SmsCertificateService {
    SmsCertificateService(@Compact CertificateFormat format) { ... }
}

final class ExportService {
    private final List<CertificateFormat> formats;

    ExportService(List<CertificateFormat> formats) {
        this.formats = List.copyOf(formats);
    }
}
```

Two primaries remain ambiguous for an unqualified single-value injection. `@Order` sorts collections; it is not the normal mechanism for choosing one candidate. Map keys are bean names. Semantic qualifiers explain purpose without coupling consumers to an implementation class or fragile generated name.

## Solution 6 — Optional and repeated dependencies

```java
final class PreviewService {
    PreviewService(Optional<Watermark> watermark) { ... }
}
```

No-op alternative:

```java
@Bean
@Primary
Watermark noWatermark() {
    return document -> document;
}
```

The no-op keeps the service's control flow simple; `Optional` makes absence explicit. Choose based on whether “do nothing” is a valid behavior or absence itself is meaningful.

```java
@Bean
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
DraftDocument draftDocument() {
    return new DraftDocument();
}

@Component
final class DraftService {
    private final ObjectProvider<DraftDocument> drafts;

    DraftService(ObjectProvider<DraftDocument> drafts) {
        this.drafts = drafts;
    }

    DraftDocument beginDraft() {
        return drafts.getObject();
    }
}
```

```java
final class RuleEngine {
    private final List<EnrollmentRule> rules;

    RuleEngine(List<EnrollmentRule> rules) {
        this.rules = List.copyOf(rules);
    }
}
```

A prototype injected directly into a singleton is resolved only while the singleton is created. `ObjectProvider` introduces Spring coupling. An application-owned `DraftFactory` keeps the service independent of Spring; configuration can implement the factory using a provider at the edge.

## Solution 7 — Scope decisions

| Object | Ownership/mutability | Decision | Reason |
|---|---|---|---|
| `CourseCodePolicy` | Immutable/shared | Singleton | One shared policy is safe |
| `StatisticsService` | Shared mutable map | Redesign, then singleton if thread-safe | Scope alone does not synchronize state |
| `ReportBuilder` | Per operation | Ordinary construction or prototype | State should not leak across operations |
| `Clock` | Immutable/shared | Singleton | Safe dependency and easy to replace |
| `EnrollmentCommand` | Per call value | Ordinary Java object | Caller owns short-lived data |

Safe statistics options include using concurrent atomic structures with carefully defined operations or moving state to a dedicated thread-safe store while the service remains stateless.

```java
@Bean Clock reportingClock() { return Clock.systemUTC(); }
@Bean Clock schedulingClock() { return Clock.system(ZoneId.of("Asia/Kolkata")); }
```

Each bean definition has one singleton instance; Spring never promises one instance per class. The receiver owns prototype cleanup.

## Solution 8 — Lifecycle

```java
final class TemplateStore {
    private final Resource source;
    private CloseableCache cache;

    TemplateStore(Resource source) {
        this.source = source;
    }

    @PostConstruct
    void load() {
        cache = loadCache(source);
    }

    @PreDestroy
    void close() throws IOException {
        cache.close();
    }
}
```

External class configuration:

```java
@Bean(initMethod = "load", destroyMethod = "close")
ExternalTemplateStore externalStore(Resource source) {
    return new ExternalTemplateStore(source);
}
```

Order: constructor → injection → aware callbacks → before-init post-processors → `@PostConstruct` → after-init post-processors → use → `@PreDestroy`.

Prototype beans receive initialization but not automatic destruction. Use try-with-resources for a closeable context. Constructor validation is better when all invariant inputs arrive through the constructor; lifecycle validation is for state available only after injection.

If all init mechanisms are present: `@PostConstruct`, then `afterPropertiesSet()`, then custom init method.

## Solution 9 — Properties, profiles, resources

```java
@Bean
CatalogSettings catalogSettings(Environment environment) {
    int capacity = environment.getRequiredProperty(
            "training.catalog.capacity", Integer.class);
    Duration refresh = environment.getProperty(
            "training.catalog.refresh", Duration.class, Duration.ofMinutes(10));
    return new CatalogSettings(capacity, refresh);
}
```

Placeholder alternative:

```java
@Bean
CatalogSettings catalogSettings(
        @Value("${training.catalog.capacity}") int capacity,
        @Value("${training.catalog.refresh:PT10M}") Duration refresh) {
    return new CatalogSettings(capacity, refresh);
}
```

```java
@Bean
static PropertySourcesPlaceholderConfigurer placeholders() {
    return new PropertySourcesPlaceholderConfigurer();
}
```

```java
@Bean @Profile("offline")
CourseCatalog offlineCatalog(CatalogSettings settings) { ... }

@Bean @Profile("online")
CourseCatalog onlineCatalog(CatalogSettings settings) { ... }
```

Activate exactly the intended catalog profile or define a deliberate default expression. Resolve the template with `resourceLoader.getResource("classpath:/templates/course-summary.txt")`. Open the stream inside a try-with-resources block at read time. Capacity is a value, not an environment-family selector.

Rules: never commit secrets; validate values at startup; allowlist externally supplied resource schemes/locations; close streams; set remote timeouts; do not log credentials.

## Solution 10 — Events and messages

```java
public record LearnerRegistered(UUID learnerId, Instant occurredAt) { }
```

```java
final class RegistrationService {
    private final ApplicationEventPublisher events;

    RegistrationService(ApplicationEventPublisher events) {
        this.events = events;
    }

    void register(/* command */) {
        UUID id = /* persist or complete registration */;
        events.publishEvent(new LearnerRegistered(id, Instant.now()));
    }
}
```

```java
@EventListener
void prepareWelcomeMaterial(LearnerRegistered event) { ... }

@EventListener
void recordOptionalAnalytics(LearnerRegistered event) { ... }
```

If audit is mandatory for registration success, make it an explicit dependency and direct call (or a transactionally designed workflow in a later course). A best-effort welcome preparation can remain a reaction. Default listeners run synchronously, and exceptions can reach the publisher.

```properties
# messages.properties
registration.confirmed=Registration confirmed for {0}.
```

```properties
# messages_hi.properties
registration.confirmed={0} के लिए पंजीकरण की पुष्टि हो गई है।
```

```java
@Bean
MessageSource messageSource() {
    var source = new ResourceBundleMessageSource();
    source.setBasename("messages");
    source.setDefaultEncoding("UTF-8");
    return source;
}
```

```java
messageSource.getMessage(
        "registration.confirmed", new Object[]{name}, locale);
```

## Solution 11 — Conversion, validation, and SpEL

```java
public record CourseCode(String value) {
    public CourseCode {
        if (value == null || !value.matches("[A-Z]{3}-\\d{3}")) {
            throw new IllegalArgumentException("Invalid course code");
        }
    }
}

final class StringToCourseCode implements Converter<String, CourseCode> {
    @Override
    public CourseCode convert(String source) {
        return new CourseCode(source.trim().toUpperCase(Locale.ROOT));
    }
}
```

```java
final class CourseDraftValidator implements Validator {
    public boolean supports(Class<?> type) {
        return CourseDraft.class.isAssignableFrom(type);
    }

    public void validate(Object target, Errors errors) {
        CourseDraft draft = (CourseDraft) target;
        ValidationUtils.rejectIfEmptyOrWhitespace(
                errors, "title", "course.title.required");
        if (draft.capacity() < 1 || draft.capacity() > 100) {
            errors.rejectValue(
                    "capacity", "course.capacity.range",
                    new Object[]{1, 100}, "Capacity must be from 1 to 100");
        }
    }
}
```

`"-5"` is syntactically convertible to an integer but violates the business range. A short condition is `@EventListener(condition = "#root.event.priority() == 'HIGH'")`. Complex branching and collection transformation belong in Java.

Expression controls: do not accept untrusted text; use a restricted evaluation context; expose minimal variables/accessors; prevent arbitrary type/constructor/method access; keep the framework patched; log policy decisions without expression secrets.

Allow only `title` and `capacity` for learner binding. `internalApproval` and `ownerId` are authority-bearing fields controlled by trusted application logic.

## Solution 12 — Troubleshooting

- A: ambiguity—two candidates match one injection point.
- B: creation/initialization—the bean exists but required content is missing.
- C: likely circular creation—trace constructor or factory dependencies.

Valid A fixes: mark the normal default `@Primary`, or use a semantic qualifier at the consumer. An invalid fix is deleting one definition merely to silence the error when both variants are required.

For B, inspect the bean definition's Resource location, property source/placeholder, active profile, packaging path, and the lifecycle method that loads content.

Possible C redesign:

```text
CourseService → EnrollmentService → CourseService
```

Move coordination to `CourseEnrollmentCoordinator`, or publish a non-mandatory event in the correct dependency direction.

Issues in `EverythingService` include field injection, broad context dependency, Service Locator lookup, string-based bean name, unchecked object type, shared mutable `currentUser`, unclear thread safety, excessive responsibility, unmanaged `Helper`, hidden dependencies, mixed business and resource loading, and redundant explicit singleton annotation.

Corrected outline:

```java
@Service
final class TrainingOperationService {
    private final TrainingRepository repository;
    private final OperationHelper helper;
    private final ResourceReader resources;

    TrainingOperationService(
            TrainingRepository repository,
            OperationHelper helper,
            ResourceReader resources) {
        this.repository = repository;
        this.helper = helper;
        this.resources = resources;
    }

    void run(UserId currentUser) {
        // Stateless orchestration; collaborators own their responsibilities.
    }
}
```

[← Return to lab manual](README.md)
