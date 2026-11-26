# F16 — Push and deep links

<dl><dd>

- Sprint [S8](README.md) · 14h · skeleton guide — full code is added when this feature starts.
- Code in this guide is a teaching example. Check current source and follow [F00 localization rules](../S0-foundation-access/F00-foundation.md#j-user-facing-text-and-localization) before applying it.

</dd></dl>

## Contents

<dl><dd>

1. [Overview](#a-overview)
2. [Target structure](#b-target-structure)
3. [1. Contract — push payload and device token](#c-contract--push-payload-and-device-token)
4. [2. Domain — deep link parser](#d-domain--deep-link-parser)
5. [3. Fake data — token data source in memory](#e-fake-data--token-data-source-in-memory)
6. [4. View models — permission and settings](#f-view-models--permission-and-settings)
7. [5. Local — push registration and routing](#g-local--push-registration-and-routing)
8. [6. Backend — in site-log-be](#h-backend--in-site-log-be)
9. [7. Sync — token to the backend](#i-sync--token-to-the-backend)
10. [Tests (after the feature works)](#j-tests-after-the-feature-works)
11. [Feature done](#k-feature-done)

</dd></dl>

## A. Overview

<dl><dd>

- **Goal:** a push carries only a destination; `sitelog://<route>/<id>` is parsed once and routed, even after a cold launch; the app works fully with push denied.
- **Demo — offline:** `xcrun simctl openurl booted sitelog://session/42` opens the session; push denied changes nothing else.
- **Demo — signed in:** a verified upload sends a push through Firebase Cloud Messaging; tapping it opens the session.
- **Why FCM:** [D21](../../feature-docs/00-overview.md#xxi-d21--firebase-cloud-messaging-for-push).
- **Spec:** [18 Push and deep links](../../feature-docs/05-platform.md#f-push-notifications-and-deep-links)
- **Starts from:** F15 (worker events) and the skeleton `Notifications/`, `DeepLinks/`.
- **Steps:** [How every feature runs](../README.md#b-how-every-feature-runs).
- **File tags:** <b class="tag-new">New</b> create the file · <b class="tag-edit">Edit</b> change only the part shown · <b class="tag-replace">Replace</b> overwrite the whole file.

| Step | Layer | Hours | Status | What |
|---|---|---|---|---|
| [1](#c-contract--push-payload-and-device-token) | Contract | 1h | not start | Payload with `deepLink`; `POST /devices` with the FCM token |
| [2](#d-domain--deep-link-parser) | Domain | 1h | not start | Pure `DeepLink` parser |
| [3](#e-fake-data--token-data-source-in-memory) | Fake data | 1h | not start | Real `PushRepositoryImpl` over an in-memory token data source |
| [4](#f-view-models--permission-and-settings) | View models | 2h | not start | Permission moment (N1, N2), Notifications screen (N4) |
| [5](#g-local--push-registration-and-routing) | Local | 4h | not start | Push capability, `FirebaseMessaging` token, URL scheme, router |
| [6](#h-backend--in-site-log-be) | Backend | 3h | not start | site-log-be F16: `POST /devices`, FCM send |
| [7](#i-sync--token-to-the-backend) | Sync | 2h | not start | Token registered through `HTTPClient` |

```mermaid
flowchart LR
    FCM["FCM → APNs"] --> Delegate["AppDelegate"] --> Parse["DeepLink parser"]
    Safari["sitelog:// link"] --> Parse
    Parse --> Router["DeepLinkRouter<br/>holds until consumed"] --> Screen["target screen"]
    Token["FCM token<br/>MessagingDelegate"] --> Repo["PushRepositoryImpl"] --> DS["PushRemoteDataSourceImpl"] --> BE["POST /devices"]
```

</dd></dl>

## B. Target structure

<dl><dd>

```text
Packages/
├── DomainLayer/Sources/DomainLayer/Entities/DeepLinks/DeepLink.swift     # 2: pure parser
├── DomainLayer/Sources/DomainLayer/Repositories/PushRepository.swift     # 2
├── DataLayer/Sources/DataLayer/
│   ├── Models/Remote/DeviceTokenDTO.swift                                # 1
│   ├── Repositories/PushRepositoryImpl.swift                             # 3: real from the start
│   └── DataSources/Remote/Push/PushRemoteDataSource(+Impl)               # 3: in memory · 7: HTTPClient
└── PlatformKit/Sources/PlatformKit/Push/                                 # 5: permission, APNs registration, FCM token
SiteLog/
├── App/AppDelegate.swift                                                 # 5: APNs token → Messaging
└── Presentation/Notifications/, DeepLinks/DeepLinkRouter.swift           # 4–5
```

</dd></dl>

## C. Contract — push payload and device token

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** what a push may carry and how the app tells the backend where to send it.

| Shape | Fields |
|---|---|
| Push payload | `aps` alert, `deepLink` (`sitelog://session/<id>`), `account` (hashed uid) — no names, no coordinates |
| `POST /devices` | `token` (FCM registration token), `platform: "ios"` |

```mermaid
flowchart LR
    Payload["push payload"] --> Link["deepLink only"]
    Token["DeviceTokenDTO"] --> Devices["POST /devices"]
```

- **Check:** a push for another account is ignored by the app.

</dd></dl>

</dd></dl>

## D. Domain — deep link parser

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** one pure parser; ids are opaque data.

| Action | File | Holds |
|---|---|---|
| <b class="tag-new">New</b> | `Entities/DeepLinks/DeepLink.swift` | `sitelog://<route>/<id>` → route enum; unknown → `nil` |
| <b class="tag-new">New</b> | `Repositories/PushRepository.swift` | Register token, permission status |

```mermaid
flowchart LR
    URL["sitelog://session/42"] --> Parser["DeepLink(url:)"] --> Route[".session(id)"]
    Bad["sitelog://??"] --> Parser --> Nil["nil"]
```

- **Check:** routes and rejections are unit-testable without the app.

</dd></dl>

</dd></dl>

## E. Fake data — token data source in memory

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** the real repository over a data source that keeps the token in memory.

| Action | File | Holds |
|---|---|---|
| <b class="tag-new">New</b> | `DataSources/Remote/Push/PushRemoteDataSource.swift` + `Impl` | Stores the last token in memory |
| <b class="tag-new">New</b> | `Repositories/PushRepositoryImpl.swift` | Real: dedupes, logs the token truncated |

```mermaid
flowchart LR
    Repo["PushRepositoryImpl<br/>real"] --> DS["token in memory"]
```

- **Check:** the same token twice is sent once.

</dd></dl>

</dd></dl>

## F. View models — permission and settings

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** ask on first launch, right after sign-in or Continue offline (N1, then the system prompt N2); You → Notifications (N4): permission state and one switch per push kind, sent as `kinds` with `POST /devices`.

| Action | Skeleton folder | View model work |
|---|---|---|
| <b class="tag-new">New</b> view model · <b class="tag-edit">Edit</b> view | `Presentation/Notifications/` | Explain the benefit, then the system prompt |
| <b class="tag-edit">Edit</b> view model | `Presentation/Settings/SettingsHome/` | Notifications row ("4 of 5 on") → N4 |

```mermaid
flowchart LR
    Moment["first launch, after sign-in"] --> Explain["N1 why"] --> Prompt["N2 system prompt"]
```

- **Check:** denied → everything still works.

</dd></dl>

</dd></dl>

## G. Local — push registration and routing

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** the capability, the token, the URL scheme and a router that holds the destination until a view takes it.

| Action | File | Holds |
|---|---|---|
| <b class="tag-edit">Edit</b> | `project.yml` | `FirebaseMessaging` product, Push capability, `aps-environment`, `remote-notification` mode, `sitelog` URL scheme, `FirebaseAppDelegateProxyEnabled = NO` |
| <b class="tag-new">New</b> | `PlatformKit/Push/` | Permission, APNs registration, FCM token stream (`MessagingDelegate`) |
| <b class="tag-edit">Edit</b> | `App/AppDelegate.swift` | APNs token → `Messaging.messaging().apnsToken`; FCM token → `PushRepository`, re-sent on refresh |
| <b class="tag-new">New</b> | `Presentation/DeepLinks/DeepLinkRouter.swift` | Holds the destination until consumed; a deleted target lands on a safe screen |

```mermaid
sequenceDiagram
    participant iOS
    participant App as AppDelegate
    participant R as DeepLinkRouter
    participant V as screen
    iOS->>App: open URL (cold launch)
    App->>R: hold .session(42)
    Note over R: startup, unlock
    V->>R: consume
    R-->>V: .session(42)
```

- **Check:** `xcrun simctl push booted app.dd.site.log payload.json` and `xcrun simctl openurl booted sitelog://session/42` both land on the session.

</dd></dl>

</dd></dl>

## H. Backend — in site-log-be

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** the app registers its FCM token; the server pushes through FCM once when a session is fully verified.
- **Built in:** [F16 Push](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-guide/S8-realtime-push/F16-push.md) — same sprint, separate repository; nothing to write in this repo.
- **API this feature uses:** [§10 Push registration](../../feature-docs/03-backend.md#j-push-registration).
- **Run it locally:** [local testing with iOS](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-guide/local-testing-with-ios.md).

| Backend piece | The app | Check from the app |
|---|---|---|
| `POST /devices`, `DELETE /devices/:token` | Register the FCM token after sign-in and on refresh; remove on sign-out | Row exists for the token |
| APNs key in the `sitelog-dev` Firebase project | Nothing in the app; FCM uses it to reach APNs | A push arrives on the device |
| Push: alert, `deepLink`, `account` | Route `sitelog://session/<id>`; ignore a foreign `account` | Tap opens the session, even from a cold launch |

```mermaid
sequenceDiagram
    participant App
    participant API as site-log-be
    participant FCM as FCM → APNs
    App->>API: POST /devices {token: "fX3k…:APA91b…", platform: "ios"}
    API->>FCM: messaging.send (session 42 verified)
    FCM-->>App: notification → sitelog://session/42
```

- **Check:** an iPhone (or an Apple silicon simulator) gets "Uploads verified" and opens the session.

</dd></dl>

</dd></dl>

## I. Sync — token to the backend

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** `PushRemoteDataSourceImpl` keeps its type; inside it calls `POST /devices` through `HTTPClient`.

| Action | File | Holds |
|---|---|---|
| <b class="tag-replace">Replace</b> | `DataSources/Remote/Push/PushRemoteDataSourceImpl.swift` | `POST /devices` |
| <b class="tag-edit">Edit</b> | `App/DI/DataSourcesDI.swift` | Pass `HTTPClient`; registered type stays |

```mermaid
flowchart LR
    Repo["PushRepositoryImpl<br/>unchanged"] --> DS["PushRemoteDataSourceImpl"] --> HTTP["HTTPClient"] --> BE["/devices"]
```

- **Check:** a real device push arrives from staging.

</dd></dl>

</dd></dl>

## J. Tests (after the feature works)

<dl><dd>

**2. Domain**

- Parser routes and rejections

**4. View models**

- Permission view model

**5. Local**

- Payload with / without `deepLink`
- Push for another account ignored
- Router holds until consumed
- Cold-launch link survives (UI test)

</dd></dl>

## K. Feature done

<dl><dd>

| Check | How |
|---|---|
| Demo | Push opens the target; deep link from Safari |
| Tests | `bundle exec fastlane test` and `npm test` green |
| Roadmap | F16 steps ticked |

</dd></dl>
