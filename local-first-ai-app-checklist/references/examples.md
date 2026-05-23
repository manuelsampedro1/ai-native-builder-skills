# Local-First AI App Examples

## Example Prompt

```text
Use $local-first-ai-app-checklist for this idea:

An iOS app where users paste notes and AI turns them into personal action plans.
```

## Strong Output Shape

```text
Verdict
- Local-first with optional server-side AI later.

User Job
- Turn messy personal notes into next actions.

Data Sensitivity
- medium/high because notes may include private life or work context.

AI Role
- assistive, not the whole product.

Architecture V0
- storage: SwiftData
- compute: local rules or user-provided API key for prototype
- sync: none
- auth: none
- payments: manual waitlist or StoreKit-only test

Upgrade Trigger
- users ask for multi-device history, paid cloud processing, or account-based recovery.
```

## Public Lesson Template

```text
Local-first is not anti-backend.

It is a demand filter.

If one user, one device, and one local loop can prove the pain, I would rather test that before adding auth, sync, billing, queues and dashboards.
```
