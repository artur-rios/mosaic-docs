# Business Rules — Mosaic

The domain of Mosaic, the rules it must keep, and what must never happen. The reasons behind most rules
are in the [Brainstorm](Brainstorm.md).

## Domain Entities

| Entity | What it represents |
| --- | --- |
| **Heimdall identity** | The person as Heimdall knows them, in Mosaic's scope: how they sign in (password or Google) and their role |
| **Invitation** | Heimdall's registration invitation for Mosaic's scope, sent by the owner, that lets one person register |
| **Account** | A person's Mosaic account: the boundary that owns a vault, devices and every record, linked to one Heimdall identity |
| **Vault** | The account's notes, drawings and attachments, as a folder of plain files on each device, and their encrypted copy on the server |
| **Vault key** | The random key that encrypts all of an account's data; the server holds it only wrapped by the passphrase or the recovery key |
| **Vault passphrase** | The secret, separate from the Heimdall password, that unlocks the vault key on a device; it never leaves the device |
| **Recovery key** | A second way to unlock the vault key, shown once when the vault is created |
| **Device** | One installation of the app, or one browser, signed in to an account |
| **Note** | A Markdown file in the vault |
| **Folder** | A folder in the vault, holding notes, drawings, attachments and other folders |
| **Drawing** | An `.excalidraw` file in the vault |
| **Attachment** | Any other file in the vault shown in notes, such as an image or a PDF |
| **Template** | A note used as the starting shape of new notes |
| **Checklist line** | A Markdown task line, `- [ ] text`, inside a note; part of the note, not a task |
| **Project** | A group of tasks with its own list and board; every account has an Inbox |
| **Inbox** | The default project, which holds tasks that belong to no other project |
| **Column** | One stage of a project's board |
| **Task** | A unit of work in a project, with its details |
| **Subtask** | A checklist item inside a task |
| **Recurrence** | The rule a repeating task follows: on a schedule, or a number of days after completion |
| **Today plan** | A task added by hand to the day it should be worked on |
| **Event** | An entry of Mosaic's own calendar |
| **Calendar subscription** | The private iCalendar address of an outside calendar, shown read-only |
| **Pomodoro session** | One focus or break period, with its end time, alone or tied to a task |
| **Pomodoro settings** | The account's focus, short break and long break lengths, and how many sessions before a long break |
| **Trash item** | A deleted note, drawing, attachment, folder, task, project or event, restorable for 30 days |
| **Revision** | One encrypted version of an item on the server, numbered |

## Relationships

| Relationship | Cardinality |
| --- | --- |
| Heimdall identity → Account | One identity has at most one Mosaic account; an account belongs to exactly one identity |
| Account → Vault | Exactly one vault per account |
| Account → Device | An account has any number of devices; a device is signed in to one account |
| Vault → Folder, Note, Drawing, Attachment | A vault holds any number of each; each is in exactly one vault and at most one folder |
| Note → Note | A note links to any number of notes, and has any number of backlinks |
| Note → Checklist line | A note holds any number of checklist lines; a line belongs to its note only |
| Account → Project | An account has the Inbox and any number of other projects |
| Project → Column | A project has 2 to 8 columns, in order |
| Project → Task | A project has any number of tasks; a task belongs to exactly one project |
| Column → Task | A task sits in exactly one column of its project |
| Task → Subtask | A task has any number of subtasks |
| Task → Note | A task links to any number of notes; a note may be linked from any number of tasks |
| Task → Recurrence | A task has at most one recurrence |
| Task → Today plan | A task has at most one today plan at a time |
| Account → Event, Calendar subscription | Any number of each |
| Task → Pomodoro session | A session is tied to at most one task; a task has any number of sessions |
| Account → Pomodoro session | Any number of sessions, of which at most one is running |
| Item → Revision | Every synced item has one or more revisions on the server |

## Rules

| ID | Rule | Rationale |
| --- | --- | --- |
| BR-01 | Every Mosaic account is linked to exactly one Heimdall identity in Mosaic's scope. | Keep ownership tied to one authenticated identity. |
| BR-02 | Identity, sign-in (password or Google), password reset and authorization are delegated to Heimdall; Mosaic enforces that an account reaches only its own data. | Identity is shared with the owner's other applications; data ownership is Mosaic's. |
| BR-03 | In the first release, registration requires a Heimdall invitation, and only the owner, as Scope Admin of Mosaic's scope, sends invitations. | The first release is invite-only; sign-up opens later. |
| BR-04 | Each account has exactly one vault. | One vault keeps the product and the sync simple. |
| BR-05 | All vault content and records are encrypted on the device with the vault key before they leave it; the server stores and relays only ciphertext. | Privacy first: neither the hosted service nor a self-hoster can read a note. |
| BR-06 | The vault passphrase is separate from the Heimdall credentials and never leaves the device; a Heimdall password reset or a Google sign-in never affects the vault. | Encryption must not depend on how the user signs in. |
| BR-07 | Changing the vault passphrase re-wraps the vault key only, not the vault. | A passphrase change must be quick and safe. |
| BR-08 | The recovery key is shown once, when the vault is created. Without the passphrase and the recovery key the vault cannot be recovered, and the app says so plainly at vault creation and whenever the recovery key is shown. | It is the price of a server that cannot read the notes. |
| BR-09 | Item names, note titles and folder paths are encrypted; the server sees only random identifiers, counts, sizes and change times. | Names reveal content. |
| BR-10 | A new device joins an account by signing in through Heimdall and then entering the vault passphrase, or by scanning a QR code shown on a device that is already unlocked. | Only the user's own devices may hold the vault key. |
| BR-11 | Notes are plain Markdown files in the vault; the files are the source of truth for notes, and the vault index (links, backlinks, tags, search) can always be rebuilt from them. | The notes must outlive the app. |
| BR-12 | Notes follow Obsidian's link and embed syntax; renaming a note updates every link to it. | An Obsidian vault opens in Mosaic, and a Mosaic vault in Obsidian, unchanged. |
| BR-13 | Changes made to the vault by other apps are detected (by modification time or content hash) when the app starts or returns to the foreground, and indexed and synced like Mosaic's own. | On Android and the desktop, other apps can edit the vault. |
| BR-14 | Checklist lines live only in their notes: they are never shown on the dashboard, the to-do list, the boards or the calendar, and ticking one changes only the note. | Checklists are a quick way to write; tasks are the complete way to organize. |
| BR-15 | Turning a checklist line into a task creates a task with the line's text as its title, in the Inbox unless the user picks a project, and rewrites the line as a link to the task. | A quick note can become real work without retyping. |
| BR-16 | Every task belongs to exactly one project; a task created without a project goes to the Inbox. | Every task can be viewed and organized somewhere. |
| BR-17 | Every account has exactly one Inbox, created with the account, which cannot be deleted. | Tasks without a project always have a home. |
| BR-18 | A project's list and board show the same tasks. | They are two views of one set of tasks. |
| BR-19 | A new project's board has three columns, *To do*, *Doing* and *Done*; columns can be renamed, reordered, added and removed, keeping between 2 and 8. | Two columns are the least that shows work going from open to done; more than eight stages is better split into projects. |
| BR-20 | A new task lands in its board's first column; a task is done when it is in the last column. Marking a task done in the list moves it to the last column, and moving it out of the last column reopens it. | The first and last columns carry meaning whatever the columns are named. |
| BR-21 | Removing a column that holds tasks requires choosing the column they move to, suggesting the one to its left. | No task is lost with a column. |
| BR-22 | Today's list shows every open task due today or overdue, from every project, and every open task with a today plan for today or an earlier day. | Due work appears by itself; any other task can be planned for the day by hand. |
| BR-23 | A repeating task repeats on a schedule, or a set number of days after its completion. Completing an occurrence marks it done and creates the next one with its new due date; a repeating task has one open occurrence at a time. | Repeating work without filling the board with copies. |
| BR-24 | A task with a due date appears on the calendar on that date, and moving it to another day on the calendar changes its due date. | The calendar shows the whole day. |
| BR-25 | Events of subscribed calendars are read-only in Mosaic. | Two-way sync comes after the first release. |
| BR-26 | Subscribed calendars are fetched by each device and kept only as a local cache; the server stores only the encrypted subscription. The web version's server pass-through fetches a feed for the browser, stores nothing, and the web version says so when a subscription is added. | The server never keeps readable user data; the one exception is stated openly. |
| BR-27 | An account has at most one running Pomodoro session; starting another asks whether to stop the running one. | One focus at a time. |
| BR-28 | A Pomodoro session stores when it ends, not how long is left; every signed-in device shows the same countdown, any of them can pause or stop it, and the end rings on all of them. | The session follows the user across devices, even when the app is suspended. |
| BR-29 | A Pomodoro session tied to a task counts against the task's Pomodoro estimate and its focus time. | Focus time is recorded against the work. |
| BR-30 | Concurrent changes to a note are merged on the device with a three-way merge against the last version both sides agreed on; when both changed the same lines, both versions are kept, the other device's as a conflict copy next to the note. | No edit is lost silently. |
| BR-31 | Concurrent changes to a record are merged field by field, the later change to each field winning. | Records have no lines to merge. |
| BR-32 | Concurrent changes to a drawing or an attachment keep both versions, the other device's as a conflict copy. | Whole files cannot be merged. |
| BR-33 | Every upload names the revision it was based on; the server refuses an upload based on a stale revision, and the device downloads, merges and retries. | Merges happen on devices, which alone can read the data. |
| BR-34 | Deleting a note, drawing, attachment, folder, task, project or event moves it to the Trash, which syncs; it can be restored for 30 days and is then deleted permanently. | Deletions can be undone. |
| BR-35 | Deleting a project asks whether its tasks move to the Inbox or are deleted with it. | Tasks are not lost by accident. |
| BR-36 | Closing an account deletes all of its data on the server immediately; copies already on devices stay as plain files. | The user's notes remain theirs. |
| BR-37 | On the hosted service, an account stores at most 1 GB, and an attachment is at most 50 MB. | The hosted service is free and needs limits. |
| BR-38 | An account may have any number of devices; the app lists them, and a device can be signed out from another. | A lost device must be shut out. |
| BR-39 | Mosaic supports no plugins; every feature is built in. | A simpler stack, and no outside code near decrypted notes. |
| BR-40 | The writing mode (live preview or edit and read) and the toolbar are settings of each device. | A phone and a PC often want different ones. |

## Validation Constraints

| Field | Constraints |
| --- | --- |
| Project name | Required; unique within the account, ignoring case |
| Inbox | Exists exactly once per account; not deletable |
| Column name | Required; unique within its board |
| Board | Between 2 and 8 columns |
| Task title | Required; at most 200 characters |
| Task due date | Optional; a date, with an optional time |
| Task Pomodoro estimate | Optional; a whole number of sessions, at least 1 |
| Tag | Compared ignoring case |
| Recurrence on a schedule | Days of the week, a day of the month, or a set interval |
| Recurrence after completion | A number of days, at least 1 |
| Note, folder, drawing and attachment names | Required; unique within their folder; none of the characters `\ / : * ? " < > |`; not a name Windows reserves (such as `CON` or `NUL`); not ending in a space or a period |
| Attachment size | At most 50 MB on the hosted service |
| Account storage | At most 1 GB on the hosted service |
| Pomodoro lengths | Focus, short break and long break are positive durations; sessions before a long break is at least 1 |
| Calendar subscription address | Required; an `http` or `https` address of an iCalendar feed |

## Permissions

| Role | May |
| --- | --- |
| **Anonymous** | Register with a valid invitation; sign in |
| **User** | Everything in their own account: vault, devices, projects, tasks, events, subscriptions, sessions, Trash, settings; close their account. Nothing in any other account |
| **Owner** (Scope Admin of Mosaic's scope) | Everything a User may in their own account; send invitations to Mosaic's scope |
| **Self-hoster** | Operate the server, Heimdall and PostgreSQL; never read a vault |
| **Server** | Store and relay ciphertext and revisions, announce changes, enforce quotas and ownership; never decrypt |

## Lifecycle

- **Account**: an invitation is sent → the person registers through Heimdall → the first device creates the
  vault, the passphrase and the recovery key, and the Inbox is created → active → closed, which deletes
  its server data immediately.
- **Device**: signs in → unlocks with the passphrase or a QR code → syncs → signed out by itself or from
  another device, which ends its access.
- **Task**: created in a project's first column → moves across columns → done in the last column, which
  creates the next occurrence if it repeats → may be reopened → deleted to the Trash → restored, or
  deleted permanently after 30 days.
- **Note, drawing, attachment, folder, project, event**: created → changed, renamed or moved → deleted to
  the Trash → restored, or deleted permanently after 30 days.
- **Pomodoro session**: started → running ⇄ paused → completed at its end time, or stopped early.
- **Calendar subscription**: added → refreshed by each device → removed.

## Prohibitions

- The server must never receive a vault passphrase, a vault key or any plaintext of a user's data, and
  must never merge content.
- A conflicting change must never overwrite another silently.
- Checklist lines must never appear outside their notes.
- The Inbox must never be deleted, and no board may have fewer than 2 or more than 8 columns.
- Nobody but the owner may send invitations in the first release.
- Events of subscribed calendars must never be edited in Mosaic.
- No account may read or change another account's data.
- Mosaic must never load plugins or other outside code.
