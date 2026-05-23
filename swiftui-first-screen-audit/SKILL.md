---
name: swiftui-first-screen-audit
description: Audit SwiftUI or native iOS first screens for product clarity, native feel, first action, empty state, layout restraint, haptics, sheet usage, and cheap-feeling MVP mistakes. Use for iOS app screenshots, SwiftUI views, app concepts, onboarding flows, or first-run UX reviews.
---

# SwiftUI First Screen Audit

Use this skill to critique the first screen of an iOS app before adding more features.

## Audit Flow

1. Identify the user intent on arrival.
2. Name the one primary action.
3. Check whether the screen teaches the first action without a tutorial.
4. Review native iOS fit: controls, spacing, sheets, navigation, typography, gestures.
5. Check accessibility: Dynamic Type, VoiceOver labels, contrast, reduced motion, and touch target sizing.
6. Find cheap-feeling details.
7. Decide what to remove, not only what to add.
8. Return concrete SwiftUI-native fixes.

If given code, inspect the view structure and state flow. If given a screenshot or description, audit the product surface and interaction model.

## Native-First Rules

Prefer:

- one primary action;
- system controls before custom controls;
- sheets, menus, popovers, disclosure rows, and inline expansion before full-screen flows;
- useful empty states instead of multi-step onboarding;
- haptics for meaningful state changes;
- accessible touch targets, labels, contrast, and reduced-motion behavior;
- concise copy that sounds like a product, not a settings panel;
- visual hierarchy based on intent, not decoration.

Be skeptical of:

- web dashboard patterns copied into mobile;
- too many tabs before the core loop exists;
- custom controls that fight iOS expectations;
- gradients or cards used to hide weak information architecture;
- onboarding that explains what the first screen could show.

## Output Format

```text
Verdict
- Premium enough / Promising but cheap in places / Confusing / Needs reset

First Action
- current:
- recommended:

Evidence
- screenshot area / view name / code line:
- why it matters:

What Feels Native
- ...

What Feels Cheap
- ...

Cut First
- ...

SwiftUI-Native Fixes
- fix -> why it matters

Empty State Rewrite
- ...

Interaction Recommendation
- sheet / menu / popover / inline / new screen

Accessibility Pass
- Dynamic Type:
- VoiceOver:
- contrast:
- reduced motion:
- touch targets:

Priority Patch
- the smallest change that improves trust fastest
```

## References

Read:

- `references/ios-native-taste-checklist.md` when scoring screenshots, onboarding, empty states, haptics, or sheet-vs-screen decisions.
- `references/examples.md` when the user wants sample prompts, output examples, or public teardown notes.
