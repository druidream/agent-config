# Issue template

Use this as the default for an ordinary feature. Replace prompts with concrete requirements; remove irrelevant optional sections instead of leaving placeholders. The quality measure is whether execution and acceptance are unambiguous, not length.

## Title field

`[Module] Verb + Object + Outcome`

Use the project's module vocabulary when defined. The title is a separate Linear field, not a heading in the description. Do not import commit-message length limits or language rules merely because a project shares module names with its commit convention.

## Description body

```markdown
## Context

Describe the current problem, relevant background, and why the work matters.

## Goal

State the capability or behavior the finished work should provide.

## Scope

- Define the supported behavior and relevant system boundaries.

## Out of Scope

- State adjacent capabilities that this issue does not deliver.

## Acceptance Criteria

- [ ] Given a concrete starting condition, when the user or system acts, then an observable outcome occurs.
- [ ] Define the relevant boundary or failure behavior.
- [ ] Identify existing behavior that must continue working, when regression risk exists.

## Verification

- **Automated:** Name the applicable checks or actual commands and what they verify.
- **Manual:** Give concrete actions and expected results for acceptance review.
- **Evidence:** Specify the results, screenshots, recordings, or delivery references needed, as applicable.

## References

- Link relevant designs, related issues, accepted decisions, or technical documents.
```

The checklist prompts illustrate kinds of criteria, not three mandatory criteria or generic AC to copy verbatim. Keep each criterion testable and specific. Do not substitute implementation tasks for observable outcomes. Leave every acceptance checkbox unchecked.

Verification at creation time is a plan, not a claim of passing results. Include the relevant automated/manual methods; do not invent commands, evidence, or mandatory screenshots when they add no value.

## Small fixes

Keep the separate title field. A short description can use just Context, Acceptance Criteria, and Verification, with verification in one line if sufficient. Add other sections only when they resolve a real ambiguity.

## Foundational or large work

Use the same body and add explicit Dependencies, Risks, or Decision References only when needed. Reference accepted design decisions rather than reproducing design documents. If decisions are unresolved, define the bounded discovery outcome instead of presenting implementation assumptions as agreed requirements.
