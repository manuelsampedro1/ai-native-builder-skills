# Local-First Decision Tree

## Stay Local-First When

- The first value can happen with one user's data.
- The app is a utility, habit tool, editor, checklist, personal tracker, or local automation.
- Data is private and does not need sharing.
- The user can export manually.
- You need to test the promise before building infrastructure.

## Add Lightweight Backend When

- You need accounts for paid access.
- You need developer-owned server-side model keys.
- You need simple sync.
- You need usage limits.
- You need remote config for experiments.

## Add Full Backend Later When

- Collaboration is core.
- Users need team workflows.
- Data has complex permissions.
- There is enough usage to justify analytics and operations.
- Reliability requirements are clearer than the prototype.

## Avoid AI When

- Rules are deterministic.
- A template is enough.
- The user needs exactness more than generation.
- The feature is only there for positioning.
- The model makes the first action slower.

## SwiftUI Local Stack Defaults

- SwiftData for structured local app data.
- Files app / document storage for user-owned documents.
- Keychain for user-owned tokens or sensitive small secrets.
- App Intents/Shortcuts for user-controlled automation.
- CloudKit only when sync is part of the promise.

## Data Sensitivity

- Low: preferences, non-sensitive drafts, local UI state.
- Medium: personal notes, private workflows, business ideas, saved prompts.
- High: health, finance, legal, children, credentials, regulated data, client confidential information.

## API Key Rule

- Developer-owned keys require backend or a proxy with limits.
- User-owned keys can be local for prototypes if stored in Keychain and clearly disclosed.
- Do not imply Keychain protects a provider secret embedded in the app bundle.
