---
name: small-app-scope-cutter
description: Turn rough app ideas, feature lists, or founder notes into a narrow shippable MVP scope. Use when planning small apps, indie products, AI-native tools, SwiftUI MVPs, launch experiments, productized offers, or when deciding what to cut before building.
---

# Small App Scope Cutter

Use this skill to reduce a messy app idea into a focused MVP that can be built, tested, and explained quickly.

## Workflow

1. Identify the buyer or user.
2. State the painful job in one sentence.
3. Extract the core behavior the app must change.
4. Find the riskiest assumption.
5. Cut features that do not test that assumption.
6. Define the first screen and first action.
7. Produce a 7-day and 14-day scope.
8. Write the launch promise.

If the idea is too vague, ask only for the missing user, pain, and paid promise. Do not ask for a full business plan.

## Cutting Rules

Cut by default:

- dashboards before a repeated behavior exists;
- auth before persistence or identity is necessary;
- teams, roles, and permissions before there is a team workflow;
- analytics before there are meaningful events;
- AI chat if a button, checklist, or extraction flow solves the job faster;
- onboarding screens if the empty state can teach the first action;
- backend work when local-first can test demand, unless payments, collaboration, regulated data, developer-owned API keys, or server-side abuse controls are required for the first test;
- settings screens until there is a real setting users need.

Keep only features that prove:

- the user has the pain;
- the user understands the promise;
- the app changes behavior;
- there is a plausible reason to pay.

## Scoring

Score each area from 0-5:

- Pain clarity;
- Buyer/user specificity;
- First action clarity;
- Scope discipline;
- Local-first feasibility;
- Paid promise;
- Launch sentence;
- 7-day testability.

Ideas below 24/40 need cutting before implementation.

Score anchors:

- `0`: absent or contradictory.
- `3`: partially clear but likely to create scope drift.
- `5`: concrete enough to guide implementation and launch.

## Output Format

```text
Verdict
- Strong / Needs cutting / Too vague / Do not build yet

Scorecard
- total: .../40
- Pain clarity:
- Buyer/user specificity:
- First action clarity:
- Scope discipline:
- Local-first feasibility:
- Paid promise:
- Launch sentence:
- 7-day testability:

One-Sentence Promise
- ...

Target User
- ...

Core Pain
- ...

Riskiest Assumption
- ...

Cut List
- feature -> why it is cut

Keep List
- feature -> what assumption it tests

First Screen
- primary action
- empty state
- what not to show

7-Day MVP
- day-by-day scope

14-Day MVP
- what can be added only after the 7-day test

Launch Post Angle
- ...

Next Validation Move
- one manual action before building more
```

## References

Read:

- `references/scope-rubric.md` when the user wants a detailed scorecard, a 7-day plan, or a stronger launch angle.
- `references/examples.md` when the user wants sample prompts, worked examples, or public lesson templates.
