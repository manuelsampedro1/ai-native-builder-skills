# Repo Agent Readiness Checklist

Use this as the fast pass before delegating repo work to Codex, Claude Code, or similar agents.

## Must Have

- One sentence explaining what the product/repo does.
- One sentence explaining what good work should preserve.
- Primary build/test command.
- Dependency policy.
- Sensitive file rules.
- Generated file rules.
- Existing design/code conventions.
- What the agent should do when uncertain.

## Good Signs

- `AGENTS.md`, `CLAUDE.md`, or equivalent exists.
- README has local setup and verification.
- Tests are runnable without private services.
- Product/design principles are explicit.
- Docs say what not to change.
- CI mirrors local commands.

## Risk Signs

- No test/build command.
- Multiple stale docs disagree.
- Secrets or signing files live near normal source files.
- Generated files are mixed with hand-written files.
- Product scope is unclear.
- Agent is asked to make broad architectural changes before reading the repo.

