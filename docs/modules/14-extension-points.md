---
layout: default
title: 14. Container Extension Points
---

# 14. Container extension points

## Goals

- Distinguish metadata-level and instance-level post-processors.
- Recognize `Aware` callbacks, `FactoryBean`, and programmatic registration.
- Use extension points only for infrastructure concerns.

## 14.1 Why extension points exist

The container cannot hard-code every framework integration. Extension points allow infrastructure code to inspect or change definitions, instances, instantiation decisions, and object creation.

These APIs are powerful because they run across many beans. A mistake can affect the whole context.

## 14.2 `BeanFactoryPostProcessor`

This extension works with bean definitions before normal bean instances are created.

```java
public final class NamingPolicyPostProcessor
        implements BeanFactoryPostProcessor {

    @Override
    public void postProcessBeanFactory(
            ConfigurableListableBeanFactory beanFactory) {
        for (String name : beanFactory.getBeanDefinitionNames()) {
            BeanDefinition definition = beanFactory.getBeanDefinition(name);
            // Inspect or adjust definition metadata carefully.
        }
    }
}
```

Use cases include property placeholder processing and definition metadata adjustments. Do not instantiate ordinary beans inside this phase; doing so can bypass later post-processing.

## 14.3 `BeanDefinitionRegistryPostProcessor`

This specialization can register additional definitions before normal factory post-processing:

```java
public final class StrategyRegistrar
        implements BeanDefinitionRegistryPostProcessor {

    @Override
    public void postProcessBeanDefinitionRegistry(
            BeanDefinitionRegistry registry) {
        var definition = new RootBeanDefinition(DefaultStrategy.class);
        registry.registerBeanDefinition("defaultStrategy", definition);
    }

    @Override
    public void postProcessBeanFactory(
            ConfigurableListableBeanFactory beanFactory) { }
}
```

Prefer normal `@Bean` declarations unless registration truly depends on runtime metadata or scanning logic.

## 14.4 `BeanPostProcessor`

This extension works with bean instances around initialization:

```java
public final class TrainingBeanInspector implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(
            Object bean, String beanName) {
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(
            Object bean, String beanName) {
        return bean;
    }
}
```

The returned object matters. Returning `null` can stop subsequent processing; returning a wrapper can replace the exposed bean.

Common framework features use post-processors to interpret annotations or create proxies. Application business logic should not be hidden here.

## 14.5 Metadata-level versus instance-level

| Extension | Operates on | Timing |
|---|---|---|
| `BeanDefinitionRegistryPostProcessor` | Definition registry | Earliest registration phase |
| `BeanFactoryPostProcessor` | Bean definitions/factory | Before normal beans |
| `BeanPostProcessor` | Bean instances | Around initialization |

This timing explains why a factory post-processor is often declared through a static `@Bean` method.

## 14.6 `Aware` interfaces

A bean can request container infrastructure through callback interfaces:

```java
public final class ResourceCatalog implements ResourceLoaderAware {
    private ResourceLoader resourceLoader;

    @Override
    public void setResourceLoader(ResourceLoader resourceLoader) {
        this.resourceLoader = resourceLoader;
    }
}
```

Examples include:

- `BeanNameAware`;
- `BeanFactoryAware`;
- `ApplicationContextAware`;
- `EnvironmentAware`;
- `ResourceLoaderAware`.

Prefer normal constructor injection of narrower collaborators such as `Environment` or `ResourceLoader`. `ApplicationContextAware` gives broad container access and often encourages service location.

## 14.7 `FactoryBean<T>`

A `FactoryBean` is a bean that creates another object for the container.

```java
public final class CodeGeneratorFactoryBean
        implements FactoryBean<CodeGenerator> {

    @Override
    public CodeGenerator getObject() {
        return new CodeGenerator(/* complex construction */);
    }

    @Override
    public Class<?> getObjectType() {
        return CodeGenerator.class;
    }

    @Override
    public boolean isSingleton() {
        return true;
    }
}
```

Requesting the bean name returns the product. Prefixing the name with `&` retrieves the factory itself:

```text
codeGenerator   → produced CodeGenerator
&codeGenerator  → CodeGeneratorFactoryBean
```

Use `@Bean` for ordinary construction. `FactoryBean` is valuable when creation needs reusable, container-integrated factory behavior.

## 14.8 Java factory object versus `FactoryBean`

An ordinary factory object is a normal design pattern called by application or configuration code. Spring's `FactoryBean` participates in name resolution so the container exposes its product by default. They are not the same contract.

## 14.9 Programmatic registration

`GenericApplicationContext` can register beans with suppliers:

```java
var context = new GenericApplicationContext();
context.registerBean(Clock.class, Clock::systemUTC);
context.registerBean(
        TokenService.class,
        () -> new TokenService(context.getBean(Clock.class)));
context.refresh();
```

This is useful for infrastructure or functional configuration, but the direct lookup in the supplier is less declarative than dependency-aware registration. Use the simplest configuration form that communicates the graph.

## 14.10 Extension point safety checklist

Before adding an extension:

1. Can normal `@Bean` or constructor injection solve the problem?
2. Is the concern infrastructure-wide rather than business-specific?
3. Is ordering relative to other post-processors defined?
4. Does the processor accidentally instantiate beans early?
5. Does it preserve original types and lifecycle expectations?
6. Is behavior documented and covered by context-level tests in a real project?

## Check your understanding

1. Which processor changes definition metadata?
2. Which processor sees bean instances around initialization?
3. Why should ordinary beans not be created from a factory post-processor?
4. How do you retrieve a `FactoryBean` rather than its product by name?
5. Why is `ApplicationContextAware` usually broader than needed?

## Summary

Container extension points support infrastructure frameworks and specialized registration. Factory post-processors act on metadata; bean post-processors act on instances; `FactoryBean` exposes a product. Prefer normal configuration for ordinary application design.

[← Previous](13-conversion-and-validation.md) | [Next: Practices and troubleshooting →](15-practices-and-troubleshooting.md)
