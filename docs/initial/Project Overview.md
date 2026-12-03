# Project Overview — Mosaic

## What This Is

Mosaic is a second brain and a daily planner in one app. It keeps a person's notes as plain Markdown
files in a vault they own, and brings a Today dashboard, tasks organized in projects with list and kanban
views, a calendar, Pomodoro sessions, Mermaid diagrams and Excalidraw drawings around them. It runs on
Android, Linux, Windows and the web, and an end-to-end encrypted sync server keeps every device of an
account up to date within seconds, without being able to read anything it stores.

The product is three repositories: `mosaic-ui`, the app for every platform (TypeScript, React and Tauri 2);
`mosaic-api`, the sync server (ASP.NET Core and PostgreSQL), which relies on Heimdall for identity; and
`mosaic-docs`, the home of these specifications and of the backlog. The original idea and every decision taken
while refining it are in the [Brainstorm](Brainstorm.md).

## The Problem

Someone who wants one place to organize their life today runs several apps side by side: Obsidian for
notes, Super Productivity for tasks and focus sessions, Excalidraw for drawings, a calendar app for the
schedule. Each keeps its own data, none of them shows the whole day, and moving between them is where
things get lost. Apps that do combine notes and tasks usually keep the notes in a proprietary database, so
the notes do not outlive the app, or sync them through a service that can read them.

Mosaic is for anyone who wants one place to organize their life on Markdown files: their notes stay files
any editor can open, their day is planned from one screen, and the sync server holding their vault cannot
read it.

## Who It's For

| Role | Who | What they do |
| --- | --- | --- |
| **User** | Anyone invited to the hosted service in the first release; anyone who signs up once it opens | Writes notes, plans the day, runs tasks and focus sessions, on a PC, a phone or a browser |
| **Owner** | The project owner, as the Scope Admin of Mosaic's scope in Heimdall | Runs the hosted service and is the only person who sends invitations in the first release |
| **Self-hoster** | A person or team running their own server from the published Docker image | Operates the server, Heimdall and PostgreSQL; stores vaults without being able to read them |
| **Heimdall** | The identity service shared by the owner's applications | Registers, signs in (password or Google) and authorizes users, and sends invitations |
| **Calendar providers** | Google, Outlook, iCloud and any service publishing an iCalendar address | Serve the calendars a user subscribes to, read-only |

## What It Does

- **Today dashboard** as the home screen: today's tasks and events, recent and pinned notes, links to every
  tool and a one-click Pomodoro.
- **Notes** as plain Markdown files in one vault per account: folders, `[[links]]` with backlinks and
  link updates on rename, tags, full-text search, attachments, templates, live preview or edit and read
  modes, and a formatting toolbar that can be turned off. Obsidian vaults open as they are.
- **Tasks** organized in projects, with an always-present Inbox, each project shown as a to-do list and a
  kanban board of 2 to 8 columns; due dates, tags, subtasks, Pomodoro estimates, links to notes, and tasks
  that repeat on a schedule or after completion. Checklist lines stay in their notes and can be turned into
  tasks.
- **Calendar** with month, week, day and agenda views, Mosaic's own events, due-dated tasks that can be
  dragged to another day, and read-only subscriptions to outside calendars.
- **Pomodoro sessions**, alone or tied to a task, with adjustable lengths, a history of focus time, and a
  running session that follows the user across devices.
- **Diagrams and drawings**: Mermaid code blocks drawn as they are typed, Excalidraw drawings in the vault
  and embedded in notes, both exportable as PNG and SVG.
- **Live, end-to-end encrypted sync** between all of an account's devices, with merges on the devices and
  conflict copies instead of lost edits.
- **A Trash** that keeps deleted items restorable for 30 days.
- **A full web version**, responsive and installable from the browser, for iPhone and Mac users.
- **Hosted or self-hosted**: the same Docker image serves the invite-only hosted service and anyone who
  runs their own.

## What It Doesn't Do

- No Apple apps (iOS or macOS) in the first release: iPhone and Mac users use the web version.
- No two-way calendar sync: subscriptions are read-only in the first release.
- No plugins, ever: every feature is built in.
- No payments: the hosted service is free.
- No public sign-up in the first release: it is invite-only, and only the owner invites.
- No sharing of notes or working on them together with other people.
- No more than one vault per account.
- No server-side reading of user data: the server never holds a passphrase, a vault key or plaintext, and
  never merges content.

## How Success Is Measured

- The owner and the invited users run their days in Mosaic instead of Obsidian, Super Productivity and
  Excalidraw side by side.
- A change made on one device, a phone included, shows on the account's other online devices within
  seconds.
- No note is lost when two devices change it at the same time: the merge keeps both sides, as a conflict
  copy when the same lines changed.
- A Mosaic vault opens unchanged in Obsidian, and an Obsidian vault opens unchanged in Mosaic.
