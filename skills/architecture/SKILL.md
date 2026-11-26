---
name: architecture
description: Apply when designing or changing architecture, ownership, authority, lifecycle, or subsystem boundaries.
---

# Architecture

- Read relevant project architecture and accepted decisions before proposing changes.
- Separate requirements, proposed solutions, and assumptions.
- Resolve foundational decisions before dependent implementation or task decomposition.

## Boundaries

- Define ownership, authority, responsibilities, dependencies, and contracts.
- Producers own domain rules, interpretation, transformation, and validation.
- Consumers use producer outputs without duplicating their responsibilities.
- Producers must not depend on consumer-specific concerns.
- Orchestration coordinates responsibilities without absorbing them.
- Do not introduce abstractions without a real boundary or requirement.

## Validation

- Identify changed invariants and downstream impact.
- Test decisions against relevant counterexamples.
- Keep unresolved decisions separate from implementation.
- Record accepted foundational decisions; local reversible changes need no ADR.