# Vision Document — Mosaic

## 1. Introduction

### 1.1 Purpose

This document establishes the vision for Mosaic: why it exists, who it serves, what it does at a high
level and the constraints it must respect. Mosaic is a second brain and a daily planner in one app: a
person's notes stay plain Markdown files in a vault they own, and a Today dashboard, projects of tasks or of
issues and milestones shown as lists, tables, boards and roadmaps, a calendar, Pomodoro sessions, Mermaid
diagrams and Excalidraw drawings are built around them, on Android, Linux, Windows, the web and the
terminal. The vault stays on one device or syncs, end-to-end encrypted, through a folder, the user's
Dropbox or OneDrive, or a Mosaic server, and an agent such as Claude can be given a project through the
command-line interface without being given anything else.

### 1.2 Scope

Mosaic covers three repositories: `mosaic-ui`, a workspace holding the shared core, the app for every
platform and the CLI; `mosaic-api`, the sync server, which relays identity to Heimdall and takes payments
through Moneta; and `mosaic-docs`, the home of these specifications and the backlog. The first release
covers the free app and CLI, sync through a folder, Dropbox and OneDrive, the self-hosted server, and the
paid, invite-only hosted service, all from the same code and image.

Out of scope for the first release (the README of `mosaic-docs` tracks what is planned for later):

- Apps for Apple devices (iOS and macOS): iPhone and Mac users use the web version.
- Two-way sync of calendars and of issue projects with GitHub and Forgejo.
- A full-screen terminal interface: the CLI is commands only.
- Sync through Google Drive, WebDAV or Nextcloud; MEGA, Box, pCloud and iCloud Drive are not planned.
- Plugins, now and later: every feature is built in.
- Public sign-up to the hosted service: registration needs an invitation, and only the owner sends them.
- A free trial of the hosted service: everything works for free on the device and through a drive.
- Publishing the Android app on Google Play.
- Sharing notes or editing them together with other people.
- More than one vault per account.
- Setting up two-factor authentication or editing the Heimdall profile from Mosaic: both stay in
  Heimdall; Mosaic only completes a two-factor challenge at sign-in.

### 1.3 Definitions and Acronyms

| Term | Definition |
| --- | --- |
| **Account** | A person's account on a Mosaic server, linked to exactly one Heimdall identity in Mosaic's scope, owning the server's copy of one vault and, on the hosted server, a subscription |
| **Remote** | Where a vault syncs: a folder on the computer, Dropbox, OneDrive, or a Mosaic server |
| **Vault** | The user's notes, drawings, attachments and records: plain files and a database on each device, with an encrypted copy in the remote |
| **Vault key** | The random key that wraps every content key; a remote holds it only wrapped |
| **Content key** | A key that encrypts data: one per project, for its records, and one personal key for everything else |
| **Vault passphrase** | The secret, separate from any sign-in, that unlocks the vault key on a device; it never leaves the device |
| **Recovery key** | A second way to unlock the vault key, shown once when the keys are created or replaced |
| **Device** | One installation of the app, one browser, or one CLI, using a vault, with a key pair of its own |
| **Full device** | A device holding the vault key and so every content key |
| **Agent device** | A CLI device holding only the content keys of the projects it was given, used by an agent |
| **Device session** | The revocable sign-in `mosaic-api` grants a device after a successful Heimdall sign-in |
| **Pairing** | A short-lived QR code or 8-character code from an unlocked device that lets a new device join as a full or an agent device |
| **Key replacement** | Replacing every key a removed device held and re-encrypting what those keys protected |
| **Note** | A Markdown file in the vault |
| **Drawing** | An `.excalidraw` file in the vault |
| **Attachment** | Any other file in the vault shown in notes, such as an image or a PDF |
| **Checklist line** | A Markdown task line, `- [ ] text`, inside a note; part of the note, not a task |
| **Project** | A normal project of tasks, or an issue project of issues and milestones, with a short key and its views |
| **Inbox** | The default normal project, which every vault has and cannot delete |
| **Board** | A project's work items shown in 2 to 8 columns; the first column receives new items and the last holds done tasks or closed issues |
| **View** | A named list, table, board or roadmap of a project's work items, with its own filters, sorting and grouping |
| **Work item** | A task or an issue |
| **Task** | A unit of work in a normal project |
| **Issue** | A numbered unit of work in an issue project, open or closed, with a milestone and comments |
| **Milestone** | A goal grouping issues of an issue project, with a due date and a progress |
| **Item history** | The signed record of who changed what in an item, and when |
| **Today plan** | A work item added by hand to a given day |
| **Event** | An entry of Mosaic's own calendar |
| **Calendar subscription** | The private iCalendar address of an outside calendar, shown read-only |
| **Pomodoro session** | A focus or break period with a stored end time, alone or tied to a work item |
| **Trash** | Deleted items, restorable for 30 days |
| **Revision** | One encrypted version of an item stored in the remote |
| **Conflict copy** | The other device's version of a note or file, saved next to it when both changed the same part |
| **Plan** | A paid tier of the hosted server: Sync, Sync Plus or Sync Pro, monthly or yearly |
| **Subscription** | An account's plan on the hosted server, paid through Moneta or granted by the owner |
| **Owner** | The project owner, Scope Admin of Mosaic's scope in Heimdall, who runs and sells the hosted service, sends invitations and grants plans |
| **Heimdall** | The owner's identity service: registration, sign-in, invitations and authorization |
| **Moneta** | The owner's own billing engine, which charges for the hosted plans through the owner's Stripe account, the owner being the seller |
| **CLI** | The `mosaic` command-line interface |
| **PWA** | Progressive web app: a web app installable from the browser that works offline |
| **E2E** | End-to-end encryption: data is encrypted on the user's devices and readable only there |

---

## 2. Problem Statement

A person who wants one place to organize their life runs several apps side by side: Obsidian for notes,
Super Productivity for tasks and focus sessions, Excalidraw for drawings, a calendar app for the schedule,
and an issue tracker for software work. Each keeps its own data and none shows the whole day, so the day is
planned across five screens and things fall between them. The apps that do combine notes and tasks tend to
keep notes in their own database, where they do not outlive the app, or sync them through a service that
can read them, which is a poor home for a person's most private writing. Most of them stop at the desktop,
need a paid service to sync at all, or hand an AI agent everything once it is let in.

---

## 3. Product Position Statement

| Attribute | Description |
| --- | --- |
| **For** | Anyone who wants one place to organize their life, and their software work, on Markdown files |
| **Who** | Needs their notes, tasks, issues, schedule and focus time together, on a PC, a phone and a terminal |
| **The Mosaic** | Is a second brain and daily planner app for Android, Linux, Windows, the web and the command line |
| **That** | Starts every day from one Today dashboard, keeps notes as plain files, syncs for free through the user's own drive or live through a Mosaic server, and gives an agent only the projects it is meant to see |
| **Unlike** | Running Obsidian, Super Productivity, Excalidraw, a calendar app and an issue tracker side by side |
| **Our product** | Builds every feature in, keeps the notes readable by any editor, and encrypts everything end to end so that whatever holds the vault cannot read it |

---

## 4. Stakeholders

| Stakeholder | Role | Concern |
| --- | --- | --- |
| User | Writes notes and runs their day and their projects in Mosaic, from the app or the terminal | Their notes are safe, private and theirs; every device is up to date; nothing is lost; using Mosaic does not require paying |
| Subscriber | A User paying for, or granted, a plan on the hosted server | Live sync without running anything, and their data kept if they stop paying |
| Agent | A program such as Claude working through the CLI on an agent device | A clear, scriptable command surface with JSON output, on the projects it was given |
| Owner | Builds Mosaic, runs and sells the hosted service, sends invitations, grants plans | A product they use daily, on the infrastructure they already run, paying for the server through the plans and nothing while nobody pays |
| Self-hoster | Runs their own server, Heimdall and PostgreSQL | One image and one Compose file, without payments; storing vaults without being able to read them |
| Heimdall | The identity service shared by the owner's applications | Mosaic stays a well-behaved consumer of one scope |
| Moneta | The owner's own billing engine: checkout, customer area, renewals, retries, suspension, cancellation, refunds and disputes for the hosted plans | One integration of its own, signed events Mosaic applies once, and a public page whose terms and refund policy match what Moneta does |
| Dropbox and Microsoft | Host the drives users sync through | Mosaic stays inside its app folder and within their API terms and limits |
| Calendar providers | Serve the calendars users subscribe to | Their feeds are read, never written |

---

## 5. High-Level Architecture

```mermaid
C4Context
    title Mosaic — Context Diagram

    Person(user, "User", "Writes notes and plans the day on a PC, a phone, a browser or a terminal")
    Person(agent, "Agent", "Claude or another agent, using the CLI on an agent device")
    Person(owner, "Owner", "Runs and sells the hosted service, sends invitations")
    System(app, "Mosaic app and CLI", "Android, Linux, Windows, web and terminal; encrypts, signs and merges on the device")
    System(api, "mosaic-api", "Stores and relays encrypted revisions; relays identity to Heimdall; applies payments")
    System_Ext(heimdall, "Heimdall", "Identity, invitations and authorization for Mosaic's scope")
    System_Ext(moneta, "Moneta", "The owner's billing engine on Stripe: checkout, customer area and subscription events")
    System_Ext(drives, "Dropbox and OneDrive", "Hold encrypted vaults in Mosaic's app folder")
    System_Ext(calendars, "Calendar providers", "Google, Outlook, iCloud and other iCalendar feeds")

    Rel(user, app, "Uses")
    Rel(agent, app, "Runs CLI commands")
    Rel(owner, heimdall, "Sends invitations through heimdall-ui")
    Rel(app, api, "Signs in, syncs and receives live changes")
    Rel(app, drives, "Syncs encrypted items")
    Rel(app, moneta, "Opens checkout and the customer area")
    Rel(moneta, api, "Sends subscription events")
    Rel(api, moneta, "Starts checkouts, changes and cancels subscriptions")
    Rel(api, heimdall, "Relays registration, sign-in and recovery")
    Rel(app, calendars, "Fetches subscribed calendars")
    Rel(api, calendars, "Relays a feed for the web version")
```

---

## 6. Core Features

| ID | Feature | Description |
| --- | --- | --- |
| F-01 | Accounts and invite-only access | On a Mosaic server: registration with an invitation, sign-in with a password (and a two-factor challenge) or Google, password recovery, a privacy notice, account closure; all through `mosaic-api` to Heimdall |
| F-02 | End-to-end encrypted vault | One vault, encrypted once it syncs: content keys per project and a personal key, wrapped by a vault key that a passphrase which never leaves the device unlocks; a recovery key shown once; passphrase change and recovery |
| F-03 | Devices | Devices join with the passphrase or a QR or typed pairing code, as full or agent devices, are listed, and are removed by another device, which replaces the keys they held |
| F-04 | Sync | Encrypted, signed revisions, merges on the devices with conflict copies, offline work, changes made by other apps, and live announcements through a Mosaic server |
| F-05 | Notes | Markdown notes in folders, links and backlinks, tags, search, attachments, templates, pins, live preview or edit and read modes, a toolbar |
| F-06 | Diagrams and drawings | Mermaid diagrams drawn as typed, Excalidraw drawings in the vault and in notes, PNG and SVG export |
| F-07 | Projects and boards | Normal and issue projects with short keys and an Inbox, boards of 2 to 8 columns that can be renamed, reordered, added and removed |
| F-08 | Tasks | Tasks with details and start and due dates, done in the last column, repeating tasks, checklist lines turned into tasks or issues |
| F-09 | Today dashboard | The home screen: today's tasks, issues and events, notes, links to the tools and one-click Pomodoro |
| F-10 | Calendar | Month, week, day and agenda views; events; due-dated work items rescheduled by dragging; read-only subscriptions |
| F-11 | Pomodoro | Sessions alone or for a work item, synced across devices, breaks, settings and a focus history |
| F-12 | Trash | Deleted items restorable for 30 days, then purged |
| F-13 | Issue projects | Numbered issues, open or closed as completed or not planned, with labels, milestones with progress, and comment threads |
| F-14 | Project views | Named list, table, board and roadmap views of every project, with their own filters, sorting, grouping and columns, editing in the table and planning on the roadmap |
| F-15 | Item history | A signed history of every change to work items, milestones, comments, projects and views, kept for a year, reviewable and undoable |
| F-16 | Command-line interface | The `mosaic` command for Linux and Windows: everything the app does, commands only, with JSON output and notes edited in the user's editor |
| F-17 | Agent devices | CLI devices given only chosen projects, allowed to create and change work but never to delete, with every change signed |
| F-18 | Ways to keep the data | The vault on one device, or synced through a folder on the computer, Dropbox, OneDrive or a Mosaic server, and moved between them |
| F-19 | Paid hosting | Plans of 1, 10 and 100 GB, monthly or yearly, sold through Moneta; plan changes; billing; the end of a subscription; plans granted by the owner; a public page with prices and policies |

---

## 7. Domain Model Overview

```mermaid
erDiagram
    HEIMDALL_IDENTITY ||--o| ACCOUNT : "is linked to"
    ACCOUNT ||--|| VAULT : owns
    ACCOUNT ||--o| SUBSCRIPTION : has
    VAULT ||--o| REMOTE : "syncs through"
    VAULT ||--o{ DEVICE : "is used by"
    VAULT ||--o{ FOLDER : contains
    VAULT ||--o{ NOTE : contains
    VAULT ||--o{ DRAWING : contains
    VAULT ||--o{ ATTACHMENT : contains
    NOTE }o--o{ NOTE : links
    VAULT ||--|{ PROJECT : has
    PROJECT ||--|| CONTENT_KEY : "is encrypted by"
    DEVICE }o--o{ PROJECT : "agent device is given"
    PROJECT ||--|{ COLUMN : "has 2 to 8"
    PROJECT ||--|{ VIEW : "has 1 to 20"
    PROJECT ||--o{ WORK_ITEM : contains
    PROJECT ||--o{ MILESTONE : contains
    MILESTONE ||--o{ WORK_ITEM : groups
    WORK_ITEM ||--o{ COMMENT : has
    COLUMN ||--o{ WORK_ITEM : holds
    WORK_ITEM ||--o{ SUBTASK : has
    WORK_ITEM ||--o| RECURRENCE : "repeats by"
    WORK_ITEM }o--o{ NOTE : "links to"
    WORK_ITEM ||--o{ HISTORY_ENTRY : records
    VAULT ||--o{ EVENT : has
    VAULT ||--o{ CALENDAR_SUBSCRIPTION : has
    VAULT ||--o{ POMODORO_SESSION : runs
    WORK_ITEM ||--o{ POMODORO_SESSION : "is focused by"
```

Every vault has at least one project, its Inbox, so the vault-to-project relationship is one-to-many with a
mandatory side. A work item is a task in a normal project and an issue in an issue project; only tasks
repeat, and only issues have milestones and comments. Notes, drawings and attachments are files in the
vault rather than database rows; the device indexes them, and the remote sees each of them only as
encrypted revisions of an opaque item.

---

## 8. Roles Hierarchy

```mermaid
graph TD
    OWNER["Owner (Scope Admin of Mosaic's scope)"]
    SUB["Subscriber"]
    USER["User"]
    AGENT["Agent device"]
    ANON["Anonymous"]
    OWNER -->|invites through Heimdall| ANON
    ANON -->|registers with an invitation and becomes| USER
    USER -->|subscribes, or is granted a plan, and becomes| SUB
    USER -->|pairs a CLI for an agent| AGENT
    OWNER -->|has every right of| SUB
```

| Role | Relationship | Permissions |
| --- | --- | --- |
| **Anonymous** | Not signed in to a Mosaic server | Read the public page and the privacy notice; register with a valid invitation; sign in; recover a password |
| **User** | Uses Mosaic on a full device, with or without an account | Everything in their own vault, nothing in any other; on a server, their account |
| **Subscriber** | A User with a plan on the hosted server | Syncs through the hosted server within the plan's limits; changes the plan and manages billing |
| **Agent device** | A CLI device paired by a User for an agent | In its projects only: create and change work items, milestones, comments and views; never delete, never create a project, never reach anything else |
| **Owner** | Scope Admin of Mosaic's scope, with their own vault | Everything a Subscriber may; sends invitations, from Heimdall's own app; grants and removes plans |

---

## 9. Constraints

- The platforms are Android, Linux, Windows and the web, built from one TypeScript codebase in Tauri, and
  a CLI for Linux and Windows sharing that codebase's core, with a .NET server, as the
  [Technology Stack Document](Technology%20Stack%20Document.md) defines.
- Identity on a Mosaic server is Heimdall's: Mosaic is one Heimdall scope, and the app reaches Heimdall
  only through `mosaic-api`. Without a server there is no account.
- Everything that syncs is encrypted end to end: no remote ever receives a passphrase, an unwrapped key or
  plaintext, and none merges content. The web version's calendar pass-through, which sees a feed in
  transit and stores nothing, is the one stated exception.
- An agent device never receives a key outside its projects, and every change is signed by its device.
- Notes are plain Markdown files following Obsidian's link and embed syntax.
- Checklist lines live only in their notes.
- Boards have between 2 and 8 columns; the Inbox always exists; a project has 1 to 20 views.
- Sync through drives uses only Dropbox and OneDrive in the first release, each inside Mosaic's app folder.
- The hosted service is paid and invite-only, with plans of 1, 10 and 100 GB sold through Moneta; a
  self-hosted server has no payments.
- The hosted service runs on the owner's infrastructure through yggdrasil and Jenkins; the server is also
  published as a Docker image for self-hosting next to Heimdall and PostgreSQL.
- A privacy notice is shown before registration and linked from the app, and a public page with the
  features, prices, terms, refund policy and privacy notice is reachable before anything is sold.

---

## 10. Success Criteria

- The owner and the invited users run their days, and their software projects, in Mosaic instead of
  Obsidian, Super Productivity, Excalidraw and an issue tracker side by side.
- A change made on one device shows on the vault's other online devices within 2 seconds through a Mosaic
  server, within 5 seconds through Dropbox and within 15 seconds through OneDrive.
- No note is lost when two devices change it at the same time: both sides survive, as a conflict copy when
  the same lines changed.
- A Mosaic vault opens unchanged in Obsidian, and an Obsidian vault opens unchanged in Mosaic.
- The data stored by any remote, inspected directly, contains no note text, title, path or record field in
  plain form.
- An agent can carry an issue from creation to closed using only the CLI, and cannot read anything outside
  its projects.
- After a device is removed, it cannot read anything written afterwards.
- A downgrade never charges more than the plan the user chose.
- An account's devices stay signed in between uses, and a device removed from another loses access at
  once.
