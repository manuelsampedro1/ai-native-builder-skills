---
name: launch-post-critic
description: Score and rewrite X/Twitter launch posts for useful distribution. Use when drafting posts for Codex skills, GitHub repos, small apps, AI tools, SwiftUI projects, free assets, launch experiments, or profile-click-worthy announcements.
---

# Launch Post Critic

Use this skill before publishing a launch post on X.

## Core Standard

A launch post should make a builder stop, understand the utility, and know what to do next.

It needs:

- a narrow problem;
- a concrete artifact;
- a clear user;
- specific capabilities;
- proof or example;
- a low-friction action;
- no fake metrics.

## Critique Flow

1. Identify the artifact being launched.
2. Check if the first line names a painful problem or useful outcome.
3. Remove vague hype.
4. Replace feature lists with capability bullets.
5. Add one example or use case.
6. Add link/CTA only if the asset exists.
7. Score reader-visible risk: vague hype, slop, bait, overclaiming, weak proof, or likely negative reactions.
8. Return a stronger version in the account voice. If no voice samples are provided, use concise technical builder voice: concrete, useful, lightly informal, no guru language, no fake metrics.

## Scorecard

Score each category 0-10, then normalize the total to 100:

- Hook specificity;
- Utility clarity;
- Artifact credibility;
- Dwell structure;
- Profile-click reason;
- Builder voice;
- Negative-signal risk;
- CTA fit.

Raw max is 80. Normalized score is `raw / 80 * 100`.

Posts below 70/100 normalized should not be published as originals.

Score anchors:

- `0`: absent or actively harmful.
- `5`: understandable but generic.
- `10`: specific, credible, useful, and easy to act on.

## Output Format

```text
Score
- raw: .../80
- normalized: .../100

Keep
- ...

Fix
- ...

Risk
- ...

Rewrite
> ...

Shorter Version
> ...

Reply Follow-Ups
- ...
- ...
- ...
```

## References

Read:

- `references/x-launch-post-scorecard.md` for launch templates, anti-patterns, and asset-led post structures.
- `references/examples.md` when the user wants sample rewrites, public launch examples, or reply follow-ups.
