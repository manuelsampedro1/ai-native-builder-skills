# Launch Post Critic Examples

## Example Prompt

```text
Use $launch-post-critic to improve this:

Excited to launch my new Codex skill! It uses AI to improve productivity and helps you build better apps. Check it out.
```

## Strong Rewrite

```text
I made a small Codex skill for repo agent-readiness.

It checks whether your repo gives agents enough context before they touch code:
-> build/test commands
-> risky files
-> missing product rules
-> unclear task boundaries
-> first safe task to delegate

Use it before asking an agent to refactor a real repo.
```

## Follow-Up Reply Templates

- the hard part is not writing the skill, it is making the output concrete enough that a repo owner can act on it in 10 minutes
- I am trying to keep each skill narrow. broad agent frameworks get impressive fast and useful slowly
- the best launch posts are almost product docs: pain, artifact, capability, example, link
