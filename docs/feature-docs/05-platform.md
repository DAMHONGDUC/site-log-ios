# Platform

<dl><dd>

- Everything around the features: dev tooling, diagnostics, testing, release pipeline,
  notifications and deep links, profiling.
- Dev setup and the current CI workflow describe existing tooling. Diagnostics, release automation,
  push, and profiling sections define target work unless they say otherwise.

> Commands and snippets are complete only when labeled as runnable; configuration examples are small fragments of their surrounding files.

</dd></dl>

## Contents

<dl><dd>

| Section | Topic |
|---|---|
| [Dev setup](#b-dev-setup) | Xcode + VS Code tooling: XcodeGen, SwiftLint, format on save, hot reload, snippets |
| [09](#c-diagnostics-and-observability) | Diagnostics — upload status, integrity and cleanup, bundle, logging |
| [Testing](#d-testing-strategy) | Test layers, rules, coverage |
| [17](#e-cicd-and-testflight) | CI/CD and TestFlight |
| [18](#f-push-notifications-and-deep-links) | Push notifications and deep links |
| [19](#g-performance-profiling-with-instruments) | Performance profiling with Instruments |

---

- [Beginner terms](#a-beginner-terms)

</dd></dl>

## A. Beginner terms

<dl><dd>

- **XcodeGen:** a tool that creates the Xcode project from `project.yml`; edit the YAML source, then regenerate the project.
- **CI:** automated checks that run on a server when code changes. Example: CI builds the app and runs lint.
- **SwiftLint / swift-format:** tools that report style issues / format Swift code consistently.
- **Coverage:** the share of executable code reached by tests; high coverage alone does not prove a feature works.
- **TestFlight:** Apple's service for distributing pre-release app builds to testers.

</dd></dl>

## B. Dev setup

<dl><dd>

- Tooling for working on SiteLog in Xcode and VS Code side by side.

1. [First-time setup](#i-first-time-setup)
2. [XcodeGen](#ii-xcodegen)
3. [SwiftLint and swift-format](#iii-swiftlint-and-swift-format)
4. [Format on save in Xcode](#iv-format-on-save-in-xcode)
5. [Hot reload](#v-hot-reload)
6. [Code snippets](#vi-code-snippets)
7. [VS Code](#vii-vs-code)
8. [Rules for working in both editors](#viii-rules-for-working-in-both-editors)
9. [Troubleshooting](#ix-troubleshooting)

```mermaid
flowchart LR
    Y["project.yml"] -->|"xcodegen"| P["SiteLog.xcodeproj"]
    P --> X["Xcode"]
    P --> S["VS Code + SweetPad"]
    X --> D["DerivedData<br/>(shared)"]
    S --> D
    D --> B["buildServer.json<br/>→ sourcekit-lsp"]
```

### I. First-time setup

<dl><dd>

| Step | Action |
|---|---|
| 1 | Xcode with an iPhone simulator; `brew install xcodegen xcode-build-server swiftlint xcbeautify` |
| 2 | Optional, hot reload: [InjectionNext](https://github.com/johnno1962/InjectionNext/releases) in `/Applications` ([§B.V](#v-hot-reload)) |
| 3 | `xcodegen generate` |
| 4 | Open the repo root in VS Code; install the recommended extensions ([`.vscode/extensions.json`](../../.vscode/extensions.json)) |
| 5 | Build once (Xcode ⌘B or F5) → Command Palette → **SweetPad: Generate Build Server Config** → **Swift: Restart LSP Server** |
| 6 | Run and Debug → **Run SiteLog (simulator)** → F5 |

- Nothing in the committed `.vscode/` is tied to one Mac.
- `buildServer.json` and `.vscode/sitelog.local.json` are per machine and git-ignored.

</dd></dl>

### II. XcodeGen

<dl><dd>

- Why: [D08](00-overview.md#viii-d08--xcodegen-owns-the-xcode-project).
- `SiteLog.xcodeproj` is generated from [`project.yml`](../../project.yml); never edit the `.pbxproj` by hand.

| When | Action |
|---|---|
| After changing `project.yml` | `xcodegen` |
| After pulling a `project.yml` change | `xcodegen` |
| Adding, removing, renaming files (Xcode, VS Code, Finder, git) | Nothing: `SiteLog/`, `SiteLogTests/`, `SiteLogUITests/` are synced folders; `Packages/*` are SwiftPM packages, which pick up files on their own |
| Adding an empty folder with a `.gitkeep` | `xcodegen`, so the `.gitkeep` stays out of the build |
| After deleting a `.gitkeep` | Nothing now; the next `xcodegen` drops it from `project.pbxproj`, commit that |

- Close the project in Xcode before regenerating, or Xcode keeps the old one in memory.
- The generated `.xcodeproj` stays committed, so the repo opens without running XcodeGen first.
- Synced folders: Xcode reads the folders from disk, so `project.pbxproj` lists no files and only changes with `project.yml`. Every file in a folder belongs to that folder's target.

| `project.yml` owns | Key |
|---|---|
| Team, versions, Swift 6 concurrency flags | `settings.base` |
| Local packages (`DesignSystem`, `Core`, `DomainLayer`, `DataLayer`, `PlatformKit`) and current remote ones (`Factory`, `Inject`); planned dependencies are recorded in the relevant decision | `packages` |
| Which products each target links | `targets.<name>.dependencies` |
| App target, bundle id, iOS 18.6 minimum deployment target | `targets.SiteLog` |
| SwiftLint build phase | `targets.SiteLog.postBuildScripts` |
| Hot reload flags, Debug only | `targets.SiteLog.settings.configs.Debug` |
| Shared `SiteLog` scheme, `INJECTION_PROJECT_ROOT` | `schemes.SiteLog` |

</dd></dl>

### III. SwiftLint and swift-format

<dl><dd>

| Tool | Owns | Config |
|---|---|---|
| `swift-format` | Formatting: layout, line length, import order | [`.swift-format`](../../.swift-format) |
| SwiftLint | Correctness and style rules that don't fight the formatter | [`.swiftlint.yml`](../../.swiftlint.yml) |

**SwiftLint build phase** (`SiteLog` → Build Phases → **Run SwiftLint**, after Resources):

| Condition | Behavior |
|---|---|
| Apple Silicon | Prepends `/opt/homebrew/bin` to `PATH` |
| `swiftlint` found | Runs from the repo root; issues show as Xcode warnings |
| `swiftlint` missing | Build warning `brew install swiftlint`; build continues |
| `ENABLE_USER_SCRIPT_SANDBOXING = NO` (target only) | Lets SwiftLint read the repo; with sandboxing on: `Sandbox: swiftlint deny file-read-data` |

| `.swiftlint.yml` | Values |
|---|---|
| `excluded` | `.build`, `DerivedData`, `build`, each `Packages/<Name>/.build` |
| `disabled_rules` | `trailing_whitespace`, `line_length`, `trailing_comma` (owned by `swift-format`) |
| `opt_in_rules` | `empty_count`, `explicit_init`, `redundant_type_annotation`, `unneeded_parentheses_in_closure_argument` |

| `.swift-format` key | Value | Why |
|---|---|---|
| `lineLength` | `100` | Shared limit; SwiftLint's `line_length` is off |
| `indentation.spaces` | `4` | Xcode default |
| `respectsExistingLineBreaks` | `true` | SwiftUI modifier chains stay multi-line |
| `lineBreakBeforeEachArgument` | `true` | Fits on one line → one line; otherwise one argument per line, `)` on its own line |
| `prioritizeKeepingFunctionOutputTogether` | `true` | Wraps the arguments, keeps `) -> T {` on one line (SwiftLint `opening_brace`) |
| `multiElementCollectionTrailingCommas` | `true` | Cleaner diffs |
| `OrderedImports` | on | Imports sorted |

- Run manually: `swiftlint`.
- Regenerate format defaults: `swift format dump-configuration > .swift-format`.

</dd></dl>

### IV. Format on save in Xcode

<dl><dd>

- A Hammerspoon ⌘S hotkey, active only while Xcode is frontmost: **Editor → Structure → Format File
  with ‘swift-format’**, then **File → Save** 0.25 s later.

| Step | Action |
|---|---|
| 1 | `brew install --cask hammerspoon`; grant Accessibility on first launch |
| 2 | `cp Tools/Hammerspoon/init.lua ~/.hammerspoon/init.lua` |
| 3 | Hammerspoon menu-bar icon → **Reload Config**; enable **Launch at Login** |
| 4 | Menu item name check: focus a `.swift` file, press **⌘⌥D**, open Hammerspoon **Console**, copy the `Format File with ‘swift-format’` string; if it differs from [`Tools/Hammerspoon/init.lua`](../../Tools/Hammerspoon/init.lua), paste it into `selectMenuItem` |

| Global in `init.lua` | Role |
|---|---|
| `xcodeSave` | ⌘S: format, then save |
| `xcodeDebug` | ⌘⌥D: prints every **Editor → Structure** item to the Console |
| `xcodeWatcher` | Enables `xcodeSave` only while Xcode is active |

| Symptom | Fix |
|---|---|
| ⌘S does nothing after reloading config | Xcode was already frontmost; switch away and back |
| `selectMenuItem` fails in the Console | Console is frontmost, not Xcode; test via the hotkey |
| Format item not found after an Xcode update | ⌘⌥D again; update the string (curly quotes U+2018/U+2019) |

</dd></dl>

### V. Hot reload

<dl><dd>

- Save a `.swift` file → InjectionNext recompiles it → the running simulator app redraws, no rebuild.

| Step | Action |
|---|---|
| 1 | Download [InjectionNext](https://github.com/johnno1962/InjectionNext/releases) → `/Applications` → open (menu bar) |
| 2 | Menu bar icon → **...or Watch Project** → repo root. Quit InjectionIII if it runs |
| 3 | ⌘R once; then edit and save — the icon flashes on each injection |

| Project setting (done) | Value |
|---|---|
| `OTHER_LDFLAGS` (Debug) | `-Xlinker -interposable` |
| `EMIT_FRONTEND_COMMAND_LINES` (Debug) | `YES` |
| Scheme env `INJECTION_PROJECT_ROOT` | `$(SRCROOT)` |
| `Inject` package | 1.6.0 |

- Every view: `@ObserveInjection var inject` + `.enableInjection()` on the body.

| Symptom | Fix |
|---|---|
| `Could not connect … running standalone` | Open `InjectionNext.app`, ⌘R again |
| No hot reload from VS Code (F5) | Debug Console should show `🔥 Platform connected`; else see `.vscode/sitelog_sim.py` (`ensure_injection_next`) |
| Nothing changes on save | App built before InjectionNext watched; rebuild once |
| Change applies, view does not redraw | Missing `@ObserveInjection` or `.enableInjection()` |
| Stored property or new type changed | Not injectable; rebuild |

</dd></dl>

### VI. Code snippets

<dl><dd>

| Shortcut | Inserts | File |
|---|---|---|
| `view` | SwiftUI view with Inject hot reload | `<Name>Screen.swift` (any view) |
| `viewvm` | `@Observable` view model (`State` enum, `onAppear()`) | `<Screen>ViewModel.swift` |
| `struct` / `class` / `enum` / `protocol` | Type named after the file (`final class`) | Any |

- VS Code: [`.vscode/swift.code-snippets`](../../.vscode/swift.code-snippets), in the repo.
- Xcode: user snippets live in `~/Library/Developer/Xcode/UserData/CodeSnippets/`, per machine.
  New machine: Library (⇧⌘L) → `{}` → select the code → right-click → **Create Code Snippet**,
  completion `view` / `viewvm`, availability Top Level.
- Use: new empty file → type the shortcut → Return → Tab between placeholders; ⌃⌘E renames all uses.
- Type named after the file:
  - VS Code: type `struct` (or `public struct`) → first suggestion → name = file name.
  - Xcode: snippets cannot read the file name, so use the file templates in
    [`Tools/Xcode/Templates/SiteLog/`](../../Tools/Xcode/Templates/SiteLog/).
    Install once: `cp -R Tools/Xcode/Templates/SiteLog ~/Library/Developer/Xcode/Templates/File\ Templates/`, restart Xcode.
    Use: ⌘N → section **SiteLog** → Struct / Class / Enum / Protocol → type the file name.

</dd></dl>

### VII. VS Code

<dl><dd>

| File | Purpose |
|---|---|
| [`.vscode/settings.json`](../../.vscode/settings.json) | swift-format on save, snippets first in suggestions, 100-column ruler, SweetPad scheme, `xcodegen` autogenerate off (synced folders), Debug Console in expression mode |
| [`.vscode/launch.json`](../../.vscode/launch.json) | **Run SiteLog (simulator)** (CodeLLDB): build, run, Restart rebuilds, Stop kills the app |
| [`.vscode/sitelog_sim.py`](../../.vscode/sitelog_sim.py) | In LLDB: build, install, `simctl launch --wait-for-debugger`, attach by pid, stream app logs |
| [`.vscode/tasks.json`](../../.vscode/tasks.json) | `sitelog: build`: manual build with full output (F5 does not use it) |
| [`.vscode/swift.code-snippets`](../../.vscode/swift.code-snippets) | `view` / `viewvm` / `struct` / `class` / `enum` / `protocol` |

| Task | How |
|---|---|
| Run with debugger | **F5**; **Restart** = fresh build and launch; **⇧F5** kills the app |
| Run without debugger | SweetPad sidebar → **Build & Run** |
| App logs | **Debug Console**: every `AppLogger` line plus stdout/stderr |
| Debug Console input | Swift expression directly (`self.title`); LLDB commands with `/cmd ` (`/cmd bt`) |
| Hot reload | Save; F5 starts InjectionNext if needed; Console shows `🔥 Recompiling` → `✅ Hot reload complete` |
| New file | Create in the explorer; Xcode and the build pick it up (synced folder) |

**Simulator choice (F5), in order:**

1. `SITELOG_SIMULATOR` env var, or `.vscode/sitelog.local.json`: `{ "simulator": "iPhone 17 Pro Max" }`.
2. A booted iPhone simulator, else the iPhone on the newest iOS (booted on demand).

**F5 opens the Debug Console at once** (optional, user keybindings — VS Code has no per-workspace
keybindings): Command Palette → **Preferences: Open Keyboard Shortcuts (JSON)**:

```jsonc
{
  "key": "f5",
  "command": "runCommands",
  "args": { "commands": ["workbench.debug.action.focusRepl", "workbench.action.debug.start"] },
  "when": "!inDebugMode"
}
```

</dd></dl>

### VIII. Rules for working in both editors

<dl><dd>

| Rule | Why |
|---|---|
| Build in one editor at a time | Both write the same DerivedData; parallel builds lock its database |
| Config changes go through `project.yml` | `xcodegen` overwrites the Xcode UI |
| After `xcodegen`, let Xcode reload (**Revert**) | Reads the new `project.pbxproj` from disk |
| Previews, Instruments, signing: Xcode | No VS Code equivalent |
| Both editors format with `.swift-format` | Xcode via Hammerspoon ([§B.IV](#iv-format-on-save-in-xcode)) |

</dd></dl>

### IX. Troubleshooting

<dl><dd>

| Symptom | Fix |
|---|---|
| Xcode stuck: stale index, package resolution loops, odd build errors | `make reset-xcode` (DerivedData, `build/`, package caches, regenerate, reopen); `make deep-reset-xcode` also clears the global SwiftPM cache |
| "No such module" / no completion in VS Code | Build once, regenerate build server config, restart LSP |
| New file not visible in Xcode | It must sit inside `SiteLog/`, `SiteLogTests/` or `SiteLogUITests/` |
| `Multiple commands produce … .gitkeep` | A new `.gitkeep` is not excluded yet: `xcodegen generate` |
| No app logs in the Debug Console | Check for `sitelog_launch failed`; logs come only from `AppLogger` (subsystem `app.dd.site.log`) |
| `Build failed` / `sitelog_launch failed` | Lines above say why (compiler error, unknown simulator name, install error) |
| `install timed out` | An older SiteLog is held by another debugger session; stop it, F5 |
| SweetPad picks the wrong scheme | `.vscode/settings.json` → `sweetpad.build.scheme` |
| Why not SweetPad's attach | Its Restart started the binary outside the simulator (`EXC_BREAKPOINT` in `BKSDisplayServicesStart`); pid-by-name raced the relaunch. `simctl` launch + attach by pid avoids both |

---

</dd></dl>

</dd></dl>

## C. Diagnostics and observability

<dl><dd>

- Module: `SiteLog/Presentation/Diagnostics`

**Goal:** users answer "where are my photos?" themselves; one exported file is enough for a developer
to diagnose; cleanup can never delete anything not yet uploaded.

### I. Upload status screen

<dl><dd>

```text
Session 05 Sep — Ánh Dương Tower
████████████░░░░  187/243 files · 1.8 GB / 2.4 GB · ~6 min remaining
⚠ 4 waiting: Waiting for WiFi (3) · Waiting for a new upload link (1)
✕ 2 failed — [Retry]
```

- **Waiting is never red** — `waitingForNetwork` and `waitingForURL` are normal.
- Plain-language reasons, never enum names; "Will upload when the device is idle" when the OS holds
  tasks; estimates from the trailing `throughputWindow`.
- A closed realtime channel is not an error, only slower.

</dd></dl>

### II. Integrity checks and cleanup

<dl><dd>

| Check | Detects |
|---|---|
| Record with no file / file with no record | Lost media / orphan from a crash |
| Recomputed hash ≠ `sha256` (originals only) | Corruption or substitution |
| Audit chain HMAC | Tampered log |
| Temp part with no job; `uploading` with no task | Garbage; stuck job → reset to `pending` |
| Derived image with no source | Stale stamped copy |

- Default: random sample of `integritySampleSize`; background "verify everything" on demand.

**Cleanup**

- **Only `synced` files are eligible**, even with a full disk.
- Numbers first: "Delete 156 uploaded files, freeing 1.4 GB. 12 not yet uploaded will be kept."
- Temp parts, prebuffer, tiles, derived images: a separate "reclaimable" line.
- Every cleanup writes an audit entry.

</dd></dl>

### III. Diagnostic bundle and status flags

<dl><dd>

- `diagnostic-<date>.zip`: `device.json`, `permissions.json`, `upload-state.json` (no URLs),
  `integrity.json`, `logs.ndjson` (24 h).
- **Redact on write:** strip URLs, tokens, emails, user text, GPS; keep ids, enums, counters, status codes.

| Red flag | Condition |
|---|---|
| Permission | Camera, mic, location or Bluetooth denied |
| Disk | Free space below `minFreeDiskBytes` |
| Thermal | `.serious` or worse |
| Battery | Below `lowBatteryThreshold` with pending uploads |
| Network | Offline with pending jobs |
| Audit | Chain verification failed |
| Sync | Metadata sync older than `staleSyncThreshold` |

</dd></dl>

### IV. App-wide logging

<dl><dd>

- `os.Logger`, subsystem `app.dd.site.log`, category per module (`capture`, `upload`, `report`,
  `plans`, `devicelink`, `sync`, `security`).
- Every action logs with data, successes included; every `catch` logs `String(reflecting:)`; no
  `print` (CI greps for it).
- Firebase Crashlytics initializes first; non-fatals via `Crashlytics.crashlytics().record(error:)`
  with the same structured data ([D07](00-overview.md#vii-d07--firebase-crashlytics)).

```swift
enum DiagnosticsConstants {
    static let throughputWindow: TimeInterval = 60
    static let integritySampleSize: Int = 50
    static let logRetentionHours: Int = 24
    static let staleSyncThreshold: TimeInterval = 86_400
    static let lowBatteryThreshold: Float = 0.20
}
```

**Done**

- All seven integrity conditions detected
- The bundle has no URL, token, email, text or coordinate
- Cleanup with 12 `pending` files deletes none of them

**Tests**

- Detectors on a fake filesystem
- Cleanup never touches `pending`/`failed`
- Redacted bundle equals the expected text
- Estimates never `NaN` or negative
- Flags at 7 boundaries
- `uploading` without task resets

---

</dd></dl>

</dd></dl>

## D. Testing strategy

<dl><dd>

- Libraries and why: [D06](00-overview.md#vi-d06--test-libraries).
- Per-feature test lists live in each spec's **Tests** block; this section sets the rules.

| Layer | Target | Tool | What |
|---|---|---|---|
| Domain | `Packages/DomainLayer/Tests/DomainLayerTests` | Swift Testing | Planned: use cases and pure domain services; no device, no frameworks |
| Core | `Packages/Core/Tests/CoreTests` | Swift Testing | Clock, logger helpers |
| Data | `Packages/DataLayer/Tests/DataLayerTests` | Swift Testing | Planned: mappers and repository implementations |
| Data sources | `Packages/DataLayer/Tests/DataLayerTests/DataSources/<Name>` | Swift Testing | Planned: persistence and Keychain data sources |
| PlatformKit | `Packages/PlatformKit/Tests/PlatformKitTests/<Name>` | Swift Testing | Planned: upload state machine, realtime decoding, report layout, Bluetooth parsing |
| DesignSystem | `Packages/DesignSystem/Tests` | Swift Testing | Tokens (hex decoding) |
| Presentation | `SiteLogTests/Presentation` | Swift Testing | Planned: view models built on test doubles in `SiteLogTests/Doubles/` through `init`, no container |
| Screens | `SiteLogTests/Snapshots` | swift-snapshot-testing | Optional, last (F18 step 10): each screen light, dark, `accessibility3` |
| Flows | `SiteLogUITests` | XCUITest | Planned: smoke paths only, unlock → projects → capture → report |
| Backend | [site-log-be](https://github.com/DAMHONGDUC/site-log-be) `test/` | vitest | Its own CI; run next to the app: [03-backend §L](03-backend.md#l-testing-against-a-local-backend) |

**Rules**

1. Scoped: a change runs the tests of the folder it touched plus `DomainLayer` (`-only-testing:`), not the full suite.
2. No real network, clock, camera or Bluetooth in unit tests; inject `AppClock`, `UploadTransport`,
   `CaptureSessionControlling`, `RandomNumberGenerator`.
3. View model tests pass test doubles through `init`; a test that overrides a Factory registration runs inside `@Suite(.container)`, so it never leaks.
4. A bug fix lands with the test that would have caught it.
5. Snapshot tests are optional and come last (F18 step 10). If added, references are recorded on one
   pinned simulator (iPhone 17 Pro, iOS 26.4) and re-recorded only in a commit that says why.

| Coverage scope | Line coverage |
|---|---|
| `DomainLayer` | ≥ 90% |
| `UploadKit`, sync engine | ≥ 85% |
| `DataLayer` | ≥ 70% |
| View models | ≥ 70% |
| Views | No line target |

- Coverage values above are future targets. Fastlane enables coverage collection for current test
  runs, but coverage thresholds and automatic per-folder failure checks are not configured yet.

---

</dd></dl>

## E. CI/CD and TestFlight

<dl><dd>

- Current CI is defined in [`.github/workflows/pr-checks.yml`](../../.github/workflows/pr-checks.yml).
- `fastlane/Fastfile` currently contains one lane: `test`.

### I. Current workflow

<dl><dd>

| Trigger | Runner | Work |
|---|---|---|
| Pull request or push to `main` | Ubuntu | Import and `print` guards, Gitleaks, strict SwiftLint |
| After guards and lint pass | Self-hosted macOS | `Tools/CI/build-strict.sh`, then `bundle exec fastlane test` |

| `test` lane | Detail |
|---|---|
| Steps | Generate the Xcode project → test `DesignSystem` and `Core` → app unit tests in `SiteLogTests` |
| Coverage | Collected; no threshold |
| Not covered | UI tests; no nightly or TestFlight workflow yet |

</dd></dl>

### II. Planned release workflow

<dl><dd>

- Add a protected TestFlight environment and a release lane when signing credentials and release
  steps are ready. Store credentials in CI secrets and remove temporary credential files after use.
- Keep App Store review submission manual.
- Update this section only after a workflow exists and its run confirms the behavior. Do not treat a
  tag, nightly run, coverage gate, or release lane as available before then.

</dd></dl>

</dd></dl>

## F. Push notifications and deep links

<dl><dd>

- Modules: `SiteLog/Presentation/Notifications`, `SiteLog/Presentation/DeepLinks`

**Goal:** a notification tap or a `sitelog://` URL opens the exact session or issue through one
shared `DeepLink` type; a link during cold launch is not lost.

- Out: rich notifications, universal links, silent push as an upload trigger.

- Format `sitelog://<route>/<id>` (`session/42`, `issue/7`); wrong scheme, unknown route or missing
  id is ignored and logged. The parser is pure; ids are opaque data.
- Delivery: Firebase Cloud Messaging → APNs ([D21](00-overview.md#xxi-d21--firebase-cloud-messaging-for-push)); the APNs key is uploaded to the Firebase project, never shipped.
- Payload (FCM, `platform: "ios"`): `notification` (title, body) + data `deepLink` (`sitelog://session/<id>`), `account` (uid hash — ignore it when it is not the signed-in user); a destination only,
  state comes from the local store. Routes: `session`, `issue`, `project` (opens that project; with `kind: dueSoon` its Issues filtered to due tomorrow).
- Kinds (`uploadsVerified`, `issueAssigned`, `issueRechecked`, `dueSoon`, `access`; [site-log-be 01-api §J](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-docs/01-api.md#j-devices)): You → Notifications (N4) has one switch per kind; the chosen list is sent as `kinds` with `POST /devices`, so each device keeps its own choices. F16 ships only `uploadsVerified` (one switch); the other kinds and `kinds` arrive with F19.
- Authorization is requested on first launch, right after sign-in or Continue offline: the N1 screen explains why, then the system prompt (N2). iOS shows that prompt only once; after a denial, You → Notifications (N4) shows "Off" and opens iOS Settings.
- Token: APNs token → `Messaging.messaging().apnsToken`; the FCM token from `MessagingDelegate` goes to `POST /devices`, logged truncated, re-sent when it changes.
- Routing: `URL / push → parser → router (pending) → tab + <Feature>Route pushed on that tab’s NavigationCoordinator` (D19). The router
  **holds** the destination until a view consumes it (cold launch), consuming clears it, and a deleted
  target lands on a safe screen.
- Setup: `FirebaseMessaging` product, Push capability, `aps-environment`, `sitelog` URL scheme,
  `remote-notification` background mode and `FirebaseAppDelegateProxyEnabled = NO` in `project.yml`. Simulator: `xcrun simctl push booted app.dd.site.log
  payload.json`, `xcrun simctl openurl booted sitelog://session/42`.

**Risks**

- Crafted ids from other apps are data, re-checked at the destination
- Pushes for another account are ignored
- The app works fully with push denied

**Done**

- Links open from Safari and `simctl`
- A tap opens the target when killed, backgrounded or foregrounded
- Garbage is ignored without a crash

**Tests**

- Parser routes and rejections
- Payload with/without `deepLink`
- Router holds until consumed
- Cold-launch link survives (UI test)

---

</dd></dl>

## G. Performance profiling with Instruments

<dl><dd>

- Tooling only; signposts live next to the code they measure.

**Goal:** know the real cost of the upload queue, the socket and capture before testers do.

- Every performance claim has a measurement behind it.
- Always a real device, Release build.

| Question | Template |
|---|---|
| Slow or janky | Time Profiler |
| Memory growth, retain cycles | Allocations, Leaks |
| A SwiftUI view re-renders too often | SwiftUI |
| Slow or duplicated requests | Network |
| Battery cost of socket / upload | Energy Log |
| Time inside our own code | os_signpost / Points of Interest |

- Signposts: subsystem `app.dd.site.log`; intervals `Connection`/`Message` (Realtime),
  `UploadPart`/`Reconcile` (Upload), `Capture`/`HashFile`/`Thumbnail` (Capture).
- Signpost metadata: sizes and counts only; they stay in Release.

| # | Scenario | Budget |
|---|---|---|
| 1 | Queue 243 files | Flat memory, no growth linear in file count |
| 2 | 30-minute upload | No "High" energy impact in the foreground |
| 3 | Socket open 10 minutes | `Message` in microseconds; no wake-ups beyond ping |
| 4 | Burst of 20 photos | No dropped frames |
| 5 | Session with 243 rows | No re-renders on unrelated updates |

- Profile before optimizing; justify a change with a before/after trace.
- Save traces for failed budgets; record device and OS with every result.
- Scenarios run on device before each TestFlight build.

</dd></dl>
