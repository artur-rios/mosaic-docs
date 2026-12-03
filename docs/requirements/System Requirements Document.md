# System Requirements Document — Mosaic

## 1. Introduction

### 1.1 Purpose

This document specifies the functional and non-functional requirements for **Mosaic**: the app for
Android, Linux, Windows and the web (`mosaic-ui`) and the sync server (`mosaic-api`).

The concrete technology stack (platform and language versions, libraries, database and tooling) is defined
in the [Technology Stack Document](Technology%20Stack%20Document.md). This document states requirements
and refers to that one for specific technologies and versions rather than restating them.

"The system" means the app and the server together. Where a requirement belongs to one of them, it says
"the app" or "the server".

### 1.2 Scope

The requirements cover accounts and identity relayed to Heimdall, the end-to-end encrypted vault, devices,
live sync, notes, diagrams and drawings, projects and boards, tasks, the Today dashboard, the calendar,
Pomodoro sessions and the Trash. Platform concerns (scaffolding, configuration, health, CI and delivery)
are in the [Operations & Infrastructure Document](Operations%20%26%20Infrastructure%20Document.md).

### 1.3 Definitions

The domain terms are defined in the [Vision Document](Vision%20Document.md#13-definitions-and-acronyms).
The terms below are specific to this document.

| Term | Definition |
| --- | --- |
| **Item** | The server's unit of storage: one note, drawing, attachment, folder marker or record, identified by a random identifier made on the device, stored as encrypted revisions |
| **Record** | A database entry of the app that syncs as one item: a project, column, task, today plan, event, calendar subscription, Pomodoro session, Pomodoro settings or pin |
| **Envelope** | The vault key encrypted with a key derived from the passphrase or the recovery key, with the derivation's salt and parameters |
| **Access token** | A short-lived token the server issues to a device session and accepts on every protected request |
| **Renewal token** | A long-lived, single-use token a device exchanges for a new access token and a new renewal token |
| **Change feed** | The list of items whose current revision is newer than a revision number the device names |
| **Pairing** | A short-lived exchange through which an unlocked device lets a new device sign in and receive the vault key |
| **Pass-through** | The server endpoint that fetches a calendar feed for the web version and stores nothing |
| **Merge base** | The last version of a note a device synced, kept on the device for three-way merges |

---

## 2. System Overview

```mermaid
graph LR
    subgraph Clients
        D[Desktop app<br/>Windows, Linux]
        A[Android app]
        W[Web version<br/>PWA]
    end

    subgraph App["mosaic (on each device)"]
        UI[Features:<br/>notes, tasks, calendar,<br/>Pomodoro, dashboard]
        CR[Encryption]
        SY[Sync and merge]
        ST[Record store and<br/>vault store]
    end

    subgraph Server["mosaic-api"]
        AU[Identity relay and<br/>device sessions]
        VA[Vault envelopes<br/>and pairings]
        IT[Items, revisions<br/>and change feed]
        HUB[Live updates hub]
        PT[Calendar pass-through]
        JOB[Trash purge job]
    end

    subgraph Infrastructure
        DB[(PostgreSQL)]
        FS[(Storage volume)]
        HE[Heimdall]
        CAL[Calendar providers]
    end

    D --> UI
    A --> UI
    W --> UI
    UI --> ST
    UI --> SY
    SY --> CR
    SY --> IT
    SY --> HUB
    UI --> AU
    UI --> VA
    UI --> CAL
    W --> PT
    AU --> HE
    AU --> DB
    VA --> DB
    IT --> DB
    IT --> FS
    JOB --> DB
    JOB --> FS
    PT --> CAL
```

---

## 3. Functional Requirements

### 3.1 Accounts and Identity (AC)

| ID | Requirement |
| --- | --- |
| FR-AC-01 | The server shall relay a registration (name, email, password and invitation code) to Heimdall's registration in Mosaic's scope. |
| FR-AC-02 | The server shall relay an invitation code check to Heimdall and report only whether the code is valid for Mosaic's scope. |
| FR-AC-03 | The server shall relay a sign-in with email and password to Heimdall in Mosaic's scope. |
| FR-AC-04 | The server shall relay the completion of a two-factor challenge, and the resending of its email code, to Heimdall when a sign-in returns a challenge. |
| FR-AC-05 | The server shall relay a Google sign-in, with an invitation code when it is the identity's first, to Heimdall in Mosaic's scope. |
| FR-AC-06 | The server shall relay password recovery requests and password resets to Heimdall, answering a recovery request the same way whether or not the address is registered. |
| FR-AC-07 | The app shall provide a password-reset page that Heimdall's reset email opens. |
| FR-AC-08 | The server shall create a Mosaic account linked to the Heimdall identity the first time that identity signs in. |
| FR-AC-09 | The server shall, after every successful sign-in, register the device (name and platform) and issue it a device session: an access token and a renewal token. |
| FR-AC-10 | The server shall exchange a valid renewal token for a new access token and a new renewal token, invalidating the one used. |
| FR-AC-11 | The server shall, on every renewal, confirm with Heimdall that the identity is still an active User or Scope Admin of Mosaic's scope, and end the device session otherwise. |
| FR-AC-12 | The server shall refuse any protected request whose access token is missing, expired, or belongs to an ended device session. |
| FR-AC-13 | The server shall end the calling device's session when the device signs out, relaying Google sign-out to Heimdall for Google identities. |
| FR-AC-14 | The server shall return the account's details: the identity's name and email, the account's creation date and its storage use against its quota. |
| FR-AC-15 | The server shall close an account only after the caller re-authenticates through Heimdall, deleting every item, revision, envelope, device, session and pairing of the account immediately. |
| FR-AC-16 | The app shall show the privacy notice before registration and link it from the account screen. |
| FR-AC-17 | The server shall answer 503 when Heimdall is unavailable or answers in an unexpected way, and never pass Heimdall's error text or credentials on to the app. |

### 3.2 Vault and Encryption (VK)

| ID | Requirement |
| --- | --- |
| FR-VK-01 | The app shall create a random vault key on the first unlocked device of an account that has no vault. |
| FR-VK-02 | The app shall wrap the vault key with a key derived from the vault passphrase by Argon2id and send only the wrapped key, the salt and the derivation parameters to the server. |
| FR-VK-03 | The server shall store an account's passphrase envelope and recovery envelope, and refuse to create a vault for an account that already has one. |
| FR-VK-04 | The app shall generate a recovery key at vault creation, wrap the vault key with it, show it once, and require the user to confirm they saved it before continuing. |
| FR-VK-05 | The app shall state, at vault creation and whenever the recovery key is shown, that losing both the passphrase and the recovery key makes the vault unrecoverable. |
| FR-VK-06 | The app shall let the user choose the vault folder on Windows, Linux and Android, either empty or already holding notes, such as an Obsidian vault. |
| FR-VK-07 | The app shall unlock the vault on a device by unwrapping the passphrase envelope with the passphrase on the device. |
| FR-VK-08 | The app shall keep the unlocked vault key in the platform's secure storage (in the browser, wrapped by a non-extractable key), so the passphrase is asked once per device. |
| FR-VK-09 | The app shall let an unlocked device show a QR code that lets a new device sign in and receive the vault key, encrypted to a key only the new device holds. |
| FR-VK-10 | The server shall relay a pairing between the two devices without being able to read the vault key it carries, and expire an unclaimed pairing after its configured lifetime. |
| FR-VK-11 | The app shall change the vault passphrase, after checking the current one, by re-wrapping the vault key and replacing only the passphrase envelope. |
| FR-VK-12 | The app shall unlock the vault with the recovery key and then require a new passphrase, replacing the passphrase envelope. |
| FR-VK-13 | The app shall encrypt every item's content and name with the vault key before sending it to the server. |
| FR-VK-14 | The system shall never send a passphrase, a vault key, a recovery key or plaintext of an item to the server. |

### 3.3 Devices (DV)

| ID | Requirement |
| --- | --- |
| FR-DV-01 | The server shall list an account's devices with their name, platform, sign-in date and last activity, marking the calling device. |
| FR-DV-02 | The server shall let a device sign out another device of the same account, ending its session. |
| FR-DV-03 | The server shall tell a signed-out device over its live connection, and close that connection. |
| FR-DV-04 | The app shall, when its session is ended from another device, remove the vault key and the device session from the device, and in the browser its cached copy of the vault, leaving the vault folder of an installed app in place. |

### 3.4 Sync (SY)

| ID | Requirement |
| --- | --- |
| FR-SY-01 | The server shall store an uploaded item revision only when it names the item's current revision as its base, or no base for a new item. |
| FR-SY-02 | The server shall refuse an upload based on a stale revision with a conflict response naming the current revision. |
| FR-SY-03 | The app shall, on a refused upload, download the current revision, merge it with its own change and upload again. |
| FR-SY-04 | The app shall merge concurrent changes to a note with a three-way merge against the note's merge base. |
| FR-SY-05 | The app shall, when both sides changed the same lines of a note, keep its own version in the note and write the other version next to it as a conflict copy named after the note, the other device and the date. |
| FR-SY-06 | The app shall merge concurrent changes to a record field by field, the later change to each field winning. |
| FR-SY-07 | The app shall, when both sides changed a drawing or an attachment, keep both, the other version as a conflict copy. |
| FR-SY-08 | The app shall keep, for each note, the last version it synced as the note's merge base. |
| FR-SY-09 | The server shall number revisions with one increasing sequence per account and return, from a given revision number, every item whose current revision is newer. |
| FR-SY-10 | The server shall announce every new revision to the account's other connected devices, with the item identifiers and revision numbers only. |
| FR-SY-11 | The app shall fetch announced revisions at once, and on every connection fetch the change feed from the last revision it saw. |
| FR-SY-12 | The server shall keep only the current revision of each item. |
| FR-SY-13 | The server shall refuse an item revision larger than the configured item limit (50 MB on the hosted service). |
| FR-SY-14 | The server shall refuse an upload that would take the account's stored total past the configured quota (1 GB on the hosted service). |
| FR-SY-15 | The app shall keep working offline, queue its changes, and upload them when the connection returns. |
| FR-SY-16 | The app shall show the sync state: synced, syncing, offline, or failing with its reason. |
| FR-SY-17 | The app shall detect changes made to the vault folder by other apps, by modification time or content hash, when it starts and when it returns to the foreground, and index and sync them. |
| FR-SY-18 | The web version shall keep downloaded notes and files in the Origin Private File System and records in SQLite, and open and work offline when installed. |
| FR-SY-19 | The app shall let the user open a conflict copy beside its note and delete it once resolved. |

### 3.5 Notes (NO)

| ID | Requirement |
| --- | --- |
| FR-NO-01 | The app shall create a note in a chosen folder of the vault. |
| FR-NO-02 | The app shall create a note from a template, copying the template's content. |
| FR-NO-03 | The app shall treat the notes of the folder chosen as the templates folder as templates. |
| FR-NO-04 | The app shall offer a live preview mode, where Markdown formatting is shown as it is typed outside the line being edited. |
| FR-NO-05 | The app shall offer edit and read modes, switched by one action. |
| FR-NO-06 | The app shall offer a formatting toolbar that can be turned on and off. |
| FR-NO-07 | The app shall store the writing mode and the toolbar setting on each device, without syncing them. |
| FR-NO-08 | The app shall save notes as plain Markdown, leaving every part the user did not change byte for byte as it was. |
| FR-NO-09 | The app shall show the vault as a file tree and create, rename, move and delete folders. |
| FR-NO-10 | The app shall, when a note, drawing or attachment is renamed or moved, update every link and embed to it in the vault. |
| FR-NO-11 | The app shall support Obsidian's link and embed syntax: `[[Note]]`, `[[Note|alias]]`, `[[Note#Heading]]` and `![[file]]`. |
| FR-NO-12 | The app shall show a note's backlinks. |
| FR-NO-13 | The app shall index `#tags` in notes, ignoring case, and list the notes with a given tag. |
| FR-NO-14 | The app shall search the full text of the vault. |
| FR-NO-15 | The web version shall search only the notes it has downloaded and say so in the search results. |
| FR-NO-16 | The app shall add an attachment to the vault by picking, dropping or pasting a file, insert an embed for it in the note, and show images and PDFs inside notes. |
| FR-NO-17 | The app shall refuse a note, folder, drawing or attachment name that is empty, already used in its folder, contains `\ / : * ? " < > |`, is a name Windows reserves, or ends with a space or a period. |
| FR-NO-18 | The app shall pin and unpin notes. |
| FR-NO-19 | The app shall rebuild the vault index from the files on request and whenever the index is missing. |

### 3.6 Diagrams and Drawings (DG)

| ID | Requirement |
| --- | --- |
| FR-DG-01 | The app shall render Mermaid code blocks as diagrams in live preview and read mode, as they are typed. |
| FR-DG-02 | The app shall show the rendering error in place of an invalid diagram, leaving the rest of the note intact. |
| FR-DG-03 | The app shall render diagrams in the colors of the current light or dark theme. |
| FR-DG-04 | The app shall create a drawing as an `.excalidraw` file in a chosen folder. |
| FR-DG-05 | The app shall open a drawing in a full-screen canvas and save it to its file. |
| FR-DG-06 | The app shall show an embedded drawing, `![[name.excalidraw]]`, as a preview inside the note, opening the canvas when clicked. |
| FR-DG-07 | The app shall export a Mermaid diagram as PNG or SVG. |
| FR-DG-08 | The app shall export a drawing as PNG or SVG. |

### 3.7 Projects and Boards (PJ)

| ID | Requirement |
| --- | --- |
| FR-PJ-01 | The app shall create a project with a name unique in the account, ignoring case. |
| FR-PJ-02 | The app shall rename a project, keeping its name unique. |
| FR-PJ-03 | The system shall give every account exactly one Inbox, created with the vault, which cannot be deleted. |
| FR-PJ-04 | The app shall give every new project, the Inbox included, the columns *To do*, *Doing* and *Done*. |
| FR-PJ-05 | The app shall add a column to a board that has fewer than 8 columns. |
| FR-PJ-06 | The app shall rename a column, keeping its name unique in its board. |
| FR-PJ-07 | The app shall reorder a board's columns. |
| FR-PJ-08 | The app shall remove a column from a board that has more than 2 columns, asking which column its tasks move to and suggesting the one to its left. |
| FR-PJ-09 | The app shall list the account's projects with their count of open tasks. |
| FR-PJ-10 | The app shall, when a project is deleted, ask whether its tasks move to the Inbox or go to the Trash with it. |

### 3.8 Tasks (TK)

| ID | Requirement |
| --- | --- |
| FR-TK-01 | The app shall create a task with a required title of at most 200 characters, in the chosen project or else the Inbox, in its board's first column. |
| FR-TK-02 | The app shall store a task's description as Markdown. |
| FR-TK-03 | The app shall store an optional due date, with an optional time, on a task. |
| FR-TK-04 | The app shall store tags on a task, ignoring case. |
| FR-TK-05 | The app shall store an optional Pomodoro estimate of at least 1 session on a task. |
| FR-TK-06 | The app shall link a task to any number of notes and open them from the task. |
| FR-TK-07 | The app shall store subtasks as a checklist on a task. |
| FR-TK-08 | The app shall move a task to another project, into that board's first column. |
| FR-TK-09 | The app shall show a project's tasks as a to-do list and as a board, both views of the same tasks. |
| FR-TK-10 | The app shall move a task between columns and reorder it within a column, by dragging or by keyboard. |
| FR-TK-11 | The app shall mark a task done when it moves to its board's last column, and move it to the last column when it is marked done in the list. |
| FR-TK-12 | The app shall reopen a task that moves out of its board's last column. |
| FR-TK-13 | The app shall repeat a task on a schedule: chosen days of the week, a day of the month, or every set number of days, weeks or months. |
| FR-TK-14 | The app shall repeat a task a set number of days after its completion. |
| FR-TK-15 | The app shall, when an occurrence of a repeating task is completed, create the next occurrence with its new due date in the board's first column, keeping one open occurrence at a time. |
| FR-TK-16 | The app shall stop a task from repeating, keeping its current occurrence. |
| FR-TK-17 | The app shall turn a checklist line into a task titled with the line's text, in the Inbox unless the user picks a project, and rewrite the line as a link to the task. |
| FR-TK-18 | The app shall never show checklist lines on the dashboard, in lists, on boards or on the calendar, and ticking one shall change only its note. |

### 3.9 Today Dashboard (TD)

| ID | Requirement |
| --- | --- |
| FR-TD-01 | The app shall open on the Today dashboard on every platform. |
| FR-TD-02 | The app shall list on the dashboard every open task due today or overdue, from every project, marking overdue ones. |
| FR-TD-03 | The app shall list on the dashboard every open task planned for today or for an earlier day. |
| FR-TD-04 | The app shall add any open task to today in one action, from the dashboard, a list or a board. |
| FR-TD-05 | The app shall remove a planned task from today. |
| FR-TD-06 | The app shall list on the dashboard today's events, Mosaic's own and those of subscribed calendars. |
| FR-TD-07 | The app shall show on the dashboard the recent and pinned notes and an action to create a note. |
| FR-TD-08 | The app shall link from the dashboard to the calendar, the boards, the drawings and the Pomodoro view. |
| FR-TD-09 | The app shall start a Pomodoro session from the dashboard in one action, alone or for a listed task. |

### 3.10 Calendar (CA)

| ID | Requirement |
| --- | --- |
| FR-CA-01 | The app shall show the calendar in month, week, day and agenda views. |
| FR-CA-02 | The app shall create an event with a title, a start and an end or an all-day date, and optionally a place, notes, reminders and a repeat rule. |
| FR-CA-03 | The app shall edit an event. |
| FR-CA-04 | The app shall notify on the device at each reminder of an event. |
| FR-CA-05 | The app shall show the occurrences of a repeating event. |
| FR-CA-06 | The app shall show every task with a due date on the calendar on that date. |
| FR-CA-07 | The app shall change a task's due date when the task is dragged to another day, keeping its time. |
| FR-CA-08 | The app shall add a calendar subscription from a name and an `http` or `https` iCalendar address. |
| FR-CA-09 | The installed apps shall fetch subscribed calendars directly, keep their events as a local cache, and refresh them periodically and on request. |
| FR-CA-10 | The app shall show the events of subscribed calendars without letting them be edited. |
| FR-CA-11 | The server shall fetch a calendar feed for the web version and return it without storing it, refusing addresses that are not `http` or `https` or resolve to a private or local network, and bounding the response's size and time. |
| FR-CA-12 | The web version shall state, when a subscription is added, that the server sees the calendar in transit. |
| FR-CA-13 | The app shall remove a subscription and its cached events. |

### 3.11 Pomodoro (PO)

| ID | Requirement |
| --- | --- |
| FR-PO-01 | The app shall start a focus session on its own. |
| FR-PO-02 | The app shall start a focus session tied to a task. |
| FR-PO-03 | The app shall store a running session's end time and compute the remaining time from the clock. |
| FR-PO-04 | The app shall schedule a system notification for a session's end on every signed-in device. |
| FR-PO-05 | The app shall allow at most one running session per account, asking whether to stop the running one before starting another. |
| FR-PO-06 | The app shall pause, resume and stop a running session from any signed-in device. |
| FR-PO-07 | The system shall show a session's changes on the account's other online devices through the live updates. |
| FR-PO-08 | The app shall offer a short break after a focus session, and a long break after the configured number of focus sessions. |
| FR-PO-09 | The app shall store the account's Pomodoro settings: focus, short break and long break lengths and the sessions before a long break, defaulting to 25, 5 and 15 minutes and 4. |
| FR-PO-10 | The app shall show the focus time per day, per project and per task. |
| FR-PO-11 | The app shall count a completed focus session tied to a task against the task's estimate and show the count beside it. |

### 3.12 Trash (TR)

| ID | Requirement |
| --- | --- |
| FR-TR-01 | The app shall move a deleted note, drawing, attachment, folder, task, project or event to the Trash. |
| FR-TR-02 | The app shall list the Trash with each item's deletion date and the days left before it is purged. |
| FR-TR-03 | The app shall restore an item from the Trash to where it was, recreating a missing folder, and putting a task whose project is gone in the Inbox. |
| FR-TR-04 | The system shall delete an item from the Trash permanently on request, removing it from the server. |
| FR-TR-05 | The server shall mark an item as trashed, with its deletion time, in metadata it can read. |
| FR-TR-06 | The server shall purge, once a day, every item trashed more than 30 days earlier, whether or not a device is online. |

---

## 4. Data Model

### 4.0 Identifier Strategy

Every item is identified by a random UUID (version 4) that the device generates when it creates the item, so
the identifier tells the server nothing about the item. The server's tables use internal `bigint` keys, as
Heimdall's do, and expose only public UUIDs: an item's device-generated identifier, and a server-generated
public identifier for accounts, devices and pairings. An account is linked to its Heimdall identity by
Heimdall's public identity UUID. The app's own SQLite tables use the item UUIDs as their keys, so a record
has the same identifier on every device and on the server.

### 4.1 Entity Relationship Diagram

Server (`mosaic-api`, PostgreSQL):

```mermaid
erDiagram
    ACCOUNT ||--|{ VAULT_ENVELOPE : "has 2 when the vault exists"
    ACCOUNT ||--o{ DEVICE : has
    DEVICE ||--o| DEVICE_SESSION : "signs in with"
    ACCOUNT ||--o{ ITEM : stores
    ITEM ||--|| REVISION : "has current"
    ACCOUNT ||--o{ PAIRING : starts
    DEVICE ||--o{ PAIRING : creates
```

App (each device, SQLite; every record syncs as one item):

```mermaid
erDiagram
    PROJECT ||--|{ BOARD_COLUMN : "has 2 to 8"
    PROJECT ||--o{ TASK : contains
    BOARD_COLUMN ||--o{ TASK : holds
    TASK ||--o{ SUBTASK : has
    TASK ||--o| RECURRENCE : "repeats by"
    TASK ||--o| TODAY_PLAN : "is planned by"
    TASK ||--o{ TASK_NOTE_LINK : "links"
    TASK ||--o{ POMODORO_SESSION : "is focused by"
    CALENDAR_SUBSCRIPTION ||--o{ SUBSCRIBED_EVENT : caches
    VAULT_FILE ||--o{ NOTE_LINK : "links from"
    VAULT_FILE ||--o{ NOTE_TAG : "is tagged"
    VAULT_FILE ||--o| SYNC_STATE : "syncs by"
```

### 4.2 Account (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| PublicId | uuid | Required, unique | Exposed identifier |
| HeimdallIdentityId | uuid | Required, unique | Heimdall's public identity UUID |
| NextRevision | bigint | Required, starts at 1 | The account's revision sequence |
| StoredBytes | bigint | Required, ≥ 0 | Total size of current revisions |
| CreatedAt | timestamptz | Required | When the account was created |

### 4.3 VaultEnvelope (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| AccountId | bigint | Required, FK | Owning account |
| Kind | enum | `Passphrase` or `Recovery`; unique per account | Which secret wraps the key |
| WrappedKey | bytea | Required | The vault key, encrypted |
| Salt | bytea | Required | Argon2id salt |
| OpsLimit | integer | Required | Argon2id operations limit |
| MemLimit | bigint | Required | Argon2id memory limit |
| UpdatedAt | timestamptz | Required | Last replacement |

### 4.4 Device (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| PublicId | uuid | Required, unique | Exposed identifier |
| AccountId | bigint | Required, FK | Owning account |
| Name | text | Required, at most 100 characters | Shown in the device list; defaults to the platform and model |
| Platform | enum | `Android`, `Linux`, `Windows` or `Web` | |
| SignedInAt | timestamptz | Required | |
| LastActiveAt | timestamptz | Required | Updated on renewal and on sync |

### 4.5 DeviceSession (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| DeviceId | bigint | Required, FK, unique | One session per device |
| RenewalTokenHash | bytea | Required | Hash of the current renewal token |
| RenewalExpiresAt | timestamptz | Required | When the renewal token stops working |
| EndedAt | timestamptz | Optional | Set when the session ends |

### 4.6 Item (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| PublicId | uuid | Required, unique per account | Generated on the device |
| AccountId | bigint | Required, FK | Owning account |
| CurrentRevision | bigint | Required | Number of the current revision |
| Size | bigint | Required, ≤ item limit | Size of the current encrypted content |
| TrashedAt | timestamptz | Optional | Set when the item is in the Trash |
| UpdatedAt | timestamptz | Required | Time of the current revision |

### 4.7 Revision (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| ItemId | bigint | Required, FK, unique | Only the current revision is kept |
| Number | bigint | Required, unique per account | From the account's sequence |
| StorageKey | text | Required | Where the encrypted content is in the storage volume |
| DeviceId | bigint | Required, FK | The device that uploaded it |
| CreatedAt | timestamptz | Required | |

### 4.8 Pairing (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| PublicId | uuid | Required, unique | In the QR code |
| AccountId | bigint | Required, FK | |
| CreatorDeviceId | bigint | Required, FK | The unlocked device |
| SecretHash | bytea | Required | Hash of the one-time secret in the QR code |
| RequesterPublicKey | bytea | Optional | The new device's public key |
| RequesterDeviceName | text | Optional | |
| RequesterPlatform | enum | Optional | |
| EncryptedVaultKey | bytea | Optional | The vault key, encrypted to the requester's key |
| Status | enum | `Open`, `Requested`, `Approved`, `Claimed`, `Expired` | |
| ExpiresAt | timestamptz | Required | Created time plus the configured lifetime |

### 4.9 Project and BoardColumn (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Project.Id | uuid | Primary key | |
| Project.Name | text | Required, unique per account ignoring case | |
| Project.IsInbox | boolean | Exactly one true per account | |
| Project.CreatedAt | timestamp | Required | |
| BoardColumn.Id | uuid | Primary key | |
| BoardColumn.ProjectId | uuid | Required | |
| BoardColumn.Name | text | Required, unique per project | |
| BoardColumn.Position | integer | Required; 2 to 8 columns per project | First receives new tasks; last holds done tasks |

### 4.10 Task, Subtask, Recurrence and TodayPlan (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Task.Id | uuid | Primary key | |
| Task.ProjectId | uuid | Required | |
| Task.ColumnId | uuid | Required, a column of the project | |
| Task.Position | real | Required | Order within the column |
| Task.Title | text | Required, at most 200 characters | |
| Task.Description | text | Optional, Markdown | |
| Task.DueDate | date | Optional | |
| Task.DueTime | time | Optional, only with a due date | |
| Task.Tags | text list | Optional, compared ignoring case | |
| Task.PomodoroEstimate | integer | Optional, ≥ 1 | |
| Task.CompletedAt | timestamp | Set while in the last column | |
| Subtask.Id, TaskId, Text, Done, Position | uuid, uuid, text, boolean, real | Text required | |
| Recurrence.TaskId | uuid | Primary key | |
| Recurrence.Kind | enum | `Schedule` or `AfterCompletion` | |
| Recurrence.Weekdays, DayOfMonth, Interval, IntervalUnit | various | Per kind; interval ≥ 1 | Schedule rule |
| Recurrence.DaysAfterCompletion | integer | ≥ 1 for `AfterCompletion` | |
| TodayPlan.TaskId | uuid | Primary key | |
| TodayPlan.Date | date | Required | The day the task was planned for |
| TaskNoteLink.TaskId, NotePath | uuid, text | Unique pair | Link from a task to a note |

### 4.11 Event, CalendarSubscription and SubscribedEvent (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Event.Id | uuid | Primary key | |
| Event.Title | text | Required | |
| Event.Start, End | timestamp | Required, End after Start, unless all-day | |
| Event.AllDayDate | date | Set for all-day events | |
| Event.Place, Notes | text | Optional | |
| Event.Reminders | duration list | Optional | Offsets before the start |
| Event.RepeatRule | text | Optional, an iCalendar RRULE | |
| CalendarSubscription.Id | uuid | Primary key | |
| CalendarSubscription.Name | text | Required | |
| CalendarSubscription.Address | text | Required, `http` or `https` | Encrypted like any record |
| CalendarSubscription.Color | text | Required | |
| SubscribedEvent | — | Device cache only, never synced | Parsed events of a subscription |

### 4.12 PomodoroSession and PomodoroSettings (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| PomodoroSession.Id | uuid | Primary key | |
| PomodoroSession.Kind | enum | `Focus`, `ShortBreak`, `LongBreak` | |
| PomodoroSession.TaskId | uuid | Optional | |
| PomodoroSession.StartedAt, EndsAt | timestamp | Required | |
| PomodoroSession.PausedAt | timestamp | Set while paused | Remaining time is kept from it |
| PomodoroSession.State | enum | `Running`, `Paused`, `Completed`, `Stopped`; at most one `Running` or `Paused` per account | |
| PomodoroSettings.FocusMinutes, ShortBreakMinutes, LongBreakMinutes | integer | Each ≥ 1 | Defaults 25, 5, 15 |
| PomodoroSettings.SessionsBeforeLongBreak | integer | ≥ 1 | Default 4 |

### 4.13 Vault index and sync state (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| VaultFile.Path | text | Primary key, relative to the vault | Note, drawing, attachment or folder |
| VaultFile.ItemId | uuid | Required, unique | Its item on the server |
| VaultFile.ModifiedAt, Hash | timestamp, text | Required | For detecting outside changes |
| VaultFile.Pinned | boolean | | Pins sync as a record |
| NoteLink.FromPath, ToTarget | text | | Links and embeds, for backlinks and renames |
| NoteTag.Path, Tag | text | Tag lowercased | |
| Search index | FTS5 table | | Full text of notes |
| SyncState.ItemId, Revision, MergeBase | uuid, bigint, blob | | Last synced revision and, for notes, the merge base |

---

## 5. API and Live Updates Overview

All endpoints are served by `mosaic-api` under `/api`, over HTTPS, and return the `DataOutput` envelope.
Anonymous endpoints are rate-limited. Every other endpoint needs a device session's access token.

### 5.1 Identity Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| POST | `/api/auth/invitations/check` | Is an invitation code valid for Mosaic's scope | FR-AC-02 |
| POST | `/api/auth/register` | Register with an invitation, then sign in the device | FR-AC-01, FR-AC-08, FR-AC-09 |
| POST | `/api/auth/login` | Sign in with email and password; returns a device session or a two-factor challenge | FR-AC-03, FR-AC-08, FR-AC-09 |
| POST | `/api/auth/2fa/verify` | Complete a two-factor challenge; returns a device session | FR-AC-04, FR-AC-09 |
| POST | `/api/auth/2fa/challenge/resend` | Resend a challenge's email code | FR-AC-04 |
| POST | `/api/auth/google` | Sign in or register with a Google ID token | FR-AC-05, FR-AC-08, FR-AC-09 |
| POST | `/api/auth/password-recovery` | Request a password-reset email | FR-AC-06 |
| POST | `/api/auth/password-reset` | Reset the password with the emailed token | FR-AC-06 |
| POST | `/api/sessions/renew` | Exchange a renewal token for new tokens | FR-AC-10, FR-AC-11 |
| DELETE | `/api/sessions/current` | Sign out the calling device | FR-AC-13 |

### 5.2 Account Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| GET | `/api/accounts/me` | Account details and storage use | FR-AC-14 |
| DELETE | `/api/accounts/me` | Close the account after re-authentication | FR-AC-15 |

### 5.3 Vault and Pairing Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| GET | `/api/vault` | Whether a vault exists, and its envelopes | FR-VK-07, FR-VK-12 |
| POST | `/api/vault` | Create the vault: both envelopes | FR-VK-01 through FR-VK-04 |
| PUT | `/api/vault/passphrase-envelope` | Replace the passphrase envelope | FR-VK-11, FR-VK-12 |
| POST | `/api/pairings` | Open a pairing from an unlocked device | FR-VK-09 |
| PUT | `/api/pairings/{id}/request` | The new device sends its public key with the QR secret (anonymous) | FR-VK-09, FR-VK-10 |
| GET | `/api/pairings/{id}` | The creator reads the request | FR-VK-10 |
| PUT | `/api/pairings/{id}/approval` | The creator approves with the encrypted vault key | FR-VK-09, FR-VK-10 |
| POST | `/api/pairings/{id}/claim` | The new device claims the encrypted key and a device session (anonymous, with the QR secret) | FR-VK-09, FR-VK-10, FR-AC-09 |

### 5.4 Device Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| GET | `/api/devices` | List the account's devices | FR-DV-01 |
| DELETE | `/api/devices/{id}` | Sign out another device | FR-DV-02, FR-DV-03 |

### 5.5 Sync Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| GET | `/api/changes?since={revision}` | The change feed | FR-SY-09, FR-SY-11 |
| PUT | `/api/items/{id}` | Upload a revision: base revision, trashed time and encrypted content | FR-SY-01, FR-SY-02, FR-SY-13, FR-SY-14, FR-TR-05 |
| GET | `/api/items/{id}/content` | Download the current revision's encrypted content | FR-SY-03, FR-SY-11 |
| DELETE | `/api/items/{id}` | Delete an item permanently | FR-TR-04 |

### 5.6 Calendar Endpoint

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| POST | `/api/calendar-feed` | Fetch a feed for the web version (`{ address }`) | FR-CA-11 |

### 5.7 Live Updates Hub

`/hubs/sync`, SignalR, authenticated by the access token.

| Message | Direction | Content | Requirement |
| --- | --- | --- | --- |
| `ItemsChanged` | Server → devices | Item identifiers and revision numbers | FR-SY-10, FR-PO-07 |
| `DeviceSignedOut` | Server → device | Sent to the signed-out device before closing its connection | FR-DV-03 |
| `PairingRequested` | Server → creator device | A new device asked to pair | FR-VK-10 |

---

## 6. Non-Functional Requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | The system shall show a change on the account's other online devices within 2 seconds on the hosted service. |
| NFR-02 | Performance | The app shall return full-text search results within 500 ms in a vault of 10,000 notes on a PC. |
| NFR-03 | Performance | The app shall open to the Today dashboard within 2 seconds on a PC. |
| NFR-04 | Security | The server shall store no plaintext of any item, name or record; a test inspects the stored data. |
| NFR-05 | Security | The system shall carry all traffic between the app, the server and Heimdall over TLS. |
| NFR-06 | Security | The app shall derive keys from the passphrase and the recovery key with Argon2id at parameters stored in each envelope, so they can be raised later. |
| NFR-07 | Privacy | The server shall see only identifiers, revision numbers, sizes, change times and trash times of items. |
| NFR-08 | Security | The server shall rate-limit the anonymous endpoints per address and per account. |
| NFR-09 | Security | Access tokens shall expire within minutes and renewal tokens be single-use; the lifetimes are configured. |
| NFR-10 | Security | The server shall never log tokens, passwords, codes, envelopes, encrypted contents or calendar addresses. |
| NFR-11 | Availability | The free invite-only hosted service has no availability guarantee. |
| NFR-12 | Recoverability | The hosted service shall back up PostgreSQL and the storage volume daily, with a written restore procedure. |
| NFR-13 | Compatibility | A vault shall open unchanged in Obsidian after Mosaic has used it, and an Obsidian vault unchanged in Mosaic. |
| NFR-14 | Offline | The installed apps shall offer every feature offline except sign-in, pairing and subscription refresh; the installed web version shall work offline with the data it has downloaded. |
| NFR-15 | Usability | The web version shall be usable from a 360-pixel-wide phone screen to a desktop. |
| NFR-16 | Accessibility | Boards and lists shall be operable by keyboard. |
| NFR-17 | Maintainability | Each repository shall keep merged line coverage at or above 90%. |
| NFR-18 | Portability | The app shall run on Android, Linux, Windows and current browsers from one codebase, with platform code only behind the storage and secure storage interfaces. |
| NFR-19 | Security | The app shall load no code but its own build: no plugins or other outside code. |

---

## 7. Authorization Matrix

| Operation | Anonymous | User | Owner |
| --- | --- | --- | --- |
| Check an invitation, register, sign in, recover a password | ✅ | ✅ | ✅ |
| Read the privacy notice | ✅ | ✅ | ✅ |
| Renew a session, sign out | ❌ | ✅ | ✅ |
| Read or close the account | ❌ | ⚠️ own only | ⚠️ own only |
| Create the vault, read envelopes, change the passphrase | ❌ | ⚠️ own only | ⚠️ own only |
| Open or approve a pairing | ❌ | ⚠️ from an unlocked device of the account | ⚠️ same |
| Request or claim a pairing | ⚠️ with the QR secret, before expiry | ⚠️ same | ⚠️ same |
| List devices, sign out a device | ❌ | ⚠️ own devices only | ⚠️ own devices only |
| Read the change feed, upload, download, purge items | ❌ | ⚠️ own items only | ⚠️ own items only |
| Fetch a calendar feed through the pass-through | ❌ | ✅ | ✅ |
| Send invitations | ❌ | ❌ | ⚠️ in Heimdall, not in Mosaic |

Legend: ✅ allowed · ⚠️ allowed under the stated condition · ❌ denied.

Notes, tasks, projects, events and every other feature run on the device over the account's own data; the
server's only authorization over them is that an account reaches only its own items.

---

## 8. Deletion and Lifecycle Strategy

```mermaid
flowchart TD
    A[User deletes something] --> B{What?}
    B -->|Note, drawing, attachment,<br/>folder, task or event| T[Move to the Trash:<br/>item marked trashed]
    B -->|Project| P{Its tasks?}
    P -->|Move to Inbox| P1[Tasks move to the Inbox's<br/>first column]
    P -->|Delete with it| P2[Tasks move to the Trash]
    P1 --> T
    P2 --> T
    B -->|Inbox| X[Refused]
    B -->|Board column| C{Holds tasks?}
    C -->|No| C1[Column removed]
    C -->|Yes| C2[Tasks move to the chosen column,<br/>then the column is removed]
    B -->|Account| AC[Re-authenticate, then delete every<br/>server record of the account at once]
    T --> R{Within 30 days?}
    R -->|Restored| RS[Back where it was]
    R -->|Deleted permanently| PG[Purged from the server]
    R -->|30 days pass| PJ[Daily job purges it]
```

- Trashing is a revision like any other: the item's content stays encrypted, and the server records only
  the trash time it needs to purge.
- Restoring a task whose project was purged puts it in the Inbox's first column.
- A removed board column is not trashed; its tasks are moved first.
- Closing an account deletes the server's data at once, without the Trash; the vault folders already on
  devices are left in place.
- A pairing expires after its lifetime; a device session ends on sign-out, on sign-out from another device,
  on account closure, or when Heimdall no longer reports the identity as active.

---

## 9. Traceability

| Feature | Requirements |
| --- | --- |
| F-01 Accounts and invite-only access | FR-AC-01 through FR-AC-17 |
| F-02 End-to-end encrypted vault | FR-VK-01 through FR-VK-14 |
| F-03 Devices | FR-DV-01 through FR-DV-04 |
| F-04 Live sync | FR-SY-01 through FR-SY-19 |
| F-05 Notes | FR-NO-01 through FR-NO-19 |
| F-06 Diagrams and drawings | FR-DG-01 through FR-DG-08 |
| F-07 Projects and boards | FR-PJ-01 through FR-PJ-10 |
| F-08 Tasks | FR-TK-01 through FR-TK-18 |
| F-09 Today dashboard | FR-TD-01 through FR-TD-09 |
| F-10 Calendar | FR-CA-01 through FR-CA-13 |
| F-11 Pomodoro | FR-PO-01 through FR-PO-11 |
| F-12 Trash | FR-TR-01 through FR-TR-06 |

| Business Rule | Realized by |
| --- | --- |
| BR-01 | FR-AC-08 |
| BR-02 | FR-AC-01, FR-AC-03, FR-AC-05, FR-AC-06, FR-AC-11, FR-AC-12 |
| BR-03 | FR-AC-01, FR-AC-02, FR-AC-05 |
| BR-04 | FR-VK-03 |
| BR-05 | FR-VK-13, FR-VK-14, NFR-04 |
| BR-06 | FR-VK-02, FR-VK-07, FR-VK-14 |
| BR-07 | FR-VK-11 |
| BR-08 | FR-VK-04, FR-VK-05, FR-VK-12 |
| BR-09 | FR-VK-13, NFR-07 |
| BR-10 | FR-VK-07, FR-VK-09, FR-VK-10 |
| BR-11 | FR-NO-08, FR-NO-19 |
| BR-12 | FR-NO-10, FR-NO-11, NFR-13 |
| BR-13 | FR-SY-17 |
| BR-14 | FR-TK-18 |
| BR-15 | FR-TK-17 |
| BR-16 | FR-TK-01, FR-TK-08 |
| BR-17 | FR-PJ-03 |
| BR-18 | FR-TK-09 |
| BR-19 | FR-PJ-04, FR-PJ-05, FR-PJ-06, FR-PJ-07, FR-PJ-08 |
| BR-20 | FR-TK-01, FR-TK-11, FR-TK-12 |
| BR-21 | FR-PJ-08 |
| BR-22 | FR-TD-02, FR-TD-03, FR-TD-04 |
| BR-23 | FR-TK-13, FR-TK-14, FR-TK-15 |
| BR-24 | FR-CA-06, FR-CA-07 |
| BR-25 | FR-CA-10 |
| BR-26 | FR-CA-09, FR-CA-11, FR-CA-12 |
| BR-27 | FR-PO-05 |
| BR-28 | FR-PO-03, FR-PO-04, FR-PO-06, FR-PO-07 |
| BR-29 | FR-PO-11 |
| BR-30 | FR-SY-04, FR-SY-05, FR-SY-08 |
| BR-31 | FR-SY-06 |
| BR-32 | FR-SY-07 |
| BR-33 | FR-SY-01, FR-SY-02, FR-SY-03 |
| BR-34 | FR-TR-01, FR-TR-03, FR-TR-06 |
| BR-35 | FR-PJ-10 |
| BR-36 | FR-AC-15 |
| BR-37 | FR-SY-13, FR-SY-14 |
| BR-38 | FR-DV-01, FR-DV-02 |
| BR-39 | NFR-19 |
| BR-40 | FR-NO-07 |
