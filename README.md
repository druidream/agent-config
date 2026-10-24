# Agent Skills

Personal skills for the Linear handoff workflow.

- `linear-create`: draft issue creation batches.
- `linear-update`: draft ticket changes and review walkthroughs.
- `linear-execute`: execute authorized handoffs as Luna and record receipts.

All three skills use explicit invocation and must be installed together.
Edit the files in this repository; the installation links use the same files.

## Local installation

The current installation links each skill directory into `~/.codex/skills`.
On another machine, clone this repository, ensure the target paths are free,
and run from the repository root:

```sh
mkdir -p "$HOME/.codex/skills"
ln -s "$PWD/linear-create" "$HOME/.codex/skills/linear-create"
ln -s "$PWD/linear-update" "$HOME/.codex/skills/linear-update"
ln -s "$PWD/linear-execute" "$HOME/.codex/skills/linear-execute"
```

Handoff files and execution receipts belong in their project workspaces,
not in this skill source repository.
