# Technology Stack — Mosaic

Decided while refining the [Brainstorm](Brainstorm.md), which carries the reasons behind each choice.
Versions are pinned in the formal Technology Stack Document; where none is fixed yet, the policy is the
latest stable version at implementation time.

## Platform & Language

Mosaic's code is in two repositories with two toolchains; the specifications and the backlog are in a
third, `mosaic-docs`:

| Repository | What it is | Language and runtime |
| --- | --- | --- |
| `mosaic-ui` | An npm workspace: the app for Android, Linux, Windows and the web, and the CLI, around one shared core | TypeScript. The app is built with Vite and run in Tauri 2 on Android, Linux and Windows, and the same build is the web version; Rust only for custom Tauri commands and the drives' sign-in, Kotlin only for the Android storage plugin. The CLI runs on Node.js |
| `mosaic-api` | The sync server | C# on .NET 10, ASP.NET Core |

Package management uses npm, as the owner's other Node repositories do. `mosaic-ui` is laid out as:

| Package | Holds |
| --- | --- |
| `packages/core` | Encryption and keys, the sync engine and its remotes, the merges, the domain rules (boards, recurrence, Today, issues, views) and the storage interfaces |
| `apps/app` | The React and Tauri app, and the web version |
| `apps/cli` | The `mosaic` command |

## Application Type

- **`mosaic-ui`**: a cross-platform app. Tauri 2 wraps the React front end for Windows (WebView2), Linux
  (WebKitGTK) and Android (system WebView); the web version is the same build served as static files and
  installable as a progressive web app.
- **`mosaic-ui`'s CLI**: a command-line program, `mosaic`, commands only, answering in text or in JSON
  with `--json`, shipped as a single executable for Linux and Windows.
- **`mosaic-api`**: an HTTP API with a SignalR hub for live updates, built like Heimdall: a layered DDD and
  CQRS structure with mediator-dispatched handlers returning `DataOutput`, FluentValidation, Serilog,
  health checks and OpenAPI.

App libraries:

| Concern | Choice |
| --- | --- |
| UI | React with Vite |
| App shell | Tauri 2, with its official file system, SQL, HTTP, notification and dialog plugins |
| Web app | Progressive web app with `vite-plugin-pwa` |
| Markdown editor | CodeMirror 6 (live preview and edit modes) |
| Markdown rendering | unified (remark and rehype), for read mode |
| Mermaid diagrams | Pele (`pele`), pinned and isolated behind one rendering module |
| Drawings | `@excalidraw/excalidraw` |
| Calendar | FullCalendar (`@fullcalendar/react`) |
| Calendar subscriptions | ical.js |
| Kanban | dnd-kit |
| State | Zustand |
| Live updates | `@microsoft/signalr` |
| Encryption | libsodium.js: Argon2id for keys from the vault passphrase, XChaCha20-Poly1305 for data, X25519 key pairs for devices, Ed25519 signatures on every change |
| Dropbox | The official `dropbox` SDK |
| OneDrive | Microsoft Graph, signed in with MSAL |
| CLI | Node.js, its argument parsing and keychain libraries chosen by the foundation |

## Data Storage

| Where | What | Engine |
| --- | --- | --- |
| Device, Windows and Linux | Notes, drawings and attachments | Plain files in a vault folder the user picks |
| Device, Android | Notes, drawings and attachments | Plain files in a vault folder in shared storage, through the Storage Access Framework and a small Kotlin plugin |
| Device, Windows, Linux and Android | Tasks, issues, milestones, comments, projects, views, events, subscriptions, sessions, item history, the vault index (links, backlinks, tags, FTS5 search) and sync state | SQLite through the Tauri SQL plugin, in app storage |
| Browser | Notes and files | Origin Private File System |
| Browser | Records, index and sync state | SQLite compiled to WebAssembly |
| CLI, Windows and Linux | Notes and files, records, index and sync state | A data folder of the CLI's own, with SQLite through Node.js |
| A folder on the computer, Dropbox or OneDrive | Encrypted items, key envelopes, the signed device list and the issue counters | Files in a folder the user picks, or in Mosaic's app folder on the drive |
| Server | Encrypted revisions and metadata | PostgreSQL |
| Server | Encrypted contents of notes, drawings and attachments | A storage interface, starting with a disk volume |

## Data Access

- **App and CLI**: Drizzle ORM, over the Tauri SQL plugin on Windows, Linux and Android, over SQLite in
  WebAssembly in the browser and over SQLite in Node.js in the CLI, so one schema and one set of
  migrations serve every platform. Files go
  through a storage interface with one implementation per platform.
- **Server**: EF Core with the PostgreSQL provider, and the owner's `ArturRios.*` libraries as Heimdall
  uses them.

## Authentication

- **No account is needed** on the device only, in a folder on the computer, or through a drive; a drive is
  reached with the drive's own OAuth sign-in, with PKCE and no secret, inside Mosaic's app folder.
- **On a Mosaic server, identity** is Heimdall's: registration, sign-in with a password or Google, password
  reset and authorization. Mosaic is a Heimdall scope; the server relays identity to Heimdall, issues its
  own revocable device sessions, and enforces that every account reaches only its own data, and that an
  agent device reaches only its projects.
- **Registration to the hosted server is invite-only** in the first release, through the invitation mode
  of Heimdall's registration, and only the owner, as Scope Admin of Mosaic's scope, sends invitations and
  grants plans.
- **The vault is unlocked by a separate vault passphrase** that never leaves the device, with a recovery
  key shown once. A new device joins with the passphrase, or with a QR code or an 8-character code from an
  unlocked device, which also decides whether it is a full device or an agent device.
- **Payments** are Moneta's, the owner's own billing engine on their Stripe account: hosted checkout and
  customer area, and events signed under Standard Webhooks, which `ArturRios.Billing.Moneta` verifies for the
  server through `ArturRios.Billing`'s provider contract.

## Testing

| Repository | Kinds of tests | Tools |
| --- | --- | --- |
| `mosaic-ui` | Unit tests for the core (sync and its remotes, merges, recurrence, encryption, keys, signatures, storage) and the CLI's commands; end-to-end tests against the web build and the CLI | Vitest; Playwright |
| `mosaic-api` | Unit tests per handler and domain behavior; functional tests per endpoint against a real PostgreSQL | xUnit, as in Heimdall, with Testcontainers, the owner's test helpers, Moq and Bogus |

Tests are named Given-When-Then. Both repositories keep Heimdall's coverage floor: merged line coverage at
or above 90%.

## External Dependencies

| Service | Used for |
| --- | --- |
| Heimdall | Identity, authorization and invitations; it sends its emails through Hermes |
| Calendar providers (Google, Outlook, iCloud, any iCalendar address) | Read-only calendar subscriptions, fetched by each device, and by the server's stateless pass-through for the web version |
| Moneta | Selling the hosted plans, the owner being the seller and Stripe the processor of card payments: checkout, customer area, renewals, retries, suspension, cancellation, refunds and disputes, and signed events to the server |
| Dropbox and Microsoft Graph (OneDrive) | Syncing a vault through the user's own drive, called by the devices directly |

## Deployment

- **Hosted service**: the owner's infrastructure, run by yggdrasil. Mosaic is a `mosaic` system in its
  catalog with two applications, `mosaic-api` (host `mosaic-api`) and `mosaic-ui`, the web version (host
  `mosaic`), on the Application Server's development, homologation and production environments,
  production behind an approval. Jenkins runs every check and deploys.
- **Self-hosting**: the server is published as one Docker image, with a Docker Compose file that runs it
  next to Heimdall and PostgreSQL.
- **Installed apps**: each release attaches the installers to its Forgejo release, mirrored to GitHub: an
  NSIS installer for Windows, an AppImage and a `.deb` for Linux, and an APK for Android. The desktop apps
  update themselves from a signed update manifest, as Maestro does. Google Play comes after the first
  release.
- **CLI**: each release also attaches the `mosaic` executables for Linux and Windows.
- **Public page**: the web version's host serves a public page with the features, prices, terms, refund
  policy and privacy notice before anything is sold.
