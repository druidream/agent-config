---
name: commit
description: Apply when committing, amending, or drafting a Git commit message.
---

# Commit

- Follow repository-specific commit conventions.
- One concern per commit. Leave unrelated changes unstaged.
- Inspect staged changes before committing.
- Use an imperative subject without a trailing period.
- Explain non-obvious intent and tradeoffs in the body.
- Do not invent prefixes outside the project's accepted set.
- Amend only when explicitly requested, the commit is yours, it is unpushed, and hooks did not reject the commit.
- Pass commit messages through a HEREDOC.
- Do not skip hooks or push unless explicitly requested.
