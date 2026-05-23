# Skill To GitHub Launch Packager Examples

## Example Prompt

```text
Use $skill-to-github-launch-packager on assets/skills/repo-agent-readiness-audit.

Prepare a GitHub-ready README, install instructions, launch post, and follow-up posts.
```

## Strong Output Shape

```text
Package Verdict
- Needs examples before public launch.

One-Sentence Promise
- Audit whether a repo gives coding agents enough context before they touch code.

Recommended Repo Name
- codex-repo-agent-readiness-skill

Missing Before Public Launch
- one sample input repo scenario
- one sample output
- license decision

Validation
- SKILL.md: passes validator
- agents/openai.yaml: present
- placeholders: none
- license: missing
- examples: needs one golden output
```

## Repo Naming Rules

- Use lowercase hyphenated names.
- Include `codex` only if the skill is clearly useful for Codex users.
- Include `skill` when the repo is primarily a skill package.
- Prefer concrete pain over broad category.

Good:

- `codex-repo-readiness-skill`
- `small-app-scope-cutter-skill`
- `swiftui-first-screen-audit-skill`

Weak:

- `ai-productivity-skill`
- `awesome-codex-tool`
- `agent-helper`
