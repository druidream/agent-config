# Receipts and recovery

Append results to the originating batch's `receipts` without changing instruction content. Preserve earlier attempts; a new attempt adds a receipt rather than rewriting history. Do not put the same operation ID in different batches or reuse it for changed content.

Each receipt identifies `operation_id`, `outcome`, `executed_at` (ISO 8601 with timezone), and relevant `remote_id`, `url`, or `error`. Creation receipts also retain `local_id`, issue identifier, and relationship substep results. Record instruction and payload digests before the first write and keep them for retries. Record the actual user authorization reference at batch level.

Outcomes:

- `applied`: the exact requested effect is confirmed.
- `already_applied`: this same operation's previous success is established by its receipt and remote evidence.
- `conflict`: current identity, value, dependency, or content does not match the precondition.
- `failed`: a definite rejection with no uncertain side effect.
- `unknown`: the call may have succeeded, or the result cannot be safely confirmed.

After a timeout or lost response, do not repeat a write immediately. For comments, search all relevant pages for the exact operation marker on the correct ticket and compare the exact body. One exact match can confirm success; differing content or multiple matches requires reporting a conflict. A partial comment listing cannot establish absence.

For creation, prefer the persisted returned issue ID and confirm its team and supplied content. If no ID was returned, inspect exact candidate content and available remote evidence. Similar titles or an empty search result after a timeout do not authorize recreation. When attribution remains uncertain, record `unknown` and request reconciliation.

For status, priority, or labels, the desired value alone does not prove this operation executed. Use existing receipts and available activity evidence. If the side effect cannot be attributed after an ambiguous response, stop with `unknown`; do not manufacture an `already_applied` result.

If the remote operation succeeds but the receipt write fails, stop all further writes and report the remote ID and outcome immediately in the chat. Recover the local receipt before continuing. Never roll back a successful write or auto-delete a partially created issue.

Execution is not a database transaction. Partial completion is a normal recoverable state, not permission to replay the batch.
