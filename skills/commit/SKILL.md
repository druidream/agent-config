---
name: commit
description: >-
  Apply when the user asks to git commit, amend, or write a commit message.
  Closed Scope prefixes; HEREDOC; do not invent prefixes.
---

# Git commits

Commit **only** when the user asks. Do not invent extra files in the same commit.

## Split vs one commit

- One concern per commit (policy vs gameplay, docs vs runtime)
- Unrelated leftovers stay unstaged
- Amend **only** when the user asks, the commit is yours and unpushed, and hooks did not reject it

## Message

English only. Subject shape:

```text
Scope: imperative summary
```

**Scope** is the Conventional Commits name for this slot (`type(scope): …`). We keep the scope and drop the type (`feat` / `fix`), because type rarely helps during greenfield and burns the 50-character budget.

**50 characters or fewer** for the whole subject (Scope + `: ` + summary). **No trailing period.** No `feat:` / `fix:` prefixes. Body sentences keep normal punctuation; put extra why there.

### Scope (closed set)

The table below is **closed**. Use **exactly** one listed prefix.
If nothing fits: **stop and ask**. Do **not** invent a prefix, and do **not** add a row to this table in the same change that uses it. Expanding the table is a separate `Rules:` commit **after** the user agrees.

**Gameplay** (Sessions / gmsv-style domains):

| Scope | Covers |
|-------|--------|
| `Gmsv` | gmsv/data text adapter: charset, ReadText |
| `Anime` | CG anime / graphic playback and packs |
| `Address` | Address book, including the panel and its guild tab |
| `Item` | Item catalog, bag, gold, inventory UI |
| `Char` | Party player, growth/BP, party state |
| `Pet` | Pet definitions, PetSession, pet UI / growth |
| `Skill` | Skill tables, Local authority, SkillSession, skill UI |
| `NPC` | NPC catalog, map NPCs, dialogue |
| `Map` | MapSession, progressive map, warp, occupy, overlays |
| `Battle` | BattleSession, simulator, presenter, combat UI |
| `Server` | Server host, transport/contracts, connections/sessions, command dispatch and persistence infrastructure; domain rules keep their domain Scope |

**Repo meta** (not gameplay; still required when that is the commit):

| Scope | Covers |
|-------|--------|
| `Rules` | `.cursor/rules` and agent policy only |
| `Docs` | `docs/`, root README, and other prose docs with no runtime code |
| `Build` | PlayerSettings, URP/platform quality, iOS/Android player switches. Not gitignored `Builds/` exports |
| `Test` | Test assemblies, harnesses, and cross-cutting test infrastructure |

Do not use `Rules` / `Docs` as a dumping ground for gameplay changes that happen to touch a markdown file — pick the gameplay Scope and mention docs in the body, or split commits.

One Scope per commit. Cross-cutting work: split commits, or pick the primary Scope and explain the rest in the body.

```
# BAD
feat: BattleCommandUI
Add command UI for Attack and Defend
Map/Battle: rebuild mesh and fix damage

# GOOD
Battle: add Attack and Defend command UI

Both sides choose actions before resolving a round, with scene-authored wiring and room to plug skills later.
```

### Linear issue

Put the issue IDs implemented by this commit in its **body**, using the active task and staged changes.
Historical or dependency IDs do not make attribution ambiguous; omit IDs only when none is known.
Do not query Linear just to write a commit message.

```text
NPC: add Windowman SELECT responses

DRE-114
```

## How to commit

Pass the message through a HEREDOC (`git commit -m "$(cat <<'EOF' ... EOF)"`). Do not skip hooks. Do not push unless asked.
