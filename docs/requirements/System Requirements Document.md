# System Requirements Document — Mosaic

## 1. Introduction

### 1.1 Purpose

This document specifies the functional and non-functional requirements for **Mosaic**: the app for
Android, Linux, Windows and the web and the command-line interface, which share one core (`mosaic-ui`),
and the sync server (`mosaic-api`).

The concrete technology stack (platform and language versions, libraries, database and tooling) is defined
in the [Technology Stack Document](Technology%20Stack%20Document.md). This document states requirements
and refers to that one for specific technologies and versions rather than restating them.

"The system" means the app, the CLI and the server together. Where a requirement belongs to one of them,
it says "the app", "the CLI" or "the server". "The app" covers the CLI too wherever the CLI offers the same
operation (FR-CL-02); "the remote" means whichever of a folder, Dropbox, OneDrive or a Mosaic server the
vault syncs through.

### 1.2 Scope

The requirements cover accounts and identity relayed to Heimdall, the end-to-end encrypted vault and its keys,
devices and agent devices, sync and its remotes, notes, diagrams and drawings, projects and boards, tasks,
issues and milestones, views, item history, the Today dashboard, the calendar, Pomodoro sessions, the Trash,
the command-line interface, and the paid plans of the hosted server. Platform concerns (scaffolding,
configuration, health, CI and delivery) are in the [Operations & Infrastructure
Document](Operations%20%26%20Infrastructure%20Document.md).

### 1.3 Definitions

The domain terms are defined in the [Vision Document](Vision%20Document.md#13-definitions-and-acronyms).
The terms below are specific to this document.

| Term | Definition |
| --- | --- |
| **Item** | The remote's unit of storage: one note, drawing, attachment, folder marker or record, identified by a random identifier made on the device, stored as encrypted, signed revisions |
| **Record** | A database entry of the app that syncs as one item: a project, column, view, task, issue, milestone, comment, history entry, issue counter, today plan, event, calendar subscription, Pomodoro session, Pomodoro settings or pin |
| **Envelope** | The vault key encrypted with a key derived from the passphrase or the recovery key, with the derivation's salt and parameters |
| **Key envelope** | A content key wrapped by the vault key, or a key sealed to one device's public key |
| **Device keys** | A device's X25519 key pair, to which keys are sealed, and its Ed25519 key pair, with which it signs its changes |
| **Issue counter** | A record per issue project holding the next issue number, changed only by conditional upload |
| **Project key** | A project's short, unique identifier, such as `app`, used to address it and its issues (`app#12`) |
| **Key replacement** | Replacing every key a removed device held, re-encrypting the items those keys protected, and handing the new keys to the remaining devices |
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
        C[CLI<br/>Windows, Linux]
    end

    subgraph App["mosaic-ui core (on each device)"]
        UI[Features:<br/>notes, projects, issues, views,<br/>calendar, Pomodoro, dashboard]
        CR[Encryption, keys<br/>and signatures]
        SY[Sync and merge]
        ST[Record store and<br/>vault store]
        RM[Remotes:<br/>server, folder,<br/>Dropbox, OneDrive]
    end

    subgraph Server["mosaic-api"]
        AU[Identity relay and<br/>device sessions]
        VA[Vault envelopes<br/>and pairings]
        IT[Items, revisions<br/>and change feed]
        HUB[Live updates hub]
        PT[Calendar pass-through]
        BL[Plans and billing]
        JOB[Trash purge and<br/>subscription jobs]
    end

    subgraph Infrastructure
        DB[(PostgreSQL)]
        FS[(Storage volume)]
        HE[Heimdall]
        CAL[Calendar providers]
        MO[Moneta]
        DR[Dropbox, OneDrive<br/>or a local folder]
    end

    D --> UI
    A --> UI
    W --> UI
    C --> UI
    UI --> ST
    UI --> SY
    SY --> CR
    SY --> RM
    RM --> IT
    RM --> DR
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
    UI --> BL
    MO --> BL
    BL --> MO
    BL --> DB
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
| FR-AC-09 | The server shall, after every successful sign-in, register the device (name, platform and public keys) and issue it a device session: an access token and a renewal token. |
| FR-AC-10 | The server shall exchange a valid renewal token for a new access token and a new renewal token, invalidating the one used. |
| FR-AC-11 | The server shall, on every renewal, confirm with Heimdall that the identity is still an active User or Scope Admin of Mosaic's scope, and end the device session otherwise. |
| FR-AC-12 | The server shall refuse any protected request whose access token is missing, expired, or belongs to an ended device session. |
| FR-AC-13 | The server shall end the calling device's session when the device signs out, relaying Google sign-out to Heimdall for Google identities. |
| FR-AC-14 | The server shall return the account's details: the identity's name and email, which it copies from Heimdall at each sign-in, the account's creation date, its plan and renewal date on the hosted server, and its storage use against its quota. |
| FR-AC-15 | The server shall close an account only after the caller re-authenticates through Heimdall, cancelling its paid subscription in Moneta at once and deleting every item, revision, envelope, key envelope, device, session and pairing of the account immediately; if Moneta cannot be reached, nothing is deleted and the closure can be retried. |
| FR-AC-16 | The app shall show the privacy notice before registration and link it from the account screen. |
| FR-AC-17 | The server shall answer 503 when Heimdall is unavailable or answers in an unexpected way, and never pass Heimdall's error text or credentials on to the app. |

### 3.2 Vault and Encryption (VK)

| ID | Requirement |
| --- | --- |
| FR-VK-01 | The app shall, when sync is turned on for a vault that has no keys, create a random vault key, a personal content key and a content key for each project. |
| FR-VK-02 | The app shall wrap the vault key with a key derived from the vault passphrase by Argon2id and send only the wrapped key, the salt and the derivation parameters to the remote. |
| FR-VK-03 | The server shall store an account's passphrase envelope and recovery envelope, and refuse to create a vault for an account that already has one. |
| FR-VK-04 | The app shall generate a recovery key when the vault's keys are created or replaced, wrap the vault key with it, show it once, and require the user to confirm they saved it before continuing. |
| FR-VK-05 | The app shall state, whenever the passphrase is set and whenever the recovery key is shown, that losing both the passphrase and the recovery key makes the vault unrecoverable. |
| FR-VK-06 | The app shall let the user choose the vault folder on Windows, Linux and Android, either empty or already holding notes, such as an Obsidian vault. |
| FR-VK-07 | The app shall unlock the vault on a device by unwrapping the passphrase envelope with the passphrase on the device. |
| FR-VK-08 | The app shall keep the unlocked vault key in the platform's secure storage (in the browser, wrapped by a non-extractable key), so the passphrase is asked once per device. |
| FR-VK-09 | The app shall let an unlocked full device open a pairing, shown as a QR code and as an 8-character code without look-alike characters, that lets a new device join the vault as a full device, receiving the vault key, or as an agent device, receiving the content keys of the projects chosen, each sealed to the new device's public key. |
| FR-VK-10 | The remote shall carry a pairing between the two devices without being able to read the keys it carries; a pairing is used once and expires after its configured lifetime. |
| FR-VK-11 | The app shall change the vault passphrase, after checking the current one, by re-wrapping the vault key and replacing only the passphrase envelope. |
| FR-VK-12 | The app shall unlock the vault with the recovery key and then require a new passphrase, replacing the passphrase envelope. |
| FR-VK-13 | The app shall encrypt every item's content and name with its content key before sending it to the remote. |
| FR-VK-14 | The system shall never send a passphrase, an unwrapped key, a recovery key or plaintext of an item to any remote. |
| FR-VK-15 | The app shall encrypt each project's records (its work items, milestones, comments, columns, views, issue counter and history) with the project's content key, and every other item with the personal content key; the vault key wraps every content key. |
| FR-VK-16 | Each item shall name the identifier of the content key that encrypts it, in metadata the remote can read. |
| FR-VK-17 | The app shall create, for each device, an X25519 key pair to which keys are sealed and an Ed25519 key pair with which it signs, keeping the private keys in the device's secure storage. |
| FR-VK-18 | The app shall hand a key to a device only sealed to that device's X25519 public key. |
| FR-VK-19 | The app shall, when a device is removed, replace every key it held: give each content key it held a new key, re-encrypt the items those keys protected, and seal the new keys to the remaining devices that held the old ones. |
| FR-VK-20 | The app shall, when a full device is removed, also replace the vault key, ask for the vault passphrase to wrap the new vault key with a fresh salt, and show a new recovery key. |
| FR-VK-21 | The app shall run a key replacement on an unlocked full device, show its progress, and resume it after an interruption until it completes. |
| FR-VK-22 | The app shall, when a device is removed, offer to change the vault passphrase and, with a Mosaic server, remind the user to change their account password. |
| FR-VK-23 | The app shall keep a vault that does not sync unencrypted; on the web it shall keep it in the browser's storage and warn that clearing the site's data deletes it. |

### 3.3 Devices (DV)

| ID | Requirement |
| --- | --- |
| FR-DV-01 | The server shall list an account's devices with their name, platform, kind (full or agent), an agent device's projects, sign-in date and last activity, marking the calling device. |
| FR-DV-02 | The server shall let a full device sign out another device of the same account, ending its session; the app then runs the key replacement of FR-VK-19. |
| FR-DV-03 | The server shall tell a signed-out device over its live connection, and close that connection. |
| FR-DV-04 | The app shall, when its session is ended from another device, remove the keys and the device session from the device, and in the browser its copy of the vault, leaving the vault folder of an installed app in place. |
| FR-DV-05 | The server shall record each device's kind, public keys and, for an agent device, the content key identifiers of its projects. |
| FR-DV-06 | The app shall add projects to an agent device by sealing their content keys to it, and remove a project from it by replacing that project's content key. |
| FR-DV-07 | The app shall, in a folder or drive remote, keep the vault's device list with each device's name, platform, kind, public keys and projects, signed by a full device, and seal keys only to devices on it. |
| FR-DV-08 | The app shall, in a folder or drive remote, carry a pairing as files: the new device writes a request with its public keys, and the unlocked device answers with the keys sealed to it and adds it to the device list. |
| FR-DV-09 | The app shall, in a folder or drive remote, remove a device by removing it from the signed device list and running the key replacement of FR-VK-19. |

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
| FR-SY-13 | The server shall refuse an item revision larger than the item limit: the plan's on the hosted server, the configured one on a self-hosted server. |
| FR-SY-14 | The server shall refuse an upload that would take the account's stored total past its quota: the plan's on the hosted server, the configured one on a self-hosted server. |
| FR-SY-15 | The app shall keep working offline, queue its changes, and upload them when the connection returns. |
| FR-SY-16 | The app shall show the sync state: synced, syncing, offline, or failing with its reason. |
| FR-SY-17 | The app shall detect changes made to the vault folder by other apps, by modification time or content hash, when it starts and when it returns to the foreground, and index and sync them. |
| FR-SY-18 | The web version shall keep notes and files in the Origin Private File System and records in SQLite, and open and work offline when installed. |
| FR-SY-19 | The app shall let the user open a conflict copy beside its note and delete it once resolved. |
| FR-SY-20 | The app shall sign every revision it uploads with its device's signing key, over the item's identifier, base revision, content key identifier, trashed time and encrypted content. |
| FR-SY-21 | The app shall accept a downloaded revision only when its signature belongs to a device of the vault that may make that change, and otherwise reject it, keep its own version and report the rejection. |
| FR-SY-22 | The server shall send an agent device only the items encrypted with the content keys of its projects, and refuse its uploads of any other item and every deletion it requests. |
| FR-SY-23 | The app shall give an issue its number on its first sync by incrementing its project's issue counter with a conditional upload, retrying with the current counter on conflict. |
| FR-SY-24 | The app shall upload to a folder, Dropbox or OneDrive only on condition that the file's current revision is the one its change was based on, and treat a refusal as the server's conflict of FR-SY-02. |
| FR-SY-25 | The app shall learn of other devices' changes through Dropbox's long polling, through OneDrive's delta checked every few seconds, and through watching a folder remote. |
| FR-SY-26 | The app shall back off when a drive limits its requests, waiting at least as long as the drive asks. |
| FR-SY-27 | The app shall, when one side moved an item to the Trash and the other changed its content or name, keep the item out of the Trash with both sides' changes merged, and tell the device that held it in its Trash that another device changed it. |
| FR-SY-28 | The app shall, when an item it holds outside its Trash with changes not yet synced was deleted permanently on another device, keep its version as a new item, at the same path or under a numbered name when that path is taken, and tell the User why it came back. |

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
| FR-NO-17 | The app shall refuse a note, folder, drawing or attachment name that is empty, already used in its folder (compared without regard to case after Unicode NFC normalization, on every platform), contains `\ / : * ? " < > |` or a control character, is a name Windows reserves (with or without an extension), ends with a space or a period, or is longer than 255 bytes in UTF-8. |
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
| FR-PJ-01 | The app shall create a project as a normal project or an issue project, with a name unique in the vault, ignoring case, and a project key. |
| FR-PJ-02 | The app shall rename a project, keeping its name unique. |
| FR-PJ-03 | The system shall give every vault exactly one Inbox, a normal project created with the vault, which cannot be deleted; a vault without one gets it the first time it is unlocked on a full device. |
| FR-PJ-04 | The app shall give every new normal project, the Inbox included, the columns *To do*, *Doing* and *Done*, and every new issue project the columns *To do*, *Doing* and *Closed*. |
| FR-PJ-05 | The app shall add a column to a board that has fewer than 8 columns. |
| FR-PJ-06 | The app shall rename a column, keeping its name unique in its board ignoring case. |
| FR-PJ-07 | The app shall reorder a board's columns. |
| FR-PJ-08 | The app shall remove a column from a board that has more than 2 columns, asking which column its work items move to and suggesting the one to its left. |
| FR-PJ-09 | The app shall list the vault's projects with their kind, key and count of open work items. |
| FR-PJ-10 | The app shall, when a normal project is deleted, ask whether its tasks move to the Inbox or go to the Trash with it, and when an issue project is deleted, ask whether its issues and milestones move to another issue project or go to the Trash with it. |
| FR-PJ-11 | The app shall suggest a project key from the project's name and accept a key of at most 20 lowercase letters, digits and hyphens, unique in the vault; the key can be changed, and the project's issues are then addressed by the new key. |
| FR-PJ-12 | The app shall keep a project's kind from its creation on, offering no way to change it. |
| FR-PJ-13 | The app shall, when two projects were given the same name, ignoring case, or the same key on devices that had not synced, leave them to the project created first (the Inbox before any other) and give the newer one a numbered name or key. |

### 3.8 Tasks (TK)

| ID | Requirement |
| --- | --- |
| FR-TK-01 | The app shall create a task with a required title of at most 200 characters, in the chosen normal project or else the Inbox, in its board's first column. |
| FR-TK-02 | The app shall store a task's description as Markdown. |
| FR-TK-03 | The app shall store an optional due date, with an optional time, and an optional start date not later than the due date, on a task. |
| FR-TK-04 | The app shall store tags on a task, ignoring case. |
| FR-TK-05 | The app shall store an optional Pomodoro estimate of at least 1 session on a task. |
| FR-TK-06 | The app shall link a task to any number of notes and open them from the task. |
| FR-TK-07 | The app shall store subtasks as a checklist on a task. |
| FR-TK-08 | The app shall move a task to another normal project, into that board's first column. |
| FR-TK-09 | The app shall show a project's work items through its views, every view showing the same work items under its own filters, sorting and grouping. |
| FR-TK-10 | The app shall move a work item between columns and reorder it within a column, by dragging or by keyboard. |
| FR-TK-11 | The app shall mark a task done when it moves to its board's last column, and move it to the last column when it is marked done in the list. |
| FR-TK-12 | The app shall reopen a task that moves out of its board's last column. |
| FR-TK-13 | The app shall repeat a task on a schedule: chosen days of the week, a day of the month, or every set number of days, weeks or months. |
| FR-TK-14 | The app shall repeat a task a set number of days after its completion. |
| FR-TK-15 | The app shall, when an occurrence of a repeating task is completed, create the next occurrence with its new due date in the board's first column, keeping one open occurrence at a time. |
| FR-TK-16 | The app shall stop a task from repeating, keeping its current occurrence. |
| FR-TK-17 | The app shall turn a checklist line into a work item titled with the line's text, a task in the Inbox unless the user picks a project, or an issue when the project picked is an issue project, and rewrite the line as a link to it. |
| FR-TK-18 | The app shall never show checklist lines on the dashboard, in a project's views or on the calendar, and ticking one shall change only its note. |

### 3.9 Today Dashboard (TD)

| ID | Requirement |
| --- | --- |
| FR-TD-01 | The app shall open on the Today dashboard on every platform. |
| FR-TD-02 | The app shall list on the dashboard every open work item due today or overdue, from every project, and every open issue of a milestone due today or overdue, marking overdue ones. |
| FR-TD-03 | The app shall list on the dashboard every open work item planned for today or for an earlier day. |
| FR-TD-04 | The app shall add any open work item to today in one action, from the dashboard or any view. |
| FR-TD-05 | The app shall remove a planned work item from today. |
| FR-TD-06 | The app shall list on the dashboard today's events, Mosaic's own and those of subscribed calendars. |
| FR-TD-07 | The app shall show on the dashboard the recent and pinned notes and an action to create a note. |
| FR-TD-08 | The app shall link from the dashboard to the calendar, the boards, the drawings and the Pomodoro view. |
| FR-TD-09 | The app shall start a Pomodoro session from the dashboard in one action, alone or for a listed work item. |

### 3.10 Calendar (CA)

| ID | Requirement |
| --- | --- |
| FR-CA-01 | The app shall show the calendar in month, week, day and agenda views. |
| FR-CA-02 | The app shall create an event with a title, a start and an end or an all-day date, and optionally a place, notes, reminders and a repeat rule. |
| FR-CA-03 | The app shall edit an event. |
| FR-CA-04 | The app shall notify on the device at each reminder of an event. |
| FR-CA-05 | The app shall show the occurrences of a repeating event. |
| FR-CA-06 | The app shall show every work item with a due date on the calendar on that date. |
| FR-CA-07 | The app shall change a work item's due date when it is dragged to another day, keeping its time. |
| FR-CA-08 | The app shall add a calendar subscription from a name and an `http` or `https` iCalendar address. |
| FR-CA-09 | The installed apps shall fetch subscribed calendars directly, keep their events as a local cache, and refresh them periodically and on request. |
| FR-CA-10 | The app shall show the events of subscribed calendars without letting them be edited. |
| FR-CA-11 | The server shall fetch a calendar feed for the web version and return it without storing it, refusing addresses that are not `http` or `https` or resolve to a private or local network, and bounding the response's size and time. |
| FR-CA-12 | The web version shall state, when a subscription is added, that the server sees the calendar in transit, and, without a Mosaic server, that subscribed calendars cannot be shown on the web. |
| FR-CA-13 | The app shall remove a subscription and its cached events. |

### 3.11 Pomodoro (PO)

| ID | Requirement |
| --- | --- |
| FR-PO-01 | The app shall start a focus session on its own. |
| FR-PO-02 | The app shall start a focus session tied to a work item. |
| FR-PO-03 | The app shall store a running session's end time and compute the remaining time from the clock. |
| FR-PO-04 | The app shall schedule a system notification for a session's end on every full device of the vault. |
| FR-PO-05 | The app shall allow at most one running session per vault, asking whether to stop the running one before starting another. |
| FR-PO-06 | The app shall pause, resume and stop a running session from any full device. |
| FR-PO-07 | The system shall show a session's changes on the vault's other online devices through sync. |
| FR-PO-08 | The app shall offer a short break after a focus session, and a long break after the configured number of focus sessions. |
| FR-PO-09 | The app shall store the vault's Pomodoro settings: focus, short break and long break lengths and the sessions before a long break, defaulting to 25, 5 and 15 minutes and 4. |
| FR-PO-10 | The app shall show the focus time per day, per project and per work item. |
| FR-PO-11 | The app shall count a completed focus session tied to a work item against its estimate and show the count beside it. |

### 3.12 Trash (TR)

| ID | Requirement |
| --- | --- |
| FR-TR-01 | The app shall move a deleted note, drawing, attachment, folder, work item, milestone, project or event to the Trash. |
| FR-TR-02 | The app shall list the Trash with each item's deletion date and the days left before it is purged. |
| FR-TR-03 | The app shall restore an item from the Trash to where it was, recreating a missing folder, putting a task whose project is gone or in the Trash in the Inbox, restoring with an issue or a milestone the issue project it belongs to when that project is in the Trash, and asking for an issue project when it is gone for good. |
| FR-TR-04 | The system shall delete an item from the Trash permanently on request, removing its content and its history from the remote and keeping only the fact that it was deleted, so that every device learns of it; it shall refuse to delete an item that is not in the Trash. |
| FR-TR-05 | The remote shall mark an item as trashed, with its deletion time, in metadata it can read. |
| FR-TR-06 | The server shall purge, once a day, every item trashed more than 30 days earlier, whether or not a device is online. |
| FR-TR-07 | The app shall, in a folder or drive remote, purge every item trashed more than 30 days earlier when a full device syncs, at most once a day. |

### 3.13 Issues and Milestones (IS)

| ID | Requirement |
| --- | --- |
| FR-IS-01 | The app shall create an issue with a required title of at most 200 characters in the chosen issue project, in its board's first column, as a draft without a number until its first sync. |
| FR-IS-02 | The app shall store on an issue the details of a task (description, start and due dates, labels compared ignoring case, Pomodoro estimate, note links and subtasks) and never let an issue repeat. |
| FR-IS-03 | The app shall show an issue by its number, `#12`, and address it across projects by the project key, `app#12`; a draft shows that it has no number yet. |
| FR-IS-04 | The app shall close an issue with the reason *completed* or *not planned*, moving it to its board's last column; moving an open issue into the last column closes it as *completed*, and its reason can then be changed. |
| FR-IS-05 | The app shall reopen a closed issue when it moves out of the last column, or on request, into the board's first column, clearing its closing reason. |
| FR-IS-06 | The app shall move an issue to another issue project, into that board's first column, where it gets a new number on its next sync; its old number is not given out again. |
| FR-IS-07 | The app shall create a milestone in an issue project with a required title of at most 200 characters, unique in the project ignoring case, an optional description and an optional due date. |
| FR-IS-08 | The app shall set an issue's milestone to one of its project's milestones, or clear it. |
| FR-IS-09 | The app shall close a milestone, whether or not it has open issues, and reopen it. |
| FR-IS-10 | The app shall list a project's milestones with their state, due date and progress: the closed issues over all of the milestone's issues. |
| FR-IS-11 | The app shall, when a milestone is deleted, move it to the Trash and clear it from its issues. |
| FR-IS-12 | The app shall add a comment of at most 65,536 characters of Markdown to an issue, recording the device that wrote it and when. |
| FR-IS-13 | The app shall show an issue's comments in order, with each comment's device and time, marking those written by agent devices. |
| FR-IS-14 | The app shall let a full device edit or delete any comment, and an agent device only its own; a deleted comment is removed at once and stays in the issue's history. |

### 3.14 Project Views (VW)

| ID | Requirement |
| --- | --- |
| FR-VW-01 | The app shall show a project through views of four types: list, table, board and roadmap. |
| FR-VW-02 | The app shall give every new project one board view named *Board*. |
| FR-VW-03 | The app shall add a view, with a name of at most 50 characters unique in the project ignoring case, to a project that has fewer than 20, and delete a view from a project that has more than 1. |
| FR-VW-04 | The app shall rename a view and change its type at any time, keeping its filters, sorting and grouping. |
| FR-VW-05 | The app shall store with each view its filters (by state, column, tags or labels, milestone, dates and text), its sorting, its grouping and, for a table, its columns and their order. |
| FR-VW-06 | The app shall edit a work item's fields in a table view's cells. |
| FR-VW-07 | The app shall draw a roadmap view as a timeline where a work item with a start and a due date is a bar, one with only a due date is a point and a milestone with a due date is a marker, list the items with no dates beside the timeline, and change an item's dates when it is dragged or placed on the timeline. |
| FR-VW-08 | The app shall open a project on the view last used on the device. |
| FR-VW-09 | The app shall sync a project's views as records of the project. |

### 3.15 Item History (HI)

| ID | Requirement |
| --- | --- |
| FR-HI-01 | The app shall record, with every change to a work item, milestone, comment, project or view, a history entry naming the device, the time and each changed field's old and new values, signed by the device. |
| FR-HI-02 | The app shall show an item's history, newest first, with each entry's device and time, marking agent devices. |
| FR-HI-03 | The app shall list the recent changes a given device made across the vault, so the user can review what an agent did. |
| FR-HI-04 | The app shall let a full device undo a change from the history by making the opposite change, recorded as a new entry, and warn when a field it would restore has changed since. |
| FR-HI-05 | The app shall remove history entries older than 1 year, and an item's whole history when the item is deleted permanently. |

### 3.16 Command-Line Interface (CL)

| ID | Requirement |
| --- | --- |
| FR-CL-01 | The CLI shall be a `mosaic` executable for Linux and Windows that needs no other runtime installed. |
| FR-CL-02 | The CLI shall offer, as commands that each do one thing and return, every operation of the app on the vault, its devices, its remote, the account and the subscription, except drawing on a canvas: drawings are listed and exported. |
| FR-CL-03 | The CLI shall answer every command in JSON when given `--json`, with a documented shape per command, errors included, and exit with a non-zero status on any error. |
| FR-CL-04 | The CLI shall open a note in the editor named by `$VISUAL` or `$EDITOR` and save and sync it when the editor closes, and also accept a note's content from a file or standard input. |
| FR-CL-05 | The CLI shall address a project by its key, an issue by its project key and number (`app#12`), and every other item by a prefix of at least 8 characters of its identifier, refusing a prefix that matches more than one item. |
| FR-CL-06 | The CLI shall be a device of its own, with its own data folder, joining a vault with the passphrase as a full device, or with a typed pairing code as a full or an agent device. |
| FR-CL-07 | The CLI shall keep its keys and its device session in the system keychain, or, when there is none and the user opts in after a warning that it is weaker, in a key file readable only by its user. |
| FR-CL-08 | The CLI shall, on `issue create`, sync and return the issue's number, and fail when offline unless `--draft` is given, which creates a draft. |
| FR-CL-09 | The CLI shall sync before answering a read and after a write, keep working offline on its own data and say so, and offer a `sync` command. |
| FR-CL-10 | The CLI shall never wait for input when its input is not a terminal or `--no-input` is given, failing instead with a message naming the option that is missing. |
| FR-CL-11 | The CLI shall print help for every command and option. |
| FR-CL-12 | The CLI shall, on an agent device, refuse every command outside the device's projects and every deletion but of its own comments (FR-IS-14), naming the rule. |

### 3.17 Remotes (RM)

| ID | Requirement |
| --- | --- |
| FR-RM-01 | The app shall ask, when it first opens, how to keep the data: on this device only, a folder on this computer, Dropbox, OneDrive, or a Mosaic server at an address, the hosted one by default; the answer can be changed later. |
| FR-RM-02 | The app shall offer a folder remote only on Linux and Windows, in the desktop app and the CLI. |
| FR-RM-03 | The app shall connect to Dropbox and to OneDrive by OAuth with PKCE, ask only for access to Mosaic's app folder, and keep the drive's tokens in the device's secure storage. |
| FR-RM-04 | The app shall store in a folder or drive remote only encrypted items under random names, key envelopes, the signed device list, pairing files, the issue counters and the day of the last Trash purge (FR-TR-07). |
| FR-RM-05 | The app shall move the vault to another remote from an unlocked full device, uploading every item to the new remote, recording the move in the old one so that the other devices ask to be connected to the new one, and then stop using the old one. |
| FR-RM-06 | The app shall, when an agent device is paired through a folder or drive remote, warn that it can reach every file of Mosaic's folder there, though it can decrypt only its projects. |
| FR-RM-07 | The app shall disconnect a drive on request, removing its tokens from the device. |

### 3.18 Plans and Billing (BL)

| ID | Requirement |
| --- | --- |
| FR-BL-01 | The server shall tell the app whether payments are enabled and, when they are, the plans with their storage, item size and prices, monthly and yearly, in BRL and USD as Moneta's catalogue holds them. |
| FR-BL-02 | The server shall accept uploads on the hosted server only from accounts whose subscription or grant accepts them, as §4.9.2 sets out, and answer the others that a subscription is required, or that its payment is overdue. |
| FR-BL-03 | The app shall show the plans and open Moneta's hosted checkout for the plan and period chosen, carrying the account's public identifier, as the checkout's reference with its proof in the checkout's metadata, and the account's email when Heimdall verified it, which the checkout then shows and does not let change. Nothing else of the account is passed. |
| FR-BL-04 | The server shall apply Moneta's `subscription.*` events (created, updated, renewed, past due, suspended, reactivated and cancelled) only once `ArturRios.Billing.Moneta` has verified their signature, each event once and in the order they occurred; it shall answer every other event without acting on it, and an event that names no Mosaic account without recording it. |
| FR-BL-05 | The server shall send an allowed change of plan or period to Moneta at once and follow Moneta's timing: a bigger plan on the same period applies at once, Moneta charging the prorated difference, and a longer period applies at once, with credit for the unused time; a shorter period, or a smaller plan on the same period, applies at the next renewal. The app shall say when a change applies, and its new price, before confirming, without asking Moneta. Moneta takes cards only; Pix comes with a later release of Moneta's. |
| FR-BL-06 | The server shall accept a change to a smaller plan only when the account's stored data fits it. A change made in Moneta's customer area is seen only when Moneta applies it, so one scheduled there is neither shown nor warned about beforehand (FR-BL-07). |
| FR-BL-07 | The server shall, when a change to a smaller plan scheduled through Mosaic is a set number of days away and the stored data no longer fits it, warn the account's devices; when Moneta applies a smaller plan, at the renewal or from its customer area, the server applies it anyway and refuses uploads until the data fits, and the app says how much to delete. |
| FR-BL-08 | The app shall open Moneta's customer area, through a session link the server asks Moneta for, for the payment methods, bills, receipts, refunds and cancellation, and to pay an overdue bill; a cancelled subscription keeps its plan until the end of the period paid. |
| FR-BL-09 | The server shall, when a subscription ends (Moneta reports it cancelled, or a grant reaches its end or is removed), stop accepting uploads, keep the encrypted vault for 30 days and then delete its items, revisions and key envelopes, leaving the account. |
| FR-BL-10 | The app shall, while a subscription has ended, keep working on the device and offer to subscribe again or to move the vault to another remote, showing the date the server deletes it. |
| FR-BL-11 | The server shall let only the owner grant an account a plan for free, until a date or with no end, and remove a grant. |
| FR-BL-12 | **Removed (#162)** — Moneta decides refunds and disputes, and Mosaic ends a paid subscription only when Moneta reports it ended, whatever the cause (FR-BL-04, FR-BL-09). |
| FR-BL-13 | The web version's host shall serve a public page with the features, the prices, the terms, the refund policy and the privacy notice; the terms and the privacy notice shall name the Owner as the seller, Stripe as the processor of card payments and Moneta as the Owner's own billing system, and name no merchant of record, and the refund policy shall state Moneta's refund rules (BR-68). The wording is the Owner's to approve. |
| FR-BL-14 | The server shall run without payments when its configuration disables them, taking storage and item limits from its configuration, and the app shall then show no plans. |
| FR-BL-15 | The app shall say that a past-due subscription's payment is late, uploads going on. While Moneta holds a subscription suspended, the server shall refuse uploads, schedule nothing for deletion and still count the subscription as live, refusing a new checkout and a grant, and the app shall say the payment is overdue and open Moneta's customer area to pay it; syncing resumes once Moneta reports it paid. |
| FR-BL-16 | The server shall, each day, read back from Moneta a paid subscription that is cancelled, past due or unpaid and still not ended a day past its period end, and end it when Moneta answers that it has ended: a cancelled one at its period end, a past-due or unpaid one when it is read back, so the vault's 30 days (FR-BL-09) are never shortened. |

---

## 4. Data Model

### 4.0 Identifier Strategy

Every item is identified by a random UUID (version 4) that the device generates when it creates the item, so
the identifier tells the server nothing about the item. The server's tables use internal `bigint` keys, as
Heimdall's do, and expose only public UUIDs: an item's device-generated identifier, and a server-generated
public identifier for accounts, devices and pairings. An account is linked to its Heimdall identity by
Heimdall's public identity UUID. The app's own SQLite tables use the item UUIDs as their keys, so a record
has the same identifier on every device and in the remote. Content keys are identified by UUIDs made on the
device too. Issues also carry a number unique in their project, assigned on first sync (FR-SY-23), and the
CLI accepts a prefix of an identifier of at least 8 characters (FR-CL-05).

### 4.1 Entity Relationship Diagram

Server (`mosaic-api`, PostgreSQL):

```mermaid
erDiagram
    ACCOUNT ||--|{ VAULT_ENVELOPE : "has 2 when the vault exists"
    ACCOUNT ||--o{ CONTENT_KEY : holds
    ACCOUNT ||--o{ DEVICE : has
    DEVICE ||--o| DEVICE_SESSION : "signs in with"
    DEVICE ||--o{ DEVICE_KEY_GRANT : "receives"
    CONTENT_KEY ||--o{ DEVICE_KEY_GRANT : "is sealed in"
    ACCOUNT ||--o{ ITEM : stores
    CONTENT_KEY ||--o{ ITEM : encrypts
    ITEM ||--|| REVISION : "has current"
    ACCOUNT ||--o{ PAIRING : starts
    DEVICE ||--o{ PAIRING : creates
    ACCOUNT ||--o| SUBSCRIPTION : has
    BILLING_EVENT }o--o| SUBSCRIPTION : changes
```

App, CLI included (each device, SQLite; every record syncs as one item):

```mermaid
erDiagram
    PROJECT ||--|{ BOARD_COLUMN : "has 2 to 8"
    PROJECT ||--|{ VIEW : "has 1 to 20"
    PROJECT ||--o| ISSUE_COUNTER : "numbers issues by"
    PROJECT ||--o{ WORK_ITEM : contains
    PROJECT ||--o{ MILESTONE : contains
    MILESTONE ||--o{ WORK_ITEM : groups
    BOARD_COLUMN ||--o{ WORK_ITEM : holds
    WORK_ITEM ||--o{ COMMENT : has
    WORK_ITEM ||--o{ SUBTASK : has
    WORK_ITEM ||--o| RECURRENCE : "repeats by"
    WORK_ITEM ||--o| TODAY_PLAN : "is planned by"
    WORK_ITEM ||--o{ WORK_ITEM_NOTE_LINK : "links"
    WORK_ITEM ||--o{ POMODORO_SESSION : "is focused by"
    WORK_ITEM ||--o{ HISTORY_ENTRY : records
    MILESTONE ||--o{ HISTORY_ENTRY : records
    VIEW ||--o{ HISTORY_ENTRY : records
    CALENDAR_SUBSCRIPTION ||--o{ SUBSCRIBED_EVENT : caches
    VAULT_FILE ||--o{ NOTE_LINK : "links from"
    VAULT_FILE ||--o{ NOTE_TAG : "is tagged"
    VAULT_FILE ||--o| SYNC_STATE : "syncs by"
```

### 4.2 Account (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| PublicId | uuid | Required, unique | Exposed identifier; passed to Moneta as the checkout's reference, with its proof in the checkout's metadata (FR-BL-03) |
| HeimdallIdentityId | uuid | Required, unique | Heimdall's public identity UUID |
| Name | text | Optional | The identity's name, copied from Heimdall at each sign-in (FR-AC-14) |
| Email | text | Optional | The identity's email, copied from Heimdall at each sign-in (FR-AC-14, FR-BL-11); given to a checkout only when verified (FR-BL-03) |
| EmailVerified | boolean | Required, false by default | Whether Heimdall had verified the email when it was copied; false without an email (FR-BL-03) |
| NextRevision | bigint | Required, starts at 1 | The account's revision sequence |
| StoredBytes | bigint | Required, ≥ 0 | Total size of current revisions |
| VaultDeletesAt | timestamptz | Set while a subscription has ended | When the server deletes the vault (FR-BL-09) |
| VaultDeletedAt | timestamptz | Set once the server deleted the vault | When it did; cleared when a device uploads the vault again (UC-76) |
| CreatedAt | timestamptz | Required | When the account was created |

### 4.3 VaultEnvelope (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| AccountId | bigint | Required, FK | Owning account |
| Kind | enum | `Passphrase` or `Recovery`; unique per account | Which secret wraps the key |
| WrappedKey | bytea | Required | The vault key, encrypted |
| Salt | bytea | Required | Argon2id salt, fresh on every key replacement |
| OpsLimit | integer | Required | Argon2id operations limit |
| MemLimit | bigint | Required | Argon2id memory limit |
| VaultKeyVersion | integer | Required, starts at 1 | Which vault key the envelope wraps; one above the last on every vault key replacement (UC-59), so of two replacements only one is stored |
| UpdatedAt | timestamptz | Required | Last replacement |

### 4.4 ContentKey and DeviceKeyGrant (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| ContentKey.Id | bigint | Primary key | Internal key |
| ContentKey.PublicId | uuid | Required, unique per account | Generated on the device; named by every item it encrypts |
| ContentKey.AccountId | bigint | Required, FK | |
| ContentKey.WrappedKey | bytea | Required | The content key, wrapped by the vault key |
| ContentKey.Kind | enum | Required: `Personal` or `Project`; at most one live `Personal` key per account | Tells devices which key is the personal one (FR-VK-01); says nothing about what a key encrypts |
| ContentKey.ReplacesId | bigint | FK to the key it replaces, set null when that key is deleted | Set on a successor made by a key replacement (UC-59) |
| ContentKey.ReplacedAt | timestamptz | Set when its successor is stored | A replaced key is no longer used for new writes; at most one live `Personal` key counts only keys neither retired nor replaced |
| ContentKey.RetiredAt | timestamptz | Set when a key replacement retires it | Only once no item the vault keeps, in the Trash included, is encrypted with it; its wrapped bytes are then erased, the row kept for the items' references |
| DeviceKeyGrant.Id | bigint | Primary key | Internal key |
| DeviceKeyGrant.DeviceId | bigint | Required, FK | The device the key is sealed to |
| DeviceKeyGrant.Kind | enum | `VaultKey` or `ContentKey` | A full device receives the vault key; an agent device the content keys of its projects |
| DeviceKeyGrant.ContentKeyId | bigint | FK, set for `ContentKey`; unique per device | |
| DeviceKeyGrant.SealedKey | bytea | Required | The key, sealed to the device's X25519 public key |
| PendingKeyReplacement.AccountId | bigint | Required, FK | Set when a removed device held keys (FR-VK-22) |
| PendingKeyReplacement.ContentKeyId | bigint | FK; unset for the vault key; unique per account | The key a removed device held; cleared by the key replacement (UC-59) |
| PendingKeyReplacement.DueSince | timestamptz | Required | When the first removal made it due |
| KeyReplacementClaim.AccountId | bigint | Required, FK, unique | One key replacement at a time per vault (UC-59) |
| KeyReplacementClaim.DeviceId | bigint | Required, FK | The full device replacing the keys |
| KeyReplacementClaim.ExpiresAt | timestamptz | Required, concurrency token | Two minutes ahead, renewed while the replacement runs; an expired claim may be taken by another full device |

### 4.5 Device (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| PublicId | uuid | Required, unique | Exposed identifier; named in history entries and signatures |
| AccountId | bigint | Required, FK | Owning account |
| Name | text | Required, at most 100 characters | Shown in the device list; defaults to the platform and model |
| Platform | enum | `Android`, `Linux`, `Windows` or `Web` | |
| Client | enum | `App` or `Cli` | |
| Kind | enum | `Full` or `Agent`; `Agent` only with `Cli` | |
| EncryptionPublicKey | bytea | Required | X25519 public key |
| SigningPublicKey | bytea | Required | Ed25519 public key |
| SignedInAt | timestamptz | Required | |
| LastActiveAt | timestamptz | Required | Updated on renewal and on connecting to sync, at most every 5 minutes |
| RemovedAtRevision | bigint | Optional | The account's last revision number when the device was removed; devices accept its revisions numbered up to it (FR-SY-21) |

An agent device's projects are the content keys granted to it (§4.4).

When the vault moves to another remote (UC-55), the server keeps one **VaultMove** per account (its kind:
`Server`, `Device`, `Folder`, `Dropbox` or `OneDrive`; its address, unset for a device; the device that moved it;
and when) and then answers every sync and write with 410 Gone and the move, still serving the vault for download.
The new remote receives the old one's signers as **FormerDevice** rows (public identifier, kind, name, at most 100
characters and optional, and Ed25519 signing public key; at most 1000 per account), given only with the vault's
creation: devices treat them as removed signers at revision 0, so the history entries and comments they signed still
verify and are shown as "<name> (before the move)", while the moving device signs every item's first revision there.

### 4.6 DeviceSession (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| DeviceId | bigint | Required, FK, unique | One session per device |
| RenewalTokenHash | bytea | Required | Hash of the current renewal token |
| PreviousRenewalTokenHash | bytea | Optional, unique | Hash of the renewal token used last; presenting it again ends the session (UC-05 AF-01) |
| RenewalExpiresAt | timestamptz | Required | When the renewal token stops working |
| EndedAt | timestamptz | Optional | Set when the session ends |

### 4.7 Item and Revision (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Item.Id | bigint | Primary key | Internal key |
| Item.PublicId | uuid | Required, unique per account | Generated on the device |
| Item.AccountId | bigint | Required, FK | Owning account |
| Item.ContentKeyId | bigint | Required, FK | The key that encrypts it; decides which agent devices receive it |
| Item.CurrentRevision | bigint | Required | Number of the current revision |
| Item.Size | bigint | Required, ≤ item limit | Size of the current encrypted content |
| Item.TrashedAt | timestamptz | Optional | Set when the item is in the Trash |
| Item.DeletedAt | timestamptz | Optional | Set when the item was deleted permanently; its content and revision are gone, and the row stays so that the change feed reports the deletion |
| Item.UpdatedAt | timestamptz | Required | Time of the current revision |
| Revision.Id | bigint | Primary key | Internal key |
| Revision.ItemId | bigint | Required, FK, unique | Only the current revision is kept |
| Revision.Number | bigint | Required, unique per account | From the account's sequence |
| Revision.BaseRevision | bigint | Optional | The revision it was based on; unset for an item's first revision |
| Revision.StorageKey | text | Required | Where the encrypted content is in the storage volume |
| Revision.DeviceId | bigint | Required, FK | The device that uploaded it |
| Revision.Signature | bytea | Required | The device's Ed25519 signature (FR-SY-20), checked by the other devices |
| Revision.CreatedAt | timestamptz | Required | |

### 4.8 Pairing (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Id | bigint | Primary key | Internal key |
| PublicId | uuid | Required, unique | In the QR code |
| AccountId | bigint | Required, FK | |
| CreatorDeviceId | bigint | Required, FK | The unlocked full device |
| SecretHash | bytea | Required | Hash of the one-time secret in the QR code |
| CodeHash | bytea | Required, unique among open pairings | Hash of the 8-character code |
| DeviceKind | enum | `Full` or `Agent` | What the new device becomes |
| RequesterEncryptionPublicKey, RequesterSigningPublicKey | bytea | Optional | The new device's public keys |
| RequesterDeviceName | text | Optional | |
| RequesterPlatform, RequesterClient | enum | Optional | |
| ClaimTokenHash | bytea | Optional | Hash of the one-time claim token the request returns; the claim presents it instead of the secret or code |
| Status | enum | `Open`, `Requested`, `Approved`, `Claimed`, `Declined`; expired is computed from `ExpiresAt` | `Declined` when the creator declines or cancels |
| PairingKey | table | One row per sealed key, cascading from the pairing; cleared when claimed | The vault key, or the chosen projects' content keys, sealed to the requester; a full device receives only the vault key and unwraps the content keys from the server |
| ExpiresAt | timestamptz | Required | Created time plus the configured lifetime |

### 4.9 Subscription and BillingEvent (server)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Subscription.Id | bigint | Primary key | Internal key |
| Subscription.AccountId | bigint | Required, FK, unique | At most one per account |
| Subscription.Source | enum | `Paid` or `Grant` | `Paid` through Moneta; a grant is refused while a paid subscription is live, an unpaid one included |
| Subscription.Plan | enum | `Sync`, `SyncPlus` or `SyncPro` | Storage and item limits from §4.9.1 |
| Subscription.Period | enum | `Monthly` or `Yearly`; none for a grant | |
| Subscription.Status | enum | `Active`, `PastDue`, `Unpaid`, `Cancelled`, `Ended` | Set from Moneta's state as §4.9.2 maps it; `Cancelled` keeps the plan until `CurrentPeriodEndsAt` |
| Subscription.ProviderSubscriptionId, ProviderCustomerId | text | Set for `Paid` | Moneta's subscription and customer ids |
| Subscription.CurrentPeriodEndsAt | timestamptz | Set for `Paid`; for a grant, its end date if any | For a cancelled subscription, the end it is expected to reach |
| Subscription.ScheduledPlan, ScheduledPeriod | enum | Optional | A change sent through Mosaic that Moneta holds for the renewal: a shorter period, or a smaller plan on the same period |
| Subscription.ScheduledAt | timestamptz | Optional | The renewal the scheduled change waits for |
| Subscription.UpdatedAt | timestamptz | Required | Concurrency token: concurrent events retry |
| Subscription.LastEventAt | timestamptz | Optional | When the last event applied occurred: older ones are skipped |
| BillingEvent.Id | bigint | Primary key | Internal key |
| BillingEvent.EventId | text | Required, unique | Moneta's event identifier; a repeated event is ignored |
| BillingEvent.EventType | text | Required | |
| BillingEvent.OccurredAt, ProcessedAt | timestamptz | Required | Events are applied in `OccurredAt` order per subscription |

#### 4.9.1 Plans

| Plan | Storage | Item size | Monthly (USD / BRL) | Yearly (USD / BRL) |
| --- | --- | --- | --- | --- |
| Sync | 1 GB | 50 MB | $4 / R$19,90 | $40 / R$199,00 |
| Sync Plus | 10 GB | 200 MB | $8 / R$39,90 | $80 / R$399,00 |
| Sync Pro | 100 GB | 200 MB | $15 / R$74,90 | $150 / R$749,00 |

Prices live in Moneta's catalogue, each with its amount in BRL and in USD; the prices above are those amounts.
The server maps Moneta's price ids to plans through its configuration (see the [Operations & Infrastructure
Document](Operations%20%26%20Infrastructure%20Document.md)) and reads the amounts from Moneta. Moneta's checkout
settles which currency applies, from the billing country.

#### 4.9.2 Subscription status

The server keeps a paid subscription's status from Moneta's events, read through `ArturRios.Billing.Moneta`, which
reports Moneta's states as `ArturRios.Billing`'s neutral ones. Moneta decides everything about payment: renewals,
retries, suspension, cancellation for non-payment, refunds and disputes. Mosaic ends a paid subscription only when
Moneta reports it ended, whatever the cause. In case an event is lost, the daily job reads back from Moneta a
cancelled, past-due or unpaid subscription still not ended a day past its period end, and ends it when Moneta answers
that it has ended (FR-BL-16).

| Moneta's state (neutral state) | Mosaic's status | Uploads | What the apps say |
| --- | --- | --- | --- |
| Active (Active) | `Active` | Accepted, within the plan | The plan and its renewal date |
| PastDue (PastDue), while Moneta retries the renewal | `PastDue` | Accepted | The payment is late |
| Suspended (Unpaid) | `Unpaid` | Refused; nothing is scheduled for deletion | The payment is overdue, and how to pay it in Moneta's customer area (UC-74); once Moneta reports it paid, back to Active, syncing resumes |
| Active, cancelled at the end of the period | `Cancelled` | Accepted until the period ends | Cancelled, and active until the period ends; then ended when Moneta reports it (UC-76) |
| Canceled (Canceled), ended now | `Ended` | Refused; the vault's 30 days start (UC-76) | Syncing stopped, and the date the server deletes the vault |
| None: a grant (UC-77) is Mosaic's own | `Active`, then `Ended` at its end date or removal | Accepted until it ends | Granted by the server's owner, with its end date or no end |

Mosaic sells no trial; a state the package reports as Unknown changes nothing.

### 4.10 Project, BoardColumn, IssueCounter and View (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Project.Id | uuid | Primary key | |
| Project.Kind | enum | `Normal` or `Issue`; never changes | |
| Project.Name | text | Required, unique per vault ignoring case | |
| Project.Key | text | Required, 1 to 20 of `a-z`, `0-9` and `-`; unique per vault | |
| Project.ContentKeyId | uuid | Required | The project's current content key |
| Project.IsInbox | boolean | Exactly one true per vault, on a normal project | |
| Project.CreatedAt | timestamp | Required | |
| BoardColumn.Id | uuid | Primary key | |
| BoardColumn.ProjectId | uuid | Required | |
| BoardColumn.Name | text | Required, unique per project ignoring case | |
| BoardColumn.Position | real | Required; 2 to 8 columns per project | First receives new work items; last holds done tasks and closed issues |
| BoardColumn.RemovedInto | uuid | Optional, a column of the project | Set when the column is removed: the column its work items went to; the record stays |
| IssueCounter.ProjectId | uuid | Primary key, issue projects only | Its own item, changed only by conditional upload |
| IssueCounter.NextNumber | integer | Required, starts at 1, only grows | |
| View.Id | uuid | Primary key | |
| View.ProjectId | uuid | Required | 1 to 20 per project |
| View.Name | text | Required, at most 50 characters, unique per project ignoring case | |
| View.Type | enum | `List`, `Table`, `Board`, `Roadmap` | |
| View.Filters, Sorting, Grouping | JSON | Optional | |
| View.Columns | JSON | Optional, tables only | Fields shown and their order |
| View.Position | real | Required | Order of the project's views |
| View.RemovedAt | timestamp | Set when deleted | A deleted view keeps its record, as a removed column does, so views merged from several devices can bring back the one deleted last (UC-66) |
| LastView.ProjectId, ViewId | uuid | Device setting, never synced | |

A project, each board column, each view and an issue project's counter is a record of its own (kinds `project`,
`board-column`, `view` and `issue-counter`), merged field by field like a pin; its body carries `format: 1`, and a
device leaves alone a record of a format it does not know. The Inbox's identifiers and content key are derived from
the vault key (libsodium `crypto_kdf_derive_from_key`, context `MosInbx1`), and its records are the same on every
device, so two devices that make it before syncing make one Inbox; a device that already holds a project marked as
the Inbox makes none, so the Inbox keeps its identifiers when the vault key is replaced (FR-VK-20). The name *Inbox*
and the key `inbox` are left to it, even once it is renamed.

A board's columns settle the same way on every device, from their records alone. A moved column takes a position
between its new neighbours and changes no other column, so two devices that reorder offline keep each one's move;
equal positions go by identifier. A work item that names a removed column belongs to the column it names in
`RemovedInto`, or to the first column when that one is removed too. A board merged to more than 8 columns keeps them
all, and adding waits until it has fewer than 8; a board merged to fewer than 2 gets back, empty, the column removed
last, then the one before, until it has 2. Two columns of a board with one name, ignoring case, leave it to the
column made first (when its record was first written; ties by the lower identifier), and the newer takes the next
numbered name the board does not have (*Review 2*). A task's done state follows its column: a task in the last column
that is not done becomes done, as from when it entered that column or when that column became last, whichever is
later, and a done task out of the last column reopens. Only a full device saves what settling changed.

### 4.11 WorkItem, Subtask, Recurrence and TodayPlan (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| WorkItem.Id | uuid | Primary key | |
| WorkItem.Kind | enum | `Task` in a normal project, `Issue` in an issue project | |
| WorkItem.ProjectId | uuid | Required | |
| WorkItem.ColumnId | uuid | Required, a column of the project | |
| WorkItem.Position | real | Required | Order within the column |
| WorkItem.Title | text | Required, at most 200 characters | |
| WorkItem.Description | text | Optional, Markdown | |
| WorkItem.StartDate | date | Optional, not after the due date | A calendar date, in no time zone |
| WorkItem.DueDate | date | Optional | A calendar date, in no time zone |
| WorkItem.DueTime | time | Optional, only with a due date | |
| WorkItem.Tags | text list | Optional, compared ignoring case | An issue's labels |
| WorkItem.PomodoroEstimate | integer | Optional, ≥ 1 | |
| WorkItem.CompletedAt | timestamp | Set while in the last column | When the task was done or the issue closed |
| WorkItem.Number | integer | Issues only; empty while a draft; unique per project | |
| WorkItem.NumberedIn | uuid | Issues only; set with `Number` | The project the number was given in; an issue in another project is numbered again on its next sync (UC-62) |
| WorkItem.CloseReason | enum | Issues only: `Completed` or `NotPlanned`, set exactly while closed | |
| WorkItem.MilestoneId | uuid | Issues only, optional, a milestone of the project | |
| Subtask.Id, WorkItemId, Text, Done, Position | uuid, uuid, text, boolean, real | Text required | |
| Recurrence.WorkItemId | uuid | Primary key, tasks only | |
| Recurrence.Kind | enum | `Schedule` or `AfterCompletion` | |
| Recurrence.Weekdays, DayOfMonth, Interval, IntervalUnit | various | Per kind; interval ≥ 1 | Schedule rule |
| Recurrence.DaysAfterCompletion | integer | ≥ 1 for `AfterCompletion` | |
| Recurrence.AnchorDay | integer | 1 to 31, every N months only | The day of the month the rule keeps, from the due date when the rule is saved or the due date is changed in the work item's form; a move on the calendar (UC-42) leaves it |
| WorkItem.ScheduledFor | date | Optional, repeating tasks only | The day the rule gave this occurrence: set when the occurrence is made, kept when it is moved on the calendar, set to the due date when the due date is changed in the form or the rule changes; absent means the due date. The next occurrence is the rule's first date after both it and the due date |
| TodayPlan.WorkItemId | uuid | Primary key | |
| TodayPlan.Date | date | Required | The day the work item was planned for. Kept as the field `plannedFor` (YYYY-MM-DD, on the planning device's calendar) of the work item's record, merged with its other fields: at most one plan per work item, and removing it clears the field |
| WorkItemNoteLink.WorkItemId, NoteId | uuid, uuid | Unique pair | Link from a work item to a note, by the note's item id, so it follows renames and moves |

A work item is a record of kind `work-item`, encrypted with its project's content key, carrying `format: 1` and
merged field by field. Its subtasks, tags and note links are kept one field per entry, so two devices that changed
them before syncing keep both sides' entries. A task's recurrence is one field of its record, so two devices that
changed it before syncing keep one side's whole rule, never a mix of both. A repeating task's next occurrence takes
an identifier derived from the completed occurrence's, under a key derived from its project's content key (which an
agent device of the project holds, and the server never does), and writes its fields as of time zero: two devices
that complete one occurrence before syncing make one next occurrence, and a later edit of it wins.

### 4.12 Milestone, Comment and HistoryEntry (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Milestone.Id | uuid | Primary key | |
| Milestone.ProjectId | uuid | Required, an issue project | |
| Milestone.Title | text | Required, at most 200 characters, unique per project ignoring case | |
| Milestone.Description | text | Optional, Markdown | |
| Milestone.DueDate | date | Optional | |
| Milestone.ClosedAt | timestamp | Set while closed | |
| Milestone.CreatedAt | timestamp | Required | Decides which of two milestones given one title before syncing keeps it (FR-PJ-13's rule, UC-65) |
| Comment.Id | uuid | Primary key | |
| Comment.WorkItemId | uuid | Required, an issue | |
| Comment.Body | text | Required, at most 65,536 characters, Markdown | |
| Comment.DeviceId | uuid | Required | The device that wrote it |
| Comment.CreatedAt, EditedAt | timestamp | CreatedAt required | |
| HistoryEntry.Id | uuid | Primary key | |
| HistoryEntry.ItemId | uuid | Required | A work item, milestone, comment, project or view |
| HistoryEntry.WorkItemId | uuid | Set for a comment's entry | The issue the comment is on, so the issue's history shows its comments' changes (UC-64) |
| HistoryEntry.DeviceId | uuid | Required | |
| HistoryEntry.At | timestamp | Required; removed after 1 year | |
| HistoryEntry.Changes | JSON | Required | Each field's old and new values |
| HistoryEntry.Undoes | uuid | Set for an undo | The entry it undoes (UC-69), part of the signed bytes |
| HistoryEntry.Signature | bytea | Required | The device's Ed25519 signature |

A history entry is a record of its item's project, encrypted with the project's content key; one for a
project-less item uses the personal key. When a work item moves to another project, the first full device to sync re-encrypts its
comments' and history entries' records, and a moved milestone's, under the new project's key, their content
unchanged; an agent device never does, and another device rejects an agent's upload of a history entry another
device made (`agent-history`), as it rejects an agent's change of another device's comment. Moving an item to the Trash and restoring it are
entries too. Only full devices remove entries older than a year from the server; a permanent delete or purge
removes an item's whole history, its comments' included, and a removed history record wins over a re-encryption
made meanwhile.

### 4.13 Event, CalendarSubscription and SubscribedEvent (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| Event.Id | uuid | Primary key | |
| Event.Title | text | Required | |
| Event.When | start and end timestamps, or a date | Required; the end after the start | One field: a timed event's start and end, or an all-day event's date, so a merge never pairs one device's start with another's end |
| Event.Place, Notes | text | Optional | |
| Event.Reminders | integer list | Optional; 0 to 40,320, each once | Minutes before the start |
| Event.Repeat | text and text | Optional | An iCalendar RRULE and the IANA time zone it is read in, the zone of the device that set it, so a repeat keeps its local time across daylight-saving changes |
| Event.Exceptions | list | Optional | Occurrences changed (their own title, times, place, notes and reminders) or removed, each keyed by the occurrence's original start; moved with the series when its start moves |
| Event.CreatedAt | timestamp | Required | |
| CalendarSubscription.Id | uuid | Primary key | |
| CalendarSubscription.Name | text | Required, 1 to 100 characters | |
| CalendarSubscription.Address | text | Required, `http` or `https` | Encrypted like any record |
| CalendarSubscription.Color | text | Required, a palette name | One of 8: blue, green, gold, orange, red, pink, brown, indigo, each with a light and a dark value |
| SubscribedEvent | — | Device cache only, never synced | The last feed read of a subscription, up to 20,000 events, with when it was refreshed and whether the last refresh failed; cleared at sign-out |

An event's record is merged field by field, the later change to each field winning; each reminder and each exception
is a field of its own, so two devices that changed different occurrences, or added different reminders, keep both.
Occurrences are computed for the range shown, never stored.

A calendar subscription is merged field by field too. Removing one deletes it at once (UC-44): it is not one of the
items FR-TR-01 keeps in the Trash, and its removal wins over a change another device had not synced, unlike FR-SY-27
and FR-SY-28.

### 4.14 PomodoroSession and PomodoroSettings (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| PomodoroSession.Id | uuid | Primary key | |
| PomodoroSession.Kind | enum | `Focus`, `ShortBreak`, `LongBreak` | |
| PomodoroSession.WorkItemId | uuid | Optional | |
| PomodoroSession.StartedAt, EndsAt | timestamp | Required | |
| PomodoroSession.Length | duration (ms) | Set once at start from the settings in force; never changed | The focus time a completed session counts in the focus history, whatever pauses moved `EndsAt` (UC-48); a session without it counts `EndsAt − StartedAt` |
| PomodoroSession.PausedAt | timestamp | Set exactly while paused | Remaining time is kept from it; a resume sets `EndsAt` to the resume time plus `EndsAt − PausedAt` and clears it, a stop clears it (UC-46) |
| PomodoroSession.State | enum | `Running`, `Paused`, `Completed`, `Stopped`; at most one `Running` or `Paused` per vault | Two found together after an offline start: the later `StartedAt` (then the greater id) stays, the earlier one, still on at that start, becomes `Stopped` (UC-45) |
| PomodoroSession.DeviceId | uuid | Required | The device that started it, so it knows its own sessions |
| PomodoroSession.SupersededBy | uuid | Set when a later session stopped it | The later session, whose device is named to the User |
| PomodoroSettings.FocusMinutes, ShortBreakMinutes, LongBreakMinutes | integer | Each ≥ 1; the User may set focus up to 240 and each break up to 120 (UC-49) | Defaults 25, 5, 15 |
| PomodoroSettings.SessionsBeforeLongBreak | integer | ≥ 1; the User may set up to 12 (UC-49) | Default 4 |

### 4.15 Vault index, sync state and keys (app)

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| VaultFile.Path | text | Primary key, relative to the vault | Note, drawing or attachment; a folder made on its own is an item of kind `folder` named by its path, kept with the sync state rather than here, and other folders are implied by the files' paths |
| VaultFile.ItemId | uuid | Required, unique | Its item in the remote |
| VaultFile.ModifiedAt, Hash | timestamp, text | Required | For detecting outside changes |
| Pin.Note, Pinned | uuid, boolean | A record of kind `pin`, merged field by field | Pins a note by its item id, so the pin follows renames and moves. A note's pin is the latest change among its pin records, pinned winning a tie; a note sent to the Trash loses its pin |
| NoteLink.FromPath, ToTarget | text | | Links and embeds, for backlinks and renames: one row per link with its position, the target as written, heading or block, whether it embeds, and the resolved path, unset while nothing is there so a later note fills its backlinks |
| NoteLinkFile.Path, Size, ModifiedAt | text, bigint, timestamp | | The files the note index (links, tags and text) has read, to re-read those changed by other apps and rebuild a missing index |
| NoteTag.Path, Tag | text | Tag lowercased | |
| Search index | FTS5 table | Tokenizer `unicode61 remove_diacritics 2` | Each note's title, folder and text, so a search ignores case and accents; ranked with the title weighing most |
| SyncState.ItemId, Revision, MergeBase | uuid, bigint, blob | | Last synced revision and, for notes, the merge base |
| SyncState.ChangedAt, RevisedAt | timestamp, timestamp | ChangedAt required | ChangedAt: when the item last changed on this device, saved or downloaded. RevisedAt: when its content or name last changed on any device, from its revision's encrypted header (below); unset for a revision written before change times travelled, which then counts as ChangedAt |
| RemoteSettings | — | Device setting | The remote's kind and address or folder; drive tokens in secure storage |
| TemplatesFolder | — | Device setting | The folder whose notes are templates (FR-NO-03) |
| AttachmentsFolder | — | Device setting, `attachments` by default | Where added attachments are copied (FR-NO-16) |
| KeyReplacement | — | Secure storage only | The replacement under way (UC-59): its phase, the vault key version it replaces, the new vault key, envelopes and content keys, kept before they are sent so none is lost; the items still to re-encrypt are those whose key has a successor, so an interrupted replacement resumes without sending anything twice |
| VaultMove | — | Device state | A move under way (UC-55): its target, its phase and the new remote's session in secure storage, with the items already uploaded and their hashes, so an interrupted move resumes; on another device, the move found, so it stops syncing |
| Device keys, vault key, content keys | — | Secure storage only, never in SQLite | |
| SignInChallenge | — | Secure storage only, CLI | A sign-in's two-factor challenge kept between commands when the CLI has no terminal (UC-70, owner's decision of 2026-12-14): its token and methods, deleted once used, refused, expired or replaced, and at sign-out |

In a folder or drive remote, the same data lives as files in Mosaic's folder: one file per item revision
under a random name, holding its content key identifier, base revision, device and signature beside the
ciphertext; the passphrase and recovery envelopes; one file per content key wrapped by the vault key and per
key sealed to a device; the signed device list; and pairing request and answer files.
A folder remote (UC-56) and Dropbox (UC-57, in Mosaic's app folder) lay them out as layout 1, every JSON
file carrying `"format": 1`:
`items/<number>-<128 random bits>`, the number one above the revision it was based on (1 for a new item), so
a revision not above the one held is refused as a rollback (FR-SY-24); `keys/<key id>`; `vault/envelopes`,
`vault/devices`, `vault/purged` (the day of the last Trash purge), `vault/moved` (where the vault went, after
a move) and `vault/lock`, an exclusive lock naming its program and stale after 30 seconds; and `pairing/<id>/`
while a pairing runs. Nothing there names the vault, a title or a path.

Each item revision is encrypted with its kind and name in a header before its body, so a remote sees neither. The
header also says when a change brought the item back out of another device's Trash, and, as `changedAt`, when its
content or name last changed (UC-38): set by the device that changes them, kept by every other device as it
applies, re-encrypts or re-keys the item, the later of the two in a merge, and its own side's in a conflict copy.
Both are optional, so the format stays 1 and a reader that knows neither ignores them.

---

## 5. API and Live Updates Overview

All endpoints are served by `mosaic-api` under `/api`, over HTTPS, and return the `DataOutput` envelope.
Anonymous endpoints are rate-limited. Every other endpoint needs a device session's access token. A request
from an agent device to an endpoint outside its rights (§7) is refused.

### 5.1 Identity Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| POST | `/api/auth/invitations/check` | Is an invitation code valid for Mosaic's scope | FR-AC-02 |
| POST | `/api/auth/register` | Register with an invitation, then sign in the device with its public keys | FR-AC-01, FR-AC-08, FR-AC-09 |
| POST | `/api/auth/login` | Sign in with email and password; returns a device session or a two-factor challenge. With `owner: true`, relayed without a scope ID and accepted only for the Scope Admin that owns Mosaic's scope (UC-77); a token of the wrong kind on either path is answered as wrong credentials | FR-AC-03, FR-AC-08, FR-AC-09 |
| POST | `/api/auth/2fa/verify` | Complete a two-factor challenge; returns a device session; `owner: true` when the sign-in was the Owner's | FR-AC-04, FR-AC-09 |
| POST | `/api/auth/2fa/challenge/resend` | Resend a challenge's email code | FR-AC-04 |
| POST | `/api/auth/google` | Sign in or register with a Google ID token | FR-AC-05, FR-AC-08, FR-AC-09 |
| POST | `/api/auth/password-recovery` | Request a password-reset email; with `owner: true`, relayed with Mosaic's scope ID and `scopeAdmin: true` (Heimdall FR-PR-09), so Heimdall's email comes from Mosaic's sender and links to the web version's reset page, as a User's does (UC-04, UC-77) | FR-AC-06 |
| POST | `/api/auth/password-reset` | Reset the password with the emailed token | FR-AC-06 |
| POST | `/api/sessions/renew` | Exchange a renewal token for new tokens | FR-AC-10, FR-AC-11 |
| DELETE | `/api/sessions/current` | Sign out the calling device | FR-AC-13 |

### 5.2 Account Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| GET | `/api/accounts/me` | Account details, plan (`granted` for a grant, which never renews), and storage use with the quota and the item limit (null until a plan sets them on the hosted server), so a device refuses a file over the limit before copying it | FR-AC-14, FR-SY-13 |
| DELETE | `/api/accounts/me` | Close the account after re-authentication: a password (then a challenge code when Heimdall asks), or a Google token and nonce; re-authentication failures answer 403 or 400, never 401 | FR-AC-15 |

### 5.3 Vault, Key and Pairing Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| GET | `/api/vault` | Whether a vault exists, and its envelopes; 404 without one, 410 `vault-deleted` once the server deleted it after the subscription ended (UC-76), 403 for an agent device | FR-VK-07, FR-VK-12 |
| POST | `/api/vault` | Create the vault: both envelopes (`wrappedKey`, `salt`, `opsLimit`, `memLimit`) and the first content keys (`id`, `kind`, `wrappedKey`), exactly one of them `Personal`, in one operation; 409 when the account already has them, 403 for an agent device. Over a vault the server deleted (UC-76), only a device that holds it uploads it again, naming its `vaultKeyVersion`: 410 without one, 402 without a live subscription, 409 for the second device to try | FR-VK-01 through FR-VK-04, FR-VK-15 |
| PUT | `/api/vault/passphrase-envelope` | Replace the passphrase envelope, naming the `replacedWrappedKey` the device read: 409 when it changed meanwhile, 404 without a vault, 403 for an agent device; limited per account | FR-VK-11, FR-VK-12 |
| PUT | `/api/vault/envelopes` | Replace the vault key after a full device's removal, in one transaction: both envelopes, every content key wrapped again, a successor for each key due (`replaces`), the new vault key sealed to every remaining full device and each successor to the agent devices that held the key it replaces; names the `vaultKeyVersion` it replaces (409 when another replacement came first, or a key or device was added meanwhile; 200 when the same replacement is sent again); needs the caller's claim | FR-VK-19, FR-VK-20 |
| PUT | `/api/keys/replacement-claim` | Claim the key replacement for the calling full device, or renew its claim, for two minutes; 409 naming the holder while another device holds it. `DELETE` releases it | FR-VK-21 |
| GET | `/api/keys` | The content keys wrapped by the vault key (`id`, `kind`, `wrappedKey`; full devices), and the keys sealed to the calling device; 410 `vault-deleted` once the server deleted the vault (UC-76) | FR-VK-15, FR-VK-18 |
| PUT | `/api/keys/{id}` | Create a content key, wrapped by the vault key: 201, or 200 when the same key is sent again; 409 when another key has the id (a stored key is never replaced), 403 for an agent device; with `replaces`, the successor of a key a removed agent device held (needs the caller's claim); an optional `vaultKeyVersion` refuses a key wrapped by a vault key replaced since (409) | FR-VK-15, FR-VK-19 |
| DELETE | `/api/keys/{id}` | Retire a replaced content key once no item the vault keeps uses it (409 while one does), erasing its wrapped bytes and the keys sealed of it; needs the caller's claim | FR-VK-19 |
| PUT | `/api/devices/{id}/keys` | Seal keys to a device: during a replacement, with the caller's claim, the vault key to a full device or a successor to an agent device that held the key it replaces; otherwise give an agent device a project, its current content key sealed to it alone (400 for a key that is not a project's current key or for a full device, 404 for an unknown or removed device, 409 while another device holds the claim) | FR-VK-18, FR-VK-19, FR-DV-06 |
| DELETE | `/api/devices/{id}/keys/{keyId}` | Take a project from an agent device, recording its key as due to be replaced: `{ deviceId, keyId, removed, keyReplacement }`, `removed` false when the device no longer held it; 409 for the device's last project, a key replaced meanwhile, or while another device holds the claim; 400 for a full device | FR-DV-06 |
| POST | `/api/pairings` | Open a pairing from an unlocked full device: the device kind and, for an agent, the projects | FR-VK-09 |
| PUT | `/api/pairings/request` | The new device sends its public keys with the QR secret or the typed code (anonymous) | FR-VK-09, FR-VK-10 |
| GET | `/api/pairings/{id}` | The creator reads the request | FR-VK-10 |
| PUT | `/api/pairings/{id}/approval` | The creator approves with the keys sealed to the new device | FR-VK-09, FR-VK-10 |
| POST | `/api/pairings/claim` | The new device claims its sealed keys and a device session (anonymous, with the one-time claim token its request received): 202 while waiting, 410 when declined or expired | FR-VK-09, FR-VK-10, FR-AC-09 |

### 5.4 Device Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| GET | `/api/devices` | List the vault's devices, with their kind, public keys and an agent device's projects, and for a full device the keys due to be replaced; `removedSigners` gives the signing keys of devices whose session ended and the last revision of theirs to accept | FR-DV-01, FR-DV-05, FR-SY-21 |
| DELETE | `/api/devices/{id}` | Remove another device, ending its session, taking its sealed keys and recording the keys due to be replaced (full devices only): 409 for the calling device, 404 for an unknown device or another account's, limited per account | FR-DV-02, FR-DV-03, FR-VK-22 |

### 5.5 Sync Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| GET | `/api/changes?since={revision}&limit={n}` | The change feed, paged (`changes`, `cursor`, `more`); an agent device's holds only its projects' items; 410 `vault-deleted` once the server deleted the vault (UC-76) | FR-SY-09, FR-SY-11, FR-SY-22 |
| PUT | `/api/items/{id}` | Upload a revision: the encrypted content as the body, with base revision, content key, trashed time and signature in `Mosaic-*` headers; 409 with the current revision when the base is stale, 413 with the use and the quota, 402 without an active subscription when payments are on | FR-SY-01, FR-SY-02, FR-SY-13, FR-SY-14, FR-SY-20, FR-SY-22, FR-SY-23, FR-TR-05, FR-BL-02 |
| GET | `/api/items/{id}/content` | Download the current revision's encrypted content, device and signature | FR-SY-03, FR-SY-11, FR-SY-21 |
| DELETE | `/api/items/{id}` | Delete an item permanently (full devices only) | FR-TR-04, FR-SY-22 |

### 5.6 Calendar Endpoint

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| POST | `/api/calendar-feed` | Fetch a feed for the web version (`{ address }`) | FR-CA-11 |

### 5.7 Plans and Billing Endpoints

| Method | Path | Description | Requirement |
| --- | --- | --- | --- |
| GET | `/api/server` | Whether payments are enabled, and the plans with their storage, item size and prices, each plan's as `[{ period, amounts: [{ currency, amount }] }]` in cents of BRL and of USD, read from Moneta's catalogue, kept for an hour and empty until Moneta first answers; Moneta's checkout settles which currency applies. With payments disabled, no plans and the server's limits instead, null where there is none (anonymous, cached for five minutes) | FR-BL-01, FR-BL-14 |
| GET | `/api/subscription` | The account's subscription (source, plan, period, status, whether uploads are accepted, period end, scheduled change), the vault's deletion date (`vaultDeletesAt`, shown as soon as the subscription is past its end) and the date it was deleted (`vaultDeletedAt`), and the stored bytes with the limits; full devices only, never cached | FR-BL-05 through FR-BL-10 |
| POST | `/api/subscription/checkout` | Start a Moneta checkout for a plan and period, carrying the account's public identifier as its reference and its email when Heimdall verified it, and answer the checkout's id and link; full devices only, refused while a grant accepts uploads or a paid subscription is live, an unpaid one included; 20 an hour per account | FR-BL-03, FR-BL-15 |
| POST | `/api/subscription/change/preview` | When a change of plan or period applies, by Moneta's timing (FR-BL-05), and its new price, without asking Moneta; refused as the change would be | FR-BL-05 |
| POST | `/api/subscription/change` | Send a change of plan or period to Moneta, which applies it at once or schedules it for the renewal, once the data fits a smaller plan; one change at a time, 30 an hour per account with previews and keeps | FR-BL-05, FR-BL-06 |
| DELETE | `/api/subscription/change` | Keep the current plan: send the current price to Moneta, which clears its scheduled change, and clear it on the server | FR-BL-06 |
| POST | `/api/subscription/portal` | A new session link to Moneta's customer area for the account's Moneta customer, linking back to the app; never stored; 20 an hour per account | FR-BL-08, FR-BL-15 |
| POST | `/api/billing/events` | Moneta's events, signed under Standard Webhooks (anonymous, verified by `ArturRios.Billing.Moneta`); Moneta sends every event of the Owner's seller, and one that names no Mosaic account is answered and not recorded | FR-BL-04, FR-BL-07, FR-BL-09, FR-BL-15 |
| POST | `/api/admin/grants` | Grant an account, named by its email, a plan until a date or with no end (owner only: a full device of the Owner's account, re-authenticated with Heimdall on every call by `{password}` or `{challengeToken, code}`, else 403 `not-owner`); 404 `account-not-found`, 409 `email-ambiguous`, or `paid-subscription-live` while a paid subscription is live, an unpaid one included; limited per account | FR-BL-11 |
| POST | `/api/admin/grants/removal` | Remove an account's grant, ending it now as UC-76 ends any subscription (owner only, re-authenticated as for a grant); 409 `no-grant` | FR-BL-11 |

### 5.8 Live Updates Hub

`/hubs/sync`, SignalR, authenticated by the access token.

| Message | Direction | Content | Requirement |
| --- | --- | --- | --- |
| `ItemsChanged` | Server → devices | Item identifiers and revision numbers, only those a device may receive | FR-SY-10, FR-SY-22, FR-PO-07 |
| `KeysChanged` | Server → devices | Keys were created, sealed, taken from an agent device or retired | FR-VK-19, FR-DV-06 |
| `DeviceSignedOut` | Server → device | Sent to the removed device before closing its connection, with the reason (`DeviceRemoved` or `AccountClosed`) | FR-DV-03 |
| `PairingRequested` | Server → creator device | A new device asked to pair | FR-VK-10 |
| `SubscriptionChanged` | Server → devices | The subscription as `GET /api/subscription` gives it: the plan, its status, a scheduled change or a downgrade warning | FR-BL-04, FR-BL-07 |

---

## 6. Non-Functional Requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | The system shall show a change on the vault's other online devices within 2 seconds through a Mosaic server, 5 seconds through Dropbox and 15 seconds through OneDrive. |
| NFR-02 | Performance | The app shall return full-text search results within 500 ms in a vault of 10,000 notes on a PC. |
| NFR-03 | Performance | The app shall open to the Today dashboard within 2 seconds on a PC. |
| NFR-04 | Security | No remote shall store plaintext of any item, name or record; a test inspects the data stored by each remote. |
| NFR-05 | Security | The system shall carry all traffic between the app, the server, Heimdall, Moneta and the drives over TLS. |
| NFR-06 | Security | The app shall derive keys from the passphrase and the recovery key with Argon2id at parameters stored in each envelope, so they can be raised later. |
| NFR-07 | Privacy | A remote shall see only identifiers, revision numbers, sizes, change times, trash times, the content key and signing device of each item, and the devices' public keys. |
| NFR-08 | Security | The server shall rate-limit the anonymous endpoints per address and per account. |
| NFR-09 | Security | Access tokens shall expire within minutes and renewal tokens be single-use; the lifetimes are configured. |
| NFR-10 | Security | The system shall never log tokens, passwords, codes, envelopes, keys, encrypted contents, calendar addresses, drive tokens, or Moneta's ids, API key, webhook secret and event bodies. |
| NFR-11 | Availability | The first release states no availability target for the hosted service; its terms say so. |
| NFR-12 | Recoverability | The hosted service shall back up PostgreSQL and the storage volume daily, with a written restore procedure. |
| NFR-13 | Compatibility | A vault shall open unchanged in Obsidian after Mosaic has used it, and an Obsidian vault unchanged in Mosaic. |
| NFR-14 | Offline | The installed apps and the CLI shall offer every feature offline except sign-in, pairing, subscriptions, numbering an issue and refreshing calendar subscriptions; the installed web version shall work offline with the data it holds. |
| NFR-15 | Usability | The web version shall be usable from a 360-pixel-wide phone screen to a desktop. |
| NFR-16 | Accessibility | Every view of a project shall be operable by keyboard. |
| NFR-17 | Maintainability | Each repository shall keep merged line coverage at or above 90%. |
| NFR-18 | Portability | The app and the CLI shall share one core and run on Android, Linux, Windows and current browsers, with platform code only behind the storage, secure storage and remote interfaces. |
| NFR-19 | Security | The app shall load no code but its own build: no plugins or other outside code. |
| NFR-20 | Performance | The CLI shall answer a read command within 1 second on an unlocked, synced PC, syncing within that time when the remote answers in time and otherwise answering from its data and saying so. |
| NFR-21 | Reliability | A key replacement shall show its progress and resume after an interruption, the app quitting included, until it completes; until then the removed device's session stays ended and no new key is sealed to it. |
| NFR-22 | Reliability | The server shall apply a Moneta event within 1 minute of receiving it, and applying the same event twice shall change nothing. |
| NFR-23 | Security | The server shall refuse a Moneta event whose Standard Webhooks signature does not verify or whose timestamp is more than 5 minutes from the server's clock, as `ArturRios.Billing.Moneta` checks them, answering without changing anything. |
| NFR-24 | Usability | Every CLI command's JSON output shall keep its shape within a major version, so agents and scripts can rely on it. |

---

## 7. Authorization Matrix

| Operation | Anonymous | User (full device) | Agent device | Owner | Moneta |
| --- | --- | --- | --- | --- | --- |
| Check an invitation, register, sign in, recover a password | ✅ | ✅ | ❌ | ✅ | ❌ |
| Read the public page, the privacy notice and the server's plans | ✅ | ✅ | ✅ | ✅ | ❌ |
| Renew a session, sign out | ❌ | ✅ | ✅ | ✅ | ❌ |
| Read or close the account | ❌ | ⚠️ own only | ❌ | ⚠️ own only | ❌ |
| Create the vault, read envelopes, change the passphrase | ❌ | ⚠️ own only | ❌ | ⚠️ own only | ❌ |
| Create content keys, seal keys to devices, retire keys | ❌ | ⚠️ own vault | ❌ | ⚠️ own vault | ❌ |
| Read the keys sealed to the calling device | ❌ | ✅ | ✅ | ✅ | ❌ |
| Open or approve a pairing | ❌ | ⚠️ from an unlocked device of the vault | ❌ | ⚠️ same | ❌ |
| Request or claim a pairing | ⚠️ with the secret or code, before expiry | ⚠️ same | ⚠️ same | ⚠️ same | ❌ |
| List devices | ❌ | ⚠️ own vault | ⚠️ own vault | ⚠️ own vault | ❌ |
| Remove a device | ❌ | ⚠️ own vault | ❌ | ⚠️ own vault | ❌ |
| Read the change feed, download items | ❌ | ⚠️ own items | ⚠️ its projects' items | ⚠️ own items | ❌ |
| Upload items | ❌ | ⚠️ own items, within the plan | ⚠️ its projects' items, within the plan | ⚠️ own items, within the plan | ❌ |
| Delete items permanently | ❌ | ⚠️ own items | ❌ | ⚠️ own items | ❌ |
| Fetch a calendar feed through the pass-through | ❌ | ✅ | ❌ | ✅ | ❌ |
| Subscribe, change the plan, open the customer area | ❌ | ⚠️ own account | ❌ | ⚠️ own account | ❌ |
| Send billing events | ❌ | ❌ | ❌ | ❌ | ⚠️ signed |
| Grant or remove a plan | ❌ | ❌ | ❌ | ✅ | ❌ |
| Send invitations | ❌ | ❌ | ❌ | ⚠️ in Heimdall, not in Mosaic | ❌ |

Legend: ✅ allowed · ⚠️ allowed under the stated condition · ❌ denied.

The rest runs on the devices over the vault's own data. The server's only authorization over it is that an
account reaches only its own items and an agent device only its projects' items, with no deletion. In a
folder or drive remote there is no server: the devices themselves refuse what an agent device may not do
(FR-SY-21, FR-CL-12), since every change carries its device's signature.

| Operation on the device | Full device | Agent device |
| --- | --- | --- |
| Notes, drawings, attachments, the calendar, Pomodoro, the Trash | ✅ | ❌ |
| Create a project, rename it or change its key, delete a project | ✅ | ❌ |
| Add, rename, reorder or remove a board's columns | ✅ | ❌ |
| Create and edit work items and milestones, close and reopen them | ✅ | ⚠️ its projects |
| Delete a work item, a milestone or a view | ✅ | ❌ |
| Write a comment | ✅ | ⚠️ its projects |
| Edit or delete a comment | ✅ | ⚠️ its own, in its projects |
| Create, change and rename views | ✅ | ⚠️ its projects |
| Review history | ✅ | ⚠️ its projects |
| Undo a change from history | ✅ | ❌ |
| Pair, remove devices, change the remote | ✅ | ❌ |

---

## 8. Deletion and Lifecycle Strategy

```mermaid
flowchart TD
    A[User deletes something] --> B{What?}
    B -->|Note, drawing, attachment, folder,<br/>work item, milestone or event| T[Move to the Trash:<br/>item marked trashed]
    B -->|Normal project| P{Its tasks?}
    P -->|Move to Inbox| P1[Open tasks move to the Inbox's<br/>first column, done ones to its last]
    P -->|Delete with it| P2[Tasks move to the Trash]
    P1 --> T
    P2 --> T
    B -->|Issue project| IP{Its issues and milestones?}
    IP -->|Move to another<br/>issue project| IP1[They move and get<br/>new numbers there]
    IP -->|Delete with it| IP2[They move to the Trash]
    IP1 --> T
    IP2 --> T
    B -->|Inbox| X[Refused]
    B -->|Last view of a project| X
    B -->|Comment| CM[Removed at once;<br/>kept in the history]
    B -->|Board column| C{Holds work items?}
    C -->|No| C1[Column removed]
    C -->|Yes| C2[Items move to the chosen column,<br/>then the column is removed]
    B -->|Account| AC[Re-authenticate, cancel the subscription,<br/>delete every server record at once]
    T --> R{Within 30 days?}
    R -->|Restored| RS[Back where it was]
    R -->|Deleted permanently| PG[Purged from the remote,<br/>with its history]
    R -->|30 days pass| PJ[Daily purge]
```

- Trashing is a revision like any other: the item's content stays encrypted, and the remote records only
  the trash time it needs to purge. A Mosaic server purges daily; in a folder or drive remote, the first
  full device to sync each day does.
- Restoring a task whose project was purged puts it in the Inbox's first column, or its last when the task is
  done; restoring an issue or a milestone whose project is in the Trash restores the project too.
- Deleting a project puts its record, its board's columns, its views and an issue project's counter in the Trash
  at one deletion time, as one entry, restored, deleted permanently and purged together; each of those records
  carries the deletion time in its body too, so a device that sees only some of them settles the rest the same way.
  A project in the Trash frees its name and key: restored when another project has them, it takes the next numbered
  ones (FR-PJ-13). A change another device made to any of its records before the deletion reached it brings the
  whole project back (FR-SY-27); a column added offline to a deleted project goes to the Trash with it. The Inbox is
  never trashed: a full device takes it back out of the Trash. Deleting a project permanently deletes its record
  first, and the rest only once that went through, so a restore on another device leaves the whole project or none
  of it. Its content key stays, for its work items trashed on their own.
- Deleting a milestone clears it from its issues.
- A removed board column is not trashed; its work items are moved first, and its record stays, naming the column
  they went to. A work item another device moved into it before syncing goes there too, or to the first column.
- History entries older than 1 year are removed by the devices as they sync.
- When a subscription ends, the server keeps the encrypted vault for 30 days, then deletes its items,
  revisions and keys, keeping the account; the devices keep their data.
- Closing an account deletes the server's data at once, without the Trash; the vault folders already on
  devices are left in place.
- A pairing expires after its lifetime; a device session ends on sign-out, on removal by another device,
  on account closure, or when Heimdall no longer reports the identity as active. Removing a device starts
  the key replacement, which retires the keys it held once every item is re-encrypted.

---

## 9. Traceability

| Feature | Requirements |
| --- | --- |
| F-01 Accounts and invite-only access | FR-AC-01 through FR-AC-17 |
| F-02 End-to-end encrypted vault | FR-VK-01 through FR-VK-23 |
| F-03 Devices | FR-DV-01 through FR-DV-09, FR-VK-09, FR-VK-10, FR-VK-19 through FR-VK-22 |
| F-04 Sync | FR-SY-01 through FR-SY-28 |
| F-05 Notes | FR-NO-01 through FR-NO-19 |
| F-06 Diagrams and drawings | FR-DG-01 through FR-DG-08 |
| F-07 Projects and boards | FR-PJ-01 through FR-PJ-13 |
| F-08 Tasks | FR-TK-01 through FR-TK-18 |
| F-09 Today dashboard | FR-TD-01 through FR-TD-09 |
| F-10 Calendar | FR-CA-01 through FR-CA-13 |
| F-11 Pomodoro | FR-PO-01 through FR-PO-11 |
| F-12 Trash | FR-TR-01 through FR-TR-07 |
| F-13 Issue projects | FR-IS-01 through FR-IS-14, FR-SY-23 |
| F-14 Project views | FR-VW-01 through FR-VW-09 |
| F-15 Item history | FR-HI-01 through FR-HI-05 |
| F-16 Command-line interface | FR-CL-01 through FR-CL-11 |
| F-17 Agent devices | FR-CL-12, FR-DV-05, FR-DV-06, FR-SY-20 through FR-SY-22, FR-RM-06 |
| F-18 Ways to keep the data | FR-RM-01 through FR-RM-07, FR-SY-24 through FR-SY-26, FR-DV-07 through FR-DV-09, FR-TR-07 |
| F-19 Paid hosting | FR-BL-01 through FR-BL-11, FR-BL-13 through FR-BL-16 |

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
| BR-09 | FR-VK-13, FR-VK-16, NFR-07 |
| BR-10 | FR-VK-07, FR-VK-09, FR-VK-10, FR-CL-06 |
| BR-11 | FR-NO-08, FR-NO-19 |
| BR-12 | FR-NO-10, FR-NO-11, NFR-13 |
| BR-13 | FR-SY-17 |
| BR-14 | FR-TK-18 |
| BR-15 | FR-TK-17 |
| BR-16 | FR-TK-01, FR-TK-08, FR-IS-01 |
| BR-17 | FR-PJ-03 |
| BR-18 | FR-TK-09, FR-VW-05 |
| BR-19 | FR-PJ-04, FR-PJ-05, FR-PJ-06, FR-PJ-07, FR-PJ-08 |
| BR-20 | FR-TK-01, FR-TK-11, FR-TK-12, FR-IS-01, FR-IS-04, FR-IS-05 |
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
| BR-33 | FR-SY-01, FR-SY-02, FR-SY-03, FR-SY-24 |
| BR-34 | FR-TR-01, FR-TR-03, FR-TR-06, FR-TR-07 |
| BR-35 | FR-PJ-10 |
| BR-36 | FR-AC-15 |
| BR-37 | FR-SY-13, FR-SY-14 |
| BR-38 | FR-DV-01, FR-DV-02, FR-DV-09 |
| BR-39 | NFR-19 |
| BR-40 | FR-NO-07 |
| BR-41 | FR-RM-01, FR-RM-05 |
| BR-42 | FR-VK-01, FR-VK-23 |
| BR-43 | FR-VK-15, FR-VK-18 |
| BR-44 | FR-SY-22, FR-DV-05 |
| BR-45 | FR-CL-12, FR-IS-14, FR-SY-21 |
| BR-46 | FR-SY-20, FR-SY-21, FR-HI-01 |
| BR-47 | FR-HI-01 through FR-HI-05 |
| BR-48 | FR-VK-19, FR-VK-20, FR-VK-21, FR-VK-22, NFR-21 |
| BR-49 | FR-DV-07, FR-DV-09 |
| BR-50 | FR-VK-09, FR-VK-10, FR-DV-08 |
| BR-51 | FR-PJ-01, FR-PJ-12 |
| BR-52 | FR-IS-01, FR-SY-23 |
| BR-53 | FR-IS-02, FR-IS-04, FR-IS-05 |
| BR-54 | FR-IS-09, FR-IS-10, FR-IS-11 |
| BR-55 | FR-IS-12, FR-IS-13, FR-IS-14 |
| BR-56 | FR-VW-02, FR-VW-03, FR-VW-04, FR-VW-08, FR-VW-09 |
| BR-57 | FR-VW-07 |
| BR-58 | FR-RM-02 |
| BR-59 | FR-CL-06, FR-CL-07 |
| BR-60 | FR-CL-08 |
| BR-61 | FR-BL-02 |
| BR-62 | FR-BL-01, FR-BL-03 |
| BR-63 | FR-BL-05 |
| BR-64 | FR-BL-06, FR-BL-07 |
| BR-65 | FR-BL-09, FR-BL-10 |
| BR-66 | FR-BL-11 |
| BR-67 | FR-BL-03, FR-BL-04, FR-BL-08, FR-BL-16, NFR-23 |
| BR-68 | FR-BL-08, FR-BL-13 |
| BR-69 | FR-BL-14 |
| BR-70 | FR-BL-02, FR-BL-15 |
