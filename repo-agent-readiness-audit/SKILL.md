---
name: repo-agent-readiness-audit
description: Audit whether a repository gives Codex, Claude Code, or another coding agent enough context to work safely and productively. Use before delegating repo changes, improving AGENTS.md/CLAUDE.md, opening agent PRs, or diagnosing repeated AI coding mistakes caused by missing context, unclear verification, risky files, or broad scope.
---

# Repo Agent Readiness Audit

Use this skill when the user wants to prepare a repository for AI coding agents, improve `AGENTS.md` / `CLAUDE.md`, reduce agent mistakes, or decide whether a repo is ready for delegated implementation work.

## Operating Rules

1. Read the repo before judging it.
2. Prefer existing repo conventions over generic agent-process advice.
3. Separate missing context from actual code problems.
4. Do not recommend heavy process unless the repo's risk justifies it.
5. Treat secrets, credentials, signing files, production data, and destructive commands as red-line areas.
6. Prioritize the changes that reduce bad guesses by future agents.

## Audit Steps

### 1. Identify The Repo Shape

Find:

- product purpose;
- primary stack;
- app targets or packages;
- build/test commands;
- important entry points;
- existing docs and agent instructions;
- areas likely to be user-owned or sensitive.

### 2. Score Agent Readiness

Score each category from 0-5:

- Product Context: does the repo explain what the product is and what good looks like?
- Stack Clarity: is the framework/tooling obvious?
- Work Boundaries: are risky files, generated files, and ownership areas clear?
- Verification: are build/test/lint commands documented and practical?
- Style Preservation: are code/design conventions discoverable?
- Safety Rules: are secrets, credentials, and destructive commands handled?
- Task Decomposition: can agents pick scoped work without inventing architecture?

### 3. Find Ambiguity That Will Cause Bad Agent Work

Look for:

- missing app objective;
- no local setup instructions;
- no verification commands;
- undocumented design/product constraints;
- unclear dependency policy;
- no instruction for generated files;
- no examples of acceptable patterns;
- stale TODOs or contradictory docs.

### 4. Recommend Minimal Fixes

Return only the fixes that materially improve future agent work.

Prefer:

- a short `AGENTS.md` section;
- one build/test command;
- one product principle;
- one forbidden pattern;
- one safety rule;
- one ownership rule.

Avoid:

- long process manuals;
- generic "best practices";
- fake precision;
- rules that the repo cannot actually enforce.

### 5. Prepare A Public-Safe Summary When Asked

When the user wants to publish learnings, remove private repo names, secrets, paths, client details, and unreleased product specifics. Convert findings into:

- one repo-readiness verdict;
- three generalizable risks;
- one minimal instruction-file patch pattern;
- one safe first task to delegate.

## Output Format

````text
Verdict
- Ready / Needs light setup / Not ready for agent delegation

Scorecard
- Product Context: 0-5
- Stack Clarity: 0-5
- Work Boundaries: 0-5
- Verification: 0-5
- Style Preservation: 0-5
- Safety Rules: 0-5
- Task Decomposition: 0-5

Biggest Agent Failure Risks
- risk
- risk
- risk

Minimal Fixes
- fix
- fix
- fix

Suggested AGENTS.md Patch
```md
...
```

Use `AGENTS.md`, `CLAUDE.md`, or the repo's actual instruction file name. If no patch is appropriate, say why.

Next Agent-Safe Task
- one scoped task that would be safe to delegate after fixes
````

## References

Read:

- `references/checklist.md` for the compact readiness checklist.
- `references/examples.md` for sample prompts, strong output shape, and public lesson templates.
