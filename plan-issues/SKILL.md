---
name: plan-issues
description: >-
  Apply when assessing, creating, updating, splitting, or consolidating project Linear
  issues. Prefer complete capabilities and fewer meaningful tracker updates.
---

# Plan issues

Prefer complete capabilities at roughly the original M1 item-loading / M4 battle-drop scale. Aggregate parents such as M12 are not the default implementation unit.

## Issue format

Use [the Linear issue template](issue-template.md) for titles and descriptions; fill in the actual requirements without expanding the agreed scope.

Title: `[Module] Verb + Object + Outcome`. Module must use exactly one Scope from the closed set in [the commit skill](../commit/SKILL.md): `Gmsv`, `Anime`, `Address`, `Item`, `Char`, `Pet`, `Skill`, `NPC`, `Map`, `Battle`, `Server`, `Rules`, `Docs`, `Build`, `Test`. Do not invent or translate module names. If none fits, ask; expanding the set requires separate user approval. Only the closed module set is shared; commit-specific language and length limits do not apply to issue titles.

不必每个 Issue 都填满所有字段。小型 Bug Fix 可能只需要 Context、Acceptance Criteria、Verification 三部分。

Issue 的质量不取决于文字长度，而取决于能否消除执行和验收时的歧义。

## Decision readiness

- Before decomposing foundational changes, check [product foundations](../../../docs/product-foundations.md) and the relevant accepted decision. Do not promote a proposed controller/UI solution or unconfirmed assumption into a product requirement.
- If the needed ownership/lifecycle/authority decision is unresolved, keep one bounded discovery task with counterexamples and a decision outcome; do not pre-create its implementation tree. Reference accepted decisions when deriving scope and dependencies. Ordinary capability work does not need a new ADR.

## Granularity

- Keep a capability's configuration, logic, UI, failure handling, and verification together; use a checklist for steps. Do not split by file, layer, operand, test, or commit.
- Split for independently acceptable outcomes or dependencies that would hold unrelated work open. Do not merge unrelated capabilities merely to reduce issue count.
- Keep broad areas as parents. Cross-feature acceptance may be separate; ordinary tests belong with implementation. Avoid extra nesting for leftover steps or retrospective Done tickets.
- Define the supported outcome and dependencies. Integrating a subsystem does not include building it; discovering a reference-engine feature does not make compatibility mandatory.
- Preserve requirements, dependencies, and history when consolidating. Assessments alone do not authorize tracker changes.

## MCP usage

- Reuse known issue data; list once, then fetch details only where needed.
- Keep routine progress in chat/local notes. Batch Linear updates around scope changes, actionable blockers, and readiness for review, not every test run or commit.
- Reduce tracker traffic without reducing verification or acceptance evidence. Follow AGENTS.md for status transitions.
