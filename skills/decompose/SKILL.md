---
name: decompose
description: Apply when decomposing complex features or projects into independent tasks, vertical slices, or implementation units.
---

# Decompose

## Decision Readiness

- Resolve foundational architecture, ownership, lifecycle, and authority decisions before decomposing dependent implementation.
- Keep unresolved foundational choices as one bounded discovery task; do not pre-build their implementation tree.
- Do not promote proposed solutions or unconfirmed assumptions into requirements.

## Work Units

- Organize each unit around an independently verifiable capability.
- Keep configuration, domain logic, presentation, failure handling, and verification together.
- Do not split work by file, layer, test, or commit.
- Split only when outcomes or blocking dependencies are genuinely independent.
- Preserve requirements and dependencies when consolidating units.

## Scope Control

- Define the supported outcome, dependencies, and explicit non-goals where needed to remove execution and acceptance ambiguity.
- Integrating an existing subsystem does not include building it; reference-implementation features do not imply mandatory compatibility.
