# Brainstorm - Mosaic

An idea for one app that brings Markdown notes, a calendar, tasks, a kanban
board, Pomodoro sessions and diagrams together, with a suggested technology
stack to build it for Android, Linux, the web and Windows from one codebase.

> Source: [Mosaic: A Second Brain App](https://lab.artur-rios.tech/brainstorms/mosaic/),
> Artur Rios Lab, October 21, 2026. Refined on December 3, 2026: the features
> are specified, and the stack, sync and encryption sections are updated to
> match. Extended the same day with issue projects, project views, the
> command-line interface and agent access, sync through a cloud drive, key
> replacement, and paid hosting. Every decision is listed in
> [Decisions](#decisions).

An app that wants to be your second brain.

## Who it is for

Mosaic is for anyone who wants one place to organize their life on Markdown
files. It is two things at once:

- **A second brain**: notes, the links between them, diagrams and drawings.
- **A way to run the day**: tasks, a calendar, a kanban board and Pomodoro
  sessions.
- **A way to run software work**: issue projects with milestones and
  comments, organized the way GitHub organizes issues.

It is reached from a PC, a phone or a terminal, and the notes stay plain
Markdown files that outlive the app. An agent such as Claude can work in
Mosaic too, through the command-line interface, limited to the projects it
is given.

## Features

- Today dashboard
- Create and organize notes in Markdown
- Calendar
- To do list
- Kanban board
- Issue projects with milestones
- Project views: list, table, board and roadmap
- Pomodoro sessions
- Mermaid diagrams
- Draw diagrams
- A command-line interface, for people and for agents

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

Tasks are organized in **projects**. Each project shows its tasks in views:
a list, a table, a board and a roadmap (see [Project views](#project-views)).
A task that belongs to no project, such as *Take the garbage out*, goes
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
- an optional start date, which places it on the roadmap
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

### Issue projects

A project is created as one of two kinds, chosen when it is created and kept
for its life:

- **A normal project**, of tasks, as described above.
- **An issue project**, of issues and milestones, for software-style work, in
  the shape GitHub gives them.

**An issue** has everything a task has, and also:

- **a number** in its project, `#1`, `#2` and so on, never reused. Two
  devices working offline could both pick the next number, so an issue gets
  its number when it first syncs, through the same "save only if unchanged"
  step every upload uses; until then it shows as a draft. Milestone names
  such as `M-02` are only titles;
- **a state**, open or closed, and when closed **a reason**: *completed* or
  *not planned*;
- **an optional milestone**;
- **comments**: a thread of dated entries under the description, each one
  written by a device and labeled with its name, which can be edited and
  deleted.

Issues have labels where tasks have tags; they work the same way. Issues do
not repeat.

An issue project's board starts with *To do*, *Doing* and **Closed**, so a
closed issue never looks like a completed task. Closing an issue, with either
reason, moves it to the last column; moving it out reopens it. The rules for 2
to 8 columns are the same as for a normal project.

**A milestone** has a title, a description, an optional due date and an open
or closed state, and shows its progress as closed issues over all its issues.
A milestone can be closed with open issues, as on GitHub. Deleting a milestone
keeps its issues and clears their milestone.

Issues with a due date, or in a milestone with one, appear on Today and the
calendar like tasks, and a Pomodoro session can be started for an issue. A
checklist line turned into a work item in an issue project becomes an issue.

Two-way sync with the issues and milestones of GitHub and Forgejo comes after
the first release. Issues and milestones keep fields for their external
links from the start, so the sync can be added without reshaping them.

### Project views

Every project, normal or issue, shows its work items through **views**. A view
has a name and a type, and a project keeps one or several of them as tabs:

```
 Mosaic app                 [ Board | Open bugs | Roadmap | + ]
```

- **List**: compact rows, grouped by board column, or by milestone in an issue
  project, checked off in place.
- **Table**: one row per item, one column per field, with columns chosen,
  sorted, filtered and edited in place.

  ```
  #   Title            Status  Milestone  Due     Labels
  12  Sync conflicts   Doing   M-02       Jan 14  sync
  13  Device list      To do   M-02       Jan 20  devices
  ```

- **Board**: the kanban board of 2 to 8 columns.
- **Roadmap**: a timeline across weeks, months or quarters. An item with a
  start and a due date is a bar, one with only a due date is a point, and a
  milestone with a due date is a marker with its issues grouped under it.
  Items with no dates wait in a side tray and are dragged onto the timeline.

  ```
            Jan          Feb          Mar
  M-02 ════════════════◆
   #12   ▬▬▬▬▬▬
   #13        ▬▬▬▬▬▬▬▬
  ```

Each view keeps its own filters, sorting, grouping and, in a table, its
columns, so a filtered and sorted view saved under a name, such as *Open
bugs by due date*, is just another view. A view's type can be changed at any
time. A new project starts with one view, a board named *Board*; a project
keeps at least one view and at most 20. The project opens on the last view
used, and views sync across devices like every other record.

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
- **A running session follows the user across devices.** Every synced
  device shows the countdown and can pause or stop it, and the end of the
  session rings on all of them. With a Mosaic server this is live; through a
  cloud drive it reaches the other devices within seconds.

### Diagrams and drawings

- **Mermaid diagrams** are code blocks in notes, drawn as they are typed.
- **Drawings** are `.excalidraw` files in the vault that open in a full-screen
  canvas. Embedded in a note, a drawing shows as a preview that opens the
  canvas when clicked.
- Both export to PNG and SVG.

### The command-line interface

`mosaic` is the whole app in a terminal, for people who prefer it to the
graphical app and for agents. It reaches everything: Today, projects of both
kinds, tasks, issues, milestones, comments and views, notes, the calendar,
Pomodoro, the Trash, devices, the account and the sync settings.

```
$ mosaic today
$ mosaic issue create "Sync conflicts" --project app --milestone M-02
$ mosaic issue comment app#12 "Implemented the endpoint; tests pass"
$ mosaic note edit "Daily/2027-01-14"
```

- **Commands only** in the first release: each command does one thing and
  returns, like `git` or `gh`, and every command can answer in JSON with
  `--json` for scripts and agents. A full-screen terminal interface comes
  after the first release.
- **Notes open in the user's `$EDITOR`**, and are saved and synced when the
  editor closes; search, links, backlinks and tags are commands. Drawings can
  be listed and exported but not edited in a terminal.
- **The CLI is a device of its own**, with its own data folder, even on a
  machine that also runs the desktop app, so two programs never write one
  database. To share data with the app on the same computer, both sync
  through a folder on that computer (see
  [Ways to keep the data](#ways-to-keep-the-data)). It unlocks once and keeps
  its keys in the system keychain. Where there is none, as on a headless
  server or in a container, the user can opt in to a key file readable only
  by its own user, with a warning that it is weaker than a keychain.
- **Creating an issue waits for its number**: `mosaic issue create` syncs and
  returns the number, so an agent can refer to it at once; offline it fails
  unless `--draft` is given.
- **It pairs with a short code** shown on an unlocked device and typed into
  the terminal, since a terminal cannot scan a QR code.
- **It runs on Linux and Windows**, the desktop platforms of the first
  release, shipped as a single executable with each release, so it needs no
  Node.js installed.

### Agents

An agent such as Claude works in Mosaic through the CLI. Because everything an
agent reads goes to its model provider as context, an agent must never hold
the key to the whole vault. So, when a CLI is paired, it is paired as one of
two kinds of device:

- **A full device**, which receives everything, like the app.
- **An agent device**, which receives only **the projects the user picks**.
  It can read and change their tasks, issues, milestones, comments and views,
  and nothing else: no notes, no other project, no calendar, no Pomodoro
  history. A Mosaic server also refuses to send it anything outside its
  projects.

Mosaic assumes an agent may misbehave, for example after following
instructions hidden in an issue it reads:

- **Every change is signed** by the device that made it, with the device's own
  key, and the other devices check the signature, so the name a change
  carries is a guarantee: no device can write in another's name.
- **An agent device can** create and edit tasks, issues and milestones, write
  comments, close and reopen, and change views. **It cannot** delete
  anything, edit or delete a comment it did not write, or create a project,
  which needs a key that full devices can open.
- **Each item keeps a history** of who changed what and when, signed like the
  changes themselves, so the user can review what an agent did and undo it.

Through a drive or a folder on the computer, an agent device can reach every
file of Mosaic's folder, even though it can decrypt only its projects: it
could delete or damage files, or try to guess the vault passphrase against
the stored vault key. Pairing an agent device there shows that warning; the
drives' own version history can bring back damaged files, and a Mosaic
server rules all of it out. Signing an agent device out cuts it off, and
replaces the keys of its projects; see
[Privacy first](#privacy-first-end-to-end-encryption).

### Ways to keep the data

Mosaic works without any server. The first time it opens, it asks how to keep
the data, and the answer can be changed later:

| Way | Account | Cost | Sync |
| --- | --- | --- | --- |
| **On this device only** | None | Free | None |
| **A folder on this computer** | None | Free | Between the desktop app and the CLI on the same computer, at once |
| **Through a cloud drive**: Dropbox or OneDrive | None with Mosaic | Free | Through the user's own drive, end-to-end encrypted, within seconds |
| **A self-hosted Mosaic server** | On the server's own Heimdall | Free | Live |
| **Mosaic's hosted server** | An invitation, then Heimdall | Paid | Live |

A folder on this computer is how the desktop app and the CLI, and so an
agent, share one computer's data without any drive or server: both sync
through an encrypted folder the user picks, as they would through a drive. It
exists on Linux and Windows, where both run.

Every feature works in every way; only how the data moves between devices
changes. Moving from one way to another, such as from this device to a drive,
or from the hosted server to a drive when a subscription ends, carries the
whole vault across.

### Accounts and plans

- **An account is needed only for a Mosaic server.** On the hosted server and
  on a self-hosted one, identity comes from Heimdall: sign-up, sign-in (with a
  password or Google) and authorization, with Mosaic as a Heimdall scope. On
  this device only, and through a drive, there is no account at all.
- **The hosted server is invite-only in the first release**, through the
  invitation mode of Heimdall's registration, and **it is paid**: the app is
  free, and storing and syncing through the owner's server is what costs. A
  person who is invited registers, then subscribes before the first sync;
  until then the app works on the device alone. Sign-up opens to the public
  later.
- **The notes are unlocked by a separate vault passphrase**; see
  [Privacy first](#privacy-first-end-to-end-encryption).

The plans, each monthly or yearly, the yearly price being ten months:

| Plan | Storage | Largest item | Monthly | Yearly |
| --- | --- | --- | --- | --- |
| **Sync** | 1 GB | 50 MB | $4 | $40 |
| **Sync Plus** | 10 GB | 200 MB | $8 | $80 |
| **Sync Pro** | 100 GB | 200 MB | $15 | $150 |

- **No free trial**: every feature already works for free on the device and
  through a drive.
- **Upgrades** apply at once, charging the difference for the rest of the
  period; for a subscription paid with Pix, an upgrade applies at the next
  renewal. **Downgrades** apply at the next renewal, and are accepted only
  when the stored data fits the smaller plan. If it has grown past it by the
  renewal, the smaller plan applies anyway, uploads stop until the data fits,
  and the app says how much to delete: Mosaic never charges more than the user
  chose. The user is warned a few days before.
- **Over the plan's storage**, uploads are refused and the app offers an
  upgrade.
- **When a subscription ends**, syncing stops, every device keeps its data
  and keeps working, and the server keeps the encrypted vault for 30 days, so
  the user can subscribe again or move it to a drive; then the server deletes
  it.
- **The owner can grant an account a plan for free**, for themselves and
  anyone they choose.
- **Payments go through Paddle**, a merchant of record: it is the seller to
  the customer, handles sales tax and VAT in every country, takes cards, PayPal,
  Apple Pay, Google Pay and Pix, and charges only per sale. Checkout and the
  customer portal are Paddle's own pages, so Mosaic never sees card details;
  the server learns about payments from Paddle's signed notifications.
  (*2026-12-17*: payments moved from Paddle to Moneta, the owner's own
  billing engine on Stripe; see #162.)
- **A self-hosted server has no payments**: it is configured without them.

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
- A command-line interface on Linux and Windows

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
| Command-line interface | Node.js, shipped as a single executable | The same TypeScript core as the app, so the CLI encrypts, merges and syncs with the same code. |
| Code layout | An npm workspace in `mosaic-ui` | `packages/core` holds encryption, sync, merges, domain rules and the storage interfaces; `apps/app` is the React and Tauri app and the web version; `apps/cli` is the `mosaic` command. One pull request changes the core and both clients together. |
| Drive sync | The `dropbox` SDK, and Microsoft Graph with MSAL | The app talks to the user's drive directly, inside an app folder that is all it can see. |
| Payments | Paddle Billing | Hosted checkout and customer portal, signed notifications to the server, and only a fee per sale. |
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

On the web, keeping the data on the device only means keeping it in the
browser's storage, and the app warns that clearing the site's data deletes
it.

The storage code should sit behind an interface, with one implementation per
platform, so the features never know where they run; this is the
[dependency inversion principle](https://lab.artur-rios.tech/concepts/dependency-inversion-principle/)
applied to the shell:

| Platform | Files | Database |
| --- | --- | --- |
| Windows, Linux | Tauri file system plugin, on a folder the user picks | Tauri SQL plugin |
| Android | A folder the user picks in shared storage, through a small Kotlin plugin | Tauri SQL plugin, in app storage |
| Web | None of its own: notes come from the server or the drive, kept in the Origin Private File System | SQLite compiled to WebAssembly |
| Command line | A data folder of the CLI's own | SQLite through Node.js |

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
other sites that do not allow them, and calendar feeds rarely do. A Mosaic
server offers a small pass-through that fetches a feed for the browser and
stores nothing. It is the one place where the server sees something readable
from a user’s data, a calendar in transit, and the web version should say so
when a subscription is added. Without a Mosaic server, on the device only or
through a drive, the web version cannot show subscribed calendars, and says
so; the installed apps and the CLI still can.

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

Sync ships in the first release, because the web version is the only way
iPhone and Mac users reach their notes. There are two ways to build it:

- **Sync the files**, with a store that keeps each vault and devices that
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
- **Records**, such as tasks, issues, comments, projects, views, events,
  subscriptions and Pomodoro sessions, sync one record at a time; when two
  devices change the same record, the later change to each field wins.
- **Drawings and attachments** are synced as whole files, with a conflict copy
  when both sides changed them.

Because everything is encrypted end to end, no store can read what it holds,
so every merge above happens on the devices. The store only keeps encrypted
items, each with a revision. A device uploads a change together with the
revision it was based on; if another device got there first, the upload is
refused, and the device downloads the newer version, decrypts it, merges it
with its own and tries again. Each device keeps the last version it synced of
every note, which is the common base the three-way merge needs.

**One sync engine, four remotes.** The store is one of:

- **A Mosaic server**, hosted or self-hosted, which keeps the revisions and
  refuses a stale upload with a conflict.
- **Dropbox**, whose uploads can be made conditional on a file's current
  revision, refused with a conflict otherwise.
- **OneDrive**, whose uploads can be made conditional on a file's current
  version tag in the same way.
- **A folder on this computer**, shared by the desktop app and the CLI, where
  a short lock around each write gives the same guarantee.

Since all four offer the same "save only if unchanged", the engine, the
merges, the per-project keys and key replacement are written once, and a
remote is a small adapter. On a drive, Mosaic reads and writes only its own app
folder, which holds the encrypted items under random names, so the user's
other files stay out of reach. OneDrive's conditional upload is checked in a
short spike before its use case is built.

**Changes arrive quickly.** With a Mosaic server each device holds a SignalR
connection, which announces every new revision within a second or two; the
announcement carries only IDs and revision numbers. Dropbox announces changes
to a waiting request, in a second or two as well. OneDrive has no way to
announce changes without a server of Mosaic's, so the app checks it every few
seconds. In a folder on the computer, each program watches the folder and
sees the other's changes at once. A device that was offline catches up when
it reconnects.

The drives that wait for a later release, and why:

- **Google Drive**: its current API cannot make an upload conditional on the
  file's revision, and the web version would have to sign in again every hour.
- **WebDAV and Nextcloud**: they work for the installed apps and the CLI, but a
  browser is blocked from them unless the server installs an extra app.

MEGA, Box, pCloud and iCloud Drive are not planned: MEGA has no delegated
sign-in, so Mosaic would hold the user's MEGA password, and its terms require
MEGA to approve each app; Box needs a backend holding a secret; pCloud's
official library is stale and it has no conditional upload; and iCloud Drive
has no API outside Apple's own systems.

### Privacy first: end-to-end encryption

A second brain holds a person’s most private writing, so Mosaic encrypts every
note, record and drawing on the device before it leaves, and only the user’s
devices hold the keys. Neither the hosted service, nor whoever runs a
self-hosted server, nor the company behind a cloud drive can read a note.

Encryption starts when sync does. On the device only, the notes are plain
files and the records sit in the device's database, as with any local app;
turning on sync, to a drive or a server, creates the vault's keys and asks for
the vault passphrase.

Signing in and unlocking are separate. With a Mosaic server, Heimdall signs
the user in, with a password or Google, and decides what they may call on the
server; with a drive, the drive's own authorization does that. The data is
unlocked by a **vault passphrase** that neither ever sees:

- **Content keys encrypt the data**, with XChaCha20-Poly1305: one key for each
  project, which encrypts that project's records (its tasks or issues,
  milestones, comments, columns and views), and one personal key for
  everything else: notes, drawings, attachments, events, subscriptions,
  Pomodoro and settings.
- **A vault key wraps the content keys.** A full device holds the vault key
  and so every content key.
- **Each device has a key pair of its own**, and keys are handed to a device
  by wrapping them to its public key. That is how an agent device receives
  only the keys of its projects, and nothing else.
- **The vault passphrase never leaves the device.** Argon2id derives a key
  from it that unlocks the vault key, which is stored, on the server or in
  the drive, only in its encrypted form. Changing the passphrase re-encrypts
  the vault key, not the whole vault.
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
- **A new device** joins by signing in, or connecting to the drive, and then
  entering the vault passphrase; or by scanning a QR code, or typing a short
  code, shown on a device that is already unlocked. The code is how the CLI
  pairs, and pairing by code or QR is where a device is made a full device or
  an agent device with its projects.

**Removing a device replaces its keys.** Signing a device out stops a Mosaic
server from serving it, but a cloud drive cannot be told to stop one device,
and a removed device still holds the keys it was given. So removing a device
replaces every key it held:

- **An agent device**: each of its projects gets a new key, the project's
  records are encrypted again with it, and the new key is handed to the
  remaining devices. No passphrase is needed.
- **A full device**: the vault key and every content key are replaced and the
  whole vault is encrypted again. The device doing it asks for the vault
  passphrase, to wrap the new vault key, and shows a new recovery key, since
  the old one opened the old keys.

The replacement runs on an unlocked device, can be interrupted and resumed,
and the other devices pick up the new keys as they sync. The same action is
offered for a device that is lost, and for any device the user no longer
trusts.

Removing a device protects against a lost or stolen device whose holder does
not know the vault passphrase. The new vault key is wrapped with a fresh salt,
and the list of devices kept in the drive or the folder is signed, so a
removed device cannot add itself back to receive the new keys. For a person
the user no longer trusts, removal also offers to change the vault
passphrase, and with a Mosaic server it reminds the user to change the account
password too, since a sign-in already given out cannot be withdrawn before it
expires.

libsodium provides every one of these primitives, and libsodium.js runs the
same compiled code in the Tauri apps and in the browser, so there is one
implementation of the encryption to review.

Encryption changes what the web version can do. It decrypts in the browser, so
it searches only the notes it has downloaded and builds its own search index
locally. It also has a weakness the installed apps do not: the browser loads
its code from the server on every visit, so a compromised server could serve
code that leaks the keys. Users who need the strongest guarantee should use
the installed apps, or the web version from a server they host themselves.

What a store can still see differs a little by remote. A Mosaic server sees
item IDs, sizes, revision numbers and times, and which items share a project
key, so that it can serve an agent device only its projects. A drive sees the
same through the files in Mosaic's app folder.

### Hosted or self-hosted

The sync server is published as one Docker image, with a Docker Compose file
that runs it next to Heimdall and PostgreSQL. Users can run it themselves, or
use the hosted service, which runs the same image; in the app, choosing between
them is only a matter of the server address. End-to-end encryption is what
makes the hosted option safe to offer: the service stores the vault but cannot
read it.

The hosted service is paid, through the plans in
[Accounts and plans](#accounts-and-plans), and open by invitation only in the
first release, through Heimdall's invitation mode; it opens to the public
later. It needs storage quotas per plan and abuse limits per account. A
self-hosted server runs without payments, and its quotas are set in its
configuration.

Selling the hosted service needs a public page, which Paddle reviews before it
goes live: the features, the prices, the terms, the refund policy and the
privacy notice. The owner sells from Brazil through Paddle, so the payouts are
income from exported services; an accountant confirms how to invoice them and
under which tax regime before the first sale.

## Not in the first release

The README of `mosaic-docs` tracks these, with the reasons, until they are
planned.

**Planned for a later release:**

- A full-screen terminal interface for the CLI.
- Two-way sync of issue projects with GitHub and Forgejo.
- Two-way calendar sync: subscriptions are read-only.
- More drives: Google Drive, and WebDAV and Nextcloud.
- Apple apps (iOS and macOS): iPhone and Mac users use the web version.
- Public sign-up: the first release is invite-only.
- Publishing the Android app on Google Play.
- Sharing notes and working on them together with other people.

**Not planned:**

- Plugins: every feature is built in, now and later.
- MEGA, Box, pCloud and iCloud Drive as sync drives.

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
- **Tasks are organized in projects**, and tasks with no project go to the
  Inbox, the default project.
- **A project is normal or an issue project**, chosen when it is created. An
  issue project holds issues, which have everything a task has plus a number,
  open or closed with a reason, a milestone and comments, and milestones with
  progress, in the shape GitHub gives them. Its last column is *Closed*.
- **Every project shows its items in views** (*revised*: the original gave
  each project one list and one board): list, table, board and roadmap. A
  project keeps one or several named views, each with its own filters,
  sorting and grouping, and opens on the last one used. Tasks and issues get
  an optional start date for the roadmap.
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
- **The platforms are Android, Linux, Web and Windows**, plus a
  command-line interface on Linux and Windows. There are no Apple apps for
  now.
- **The CLI is the complete app in a terminal**, commands only with JSON
  output in the first release, sharing the app's TypeScript core in a
  workspace inside `mosaic-ui`. A full-screen terminal interface comes later.
- **Agents work through the CLI on agent devices**, which receive only the
  projects the user picks, each project having its own key, so an agent never
  holds the notes or any other project.
- **Mosaic assumes an agent may misbehave**: every change is signed by its
  device, an agent device cannot delete anything or touch comments it did not
  write, and every item keeps a signed history that can be reviewed and
  undone. Agents may use a drive or a local folder, with a warning about what
  they can reach there.
- **The web version is a full, responsive, installable app** (*revised*: the
  original made it a companion), since it is how iPhone and Mac users run
  Mosaic. Sync ships in the first release.
- **A running Pomodoro session syncs across devices**, so sync pushes changes
  live through SignalR, and within seconds through a drive.
- **Mosaic supports no plugins.** Every feature is built into the app.
- **Heimdall is the identity provider** for a Mosaic server (*revised*: the
  original derived the sign-in key from the same password as the vault).
- **Mosaic works without any server** (*revised*: the refinement required an
  account for every use): on the device only, or synced through the user's
  Dropbox or OneDrive, end to end encrypted, with no account. Google Drive
  and WebDAV come later; MEGA, Box, pCloud and iCloud Drive are not planned.
  A folder on the computer links the desktop app and the CLI without either.
- **The app is free and the hosted server is paid** (*revised*: the
  refinement made the first release free): plans of 1, 10 and 100 GB at $4,
  $8 and $15 a month, or ten months' price a year, with no free trial, sold
  through Paddle. The hosted server stays invite-only in the first release;
  sign-up opens to the public later. A self-hosted server has no payments.
- **A separate vault passphrase unlocks the notes**, and never leaves the
  device.
- **The sync server is both hosted and self-hostable**, from the same Docker
  image, run next to Heimdall and PostgreSQL.
- **Everything is encrypted end to end, privacy first.** The server or the
  drive stores only data it cannot read, and merging happens on the devices;
  the web version's calendar pass-through is the one stated exception.
- **Removing a device replaces the keys it held**, re-encrypting what it could
  read, so a removed device is cut off on a drive as well as on a server.
- **Work after the first release is tracked** in the README of
  `mosaic-docs`, split into planned and not planned.
