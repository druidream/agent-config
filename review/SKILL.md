---
name: review
description: >-
  Review diffs, PRs, and local changes. Use when the user asks for a review.
  For Producer vs Consumer ownership, also read the architecture skill.
---

# Code review

Run this **only** when the user asks for a review (PR, commit, uncommitted diff). Default: findings only — **do not** edit the repo. **Exception:** if they ask to apply / land the review, then fix **Blocker** (and **Retire** they explicitly include); leave **Later** and **Nit** unless they say otherwise.

## Output

Lead with blockers, then questions, then retire, then later, then nits. Skip empty sections.

```
# BAD
Looks good overall! A few small thoughts...
Maybe we could also extract a helper.

# GOOD
**Blocker** — `BattleStage.Awake` AddComponent on missing BattleCombat; fail loud instead.
**Blocker** — new `EnsureCombat()` papers over a null stage wire; fix the call site / Scene authoring instead.
**Blocker** — `GetCommandOrNone` encodes fallback in the name; one verb, one job (e.g. `GetCommand` + fail / caller handles absence).
**Blocker** — `BattleSimulator` references `MonoBehaviour`; Producer must stay Unity-free.
**Retire** — `BattleCombat.ResolveRound` is unused after BattleSession; safe to delete locally.
**Later** — HP bar could pool instead of Instantiate; leave it.
**Nit** — unused `using` in BattleCommandUI.cs.
```

Cite `path` and symbol or line. One finding per bullet. No rewrite of the whole change.

## Philosophy

### Fail Fast

Do not allow invalid states or known errors to propagate.
Validate assumptions and invariants as early as possible, close to their source.
Prefer explicit failures over silent fallbacks, default values, or swallowing errors when recovery is not meaningful.
Handle expected runtime failures explicitly; Fail Fast is for unexpected programmer errors and violated invariants.

### Fix the Root Cause

Do not paper over a broken call site, missing Scene wire, bad data, or violated invariant with a local workaround.
Write the straightforward path: fix the producer, the authoring, or the caller — or fail loud at the boundary.
`Ensure*`, `GetOrAdd*`, invent-defaults, retry/swallow, and "keep going" helpers are symptoms when they hide that something should already be true.
A temporary workaround needs an **explicit user ask** before it lands; shipping one without that ask is a **Blocker**.
Lazy index/cache that does not invent missing wiring or mask bugs is fine (e.g. build a dictionary once). Creating components, inventing Scene config, or letting a broken path continue is not.

### One Verb, One Job

Method names start with a verb that states the single action (`ResolveRound`, `Bind`, `Load`).
One method does one thing; do not pack lookup + invent-default, find + create, or success + sentinel into the same API.
Names must not advertise a fallback or dual outcome in the suffix — ban `*OrNone`, `*OrDefault`, `*OrEmpty`, `GetOrCreate*` (unless the user explicitly asked for that pattern).
Absence belongs at the call site (`TryGet` / null check / fail loud), not smuggled into `GetXOrNone`.
Exception: Unity / framework lifecycle and interface members we do not own (`Awake`, `Dispose`).

## Must check

- **Scope:** extra files, invented helpers, widened deletions (`.cursor/rules/edit-hygiene.mdc`)
- **Authoring:** unsolicited `.unity` YAML, runtime Scene patching, new Setup menus (`.agents/skills/unity-authoring/SKILL.md`)
- **Architecture:** Producer vs Consumer (`.agents/skills/architecture/SKILL.md`) — Unity-free domain, server authority per ADR-0002, no client-authority fallback, no Producer↔Unity cycle, no reimplementing Producer work in UI, no GMSV protocol in presentation. Violations are **Blocker**; report the broken boundary, do not prescribe a rewrite
- **Philosophy:** Fail Fast + Fix the Root Cause + One Verb, One Job (above)
- **Naming:** new methods verb-first; no `*OrNone` / dual-duty names
- **Language:** CJK in authored code or file names (`.cursor/rules/edit-hygiene.mdc`)
- **Correctness:** null paths, phase/state bugs, broken Inspector contracts
- **Retire:** search for code **this change** made unused — old call sites, duplicate paths, superseded helpers/types, now-dead fields. Report each as **Retire** with the replacement. Do not skip this because the leftover still compiles. Do not delete in the review unless they asked to land **Retire**
- **Not style for style's sake**; optimizations go under **Later**, not Blocker

## Severity

- **Blocker** — wrong behavior, silent Scene patching, unasked workaround, `*OrNone`-style naming, architecture boundary leak, rule violation that ships
- **Question** — intent unclear; ask, do not assume a refactor
- **Retire** — dead methods/types after this (or local) update; name the replacement. Call out so they can be deleted; do not delete unless asked
- **Later** — real optimization or cleanup that can wait; say why it is optional and **do not** treat it as a must-fix
- **Nit** — optional style; say so

Do not request drive-by renames or new abstractions in a review. If the user wants Bugbot or a security pass, use those flows instead of expanding this review.
