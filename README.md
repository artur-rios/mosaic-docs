# Mosaic

Mosaic is a second brain and a daily planner in one app. It keeps your notes as plain Markdown files in a
vault you own, and brings a Today dashboard, tasks organized in projects with list and kanban views, a
calendar, Pomodoro sessions, Mermaid diagrams and Excalidraw drawings around them. It runs on Android,
Linux, Windows and the web, and an end-to-end encrypted sync server keeps every device up to date within
seconds without being able to read anything it stores.

This repository holds Mosaic's specifications and its backlog: the milestones, one issue per use case,
and the roadmap below. The code is in
[mosaic-ui](https://git.techcraftsmen.net/artur-rios/mosaic-ui), the app, and
[mosaic-api](https://git.techcraftsmen.net/artur-rios/mosaic-api), the sync server.

> **Status:** specification complete, implementation not started.

## What it does

- **Today dashboard** as the home screen: today's tasks and events, recent and pinned notes, links to every
  tool and a one-click Pomodoro.
- **Notes** as plain Markdown files: folders, `[[links]]` with backlinks, tags, full-text search,
  attachments, templates, live preview or edit and read modes, and a toolbar that can be turned off.
  Obsidian vaults open as they are.
- **Tasks** in projects with an Inbox, shown as a to-do list and a kanban board of 2 to 8 columns, with due
  dates, tags, subtasks, Pomodoro estimates, links to notes and repeating tasks.
- **Calendar** with month, week, day and agenda views, events, tasks rescheduled by dragging, and
  read-only subscriptions to Google, Outlook or iCloud calendars.
- **Pomodoro sessions**, alone or for a task, that follow you across devices.
- **Diagrams and drawings**: Mermaid diagrams drawn as you type, Excalidraw drawings in the vault and in
  notes.
- **Live, end-to-end encrypted sync**, with a vault passphrase that never leaves your devices, a recovery
  key, merges on the devices and conflict copies instead of lost edits.
- **A Trash** that keeps deleted items for 30 days.
- **Hosted or self-hosted**: the hosted service is free and invite-only for now; anyone can run the server.

## What it doesn't do

- No iOS or macOS apps yet: iPhone and Mac users use the web version, which installs from the browser.
- No two-way calendar sync yet: subscriptions are read-only.
- No plugins: every feature is built in.
- No sharing of notes or editing them together with other people.
- No public sign-up yet: the first release is invite-only.

## Specifications

Mosaic is specified before it is built. Start with the `initial/` documents for context, then the
`requirements/` documents for the normative detail.

| Document | What's in it |
| --- | --- |
| [Brainstorm](docs/initial/Brainstorm.md) | The original idea and every decision taken while refining it. |
| [Project Overview](docs/initial/Project%20Overview.md) | What Mosaic is, who it's for, and how success is measured. |
| [Technology Stack](docs/initial/Technology%20Stack.md) | The informal stack decisions for the app and the server. |
| [Workflow](docs/initial/Workflow.md) | How one use case is delivered, step by step, across the repositories. |
| [Business Rules](docs/initial/Business%20Rules.md) | Domain entities, relationships, and the `BR-xx` rules. |
| [Vision Document](docs/requirements/Vision%20Document.md) | Stakeholders, positioning, and the `F-xx` features. |
| [System Requirements Document](docs/requirements/System%20Requirements%20Document.md) | The `FR-<AREA>-xx` and `NFR-xx` requirements, data model, API, and traceability. |
| [Use Case Specification Document](docs/requirements/Use%20Case%20Specification%20Document.md) | The `UC-xx` use cases, their flows, and their `AF-xx` alternatives. |
| [Development Workflow Document](docs/requirements/Development%20Workflow%20Document.md) | The normative branch pattern, issue lifecycle, gates, and Definition of Done. |
| [Testing Specification Document](docs/requirements/Testing%20Specification%20Document.md) | How tests are written, named, and run in both code repositories. |
| [Technology Stack Document](docs/requirements/Technology%20Stack%20Document.md) | The single source of truth for every technology and version. |
| [Operations & Infrastructure Document](docs/requirements/Operations%20%26%20Infrastructure%20Document.md) | Layout, configuration, logging, health, delivery, and the `IR-xx` platform requirements. |

## Repositories

| Repository | Holds |
| --- | --- |
| [mosaic-docs](https://git.techcraftsmen.net/artur-rios/mosaic-docs) | This repository: the specifications, the milestones and the issues |
| [mosaic-ui](https://git.techcraftsmen.net/artur-rios/mosaic-ui) | The app for Android, Linux, Windows and the web: TypeScript, React, Vite and Tauri |
| [mosaic-api](https://git.techcraftsmen.net/artur-rios/mosaic-api) | The sync server: ASP.NET Core and PostgreSQL, with Heimdall for identity |

Both code repositories are empty until the foundation issue scaffolds them. These are the commands the
specifications set for them; each repository's own README will be the reference once it exists.

```bash
# mosaic-api, from the solution directory in src/
dotnet build
dotnet test --filter "Category=Unit"
dotnet test --filter "Category=Functional"

# mosaic-ui
npm ci
npm run dev            # the web version, against VITE_MOSAIC_API_URL
npx tauri dev          # the desktop app
npx tauri android dev  # the Android app
npm test               # unit and component tests (Vitest)
npm run coverage       # the same, with the 90% line coverage gate
npx playwright test    # end-to-end tests against the web build and a containerized mosaic-api
```

The suites are described in the
[Testing Specification Document](docs/requirements/Testing%20Specification%20Document.md). Every use case
ships with its tests before its pull requests are opened.

## Roadmap

Each use case has one issue, in this repository, whichever code repository its work is in; the
foundation issue comes first. The Repositories column names the code repositories each one touches; every
use case also has a pull request here that marks it done. Every milestone depends
on Foundation and only on earlier milestones. No due dates or labels are assigned.

| Milestone | Delivers | Depends on | Issues | Status |
| --- | --- | --- | --- | --- |
| M-01 — Foundation | Both code repositories scaffolded, tested, checked by Jenkins and deployable, with Heimdall's scope configured. Covers IR-01 through IR-22. | — | 1 | planned |
| M-02 — Accounts, vault and sync | Invite-only registration and sign-in through Heimdall, the encrypted vault, devices and pairing, and live sync with merges and conflict copies. Covers UC-01 through UC-17. | M-01 | 17 | planned |
| M-03 — Notes, diagrams and the Trash | Notes, links, search, attachments, templates, Mermaid diagrams, drawings, and the Trash with its 30-day purge. Covers UC-18 through UC-27 and UC-50 through UC-53. | M-01, M-02 | 14 | planned |
| M-04 — Projects and tasks | Projects with the Inbox, boards of 2 to 8 columns, tasks with details, repeats, and checklist lines turned into tasks. Covers UC-28 through UC-37. | M-01, M-02, M-03 | 10 | planned |
| M-05 — Today and calendar | The Today dashboard, planning tasks for today, the calendar, events and read-only subscriptions. Covers UC-38 through UC-44. | M-01, M-02, M-03, M-04 | 7 | planned |
| M-06 — Pomodoro | Sessions alone or for a task, synced across devices, breaks, history and settings. Covers UC-45 through UC-49. | M-01, M-02, M-04, M-05 | 5 | planned |

## Backlog

### M-01 — Foundation

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| — | Project scaffold and initial infrastructure | `mosaic-api`, `mosaic-ui` | [Operations & Infrastructure](docs/requirements/Operations%20%26%20Infrastructure%20Document.md) |

### M-02 — Accounts, vault and sync

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| — | UC-01 — Register with an invitation | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-02 — Sign in with a password | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-03 — Sign in with Google | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-04 — Reset a forgotten password | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-05 — Renew a device session | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-06 — Sign out | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-07 — View the account | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-08 — Close the account | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-09 — Create the vault | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-10 — Unlock the vault on a device | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-11 — Pair a device with a QR code | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-12 — Change the vault passphrase | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-13 — Recover the vault | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-14 — Manage devices | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-15 — Sync changes | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-16 — Resolve a conflict copy | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-17 — Pick up outside changes | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-03 — Notes, diagrams and the Trash

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| — | UC-18 — Create a note | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-19 — Write a note | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-20 — Organize the vault | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-21 — Link notes | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-22 — Search the vault | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-23 — Add an attachment | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-24 — Pin a note | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-25 — Write a Mermaid diagram | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-26 — Make a drawing | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-27 — Export a diagram or drawing | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-50 — Delete to the Trash | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-51 — Restore from the Trash | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-52 — Delete permanently | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-53 — Purge expired Trash items | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-04 — Projects and tasks

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| — | UC-28 — Create a project | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-29 — Rename a project | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-30 — Manage board columns | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-31 — Delete a project | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-32 — Create a task | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-33 — Edit a task | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-34 — Move a task on its board or list | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-35 — Make a task repeat | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-36 — Complete a task | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-37 — Turn a checklist line into a task | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-05 — Today and calendar

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| — | UC-38 — View the Today dashboard | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-39 — Plan a task for today | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-40 — Browse the calendar | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-41 — Manage an event | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-42 — Reschedule a task on the calendar | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-43 — Subscribe to a calendar | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-44 — Remove a subscription | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-06 — Pomodoro

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| — | UC-45 — Start a session | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-46 — Pause, resume or stop a session | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-47 — Finish a session | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-48 — Review focus history | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| — | UC-49 — Adjust Pomodoro settings | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

## Contributing

The delivery workflow, its review gates, the branching model and the release process are described in the
[Development Workflow Document](docs/requirements/Development%20Workflow%20Document.md).

The GitHub repositories are read-only mirrors. Mosaic's home is Forgejo, at
https://git.techcraftsmen.net/artur-rios/mosaic-docs.
