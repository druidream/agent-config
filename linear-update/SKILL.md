---
name: linear-update
description: Draft precise local changes for existing Linear tickets and prepare implementation walkthroughs for In Review handoff to Luna. Use for ticket changes, blockers, review rework, and delivery summaries; never directly write Linear or rewrite issue descriptions.
---

# Linear Update

Prepare exact changes locally so Luna can execute them without choosing fields or rewriting content. Read [shared policy](../linear-execute/references/shared-policy.md) and [patch format](references/patch-format.md). Install all three Linear skills together; the executor owns the shared policy.

## Prepare the change

Read the ticket contract and relevant comments from supplied data or read-only Linear tools. Reuse known context; fetch only missing or stale facts. Check the current checkout and actual evidence when drafting implementation results. Do not treat the remote Git branch as newer by default.

Write one change document per ticket at `linear-ops/update/<ISSUE-ID>.yaml`, using the project's existing location if present. Append immutable operation batches inside it to distinguish pending changes from executed history. Keep large walkthrough bodies in revision-specific sibling files. Never replace an executed batch or reuse an operation ID for different content.

Include only changed fields. The initial allowlist is `add_comment`, `set_status`, `set_priority`, `add_label`, and `remove_label`. An unsupported request remains a local proposal for the user; do not invent a generic `update_issue` operation. Never patch description or AC, replace all labels, or set `Done`.

Record material scope changes as proposals or approved decisions with the actual approval reference. Do not label a proposal approved or act on changed AC without the user's decision. Avoid routine progress comments.

## Prepare In Review

Before drafting an executable review transition, confirm implementation and required developer-side verification are complete and identify the delivery commit or PR. Unmet implementation criteria, failed required checks, or missing required developer verification block the transition. User product acceptance may remain pending and must be clearly distinguished from developer verification.

Use [walkthrough guidance](references/walkthrough.md) to write a new standalone comment for each review attempt. Explain behavior and architecture, not every file. Report evidence per AC without editing or ticking the original checkboxes. Explicitly list not-verified criteria, known limitations, and the user's manual review work.

Populate the patch format's `review_gate` from verified evidence; Luna validates these fields and does not evaluate the walkthrough content.

Order the batch: add walkthrough comment first, then `In Progress` to `In Review`, with the status operation depending on confirmed comment success. A local draft alone does not satisfy publication. Do not claim a ticket entered review until Luna's receipt confirms it.

For rework, preserve the prior walkthrough and append a new revision covering failed criteria, fixes, new verification, and focused retest instructions. A return to `In Progress` requires concrete review findings, not a guessed failure.

## Deliver

Validate payload paths, stable IDs, exact before/after values, operation ordering, and readiness. Settle every decision before marking ready. Hand Luna only ready batches with an explicit mandatory-reading list: `linear-execute/SKILL.md`, shared policy, patch format, receipt guidance, and selected YAML files. Identify comment files as opaque payloads. Keep unresolved work in local drafts outside the execution selection; never leave Luna a content question or a choice to make. Give the user the ready document path. Stop at the local handoff; do not call mutation tools or message Luna. Receipts are execution evidence, not drafting assertions.
