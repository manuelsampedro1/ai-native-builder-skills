# Repo Agent Readiness Examples

## Example Prompt

```text
Use $repo-agent-readiness-audit to audit this repo before I let Codex implement a feature.

Focus on missing context, verification gaps, risky files, and what the repo instruction file should say.
```

## Strong Output Shape

```text
Verdict
- Needs light setup before agent delegation.

Scorecard
- Product Context: 2/5
- Stack Clarity: 4/5
- Work Boundaries: 2/5
- Verification: 1/5
- Style Preservation: 3/5
- Safety Rules: 2/5
- Task Decomposition: 3/5

Biggest Agent Failure Risks
- No documented build/test command, so "done" will be guessed.
- No product principle, so UI changes may preserve code style but break product taste.
- No risky-file rule, so agents may edit signing, generated, or secret-adjacent files.

Minimal Fixes
- Add one verification section.
- Add one product principle.
- Add one "ask before editing" list.

Next Agent-Safe Task
- Update copy in one view and run the documented build command.
```

## Score Anchors

- `0`: absent or actively misleading.
- `3`: usable but incomplete; an agent can still guess wrong.
- `5`: explicit, current, and actionable.

## Public Lesson Template

```text
Most repo-agent failures are boring context failures.

Before delegating work, I want the repo to answer:
- what good looks like
- what must be verified
- what files are risky
- what patterns are banned
- what task is safe to delegate first
```
