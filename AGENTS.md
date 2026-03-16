# Repository Guidelines

## Project Structure & Module Organization
`Anti-NG-word/` is the main SwiftUI app target. Views live under `Anti-NG-word/Views/`, shared models in `Anti-NG-word/Models/`, and app support helpers in `Anti-NG-word/Support/`. Static resources are stored in `Anti-NG-word/Resources/` (JSON themes) and `Anti-NG-word/Assets.xcassets/` (icons, colors). Tests are split into unit tests in `Anti-NG-wordTests/` and UI tests in `Anti-NG-wordUITests/`.

## Build, Test, and Development Commands
This is an Xcode project (`Anti-NG-word.xcodeproj`). Typical workflows are run from Xcode (Product → Run/Test). If you have Xcode installed, you can also use `xcodebuild`:

```sh
# List schemes and destinations
xcodebuild -list

# Build the app (replace destination to match your simulator)
xcodebuild -scheme Anti-NG-word -destination "platform=iOS Simulator,name=iPhone 15" build

# Run tests
xcodebuild -scheme Anti-NG-word -destination "platform=iOS Simulator,name=iPhone 15" test
```

## Coding Style & Naming Conventions
Use standard Swift/SwiftUI conventions: 4-space indentation, types in PascalCase (`ResultPageView`), properties/functions in camelCase, and files named after their primary type (for example, `ResultPageView.swift`). Keep views small and composable; shared UI pieces should live in `Anti-NG-word/Views/Components.swift` or a new file under `Views/`.

## Testing Guidelines
Unit tests use the Swift Testing framework (`import Testing`) in `Anti-NG-wordTests/`, and UI tests use XCTest in `Anti-NG-wordUITests/`. Name tests descriptively (for example, `testThemeSelectionPersists`). Prefer validating model logic in unit tests and flows in UI tests. Run tests via Xcode or `xcodebuild test` as shown above.

## Commit & Pull Request Guidelines
There is no Git history in this repository, so no commit message convention is defined. If you add Git, use concise, imperative subjects (for example, “Add theme selection validation”). For pull requests, include a clear summary, link related issues, and attach screenshots or recordings for UI changes.

## Configuration & Localization Notes
Theme data is stored in `Anti-NG-word/Resources/themes.json` and `Anti-NG-word/Resources/themes_en.json`, and localization behavior is managed by `Anti-NG-word/Support/Localizer.swift`. When adding user-facing strings, keep them centralized and update both theme files if needed.
