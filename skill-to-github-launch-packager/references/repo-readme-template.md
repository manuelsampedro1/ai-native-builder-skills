# Skill Repo README Template

````md
# Skill Name

One sentence explaining the concrete pain this skill solves.

## What It Does

- capability
- capability
- capability

## Who It Is For

Use this if you are:

- audience
- audience
- audience

## Installation

### Codex

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skill-name ~/.codex/skills/skill-name
```

Restart Codex so it discovers the skill.

### Manual / Other Agents

Copy the `skill-name/` folder into the skills directory supported by your agent. Treat non-Codex usage as manual adaptation unless tested.

## Example Prompts

```text
Use $skill-name to ...
```

## Output

The skill returns:

- output section
- output section
- output section

## Limitations

- limitation
- limitation

## Before Publishing

- Replace every placeholder.
- Add a license.
- Validate `SKILL.md`.
- Confirm install instructions match the package.
- Do not claim tool compatibility that has not been tested.

## License

MIT
````

## X Launch Template

```text
I made a small [Codex/Claude] skill for [specific pain].

It helps you:
-> capability
-> capability
-> capability

Use it when [specific situation].

Repo: [link]
```

Never publish the launch template with `[link]`, placeholder bullets, fake install commands, or unverified compatibility claims.
