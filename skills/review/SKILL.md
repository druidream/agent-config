---
name: review
description: Apply when reviewing code, diffs, commits, or pull requests.
---

# Review

Review only; do not modify code unless asked. Read relevant domain or platform skills (such as `architecture` or `unity-development`) and repository rules when applicable.

Check:

- Correctness, invariants, and state consistency.
- Architectural boundaries and ownership.
- Scope violations and unnecessary abstractions.
- Silent fallbacks, temporary workarounds, and masked root causes.
- One verb, one job: single-responsibility APIs with explicit absence handling; flag dual-outcome helpers when they pack lookup with invented defaults, side effects, or masked invariant violations (not merely for their method name).
- Code made obsolete by the change.

## Findings

Report in this order; skip empty categories.

- **Blocker:** correctness, architecture, or applicable rule violation.
- **Question:** unresolved intent or assumption.
- **Retire:** obsolete code; identify its replacement.
- **Later:** worthwhile but non-blocking improvement.
- **Nit:** optional style issue.

Cite file and symbol or line. One finding per bullet.

When asked to apply a review, fix Blockers and explicitly requested Retire findings. Leave Later and Nit unless requested.

Do not propose speculative abstractions or unrelated rewrites.
