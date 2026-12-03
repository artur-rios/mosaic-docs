# Technology Stack Document — Mosaic

## 1. Purpose

This document is the **single source of truth for the technologies used to build Mosaic**: the runtime
platforms, languages, libraries, data storage, cross-cutting concerns and testing tools, together with the
version each is pinned to and the role it plays.

Every other document in this folder **references this document** for technical choices instead of
restating them, so that:

- The domain documents ([Vision](Vision%20Document.md),
  [System Requirements](System%20Requirements%20Document.md),
  [Use Case Specification](Use%20Case%20Specification%20Document.md)) stay focused on *what* the system does.
- The [Operations & Infrastructure Document](Operations%20%26%20Infrastructure%20Document.md) stays focused
  on the platform's structure and operations.
- The [Testing Specification Document](Testing%20Specification%20Document.md) stays focused on *how* to
  test.
- Technology versions and roles are maintained in exactly **one** place.

> **Rule:** when a technology choice changes, it changes here first. Other documents link to this one
> rather than duplicating the detail.

**Version policy.** The versions decided while refining the [Brainstorm](../initial/Brainstorm.md) are
pinned here. Every other technology is recorded as **latest stable at implementation time**: the foundation
issue pins it to the exact version it installs, updates this document in the same pull request, and from
then on Renovate proposes upgrades. Where `mosaic-api` uses a technology Heimdall also uses, it starts from
Heimdall's version.

Mosaic's code is in two repositories: **`mosaic-ui`**, the app for Android, Linux, Windows and the web,
and **`mosaic-api`**, the sync server. The specifications live in a third, `mosaic-docs`, which has no
toolchain. Each section says which one a technology belongs to.

---

## 2. Platform & Language

| Concern | Choice | Notes |
| --- | --- | --- |
| App runtime | **Tauri 2** around the system web view | WebView2 on Windows, the system WebView on Android, WebKitGTK on Linux; the web version is the same build without the shell |
| App language | **TypeScript** | Strict mode across the app; the only language of the app's own logic |
| App native code | **Rust** (Tauri commands) and **Kotlin** (Android storage plugin) | Only where an official Tauri plugin does not cover a need: the Android Storage Access Framework plugin is the one planned |
| App build | **Vite** with **Node.js LTS** and **npm** | Node.js LTS is the toolchain the owner's machines install; npm, as in the owner's other Node repositories |
| Server runtime | **.NET 10** (`net10.0`) | ASP.NET Core; the Web API uses `Microsoft.NET.Sdk.Web`, libraries `Microsoft.NET.Sdk` |
| Server language | **C# 14** | The framework default, not set explicitly; `Nullable` and `ImplicitUsings` enabled in `Directory.Build.props` |

---

## 3. Libraries

### 3.1 App (`mosaic-ui`)

| Package | Version | Used by | Role |
| --- | --- | --- | --- |
| **react**, **react-dom** | latest stable at implementation time | UI | Component model; Excalidraw is a React component |
| **@tauri-apps/api** and the official plugins `fs`, `sql`, `http`, `notification`, `dialog`, `deep-link` | `2.x`, latest stable at implementation time | Shell | Files, SQLite, HTTP, system notifications, folder pickers and the password-reset links on installed apps |
| **A Tauri plugin over the OS keychain** (Android Keystore, Windows Credential Manager, Linux Secret Service), chosen and pinned by the foundation issue | latest stable at implementation time | Vault | Keeps the unlocked vault key and the device session on the device |
| **vite-plugin-pwa** | latest stable at implementation time | Web | Installable progressive web app with offline caching |
| **@codemirror/*** | `6.x`, latest stable at implementation time | Notes | The editor: live preview and edit mode |
| **unified**, **remark-parse**, **remark-gfm**, **remark-rehype**, **rehype-react** | latest stable at implementation time | Notes | Read mode rendering, with plugins for wiki links, tags, embeds and diagrams |
| **pele** | `1.13.0` | Diagrams | Renders Mermaid syntax to SVG, synchronously, isolated behind one rendering module |
| **@excalidraw/excalidraw** | latest stable at implementation time | Drawings | The drawing canvas and PNG/SVG export |
| **@fullcalendar/react** and its day grid, time grid, list and interaction plugins | latest stable at implementation time | Calendar | Month, week, day and agenda views, drag to reschedule |
| **ical.js** | latest stable at implementation time | Calendar | Parses subscribed iCalendar feeds, repeating events included |
| **@dnd-kit/core**, **@dnd-kit/sortable** | latest stable at implementation time | Boards | Accessible drag and drop for columns and cards |
| **zustand** | latest stable at implementation time | State | One small store per feature |
| **drizzle-orm**, **drizzle-kit** | latest stable at implementation time | Storage | Schema, queries and migrations for SQLite on every platform |
| **@sqlite.org/sqlite-wasm** | latest stable at implementation time | Web storage | SQLite in WebAssembly over the Origin Private File System |
| **@microsoft/signalr** | latest stable at implementation time | Sync | The live connection to `mosaic-api` |
| **libsodium-wrappers-sumo** (libsodium.js) | latest stable at implementation time | Vault | Argon2id, XChaCha20-Poly1305 and the key exchange for QR pairing |
| **node-diff3** | latest stable at implementation time | Sync | The line-based three-way merge of notes, reporting conflicting lines |
| **qrcode** | latest stable at implementation time | Devices | Shows the pairing QR code |
| **@tauri-apps/plugin-barcode-scanner** (Android) and **jsQR** (web) | `2.x` / latest stable at implementation time | Devices | Scans the pairing QR code with the camera |

### 3.2 Server (`mosaic-api`): first-party libraries (`ArturRios.*`)

Pinned at the versions Heimdall uses.

| Package | Version | Used by | Role |
| --- | --- | --- | --- |
| **ArturRios.Util** | `2.1.0` | Command, Domain, Shared, Data | `DataOutput<T>`, HTTP helpers, cryptographically strong random text |
| **ArturRios.Util.WebApi** | `5.1.0` | WebApi | `WebApiStartup`, environment configuration, the security stack, Swagger and `ToActionResult` |
| **ArturRios.Jwt** | `1.4.0` | WebApi | Signs Mosaic's device session tokens and validates Heimdall's tokens |
| **ArturRios.Mediator** | `2.0.0` | Command, Query, WebApi | CQRS command and query dispatch |
| **ArturRios.Data.Relational.Core** | `5.0.0` | Command, Query, Domain | Entities, repositories and the EF Core context base |
| **ArturRios.Data.PostgreSql** | `3.0.2` | Data | PostgreSQL binding for the relational core |
| **ArturRios.Util.Test** | `5.0.0` | all test projects | Test attributes, `WebApiTest<TEntryPoint>`, repository fakes, `CustomAssert` |

### 3.3 Server (`mosaic-api`): third-party libraries

| Package | Version | Used by | Role |
| --- | --- | --- | --- |
| **Microsoft.AspNetCore.SignalR** (in the ASP.NET Core shared framework) | `10.x` | WebApi | The live updates hub |

---

## 4. Data Storage

| Concern | Choice |
| --- | --- |
| Server database | **PostgreSQL**, the only supported database: accounts, devices, sessions, key envelopes, items, revisions and pairings |
| Server file storage | **A storage interface over a disk volume**: the encrypted contents of revisions; other implementations (object storage) can be added behind the same interface |
| Device database | **SQLite**: tasks, projects, events, subscriptions, sessions, the vault index (FTS5) and sync state, in app storage, through the Tauri SQL plugin |
| Browser database | **SQLite in WebAssembly** over the Origin Private File System, as a cache of the server's records |
| Device files | **The vault folder**: plain files, through the Tauri file system plugin on Windows and Linux and the Kotlin Storage Access Framework plugin on Android |
| Browser files | **The Origin Private File System**, as a cache of downloaded notes and files |
| Connection configuration | `MOSAIC_DATA_CONNECTIONSTRING` and `MOSAIC_DATA_DATABASETYPE` (`PostgreSql`) through `AddDataConfigFromEnvironment<AppDbContext>("MOSAIC_DATA")`; the storage volume path through `MOSAIC_STORAGE_PATH` |

The server's functional tests run against the same PostgreSQL engine, in a container. The app's tests run
against SQLite in memory.

---

## 5. Data Access

| Concern | Choice | Version |
| --- | --- | --- |
| Server ORM | **Entity Framework Core**, code-first | `10.x`, latest stable at implementation time |
| Server migrations | `Microsoft.EntityFrameworkCore.Design` (`dotnet ef`) | latest stable `10.x` at implementation time |
| Server naming convention | `EFCore.NamingConventions`: `snake_case`, singular | latest stable `10.x` at implementation time |
| App ORM | **Drizzle ORM** over the Tauri SQL plugin and SQLite in WebAssembly | see §3.1 |
| App migrations | **drizzle-kit**, applied by the app at start | see §3.1 |

The server follows Heimdall's access pattern: handlers depend on the repository abstractions of
`ArturRios.Data.Relational.Core`, which the unit tests replace with `ArturRios.Util.Test` fakes. The app
reaches SQLite and files only through two interfaces, a record store and a vault store, with one
implementation per platform; the features never know where they run, and the unit tests replace both with
in-memory fakes.

---

## 6. Cross-Cutting Technologies

| Concern | Technology | Version | How it is used |
| --- | --- | --- | --- |
| Input validation (server) | **FluentValidation** | latest stable at implementation time | One `IValidator<TCommand>` per command, invoked in the handlers |
| Logging (server) | **Serilog** (`Serilog`, `Serilog.AspNetCore`) | latest stable at implementation time | Structured JSON logs; directory and retention from environment variables |
| Metrics (server) | **OpenTelemetry** with the Prometheus exporter | latest stable at implementation time | ASP.NET Core, HTTP, runtime, EF Core and Npgsql meters on the private metrics port |
| Identity | **Heimdall**, through `mosaic-api` | the deployed Heimdall | Registration with invitations, password and Google sign-in, two-factor challenges, password recovery; `mosaic-api` relays these calls in Mosaic's scope |
| Device sessions | **JWT** through `ArturRios.Jwt` | see §3.2 | Short-lived access tokens and rotating renewal tokens that `mosaic-api` issues to each device after a Heimdall sign-in |
| Result / error model | `DataOutput<T>` | see §3.2 | Handlers return success, errors and data; `ToActionResult` maps it to HTTP |
| API documentation | **Swagger / OpenAPI** through `ArturRios.Util.WebApi` | see §3.2 | Generated in the environments that allow it |
| Live updates | **SignalR** | see §3.3 | `/hubs/sync`: change announcements and device sign-outs |
| End-to-end encryption | **libsodium** through libsodium.js | see §3.1 | Argon2id for keys from the passphrase and the recovery key; XChaCha20-Poly1305 for data; X25519 for pairing |
| Configuration (server) | `.env.<environment>` files and `MOSAIC_*` environment variables | — | Loaded by the `ArturRios.Util.WebApi` configuration loader |
| Configuration (app) | Vite environment variables at build time | — | The default server address of the hosted service |

---

## 7. Testing Technologies

These are the technologies mandated for tests. **How** they are applied (naming, structure, coverage, the
per-use-case workflow) is defined in the
[Testing Specification Document](Testing%20Specification%20Document.md); this section is the canonical
list of the tools.

| Concern | Technology | Version | How it is used |
| --- | --- | --- | --- |
| Server test framework | **xUnit v3** (`xunit.v3.mtp-off`, `xunit.runner.visualstudio`) | latest stable at implementation time | Every server test project, run through `dotnet test` |
| Server test SDK | `Microsoft.NET.Test.Sdk` | latest stable at implementation time | Test host integration |
| Server coverage | `coverlet.collector` and ReportGenerator | latest stable at implementation time | Merged line coverage, gated at 90% |
| Server helpers and doubles | **ArturRios.Util.Test** | see §3.2 | `[UnitFact]`, `[FunctionalFact]`, `WebApiTest<TEntryPoint>`, repository fakes |
| Server mocking | **Moq** | latest stable at implementation time | The single mocking library for non-repository collaborators |
| Server test data | **Bogus** | latest stable at implementation time | `Faker<T>` for entities, commands and payloads |
| Server database in tests | **Testcontainers** (`Testcontainers.PostgreSql`) | latest stable at implementation time | A throwaway PostgreSQL per functional test class |
| Heimdall in tests | A local fake identity endpoint and locally signed tokens | — | Stands in for Heimdall in the server's functional tests and the app's end-to-end tests |
| App unit tests | **Vitest** with `@vitest/coverage-v8` | latest stable at implementation time | Logic, stores and components; line coverage gated at 90% |
| App component tests | **@testing-library/react** with **jsdom** | latest stable at implementation time | Components rendered without a browser |
| App end-to-end tests | **Playwright** | latest stable at implementation time | The web build against a real `mosaic-api` and PostgreSQL in containers |

---

## 8. Version Summary

| Category | Package / Tool | Version |
| --- | --- | --- |
| Platform | Tauri | `2.x` |
| Platform | .NET | `10` (`net10.0`) |
| Platform | Node.js | LTS |
| Language | TypeScript | latest stable at implementation time |
| Language | C# | `14` (framework default) |
| Language | Rust | stable, as Tauri 2 requires |
| Language | Kotlin | as Tauri 2's Android template requires |
| Build | Vite | latest stable at implementation time |
| Build | npm | bundled with Node.js LTS |
| UI | react, react-dom | latest stable at implementation time |
| Shell | @tauri-apps/api and official plugins | `2.x` |
| Shell | Tauri OS keychain plugin | latest stable at implementation time |
| Web | vite-plugin-pwa | latest stable at implementation time |
| Notes | @codemirror/* | `6.x` |
| Notes | unified, remark and rehype packages | latest stable at implementation time |
| Diagrams | pele | `1.13.0` |
| Drawings | @excalidraw/excalidraw | latest stable at implementation time |
| Calendar | @fullcalendar/react and plugins | latest stable at implementation time |
| Calendar | ical.js | latest stable at implementation time |
| Boards | @dnd-kit/core, @dnd-kit/sortable | latest stable at implementation time |
| State | zustand | latest stable at implementation time |
| App data | drizzle-orm, drizzle-kit | latest stable at implementation time |
| App data | @sqlite.org/sqlite-wasm | latest stable at implementation time |
| Sync | @microsoft/signalr | latest stable at implementation time |
| Sync | node-diff3 | latest stable at implementation time |
| Encryption | libsodium-wrappers-sumo | latest stable at implementation time |
| Devices | qrcode, jsQR | latest stable at implementation time |
| Devices | @tauri-apps/plugin-barcode-scanner | `2.x` |
| First-party | ArturRios.Util | `2.1.0` |
| First-party | ArturRios.Util.WebApi | `5.1.0` |
| First-party | ArturRios.Jwt | `1.4.0` |
| First-party | ArturRios.Mediator | `2.0.0` |
| First-party | ArturRios.Data.Relational.Core | `5.0.0` |
| First-party | ArturRios.Data.PostgreSql | `3.0.2` |
| First-party | ArturRios.Util.Test | `5.0.0` |
| Database | PostgreSQL | latest stable at implementation time |
| Server data | Entity Framework Core, Microsoft.EntityFrameworkCore.Design | latest stable `10.x` |
| Server data | EFCore.NamingConventions | latest stable `10.x` |
| Server | Microsoft.AspNetCore.SignalR | `10.x` (shared framework) |
| Validation | FluentValidation | latest stable at implementation time |
| Logging | Serilog, Serilog.AspNetCore | latest stable at implementation time |
| Metrics | OpenTelemetry and the Prometheus exporter | latest stable at implementation time |
| Server tests | xUnit v3, Microsoft.NET.Test.Sdk | latest stable at implementation time |
| Server tests | coverlet.collector, ReportGenerator | latest stable at implementation time |
| Server tests | Moq | latest stable at implementation time |
| Server tests | Bogus | latest stable at implementation time |
| Server tests | Testcontainers.PostgreSql | latest stable at implementation time |
| App tests | Vitest, @vitest/coverage-v8 | latest stable at implementation time |
| App tests | @testing-library/react, jsdom | latest stable at implementation time |
| App tests | Playwright | latest stable at implementation time |
