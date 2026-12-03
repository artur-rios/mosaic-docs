# Vision Document — Mosaic

## 1. Introduction

### 1.1 Purpose

This document establishes the vision for Mosaic: why it exists, who it serves, what it does at a high
level and the constraints it must respect. Mosaic is a second brain and a daily planner in one app: a
person's notes stay plain Markdown files in a vault they own, and a Today dashboard, tasks in projects with
list and kanban views, a calendar, Pomodoro sessions, Mermaid diagrams and Excalidraw drawings are built
around them, on Android, Linux, Windows and the web, kept in step by an end-to-end encrypted sync server.

### 1.2 Scope

Mosaic covers three repositories: `mosaic-ui`, the app for every platform; `mosaic-api`, the sync server,
which relays identity to Heimdall; and `mosaic-docs`, the home of these specifications and the backlog. The
first release covers the hosted service, free and invite-only, and the self-hosted server from the same image.

Out of scope for the first release:

- Apps for Apple devices (iOS and macOS): iPhone and Mac users use the web version.
- Two-way calendar sync: subscriptions to outside calendars are read-only.
- Plugins, now and later: every feature is built in.
- Payments: the hosted service is free.
- Public sign-up: registration needs an invitation, and only the owner sends them.
- Sharing notes or editing them together with other people.
- More than one vault per account.
- Setting up two-factor authentication or editing the Heimdall profile from Mosaic: both stay in
  Heimdall; Mosaic only completes a two-factor challenge at sign-in.

### 1.3 Definitions and Acronyms

| Term | Definition |
| --- | --- |
| **Account** | A person's Mosaic account, linked to exactly one Heimdall identity in Mosaic's scope, owning one vault and every record |
| **Vault** | The account's notes, drawings and attachments: a folder of plain files on each device, with an encrypted copy on the server |
| **Vault key** | The random key that encrypts all of an account's data; the server holds it only wrapped |
| **Vault passphrase** | The secret, separate from the Heimdall password, that unlocks the vault key on a device; it never leaves the device |
| **Recovery key** | A second way to unlock the vault key, shown once at vault creation |
| **Device** | One installation of the app, or one browser, signed in to an account |
| **Device session** | The revocable sign-in `mosaic-api` grants a device after a successful Heimdall sign-in |
| **Note** | A Markdown file in the vault |
| **Drawing** | An `.excalidraw` file in the vault |
| **Attachment** | Any other file in the vault shown in notes, such as an image or a PDF |
| **Checklist line** | A Markdown task line, `- [ ] text`, inside a note; part of the note, not a task |
| **Project** | A group of tasks with a list view and a board view |
| **Inbox** | The default project, which every account has and cannot delete |
| **Board** | A project's tasks shown in 2 to 8 columns; the first column receives new tasks and the last column holds done tasks |
| **Task** | A unit of work in a project |
| **Today plan** | A task added by hand to a given day |
| **Event** | An entry of Mosaic's own calendar |
| **Calendar subscription** | The private iCalendar address of an outside calendar, shown read-only |
| **Pomodoro session** | A focus or break period with a stored end time, alone or tied to a task |
| **Trash** | Deleted items, restorable for 30 days |
| **Revision** | One encrypted version of an item stored on the server |
| **Conflict copy** | The other device's version of a note or file, saved next to it when both changed the same part |
| **Owner** | The project owner, Scope Admin of Mosaic's scope in Heimdall, who runs the hosted service and sends invitations |
| **Heimdall** | The owner's identity service: registration, sign-in, invitations and authorization |
| **PWA** | Progressive web app: a web app installable from the browser that works offline |
| **E2E** | End-to-end encryption: data is encrypted on the user's devices and readable only there |

---

## 2. Problem Statement

A person who wants one place to organize their life runs several apps side by side: Obsidian for notes,
Super Productivity for tasks and focus sessions, Excalidraw for drawings, a calendar app for the schedule.
Each keeps its own data and none shows the whole day, so the day is planned across four screens and things
fall between them. The apps that do combine notes and tasks tend to keep notes in their own database,
where they do not outlive the app, or sync them through a service that can read them, which is a poor home
for a person's most private writing. And most of them stop at the desktop, or need a second product on the
phone.

---

## 3. Product Position Statement

| Attribute | Description |
| --- | --- |
| **For** | Anyone who wants one place to organize their life on Markdown files |
| **Who** | Needs their notes, tasks, schedule and focus time together, on a PC and a phone |
| **The Mosaic** | Is a second brain and daily planner app for Android, Linux, Windows and the web |
| **That** | Starts every day from one Today dashboard, keeps notes as plain files, and syncs every device within seconds |
| **Unlike** | Running Obsidian, Super Productivity, Excalidraw and a calendar app side by side |
| **Our product** | Builds every feature in, keeps the notes readable by any editor, and encrypts everything end to end so the server holding the vault cannot read it |

---

## 4. Stakeholders

| Stakeholder | Role | Concern |
| --- | --- | --- |
| User | Writes notes and runs their day in Mosaic | Their notes are safe, private and theirs; every device is up to date; nothing is lost |
| Owner | Builds Mosaic, runs the hosted service, sends invitations | A product they use daily themselves, on the infrastructure they already run, at no cost to users |
| Self-hoster | Runs their own server, Heimdall and PostgreSQL | One image and one Compose file; storing vaults without being able to read them |
| Heimdall | The identity service shared by the owner's applications | Mosaic stays a well-behaved consumer of one scope |
| Calendar providers | Serve the calendars users subscribe to | Their feeds are read, never written |

---

## 5. High-Level Architecture

```mermaid
C4Context
    title Mosaic — Context Diagram

    Person(user, "User", "Writes notes and plans the day on a PC, a phone or a browser")
    Person(owner, "Owner", "Runs the hosted service and sends invitations")
    System(app, "Mosaic app", "Android, Linux, Windows and web; encrypts and merges on the device")
    System(api, "mosaic-api", "Stores and relays encrypted revisions; relays identity to Heimdall")
    System_Ext(heimdall, "Heimdall", "Identity, invitations and authorization for Mosaic's scope")
    System_Ext(calendars, "Calendar providers", "Google, Outlook, iCloud and other iCalendar feeds")

    Rel(user, app, "Uses")
    Rel(owner, heimdall, "Sends invitations through heimdall-ui")
    Rel(app, api, "Signs in, syncs and receives live changes")
    Rel(api, heimdall, "Relays registration, sign-in and recovery")
    Rel(app, calendars, "Fetches subscribed calendars")
    Rel(api, calendars, "Relays a feed for the web version")
```

---

## 6. Core Features

| ID | Feature | Description |
| --- | --- | --- |
| F-01 | Accounts and invite-only access | Registration with an invitation, sign-in with a password (and a two-factor challenge) or Google, password recovery, a privacy notice, account closure; all through `mosaic-api` to Heimdall |
| F-02 | End-to-end encrypted vault | One vault per account, a vault passphrase that never leaves the device, a recovery key shown once, passphrase change and recovery |
| F-03 | Devices | Devices join with the passphrase or a QR code, are listed, and can be signed out from another device |
| F-04 | Live sync | Encrypted revisions, merges on the devices with conflict copies, live announcements, offline work, quotas, and changes made by other apps |
| F-05 | Notes | Markdown notes in folders, links and backlinks, tags, search, attachments, templates, pins, live preview or edit and read modes, a toolbar |
| F-06 | Diagrams and drawings | Mermaid diagrams drawn as typed, Excalidraw drawings in the vault and in notes, PNG and SVG export |
| F-07 | Projects and boards | Projects with an Inbox, boards of 2 to 8 columns that can be renamed, reordered, added and removed |
| F-08 | Tasks | Tasks with details, list and board views, done in the last column, repeating tasks, checklist lines turned into tasks |
| F-09 | Today dashboard | The home screen: today's tasks and events, notes, links to the tools and one-click Pomodoro |
| F-10 | Calendar | Month, week, day and agenda views; events; due-dated tasks rescheduled by dragging; read-only subscriptions |
| F-11 | Pomodoro | Sessions alone or for a task, synced across devices, breaks, settings and a focus history |
| F-12 | Trash | Deleted items restorable for 30 days, then purged by the server |

---

## 7. Domain Model Overview

```mermaid
erDiagram
    HEIMDALL_IDENTITY ||--o| ACCOUNT : "is linked to"
    ACCOUNT ||--|| VAULT : owns
    ACCOUNT ||--o{ DEVICE : "signs in"
    VAULT ||--o{ FOLDER : contains
    VAULT ||--o{ NOTE : contains
    VAULT ||--o{ DRAWING : contains
    VAULT ||--o{ ATTACHMENT : contains
    NOTE }o--o{ NOTE : links
    ACCOUNT ||--|{ PROJECT : has
    PROJECT ||--|{ COLUMN : "has 2 to 8"
    PROJECT ||--o{ TASK : contains
    COLUMN ||--o{ TASK : holds
    TASK ||--o{ SUBTASK : has
    TASK ||--o| RECURRENCE : "repeats by"
    TASK }o--o{ NOTE : "links to"
    ACCOUNT ||--o{ EVENT : has
    ACCOUNT ||--o{ CALENDAR_SUBSCRIPTION : has
    ACCOUNT ||--o{ POMODORO_SESSION : runs
    TASK ||--o{ POMODORO_SESSION : "is focused by"
```

Every account has at least one project, its Inbox, so the account-to-project relationship is one-to-many
with a mandatory side. Notes, drawings and attachments are files in the vault rather than database rows;
the device indexes them, and the server sees each of them only as encrypted revisions of an opaque item.

---

## 8. Roles Hierarchy

```mermaid
graph TD
    OWNER["Owner (Scope Admin of Mosaic's scope)"]
    USER["User"]
    ANON["Anonymous"]
    OWNER -->|invites through Heimdall| ANON
    ANON -->|registers with an invitation and becomes| USER
    OWNER -->|has every right of| USER
```

| Role | Relationship | Permissions |
| --- | --- | --- |
| **Anonymous** | Not signed in | Read the privacy notice; register with a valid invitation; sign in; recover a password |
| **User** | A Heimdall User in Mosaic's scope with a Mosaic account | Everything in their own account, nothing in any other |
| **Owner** | Scope Admin of Mosaic's scope, with their own Mosaic account | Everything a User may in their own account; sends invitations, from Heimdall's own app |

---

## 9. Constraints

- The platforms are Android, Linux, Windows and the web, built from one TypeScript codebase in Tauri and
  a .NET server, as the [Technology Stack Document](Technology%20Stack%20Document.md) defines.
- Identity is Heimdall's: Mosaic is one Heimdall scope, and the app reaches Heimdall only through
  `mosaic-api`.
- Everything is encrypted end to end: the server never receives a passphrase, a vault key or plaintext, and
  never merges content. The web version's calendar pass-through, which sees a feed in transit and stores
  nothing, is the one stated exception.
- Notes are plain Markdown files following Obsidian's link and embed syntax.
- Checklist lines live only in their notes.
- Boards have between 2 and 8 columns; the Inbox always exists.
- The hosted service is free and invite-only, with 1 GB of storage per account and 50 MB per attachment.
- The hosted service runs on the owner's infrastructure through yggdrasil and Jenkins; the server is also
  published as a Docker image for self-hosting next to Heimdall and PostgreSQL.
- A privacy notice is shown before registration and linked from the app.

---

## 10. Success Criteria

- The owner and the invited users run their days in Mosaic instead of Obsidian, Super Productivity and
  Excalidraw side by side.
- A change made on one device shows on the account's other online devices within 2 seconds.
- No note is lost when two devices change it at the same time: both sides survive, as a conflict copy when
  the same lines changed.
- A Mosaic vault opens unchanged in Obsidian, and an Obsidian vault opens unchanged in Mosaic.
- The server's stored data, inspected directly, contains no note text, title, path or record field in
  plain form.
- An account's devices stay signed in between uses, and a device signed out from another loses access at
  once.
