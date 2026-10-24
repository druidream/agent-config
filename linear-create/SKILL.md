---
name: linear-create
description: Draft new Linear issues or batches as local, explicit creation documents for Luna. Use for requirement decomposition and issue authoring, not updates to existing tickets or direct Linear writes.
---

# Linear Create

Produce complete, reviewable issue definitions that Luna can execute without interpreting requirements. This skill drafts locally; it never writes to Linear or dispatches another session.

Read [shared policy](../linear-execute/references/shared-policy.md) and [creation format](references/creation-format.md) before drafting. Install alongside `linear-update` and `linear-execute`; the executor owns the shared policy.

## Define the work

- Use the supplied requirements, current checkout, and accepted decisions as the baseline. Read existing issue data only when needed for context, dependencies, or duplicate checks; reuse current evidence.
- Each issue delivers an independently verifiable capability. Keep its configuration, logic, UI, failure handling, and ordinary tests together. Use checklists for implementation steps; do not create tickets per file, layer, test, or commit.
- Split independently acceptable outcomes or dependencies that would hold unrelated work open. Use broad parents only for grouping. Do not combine unrelated capabilities merely to reduce issue count.
- For unresolved ownership, lifecycle, or authority decisions, draft one bounded discovery issue with counterexamples and an explicit decision outcome. Do not invent the downstream implementation tree. Ordinary work does not need a new ADR.
- Before decomposing foundational changes, read the project's product foundations (such as `docs/product-foundations.md`, when present) and relevant accepted decisions. Cite the decisions that determine scope and dependencies.
- Cross-feature acceptance may be a separate outcome; ordinary tests stay with implementation. Avoid extra nesting for leftover steps and retrospective completed-work tickets.
- Integration does not include building the integrated subsystem unless requested. A reference implementation is evidence, not automatic compatibility scope.
- Clarify ambiguities that change acceptance or scope. State other assumptions; do not promote a proposed solution into an approved requirement.
- When proposing splits or consolidation, account for every existing requirement, dependency, and historical reference. Produce a local proposal and any genuinely new issue drafts; do not rewrite, close, or recreate existing tickets to bypass their immutable contracts. Assessment alone does not authorize tracker changes.

## Author the requirement contract

Use `[Module] Verb + Object + Outcome` when the project has module conventions. Resolve module names from that project's conventions; do not import another project's closed vocabulary.

Use [the issue template](references/issue-template.md) as the default description format. Its sections are the requirement contract; the YAML creation format is only the execution envelope. Follow the template's reduced form for small fixes rather than filling irrelevant sections. Large work should link design decisions, risks, and dependencies and consider independently acceptable increments.

Write AC before implementation as observable behavior, including important boundaries and regressions. Leave checkboxes unchecked. Separate outcomes from implementation choices unless the latter are accepted constraints. Verification names concrete automated checks, manual steps, and expected evidence; never invent successful results.

## Deliver

Write a one-use batch under `linear-ops/create/` unless the project already has a handoff location. Include explicit values or explicit default/unset treatment for every supported creation field. Unknown required IDs or material requirements make the batch `draft`, not executable.

Before marking ready, validate the description against the issue template, including unchecked AC, and settle every requirement and field value. Check duplicate candidates and dependencies and verify referenced payload files exist. Hand Luna only ready files with an explicit mandatory-reading list: `linear-execute/SKILL.md`, shared policy, creation format, receipt guidance, and selected YAML files. Identify description files as opaque payloads. Keep unresolved work in local drafts outside the execution selection; never deliver it as a pending decision for Luna. Present the ready batch path. Preparing a batch does not publish it. Luna records the resulting issue IDs and URLs in the batch receipt; preserve this mapping after execution.
