# Per-ticket change document

Top level: `schema_version: 1`, `kind: update`, `issue` with remote ID and identifier, and `batches`. Each batch has a unique `batch_id`, `readiness: draft | ready`, `authorization: null` until approval is recorded, `observed_at`, ordered `operations`, and `receipts: []`. Unresolved IDs or expected values keep it draft. Ready means fully specified, not permission to execute.

Each operation has a stable `operation_id` and `action`. Optional `depends_on` lists earlier operation IDs that must have confirmed successful receipts.

| Action | Required payload | Preconditions |
| --- | --- | --- |
| `add_comment` | Exactly one of literal `body` or relative `body_file` | Correct issue; no existing matching operation marker, unless reconciled as already applied |
| `set_status` | `from`, `to` as resolved state ID/name pairs | Current status equals `from`; never target Done |
| `set_priority` | Explicit numeric `from`, `to` | Current priority equals `from` |
| `add_label` | `label` ID/name and `expected_present: false` | Label exists and is absent on ticket |
| `remove_label` | `label` ID/name and `expected_present: true` | Label exists and is present on ticket |

For every batch targeting `In Review`, require a `review_gate` mapping with exactly these fields:

```yaml
review_gate:
  implementation_complete: true
  required_developer_checks_passed: true
  delivery_reference: "<actual commit SHA or PR URL>"
  walkthrough_operation_id: "<add_comment operation ID in this batch>"
  user_acceptance: pending
```

The author verifies these assertions against implementation and evidence before marking the batch ready. Use a concrete nonempty delivery reference and the actual comment operation ID. `user_acceptance` must be `pending`; only the user accepts the work. The status operation must depend on that comment operation. Luna checks field types, literal values, reference presence, and dependency/receipt linkage, without opening the delivery reference or evaluating comment contents. A false, missing, or unresolved gate keeps the batch draft.

Use an API's additive label operation when available. If only full-list replacement exists, re-read and preserve unrelated labels and refuse an unsafe overwrite when concurrent changes cannot be guarded. Do not infer an empty label set.

Example shape (illustrative IDs need resolution):

```yaml
schema_version: 1
kind: update
issue: {id: resolve-issue-id, identifier: CG-142}
batches:
  - batch_id: CG-142-review-r1
    readiness: draft
    authorization: null
    observed_at: null
    review_gate:
      implementation_complete: true
      required_developer_checks_passed: true
      delivery_reference: resolve-commit-or-pr
      walkthrough_operation_id: CG-142-review-r1-comment
      user_acceptance: pending
    operations:
      - operation_id: CG-142-review-r1-comment
        action: add_comment
        body_file: ./CG-142-walkthrough-r1.md
      - operation_id: CG-142-review-r1-status
        action: set_status
        depends_on: [CG-142-review-r1-comment]
        from: {id: resolve-progress-id, name: In Progress}
        to: {id: resolve-review-id, name: In Review}
    receipts: []
```

The referenced comment ends with `Operation: CG-142-review-r1-comment`. Resolve paths relative to the document and freeze their contents with the authorized batch. A payload change requires a new revision and authorization, not silent editing after partial execution.

Keep per-operation receipts with `operation_id`, `outcome`, `executed_at`, returned `remote_id`/`url` where applicable, and `error`. Persist a successful comment receipt even if the status operation fails. Retry only after reconciling unknown outcomes and checking current preconditions. Never execute the next batch for the same ticket while an earlier batch has unresolved effects.

This document is an explicit instruction format for Luna, not an implemented queue service. The one-file-per-ticket convention is a local design choice: immutable batches and receipts provide retry boundaries without a database or a full issue mirror.
