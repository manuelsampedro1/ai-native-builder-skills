# SwiftUI First Screen Audit Examples

## Example Prompt

```text
Use $swiftui-first-screen-audit to review this first screen:

It has a large title, three statistic cards, a tab bar, a settings button, and a primary button that starts the app's core action.
```

## Public Lesson Template

```text
A SwiftUI app can lose trust before the feature is tested.

First screen checklist:
- one primary action
- useful empty state
- native controls
- no fake dashboard
- no full-screen flow unless context changes
- Dynamic Type and VoiceOver do not break the layout
```
