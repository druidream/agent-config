---
name: architecture
description: >-
  Apply when deciding product/domain ownership, lifecycle, authority or control models,
  planning architecture, domain boundaries, Local vs GMSV backend,
  or Producer vs Consumer ownership. Reviews pull this
  via the review skill — do not self-trigger on an ordinary review.
---

# Architecture

## Before foundational decisions

For changes to identity, ownership, location/lifecycle, persistence meaning, authority or core control rules, read [product foundations](../../../docs/product-foundations.md) and the relevant accepted decisions in `docs/decisions/`.
Separate the user need, proposed solution and unconfirmed assumptions. Test relevant cross-feature counterexamples before choosing architecture; do not equate a window, controller, character and party. State any changed invariant and downstream impact, then record the accepted choice before dependent implementation or Issue decomposition. Unresolved choices stay discovery work. Local reversible fixes do not need an ADR or a full interview.

Keep a hard boundary between **Producers** (domain / server authority) and **Consumers** (Unity presentation).
A Producer owns create / interpret / transform / validate / deliver of the domain it is responsible for.
A Consumer uses that output for its own job.
Do not move work across this boundary for convenience.

```text
Unity presentation → WebSocket commands / queries → authoritative server
                                                    → domain rules & durable state
```

Follow [ADR-0002](../../../docs/decisions/0002-authoritative-local-server.md): independent C# server, initially local, owns state, movement/NPCs and battle; Unity owns input/presentation. No client-authority fallback or client snapshot upload. Existing runtime still needs migration; do not describe the target as already implemented.
Do not add speculative service interfaces or GMSV wire compatibility. Reuse pure rules on the server; client views are not writable authorities.

**Producers define the truth. Consumers decide how to use and present it.**

## This repo

| Role | Examples |
|------|----------|
| **Producer** | `BattleSimulator` and `Battle/Model/*`; `GrowthRules` / BP math; catalogs and defs (`Unit`, `Skill`, `Item`, `Pet`, `Encounter`, `Dialogue`, `Npc`); `CG/Decode`, `CG/Map` (`MapParser`, `MapData`); `ToolChain` libraries |
| **Consumer** | `BattlePresenter`, HUD / UI, `AnimePlayer`, `MapView` / `ProgressiveMapView`, Scene/Prefab wiring, Unity Editor windows, `ToolChain/*/Program.cs` |
| **Orchestration** | Server sessions route commands/load; Unity adapters route input and consume results. Existing `*Session` names do not prove server ownership; migrate direct mutations without absorbing domain math or presentation. |

Not everything is a Producer. Scene wiring, cameras, EventSystem, rendering, clicks, and MonoBehaviour lifecycle stay in Consumers (`.agents/skills/unity-authoring/SKILL.md`).

Binary behavior: `gmsv_data/gmsv/gmsv` is the first reference. `gmsv-reconstruction` reconstructs that binary; verify differences against the binary before changing the reconstruction. Configuration and resources: `Crossgate_Docker/gmsv` is the first reference, and the local `gmsv` symlink continues to point there. Docker Windows binaries and GMSVrelease are cross-checks for behavior. Configuration precedence does not override binary behavior precedence. Preserve historical source attribution; this policy does not certify any pack as official original data or authorize replacing runtime resources.

gmsv (`char` / `item` / `map` / `npc` / `battle`, plus `gmsv/data`) is a **behavior reference** for how domains split — not a Unity dependency. World progress is flags + items + NPC/event, not a WoW quest entity.

A second Consumer (Unity vs CLI vs tests) is a **thought experiment**. The stronger test: **could a remote GMSV backend replace this local path without rewriting presentation?** Do **not** require a CLI or a GMSV client in every change. If supporting that second backend would **modify Unity UI or a Producer’s public model for protocol reasons**, the boundary has leaked.

## Do not cross the boundary

Producer work stays in the Producer: parse, domain rules, stat calc, battle resolve, data validation, map generation / chunk policy.
Consumer work stays in the Consumer: render, Animator / UI / GameObjects, how Unity presents a result.

Ask:

1. Who owns this responsibility?
2. What is the Producer's output?
3. Who consumes that output?
4. Does the Producer depend on the Consumer (Unity types, lifecycle, scene)?
5. Is the Consumer reimplementing Producer work?
6. Has Consumer-specific behavior leaked into the Producer?
7. Could another Consumer **or** a GMSV-backed implementation use the same command/result shape without changing it?

If (4), (5), or (6) is yes, the boundary is violated. Name the boundary; do not prescribe a rewrite unless asked.

Fewer files/classes is not a reason to push Producer work into Unity or pull UI into domain.
Do not add Unity to a Producer to skip an interface. Do not invent abstractions without a real ownership boundary.

A correct boundary does not excuse `Ensure*` / silent fallbacks — still Fail Fast.

## Repository boundary after the server split

The Unity repository owns input/presentation, .dat cache decoding and graphic tools. The sibling sasurai-server owns authoritative rules, native resources, persistence, map conversion and Contracts. Unity imports only com.sasurai.contracts, pinned to a server commit; it must not reference server Rules or domain projects. Legacy gameplay under the Sasurai assembly is compile-isolated with SASURAI_UNMIGRATED_SOURCE until its tickets migrate it; this is not a supported fallback switch. The connection and client MAP codec assemblies remain independent. Do not enable old authority to keep a scene running.
