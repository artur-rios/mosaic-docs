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
- Configuration of the server, the app builds and the CLI builds, payments included.
- Logging and metrics.
- Health endpoints.
- Heimdall's scope configuration for Mosaic.
- Environments, CI, deployment, releases, self-hosting and backups.
- The accounts the Owner sets up outside the code: Mosaic's integration in Moneta, Dropbox and Microsoft.

---

## 2. Technical Foundation

### 2.1 Overview

`mosaic-api` is an ASP.NET Core solution built like Heimdall: a layered DDD and CQRS structure in which
controllers and the SignalR hub dispatch commands and queries through the mediator to handlers that return
`DataOutput`, over EF Core and PostgreSQL, with a storage interface for encrypted contents, a typed client
for Heimdall, and Moneta's billing provider. `mosaic-ui` is an npm workspace: a shared core holding the domain,
encryption, sync and remotes; the app, a Vite and React app wrapped by Tauri for Windows, Linux and Android
and served as a progressive web app; and the CLI, a Node.js program packaged as a single executable for Linux
and Windows. The core reaches storage, secure storage, notifications and its remote only through interfaces,
with one implementation per platform and one per remote. The foundation establishes both skeletons, their test
projects, their CI checks and their deployment, so each use case adds behavior without adding structure.

### 2.2 Solution Architecture

```mermaid
graph TD
    subgraph Front["mosaic-ui apps"]
        UI[App<br/>React screens and Zustand stores]
        CLI[CLI<br/>commands and JSON output]
    end

    subgraph App["mosaic-ui core"]
        FE[Features<br/>notes, projects, issues, views,<br/>history, calendar, Pomodoro]
        SY[Sync engine<br/>merge, queue, signatures]
        VK[Vault<br/>keys, envelopes, key replacement]
        RM[Remotes<br/>server, folder, Dropbox, OneDrive]
        RS[Record store<br/>Drizzle over SQLite]
        VS[Vault store<br/>files]
        SS[Secure storage]
        PL[Platform adapters<br/>Tauri plugins, Kotlin SAF plugin,<br/>OPFS and SQLite WASM on the web,<br/>Node.js for the CLI]
    end

    subgraph Server["mosaic-api"]
        WA[WebApi<br/>controllers, hub, auth, rate limits]
        CMD[Command]
        QRY[Query]
        SH[Shared]
        DOM[Domain]
        DATA[Data<br/>EF Core]
        INF[Infrastructure<br/>Heimdall client, Moneta billing provider,<br/>storage, feed fetcher, purge and subscription jobs]
    end

    DR[(Dropbox, OneDrive<br/>or a local folder)]

    UI --> FE
    CLI --> FE
    FE --> SY
    FE --> RS
    FE --> VS
    SY --> VK
    SY --> RM
    SY --> RS
    SY --> VS
    VK --> SS
    RS --> PL
    VS --> PL
    SS --> PL
    RM -->|HTTPS and SignalR| WA
    RM --> DR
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
├── packages/core/
│   ├── src/
│   │   ├── today/
│   │   ├── notes/
│   │   ├── projects/           (normal and issue projects, columns, keys)
│   │   ├── tasks/
│   │   ├── issues/             (issues, milestones, comments, numbering)
│   │   ├── views/
│   │   ├── history/
│   │   ├── calendar/
│   │   ├── pomodoro/
│   │   ├── trash/
│   │   ├── accounts/           (sign-in relay client, plans)
│   │   ├── vault/              (keys, envelopes, signatures, pairing, key replacement)
│   │   ├── sync/
│   │   ├── remotes/            (server, folder, Dropbox, OneDrive)
│   │   └── storage/            (record store and vault store interfaces, Drizzle schema, migrations)
│   └── drives/                 (optional tests against real drives)
├── apps/app/
│   ├── src/                    (shell, routing, theme, screens, stores, platform implementations)
│   ├── src-tauri/              (Tauri project, Rust commands, Android Kotlin plugin)
│   ├── e2e/                    (Playwright)
│   └── web/                    (static server image for the web version and the public page)
├── apps/cli/
│   ├── src/                    (commands, output, Node.js platform implementations)
│   └── e2e/                    (runs the built executable)
├── ci/
├── package.json                (npm workspaces)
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
| IR-07 | `mosaic-api` shall run, as hosted background jobs once a day, the Trash purge, the end of grants past their end date, the reading back from Moneta of cancelled subscriptions still not ended a day past their period, the downgrade warnings, and the deletion of vaults kept 30 days after their subscription ended. |
| IR-08 | `mosaic-api` shall serve `/healthcheck`, `/api/about` and, on the private metrics port, `/metrics` and `/internal/health` (§5). |
| IR-09 | `mosaic-api` shall build a Docker image from its Dockerfile, and ship a Docker Compose file that runs it next to Heimdall and PostgreSQL for self-hosting, with an example environment file. |
| IR-10 | `mosaic-api` shall have the test projects of the Testing Specification, a coverage gate at 90% merged line coverage, and a `yggdrasil.yml` defining the checks `test` and `docker`. |
| IR-11 | `mosaic-ui` shall be an npm workspace of the TypeScript packages of §2.3: the core, the app (Vite and React, with a Tauri project building for Windows, Linux and Android, and a web build) and the CLI. |
| IR-12 | `mosaic-ui`'s core shall reach SQLite, vault files, secure storage, notifications and its remote only through interfaces, with implementations for Tauri desktop, Tauri Android (with the Kotlin Storage Access Framework plugin), the web (OPFS and SQLite in WebAssembly) and Node.js for the CLI, and remote implementations for a Mosaic server, a folder, Dropbox and OneDrive. |
| IR-13 | `mosaic-ui` shall define its database with Drizzle and apply its migrations at start on every platform, the CLI included. |
| IR-14 | `mosaic-ui`'s web build shall be a progressive web app with a manifest and a service worker that caches the app for offline use, served by a small static server image answering `/healthz`, which also serves the public page with the features, prices, terms, refund policy and privacy notice. |
| IR-15 | `mosaic-ui` shall have Vitest with a coverage gate at 90% line coverage across the workspace, Playwright with the containerized server of the Testing Specification, the CLI's end-to-end suite against the built executable, and lint and type checks. |
| IR-16 | `mosaic-ui` shall have a `yggdrasil.yml` defining the checks `lint-and-test`, `e2e` (Playwright and the CLI's end-to-end suite), `build-web`, `cli`, `linux`, `windows` and `android`, and an optional `drives` check that runs on release branches only; the file is the Owner's to merge. |
| IR-17 | `mosaic-ui`'s release build shall attach an NSIS installer, an AppImage, a `.deb`, a signed APK and the `mosaic` executables for Linux and Windows to the Forgejo release, and publish a signed update manifest that the desktop apps check for updates. |
| IR-18 | `mosaic-ui` shall open Heimdall's password-reset and invitation links in the app on installed platforms (deep links) and on the web version's own pages. |
| IR-19 | Heimdall shall have a Mosaic scope owned by the Owner, with registration mode `InviteOnly`, Google Sign-In enabled and Mosaic's Google web and desktop client IDs in its deployment-wide `HEIMDALL_GOOGLE_CLIENT_IDS`, its password-reset and invitation link bases pointing to the web version's pages, and its email sender set to Mosaic's own address and name (Heimdall FR-SR-16), so the emails Heimdall sends Mosaic's Users come from Mosaic and never from Heimdall (Heimdall FR-SR-17), documented in `mosaic-api`'s README. Heimdall sends emails to administrators from its own sender, so the Owner's own emails, sign-in codes included, still come from Heimdall, except the Owner's password recovery, which names Mosaic's scope (Heimdall FR-PR-09) and so comes from Mosaic's sender and links to the web version's reset page. |
| IR-20 | The hosted service shall back up PostgreSQL and the storage volume daily, with a written restore procedure tested once before the first release. |
| IR-21 | Both code repositories shall have Renovate, a CHANGELOG with an `[Unreleased]` section, a CONTRIBUTING.md with the branch, pull request and release flow, a LICENSE and a README. |
| IR-22 | yggdrasil's catalog shall define a `mosaic` system with the applications `mosaic-api` (host `mosaic-api`) and `mosaic-ui` (host `mosaic`), in the development, homologation and production environments, production behind an approval; the catalog change is the Owner's to merge. |
| IR-23 | `mosaic-api` shall reach Moneta only through `ArturRios.Billing`'s `IBillingProvider`, registered by `ArturRios.Billing.Moneta`'s `AddMonetaBilling` under the `MOSAIC` prefix, and receive Moneta's events on an anonymous endpoint that has the provider verify their signature and timestamp before anything else, records each event once, and is turned off with payments. |
| IR-24 | `mosaic-api` shall run without payments unless `MOSAIC_PAYMENTS_ENABLED` is true, taking its limits from configuration, and refuse to start with payments enabled but a Moneta setting missing or malformed, or a plan missing from the price map. |
| IR-25 | `mosaic-ui`'s CLI shall build as a Node.js single executable application for Linux and Windows through one npm script, used by the `cli` check and the release build. |

### 2.5 Owner Tasks

These are the Owner's, outside the code; the foundation issue lists them so that each is done before the
use case that needs it.

- In the Owner's Moneta seller, the one Heimdall and Fortuna bill through too, create Mosaic's integration under
  *Integrations* in each Moneta environment Mosaic uses (development, homologation and production). Create its API
  key, and set its webhook endpoint to `mosaic-api`'s `POST /api/billing/events` in the same environment; Moneta
  shows the key and the signing secret in full only once, so add them to Jenkins at once as
  `MOSAIC_MONETA_API_KEY` and `MOSAIC_MONETA_WEBHOOK_SECRET`.
- In Moneta's catalogue, create Mosaic's three plans (§4.9.1 of the
  [System Requirements Document](System%20Requirements%20Document.md#491-plans)), each with a monthly and a
  yearly price carrying both its BRL and its USD amount. The seller area does not show price ids: list them with
  the integration's key through Moneta's App API, `GET /api/v1/products`, and set `MOSAIC_MONETA_PRICE_IDS` from
  them.
- Before production, run the homologation trial against Moneta's homologation environment, where Stripe is in
  test mode: a full checkout from the app, a renewal or a plan change, and a cancellation, end to end, each
  reaching `mosaic-api` as Moneta's event and showing in the app.
- In each environment, let Heimdall send from Mosaic's address (Hermes 1.2.0 and heimdall-api 8.5.0 or later):
  add it to Heimdall's client in Hermes as `HERMES_CLIENTS__<n>__SENDERS__<i>=Mosaic <mosaic@mail.techcraftsmen.dev>`,
  `<n>` being Heimdall's client and `<i>` the next free sender. Homologation's Mailgun sandbox sends only from its
  own domain, so use an address of that domain there. Then, as a Heimdall System Admin, set Mosaic's scope sender
  (`senderName` "Mosaic", `senderAddress` the same address) on the scope's email-links endpoint, or in heimdall-ui;
  Heimdall refuses an address Hermes does not list for its client (IR-19).
- Register the Dropbox app with access to its app folder only, and apply for production status once it
  reaches 50 users.
- Register the Microsoft app for OneDrive with access to its app folder only, and decide whether to have it
  verified as a publisher, which is free but needs a partner account and a domain.
- Create Dropbox and OneDrive test accounts for the optional `drives` check, and add their credentials to
  Jenkins.
- See an accountant in Brazil about declaring the income of the sales, which the Owner makes as the seller, and
  the tax regime before the first sale.

---

## 3. Configuration

`mosaic-api` reads `.env.<environment>` files and environment variables through the
`ArturRios.Util.WebApi` loader; environment variables win. Secrets come only from the host's protected
environment, never from a committed file.

| Concern | Keys | Notes |
| --- | --- | --- |
| Database | `MOSAIC_DATA_CONNECTIONSTRING` (secret), `MOSAIC_DATA_DATABASETYPE` | `PostgreSql` |
| Storage | `MOSAIC_STORAGE_PATH` | The volume holding encrypted contents |
| Heimdall | `MOSAIC_HEIMDALL_BASE_URL`, `MOSAIC_HEIMDALL_SCOPE_ID`, `MOSAIC_HEIMDALL_JWKS_URL`, `MOSAIC_HEIMDALL_TOKEN_ISSUER`, `MOSAIC_HEIMDALL_TOKEN_AUDIENCE`, `MOSAIC_HEIMDALL_CALLER_KEY` (secret, optional) | How the server reaches Heimdall and validates the tokens it relays: Heimdall signs them with ES256, so only the public keys it publishes at `/.well-known/jwks.json` verify them, and no secret is shared with it. The caller key is one of Heimdall's `HEIMDALL_TRUSTED_CALLER_KEYS`; with it, each relayed request names the end user's address, so Heimdall limits attempts per user rather than per server |
| Device sessions | `MOSAIC_AUTH_SIGNING_KEY` (secret), `MOSAIC_AUTH_SIGNING_KEY_PREVIOUS` (secret, optional), `MOSAIC_AUTH_ISSUER`, `MOSAIC_AUTH_AUDIENCE`, `MOSAIC_AUTH_ACCESS_TOKEN_SECONDS`, `MOSAIC_AUTH_RENEWAL_TOKEN_DAYS` | The previous key lets a rotation keep sessions alive |
| Limits | `MOSAIC_QUOTA_ACCOUNT_BYTES`, `MOSAIC_QUOTA_ITEM_BYTES` | Used only when payments are disabled; unset means no limit, for self-hosters. With payments, the plan's limits apply |
| Payments | `MOSAIC_PAYMENTS_ENABLED` | `false` by default; `true` only on the hosted service |
| Moneta | `MOSAIC_MONETA_BASE_URL`, `MOSAIC_MONETA_API_KEY` (secret), `MOSAIC_MONETA_WEBHOOK_SECRET` (secret), `MOSAIC_MONETA_SUCCESS_URL`, `MOSAIC_MONETA_CANCEL_URL`, `MOSAIC_MONETA_RETURN_URL` (optional) | Required when payments are enabled, all but the return address, and read by `ArturRios.Billing.Moneta` under Mosaic's prefix. The base URL is Moneta's API address in the environment: its development environment in development, its homologation environment (Stripe's test mode) in homologation, production in production; `https`, or `http` on localhost. The API key and the webhook secret (`whsec_…`) are those of Mosaic's integration in that environment. The success and cancel addresses are where Moneta's checkout sends the User after paying or leaving, and the return address is where Moneta's customer area links back to; without it, the customer area has no way back to the app. They point at the web version's static `/subscribed`, `/checkout-closed` and `/billing-done` pages, which send the User back to Mosaic whichever device opened the page |
| Plan prices | `MOSAIC_MONETA_PRICE_IDS` | The price map: each plan's code (`sync`, `syncplus`, `syncpro`) to its monthly and yearly Moneta price ids, as `plan:monthlyPriceId:yearlyPriceId` entries, comma-separated; every plan of §4.9.1 must be in it, else the server refuses to start. Mosaic uses no coupons, so `MOSAIC_MONETA_COUPON_IDS` is not set |
| Subscriptions | `MOSAIC_SUBSCRIPTION_VAULT_RETENTION_DAYS`, `MOSAIC_SUBSCRIPTION_DOWNGRADE_WARNING_DAYS` | 30, and 7 days before a renewal |
| Pairing | `MOSAIC_PAIRING_LIFETIME_SECONDS` | How long a QR code and its typed code work |
| Trash | `MOSAIC_TRASH_RETENTION_DAYS` | 30; keep it at 30, the days left the apps show in the Trash (FR-TR-02) count 30 |
| Calendar pass-through | `MOSAIC_CALENDAR_FEED_MAX_BYTES`, `MOSAIC_CALENDAR_FEED_TIMEOUT_SECONDS`, `MOSAIC_CALENDAR_FEED_TEST_HOSTS` | Bounds on each fetch: 10 MiB and 20 seconds, the installed apps' own. The test hosts skip the private-network check for the end-to-end tests' feed, honoured only in the `E2E` environment; in any other the server refuses to start. So is `MOSAIC_MONETA_TEST_API_URL`, the end-to-end tests' fake Moneta |
| Rate limits | `MOSAIC_RATE_LIMIT_*` | Per address and per target on the anonymous endpoints, Moneta's events included (`MOSAIC_RATE_LIMIT_BILLING_EVENTS_*`); per account on the calendar pass-through (`MOSAIC_RATE_LIMIT_CALENDAR_FEED_*`, 60 an hour) on checkouts (`MOSAIC_RATE_LIMIT_CHECKOUT_*`, 20 an hour) on plan changes, previews and keeps included (`MOSAIC_RATE_LIMIT_PLAN_CHANGE_*`, 30 an hour) and on customer-area links (`MOSAIC_RATE_LIMIT_PORTAL_*`, 20 an hour) |
| Web | `MOSAIC_CORS_ORIGINS` | The web version's origins |
| Logging | `MOSAIC_LOG_PATH`, `MOSAIC_LOG_RETENTION_DAYS` | |
| Metrics | `MOSAIC_METRICS_PORT` | 9464, never published |

The app's and the CLI's builds read `VITE_MOSAIC_API_URL` (the hosted server's address, which a self-hoster
overrides in the settings), `VITE_GOOGLE_CLIENT_ID`, `VITE_GOOGLE_DESKTOP_CLIENT_ID`,
`VITE_GOOGLE_DESKTOP_CLIENT_SECRET`, `VITE_DROPBOX_APP_KEY` and `VITE_MICROSOFT_CLIENT_ID` at build time; all are
public values (Google treats a desktop client's secret as one), and a build without a Google client hides
Google sign-in on that platform. Release signing keys for Android and for the
update manifest are Jenkins credentials bound only on the release build.

---

## 4. Logging & Monitoring

| Concern | Approach |
| --- | --- |
| Log format | Structured JSON through Serilog |
| Destination | Console, collected by the host's Loki, and the rolling files under `MOSAIC_LOG_PATH` |
| Levels | Information for requests and jobs, Warning for refused requests and Heimdall failures, Error for unexpected failures |
| Correlation | Each request's trace identifier in every line |
| Metrics | ASP.NET Core, HTTP client, runtime, EF Core and Npgsql meters, plus Mosaic's own: uploads, conflicts, quota refusals, refusals to agent devices, hub connections, purged items, subscriptions by plan and status, Moneta's events applied and refused (`mosaic.billing.events`); scraped by Prometheus |
| Never logged | Tokens, passwords, two-factor and recovery codes, pairing codes, envelopes, keys, signatures, encrypted contents, invitation codes, calendar addresses, request and response bodies of the Heimdall client, and Moneta's ids, API key, webhook secret and event bodies |

The app and the CLI keep a local diagnostic log of sync errors for the sync state; it never contains
decrypted content, keys or drive tokens.

---

## 5. Health & Monitoring Endpoints

### 5.1 Endpoints

| Endpoint | Purpose | Authorization |
| --- | --- | --- |
| `GET /healthcheck` (`mosaic-api`, public port) | Liveness and readiness: the database and the storage volume answer | Public |
| `GET /api/about` (`mosaic-api`) | The running version | Public |
| `GET /internal/health` (`mosaic-api`, metrics port) | Detailed health, Heimdall's and, with payments, Moneta's reachability (the `billing` check) included | Private port only |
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
| Development | Integration of `develop` | Deployed by Jenkins on every push to `develop`; hosts `mosaic-dev` and `mosaic-api-dev`; on demand, like the owner's other development environments; Heimdall's development scope; Moneta's development environment |
| Homologation | Release candidates | Deployed from `release/*`; hosts `mosaic-hml` and `mosaic-api-hml`; Heimdall's homologation scope; Moneta's homologation environment, Stripe in test mode |
| Production | The hosted service | Deployed from a release after the Owner's approval; hosts `mosaic` and `mosaic-api`; payments on with Moneta's production environment; daily backups |
| Self-hosted | Someone else's server | The Compose file, building the images from a release's source, their own Heimdall and PostgreSQL; payments off; limits off unless configured |

All hosted environments run on the owner's Application Server through yggdrasil, under its domain.

---

## 7. Build & Delivery

- **Checks.** Jenkins runs every check of each repository's `yggdrasil.yml` on every pull request and push,
  in the check's container image, and posts each as a commit status on Forgejo. `mosaic-api`: `test` (unit
  and functional suites and the coverage gate) and `docker` (the image builds). `mosaic-ui`: `lint-and-test`
  (lint, types, Vitest and its coverage gate), `e2e` (Playwright and the CLI's end-to-end suite against the
  containerized server), `build-web`, `cli` (the `mosaic` executables), and the `linux`, `windows` and
  `android` builds. The optional `drives` check runs against real test accounts on release branches only.
- **Deployment.** yggdrasil deploys `mosaic-api` and the `mosaic-ui` web image as containers on the
  Application Server: development from `develop`, homologation from `release/*`, production from the
  release after the Owner's approval. Jenkins then merges the release into `main` and tags it.
- **Releases of the installed apps.** The tag build of `mosaic-ui` signs the Android package and the update
  manifest on the release agent, and attaches the NSIS installer, the AppImage, the `.deb`, the APK, the
  `mosaic` executables for Linux and Windows and the manifest to the Forgejo release, which the mirror copies
  to GitHub. Google Play comes after the first release.
- **Self-hosting.** No image is published to a registry: as on the owner's servers, where yggdrasil builds each
  deployed image from its repository, the Compose file in `deploy/self-host/` builds `mosaic-api` from the checked-out
  release tag and Heimdall from its repository, and runs them with PostgreSQL, with payments off.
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
| App and CLI foundation | IR-11 through IR-18, IR-25 |
| Identity configuration | IR-19 |
| Payments foundation | IR-23, IR-24 |
| Operations and repository hygiene | IR-20 through IR-22 |
| Non-functional requirements realized by the platform | NFR-05, NFR-08, NFR-10, NFR-12, NFR-14, NFR-15, NFR-17, NFR-18, NFR-22, NFR-23 of the [System Requirements Document](System%20Requirements%20Document.md) |
