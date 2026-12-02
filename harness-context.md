# Shared harness context

This file is linked into harness skill stores by `apply`.

Personal context lives at `$AGENT_CONFIG_HOME` (default `~/.config/karlo`). Load it progressively:

1. `AGENTS.md` for base rules, precedence, and delivery policy.
2. `INDEX.md` as the sole router to `general/`, `domains/`, and `references/` (`CONTEXT.md`, `INVENTORY.md`, and `DECISIONS.md` no longer exist).
3. Task-specific routed files only when needed.

Questions do not require Git status checks, commits, audits, or fleet setup. Engineering changes require permission and isolation checks before delegation. Existing project tooling wins over greenfield defaults. Preserve unrelated work.

Harness-local memory is not portable memory. Route durable lessons to repository docs, the routed Personal Context reference, or the owning skill.
