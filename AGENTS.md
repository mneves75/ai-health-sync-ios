# Repository Guidelines

## Overview

HealthSync Helper App - Secure peer-to-peer HealthKit sync between iPhone and Mac. No cloud.

## Project Structure & Module Organization
- `iOS Health Sync App/` contains the SwiftUI iOS app, with feature views under `Features/`, core models under `Core/`, and services under `Services/`.
- `iOS Health Sync App/iOS Health Sync AppTests/` holds iOS app tests using Swift Testing (`@Test`).
- `macOS/HealthSyncCLI/` is a SwiftPM package for the macOS CLI, with sources in `Sources/HealthSyncCLI/` and tests in `Tests/`.
- `DOCS/` contains user and architecture documentation.
- `skills/` holds agent skills and reference docs.

## Entry Points

| Component | File |
|-----------|------|
| iOS state | `iOS Health Sync App/iOS Health Sync App/App/AppState.swift` |
| HTTP server | `iOS Health Sync App/iOS Health Sync App/Services/Network/NetworkServer.swift` |
| TLS certs | `iOS Health Sync App/iOS Health Sync App/Services/Security/CertificateService.swift` |
| Health queries | `iOS Health Sync App/iOS Health Sync App/Services/HealthKit/HealthKitService.swift` |
| CLI | `macOS/HealthSyncCLI/Sources/HealthSyncCLI/main.swift` |

## Apple Platforms
- For Swift / iOS/iPadOS 26 code, look for info in:
  `/Applications/Xcode.app/Contents/PlugIns/IDEIntelligenceChat.framework/Versions/A/Resources/AdditionalDocumentation`

## Build, Test, and Development Commands

```bash
# Build iOS app
xcodebuild -project "iOS Health Sync App/iOS Health Sync App.xcodeproj" \
  -scheme "iOS Health Sync App" -destination 'generic/platform=iOS' build

# Run iOS tests (all, requires simulator)
xcodebuild test -project "iOS Health Sync App/iOS Health Sync App.xcodeproj" \
  -scheme "HealthSyncTests" -destination 'platform=iOS Simulator,name=iPhone 16'

# Run single iOS test
xcodebuild test -project "iOS Health Sync App/iOS Health Sync App.xcodeproj" \
  -scheme "HealthSyncTests" -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:HealthSyncTests/<TestSuite>/<testFunction>()

# macOS CLI
cd macOS/HealthSyncCLI && swift build && swift test
```

## Coding Style & Naming Conventions
- Swift 4‑space indentation, standard Swift API design guidelines.
- Types in UpperCamelCase; methods and variables in lowerCamelCase.
- Keep files named after primary types (`QRCodeView.swift`, `PairingClipboard.swift`).

## Testing Guidelines
- Frameworks: Swift Testing (`@Test`) for both iOS app and CLI.
- Prefer pure function tests for data formatting/validation; avoid UI‑only tests when possible.
- Test naming: short, behavior‑focused names (`extractsPayloadFromDataProvider`).

## Commit & Pull Request Guidelines
- Commits follow Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `perf:`, optionally with scopes (e.g., `fix(cli): ...`).
- PRs should include: a clear summary, testing notes, and screenshots for UI changes.
- Link relevant issues and call out any security‑sensitive changes (QR payloads, clipboard handling).

## Gotchas & Security
- HealthKit READ permissions CANNOT be verified - Apple hides denial for privacy.
- Simulator has limited HealthKit data - test on device for real scenarios.
- CLI requires macOS 15+ for Network framework TLS features.
- All secrets in Keychain via `KeychainStore` - NEVER in config files or UserDefaults.
- All health data access MUST be logged via `AuditService`.
- QR pairing payloads are sensitive; avoid sharing raw JSON outside the local workflow.
- Ensure devices are on the same LAN and Handoff/Universal Clipboard is enabled for clipboard pairing.

## Deep Dives
- Architecture: `DOCS/learn/02-architecture.md`
- Security: `DOCS/learn/07-security.md`
- Swift 6 patterns: `DOCS/learn/03-swift6.md`
- Testing: `DOCS/learn/10-testing.md`
- CLI usage: `DOCS/learn/09-cli.md`
