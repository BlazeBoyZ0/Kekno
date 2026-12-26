# Kekno Development Roadmap and History

## Final status

**Kekno is finished. Version 1.0.0 is the final archival/documentation version. No future updates are planned.**

The original language-development work reached version **0.6.3**. The 1.0.0 marker records the decision to conclude the project and preserve its source, examples, and history. It does not mean every item from the earlier proposed roadmap was implemented.

## Completed language-development versions

| Version | Focus | Status |
|---|---|---|
| 0.6.0 | Struct and data-model foundation | Completed |
| 0.6.1 | Correctness and hardening of the foundation | Completed |
| 0.6.2 | Major language expansion: iteration, error handling, functions, closures, and callable values | Completed |
| 0.6.3 | Hardening and stabilization: runtime correctness, source locations, ranges, and regression coverage | Completed |

### 0.6.0 — Data foundation

Established the struct-oriented data foundation, including user-defined data types and their integration with the runtime.

### 0.6.1 — Correctness pass

Focused on making the initial data-model implementation more reliable before expanding the language.

### 0.6.2 — Language expansion

Expanded iteration and runtime expressiveness. Work included collection iteration, language-level error handling, functions and closures, captured variables, callbacks, and consistent callable behavior. Range iteration was also established as a dedicated language feature.

### 0.6.3 — Stabilization

Focused on correctness rather than adding a new layer of language features. Work included runtime source-location tracking, accurate traceback locations, distinct range representation, boundary safety, and regression tests for edge cases.

## Original proposed roadmap after 0.6.3

The following versions were discussed as future work, but were **not completed or released**:

| Version | Original intention | Final disposition |
|---|---|---|
| 0.6.4 | Major runtime/data-model and language-expressiveness expansion | Not pursued |
| 0.6.5 | Hardening and stabilization | Not pursued |
| 0.6.6 | Runtime architecture and memory-management work | Not pursued |
| 0.6.7 | Hardening and stabilization | Not pursued |
| 0.6.8 | Core language integration | Not pursued |
| 0.6.9 | Final audit and freeze before the next language stage | Not pursued as a development version; project concluded after 0.6.3 |

Ideas discussed for 0.6.4 included destructuring, consistent spread/unpacking, null-coalescing and null-safe access, more consistent chained access, and a simpler conditional-selection construct. These discussions were design exploration only; they must not be read as claims that those features exist in the final 0.6.3 implementation.

## Later ideas that remained exploratory

A possible 0.7.x stage was discussed for a more mature object-oriented/type-system direction, potentially including classes and related design questions. This was never committed as a concrete implementation plan and was not started.

Other ideas—such as full reflection, a broad generic type system, and a larger standard library—were deliberately left outside the completed 0.6.x work.

## Why development ended

Kekno began as a hobby project driven by curiosity. Its primary goal was to learn how programming languages are built: lexing, parsing, compilation, bytecode, virtual-machine execution, runtime values, language-feature design, and software architecture.

That goal was fulfilled. The project does not need to become a production competitor to established languages to have been successful. Its value is the experience gained by designing and implementing it.

## Maintenance policy

- No new language features.
- No planned bug-fix or maintenance releases.
- No new roadmap beyond this document.
- The repository is preserved as a completed learning project.

**Kekno — Development Concluded.**
