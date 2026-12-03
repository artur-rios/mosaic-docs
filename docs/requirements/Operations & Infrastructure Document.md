# Operations & Infrastructure Document — Mosaic

## 1. Introduction

### 1.1 Purpose

This document captures **cross-cutting platform concerns** for **Mosaic** that fall outside the business
domain modeled in the [Vision Document](Vision%20Document.md),
[System Requirements Document](System%20Requirements%20Document.md), and
[Use Case Specification Document](Use%20Case%20Specification%20Document.md).

These are capabilities of the *platform* rather than the domain, so they are documented here to keep the
domain documents focused while still tracking the work formally. The technologies and versions this
platform is built on are defined once in the
[Technology Stack Document](Technology%20Stack%20Document.md) and referenced from here rather than
duplicated. Every `IR-xx` requirement below is part of the foundation issue's Definition of Done.

### 1.2 Scope

- The technical foundation of both code repositories: structure, layering and the interfaces the features
  build on.
- Configuration of the server and the app builds.
- Logging and metrics.
- Health endpoints.
- Heimdall's scope configuration for Mosaic.
- Environments, CI, deployment, releases, self-hosting and backups.

---

## 2. Technical Foundation

### 2.1 Overview

`mosaic-api` is an ASP.NET Core solution built like Heimdall: a layered DDD and CQRS structure in which
controllers and the SignalR hub dispatch commands and queries through the mediator to handlers that return
`DataOutput`, over EF Core and PostgreSQL, with a storage interface for encrypted contents and a typed
client for Heimdall. `mosaic-ui` is a Vite and React app wrapped by Tauri for Windows, Linux and Android and
served as a progressive web app; its features reach storage, secure storage, notifications and the server
only through interfaces, with one implementation per platform. The foundation establishes both skeletons,
their test projects, their CI checks and their deployment, so each use case adds behavior without adding
structure.

### 2.2 Solution Architecture

```mermaid
graph TD
    subgraph App["mosaic"]
        UI[Features<br/>React screens and Zustand stores]
        SY[Sync engine<br/>merge, queue, live connection]
        VK[Vault<br/>libsodium.js]
        RS[Record store<br/>Drizzle over SQLite]
        VS[Vault store<br/>files]
        SS[Secure storage]
        PL[Platform adapters<br/>Tauri plugins, Kotlin SAF plugin,<br/>OPFS and SQLite WASM on the web]
    end

    subgraph Server["mosaic-api"]
        WA[WebApi<br/>controllers, hub, auth, rate limits]
        CMD[Command]
        QRY[Query]
        SH[Shared]
        DOM[Domain]
        DATA[Data<br/>EF Core]
        INF[Infrastructure<br/>Heimdall client, storage,<br/>feed fetcher, purge job]
    end

    UI --> SY
    UI --> RS
    UI --> VS
    SY --> VK
    SY --> RS
    SY --> VS
    VK --> SS
    RS --> PL
    VS --> PL
    SS --> PL
    SY -->|HTTPS and SignalR| WA
    WA --> CMD
    WA --> QRY
    CMD --> DOM
    QRY --> DOM
    CMD --> SH
    QRY --> SH
    CMD --> DATA
    QRY --> DATA
    CMD --> INF
    WA --> INF
```

### 2.3 Repository Layout

```
mosaic-api/
├── src/
│   ├── ArturRios.Mosaic.sln
│   ├── Directory.Build.props
│   ├── Domain/ArturRios.Mosaic.Domain
│   ├── Application/ArturRios.Mosaic.Command
│   ├── Application/ArturRios.Mosaic.Query
│   ├── Application/ArturRios.Mosaic.Shared
│   ├── Infrastructure/ArturRios.Mosaic.Data
│   ├── Infrastructure/ArturRios.Mosaic.Infrastructure
│   └── Presentation/ArturRios.Mosaic.WebApi
├── tests/                      (see the Testing Specification)
├── ci/                         (check scripts, coverage gate)
├── deploy/self-host/
│   ├── docker-compose.yml      (mosaic-api, Heimdall, PostgreSQL)
│   └── .env.example
├── Dockerfile
├── global.json
├── yggdrasil.yml
├── renovate.json
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md

mosaic-ui/
├── src/
│   ├── app/                    (shell, routing, theme)
│   ├── today/
│   ├── notes/
│   ├── diagrams/
│   ├── projects/
│   ├── tasks/
│   ├── calendar/
│   ├── pomodoro/
│   ├── trash/
│   ├── accounts/
│   ├── vault/                  (encryption, envelopes, pairing)
│   ├── sync/
│   ├── storage/                (record store and vault store interfaces, Drizzle schema, migrations)
│   └── platform/               (Tauri, Android and web implementations)
├── src-tauri/                  (Tauri project, Rust commands, Android Kotlin plugin)
├── e2e/                        (Playwright)
├── web/                        (static server image for the web version)
├── ci/
├── package.json
├── vite.config.ts
├── yggdrasil.yml
├── renovate.json
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md

mosaic-docs/
├── docs/
│   ├── initial/                (brainstorm, overview, stack, workflow, business rules)
│   └── requirements/           (the formal specifications)
└── README.md                   (roadmap and backlog)
```

### 2.4 Platform Requirements

| ID | Requirement |
| --- | --- |
| IR-01 | `mosaic-api` shall be a .NET solution with the Domain, Command, Query, Shared, Data, Infrastructure and WebApi projects of §2.3, sharing their target framework and compiler settings through `Directory.Build.props`. |
| IR-02 | `mosaic-api` shall start through `ArturRios.Util.WebApi`'s `WebApiStartup`, with controllers, Swagger in the environments that allow it, forwarded headers, CORS for the configured origins, and the SignalR hub at `/hubs/sync`. |
| IR-03 | `mosaic-api` shall apply its EF Core migrations with a `--migrate` command, and check its configuration with `--validate-configuration`, refusing to start when a required setting is missing. |
| IR-04 | `mosaic-api` shall authenticate device sessions with its own signed tokens, and reach Heimdall through one typed client that disables redirects, bounds each response's size and time, never logs bodies, and fails closed. |
| IR-05 | `mosaic-api` shall store encrypted contents through a storage interface whose first implementation writes to the configured volume path. |
| IR-06 | `mosaic-api` shall rate-limit the anonymous endpoints per address and per target, with limits from configuration. |
| IR-07 | `mosaic-api` shall run the Trash purge as a hosted background job once a day. |
| IR-08 | `mosaic-api` shall serve `/healthcheck`, `/api/about` and, on the private metrics port, `/metrics` and `/internal/health` (§5). |
| IR-09 | `mosaic-api` shall build a Docker image from its Dockerfile, and ship a Docker Compose file that runs it next to Heimdall and PostgreSQL for self-hosting, with an example environment file. |
| IR-10 | `mosaic-api` shall have the test projects of the Testing Specification, a coverage gate at 90% merged line coverage, and a `yggdrasil.yml` defining the checks `test` and `docker`. |
| IR-11 | `mosaic-ui` shall be a Vite, React and TypeScript app with a Tauri project building for Windows, Linux and Android, and a web build. |
| IR-12 | `mosaic-ui` shall reach SQLite, vault files, secure storage, notifications and the server only through interfaces, with implementations for Tauri desktop, Tauri Android (with the Kotlin Storage Access Framework plugin) and the web (OPFS and SQLite in WebAssembly). |
| IR-13 | `mosaic-ui` shall define its database with Drizzle and apply its migrations at start on every platform. |
| IR-14 | `mosaic-ui`'s web build shall be a progressive web app with a manifest and a service worker that caches the app for offline use, served by a small static server image answering `/healthz`. |
| IR-15 | `mosaic-ui` shall have Vitest with a coverage gate at 90% line coverage, Playwright with the containerized server of the Testing Specification, and lint and type checks. |
| IR-16 | `mosaic-ui` shall have a `yggdrasil.yml` defining the checks `lint-and-test`, `e2e`, `build-web`, `linux`, `windows` and `android`. |
| IR-17 | `mosaic-ui`'s release build shall attach an NSIS installer, an AppImage, a `.deb` and a signed APK to the Forgejo release, and publish a signed update manifest that the desktop apps check for updates. |
| IR-18 | `mosaic-ui` shall open Heimdall's password-reset and invitation links in the app on installed platforms (deep links) and on the web version's own pages. |
| IR-19 | Heimdall shall have a Mosaic scope owned by the Owner, with registration mode `InviteOnly`, Google Sign-In enabled, and its password-reset and invitation link bases pointing to the web version's pages, documented in `mosaic-api`'s README. |
| IR-20 | The hosted service shall back up PostgreSQL and the storage volume daily, with a written restore procedure tested once before the first release. |
| IR-21 | Both code repositories shall have Renovate, a CHANGELOG with an `[Unreleased]` section, a CONTRIBUTING.md with the branch, pull request and release flow, a LICENSE and a README. |
| IR-22 | yggdrasil's catalog shall define a `mosaic` system with the applications `mosaic-api` (host `mosaic-api`) and `mosaic-ui` (host `mosaic`), in the development, homologation and production environments, production behind an approval; the catalog change is the Owner's to merge. |

---

## 3. Configuration

`mosaic-api` reads `.env.<environment>` files and environment variables through the
`ArturRios.Util.WebApi` loader; environment variables win. Secrets come only from the host's protected
environment, never from a committed file.

| Concern | Keys | Notes |
| --- | --- | --- |
| Database | `MOSAIC_DATA_CONNECTIONSTRING` (secret), `MOSAIC_DATA_DATABASETYPE` | `PostgreSql` |
| Storage | `MOSAIC_STORAGE_PATH` | The volume holding encrypted contents |
| Heimdall | `MOSAIC_HEIMDALL_BASE_URL`, `MOSAIC_HEIMDALL_SCOPE_ID`, `MOSAIC_HEIMDALL_TOKEN_ISSUER`, `MOSAIC_HEIMDALL_TOKEN_AUDIENCE`, `MOSAIC_HEIMDALL_TOKEN_KEY` (secret) | How the server reaches Heimdall and validates the tokens it relays |
| Device sessions | `MOSAIC_AUTH_SIGNING_KEY` (secret), `MOSAIC_AUTH_SIGNING_KEY_PREVIOUS` (secret, optional), `MOSAIC_AUTH_ISSUER`, `MOSAIC_AUTH_AUDIENCE`, `MOSAIC_AUTH_ACCESS_TOKEN_SECONDS`, `MOSAIC_AUTH_RENEWAL_TOKEN_DAYS` | The previous key lets a rotation keep sessions alive |
| Limits | `MOSAIC_QUOTA_ACCOUNT_BYTES`, `MOSAIC_QUOTA_ITEM_BYTES` | 1 GB and 50 MB on the hosted service; unset means no limit, for self-hosters |
| Pairing | `MOSAIC_PAIRING_LIFETIME_SECONDS` | How long a QR code works |
| Trash | `MOSAIC_TRASH_RETENTION_DAYS` | 30 |
| Calendar pass-through | `MOSAIC_CALENDAR_FEED_MAX_BYTES`, `MOSAIC_CALENDAR_FEED_TIMEOUT_SECONDS` | Bounds on each fetch |
| Rate limits | `MOSAIC_RATE_LIMIT_*` | Per address and per target on the anonymous endpoints |
| Web | `MOSAIC_CORS_ORIGINS` | The web version's origins |
| Logging | `MOSAIC_LOG_PATH`, `MOSAIC_LOG_RETENTION_DAYS` | |
| Metrics | `MOSAIC_METRICS_PORT` | 9464, never published |

The app's builds read `VITE_MOSAIC_API_URL` (the hosted server's address, which a self-hoster overrides in
the app's settings) and `VITE_GOOGLE_CLIENT_ID` at build time. Release signing keys for Android and for the
update manifest are Jenkins credentials bound only on the release build.

---

## 4. Logging & Monitoring

| Concern | Approach |
| --- | --- |
| Log format | Structured JSON through Serilog |
| Destination | Console, collected by the host's Loki, and the rolling files under `MOSAIC_LOG_PATH` |
| Levels | Information for requests and jobs, Warning for refused requests and Heimdall failures, Error for unexpected failures |
| Correlation | Each request's trace identifier in every line |
| Metrics | ASP.NET Core, HTTP client, runtime, EF Core and Npgsql meters, plus Mosaic's own: uploads, conflicts, quota refusals, hub connections, purged items; scraped by Prometheus |
| Never logged | Tokens, passwords, two-factor and recovery codes, envelopes, encrypted contents, invitation codes, calendar addresses, request and response bodies of the Heimdall client |

The app keeps a local diagnostic log of sync errors for the sync state screen; it never contains decrypted
content.

---

## 5. Health & Monitoring Endpoints

### 5.1 Endpoints

| Endpoint | Purpose | Authorization |
| --- | --- | --- |
| `GET /healthcheck` (`mosaic-api`, public port) | Liveness and readiness: the database and the storage volume answer | Public |
| `GET /api/about` (`mosaic-api`) | The running version | Public |
| `GET /internal/health` (`mosaic-api`, metrics port) | Detailed health, Heimdall's reachability included | Private port only |
| `GET /metrics` (`mosaic-api`, metrics port) | Prometheus metrics | Private port only |
| `GET /healthz` (`mosaic-ui` web image) | The static server is up | Public |

### 5.2 Response Contract

`/healthcheck`:

```json
{
  "status": "Healthy | Unhealthy",
  "checks": { "database": "Healthy | Unhealthy", "storage": "Healthy | Unhealthy" }
}
```

`/internal/health` adds `"heimdall": "Healthy | Degraded | Unhealthy"` and each check's duration. A
failing Heimdall makes the server degraded, not unhealthy: signed-in devices keep syncing.

---

## 6. Environments

| Environment | Purpose | Differences |
| --- | --- | --- |
| Local | Development on a workstation | `mosaic-api` with a local PostgreSQL container and a fake Heimdall or a local Heimdall; the app against it with `npm run dev` or `tauri dev` |
| Development | Integration of `develop` | Deployed by Jenkins on every push to `develop`; hosts `mosaic-dev` and `mosaic-api-dev`; on demand, like the owner's other development environments; Heimdall's development scope |
| Homologation | Release candidates | Deployed from `release/*`; hosts `mosaic-hml` and `mosaic-api-hml`; Heimdall's homologation scope |
| Production | The hosted service | Deployed from a release after the Owner's approval; hosts `mosaic` and `mosaic-api`; quotas on; daily backups |
| Self-hosted | Someone else's server | The published image and Compose file, their own Heimdall and PostgreSQL; quotas off unless configured |

All hosted environments run on the owner's Application Server through yggdrasil, under its domain.

---

## 7. Build & Delivery

- **Checks.** Jenkins runs every check of each repository's `yggdrasil.yml` on every pull request and push,
  in the check's container image, and posts each as a commit status on Forgejo. `mosaic-api`: `test` (unit
  and functional suites and the coverage gate) and `docker` (the image builds). `mosaic-ui`: `lint-and-test`
  (lint, types, Vitest and its coverage gate), `e2e` (Playwright against the containerized server),
  `build-web`, and the `linux`, `windows` and `android` builds.
- **Deployment.** yggdrasil deploys `mosaic-api` and the `mosaic-ui` web image as containers on the
  Application Server: development from `develop`, homologation from `release/*`, production from the
  release after the Owner's approval. Jenkins then merges the release into `main` and tags it.
- **Releases of the installed apps.** The tag build of `mosaic-ui` signs the Android package and the update
  manifest on the release agent, and attaches the NSIS installer, the AppImage, the `.deb`, the APK and the
  manifest to the Forgejo release, which the mirror copies to GitHub. Google Play comes after the first
  release.
- **Self-hosting.** Each `mosaic-api` release publishes its Docker image; the Compose file in
  `deploy/self-host/` runs it with Heimdall and PostgreSQL.
- **Backups.** The hosted service's PostgreSQL database and storage volume are backed up daily, and the
  restore procedure is kept in `mosaic-api`'s operations documentation.
- **Branches.** `develop` and `main` are protected in all three repositories; work arrives through pull
  requests from `feature/*` and `fix/*`, as the
  [Development Workflow Document](Development%20Workflow%20Document.md) defines.

---

## 8. Traceability

| Platform capability | Requirements |
| --- | --- |
| Server foundation | IR-01 through IR-10 |
| App foundation | IR-11 through IR-18 |
| Identity configuration | IR-19 |
| Operations and repository hygiene | IR-20 through IR-22 |
| Non-functional requirements realized by the platform | NFR-05, NFR-08, NFR-10, NFR-12, NFR-14, NFR-15, NFR-17, NFR-18 of the [System Requirements Document](System%20Requirements%20Document.md) |
