---
name: linear-create
description: Draft concise Linear issues from requirements for the user to create manually. Use for new issue authoring and requirement decomposition, not existing ticket updates or Linear writes.
---

# Linear Create

Draft issues the user can copy into Linear. The user manages Linear manually; there is no executor or handoff batch.

## Understand and scope

- Use supplied requirements, accepted decisions, and the current branch as the baseline. Read only the local context needed to understand the work.
- Read Linear only when the user asks. Never write to Linear or contact another session.
- Clarify ambiguities only when they materially change scope or acceptance. Leave routine implementation choices to implementation.
- Keep one coherent capability per issue. Split independently deliverable outcomes; keep UI, logic, and necessary data changes together. Do not create issues per file, layer, test, or implementation step.
- For unresolved product decisions, identify the decision briefly rather than inventing requirements or an implementation tree.

## Write for pre-MVP

- Use Chinese for issue titles and bodies unless the user requests another language. Follow project title conventions when present; otherwise use a short, concrete action and object.
- Describe the problem and observable expected result. Use the [compact template and examples](references/issue-template.md) when useful.
- Cover the core usage path and known material risks. Include essential data consistency requirements when relevant.
- Do not routinely add failure scenarios, edge-case inventories, compatibility, retries, recovery, monitoring, regression requirements, or test plans. Include them only when the request or a concrete risk makes them necessary.
- Do not prescribe speculative fallbacks or hide programming errors. Keep expected failures explicit when they matter to the capability.
- Do not require discovery tickets, ADRs, design documents, or repository-wide investigation for ordinary work.
- Keep acceptance criteria observable and unchecked. Do not turn implementation steps into acceptance criteria.
- Add scope exclusions, dependencies, references, or verification instructions only when they resolve a real ambiguity. Do not invent commands or require screenshots as routine evidence.

## Deliver

Return the title and copyable Markdown body in chat. For multiple issues, present each separately and state only meaningful dependencies.

Do not create files unless asked. Do not generate YAML envelopes, field IDs, authorization records, receipts, or mandatory metadata. Include project, priority, labels, or other Linear fields only when requested or supplied as requirements.
