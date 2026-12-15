# Mosaic

Mosaic is a second brain and a daily planner in one app. It keeps your notes as plain Markdown files in a
vault you own, and brings a Today dashboard, projects of tasks or of issues and milestones shown as lists,
tables, boards and roadmaps, a calendar, Pomodoro sessions, Mermaid diagrams and Excalidraw drawings around
them. It runs on Android, Linux, Windows, the web and the terminal, where agents such as Claude can work on
the projects you give them. Your vault stays on one device or syncs, end-to-end encrypted, through a folder,
your Dropbox or OneDrive, or a Mosaic server, and nothing that carries it can read it.

This repository holds Mosaic's specifications and its backlog: the milestones, one issue per use case,
and the roadmap below. The code is in
[mosaic-ui](https://git.techcraftsmen.net/artur-rios/mosaic-ui), the app and the CLI, and
[mosaic-api](https://git.techcraftsmen.net/artur-rios/mosaic-api), the sync server.

> **Status:** specification complete; the foundation (#1) is done, the use cases are not started.

## What it does

- **Today dashboard** as the home screen: today's tasks, issues and events, recent and pinned notes, links
  to every tool and a one-click Pomodoro.
- **Notes** as plain Markdown files: folders, `[[links]]` with backlinks, tags, full-text search,
  attachments, templates, live preview or edit and read modes, and a toolbar that can be turned off.
  Obsidian vaults open as they are.
- **Projects of two kinds**: normal projects of tasks, with an Inbox, due and start dates, tags, subtasks,
  Pomodoro estimates, links to notes and repeating tasks; and issue projects of numbered issues, open or
  closed as completed or not planned, with milestones, labels and comments.
- **Views** of every project as lists, tables, boards of 2 to 8 columns and roadmaps, saved with their own
  filters, sorting and grouping, and a signed history of every change that can be undone.
- **Calendar** with month, week, day and agenda views, events, work rescheduled by dragging, and
  read-only subscriptions to Google, Outlook or iCloud calendars.
- **Pomodoro sessions**, alone or for a task or an issue, that follow you across devices.
- **Diagrams and drawings**: Mermaid diagrams drawn as you type, Excalidraw drawings in the vault and in
  notes.
- **A command-line interface**, `mosaic`, that does everything the app does, with JSON output for scripts
  and agents, and agent devices limited to the projects you choose.
- **End-to-end encrypted sync** through a folder on your computer, Dropbox, OneDrive or a Mosaic server, with
  a vault passphrase that never leaves your devices, a recovery key, merges on the devices, conflict copies
  instead of lost edits, and new keys whenever a device is removed.
- **A Trash** that keeps deleted items for 30 days.
- **Free to use, paid to host**: the app, the CLI, the drives and a self-hosted server are free; the hosted
  server is paid, through plans of 1, 10 and 100 GB, and invite-only for now.

## What it doesn't do

- No iOS or macOS apps yet: iPhone and Mac users use the web version, which installs from the browser.
- No two-way sync yet, neither of calendars nor of issue projects with GitHub or Forgejo.
- No plugins: every feature is built in.
- No sharing of notes or editing them together with other people yet.
- No public sign-up to the hosted server yet: the first release is invite-only.
- No free trial of the hosted server: everything works for free on your devices and through a drive.

The [After the first release](#after-the-first-release) section tracks what is deferred and why.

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
| [mosaic-ui](https://git.techcraftsmen.net/artur-rios/mosaic-ui) | An npm workspace: the shared core, the app for Android, Linux, Windows and the web (TypeScript, React, Vite and Tauri), and the `mosaic` CLI |
| [mosaic-api](https://git.techcraftsmen.net/artur-rios/mosaic-api) | The sync server: ASP.NET Core and PostgreSQL, with Heimdall for identity and Paddle for payments |

The foundation issue scaffolded both code repositories. These are the commands the specifications set for
them; each repository's own README is the reference.

```bash
# mosaic-api, from the solution directory in src/
dotnet build
dotnet test --filter "Category=Unit"
dotnet test --filter "Category=Functional"

# mosaic-ui, at the workspace root
npm ci
npm run dev            # the web version, against VITE_MOSAIC_API_URL
npx tauri dev          # the desktop app
npx tauri android dev  # the Android app
npm test               # unit and component tests (Vitest)
npm run coverage       # the same, with the 90% line coverage gate
npx playwright test    # end-to-end tests against the web build and a containerized mosaic-api
npm run test:cli-e2e   # end-to-end tests of the built mosaic executable
```

The suites are described in the
[Testing Specification Document](docs/requirements/Testing%20Specification%20Document.md). Every use case
ships with its tests before its pull requests are opened.

## Roadmap

Each use case has one issue, in this repository, whichever code repository its work is in; the
foundation issue comes first. The Repositories column names the code repositories each one touches; every
use case also has a pull request here that marks it done. Every milestone depends on Foundation and only
on earlier milestones. No due dates or labels are assigned. The closed counts are as of creation; the
[milestones page](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestones) is the live view.

| Milestone | Delivers | Depends on | Issues | Status |
| --- | --- | --- | --- | --- |
| [M-01 — Foundation](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestone/92) | Both code repositories scaffolded, tested, checked by Jenkins and deployable, with Heimdall's scope configured and the payments foundation in place. Covers IR-01 through IR-25. | — | 1 | 1 / 1 closed |
| [M-02 — Accounts, vault and sync](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestone/93) | Invite-only registration and sign-in through Heimdall, the encrypted vault, devices and pairing, and live sync with merges and conflict copies. Covers UC-01 through UC-17. | M-01 | 17 | 17 / 17 closed |
| [M-03 — Notes, diagrams and the Trash](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestone/94) | Notes, links, search, attachments, templates, Mermaid diagrams, drawings, and the Trash with its 30-day purge. Covers UC-18 through UC-27 and UC-50 through UC-53. | M-01, M-02 | 14 | 14 / 14 closed |
| [M-04 — Projects and tasks](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestone/95) | Normal projects with the Inbox and short keys, boards of 2 to 8 columns, tasks with details, repeats, and checklist lines turned into work items. Covers UC-28 through UC-37. | M-01, M-02, M-03 | 10 | 10 / 10 closed |
| [M-05 — Today and calendar](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestone/96) | The Today dashboard, planning work items for today, the calendar, events and read-only subscriptions. Covers UC-38 through UC-44. | M-01, M-02, M-03, M-04 | 7 | 7 / 7 closed |
| [M-06 — Pomodoro](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestone/97) | Sessions alone or for a work item, synced across devices, breaks, history and settings. Covers UC-45 through UC-49. | M-01, M-02, M-04, M-05 | 5 | 5 / 5 closed |
| [M-07 — Issue projects, views and history](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestone/98) | Issue projects with numbered issues, milestones and comments; list, table, board and roadmap views; and a signed item history that can be reviewed and undone. Covers UC-61 through UC-69. | M-01, M-02, M-04 | 9 | 9 / 9 closed |
| [M-08 — Remotes, agents and the CLI](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestone/99) | Keeping the vault on one device or syncing it through a folder, Dropbox or OneDrive, moving it between remotes, replacing keys after a device's removal, agent devices limited to chosen projects, and setting up the CLI. Covers UC-54 through UC-60 and UC-70. | M-01, M-02, M-04 | 8 | 7 / 8 closed |
| [M-09 — Paid hosting](https://git.techcraftsmen.net/artur-rios/mosaic-docs/milestone/100) | Plans of the hosted server sold through Paddle, plan changes, billing, the end of a subscription and plans granted by the Owner, with the public page. Covers UC-71 through UC-77. | M-01, M-02, M-08 | 7 | 7 / 7 closed |

## Backlog

### M-01 — Foundation

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| [#1](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/1) | Project scaffold and initial infrastructure — **done** | `mosaic-api`, `mosaic-ui` | [Operations & Infrastructure](docs/requirements/Operations%20%26%20Infrastructure%20Document.md) |

### M-02 — Accounts, vault and sync

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| [#2](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/2) | UC-01 — Register with an invitation — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#3](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/3) | UC-02 — Sign in with a password — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#4](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/4) | UC-03 — Sign in with Google — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#5](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/5) | UC-04 — Reset a forgotten password — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#6](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/6) | UC-05 — Renew a device session — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#7](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/7) | UC-06 — Sign out — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#8](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/8) | UC-07 — View the account — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#9](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/9) | UC-08 — Close the account — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#10](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/10) | UC-09 — Create the vault's keys — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#11](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/11) | UC-10 — Unlock the vault on a device — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#12](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/12) | UC-11 — Pair a device — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#13](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/13) | UC-12 — Change the vault passphrase — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#14](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/14) | UC-13 — Recover the vault — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#15](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/15) | UC-14 — Manage devices — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#16](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/16) | UC-15 — Sync changes — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#17](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/17) | UC-16 — Resolve a conflict copy — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#18](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/18) | UC-17 — Pick up outside changes — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-03 — Notes, diagrams and the Trash

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| [#19](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/19) | UC-18 — Create a note — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#20](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/20) | UC-19 — Write a note — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#21](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/21) | UC-20 — Organize the vault — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#22](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/22) | UC-21 — Link notes — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#23](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/23) | UC-22 — Search the vault — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#24](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/24) | UC-23 — Add an attachment — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#25](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/25) | UC-24 — Pin a note — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#26](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/26) | UC-25 — Write a Mermaid diagram — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#27](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/27) | UC-26 — Make a drawing — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#28](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/28) | UC-27 — Export a diagram or drawing — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#51](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/51) | UC-50 — Delete to the Trash — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#52](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/52) | UC-51 — Restore from the Trash — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#53](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/53) | UC-52 — Delete permanently — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#54](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/54) | UC-53 — Purge expired Trash items — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-04 — Projects and tasks

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| [#29](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/29) | UC-28 — Create a project — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#30](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/30) | UC-29 — Rename a project — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#31](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/31) | UC-30 — Manage board columns — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#32](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/32) | UC-31 — Delete a project — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#33](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/33) | UC-32 — Create a task — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#34](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/34) | UC-33 — Edit a task — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#35](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/35) | UC-34 — Move a work item across columns — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#36](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/36) | UC-35 — Make a task repeat — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#37](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/37) | UC-36 — Complete a task — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#38](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/38) | UC-37 — Turn a checklist line into a work item — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-05 — Today and calendar

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| [#39](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/39) | UC-38 — View the Today dashboard — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#40](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/40) | UC-39 — Plan a work item for today — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#41](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/41) | UC-40 — Browse the calendar — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#42](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/42) | UC-41 — Manage an event — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#43](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/43) | UC-42 — Reschedule a work item on the calendar — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#44](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/44) | UC-43 — Subscribe to a calendar — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#45](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/45) | UC-44 — Remove a subscription — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-06 — Pomodoro

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| [#46](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/46) | UC-45 — Start a session — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#47](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/47) | UC-46 — Pause, resume or stop a session — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#48](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/48) | UC-47 — Finish a session — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#49](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/49) | UC-48 — Review focus history — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#50](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/50) | UC-49 — Adjust Pomodoro settings — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-07 — Issue projects, views and history

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| [#63](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/63) | UC-61 — Create an issue — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#64](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/64) | UC-62 — Edit an issue — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#65](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/65) | UC-63 — Close or reopen an issue — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#66](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/66) | UC-64 — Comment on an issue — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#67](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/67) | UC-65 — Manage milestones — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#68](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/68) | UC-66 — Manage a project's views — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#69](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/69) | UC-67 — Work in a table — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#70](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/70) | UC-68 — Plan on the roadmap — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#71](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/71) | UC-69 — Review and undo an item's history — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-08 — Remotes, agents and the CLI

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| [#56](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/56) | UC-54 — Choose where to keep the data — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#57](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/57) | UC-55 — Move the vault to another remote — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#58](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/58) | UC-56 — Sync through a folder on the computer — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#59](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/59) | UC-57 — Sync through Dropbox — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#60](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/60) | UC-58 — Sync through OneDrive | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#61](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/61) | UC-59 — Replace keys after removing a device — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#62](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/62) | UC-60 — Change an agent device's projects — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#72](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/72) | UC-70 — Set up the CLI — **done** | `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

### M-09 — Paid hosting

| Issue | Work | Repositories | Spec |
| --- | --- | --- | --- |
| [#73](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/73) | UC-71 — Read the plans and policies — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#74](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/74) | UC-72 — Subscribe to a plan — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#75](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/75) | UC-73 — Change the plan — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#76](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/76) | UC-74 — Manage billing in Paddle's portal — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#77](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/77) | UC-75 — Apply a payment notification — **done** | `mosaic-api` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#78](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/78) | UC-76 — End a subscription — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |
| [#79](https://git.techcraftsmen.net/artur-rios/mosaic-docs/issues/79) | UC-77 — Grant or remove a plan — **done** | `mosaic-api`, `mosaic-ui` | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) |

## After the first release

Deferred on purpose while specifying the first release; each comes back through a brainstorm and its own
specification when it is planned. The reasons are in the
[Brainstorm](docs/initial/Brainstorm.md#not-in-the-first-release).

**Planned for a later release:**

| Item | Why it waits |
| --- | --- |
| A full-screen terminal interface for the CLI | The first release's CLI is commands only, with JSON output |
| Two-way sync of issue projects with GitHub and Forgejo | Issue projects ship first in Mosaic's own shape, without syncing outside |
| Two-way calendar sync | Subscriptions are read-only in the first release |
| Google Drive | Its current API cannot make an upload conditional on the file's revision, and the web version would have to sign in again every hour |
| WebDAV and Nextcloud | A browser is blocked from them unless the server installs an extra app |
| Apple apps (iOS and macOS) | iPhone and Mac users use the web version |
| Public sign-up to the hosted server | The first release is invite-only |
| Publishing the Android app on Google Play | The first release ships the APK with each release |
| Sharing notes and working on them together with other people | The first release keeps each vault to one person's devices |

**Not planned:**

| Item | Why |
| --- | --- |
| Plugins | Every feature is built in, and no outside code runs near decrypted notes |
| MEGA, Box, pCloud and iCloud Drive as sync drives | MEGA has no delegated sign-in and its terms require approving each app; Box needs a backend holding a secret; pCloud's official library is stale and has no conditional upload; iCloud Drive has no API outside Apple's systems |

## Contributing

The delivery workflow, its review gates, the branching model and the release process are described in the
[Development Workflow Document](docs/requirements/Development%20Workflow%20Document.md).

The GitHub repositories are read-only mirrors. Mosaic's home is Forgejo, at
https://git.techcraftsmen.net/artur-rios/mosaic-docs.
