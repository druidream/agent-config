---
name: unity-authoring
description: >-
  Scene files are read-only unless explicitly asked; no runtime Scene
  patching (AddComponent, Find, invented defaults); Editor menus only
  after asking. Use when editing Scenes, Prefabs, MenuItem, or Scene wiring.
---

# Unity authoring

## Scene files are read-only

Treat `**/*.unity` as **read-only** unless the user **explicitly** asks to create, edit, or fix a Scene.

Allowed without that ask: read YAML; change Prefabs / ScriptableObjects / C#; say what to wire in the Editor.
Forbidden: patch `.unity`, hand-edit UnityYAML, drive-by Scene tweaks.
Vague tasks ("fix combat", "add a button") are **not** permission. If only the Scene can do it, **ask first**. Approved edits stay minimal; remind them to verify in Unity.

## No runtime Scene patching

Scene / Prefab / Inspector wiring is authored there. Runtime must **not** paper over missing setup with `AddComponent`, `new GameObject`, `Find*` auto-wire, or invented defaults. `Debug.LogError` (or throw) and **stop**.

OK: spawn from authored data; `[RequireComponent]` / `GetComponent` on the **same** object (still error if absent); gameplay content from catalogs.

```csharp
// BAD
if (combat == null)
    combat = gameObject.AddComponent<BattleCombat>();

// GOOD
if (combat == null)
{
    Debug.LogError("[BattleStage] BattleCombat missing — wire it on the Scene object.", this);
    return;
}
```

## Editor menus — ask first

**Adding a `[MenuItem]` (or a new Sasurai menu path) requires an explicit user ask.** Even Preview / Verify / Create is not permission to add one.

Allowed kinds **after** they ask:

- **Preview** — no `SaveScene`
- **Verify** — repeatable check; no `SaveScene`
- **Create** — module in the **current** scene with Undo; do not `OpenScene` a hardcoded path and save

Forbidden: `Setup X on Main/Battle`, `*SceneSetup`, `OpenScene` + mutate + `SaveScene` as a workflow. Do not keep those helpers around for agents to extend.
Inspector / `ContextMenu` on the selected instance is fine.
