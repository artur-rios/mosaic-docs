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

**Version policy.** Every dependency uses its **most recent stable version**, the first-party
`ArturRios.*` libraries included. The foundation issue pins each one to the exact version it installs and
records it here in the same pull request; a library first installed by a later use case is pinned and recorded
by that use case's pull request. From then on Renovate proposes upgrades. Packages released with
.NET itself (Entity Framework Core, its tools and providers, ASP.NET Core's packages) take the latest release
of the pinned runtime's line, `10.x` while the server runs on .NET 10, because their next major release
targets the next runtime only; so does any package whose newest release brings in the next runtime's
libraries, which the server's restore refuses. A package with no stable release takes its latest prerelease,
and says so here.

Mosaic's code is in two repositories: **`mosaic-ui`**, an npm workspace holding the shared core
(`packages/core`), the app for Android, Linux, Windows and the web (`apps/app`) and the CLI (`apps/cli`),
and **`mosaic-api`**, the sync server. The specifications live in a third, `mosaic-docs`, which has no
toolchain. Each section says which one a technology belongs to.

---

## 2. Platform & Language

| Concern | Choice | Notes |
| --- | --- | --- |
| App runtime | **Tauri 2** around the system web view | WebView2 on Windows, the system WebView on Android, WebKitGTK on Linux; the web version is the same build without the shell |
| App language | **TypeScript** | Strict mode across the app; the only language of the app's own logic |
| App native code | **Rust** (Tauri commands) and **Kotlin** (Android plugins) | Only where an official Tauri plugin does not cover a need: the OS keychain commands, Google sign-in's loopback redirect, and the Android Storage Access Framework and Google sign-in plugins |
| App build | **Vite** with **Node.js LTS** and **npm** workspaces | Node.js LTS is the toolchain the owner's machines install; npm, as in the owner's other Node repositories; one workspace for the core, the app and the CLI |
| CLI runtime | **Node.js LTS**, packaged as a **single executable application** | Built into Node.js; the `mosaic` executable for Linux and Windows needs no Node.js installed |
| Server runtime | **.NET 10** (`net10.0`): SDK `10.0.405`, ASP.NET Core runtime `10.0.16` | ASP.NET Core; the Web API uses `Microsoft.NET.Sdk.Web`, libraries `Microsoft.NET.Sdk` |
| Server language | **C# 14** | The framework default, not set explicitly; `Nullable` and `ImplicitUsings` enabled in `Directory.Build.props` |

---

## 3. Libraries

### 3.1 App (`mosaic-ui`)

| Package | Version | Used by | Role |
| --- | --- | --- | --- |
| **react**, **react-dom** | `19.3.1` | UI | Component model; Excalidraw is a React component |
| **@tauri-apps/api** and the official plugins `fs`, `sql`, `http`, `notification`, `dialog`, `deep-link` | `2.13.0`; the plugins `fs` `2.8.0`, `sql` `2.7.0`, `http` `2.10.0`, `notification` `2.8.1`, `dialog` `2.9.0`, `deep-link` `2.6.3` | Shell | Files, SQLite, HTTP, system notifications, folder pickers and the password-reset links on installed apps |
| **keyring-core** (Rust) with its stores `windows-native-keyring-store`, `dbus-secret-service-keyring-store` and `android-native-keyring-store`, behind three Tauri commands of Mosaic's own | `1.1.1`; `1.1.0`, `1.1.0`, `2.0.0` | Vault | The OS keychain (Windows Credential Manager, Linux Secret Service, Android Keystore): keeps the unlocked vault key and the device session on the device. No community plugin covered all three well, so the commands are Mosaic's; on Linux without a Secret Service the app says so rather than storing the key in plain text |
| **vite-plugin-pwa** | `2.0.0`, with workbox-window `7.4.1` | Web | Installable progressive web app with offline caching |
| **@codemirror/*** and **@lezer/*** | commands `6.11.2`, lang-markdown `6.5.3`, language `6.13.1`, state `6.7.6`, view `6.44.5`; @lezer/common `1.5.7`, highlight `1.2.5`, markdown `1.8.3` | Notes | The editor: live preview and edit mode |
| **unified**, **remark-parse**, **remark-gfm**, **remark-rehype**, **rehype-react** | unified `11.0.5`, remark-parse `11.0.0`, remark-gfm `4.0.1`, remark-rehype `11.1.2`, rehype-react `8.0.0` | Notes | Read mode rendering, with plugins for wiki links, tags, embeds and diagrams. Raw HTML is dropped, and Mosaic's own rehype plugin keeps only http(s), mailto and in-page links and loads no image from outside the vault (vault images and PDFs are drawn from the vault's bytes, an SVG and a Mermaid diagram only as an image), so no sanitizer package is needed |
| **pele** | `1.13.0` | Diagrams | Renders Mermaid syntax to SVG, synchronously, isolated behind one rendering module and loaded with the first diagram shown. Links and outside images are off, and the SVG is shown as an image with the theme's colors written in, so it runs and loads nothing |
| **@excalidraw/excalidraw** | `0.18.1` | Drawings | The drawing canvas and PNG/SVG export, loaded with the first drawing. Its fonts are served by the app, its Mermaid converter is left out, and its libraries, collaboration, AI and embedded websites are off, so it loads nothing from outside. A preview is shown as an image |
| **ical.js** | `2.2.1` | Calendar | Events' repeat rules (RRULE) and their occurrences; parses subscribed iCalendar feeds, repeating events included |
| **zustand** | `5.1.1` | State | One small store per feature |
| **drizzle-orm**, **drizzle-kit** | `0.45.4`, `0.31.11` | Storage | Schema, queries and migrations for SQLite on every platform |
| **@sqlite.org/sqlite-wasm** | `3.54.1-build1` | Web storage | SQLite in WebAssembly over the Origin Private File System |
| **@microsoft/signalr** | `11.0.0` | Sync | The live connection to `mosaic-api` |
| **libsodium-wrappers-sumo** (libsodium.js) | `0.9.0` | Core | Argon2id, XChaCha20-Poly1305, X25519 key pairs and sealed boxes to hand keys to devices, and Ed25519 signatures on every change |
| **node-diff3** | latest stable at implementation time | Sync | The line-based three-way merge of notes, reporting conflicting lines |
| **qrcode** | latest stable at implementation time | Devices | Shows the pairing QR code |
| **dropbox** (the official SDK) | latest stable at implementation time | Core | The Dropbox remote: uploads conditional on a file's revision, folder cursors and long polling, inside Mosaic's app folder |
| **@azure/msal-browser**, **@azure/msal-node** | latest stable at implementation time | App, CLI | Sign-in to OneDrive with PKCE in the browser, and with the device code flow in the CLI |
| **@microsoft/microsoft-graph-client** | latest stable at implementation time | Core | The OneDrive remote: uploads conditional on an item's version tag, and delta queries, inside Mosaic's app folder |
| **commander** | `15.1.0` | CLI | Commands, options and help text |
| **@napi-rs/keyring** | `2.1.3` | CLI | The OS keychain (Windows Credential Manager, Linux Secret Service): keeps the CLI's keys and device session; a key file readable only by its user when the user opts in. A native add-on, shipped beside the `mosaic` executable |
| **node:sqlite**, built into Node.js, through Drizzle's `sqlite-proxy` driver | Node.js LTS | CLI | The CLI's records, index and sync state, with no native add-on for the single executable to carry |
| **@tauri-apps/plugin-updater** | `2.14.1` | Shell | Checks the signed update manifest of each release and updates the Windows and Linux apps |
| **@tauri-apps/plugin-barcode-scanner** with its crate `tauri-plugin-barcode-scanner` (Android) and **jsQR** (web, Windows and Linux) | `2.5.3`; `1.4.0` | Devices | Scans the pairing QR code with the camera. On Android the plugin opens the camera (CameraX) and reads the code with the ML Kit barcode scanner of Google Play services; without them the code is typed. In the web version and the Windows and Linux apps the page opens the camera itself (`getUserMedia`) and jsQR, bundled with the app, reads the code on the device |

The calendar's views and the drag and drop of boards and the calendar are Mosaic's own, with no library: native
HTML5 drag and drop, each with a keyboard way and an announcement (UC-30, UC-33, UC-40, UC-42). A calendar library
(FullCalendar) and a drag-and-drop one (dnd-kit) were considered and are not used: the views need arrow-key movement
between days that FullCalendar lacks, and the boards' native drag already met the accessibility requirements.

### 3.2 Server (`mosaic-api`): first-party libraries (`ArturRios.*`)

Pinned at their most recent stable versions, which Heimdall also tracks.

| Package | Version | Used by | Role |
| --- | --- | --- | --- |
| **ArturRios.Util** | `2.3.2` | Command, Domain, Shared, Data | `DataOutput<T>`, HTTP helpers, cryptographically strong random text |
| **ArturRios.Util.WebApi** | `6.0.3` | WebApi | `WebApiStartup`, environment configuration, the security stack, Swagger and `ToActionResult` |
| **ArturRios.Jwt** | `1.5.1` | WebApi | Signs Mosaic's device session tokens and validates Heimdall's ES256 tokens against the keys Heimdall publishes |
| **ArturRios.Mediator** | `2.0.4` | Command, Query, WebApi | CQRS command and query dispatch |
| **ArturRios.Data.Relational.Core** | `5.0.4` | Command, Query, Domain | Entities, repositories and the EF Core context base |
| **ArturRios.Data.PostgreSql** | `4.0.4` | Data | PostgreSQL binding for the relational core |
| **ArturRios.Util.Test** | `6.1.3` | all test projects | Test attributes, `WebApiTest<TEntryPoint>`, repository fakes, `CustomAssert` |
| **ArturRios.Billing** | `0.3.0` | Command, Query, Infrastructure | The provider-neutral billing contract: `IBillingProvider`, its neutral subscription states, checkouts, events and prices with one amount per currency |
| **ArturRios.Billing.Moneta** | `0.1.0` | Infrastructure | `IBillingProvider` over Moneta's App API, registered with `AddMonetaBilling` under the `MOSAIC` prefix; verifies Moneta's Standard Webhooks signatures |

### 3.3 Server (`mosaic-api`): third-party libraries

| Package | Version | Used by | Role |
| --- | --- | --- | --- |
| **Microsoft.AspNetCore.SignalR** (in the ASP.NET Core shared framework) | `10.x` | WebApi | The live updates hub |

`mosaic-api` reaches Moneta only through `ArturRios.Billing.Moneta`, which calls Moneta's App API and checks each
event's Standard Webhooks signature with a 5-minute tolerance; past its registration, the server sees only
`IBillingProvider`.

---

## 4. Data Storage

| Concern | Choice |
| --- | --- |
| Server database | **PostgreSQL**, the only supported database: accounts, devices and their public keys, sessions, key envelopes, items with their content key, revisions, pairings, subscriptions, plan grants and applied billing events |
| Server file storage | **A storage interface over a disk volume**: the encrypted contents of revisions; other implementations (object storage) can be added behind the same interface |
| Device database | **SQLite**: projects, work items, milestones, comments, views, item history, events, subscriptions, sessions, the vault index (FTS5) and sync state, in app storage, through the Tauri SQL plugin |
| Browser database | **SQLite in WebAssembly** over the Origin Private File System |
| CLI database | **SQLite** through the Node.js driver of §3.1, in the CLI's data folder |
| Device files | **The vault folder**: plain files, through the Tauri file system plugin on Windows and Linux and the Kotlin Storage Access Framework plugin on Android; the browser's Origin Private File System on the web, and the CLI's data folder. Until the User picks a folder (UC-54), it is `Mosaic` in the user's Documents on Windows and Linux and the app's own storage on Android |
| Browser files | **The Origin Private File System**: the notes and files of the vault |
| CLI files | **The CLI's data folder**: the vault's plain files, kept by the CLI as its own copy |
| Folder and drive remotes | **Files**: encrypted items under random names, key envelopes, the signed device list and the issue counters, in a folder the user picks or in Mosaic's app folder on Dropbox or OneDrive |
| Connection configuration | `MOSAIC_DATA_CONNECTIONSTRING` and `MOSAIC_DATA_DATABASETYPE` (`PostgreSql`) through `AddDataConfigFromEnvironment<AppDbContext>("MOSAIC_DATA")`; the storage volume path through `MOSAIC_STORAGE_PATH` |

The server's functional tests run against the same PostgreSQL engine, in a container. The app's tests run
against SQLite in memory.

---

## 5. Data Access

| Concern | Choice | Version |
| --- | --- | --- |
| Server ORM | **Entity Framework Core**, code-first, with `Npgsql.EntityFrameworkCore.PostgreSQL` | `10.0.16`; Npgsql's provider `10.0.4` |
| Server migrations | `Microsoft.EntityFrameworkCore.Design` (`dotnet ef`) | `10.0.16` |
| Server naming convention | `EFCore.NamingConventions`: `snake_case`, singular | `10.0.1` |
| App ORM | **Drizzle ORM** over the Tauri SQL plugin, SQLite in WebAssembly and the CLI's Node.js driver | see §3.1 |
| App migrations | **drizzle-kit**, applied by the app at start | see §3.1 |

The server follows Heimdall's access pattern: handlers depend on the repository abstractions of
`ArturRios.Data.Relational.Core`, which the unit tests replace with `ArturRios.Util.Test` fakes. The app
reaches SQLite and files only through two interfaces, a record store and a vault store, with one
implementation per platform, the CLI included, and reaches its remote through a third, the remote interface,
with one implementation each for a Mosaic server, a folder, Dropbox and OneDrive; the features never know
where they run, and the unit tests replace all three with in-memory fakes.

---

## 6. Cross-Cutting Technologies

| Concern | Technology | Version | How it is used |
| --- | --- | --- | --- |
| Input validation (server) | **FluentValidation** | `12.2.0` | One `IValidator<TCommand>` per command, invoked in the handlers |
| Logging (server) | **Serilog** (`Serilog`, `Serilog.AspNetCore`) | `4.4.2`; `Serilog.AspNetCore` `10.0.0`, whose `11.x` brings the .NET 11 extension libraries into the .NET 10 server and fails the restore | Structured JSON logs; directory and retention from environment variables |
| Metrics (server) | **OpenTelemetry** with the Prometheus exporter | `1.22.0`; the exporter `1.22.0-beta.1`, which has no stable release | ASP.NET Core, HTTP, runtime, EF Core and Npgsql meters on the private metrics port |
| Identity | **Heimdall**, through `mosaic-api` | the deployed Heimdall | On a Mosaic server only: registration with invitations, password and Google sign-in, two-factor challenges, password recovery; `mosaic-api` relays these calls in Mosaic's scope |
| Google sign-in | **OpenID Connect** ID tokens with a nonce | — | In the browser through a redirect with `response_type=id_token`, with no Google script (NFR-19); on Linux and Windows and in the CLI through a Google Desktop client, the authorization code with PKCE in the system browser and a loopback redirect; on Android through the Credential Manager in Mosaic's own plugin, whose server client is the web client |
| Drive sign-in | **OAuth 2.0 with PKCE**, no client secret | — | Dropbox and OneDrive: in the browser directly; on installed apps in the Rust backend, through the system browser and a loopback or deep-link redirect; in the CLI through a copied code (Dropbox) or the device code flow (OneDrive) |
| Payments | **Moneta**, the Owner's own billing engine, charging cards through the Owner's Stripe account, with the Owner as the seller | Moneta's App API `/api/v1`, through `ArturRios.Billing.Moneta` (see §3.2) | Hosted checkout and customer area; prices for the plans in BRL and USD from Moneta's catalogue; events signed under Standard Webhooks to `mosaic-api`. Moneta decides renewals, retries, suspension, cancellation for non-payment, refunds and disputes |
| Device sessions | **JWT** through `ArturRios.Jwt` | see §3.2 | Short-lived access tokens and rotating renewal tokens that `mosaic-api` issues to each device after a Heimdall sign-in |
| Result / error model | `DataOutput<T>` | see §3.2 | Handlers return success, errors and data; `ToActionResult` maps it to HTTP |
| API documentation | **Swagger / OpenAPI** through `ArturRios.Util.WebApi` | see §3.2 | Generated in the environments that allow it |
| Live updates | **SignalR** | see §3.3 | `/hubs/sync`: change announcements and device sign-outs |
| End-to-end encryption | **libsodium** through libsodium.js | see §3.1 | Argon2id for keys from the passphrase and the recovery key; XChaCha20-Poly1305 for data; X25519 key pairs per device, with sealed boxes to hand them keys; Ed25519 signatures on every change and on the device list |
| Vault key formats | Mosaic's own, in the shared core | format `1` | Vault and content keys: 32 random bytes. Argon2id13 (`crypto_pwhash`) to 32 bytes with a fresh 16-byte salt per envelope, at libsodium's moderate limits (ops 3, memory 256 MiB) stored in the envelope (NFR-06); the passphrase normalized to NFC and not trimmed. Wrapped keys: `0x01` ‖ 24-byte random nonce ‖ XChaCha20-Poly1305 IETF ciphertext, with associated data `mosaic:vault-key:passphrase:1`, `mosaic:vault-key:recovery:1` or `mosaic:content-key:<kind>:<id>:1`, which binds each content key to its kind (`personal` or `project`) so a remote cannot relabel one. A key file in a folder or drive is JSON: `{format, kind, wrappedKey}`. Recovery key: 20 random bytes in Crockford base32, 8 groups of 4 joined by hyphens; read ignoring case, spaces and hyphens. Content key ids: UUIDv4 made on the device. A device refuses an envelope whose salt is not 16 bytes or whose limits fall outside 1–16 operations and 8 KiB–1 GiB |
| Item and revision formats | Mosaic's own, in the shared core | format `1` | An item's content is `0x01` ‖ 24-byte nonce ‖ XChaCha20-Poly1305 IETF ciphertext of a 4-byte big-endian header length, the UTF-8 JSON header `{kind, name}` (with `"overruledDeletion": true` added only on a change that won over another device's deletion, FR-SY-27) and the body, with associated data `mosaic:item:<item id>:<content key id>:1`. A revision is signed with the device's Ed25519 key over the UTF-8 of `mosaic:revision:1`, the item id, the base revision (or `-`), the content key id, the trashed time in epoch milliseconds (or `-`) and the hex BLAKE2b-256 of the content, each on its own line. A device refuses a revision whose number is not above the one it holds or whose base is older (a rollback) |
| Configuration (server) | `.env.<environment>` files and `MOSAIC_*` environment variables | — | Loaded by the `ArturRios.Util.WebApi` configuration loader |
| Configuration (app) | Vite environment variables at build time | — | The default server address of the hosted service, the Dropbox app key and the Microsoft client ID, all public values |

---

## 7. Testing Technologies

These are the technologies mandated for tests. **How** they are applied (naming, structure, coverage, the
per-use-case workflow) is defined in the
[Testing Specification Document](Testing%20Specification%20Document.md); this section is the canonical
list of the tools.

| Concern | Technology | Version | How it is used |
| --- | --- | --- | --- |
| Server test framework | **xUnit v3** (`xunit.v3.mtp-off`, `xunit.runner.visualstudio`) | `4.0.4`, `4.0.2` | Every server test project, run through `dotnet test` |
| Server test SDK | `Microsoft.NET.Test.Sdk` | `18.13.0` | Test host integration |
| Server coverage | `coverlet.collector` and ReportGenerator | `10.1.1`, `5.6.5` | Merged line coverage, gated at 90% |
| Server helpers and doubles | **ArturRios.Util.Test** | see §3.2 | `[UnitFact]`, `[FunctionalFact]`, `WebApiTest<TEntryPoint>`, repository fakes |
| Server mocking | **Moq** | `4.21.0` | The single mocking library for non-repository collaborators |
| Server test data | **Bogus** | `35.6.5` | `Faker<T>` for entities, commands and payloads |
| Server database in tests | **Testcontainers** (`Testcontainers.PostgreSql`) | `4.17.0`, with the `postgres:19-alpine` image | A throwaway PostgreSQL per functional test class |
| Heimdall in tests | A local fake identity endpoint and locally signed tokens | — | Stands in for Heimdall in the server's functional tests and the app's end-to-end tests |
| App unit tests | **Vitest** with `@vitest/coverage-v8` | `5.1.2` | Logic, stores and components; line coverage gated at 90% |
| App component tests | **@testing-library/react** with **jsdom** | `16.3.3`, jsdom `31.3.0` | Components rendered without a browser |
| App end-to-end tests | **Playwright** | `1.66.1`, with testcontainers `12.2.4` and the `postgres:19-alpine` image | The web build against a real `mosaic-api` and PostgreSQL in containers |
| CLI end-to-end tests | **Vitest**, running the built `mosaic` executable | see above | The CLI's commands and JSON output against the containerized server and a folder remote |
| Drives and Moneta in tests | Local fakes of the Dropbox, Microsoft Graph and Moneta HTTP APIs | — | Answer as the providers document, conflicts and signatures included; an optional `drives` check runs against real test accounts on release branches |

---

## 8. Version Summary

| Category | Package / Tool | Version |
| --- | --- | --- |
| Platform | Tauri | `2.13.1` |
| Platform | .NET | `10` (`net10.0`): SDK `10.0.405`, runtime `10.0.16` |
| Platform | Node.js | `26` LTS (`26.15.1` in CI's image) |
| Language | TypeScript | `6.0.3` (typescript-eslint `8.79.0` supports TypeScript below 6.1) |
| Language | C# | `14` (framework default) |
| Language | Rust | `1.101.0` (`rust-toolchain.toml`) |
| Language | Kotlin | `2.5.0` (Kotlin Gradle plugin; the Google identity library needs at least 2.4) |
| Android | androidx.credentials (`credentials`, `credentials-play-services-auth`) | `1.6.0` |
| Android | Google identity (`com.google.android.libraries.identity.googleid`) | `1.2.1` |
| Tauri plugin | tauri-plugin-opener (Rust API only) | `2.7.3`; opens vault files on Windows and Linux, while Android opens them through the vault plugin's own FileProvider |
| Notes | pdfjs-dist | `6.5.438`, its worker and image decoders bundled, scripting and XFA off |
| Android | androidx.core | `1.18.0`: 1.19.1 needs compileSdk 37, above the compileSdk 36 the vault plugin builds with |
| Build | Vite | `8.4.6` |
| Build | npm | bundled with Node.js LTS |
| CLI | Node.js single executable applications | Node.js `26` LTS |
| CLI | commander | `15.1.0` |
| CLI | @napi-rs/keyring | `2.1.3` |
| CLI | node:sqlite | built into Node.js `26` LTS |
| Drives | dropbox | latest stable at implementation time |
| Drives | @azure/msal-browser, @azure/msal-node, @microsoft/microsoft-graph-client | latest stable at implementation time |
| Payments | Moneta App API | `/api/v1` |
| UI | react, react-dom | `19.3.1` |
| Shell | @tauri-apps/api and official plugins, @tauri-apps/plugin-updater included | `2.13.0`; plugins as in §3.1; updater `2.14.1` |
| Shell | keyring-core and its Windows, Secret Service and Android stores | `1.1.1`, `1.1.0`, `1.1.0`, `2.0.0` |
| Web | vite-plugin-pwa | `2.0.0` |
| Notes | @codemirror/*, @lezer/* | as pinned above |
| Notes | unified, remark and rehype packages | as pinned above |
| Diagrams | pele | `1.13.0` |
| Drawings | @excalidraw/excalidraw | `0.18.1` |
| CLI drawing export | jsdom, @resvg/resvg-wasm | jsdom `31.3.0` runs Excalidraw's SVG export without a browser; resvg-wasm `2.6.2` draws the PNG from TrueType copies of Excalidraw's Latin fonts made at build time. Both live in a renderer bundle the executable holds as an asset and loads only for an export, and nothing is fetched. The CLI holds no CJK font, so CJK text is missing from its PNGs |
| Calendar | ical.js | `2.2.1` |
| State | zustand | `5.1.1` |
| App data | drizzle-orm, drizzle-kit | `0.45.4`, `0.31.11` |
| App data | @sqlite.org/sqlite-wasm | `3.54.1-build1` |
| Sync | @microsoft/signalr | `11.0.0` |
| Sync | node-diff3 | latest stable at implementation time |
| Encryption | libsodium-wrappers-sumo | `0.9.0` |
| Devices | qrcode | latest stable at implementation time |
| Devices | jsQR | `1.4.0` |
| Devices | @tauri-apps/plugin-barcode-scanner, tauri-plugin-barcode-scanner | `2.5.3` |
| First-party | ArturRios.Util | `2.3.2` |
| First-party | ArturRios.Util.WebApi | `6.0.3` |
| First-party | ArturRios.Jwt | `1.5.1` |
| First-party | ArturRios.Mediator | `2.0.4` |
| First-party | ArturRios.Data.Relational.Core | `5.0.4` |
| First-party | ArturRios.Data.PostgreSql | `4.0.4` |
| First-party | ArturRios.Util.Test | `6.1.3` |
| First-party | ArturRios.Billing | `0.3.0` |
| First-party | ArturRios.Billing.Moneta | `0.1.0` |
| Database | PostgreSQL | `19` |
| Server data | Entity Framework Core, Microsoft.EntityFrameworkCore.Design | `10.0.16` |
| Server data | Npgsql.EntityFrameworkCore.PostgreSQL | `10.0.4` |
| Server data | EFCore.NamingConventions | `10.0.1` |
| Server | Microsoft.AspNetCore.SignalR | `10.x` (shared framework) |
| Validation | FluentValidation | `12.2.0` |
| Logging | Serilog, Serilog.AspNetCore | `4.4.2`, `10.0.0` |
| Metrics | OpenTelemetry and the Prometheus exporter | `1.22.0`, `1.22.0-beta.1` |
| Server tests | xUnit v3, Microsoft.NET.Test.Sdk | `4.0.4`, `18.13.0` |
| Server tests | coverlet.collector, ReportGenerator | `10.1.1`, `5.6.5` |
| Server tests | Moq | `4.21.0` |
| Server tests | Bogus | `35.6.5` |
| Server tests | Testcontainers.PostgreSql | `4.17.0` |
| App tests | Vitest, @vitest/coverage-v8 | `5.1.2` |
| App tests | @testing-library/react, jsdom | `16.3.3`, `31.3.0` |
| App tests | Playwright | `1.66.1` |
