# Business Rules — Mosaic

The domain of Mosaic, the rules it must keep, and what must never happen. The reasons behind most rules
are in the [Brainstorm](Brainstorm.md). Rule numbers are never reused: rules added after the first
specification start at BR-41.

## Domain Entities

| Entity | What it represents |
| --- | --- |
| **Heimdall identity** | The person as a Mosaic server's Heimdall knows them, in Mosaic's scope: how they sign in (password or Google) and their role |
| **Invitation** | Heimdall's registration invitation for Mosaic's scope, sent by the owner, that lets one person register |
| **Account** | A person's account on a Mosaic server, linked to one Heimdall identity; it owns the server's copy of one vault, the devices that sync through it and, on the hosted server, a subscription |
| **Remote** | Where a vault syncs: a folder on the computer, Dropbox, OneDrive, or a Mosaic server, hosted or self-hosted; a vault with no remote stays on one device |
| **Vault** | The user's notes, drawings, attachments and records: plain files and a database on each device, and an encrypted copy in the remote |
| **Vault key** | The random key that wraps the content keys; the remote holds it only wrapped by the passphrase or the recovery key |
| **Content key** | A key that encrypts data: one per project, for that project's records, and one personal key for everything else |
| **Vault passphrase** | The secret, separate from any sign-in, that unlocks the vault key on a device; it never leaves the device |
| **Recovery key** | A second way to unlock the vault key, shown once when the vault's keys are created or replaced |
| **Device** | One installation of the app, one browser, or one CLI, using a vault, with a key pair of its own |
| **Full device** | A device that holds the vault key and so every content key |
| **Agent device** | A CLI device that holds only the content keys of the projects the user picked, for use by an agent |
| **Pairing** | A short-lived offer, shown as a QR code or an 8-character code on an unlocked device, that lets a new device join as a full or an agent device |
| **Signed device list** | The list of a vault's devices and their public keys kept in a folder or drive remote, signed so that a removed device cannot add itself back |
| **Note** | A Markdown file in the vault |
| **Folder** | A folder in the vault, holding notes, drawings, attachments and other folders |
| **Drawing** | An `.excalidraw` file in the vault |
| **Attachment** | Any other file in the vault shown in notes, such as an image or a PDF |
| **Template** | A note used as the starting shape of new notes |
| **Checklist line** | A Markdown task line, `- [ ] text`, inside a note; part of the note, not a task |
| **Project** | A group of work items, normal (of tasks) or issue (of issues and milestones), shown through views; every vault has an Inbox |
| **Inbox** | The default normal project, which holds tasks that belong to no other project |
| **Column** | One stage of a project's board |
| **Work item** | A task or an issue |
| **Task** | A unit of work in a normal project, with its details |
| **Issue** | A numbered unit of work in an issue project: a task's details plus a state, a closing reason, an optional milestone and comments |
| **Milestone** | A goal in an issue project grouping issues, with an optional due date, a state and a progress |
| **Comment** | A dated entry in an issue's thread, written by a device |
| **Label** | An issue's tag |
| **View** | A named way of showing a project's work items: a list, a table, a board or a roadmap, with its filters, sorting, grouping and, for a table, its columns |
| **Item history** | The signed record of who changed what in an item, and when |
| **Subtask** | A checklist item inside a work item |
| **Recurrence** | The rule a repeating task follows: on a schedule, or a number of days after completion |
| **Today plan** | A work item added by hand to the day it should be worked on |
| **Event** | An entry of Mosaic's own calendar |
| **Calendar subscription** | The private iCalendar address of an outside calendar, shown read-only |
| **Pomodoro session** | One focus or break period, with its end time, alone or tied to a work item |
| **Pomodoro settings** | The vault's focus, short break and long break lengths, and how many sessions before a long break |
| **Trash item** | A deleted note, drawing, attachment, folder, work item, milestone, project or event, restorable for 30 days |
| **Revision** | One encrypted version of an item in the remote, identified so that an upload can name the version it was based on |
| **Plan** | A paid tier of the hosted server: Sync, Sync Plus or Sync Pro, each monthly or yearly |
| **Subscription** | An account's plan on the hosted server, paid through Moneta or granted by the owner |

## Relationships

| Relationship | Cardinality |
| --- | --- |
| Heimdall identity → Account | One identity has at most one account on a Mosaic server; an account belongs to exactly one identity |
| Account → Vault | Exactly one vault per account |
| Vault → Remote | A vault has at most one remote at a time |
| Vault → Device | A vault has any number of devices; a device uses one vault |
| Vault key → Content key | The vault key wraps every content key |
| Project → Content key | Each project has exactly one current content key |
| Agent device → Project | An agent device is given one or more projects; a project may be given to any number of agent devices |
| Account → Subscription | An account on the hosted server has at most one subscription |
| Vault → Folder, Note, Drawing, Attachment | A vault holds any number of each; each is in exactly one vault and at most one folder |
| Note → Note | A note links to any number of notes, and has any number of backlinks |
| Note → Checklist line | A note holds any number of checklist lines; a line belongs to its note only |
| Vault → Project | A vault has the Inbox and any number of other projects |
| Project → Column | A project has 2 to 8 columns, in order |
| Project → View | A project has 1 to 20 views |
| Normal project → Task | A normal project has any number of tasks; a task belongs to exactly one project |
| Issue project → Issue, Milestone | An issue project has any number of each; each belongs to exactly one project |
| Milestone → Issue | An issue belongs to at most one milestone of its project |
| Issue → Comment | An issue has any number of comments |
| Column → Work item | A work item sits in exactly one column of its project |
| Work item → Subtask | A work item has any number of subtasks |
| Work item → Note | A work item links to any number of notes; a note may be linked from any number of work items |
| Task → Recurrence | A task has at most one recurrence; issues never have one |
| Work item → Today plan | A work item has at most one today plan at a time |
| Item → Item history | Every work item, milestone, comment, project and view has a history |
| Vault → Event, Calendar subscription | Any number of each |
| Work item → Pomodoro session | A session is tied to at most one work item; a work item has any number of sessions |
| Vault → Pomodoro session | Any number of sessions, of which at most one is running |
| Item → Revision | Every synced item has one or more revisions in the remote |

## Rules

| ID | Rule | Rationale |
| --- | --- | --- |
| BR-01 | Every account on a Mosaic server is linked to exactly one Heimdall identity in Mosaic's scope. | Keep ownership tied to one authenticated identity. |
| BR-02 | On a Mosaic server, identity, sign-in (password or Google), password reset and authorization are delegated to Heimdall; the server enforces that an account reaches only its own data. | Identity is shared with the owner's other applications; data ownership is Mosaic's. |
| BR-03 | In the first release, registration to the hosted server requires a Heimdall invitation, and only the owner, as Scope Admin of Mosaic's scope, sends invitations. | The hosted service is invite-only; sign-up opens later. |
| BR-04 | Each account has exactly one vault, and a device uses one vault. | One vault keeps the product and the sync simple. |
| BR-05 | Once a vault syncs, all of its content and records are encrypted on the device with their content key before they leave it; a remote stores and relays only ciphertext. | Privacy first: no server, self-hoster or drive can read a note. |
| BR-06 | The vault passphrase is separate from any sign-in and never leaves the device; a Heimdall password reset, a Google sign-in or a drive sign-in never affects the vault. | Encryption must not depend on how the user signs in. |
| BR-07 | Changing the vault passphrase re-wraps the vault key only, not the vault. | A passphrase change must be quick and safe. |
| BR-08 | The recovery key is shown once, when the vault's keys are created or replaced. Without the passphrase and the recovery key the vault cannot be recovered, and the app says so plainly whenever the passphrase is set and whenever the recovery key is shown. | It is the price of a remote that cannot read the notes. |
| BR-09 | Item names, note titles and folder paths are encrypted; a remote sees only random identifiers, counts, sizes, change times, and which items share a project's content key. | Names reveal content; sharing a key is what lets a server serve an agent device only its projects. |
| BR-10 | A new device joins a vault by signing in to its server or connecting to its drive or folder and then entering the vault passphrase, which makes it a full device; or by a pairing from an unlocked full device, which makes it a full or an agent device. | Only the user's own devices may hold keys, and only the keys they were given. |
| BR-11 | Notes are plain Markdown files in the vault; the files are the source of truth for notes, and the vault index (links, backlinks, tags, search) can always be rebuilt from them. | The notes must outlive the app. |
| BR-12 | Notes follow Obsidian's link and embed syntax; renaming a note updates every link to it. | An Obsidian vault opens in Mosaic, and a Mosaic vault in Obsidian, unchanged. |
| BR-13 | Changes made to the vault by other apps are detected (by modification time or content hash) when the app starts or returns to the foreground, and indexed and synced like Mosaic's own. | On Android and the desktop, other apps can edit the vault. |
| BR-14 | Checklist lines live only in their notes: they are never shown on the dashboard, a project's views or the calendar, and ticking one changes only the note. | Checklists are a quick way to write; work items are the complete way to organize. |
| BR-15 | Turning a checklist line into a work item creates a task, or an issue when the chosen project is an issue project, with the line's text as its title, in the Inbox unless the user picks a project, and rewrites the line as a link to it. | A quick note can become real work without retyping. |
| BR-16 | Every work item belongs to exactly one project; a task created without a project goes to the Inbox. | Every work item can be viewed and organized somewhere. |
| BR-17 | Every vault has exactly one Inbox, created with the vault, which cannot be deleted. | Tasks without a project always have a home. |
| BR-18 | Every view of a project shows the same work items, filtered, sorted and grouped by the view's own settings. | Views are ways of looking at one set of items. |
| BR-19 | A new normal project's board has the columns *To do*, *Doing* and *Done*, and a new issue project's *To do*, *Doing* and *Closed*; columns can be renamed, reordered, added and removed, keeping between 2 and 8. | Two columns are the least that shows work going from open to done; more than eight stages is better split into projects. |
| BR-20 | A new work item lands in its board's first column; a task is done, and an issue closed, when it is in the last column. Marking a task done or closing an issue moves it to the last column, and moving it out of the last column reopens it. | The first and last columns carry meaning whatever the columns are named. |
| BR-21 | Removing a column that holds work items requires choosing the column they move to, suggesting the one to its left. | No work item is lost with a column. |
| BR-22 | Today's list shows every open work item due today or overdue, from every project, every open issue of a milestone due today or overdue, and every open work item with a today plan for today or an earlier day. | Due work appears by itself; any other work can be planned for the day by hand. |
| BR-23 | A repeating task repeats on a schedule, or a set number of days after its completion. Completing an occurrence marks it done and creates the next one with its new due date; a repeating task has one open occurrence at a time. | Repeating work without filling the board with copies. |
| BR-24 | A work item with a due date appears on the calendar on that date, and moving it to another day on the calendar changes its due date. | The calendar shows the whole day. |
| BR-25 | Events of subscribed calendars are read-only in Mosaic. | Two-way sync comes after the first release. |
| BR-26 | Subscribed calendars are fetched by each device and kept only as a local cache; only the encrypted subscription syncs. The web version can fetch a feed only through a Mosaic server's pass-through, which stores nothing, and says so when a subscription is added; without a Mosaic server, the web version cannot show subscribed calendars and says so. | No remote keeps readable user data; the one exception is stated openly. |
| BR-27 | A vault has at most one running Pomodoro session; starting another asks whether to stop the running one. | One focus at a time. |
| BR-28 | A Pomodoro session stores when it ends, not how long is left; every synced device shows the same countdown, any full device can pause or stop it, and the end rings on all of them. | The session follows the user across devices, even when the app is suspended. |
| BR-29 | A Pomodoro session tied to a work item counts against its Pomodoro estimate and its focus time. | Focus time is recorded against the work. |
| BR-30 | Concurrent changes to a note are merged on the device with a three-way merge against the last version both sides agreed on; when both changed the same lines, both versions are kept, the other device's as a conflict copy next to the note. | No edit is lost silently. |
| BR-31 | Concurrent changes to a record are merged field by field, the later change to each field winning. | Records have no lines to merge. |
| BR-32 | Concurrent changes to a drawing or an attachment keep both versions, the other device's as a conflict copy. | Whole files cannot be merged. |
| BR-33 | Every upload names the revision it was based on; the remote refuses an upload based on a stale revision, and the device downloads, merges and retries. | Merges happen on devices, which alone can read the data. |
| BR-34 | Deleting a note, drawing, attachment, folder, work item, milestone, project or event moves it to the Trash, which syncs; it can be restored for 30 days and is then deleted permanently. | Deletions can be undone. |
| BR-35 | Deleting a normal project asks whether its tasks move to the Inbox or go to the Trash with it; deleting an issue project asks whether its issues move to another issue project or go to the Trash with it. | Work items are not lost by accident, and issues stay issues. |
| BR-36 | Closing an account deletes all of its data on the server immediately; copies already on devices stay. | The user's notes remain theirs. |
| BR-37 | On the hosted server, an account stores at most its plan's storage, and an item is at most its plan's item size. | The owner's server needs limits, and plans sell more of them. |
| BR-38 | A vault may have any number of devices; the app lists them, and any full device can remove another, which replaces the keys the removed device held (BR-48). | A lost device must be shut out. |
| BR-39 | Mosaic supports no plugins; every feature is built in. | A simpler stack, and no outside code near decrypted notes. |
| BR-40 | The writing mode (live preview or edit and read) and the toolbar are settings of each device. | A phone and a PC often want different ones. |
| BR-41 | A vault is kept on one device only, or synced through one remote: a folder on the computer, Dropbox, OneDrive, or a Mosaic server. Only a Mosaic server needs an account. Changing the remote carries the whole vault across. | Mosaic is free to use without any server. |
| BR-42 | A vault kept on one device is not encrypted; turning on sync creates the vault key, the content keys and the recovery key, and asks for the vault passphrase. On the web, a vault kept on one device lives in the browser's storage, and the app warns that clearing the site's data deletes it. | Encryption protects data that leaves the device. |
| BR-43 | Each project's records (its work items, milestones, comments, columns, views and their histories) are encrypted with the project's content key; everything else with the personal content key. The vault key wraps every content key, and a key is handed to a device only wrapped to that device's public key. | An agent can be given one project without the rest. |
| BR-44 | An agent device holds only the content keys of the projects it was given; a Mosaic server sends it only the items of those projects. | An agent must never read notes or other projects, since what it reads goes to its model provider. |
| BR-45 | An agent device may create and edit tasks, issues and milestones, write comments, close and reopen work items, and change views, in its projects. It may not delete anything, edit or delete a comment it did not write, or create a project. | An agent may misbehave, for example after a prompt injection. |
| BR-46 | Every change is signed with the private key of the device that made it, and devices accept only changes whose signature belongs to a device of the vault that may make that change. | The name a change carries is a guarantee, not a label anyone can write. |
| BR-47 | Every work item, milestone, comment, project and view keeps a signed history of who changed what, and when, for 1 year; older entries are removed, and the history goes with an item deleted permanently. Any change in it can be undone by a full device. | The user can review and undo what an agent did. |
| BR-48 | Removing a device replaces every key it held. Removing an agent device gives each of its projects a new content key and re-encrypts their records. Removing a full device replaces the vault key and every content key, re-encrypts the vault, asks for the vault passphrase to wrap the new vault key with a fresh salt, and shows a new recovery key. Removal also offers to change the vault passphrase, and on a Mosaic server reminds the user to change their account password. | A removed device must be cut off on a drive or folder, where nothing can be withdrawn, as well as on a server. |
| BR-49 | In a folder or drive remote, the list of devices is signed by a full device; a device not on the list receives no keys. | A removed device cannot add itself back. |
| BR-50 | A pairing is shown as a QR code or an 8-character code without look-alike characters, can be used once, expires like the QR code, and states whether the new device is a full device or an agent device, and which projects an agent device gets. | Pairing is the only way to make an agent device. |
| BR-51 | A project is created as a normal project or an issue project, and keeps its kind. | Tasks and issues carry different fields and rules. |
| BR-52 | An issue gets its number when it first syncs, through the remote's "save only if unchanged" upload; until then it is a draft without a number. Numbers are unique in their project and never reused. | Two offline devices must never give out the same number. |
| BR-53 | An issue is open or closed; a closed issue has the reason *completed* or *not planned*. Issues never repeat. | Issues follow the shape GitHub gives them. |
| BR-54 | A milestone is open or closed, may be closed with open issues, and shows its progress as closed issues over all its issues. Deleting a milestone clears it from its issues. | Milestones group issues without owning them. |
| BR-55 | A comment carries the device that wrote it. A full device may edit or delete any comment; an agent device only its own. A deleted comment is removed at once and stays visible in the issue's history. | The thread is the user's; an agent can only speak for itself. |
| BR-56 | A project has between 1 and 20 views; a new project starts with a board view named *Board*. A view's type can be changed at any time. The project opens on the last view used, and views sync. | A project always has a way to be seen, and saved views travel with it. |
| BR-57 | On a roadmap, a work item with a start and a due date is a bar, one with only a due date is a point, and a milestone with a due date is a marker; items with no dates are listed beside the timeline. | Every item has a place on the roadmap. |
| BR-58 | A folder on the computer is a remote only on Linux and Windows, where both the desktop app and the CLI run. | It exists to link the two on one computer. |
| BR-59 | The CLI is a device of its own, with its own data, and keeps its keys in the system keychain, or, where there is none and the user opts in, in a key file readable only by its user. | The CLI must run where agents run, such as headless servers. |
| BR-60 | Creating an issue from the CLI waits for its number, and fails offline unless the user asks for a draft. | An agent must be able to refer to the issue it created. |
| BR-61 | Syncing through the hosted server requires a subscription to a plan; an account without one uses the app on its devices only. | The hosted server is the one paid part of Mosaic. |
| BR-62 | The plans are Sync (1 GB, items up to 50 MB), Sync Plus (10 GB, 200 MB) and Sync Pro (100 GB, 200 MB), at $4, $8 and $15 a month, or ten times that a year, or R$19,90, R$39,90 and R$74,90 a month, or ten times that a year. The prices are the amounts in Moneta's catalogue, and Moneta's checkout settles which currency applies. There is no free trial. | Everything already works for free on the device and through a drive. |
| BR-63 | Moneta times a change of plan or period: a bigger plan on the same period, or a longer period, applies at once, charging the prorated difference or crediting the unused time; a shorter period, or a smaller plan on the same period, applies at the next renewal. Payments are by card; Pix comes with a later release of Moneta's. | A user who needs more space gets it when they pay. |
| BR-64 | A change to a smaller plan is accepted only when the stored data fits it; if the data has grown past the smaller plan by the time Moneta applies it, the smaller plan applies anyway, uploads are refused until the data fits, and the user is warned a few days before. | Mosaic never charges more than the plan the user chose. |
| BR-65 | When a subscription ends, syncing stops, every device keeps its data, and the server keeps the encrypted vault for 30 days, during which the user can subscribe again or move the vault to another remote; then the server deletes it. | Ending a subscription never loses the user's data. |
| BR-66 | Only the owner, as Scope Admin of Mosaic's scope, may grant an account a plan for free or remove a grant. | The owner decides who uses the hosted server without paying. |
| BR-67 | Payments happen only on Moneta's hosted checkout and customer area, and Moneta decides everything about payment: renewals, retries, suspension, cancellation for non-payment, refunds and disputes. The server changes a paid subscription only on a Moneta event whose signature has been verified, and ends it only when Moneta reports it ended. | Card details never touch Mosaic, nobody can fake a payment, and payment policy lives in one place. |
| BR-68 | Refunds follow Moneta's rules: a customer may ask in Moneta's customer area, within 7 days of a payment, for its full refund, which Moneta gives at once and which cancels the subscription at once; any other refund is the seller's call in Moneta. A cancelled subscription keeps its plan until the end of the period already paid. | The published refund policy must say what actually happens to a payment. |
| BR-69 | A self-hosted server has no payments, and its storage and item limits come from its configuration. | Self-hosting is free. |
| BR-70 | A subscription whose renewal Moneta is still retrying keeps syncing; one Moneta has suspended for an overdue payment stops syncing, with nothing scheduled for deletion, until the bill is paid in Moneta's customer area. | A late payment never costs the user their data, and Moneta alone decides when an unpaid subscription ends. |

## Validation Constraints

| Field | Constraints |
| --- | --- |
| Project name | Required; unique within the vault, ignoring case |
| Project kind | Normal or issue; set at creation, never changed |
| Project key | Required; at most 20 lowercase letters, digits and hyphens; unique within the vault; suggested from the name and editable |
| Inbox | Exists exactly once per vault; a normal project; not deletable |
| Column name | Required; unique within its board |
| Board | Between 2 and 8 columns |
| Task and issue title | Required; at most 200 characters |
| Due date | Optional; a date, with an optional time |
| Start date | Optional; a date, not later than the due date when both are set |
| Pomodoro estimate | Optional; a whole number of sessions, at least 1 |
| Tag and label | Compared ignoring case |
| Issue number | Assigned on first sync; unique within the project; never reused |
| Issue closing reason | *Completed* or *not planned*; set exactly when the issue is closed |
| Milestone title | Required; at most 200 characters; unique within its project, ignoring case |
| Comment | Required; at most 65,536 characters |
| View name | Required; at most 50 characters; unique within its project, ignoring case |
| Views per project | At least 1, at most 20 |
| View type | List, table, board or roadmap |
| Recurrence on a schedule | Days of the week, a day of the month, or a set interval |
| Recurrence after completion | A number of days, at least 1 |
| Note, folder, drawing and attachment names | Required; unique within their folder; none of the characters `\ / : * ? " < > |`; not a name Windows reserves (such as `CON` or `NUL`); not ending in a space or a period |
| Item size | On the hosted server, at most the plan's item size; on a self-hosted server, at most its configured limit |
| Account storage | On the hosted server, at most the plan's storage; on a self-hosted server, at most its configured limit |
| Pairing code | 8 characters, none of them look-alikes such as `0`/`O` or `1`/`l`; single use; expires like the QR code |
| Pomodoro lengths | Focus, short break and long break are positive durations; sessions before a long break is at least 1 |
| Calendar subscription address | Required; an `http` or `https` address of an iCalendar feed |

## Permissions

| Role | May |
| --- | --- |
| **Anonymous** | On a Mosaic server: register with a valid invitation, sign in, reset a password, read the public page and the privacy notice |
| **User, on a full device** | Everything in their own vault: notes, devices, projects, work items, milestones, comments, views, events, subscriptions, sessions, Trash, history, settings and the remote; on a server, their account and subscription; close their account. Nothing in any other account |
| **Agent device** | In its projects only: create and edit tasks, issues and milestones, write comments and edit or delete its own, close and reopen work items, and change views. Never delete, never create a project, never reach anything else |
| **Owner** (Scope Admin of Mosaic's scope) | Everything a User may in their own vault; send invitations to Mosaic's scope; grant and remove plans |
| **Self-hoster** | Operate the server, Heimdall and PostgreSQL, and set its limits; never read a vault |
| **Server** | Store and relay ciphertext and revisions, announce changes, serve agent devices only their projects, enforce plans, quotas and ownership, and apply verified Moneta events; never decrypt |
| **Moneta** | Take payments and decide renewals, retries, suspension, cancellation, refunds and disputes; tell the server of each change to a subscription with signed events |

## Lifecycle

- **Vault**: created on the first device, kept there → sync turned on, which creates its keys and asks for
  the passphrase → syncs through one remote → may move to another remote.
- **Account on a Mosaic server**: on the hosted server, an invitation is sent → the person registers
  through Heimdall → subscribes, or is granted a plan → syncs → the subscription ends → after 30 days
  without a new one, the server deletes the vault; closing the account deletes its server data at once.
- **Subscription**: chosen plan, monthly or yearly → active → changed at once or at the renewal, as Moneta
  times it → past due while Moneta retries, and unpaid once it suspends → cancelled, active until the end of
  the paid period → ended when Moneta reports it.
- **Device**: joins with the passphrase or a pairing, as a full or an agent device → syncs → removed by
  another full device, or signs itself out, which replaces the keys it held.
- **Task**: created in a project's first column → moves across columns → done in the last column, which
  creates the next occurrence if it repeats → may be reopened → deleted to the Trash → restored, or
  deleted permanently after 30 days.
- **Issue**: created as a draft → numbered on first sync → open, moving across columns → closed as
  completed or not planned in the last column → may be reopened → deleted to the Trash → restored, or
  deleted permanently after 30 days.
- **Milestone**: created → open → closed, with or without open issues → may be reopened → deleted to the
  Trash, clearing it from its issues → restored, or deleted permanently after 30 days.
- **Comment**: written → edited → deleted, removed at once and kept in the issue's history.
- **View**: created → its type, filters, sorting, grouping or columns changed → deleted, unless it is the
  project's last view.
- **Note, drawing, attachment, folder, project, event**: created → changed, renamed or moved → deleted to
  the Trash → restored, or deleted permanently after 30 days.
- **Pomodoro session**: started → running ⇄ paused → completed at its end time, or stopped early.
- **Calendar subscription**: added → refreshed by each device → removed.

## Prohibitions

- No remote may receive a vault passphrase, an unwrapped key or any plaintext of a user's data, and none
  may merge content.
- An agent device must never receive a key outside its projects, delete anything, or edit or delete a
  comment it did not write.
- A change without a valid signature from a device allowed to make it must never be accepted.
- A removed device must never receive a key created after its removal.
- A conflicting change must never overwrite another silently.
- An issue number must never be given out twice in a project.
- Checklist lines must never appear outside their notes.
- The Inbox must never be deleted, no board may have fewer than 2 or more than 8 columns, and no project
  may have no view.
- Nobody but the owner may send invitations or grant plans in the first release.
- Events of subscribed calendars must never be edited in Mosaic.
- No account may read or change another account's data.
- Card details must never reach Mosaic, and a paid subscription must never change without a verified Moneta
  event.
- Mosaic must never charge more than the plan the user chose.
- Mosaic must never load plugins or other outside code.
