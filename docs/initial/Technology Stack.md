# Technology Stack — Mosaic

Decided while refining the [Brainstorm](Brainstorm.md), which carries the reasons behind each choice.
Versions are pinned in the formal Technology Stack Document; where none is fixed yet, the policy is the
latest stable version at implementation time.

## Platform & Language

Mosaic's code is in two repositories with two toolchains; the specifications and the backlog are in a
third, `mosaic-docs`:

| Repository | What it is | Language and runtime |
| --- | --- | --- |
| `mosaic-ui` | The app for Android, Linux, Windows and the web | TypeScript, built with Vite and run in Tauri 2 on Android, Linux and Windows; the same build is the web version. Rust only for custom Tauri commands, Kotlin only for the Android storage plugin |
| `mosaic-api` | The sync server | C# on .NET 10, ASP.NET Core |

Package management for the app uses npm, as the owner's other Node repositories do.

## Application Type

- **`mosaic-ui`**: a cross-platform app. Tauri 2 wraps the React front end for Windows (WebView2), Linux
  (WebKitGTK) and Android (system WebView); the web version is the same build served as static files and
  installable as a progressive web app.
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
| Encryption | libsodium.js: Argon2id for keys from the vault passphrase, XChaCha20-Poly1305 for data |

## Data Storage

| Where | What | Engine |
| --- | --- | --- |
| Device, Windows and Linux | Notes, drawings and attachments | Plain files in a vault folder the user picks |
| Device, Android | Notes, drawings and attachments | Plain files in a vault folder in shared storage, through the Storage Access Framework and a small Kotlin plugin |
| Device, Windows, Linux and Android | Tasks, projects, events, subscriptions, sessions, the vault index (links, backlinks, tags, FTS5 search) and sync state | SQLite through the Tauri SQL plugin, in app storage |
| Browser | Downloaded notes and files | Origin Private File System, as a cache of the server |
| Browser | Records, index and sync state | SQLite compiled to WebAssembly, as a cache of the server |
| Server | Encrypted revisions and metadata | PostgreSQL |
| Server | Encrypted contents of notes, drawings and attachments | A storage interface, starting with a disk volume |

## Data Access

- **App**: Drizzle ORM, over the Tauri SQL plugin on Windows, Linux and Android and over SQLite in
  WebAssembly in the browser, so one schema and one set of migrations serve every platform. Files go
  through a storage interface with one implementation per platform.
- **Server**: EF Core with the PostgreSQL provider, and the owner's `ArturRios.*` libraries as Heimdall
  uses them.

## Authentication

- **Identity** is Heimdall's: registration, sign-in with a password or Google, password reset and
  authorization. Mosaic is a Heimdall scope; the server accepts Heimdall's JWTs and enforces that every
  account reaches only its own data.
- **Registration is invite-only** in the first release, through the invitation mode of Heimdall's
  registration, and only the owner, as Scope Admin of Mosaic's scope, sends invitations.
- **The vault is unlocked by a separate vault passphrase** that never leaves the device, with a recovery
  key shown once at vault creation. A new device joins with the passphrase or a QR code from an unlocked
  device.

## Testing

| Repository | Kinds of tests | Tools |
| --- | --- | --- |
| `mosaic-ui` | Unit tests for the logic (sync merges, recurrence, encryption, storage); end-to-end tests against the web build | Vitest; Playwright |
| `mosaic-api` | Unit tests per handler and domain behavior; functional tests per endpoint against a real PostgreSQL | xUnit, as in Heimdall, with Testcontainers, the owner's test helpers, Moq and Bogus |

Tests are named Given-When-Then. Both repositories keep Heimdall's coverage floor: merged line coverage at
or above 90%.

## External Dependencies

| Service | Used for |
| --- | --- |
| Heimdall | Identity, authorization and invitations; it sends its emails through Hermes |
| Calendar providers (Google, Outlook, iCloud, any iCalendar address) | Read-only calendar subscriptions, fetched by each device, and by the server's stateless pass-through for the web version |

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
