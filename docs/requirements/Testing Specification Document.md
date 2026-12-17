# Testing Specification Document — Mosaic

## 1. Purpose

This document defines **how a use case is tested once it has been implemented**. It is a standard for any
human or agent that builds tests for Mosaic, so that every use case in the
[Use Case Specification Document](Use%20Case%20Specification%20Document.md) receives the same shape of
testing, with the same tools, naming and structure, in both code repositories, `mosaic-api` and `mosaic-ui`.

The rule is simple:

> **After a use case is developed, tests are built for it in the same change, before it is considered
> done.** A use case without its tests is incomplete.

The tools and versions are defined in the [Technology Stack Document](Technology%20Stack%20Document.md);
when the tests run in the delivery flow is defined in the
[Development Workflow Document](Development%20Workflow%20Document.md).

## 2. Testing philosophy

1. **Behavior-driven.** Tests describe *behavior*, not implementation: what the user or the caller sees.
2. **Test at the right layer.** In `mosaic-api`, handlers, validators and domain rules are unit-tested, and
   every endpoint and hub message is tested end to end through HTTP against a real PostgreSQL. In `mosaic-ui`,
   the core's merges, recurrence, issue numbering, views, history, encryption, signatures, key replacement,
   sync and remotes, and the app's stores and components, are unit-tested; the main journeys of the web build
   are tested end to end in a browser, and the CLI's commands end to end by running the built executable.
3. **Isolation in unit tests.** Repositories are replaced by `ArturRios.Util.Test` fakes and other
   collaborators by Moq on the server; the core's record store, vault store, secure storage, clock, remotes
   and Tauri plugins are replaced by in-memory fakes behind their interfaces.
4. **Realism in functional and end-to-end tests.** The server's functional tests run the real host against
   a real PostgreSQL in a container; the app's end-to-end tests run the real web build against a real
   `mosaic-api` and PostgreSQL. Only Heimdall, Moneta, Dropbox, OneDrive and calendar providers are
   replaced, by local stand-ins that answer as the providers document, conflicts and signatures included.
5. **Encryption is asserted, not assumed.** Any test that sends data to a remote also asserts that what the
   remote stored contains none of the plaintext, and every test of an agent device asserts what it must
   not receive.
6. **Same pattern every time.** The workflow in §9 is applied identically to every use case.

## 3. What to test for each use case

| Artifact produced | Test kind | Test location |
| --- | --- | --- |
| Server command or query handler | Unit | `mosaic-api/tests/Application/ArturRios.Mosaic.Command.Tests`, `.../Application/ArturRios.Mosaic.Query.Tests` |
| Server validator | Unit | The handler's test project |
| Server domain rule (revision sequence, quota, plan limits, subscription state, trash expiry, pairing state, agent filtering) | Unit | `mosaic-api/tests/Domain/ArturRios.Mosaic.Domain.Tests` |
| Server identity relay (Heimdall client) | Unit, against a fake HTTP handler | `mosaic-api/tests/Infrastructure/ArturRios.Mosaic.Infrastructure.Tests` |
| Server billing registration (`ArturRios.Billing.Moneta` under the `MOSAIC` prefix, the price map holding every plan) | Unit | `mosaic-api/tests/Infrastructure/ArturRios.Mosaic.Infrastructure.Tests` |
| Server handling of billing events and calls (each neutral subscription state of §4.9.2 of the System Requirements Document, repeats, order, unknown references) | Unit, `IBillingProvider` mocked | The handler's test project |
| Server endpoint | Functional | `mosaic-api/tests/Presentation/ArturRios.Mosaic.WebApi.Tests` |
| Server hub message | Functional | `mosaic-api/tests/Presentation/ArturRios.Mosaic.WebApi.Tests` |
| Server scheduled job | Unit and functional | Domain and WebApi test projects |
| Core domain logic (merge, recurrence, today rules, board rules, issue rules, views, history, naming rules) | Unit | `mosaic-ui/packages/core/src/<feature>/*.test.ts` |
| Core encryption, keys, signatures and key replacement | Unit | `mosaic-ui/packages/core/src/vault/*.test.ts` |
| Core sync engine | Unit, against a fake remote | `mosaic-ui/packages/core/src/sync/*.test.ts` |
| Core remotes (server, folder, Dropbox, OneDrive) | Unit, against fake HTTP handlers and a temporary folder | `mosaic-ui/packages/core/src/remotes/*.test.ts` |
| App store (Zustand) | Unit | Beside the store, in `mosaic-ui/apps/app/src` |
| App component or screen | Component | Beside the component, `*.test.tsx` |
| App user journey | End to end | `mosaic-ui/apps/app/e2e/*.spec.ts` |
| CLI command and its JSON output | Unit, with the core faked | Beside the command, in `mosaic-ui/apps/cli/src` |
| CLI journey | End to end, running the built executable | `mosaic-ui/apps/cli/e2e/*.test.ts` |
| Real drives | Optional `drives` check, against test accounts | `mosaic-ui/packages/core/drives/*.test.ts` |

Deliberately **not** tested: plain data types with no behavior, generated migrations, the Tauri and Kotlin
glue that only forwards to a plugin (its behavior is covered through the interfaces' fakes and the platform
build checks), and third-party components' own behavior (Excalidraw's canvas, Pele's
layout). Mosaic's code around them is tested.

## 4. Test project layout

```
mosaic-api/
├── src/
│   ├── Domain/ArturRios.Mosaic.Domain
│   ├── Application/ArturRios.Mosaic.Command
│   ├── Application/ArturRios.Mosaic.Query
│   ├── Application/ArturRios.Mosaic.Shared
│   ├── Infrastructure/ArturRios.Mosaic.Data
│   ├── Infrastructure/ArturRios.Mosaic.Infrastructure
│   └── Presentation/ArturRios.Mosaic.WebApi
└── tests/
    ├── Domain/ArturRios.Mosaic.Domain.Tests
    ├── Application/ArturRios.Mosaic.Command.Tests
    ├── Application/ArturRios.Mosaic.Query.Tests
    ├── Infrastructure/ArturRios.Mosaic.Infrastructure.Tests
    └── Presentation/ArturRios.Mosaic.WebApi.Tests

mosaic-ui/
├── packages/core/
│   ├── src/
│   │   ├── projects/
│   │   │   ├── recurrence.ts
│   │   │   └── recurrence.test.ts
│   │   └── ...
│   └── drives/
│       └── dropbox.test.ts
├── apps/app/
│   ├── src/
│   └── e2e/
│       └── register-and-create-vault.spec.ts
└── apps/cli/
    ├── src/
    │   ├── commands/issue-create.ts
    │   └── commands/issue-create.test.ts
    └── e2e/
        └── issue-lifecycle.test.ts
```

A server class `X` is tested by `XTests` in the test project mirroring its project, under the same layer folder
as in Heimdall. An app module `x.ts` is tested by `x.test.ts` beside it; a component `X.tsx` by `X.test.tsx`.

## 5. Naming & structure

Every test is named with the **Given-When-Then** pattern.

Server:

```
GivenAStaleBaseRevision_WhenUploadingAnItem_ThenReturnsConflictWithTheCurrentRevision
```

App, where test names are sentences:

```ts
describe('three-way note merge', () => {
  it('given changes to different lines, when merged, then keeps both changes', () => { /* ... */ });
});
```

Every test body follows the Arrange/Act/Assert shape, marked with comments:

```csharp
[UnitFact]
public async Task GivenAnOpenTaskInTheLastColumn_WhenCompleting_ThenCreatesTheNextOccurrence()
{
    // Arrange
    var task = TaskFaker.RepeatingWeekly().Generate();

    // Act
    var result = recurrence.Complete(task, today);

    // Assert
    Assert.Equal(today.AddDays(7), result.Next.DueDate);
}
```

## 6. Unit testing standard

### 6.1 Scope of a unit test

A unit test exercises one handler, validator, domain rule, module, store or component, with every
collaborator replaced. It never reaches a database, the network, the file system, the clock or the OS
keychain directly: the clock is injected, and storage goes through the fakes.

### 6.2 Test doubles

| Collaborator | Double |
| --- | --- |
| Server repositories | `FakeRepository<T, long>` and `AsyncFakeRepository<T, long>` from `ArturRios.Util.Test` |
| Other server collaborators (validators, Heimdall client, `IBillingProvider`, storage, clock, hub) | Moq; no second mocking library |
| Server test data | Bogus `Faker<T>` |
| Core record store and vault store | In-memory implementations of the interfaces |
| Core remotes and live connection | A fake remote that records calls, replays responses and refuses stale uploads |
| Dropbox, Microsoft Graph and Moneta HTTP APIs | Fake HTTP handlers answering as the providers document |
| App secure storage, notifications, Tauri plugins | In-memory fakes behind the app's interfaces |
| App clock | An injected clock set by the test |
| Encryption | The real libsodium.js, with test parameters for Argon2id so tests stay fast |

### 6.3 Coverage per unit

For each production unit, walk this list:

- [ ] The happy path.
- [ ] Each validation failure (empty, too long, out of range, forbidden characters, duplicates).
- [ ] Each not-found case.
- [ ] Each case where the caller does not own the data.
- [ ] Each boundary: 2 and 8 board columns, 1 and 20 views, 200-character titles, 65,536-character comments,
      20-character project keys, each plan's item size and storage, 30-day trash expiry, 30-day vault
      retention, 1-year history, pairing expiry, the last day of a month in recurrence.
- [ ] For merges: no overlap, overlapping lines, one side deleted, records with different and same fields.
- [ ] For encryption: wrong passphrase, wrong recovery key, tampered ciphertext, a key from another project.
- [ ] For signatures: a missing signature, a forged one, one from a removed device, and a change an agent
      device may not make.
- [ ] For issue numbers: two devices numbering at once, and a draft created offline.
- [ ] For key replacement: an interruption at each step, and a change made by another device meanwhile.

## 7. Server functional testing standard

### 7.1 Scope

A functional test sends real HTTP requests, or connects to the SignalR hub, through `WebApiTest<TEntryPoint>`,
and asserts the response **and** the resulting database and storage state.

### 7.2 External dependencies

| Dependency | In functional tests |
| --- | --- |
| PostgreSQL | A real container through Testcontainers, one per test class, migrated at start |
| Storage volume | A temporary directory per test class, removed after it |
| Heimdall | A local fake identity endpoint started in the test host, answering Heimdall's documented contracts for registration, invitation checks, sign-in, challenges, Google sign-in, recovery and identity checks, including its error and unavailable cases |
| Calendar providers | A local HTTP endpoint serving fixed feeds, slow responses and oversized responses |
| Moneta | A local fake of Moneta's App API (`/api/v1`: products and prices, checkouts, subscriptions and their change and cancellation, customer-area session links), and events signed under Standard Webhooks with a test `whsec_` secret, including bad signatures, timestamps more than 5 minutes off, repeats and out-of-order delivery. It stands in for Moneta and the Stripe account behind it: no test reaches either |
| Time | An injected clock, so session expiry, pairing expiry, trash purge, subscription periods and vault retention are tested without waiting |

### 7.3 Coverage per entry point

For each endpoint or hub message: the main flow and every `AF-xx` of the use cases citing it, including:

- 401 without a token, with an expired token and with an ended session.
- 403 for an agent device outside its projects or deleting, and for a grant by anyone but the Owner.
- 404 for another account's device, item, key or pairing.
- 409 for a stale base revision and for a second vault.
- 413 for each plan's item limit and quota, and refusal without an active subscription.
- 429 on the anonymous endpoints.
- 503 when the fake Heimdall is unavailable or answers unexpectedly.

Every test that stores an item also asserts that the stored bytes contain none of the plaintext it was
built from.

## 8. App end-to-end testing standard

### 8.1 Scope

An end-to-end test drives the real web build in Chromium through Playwright, as the User would, across one
or two browser contexts standing for two devices.

### 8.2 External dependencies

`mosaic-api` and PostgreSQL run in containers built from the server's image, with the same fake Heimdall,
fake Moneta and fake calendar endpoint as the server's functional tests; the folder remote uses a temporary
folder, and Dropbox and OneDrive are local fakes. The tests never reach the internet. The server reaches the fake
Moneta through `MOSAIC_MONETA_TEST_API_URL`, honoured only in the `E2E` environment. The fake also stands in for
Moneta's hosted checkout and customer area: endpoints of its own, which are not Moneta's, pay a checkout,
schedule or undo a cancellation, change a plan, make a renewal fail, suspend a subscription or end it, each
sending the signed event Moneta would.

The optional `drives` check runs the core's remote tests against real Dropbox and OneDrive test accounts,
whose credentials the owner keeps in Jenkins. It runs on release branches only, and never blocks a pull
request into `develop`.

### 8.3 Coverage per journey

Each use case that has a screen gets at least one journey for its main flow; the alternative flows are
covered by the unit and component tests unless they need two devices. Journeys with two contexts cover sync,
conflict copies, device removal and key replacement, pairing and Pomodoro across devices.

The CLI's end-to-end tests run the built `mosaic` executable against the containerized server and against a
folder remote: each use case the CLI offers gets a journey for its main flow, asserting the `--json` output
and the exit status, and agent devices get journeys that assert what they are refused and never receive.
The Android, Linux and Windows builds are checked by building them in CI; there are no UI tests of the
installed apps in the first release.

## 9. Per-use-case workflow

Apply this every time:

1. List the use case's main flow and alternative flows, and the requirements it cites.
2. For each repository it touches, decide which layer tests each flow (§3).
3. Write the failing tests first, named Given-When-Then.
4. Implement until they pass.
5. Add the functional or end-to-end tests for the entry points and journeys.
6. Run the full suites of each repository touched, and the coverage gate.
7. Fix and re-run until green.

## 10. Running the suites

```bash
# mosaic-api, from the solution directory
dotnet test --filter "Category=Unit"
dotnet test --filter "Category=Functional"

# mosaic-ui, at the workspace root
npm test
npx playwright test
npm run test:cli-e2e
```

| Suite | Command |
| --- | --- |
| Server unit | `dotnet test --filter "Category=Unit"` |
| Server functional | `dotnet test --filter "Category=Functional"`, one test class at a time with `&FullyQualifiedName~<Class>` when memory is short |
| Server coverage | `dotnet test --collect:"XPlat Code Coverage"`, merged by ReportGenerator and gated at 90% line coverage |
| App unit and component | `npm test` (Vitest) |
| App coverage | `npm run coverage`, gated at 90% line coverage |
| App end to end | `npx playwright test` |
| CLI end to end | `npm run test:cli-e2e` |
| Real drives (optional) | `npm run test:drives`, with the test accounts' credentials in the environment |

Server categories are separated by the `[UnitFact]` and `[FunctionalFact]` attributes, which set the
`Category` trait. App unit and component tests live beside the code and run under Vitest; the app's end-to-end
tests live in `apps/app/e2e/` and run only under Playwright; the CLI's live in `apps/cli/e2e/` and run under
Vitest against the built executable.
