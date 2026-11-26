# Spring Core Basics — Reference Material

A documentation-only learning repository for Java freshers with no prior Spring experience.

**Technology baseline:** Java 21, Maven 3.9.x, Spring Framework 6.2.19

This repository teaches the Spring Framework Core Container through detailed explanations, focused code snippets, diagrams, labs with solutions, MCQs, FAQs, and interview questions. It is intentionally **not an application** and contains no runnable sample project.

## Scope

Included:

- Spring Core, Beans, Context, Expression, and JCL modules
- Inversion of Control (IoC) and Dependency Injection (DI)
- Bean metadata, Java configuration, annotations, and component scanning
- Constructor, setter, collection, optional, and qualified injection
- Bean scopes, lifecycle, profiles, properties, resources, events, i18n, SpEL
- Type conversion, formatting, validation, and selected container extension points

Excluded:

- Spring Boot, MVC/WebFlux, Data, Security, Batch, Integration, Cloud
- Persistence, REST APIs, microservices, transactions, and Spring AOP
- Any deployable or runnable application

## Start here

1. Open the [course home](docs/index.md).
2. Follow the [learning path](docs/learning-path.md).
3. Read the modules in sequence.
4. Complete the [lab manual](docs/labs/README.md) before checking solutions.
5. Use the [MCQs](docs/assessments/mcqs.md) and [interview questions](docs/interview/interview-questions.md) for revision.

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the default branch and the `/docs` folder.
5. Save and wait for the Pages URL to appear.

The site uses GitHub Pages' built-in `minima` theme. No Node.js build, Maven site build, or application server is required.

## Repository map

```text
spring-core-basics-reference/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── docs/
    ├── index.md
    ├── learning-path.md
    ├── setup.md
    ├── module-boundaries.md
    ├── modules/          # Concept chapters
    ├── labs/             # Exercises and separate solutions
    ├── assessments/      # MCQs, keys, and checklists
    ├── interview/        # FAQs and interview preparation
    ├── instructor/       # Suggested delivery plan
    ├── appendices/       # Maven, conventions, glossary, references
    └── assets/diagrams/  # SVG diagrams used by the pages
```

## How to use the snippets

The snippets isolate one concept at a time. They may omit package declarations, imports, unrelated methods, and bootstrapping code. They are intended for explanation, review, whiteboard practice, and lab design—not copy/paste execution as a complete project.

## Version note

Spring Framework 6.2.19 was released in June 2026. The Spring team described it as likely the last open-source 6.2.x release. This repository stays on 6.2.19 because that is its declared training baseline; a future course revision may choose Spring Framework 7.

## License

Released under the [MIT License](LICENSE). Source excerpts and API names remain subject to their respective project licenses.
