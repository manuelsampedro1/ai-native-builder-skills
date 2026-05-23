---
name: local-first-ai-app-checklist
description: Decide whether a small AI app should stay local-first, use on-device storage, add a backend, or avoid AI. Use for AI-native product ideas, SwiftUI/iOS apps, MVP scoping, privacy-sensitive workflows, launch planning, and backend tradeoff decisions.
---

# Local-First AI App Checklist

Use this skill to stop small AI apps from getting unnecessary backend complexity before demand is proven.

## Decision Flow

1. Identify the user's job.
2. Identify the data involved.
3. Decide whether value can happen on-device or locally.
4. Check whether sync, collaboration, payments, identity, or server-side compute are truly required.
5. Decide whether AI is core, supportive, or decorative.
6. Produce the smallest architecture that can test the product.

## Default Bias

Start local-first unless one of these is true:

- users need multi-device sync immediately;
- collaboration is the core value;
- payments/subscriptions require server-side entitlements or cross-platform account state;
- server-side model calls or developer-owned provider keys are unavoidable;
- data must be shared across accounts;
- abuse prevention or quotas matter from day one;
- App Store or platform rules require server-side handling.

StoreKit-only iOS payment prototypes can stay mostly local if entitlement recovery, account sync, and server validation are not part of the first test.

Never put developer-owned model/API keys in a shipped client app. User-provided keys can be stored in Keychain for local prototypes, with clear disclosure.

## AI Fit Test

AI belongs in the product when it removes work the user already hates.

AI is probably decorative when:

- the output is impressive but not actionable;
- the user still has to do the same work after generation;
- a static checklist would solve the job;
- the model adds uncertainty to a simple flow;
- the feature exists mainly for the launch post.

## Output Format

```text
Verdict
- Local-first / Hybrid / Backend needed / Do not use AI yet

User Job
- ...

Data Sensitivity
- low / medium / high

AI Role
- core / assistive / unnecessary

Architecture V0
- storage:
- compute:
- sync:
- auth:
- payments:

What To Avoid For V0
- ...

Upgrade Trigger
- the exact signal that justifies adding backend complexity

Launch Risk
- ...
```

## References

Read:

- `references/local-first-decision-tree.md` when choosing storage, sync, auth, backend, AI, or privacy posture.
- `references/examples.md` when the user wants sample decisions, launch copy, or architecture examples.
