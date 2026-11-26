---
layout: default
title: 13. Type Conversion, Formatting, and Validation
---

# 13. Type conversion, formatting, and validation

## Goals

- Distinguish conversion, formatting, binding, and validation.
- Define converters and validators conceptually.
- Explain why conversion success does not imply business validity.

## 13.1 Four different responsibilities

| Responsibility | Question |
|---|---|
| Conversion | Can a value of type S become type T? |
| Formatting | How is a value represented for a locale or human-facing text? |
| Binding | How are external property values applied to an object? |
| Validation | Is the resulting value or object acceptable? |

These steps may occur together in a framework feature, but they are not interchangeable.

## 13.2 `ConversionService`

```java
ConversionService conversionService = DefaultConversionService.getSharedInstance();
Duration duration = conversionService.convert("PT15M", Duration.class);
```

The shared default service includes common converters. Application-specific conversion can be registered in a dedicated service.

## 13.3 Custom `Converter`

```java
public record CourseCode(String value) {
    public CourseCode {
        if (value == null || !value.matches("[A-Z]{3}-\\d{3}")) {
            throw new IllegalArgumentException("Invalid course code");
        }
    }
}
```

```java
public final class StringToCourseCode
        implements Converter<String, CourseCode> {

    @Override
    public CourseCode convert(String source) {
        return new CourseCode(source.trim().toUpperCase(Locale.ROOT));
    }
}
```

A converter should be deterministic and focused. The target value object may still enforce its invariant.

## 13.4 Converter families

Spring supports:

- `Converter<S,T>` — one source/target pair;
- `ConverterFactory<S,R>` — a family of targets;
- `GenericConverter` — several convertible pairs with access to type descriptors;
- `ConditionalGenericConverter` — conversion only when metadata conditions match.

Start with `Converter`; move to generic contracts only when required.

## 13.5 Formatting

A formatter has parse and print responsibilities and receives a `Locale`:

```java
public final class CourseCodeFormatter implements Formatter<CourseCode> {

    @Override
    public CourseCode parse(String text, Locale locale) {
        return new CourseCode(text.trim().toUpperCase(locale));
    }

    @Override
    public String print(CourseCode code, Locale locale) {
        return code.value();
    }
}
```

Use formatting for human-facing textual representation, especially when locale matters. Use conversion for general typed transformations.

## 13.6 Property editors

JavaBeans `PropertyEditor` is an older stateful conversion mechanism. Spring still supports it for compatibility. Modern code should generally prefer the thread-safe, strongly typed conversion service and formatter APIs.

## 13.7 Data binding

`DataBinder` can bind property values to an object and then validate it:

```java
CourseForm target = new CourseForm();
DataBinder binder = new DataBinder(target);
binder.setAllowedFields("title", "capacity");

MutablePropertyValues values = new MutablePropertyValues();
values.add("title", "Spring Core");
values.add("capacity", "30");

binder.bind(values);
BindingResult result = binder.getBindingResult();
```

This illustrates the core API. Web form binding belongs in a later Spring MVC course.

### Binding security

Never bind arbitrary external property names to sensitive objects. Use allowlists (`setAllowedFields`) or purpose-specific input models. Binding can otherwise modify properties the caller was never meant to control.

## 13.8 Spring `Validator`

```java
public final class CourseValidator implements Validator {

    @Override
    public boolean supports(Class<?> type) {
        return CourseDraft.class.isAssignableFrom(type);
    }

    @Override
    public void validate(Object target, Errors errors) {
        CourseDraft course = (CourseDraft) target;

        ValidationUtils.rejectIfEmptyOrWhitespace(
                errors, "title", "course.title.required");

        if (course.capacity() < 1) {
            errors.rejectValue(
                    "capacity", "course.capacity.positive");
        }
    }
}
```

Validation reports errors through stable codes that a message source can translate.

## 13.9 Bean Validation integration

Spring can integrate Jakarta Bean Validation when an implementation is present:

```java
public record CourseDraft(
        @NotBlank String title,
        @Positive int capacity) { }
```

The annotations come from `jakarta.validation`. The validation API and implementation are separate dependencies; `spring-context` alone does not supply a complete provider.

Spring's `LocalValidatorFactoryBean` adapts Bean Validation to Spring's `Validator` contract.

## 13.10 Conversion is not validation

Converting `"-10"` to integer `-10` can succeed. A capacity rule may still reject it. Parsing answers “is this representation convertible?”; validation answers “is this value acceptable here?”

## 13.11 Error design

Good validation errors contain:

- a stable code;
- the rejected field or object;
- optional arguments such as minimum/maximum;
- a default message only as a fallback;
- no sensitive value leakage.

## Check your understanding

1. How does a formatter differ from a converter?
2. Why should target value objects still enforce invariants?
3. What is the purpose of `supports()` in a Spring validator?
4. Why must binding use an allowlist?
5. Give a value that converts successfully but fails validation.

## Summary

Conversion changes types, formatting handles locale-aware text, binding applies external values, and validation judges acceptability. Keep these responsibilities clear and restrict bindable fields.

[← Previous](12-spel.md) | [Next: Extension points →](14-extension-points.md)
