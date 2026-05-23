# iOS Native Taste Checklist

## First 10 Seconds

- Can the user tell what the app does without reading a paragraph?
- Is there exactly one obvious primary action?
- Does the empty state teach by doing?
- Is the first tap safe and reversible?
- Does the screen avoid setup as the first experience?

## Native Feel

- Use system typography unless there is a strong brand reason.
- Use `NavigationStack` only when the user truly changes context.
- Use `.sheet` with detents for focused subtasks.
- Use `Menu` for compact option sets.
- Use `DisclosureGroup` or inline expansion for progressive detail.
- Use `sensoryFeedback` for completion, warning, selection, or success.
- Keep touch targets comfortable.

## Accessibility

- Text must support Dynamic Type without clipping.
- Icon-only controls need accessible labels.
- Important state changes need non-visual feedback.
- Do not rely on color alone.
- Respect Reduce Motion for decorative animation.
- Keep tappable targets around 44x44 pt or larger.

## Cheap Feel Triggers

- Fake glass or gradients with no product reason.
- Custom toggles, buttons, or tabs worse than system controls.
- Dense dashboards before the product has repeated use.
- Copy that says "AI-powered" instead of explaining the outcome.
- Empty states that apologize instead of guiding the next action.
- Full-screen onboarding before the user sees value.

## Sheet vs Screen Rule

Use a sheet when the user is completing a contained subtask.

Use a new screen when the user changes the main context or needs sustained focus.

Use inline expansion when the user needs extra detail without leaving the current object.
