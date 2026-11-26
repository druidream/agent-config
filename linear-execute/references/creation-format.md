# Creation document

Use YAML with `schema_version: 1`, `kind: create`, a unique `batch_id`, `readiness: draft | ready`, `authorization: null` until an actual approval is recorded, `issues`, and `receipts: []`.

Each issue has a stable `local_id`, `operation_id`, `fields`, and `duplicate_check` recording data source/time and candidates. Required fields are `team`, `title`, and `description` (inline literal Markdown or a relative `description_file`, exactly one). Resolve `project`, `status`, `priority`, `labels`, `assignee`, `parent`, and `blocked_by` explicitly. Use ID/name pairs for remote references. Use `null` for intentionally unset optional fields, `[]` for empty relationships, and `{use_team_default: true}` only for an explicitly intended initial status default. Priority is an explicit numeric value supported by the target workspace.

Write the Markdown description using [the issue template](../../linear-create/references/issue-template.md). Put the title in `fields.title`; do not repeat it as a heading inside the Linear description. Inline `description` and `description_file` use the same body format. Neither form contains walkthroughs or implementation results at creation time.

For dependencies inside the batch use `{local_id: ...}`; for existing issues use `{id: ..., identifier: ...}`. Order parents and prerequisites first. Luna resolves local IDs only from successful creation receipts. Cycles, unresolved references, or ambiguous duplicate candidates block the affected work. Do not silently drop relationships if the available tools cannot set them: report that limitation before execution.

Example shape (illustrative values must be resolved before use):

```yaml
schema_version: 1
kind: create
batch_id: playback-20261024-01
readiness: draft
authorization: null
issues:
  - local_id: segment-loop
    operation_id: playback-20261024-01-create-loop
    fields:
      team: {id: resolve-team-id, name: Playback}
      project: null
      title: "[Player] Add segment looping for repeated practice"
      description_file: ./segment-loop.md
      status: {use_team_default: true}
      priority: 0
      labels: []
      assignee: null
      parent: null
      blocked_by: []
    duplicate_check:
      checked_at: null
      source: not-yet-checked
      candidates: []
receipts: []
```

Receipts map every applied `local_id` and `operation_id` to its permanent issue ID, identifier, URL, and execution time. Partial batches retain successful mappings and unresolved outcomes. This is a handoff format, not a claim that a parser or API transaction engine exists.
