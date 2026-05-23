# AI Native Builder Skills

Practical Codex-style skills for AI-native builders, small app makers, SwiftUI developers, and launch experiments.

Each skill is a folder with a `SKILL.md` file plus optional references. The goal is to make repeatable judgment easier: repo readiness, scope cutting, launch writing, local-first product decisions, iOS first-screen quality, App Store screenshots, and GitHub launch packaging.

## Install

Clone the library:

```bash
git clone https://github.com/manuelsampedro1/ai-native-builder-skills.git
cd ai-native-builder-skills
```

For local Codex use, copy the skill folder you want into your Codex skills directory and restart Codex:

```bash
mkdir -p ~/.codex/skills
cp -R small-app-scope-cutter ~/.codex/skills/small-app-scope-cutter
```

For other agents, treat these as manual `SKILL.md` packages unless that tool explicitly supports the same skill folder structure.

## Skills

### `repo-agent-readiness-audit`

Audits whether a repository gives coding agents enough context before they touch code.

Use for:

- missing `AGENTS.md` / `CLAUDE.md` rules;
- unclear build/test commands;
- risky files;
- broad task scope;
- agent PR readiness.

### `small-app-scope-cutter`

Turns messy app ideas into a narrower MVP, cut list, first screen, paid promise, and 7-day/14-day plan.

Use before generating code for a small app.

### `swiftui-first-screen-audit`

Reviews SwiftUI/iOS first screens for native feel, first action, empty state, accessibility, haptics, and cheap-feeling MVP mistakes.

Use with screenshots, view descriptions, or SwiftUI code.

### `launch-post-critic`

Scores and rewrites X launch posts for hook specificity, utility, proof, profile-click reason, and reader-visible risk.

Use before publishing launches for skills, repos, apps, or free assets.

### `local-first-ai-app-checklist`

Decides whether a tiny AI app should stay local-first, use a hybrid setup, add a backend, or avoid AI.

Use when architecture is starting to outrun demand.

### `app-store-screenshot-teardown`

Critiques App Store screenshot sequences, captions, visual trust, and conversion clarity.

Use with screenshots or when planning a shot list before launch.

### `skill-to-github-launch-packager`

Turns a local skill into a GitHub-ready launch package with README, install instructions, examples, validation checks, and X launch copy.

Use before making a skill public.

## Recommended Use

Use one skill at a time. Give the agent the relevant product context, repo path, screenshot, draft, or app idea, then ask it to apply the skill directly.

Example:

```text
Use the repo-agent-readiness-audit skill on this repo.
Tell me what an AI coding agent would get wrong before editing code.
```

## Packaging Model

This repo is intentionally one public skill library with individual skill folders. Mature skills can later be split into their own repos if they need larger examples, screenshots, or dedicated documentation.

## Current Limitations

- These are local skill packages, not npm packages.
- Do not expect `npx` install support unless a real package exists later.
- Claude/manual usage should be treated as adaptation unless tested in that environment.
- Public launch posts should link to the exact skill folder, not just the repo homepage, when the post is about one specific skill.

## License

MIT. See `LICENSE`.
