# F06 — Upload (single PUT)

<dl><dd>

- Sprint [S3](README.md) · 36h · skeleton guide — full code is added when this feature starts.
- Code in this guide is a teaching example. Check current source and follow [F00 localization rules](../S0-foundation-access/F00-foundation.md#j-user-facing-text-and-localization) before applying it.

</dd></dl>

## Contents

<dl><dd>

1. [Overview](#a-overview)
2. [Target structure](#b-target-structure)
3. [1. Contract — begin and complete](#c-contract--begin-and-complete)
4. [2. Domain — UploadKit API and job types](#d-domain--uploadkit-api-and-job-types)
5. [3. Fake data — upload store in memory](#e-fake-data--upload-store-in-memory)
6. [4. View models — wire the Sync tab](#f-view-models--wire-the-sync-tab)
7. [5. Local — upload store on SwiftData](#g-local--upload-store-on-swiftdata)
8. [6. Backend — in site-log-be](#h-backend--in-site-log-be)
9. [7. Sync — background single PUT](#i-sync--background-single-put)
10. [Tests (after the feature works)](#j-tests-after-the-feature-works)
11. [Feature done](#k-feature-done)

</dd></dl>

## A. Overview

<dl><dd>

- **Goal:** files under 5 MiB reach storage through a background `URLSession`, survive suspension, and get a server-confirmed hash. Large files and resume are F07.
- **Demo — offline:** airplane mode → captures wait on the Sync tab with a plain reason; nothing is red.
- **Demo — signed in:** network back → photos upload; kill the app mid-way → they still finish; the server's hash matches.
- **Spec:** [04 Upload engine](../../feature-docs/02-upload-sync.md#b-upload-engine), [03-backend §G](../../feature-docs/03-backend.md#g-uploads)
- **Starts from:** F02 (`HTTPClient`, token) and F05 (hashed media files).
- **Steps:** [How every feature runs](../README.md#b-how-every-feature-runs). Upload talks to its own endpoints, so step 7 swaps the transport, not a sync table.
- **File tags:** <b class="tag-new">New</b> create the file · <b class="tag-edit">Edit</b> change only the part shown · <b class="tag-replace">Replace</b> overwrite the whole file.

| Step | Layer | Hours | Status | What |
|---|---|---|---|---|
| [1](#c-contract--begin-and-complete) | Contract | 1h | not start | `POST /uploads`, `POST /uploads/:id/complete` DTOs |
| [2](#d-domain--uploadkit-api-and-job-types) | Domain | 1h | not start | UploadKit job, states, `UploadStore` protocol |
| [3](#e-fake-data--upload-store-in-memory) | Fake data | 2h | not start | `UploadStoreImpl` in memory; real `UploadRepositoryImpl` |
| [4](#f-view-models--wire-the-sync-tab) | View models | 6h | not start | Sync tab, today's files |
| [5](#g-local--upload-store-on-swiftdata) | Local | 4h | not start | Upload store on SwiftData |
| [6](#h-backend--in-site-log-be) | Backend | 8h | not start | site-log-be F06: begin, `complete`, abort, media URLs |
| [7](#i-sync--background-single-put) | Sync | 14h | not start | Background session, state machine, backoff |

```mermaid
flowchart LR
    Tab["Sync tab"] --> Repo["UploadRepositoryImpl"]
    Repo --> Store["UploadStoreImpl<br/>memory → SwiftData"]
    Repo --> Kit["UploadCoordinator<br/>PlatformKit/UploadKit"]
    Kit -->|"begin · complete"| BE["Backend"]
    Kit -->|"PUT bytes"| S3[("S3")]
```

</dd></dl>

## B. Target structure

<dl><dd>

```text
Packages/PlatformKit/Sources/PlatformKit/UploadKit/                       # uses nothing from the rest of the app
├── UploadStore.swift, UploadJobRecord.swift                              # 2
├── UploadStateMachine.swift                                              # 7
├── UploadCoordinator.swift (actor), BackgroundSessionDelegate.swift      # 7
└── PresignedURLProvider.swift                                            # 7
Packages/DataLayer/Sources/DataLayer/
├── Models/Remote/UploadBeginDTO.swift, UploadCompleteDTO.swift           # 1
├── DataSources/Local/Persistence/UploadStoreImpl.swift                   # 3: in memory · 5: SwiftData
└── Repositories/UploadRepositoryImpl.swift                               # 3: real from the start
SiteLog/
├── App/AppDelegate.swift                                                 # 7: handleEventsForBackgroundURLSession
└── Presentation/Uploads/UploadStatus/, UploadFiles/                      # 4
```

</dd></dl>

## C. Contract — begin and complete

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** control calls are tiny JSON; bytes never pass through the backend.

| Call | Request | Response |
|---|---|---|
| `POST /uploads` | `sessionId`, `captureId`, `sha256`, `byteSize`, `contentType` | `single` plan: one presigned PUT URL (multipart is F07) |
| `POST /uploads/:id/complete` | ETag | `remoteKey`, `verificationCode` — same body on every repeat |

```mermaid
sequenceDiagram
    participant App
    participant BE as Backend
    participant S3
    App->>BE: POST /uploads
    BE-->>App: single PUT URL (1 h)
    App->>S3: PUT bytes
    App->>BE: POST /complete
    BE->>S3: HeadObject
    BE-->>App: remoteKey + code
```

- **Check:** the single-PUT threshold (5 MiB) is one config value on both sides.

</dd></dl>

</dd></dl>

## D. Domain — UploadKit API and job types

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** UploadKit's public API — a job record, its states, the store protocol — in PlatformKit, knowing nothing about SiteLog.
- **Spec:** [04.1](../../feature-docs/02-upload-sync.md#i-boundary)

| Action | File | Holds |
|---|---|---|
| <b class="tag-new">New</b> | `UploadKit/UploadStore.swift` | Protocol from spec 04.1 |
| <b class="tag-new">New</b> | `UploadKit/UploadJobRecord.swift` | Job, part, state enums |
| <b class="tag-new">New</b> | `DomainLayer/Repositories/UploadRepository.swift` | Enqueue a capture, status per file, retry |

```mermaid
flowchart LR
    Domain["UploadRepository<br/>Domain"] -.-> Data["UploadRepositoryImpl<br/>DataLayer"]
    Data --> Kit["UploadKit<br/>PlatformKit"]
```

- **Check:** nothing in `UploadKit/` imports another folder.

</dd></dl>

</dd></dl>

## E. Fake data — upload store in memory

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** the real `UploadRepositoryImpl`; its store data source keeps jobs in memory and, until step 7, marks each job done after a second.

| Action | File | Holds |
|---|---|---|
| <b class="tag-new">New</b> | `DataSources/Local/Persistence/UploadStoreImpl.swift` | The store, values in memory until step 5 |
| <b class="tag-new">New</b> | `Repositories/UploadRepositoryImpl.swift` | Real: maps jobs to Domain, `catch` → `Result`, logs |
| <b class="tag-new">New</b> | `PlatformKit/Tests/PlatformKitTests/Doubles/InMemoryUploadStore.swift` | Test double for the state machine tests; test target only |
| <b class="tag-edit">Edit</b> | `App/DI/DataSourcesDI.swift`, `RepositoriesDI.swift`, `UseCasesDI.swift` | Register once |

```mermaid
flowchart LR
    Repo["UploadRepositoryImpl<br/>real"] --> Store["UploadStoreImpl<br/>in memory, done after 1 s"]
```

- **Check:** captures appear on the Sync tab and turn “done” one by one.

</dd></dl>

</dd></dl>

## F. View models — wire the Sync tab

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** one big figure, plain waiting reasons, failed files with Retry.

| Action | Skeleton folder | View model work |
|---|---|---|
| <b class="tag-new">New</b> view model · <b class="tag-edit">Edit</b> view | `Presentation/Uploads/UploadStatus/` | U1: big figure, waiting reasons, failed + Retry, Wi-Fi only |
| <b class="tag-new">New</b> view model · <b class="tag-edit">Edit</b> view | `Presentation/Uploads/UploadFiles/` | U2: today's files with state |

```mermaid
flowchart LR
    U1["U1 Sync tab"] --> VM["UploadStatusViewModel"] --> UC["upload use cases"]
    U1 --> U2["U2 files"]
```

- **Check:** “Waiting” uses `DSStatusMarker(.waiting)` — never red; estimates never NaN or negative.

</dd></dl>

</dd></dl>

## G. Local — upload store on SwiftData

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** `UploadStoreImpl` keeps its type; jobs survive relaunch.

| Action | File | Holds |
|---|---|---|
| <b class="tag-replace">Replace</b> | `DataSources/Local/Persistence/UploadStoreImpl.swift` | Same type, now SwiftData; lookup by `taskDescription = "jobID#part"` |

```mermaid
flowchart LR
    Kit["UploadCoordinator"] --> Store["UploadStoreImpl"] --> SD[("SwiftData")]
```

- **Check:** kill with 10 files waiting → relaunch → 10 waiting.

</dd></dl>

</dd></dl>

## H. Backend — in site-log-be

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** files go straight to S3 with presigned URLs; `complete` returns a verification code and can be retried safely.
- **Built in:** [F06 Upload](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-guide/S3-capture-upload/F06-upload.md) — same sprint, separate repository; nothing to write in this repo.
- **API this feature uses:** [§G Uploads](../../feature-docs/03-backend.md#g-uploads).
- **Run it locally:** [local testing with iOS](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-guide/local-testing-with-ios.md).

| Backend piece | The app | Check from the app |
|---|---|---|
| `POST /uploads` | `PresignedURLProvider` begins with key, size, type, hash | Answer `mode: single` with a URL |
| Presigned `PUT` to S3 | Background upload with `Content-Type` = the type sent | S3 `200` |
| `POST /uploads/:id/complete` | Retries until `200`; stores `remoteKey` and `verificationCode` | The code appears under the photo |
| `DELETE /uploads/:id`, `POST /media/urls` | Cancel; show remote photos on a second device | The photo opens on device B |

```mermaid
sequenceDiagram
    participant App
    participant API as site-log-be
    participant S3
    App->>API: POST /uploads
    API-->>App: uploadId, url
    App->>S3: PUT bytes
    App->>API: complete
    API-->>App: remoteKey, verificationCode
```

- **Check:** a photo taken on a phone signed in to staging lands in the staging bucket and shows "registered {code}".

</dd></dl>

</dd></dl>

## I. Sync — background single PUT

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** the coordinator's transport becomes a background `URLSession`; a pure state machine decides every retry. Split into tasks: session · state machine · backoff.
- **Spec:** [04.3](../../feature-docs/02-upload-sync.md#iii-ios-background-constraints), [04.4](../../feature-docs/02-upload-sync.md#iv-state-machine)

| Action | File | Holds |
|---|---|---|
| <b class="tag-new">New</b> | `UploadKit/BackgroundSessionDelegate.swift` | Session delegate |
| <b class="tag-new">New</b> | `UploadKit/UploadCoordinator.swift` | Actor, the only executor of effects |
| <b class="tag-new">New</b> | `UploadKit/UploadStateMachine.swift` | Events → (state, effects); no I/O |
| <b class="tag-new">New</b> | `UploadKit/PresignedURLProvider.swift` | Begin and complete through `HTTPClient` |
| <b class="tag-edit">Edit</b> | `App/AppDelegate.swift`, `App/DI/PlatformDI.swift` | `handleEventsForBackgroundURLSession`; register the coordinator |

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> uploading: URL ready
    uploading --> completing: 200 + ETag
    completing --> done: remoteKey
    uploading --> waiting: offline / 401 / 403
    waiting --> pending: network back
    uploading --> retrying: 5xx
    retrying --> pending: backoff
```

- **Check:** a real device uploads 20 photos with the screen locked; the repository did not change.

</dd></dl>

#### 2. Steps

<dl><dd>

1. `isDiscretionary = false`, `sessionSendsLaunchEvents = true`; enqueue the first batch in the foreground.
2. 401/403 and offline consume no retry budget.
3. Delay `min(2s × 2^n, 300s) × jitter`, max 5 attempts; inject the RNG.

</dd></dl>

</dd></dl>

## J. Tests (after the feature works)

<dl><dd>

**3. Fake data**

- Store round-trip on the test double

**4. View models**

- Estimates never NaN or negative

**6. Backend**

- In site-log-be: `test/uploads.test.ts` ([its tests](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-guide/S3-capture-upload/F06-upload.md#h-tests))

**7. Sync**

- Full (state × event) matrix
- Budget rules; backoff with a stubbed RNG
- `MockTransport` flow; real device: lock the phone mid-upload

</dd></dl>

## K. Feature done

<dl><dd>

| Check | How |
|---|---|
| Demo | Small photos upload after a kill; server hashes match; airplane mode waits without red |
| Tests | `bundle exec fastlane test` and `npm test` green |
| Roadmap | F06 steps ticked |

</dd></dl>
