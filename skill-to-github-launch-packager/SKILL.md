---
name: skill-to-github-launch-packager
description: Turn a local Codex or Claude skill folder into a public GitHub-ready launch package with README, install instructions, examples, safety notes, repository structure, and X launch copy. Use when preparing agent skills for open-source distribution and value-led Twitter/X launches.
---

# Skill To GitHub Launch Packager

Use this skill to turn a local agent skill into a public artifact people can inspect, install, and share.

## Packaging Flow

1. Inspect the skill folder.
2. Identify the user pain and one-sentence promise.
3. Check that `SKILL.md` has clear triggering metadata and concise workflow.
4. Check references for practical value.
5. Validate the skill structure when the validator is available.
6. Check `agents/openai.yaml` if the package targets Codex.
7. Propose a public repo structure.
8. Draft README sections.
9. Draft install instructions for Codex and manual adaptation for other agents.
10. Draft 1 launch post, 3 follow-up posts, and 5 reply snippets.
11. Flag missing proof, examples, or safety caveats before launch.

Do not claim npm, npx, stars, downloads, Claude compatibility, package-manager availability, or open-source status unless it is true and the link works.

## Public Repo Structure

Default:

```text
repo-name/
- README.md
- LICENSE
- skill-name/
  - SKILL.md
  - references/
  - agents/
```

Use a root README for humans and keep the actual skill folder clean for agents.

## README Requirements

Include:

- what the skill does;
- who it is for;
- when to use it;
- what output it returns;
- install/copy instructions;
- example prompts;
- safety limitations;
- license.

Avoid:

- fake usage metrics;
- vague AI hype;
- screenshots unless real;
- claiming support for tools not tested;
- leaving placeholders like `capability`, `audience`, placeholder links, or unfinished notes;
- hiding that manual install is required.

## Output Format

````text
Package Verdict
- ready / needs examples / needs cleanup / not ready

One-Sentence Promise
- ...

Recommended Repo Name
- ...

Missing Before Public Launch
- ...

Validation
- SKILL.md:
- agents/openai.yaml:
- placeholders:
- license:
- examples:

README Draft
```md
...
```

Install Instructions
- Codex:
- other agents/manual:

X Launch Post
> ...

Follow-Up Posts
1. ...
2. ...
3. ...

Useful Replies
- ...
- ...
- ...
````

## References

Read:

- `references/repo-readme-template.md` when drafting a public README or launch package.
- `references/examples.md` when the user wants sample repo naming, launch copy, or packaging review.
