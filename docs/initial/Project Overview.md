# Project Overview — Mosaic

## What This Is

Mosaic is a second brain and a daily planner in one app. It keeps a person's notes as plain Markdown
files in a vault they own, and brings a Today dashboard, projects of tasks or of issues and milestones
shown as lists, tables, boards and roadmaps, a calendar, Pomodoro sessions, Mermaid diagrams and
Excalidraw drawings around them. It runs on Android, Linux, Windows and the web, and as a command-line
interface through which people and agents such as Claude use it from a terminal.

Mosaic works without any server: on one device, or synced, end-to-end encrypted, through a folder on the
computer, the user's Dropbox or OneDrive, a self-hosted server, or the owner's hosted server, which is the
one paid part of Mosaic. Whatever carries the data cannot read it.

The product is three repositories: `mosaic-ui`, a workspace holding the app for every platform (TypeScript,
React and Tauri 2) and the CLI, which share one core; `mosaic-api`, the sync server (ASP.NET Core and
PostgreSQL), which relies on Heimdall for identity and Moneta for payments; and `mosaic-docs`, the home of
these specifications and of the backlog. The original idea and every decision taken while refining it are
in the [Brainstorm](Brainstorm.md).

## The Problem

Someone who wants one place to organize their life today runs several apps side by side: Obsidian for
notes, Super Productivity for tasks and focus sessions, Excalidraw for drawings, a calendar app for the
schedule, and an issue tracker for software work. Each keeps its own data, none of them shows the whole
day, and moving between them is where things get lost. Apps that do combine notes and tasks usually keep
the notes in a proprietary database, so the notes do not outlive the app, or sync them through a service
that can read them. And handing an AI agent access to such an app usually hands it everything in it.

Mosaic is for anyone who wants one place to organize their life on Markdown files: their notes stay files
any editor can open, their day is planned from one screen, whatever holds their vault cannot read it, and
an agent can be given a project without being given the rest.

## Who It's For

| Role | Who | What they do |
| --- | --- | --- |
| **User** | Anyone using the app; on the hosted service, anyone invited in the first release | Writes notes, plans the day, runs tasks, issues and focus sessions, on a PC, a phone, a browser or a terminal |
| **Subscriber** | A User with an account on the hosted service and a paid or granted plan | Stores and syncs their vault through the owner's server |
| **Agent** | A program such as Claude, using the CLI on an agent device | Reads and changes the tasks, issues, milestones, comments and views of the projects it was given, and nothing else |
| **Owner** | The project owner, as the Scope Admin of Mosaic's scope in Heimdall | Runs and sells the hosted service, sends invitations and grants plans |
| **Self-hoster** | A person or team running their own server from the published Docker image | Operates the server, Heimdall and PostgreSQL, without payments; stores vaults without being able to read them |
| **Heimdall** | The identity service shared by the owner's applications | Registers, signs in (password or Google) and authorizes the accounts of a Mosaic server, and sends invitations |
| **Moneta** | The owner's own billing engine, charging cards through the owner's Stripe account, the owner being the seller | Holds the plans' prices, takes payments, decides renewals, retries, suspension, cancellation, refunds and disputes, and sends the server signed events |
| **Dropbox and OneDrive** | The users' own cloud drives | Hold the encrypted vault of users who sync through them |
| **Calendar providers** | Google, Outlook, iCloud and any service publishing an iCalendar address | Serve the calendars a user subscribes to, read-only |

## What It Does

- **Today dashboard** as the home screen: today's tasks, issues and events, recent and pinned notes, links
  to every tool and a one-click Pomodoro.
- **Notes** as plain Markdown files in one vault: folders, `[[links]]` with backlinks and link updates on
  rename, tags, full-text search, attachments, templates, live preview or edit and read modes, and a
  formatting toolbar that can be turned off. Obsidian vaults open as they are.
- **Projects of two kinds**, each with an always-present Inbox among the normal ones:
  - **Normal projects** of tasks: due and start dates, tags, subtasks, Pomodoro estimates, links to notes,
    and tasks that repeat on a schedule or after completion. Checklist lines stay in their notes and can be
    turned into tasks.
  - **Issue projects** of numbered issues, open or closed as completed or not planned, with milestones,
    labels and comments, in the shape GitHub gives them.
- **Project views**: every project shown as lists, tables, boards of 2 to 8 columns and roadmaps, saved as
  named views with their own filters, sorting and grouping.
- **Calendar** with month, week, day and agenda views, Mosaic's own events, due-dated items that can be
  dragged to another day, and read-only subscriptions to outside calendars.
- **Pomodoro sessions**, alone or for a task or an issue, with adjustable lengths, a history of focus time,
  and a running session that follows the user across devices.
- **Diagrams and drawings**: Mermaid code blocks drawn as they are typed, Excalidraw drawings in the vault
  and embedded in notes, both exportable as PNG and SVG.
- **A command-line interface** that does everything the app does, with JSON output for scripts and
  agents, notes edited in the user's own editor, and **agent devices** limited to chosen projects, whose
  every change is signed and kept in each item's history.
- **End-to-end encrypted sync**, with merges on the devices and conflict copies instead of lost edits,
  through a folder on the computer, Dropbox, OneDrive, or a Mosaic server, which syncs live. Removing a
  device replaces the keys it held.
- **A Trash** that keeps deleted items restorable for 30 days.
- **A full web version**, responsive and installable from the browser, for iPhone and Mac users.
- **Hosted, paid, or self-hosted**: the same Docker image serves the invite-only, paid hosted service, with
  plans of 1, 10 and 100 GB sold through Moneta, and anyone who runs their own for free.

## What It Doesn't Do

- No Apple apps (iOS or macOS) in the first release: iPhone and Mac users use the web version.
- No two-way sync in the first release, neither of calendars nor of issue projects with GitHub or Forgejo.
- No full-screen terminal interface in the first release: the CLI is commands only.
- No Google Drive, WebDAV or Nextcloud sync in the first release, and no MEGA, Box, pCloud or iCloud Drive
  sync at all.
- No plugins, ever: every feature is built in.
- No public sign-up to the hosted service in the first release: it is invite-only, and only the owner
  invites.
- No free trial of the hosted service: everything works for free on the device and through a drive.
- No sharing of notes or working on them together with other people in the first release.
- No more than one vault per account.
- No reading of user data by whatever stores it: no server or drive ever holds a passphrase, an unwrapped
  key or plaintext, and nothing merges content but the devices.
- No agent access beyond the projects it was given.

## How Success Is Measured

- The owner and the invited users run their days, and their software projects, in Mosaic instead of
  Obsidian, Super Productivity, Excalidraw and an issue tracker side by side.
- A change made on one device, a phone included, shows on the account's other online devices within
  seconds through a Mosaic server, within 5 seconds through Dropbox and within 15 seconds through
  OneDrive.
- No note is lost when two devices change it at the same time: the merge keeps both sides, as a conflict
  copy when the same lines changed.
- A Mosaic vault opens unchanged in Obsidian, and an Obsidian vault opens unchanged in Mosaic.
- An agent can carry an issue from creation to closed using only the CLI, and cannot read anything outside
  its projects.
- After a device is removed, it cannot read anything written afterwards.
- A downgrade never charges more than the plan the user chose.
