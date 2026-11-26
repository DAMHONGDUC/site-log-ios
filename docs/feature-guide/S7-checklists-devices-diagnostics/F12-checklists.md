# F12 — Checklists

<dl><dd>

- Sprint [S7](README.md) · 14h · skeleton guide — full code is added when this feature starts.
- Code in this guide is a teaching example. Check current source and follow [F00 localization rules](../S0-foundation-access/F00-foundation.md#j-user-facing-text-and-localization) before applying it.

</dd></dl>

## Contents

<dl><dd>

1. [Overview](#a-overview)
2. [Target structure](#b-target-structure)
3. [1. Contract — checklist rows](#c-contract--checklist-rows)
4. [2. Domain — checklist types](#d-domain--checklist-types)
5. [3. Fake data — data sources in memory](#e-fake-data--data-sources-in-memory)
6. [4. View models — wire the Checklists screens](#f-view-models--wire-the-checklists-screens)
7. [5. Local — templates and results](#g-local--templates-and-results)
8. [6. Backend — in site-log-be](#h-backend--in-site-log-be)
9. [7. Sync — checklists join the engine](#i-sync--checklists-join-the-engine)
10. [Tests (after the feature works)](#j-tests-after-the-feature-works)
11. [Feature done](#k-feature-done)

</dd></dl>

## A. Overview

<dl><dd>

- **Goal:** pick a template, answer one tap per item, and every Fail opens one prefilled issue.
- **Demo — offline:** “Finishing handover” in a room → “14 of 22” → a Fail creates one issue → done sentence.
- **Demo — signed in:** the run and its results appear on the second device.
- **Spec:** [13 Checklist templates](../../feature-docs/01-field-work.md#h-checklist-templates)
- **Starts from:** F08 (issues) and the skeleton `Presentation/Checklists/`.
- **Steps:** [How every feature runs](../README.md#b-how-every-feature-runs).
- **File tags:** <b class="tag-new">New</b> create the file · <b class="tag-edit">Edit</b> change only the part shown · <b class="tag-replace">Replace</b> overwrite the whole file.

| Step | Layer | Hours | Status | What |
|---|---|---|---|---|
| [1](#c-contract--checklist-rows) | Contract | 1h | not start | Template, item, run, result DTOs |
| [2](#d-domain--checklist-types) | Domain | 1h | not start | Types; answer use case (Fail → issue) |
| [3](#e-fake-data--data-sources-in-memory) | Fake data | 1h | not start | Real `ChecklistRepositoryImpl` over in-memory data sources |
| [4](#f-view-models--wire-the-checklists-screens) | View models | 4h | not start | Picker, run, done |
| [5](#g-local--templates-and-results) | Local | 4h | not start | Built-ins seeded on SwiftData; results |
| [6](#h-backend--in-site-log-be) | Backend | 2h | not start | site-log-be F12: `0009_checklists.sql` |
| [7](#i-sync--checklists-join-the-engine) | Sync | 1h | not start | Four tables syncable |

```mermaid
flowchart LR
    K1["K1 picker"] --> K2["K2 run"] --> K4["K4 done"]
    K2 -->|"Fail"| UC["AnswerItemUseCase"] --> Issue["LogIssueUseCase (F08)"]
    UC --> Repo["ChecklistRepositoryImpl"] --> DS["Checklist…LocalDataSourceImpl"]
```

</dd></dl>

## B. Target structure

<dl><dd>

```text
Packages/
├── DomainLayer/Sources/DomainLayer/Entities/Checklists/, UseCases/Checklists/   # 2
├── DataLayer/Sources/DataLayer/
│   ├── Models/Remote/Checklist*DTO.swift                               # 1
│   ├── Repositories/ChecklistRepositoryImpl.swift                      # 3: real from the start
│   └── DataSources/Local/Persistence/ChecklistTemplate…, ChecklistRun… # 3: in memory · 5: SwiftData
SiteLog/
└── Presentation/Checklists/                                            # 4: TemplatePicker, ChecklistRun, ChecklistDone
```

</dd></dl>

## C. Contract — checklist rows

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** four rows; templates are shared, runs belong to a session.

| Row | Fields |
|---|---|
| Template / template item | `projectId`, `name`, `appliesTo`, `isBuiltIn`, `usageCount` / `ordinal`, `text`, `defaultSeverity`, `requiresPhotoOnFail` |
| Run / result | template, session, location, times / `runId`, `templateItemId`, `outcome`, `note`, `issueId`, `answeredAt` |

```mermaid
erDiagram
    checklist_templates ||--o{ checklist_template_items : has
    checklist_templates ||--o{ checklist_runs : used_by
    checklist_runs ||--o{ checklist_results : has
    checklist_results ||--o| issues : creates
```

- **Check:** one result per `(runId, templateItemId)` on both sides.

</dd></dl>

</dd></dl>

## D. Domain — checklist types

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** the rule “a Fail creates exactly one prefilled issue” lives in a use case.

| Action | File | Holds |
|---|---|---|
| <b class="tag-new">New</b> | `Entities/Checklists/` | Template, item, run, result |
| <b class="tag-new">New</b> | `UseCases/Checklists/` | One file per use case: start run, `AnswerItemUseCase` (Fail → issue through F08), finish |

```mermaid
flowchart LR
    Answer["answer item"] --> Q{"Fail?"}
    Q -->|"yes, no issue yet"| Log["LogIssueUseCase"]
    Q -->|"no"| Save["save result"]
```

- **Check:** ⌘B; answering Fail twice still makes one issue.

</dd></dl>

</dd></dl>

## E. Fake data — data sources in memory

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** the real repository; “Finishing handover” (22 items) and 5 other templates in memory.

| Action | File | Holds |
|---|---|---|
| <b class="tag-new">New</b> | `DataSources/Local/Persistence/ChecklistTemplateLocalDataSource.swift`, `ChecklistRunLocalDataSource.swift` + `Impl`s | In memory |
| <b class="tag-new">New</b> | `Repositories/ChecklistRepositoryImpl.swift` | Real: map, `catch` → `Result`, log |

```mermaid
flowchart LR
    Repo["ChecklistRepositoryImpl<br/>real"] --> T["6 templates"]
    Repo --> R["runs in memory"]
```

- **Check:** dev menu seeds the templates.

</dd></dl>

</dd></dl>

## F. View models — wire the Checklists screens

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** resume, recent and all templates; one tap per item; a result sentence.

| Action | Skeleton folder | View model work |
|---|---|---|
| <b class="tag-new">New</b> view model · <b class="tag-edit">Edit</b> view | `Presentation/Checklists/TemplatePicker/` | K1: resume, recent, all |
| <b class="tag-new">New</b> view model · <b class="tag-edit">Edit</b> view | `Presentation/Checklists/ChecklistRun/` | K2: one tap per item, “14 of 22” |
| <b class="tag-new">New</b> view model · <b class="tag-edit">Edit</b> view | `Presentation/Checklists/ChecklistDone/` | K4: result sentence, issues sent |

```mermaid
flowchart LR
    P7["P7 room"] --> K1["K1"] --> K2["K2"] --> K4["K4"]
    K2 -->|"Fail"| K3["K3 issue sheet (F08)"]
```

- **Check:** Continue offline: a full run with one Fail.

</dd></dl>

</dd></dl>

## G. Local — templates and results

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** the data source `Impl`s keep their types; built-ins are seeded once on SwiftData; runs keep their own results.

| Action | File | Holds |
|---|---|---|
| <b class="tag-new">New</b> | `Models/Local/Checklist*Model.swift` | `@Model`; template FKs restrict delete |
| <b class="tag-replace">Replace</b> | `ChecklistTemplate…Impl.swift`, `ChecklistRun…Impl.swift` | SwiftData; built-ins seeded on first open |

```mermaid
flowchart LR
    Edit["edit a built-in"] --> Fork["fork a copy"]
    Old["completed runs"] -.->|"unchanged"| Fork
```

- **Check:** a template edit leaves completed runs unchanged; JSON import is validated.

</dd></dl>

</dd></dl>

## H. Backend — in site-log-be

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** templates, runs and answers sync; one live answer per item.
- **Built in:** [F12 Checklists](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-guide/S7-checklists/F12-checklists.md) — same sprint, separate repository; nothing to write in this repo.
- **API this feature uses:** [§F.III Synced tables](../../feature-docs/03-backend.md#iii-synced-tables).
- **Run it locally:** [local testing with iOS](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-guide/local-testing-with-ios.md).

| Backend piece | The app | Check from the app |
|---|---|---|
| Four checklist tables | Push templates and items before runs and results | A run made on A shows complete on B |
| Natural key `(runId, templateItemId)` | Adopt the stored answer when `superseded` | Two devices answering the same item end with one answer |

```mermaid
erDiagram
    checklist_templates ||--o{ checklist_template_items : has
    checklist_runs ||--o{ checklist_results : has
    checklist_results |o--o| issues : raises
```

- **Check:** a failed item that raised an issue syncs both rows.

</dd></dl>

</dd></dl>

## I. Sync — checklists join the engine

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** checklist rows move like every other table; results merge per `(run, item)`.

| Action | File | Holds |
|---|---|---|
| <b class="tag-edit">Edit</b> | `Checklist…LocalDataSourceImpl.swift`, `App/DI/SyncTablesDI.swift` | Syncable; `checklist_*` last in dependency order |

```mermaid
flowchart LR
    A["run on A"] --> BE["/sync/push"] --> B["run on B"]
```

- **Check:** a run started on A shows its results on B.

</dd></dl>

</dd></dl>

## J. Tests (after the feature works)

<dl><dd>

**2. Domain**

- Fail creates one issue

**5. Local**

- Template edit leaves completed runs unchanged

</dd></dl>

## K. Feature done

<dl><dd>

| Check | How |
|---|---|
| Demo | Checklist run; Fail creates one issue; run on both devices |
| Tests | `bundle exec fastlane test` and `npm test` green |
| Roadmap | F12 steps ticked |

</dd></dl>
