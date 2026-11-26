---
layout: default
title: Suggested Session Plan
---

# Suggested 10-session plan

This plan assumes Java freshers with no Spring experience. Each session can be delivered in 90–120 minutes plus independent lab time.

| Session | Concepts | Demonstration/diagram | Practice | Exit evidence |
|---:|---|---|---|---|
| 1 | Spring landscape, object graphs, IoC | Container overview | Lab 1 | Explain manual DI |
| 2 | DI styles, `BeanFactory`, `ApplicationContext` | IoC flow, container hierarchy | Lab 2 | Correct common misconceptions |
| 3 | Bean definitions, names, aliases, Java config | Configuration styles | Lab 3 | Write explicit configuration |
| 4 | Stereotypes, scanning, constructors | Scan boundaries on package map | Lab 4 | Diagnose missing component |
| 5 | Candidate selection, collections, optional dependencies | Resolution decision tree | Labs 5–6 | Resolve ambiguity semantically |
| 6 | Singleton, prototype, thread safety | Scope diagram | Lab 7 | Choose ownership/scope |
| 7 | Bean lifecycle and callbacks | Lifecycle diagram | Lab 8 | Trace callback order |
| 8 | Environment, properties, profiles, Resource | Resource abstraction | Lab 9 | Separate value from variant |
| 9 | Events, messages, SpEL | Event and SpEL diagrams | Labs 10–11 | Choose direct call vs event |
| 10 | Conversion, validation, extension points, diagnosis | Exception walk-through | Lab 12 + MCQ | Troubleshoot object graph |

## Session rhythm

1. **Recall (10 min):** three learner explanations from the previous session.
2. **Concept (25 min):** vocabulary and mental model before annotations.
3. **Trace (20 min):** read one code fragment line by line.
4. **Visualize (15 min):** learner redraws the relevant diagram.
5. **Predict (15 min):** ask what the container will do before revealing the answer.
6. **Practice (30+ min):** lab task with checkpoints.
7. **Exit ticket (5 min):** one concept, one misconception, one question.

## Assessment suggestion

- Diagnostic: MCQs 1–20 before Session 1.
- Formative: ten selected MCQs after each topic group.
- Practical: Labs 3, 5, 8, and 12 scored with the rubric.
- Viva: five randomly selected interview questions.
- Final: forty MCQs plus a context-troubleshooting case.

## Trainer preparation

- Review Java constructors, interfaces, records, collections, annotations, and exceptions.
- Keep a visible “inside container / outside container” boundary during explanations.
- Prepare one intentionally broken fragment per session.
- Do not introduce Boot vocabulary as a shortcut.
- Require the learner to explain why an annotation works, not merely where it is placed.
