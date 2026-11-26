---
name: unity-development
description: Apply when working on Unity Scenes, Prefabs, runtime code, serialized assets, or Editor tooling.
---

# Unity Development

## Scenes and Prefabs

- Prefer Prefabs over Scene-level changes.
- Treat Scene files (`*.unity`) as read-only unless explicitly authorized by the user. Vague requests do not grant permission; ask first if a task requires Scene changes.
- Keep approved Scene changes minimal and remind the user to verify in Unity.

## Runtime

- Configure dependencies at authoring time.
- Do not compensate for missing configuration through runtime creation, automatic wiring, or invented defaults. Fail fast.

## Serialization

- Do not use `FormerlySerializedAs` unless explicitly authorized.
- Migrate affected serialized assets and references directly.
- Do not retain obsolete serialized data or compatibility shims.

## Editor

- Do not add `MenuItem` commands unless explicitly requested.
- Prefer Inspector and `ContextMenu` operations on selected instances.
- Operate on the current scene or selected assets with Undo; do not script `OpenScene` + mutate + `SaveScene` setup workflows.
