# Brainstorm - Mosaic

An idea for one app that brings Markdown notes, a calendar, tasks, a kanban
board, Pomodoro sessions and diagrams together, with a suggested technology
stack to build it for Android, Linux, the web and Windows from one codebase.

> Source: [Mosaic: A Second Brain App](https://lab.artur-rios.tech/brainstorms/mosaic/),
> Artur Rios Lab, October 21, 2026. Refined on December 3, 2026: the features
> are specified, and the stack, sync and encryption sections are updated to
> match. Every decision is listed in [Decisions](#decisions).

An app that wants to be your second brain.

## Who it is for

Mosaic is for anyone who wants one place to organize their life on Markdown
files. It is two things at once:

- **A second brain**: notes, the links between them, diagrams and drawings.
- **A way to run the day**: tasks, a calendar, a kanban board and Pomodoro
  sessions.

It is reached from a PC or a phone, and the notes stay plain Markdown files
that outlive the app.

## Features

- Today dashboard
- Create and organize notes in Markdown
- Calendar
- To do list
- Kanban board
- Pomodoro sessions
- Mermaid diagrams
- Draw diagrams

### Today dashboard

The home screen. Opening Mosaic, on any device, lands on today:

```
┌───────────────────────────────────────────────┐
│ Today · Thu, Dec 3                 [▶ Focus]  │
├───────────────────────┬───────────────────────┤
│ Tasks for today       │ Today's calendar      │
│ ☐ Call the bank       │ 09:00 Stand-up        │
│ ☐ Review chapter 2  ▶ │ 14:00 Dentist         │
│ ☑ Pay rent            │                       │
├───────────────────────┴───────────────────────┤
│ Notes: Recent · Pinned · + New note           │
│ Tools: Calendar · Board · Drawings · Pomodoro │
└───────────────────────────────────────────────┘
```

- **Tasks for today**: every task due today or overdue, from every project,
  shows up on its own. Any other task can be added to today in one tap.
- **Today's calendar**: Mosaic's own events and the subscribed calendars'
  events for the day.
- **Notes**: recent and pinned notes, and a way to start a new one.
- **Links to the tools**: calendar, boards, drawings and Pomodoro.
- **Pomodoro in one click**: a Focus button starts a session on its own, and
  the ▶ next to each task starts one for that task.

### Notes

- **The vault is a folder of Markdown files**, organized in subfolders and
  shown as a file tree.
- **Links** between notes with `[[Note name]]`. Every note shows its
  backlinks, and renaming a note updates the links to it.
- **Tags** written as `#tag` anywhere in a note, and **full-text search**
  across the vault.
- **Images and attachments**, such as PDFs, stored in the vault and shown
  inside notes.
- **Diagrams in notes**: Mermaid code blocks are drawn in place, and drawings
  are embedded with `![[sketch.excalidraw]]`.
- **Templates** to start a note from a fixed shape, such as a meeting or a
  book.
- **Two ways to write**, chosen by the user:
  - **Live preview**: Markdown turns into formatting as it is typed, and
    `**bold**` shows as **bold** once the cursor leaves it.
  - **Edit and read modes**: raw Markdown while editing, formatted while
    reading, switched with a button.
- **A formatting toolbar** for anyone who does not know the Markdown syntax,
  which can be turned on and off.

The writing mode and the toolbar are settings of each device, since a phone
and a PC often want different ones.

**Obsidian compatible**: Mosaic follows Obsidian's link and embed syntax, so
an existing Obsidian vault opens in Mosaic as it is.

### Tasks: the to-do list and the kanban board

There are two kinds of task, and they do not mix:

- **Checklist lines**, `- [ ] Call the bank`, are a quick way to note a task
  inside a note. They live only in the note: they are not shown on the
  dashboard, the to-do list or the boards, and ticking one only changes the
  note. A checklist line can be turned into a full task in one action: the
  task goes to the to-do list and the line becomes a link to it.
- **Tasks** are the complete way to organize work. **The to-do list and the
  kanban board are two views of the same tasks.**

Tasks are organized in **projects**. Each project has its own list and its own
board. A task that belongs to no project, such as *Take the garbage out*, goes
to the **Inbox**, the default project: it always exists, cannot be deleted and
has a list and a board like any other project. A new task lands in the Inbox
unless a project is picked, and it can be moved to a project at any time.

Every board starts with three columns, *To do*, *Doing* and *Done*. Each
project can rename, reorder, add and remove columns, keeping **from 2 to 8
columns**:

- **At least 2**, because the first and last columns carry meaning: a new
  task lands in the first column, and moving a task to the last column
  completes it, as ticking it in the list moves it there. Two columns are the
  least a board needs to show work going from open to done.
- **At most 8**, because each column is a stage work passes through, and a
  process with more than eight stages is better split into projects. Eight
  columns still fit side by side on a wide screen; on a phone the board shows
  one column at a time and is swiped across, which gets tiring past eight.

Removing a column that still holds tasks asks which column to move them to,
suggesting the one to its left, so no task is lost with it.

A task has:

- a title, and a description in Markdown
- an optional due date, with an optional time
- its project and its board column
- tags
- a Pomodoro estimate: the number of sessions it is expected to take
- links to notes
- subtasks, as a simple checklist

**Repeating tasks** come in two kinds:

- **On a schedule**: every Tuesday, or the first day of each month, whether
  the last one was done or not. Paying the rent.
- **After completion**: due again a number of days after the last one was
  done, so a late finish moves the next one. Watering the plants.

Completing a repeating task marks that occurrence done and creates the next
one with its new due date, so the board never fills up with copies.

### Calendar

- **Month, week, day and agenda views.**
- **Mosaic's own events**, with a title, time, place, notes, reminders and
  repeats.
- **Tasks with a due date** appear on the calendar, and dragging one to
  another day changes its due date.
- **Read-only calendar subscriptions**: the user pastes the private address of
  a calendar kept elsewhere (Google, Outlook and iCloud all offer one) and its
  events show in Mosaic, without being editable there.

Two-way sync with Google, Outlook and other providers comes after the first
release.

### Pomodoro sessions

- 25 minutes of focus, 5-minute short breaks and a 15-minute long break after
  every 4 sessions, all adjustable.
- A session can be tied to a task, and counts against its estimate, or run on
  its own.
- A history shows focus time per day, per project and per task.
- **A running session follows the user across devices.** Every signed-in
  device shows the countdown and can pause or stop it, and the end of the
  session rings on all of them.

### Diagrams and drawings

- **Mermaid diagrams** are code blocks in notes, drawn as they are typed.
- **Drawings** are `.excalidraw` files in the vault that open in a full-screen
  canvas. Embedded in a note, a drawing shows as a preview that opens the
  canvas when clicked.
- Both export to PNG and SVG.

### Accounts

- **Identity comes from Heimdall**: sign-up, sign-in (with a password or
  Google) and authorization. Mosaic is a Heimdall scope.
- **The first release is free and invite-only**, using the invitation mode of
  Heimdall's registration. Sign-up opens to the public later.
- **The notes are unlocked by a separate vault passphrase**, asked once on
  each new device; see
  [Privacy first](#privacy-first-end-to-end-encryption).
- With no payments, the hosted server only needs storage quotas and abuse
  limits per account.

## Inspiration

This app wants to combine features from these apps:

- [Obsidian](https://obsidian.md/)
- [Super Productivity](https://super-productivity.com/)
- [Excalidraw](https://excalidraw.com/)

## Platforms

- Android
- Linux
- Web
- Windows

There are no Apple apps for now: iPhone and Mac users use the web version.
Because of that, **the web version is a full app**, not a companion:

- **Responsive**, as usable on a phone screen as on a desktop.
- **Every feature**: notes, tasks, boards, calendar, Pomodoro and drawings.
- **Installable** from the browser (Add to Home Screen on an iPhone) as a
  progressive web app, which opens like an app, keeps the notes it has
  downloaded and works offline, syncing when it is back online.

Tauri 2 can build iOS and macOS apps from the same code, so the code should
stay free of anything that would stop them being added later; the only
platform-specific piece is the Android storage plugin. What they need is a Mac
to build and sign on and an Apple developer account, and the CI runs on Linux.

## Technology stack

Two of the features decide most of the stack before anything else is weighed.
Excalidraw is published as a React component, and Mermaid diagrams are drawn
by a JavaScript library. Any stack that does not run JavaScript in a web view
has to embed one to get them, so the cheapest path is to make the whole app a
web app and wrap it for each platform. The suggestion below follows that path.

Mosaic has no plugin system: every feature ships in the app. That keeps the
stack simpler than Obsidian’s, since no feature has to be designed as an
extension point that outside code can hook into.

### The suggestion at a glance

| Concern | Choice | Why |
| --- | --- | --- |
| Language | TypeScript | One language for every platform, and the language Excalidraw, Pele and the editor libraries are written in. |
| UI | React with Vite | Excalidraw is a React component, so React avoids a wrapper; see [What Is React?](https://lab.artur-rios.tech/front-end/react/). |
| App shell | Tauri 2 | One project builds Windows, Linux and Android apps around the system web view; the web build is the same front end without the shell. |
| Web app | Progressive web app, with `vite-plugin-pwa` | The web version installs from the browser and works offline, which is how iPhone and Mac users run Mosaic. |
| Markdown editor | CodeMirror 6 | The editor Obsidian is built on: live preview, Vim mode and large files are all solved problems. |
| Markdown rendering | unified (remark and rehype) | A plugin pipeline, so wiki links, tags and Mermaid code blocks are each one plugin. Renders the read mode. |
| Mermaid diagrams | [Pele](https://github.com/obsidianmd/pele) (`pele`) | Renders Mermaid syntax to SVG itself: small, synchronous, no runtime dependencies, themed with CSS variables. |
| Drawings | `@excalidraw/excalidraw` | The tool the feature names, used directly. |
| Calendar | FullCalendar (`@fullcalendar/react`) | Month, week, day and list views with drag to reschedule. |
| Calendar subscriptions | ical.js | Reads the iCalendar feeds Google, Outlook and iCloud publish, repeating events included. |
| Kanban | dnd-kit | Accessible drag and drop for columns and cards, with keyboard support. |
| State | Zustand | Small stores per feature, without a framework around them. |
| Storage | Markdown files plus SQLite | Notes stay plain files; tasks, projects, events and sessions go in a database. |
| Identity | Heimdall | Sign-up, sign-in (password or Google), invitations and authorization, shared with the other applications. |
| Sync server | ASP.NET Core (.NET 10) with PostgreSQL | Built like Heimdall: layered DDD and CQRS, the `ArturRios.*` libraries, EF Core. Stores each user’s encrypted vault and records and relays changes between devices. |
| Live updates | SignalR (`@microsoft/signalr` in the app) | Pushes changes to the other devices within a second or two: a running Pomodoro, notes, tasks. |
| Encryption | libsodium, through libsodium.js | End-to-end encryption with the same code on every platform: Argon2id for keys from the vault passphrase, XChaCha20-Poly1305 for data. |
| Testing | Vitest and Playwright | Unit tests for the logic, end-to-end tests against the web build. |

### Why Tauri

The four platforms rule out most single-platform shells. Electron has no
Android target, so it would need a second shell such as Capacitor for mobile,
which is the route Obsidian takes. .NET MAUI has no Linux target. Avalonia and
Flutter cover all four platforms, but both draw their own UI, so Excalidraw and
the diagrams would live inside an embedded web view, and the app would be two
apps talking across a bridge.

Tauri 2 builds desktop and mobile apps from one project, and because it uses
the web view the operating system already has, the installers are small. The
web build needs no shell at all: it is the same Vite build served as static
files.

| Option | Android | Linux | Web | Windows | Excalidraw and Mermaid |
| --- | --- | --- | --- | --- | --- |
| **Tauri 2 + React** | Yes | Yes | Yes | Yes | Native, it is a web app |
| Electron + Capacitor + React | Through Capacitor | Yes | Yes | Yes | Native, but two shells to maintain |
| Flutter | Yes | Yes | Yes | Yes | Through a web view; see [What Is Flutter?](https://lab.artur-rios.tech/front-end/flutter/) |
| Avalonia | Yes | Yes | Through WebAssembly | Yes | Through a web view |
| .NET MAUI | Yes | No | No | Yes | Through a web view |

Tauri has two costs worth knowing up front:

- **The native side is Rust.** Most of the app never touches it, because the
  official plugins cover files, SQLite, notifications, HTTP and the dialog
  boxes from TypeScript. Rust is only needed for a custom command the plugins
  do not offer.
- **The web view differs by platform.** Windows uses WebView2 and Android uses
  its system WebView, both based on Chromium, but Linux uses WebKitGTK. Linux is
  the platform to test layout and drawing performance on first.

### Mermaid diagrams with Pele

[Pele](https://pele.run) replaces mermaid.js rather than wrapping it: it parses
Mermaid syntax, targeting Mermaid 12.1.0 and every diagram type built into it,
and renders SVG synchronously, with no runtime dependencies. Being synchronous
suits live preview, which redraws a diagram on every keystroke, and its CSS
variables (`--pele-bg`, `--pele-fg`, `--pele-accent` and the others) let the
diagrams follow Mosaic’s light and dark themes. It is MIT licensed, and it
escapes diagram text and limits source and output size, which matters for notes
that other apps can change.

Two things to keep in mind:

- **It is young.** The repository was created in October 2026; its version is
  1.13.0 as of December 2026. Pin the version and keep the diagram rendering
  behind one small module, so it can be swapped for mermaid.js if it stalls.
- **Its diagrams have Pele’s own layout and look**, not Mermaid’s. The syntax
  is the same, so a vault’s diagrams still open in Obsidian or on GitHub, only
  drawn differently.

### Storage: files first

A second brain is only worth trusting if the notes outlive the app. Following
Obsidian, the notes should be plain Markdown files in a folder the user picks,
a vault, readable by any editor and easy to back up or put under Git.

Everything that is not prose goes into SQLite:

- **Structured data** such as tasks, projects, calendar events and
  subscriptions, and Pomodoro sessions, which need queries more than they need
  to be readable as files.
- **An index of the vault**, with links, backlinks, tags and an FTS5 full-text
  search table. The index is rebuilt from the files, so it can always be
  deleted safely.

Drawings are saved as `.excalidraw` files next to the notes, since the format is
JSON and Excalidraw can open and save it as is. Mermaid diagrams need no storage
of their own: they are code blocks inside the notes.

The storage code should sit behind an interface, with one implementation per
platform, so the features never know where they run; this is the
[dependency inversion principle](https://lab.artur-rios.tech/concepts/dependency-inversion-principle/)
applied to the shell:

| Platform | Files | Database |
| --- | --- | --- |
| Windows, Linux | Tauri file system plugin, on a folder the user picks | Tauri SQL plugin |
| Android | A folder the user picks in shared storage, through a small Kotlin plugin | Tauri SQL plugin, in app storage |
| Web | None of its own: notes come from the sync server, cached in the Origin Private File System | SQLite compiled to WebAssembly, as a cache of the server’s records |

On the server, the encrypted contents of notes, drawings and attachments sit
behind a storage interface too, starting with a disk volume, while PostgreSQL
holds the revisions and the metadata.

### The Android vault in shared storage

On Android the vault lives in shared storage, so other apps, such as a file
manager, a backup tool or another Markdown editor, can read and change the
notes. Android offers two ways to reach a folder there:

- **The Storage Access Framework.** The user picks the folder in the system
  picker, and Mosaic keeps a lasting permission to it. Files are reached through
  `content://` addresses rather than paths, so the Android build needs a small
  Kotlin plugin for Tauri that lists, reads and writes them; Tauri’s own file
  system plugin is built around paths.
- **The “All files access” permission.** Mosaic could then use plain paths, but
  Google Play grants this permission only to apps whose main purpose needs it,
  and the user has to switch it on in the system settings.

The Storage Access Framework is the safer default. Because other apps can now
change the notes, Mosaic must notice changes it did not make: it rescans the
vault when it comes to the foreground and rebuilds the index for any file
whose modification time or hash changed. The database stays in app storage,
since it holds Mosaic’s own records and an index that can be rebuilt.

### Tasks in the database, checklists in notes

Tasks, projects and their board columns are database records. Checklist lines
are only text in a note: the index does not collect them, and nothing outside
the note shows them.

Turning a checklist line into a task creates the task in the database, with the
line’s text as its title, and rewrites the line as a link to the task. From
then on the task is the source of truth, and the note only points to it.

### Calendar subscriptions

Each device fetches the subscribed calendars itself, through the Tauri HTTP
plugin, and keeps their events as a local cache, so the sync server never stores
them; only the subscription, its address included, syncs, encrypted like any
other record.

The web version cannot fetch them directly, because browsers block requests to
other sites that do not allow them, and calendar feeds rarely do. The server
offers a small pass-through that fetches a feed for the browser and stores
nothing. It is the one place where the server sees something readable from a
user’s data, a calendar in transit, and the web version should say so when a
subscription is added.

### Pomodoro on mobile and across devices

A timer counting down in JavaScript stops when Android suspends the app. The
Pomodoro feature should store when the session ends rather than how long is
left, compute the remaining time from the clock whenever the screen is shown,
and hand the end of the session to a system notification, so the alarm fires
even if the app is in the background.

Storing the end time is also what lets a session follow the user. A running
session is a record like any other: starting, pausing or stopping it is pushed
to the other devices through the live updates, and each device computes the
same countdown from the same end time and schedules its own notification for
it. A device that was offline picks up the session, or its end, when it
reconnects.

### Sync in the first release

Sync ships in the first release, because the web version has no vault of its
own and is the only way iPhone and Mac users reach their notes. There are two
ways to build it:

- **Sync the files**, with a server that stores each vault and devices that
  merge changes per file.
- **Sync the edits**, with a CRDT library such as Yjs or Automerge, which merges
  concurrent edits to the same note without conflicts, at the cost of storing
  each document’s history.

The vault decides between them. Its notes are plain files that other apps can
change, on Android and on the desktop alike, and those changes never pass
through a CRDT, so its history and the files would drift apart. Syncing the
files fits a vault that anything can edit:

- **Notes** are merged with a three-way text merge, against the version both
  sides last agreed on. When both changed the same lines, Mosaic keeps both,
  writing the other device’s version next to the note as a conflict copy for
  the user to resolve.
- **Records**, such as tasks, projects, events, subscriptions and Pomodoro
  sessions, sync one record at a time; when two devices change the same
  record, the later change to each field wins.
- **Drawings and attachments** are synced as whole files, with a conflict copy
  when both sides changed them.

Because everything is encrypted end to end, the server cannot read what it
stores, so every merge above happens on the devices. The server only keeps
encrypted items, each with a revision number. A device uploads a change
together with the revision it was based on; if another device got there first,
the server refuses the upload, and the device downloads the newer version,
decrypts it, merges it with its own and tries again. Each device keeps the last
version it synced of every note, which is the common base the three-way merge
needs.

**Changes arrive live.** Each signed-in device holds a SignalR connection to
the server, which announces every new revision within a second or two, so the
other devices fetch it at once instead of on a timer. The announcement carries
only IDs and revision numbers. A device that was offline asks for everything
newer than the last revision it saw when it reconnects.

### Privacy first: end-to-end encryption

A second brain holds a person’s most private writing, so Mosaic encrypts every
note, record and drawing on the device before it leaves, and only the user’s
devices hold the keys. Neither the hosted service nor whoever runs a
self-hosted server can read a note.

Signing in and unlocking are separate. Heimdall signs the user in, with a
password or Google, and decides what they may call on the server. The notes
are unlocked by a **vault passphrase** that Heimdall never sees:

- **One random vault key** encrypts all the data, with XChaCha20-Poly1305.
- **The vault passphrase never leaves the device.** Argon2id derives a key
  from it that unlocks the vault key, which the server stores only in its
  encrypted form. Changing the passphrase re-encrypts the vault key, not the
  whole vault.
- **A Heimdall password reset never touches the notes**, and a user who signs
  in with Google still has a vault passphrase, so the encryption does not
  depend on how the user signs in.
- **Names are encrypted too.** The server sees random IDs instead of note
  titles and folder paths. What it can still see is how many items there are,
  how large they are and when they change.
- **A recovery key** is shown once when the vault is created. If the user
  forgets the passphrase and loses the recovery key, nobody can recover the
  notes; that is the price of a server that cannot read them, and the app has
  to say so plainly, at sign-up and whenever the recovery key is shown.
- **A new device** joins by signing in through Heimdall and then entering the
  vault passphrase, or by scanning a QR code shown on a device that is already
  unlocked.

libsodium provides every one of these primitives, and libsodium.js runs the
same compiled code in the Tauri apps and in the browser, so there is one
implementation of the encryption to review.

Encryption changes what the web version can do. It decrypts in the browser, so
it searches only the notes it has downloaded and builds its own search index
locally. It also has a weakness the installed apps do not: the browser loads
its code from the server on every visit, so a compromised server could serve
code that leaks the keys. Users who need the strongest guarantee should use
the installed apps, or the web version from a server they host themselves.

### Hosted or self-hosted

The sync server is published as one Docker image, with a Docker Compose file
that runs it next to Heimdall and PostgreSQL. Users can run it themselves, or
use the hosted service, which runs the same image; in the app, choosing between
them is only a matter of the server address. End-to-end encryption is what
makes the hosted option safe to offer: the service stores the vault but cannot
read it.

The hosted service is free in the first release and open by invitation only,
through Heimdall's invitation mode; it opens to the public later. With no
payments, it needs only storage quotas and abuse limits per account.

## Not in the first release

- Apple apps (iOS and macOS): iPhone and Mac users use the web version.
- Two-way calendar sync: subscriptions are read-only.
- Plugins: every feature is built in, now and later.
- Payments: the hosted service is free.
- Public sign-up: the first release is invite-only.
- Sharing notes or working on them together with other people.

## Decisions

The questions this brainstorm raised, and how they were settled. The ones
marked *revised* replace what the original post decided.

- **Mosaic is for anyone** who wants one place to organize their life on
  Markdown files, as a second brain and a way to run the day.
- **The home screen is a Today dashboard**: today's tasks and events, notes,
  links to the tools and a one-click Pomodoro.
- **The Android vault lives in shared storage**, so other apps can read and
  change the notes.
- **Checklist lines live only in their notes** (*revised*: the original had
  note tasks and database tasks appear together everywhere). The to-do list and
  the kanban board are two views of the same database tasks, and a checklist
  line can be turned into one.
- **Tasks are organized in projects**, each with its own list and board, and
  tasks with no project go to the Inbox, the default project.
- **Boards have 2 to 8 columns**, starting with *To do*, *Doing* and *Done*.
  Columns can be renamed, reordered, added and removed, and the last column
  is the one that marks a task done.
- **Today's tasks** are the ones due today or overdue, plus any task added to
  today by hand.
- **Repeating tasks** repeat on a schedule or a number of days after
  completion.
- **The calendar subscribes to outside calendars read-only** in the first
  release; two-way sync comes later.
- **Notes can be written in live preview or in edit and read modes**, with a
  toolbar that can be turned on and off, all chosen per device.
- **Mermaid diagrams are rendered with Pele.**
- **The platforms are Android, Linux, Web and Windows.** There are no Apple
  apps for now.
- **The web version is a full, responsive, installable app** (*revised*: the
  original made it a companion), since it is how iPhone and Mac users run
  Mosaic. Sync ships in the first release.
- **A running Pomodoro session syncs across devices**, so sync pushes changes
  live through SignalR.
- **Mosaic supports no plugins.** Every feature is built into the app.
- **Heimdall is the identity provider** (*revised*: the original derived the
  sign-in key from the same password as the vault). The first release is free
  and invite-only; sign-up opens to the public later.
- **A separate vault passphrase unlocks the notes**, and never leaves the
  device.
- **The sync server is both hosted and self-hostable**, from the same Docker
  image, run next to Heimdall and PostgreSQL.
- **Everything is encrypted end to end, privacy first.** The server stores only
  data it cannot read, and merging happens on the devices; the web version's
  calendar pass-through is the one stated exception.
