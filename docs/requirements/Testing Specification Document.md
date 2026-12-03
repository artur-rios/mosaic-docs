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
   merges, recurrence, encryption, sync, storage, stores and components are unit-tested, and the main
   journeys of the web build are tested end to end in a browser.
3. **Isolation in unit tests.** Repositories are replaced by `ArturRios.Util.Test` fakes and other
   collaborators by Moq on the server; the app's record store, vault store, secure storage, clock, server
   client and Tauri plugins are replaced by in-memory fakes behind their interfaces.
4. **Realism in functional and end-to-end tests.** The server's functional tests run the real host against
   a real PostgreSQL in a container; the app's end-to-end tests run the real web build against a real
   `mosaic-api` and PostgreSQL. Only Heimdall and calendar providers are replaced, by local stand-ins.
5. **Encryption is asserted, not assumed.** Any test that sends data to the server also asserts that what
   the server stored contains none of the plaintext.
6. **Same pattern every time.** The workflow in §9 is applied identically to every use case.

## 3. What to test for each use case

| Artifact produced | Test kind | Test location |
| --- | --- | --- |
| Server command or query handler | Unit | `mosaic-api/tests/ArturRios.Mosaic.Command.Tests`, `...Query.Tests` |
| Server validator | Unit | The handler's test project |
| Server domain rule (revision sequence, quota, trash expiry, pairing state) | Unit | `mosaic-api/tests/ArturRios.Mosaic.Domain.Tests` |
| Server identity relay (Heimdall client) | Unit, against a fake HTTP handler | `mosaic-api/tests/ArturRios.Mosaic.Infrastructure.Tests` |
| Server endpoint | Functional | `mosaic-api/tests/ArturRios.Mosaic.WebApi.Tests` |
| Server hub message | Functional | `mosaic-api/tests/ArturRios.Mosaic.WebApi.Tests` |
| Server scheduled job | Unit and functional | Domain and WebApi test projects |
| App domain logic (merge, recurrence, today rules, board rules, naming rules) | Unit | `mosaic-ui/src/<feature>/*.test.ts` |
| App encryption and key handling | Unit | `mosaic-ui/src/vault/*.test.ts` |
| App sync engine | Unit, against a fake server client | `mosaic-ui/src/sync/*.test.ts` |
| App store (Zustand) | Unit | Beside the store |
| App component or screen | Component | Beside the component, `*.test.tsx` |
| App user journey | End to end | `mosaic-ui/e2e/*.spec.ts` |

Deliberately **not** tested: plain data types with no behavior, generated migrations, the Tauri and Kotlin
glue that only forwards to a plugin (its behavior is covered through the interfaces' fakes and the platform
build checks), and third-party components' own behavior (Excalidraw's canvas, FullCalendar's rendering,
Pele's layout). Mosaic's code around them is tested.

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
    ├── ArturRios.Mosaic.Domain.Tests
    ├── ArturRios.Mosaic.Command.Tests
    ├── ArturRios.Mosaic.Query.Tests
    ├── ArturRios.Mosaic.Infrastructure.Tests
    └── ArturRios.Mosaic.WebApi.Tests

mosaic-ui/
├── src/
│   ├── tasks/
│   │   ├── recurrence.ts
│   │   └── recurrence.test.ts
│   └── ...
└── e2e/
    └── register-and-create-vault.spec.ts
```

A server class `X` is tested by `XTests` in the test project mirroring its project. An app module `x.ts` is
tested by `x.test.ts` beside it; a component `X.tsx` by `X.test.tsx`.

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
| Other server collaborators (validators, Heimdall client, storage, clock, hub) | Moq; no second mocking library |
| Server test data | Bogus `Faker<T>` |
| App record store and vault store | In-memory implementations of the interfaces |
| App server client and live connection | A fake that records calls and replays responses |
| App secure storage, notifications, Tauri plugins | In-memory fakes behind the app's interfaces |
| App clock | An injected clock set by the test |
| Encryption | The real libsodium.js, with test parameters for Argon2id so tests stay fast |

### 6.3 Coverage per unit

For each production unit, walk this list:

- [ ] The happy path.
- [ ] Each validation failure (empty, too long, out of range, forbidden characters, duplicates).
- [ ] Each not-found case.
- [ ] Each case where the caller does not own the data.
- [ ] Each boundary: 2 and 8 board columns, 200-character titles, 50 MB items, the quota, 30-day trash expiry,
      pairing expiry, the last day of a month in recurrence.
- [ ] For merges: no overlap, overlapping lines, one side deleted, records with different and same fields.
- [ ] For encryption: wrong passphrase, wrong recovery key, tampered ciphertext.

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
| Time | An injected clock, so session expiry, pairing expiry and trash purge are tested without waiting |

### 7.3 Coverage per entry point

For each endpoint or hub message: the main flow and every `AF-xx` of the use cases citing it, including:

- 401 without a token, with an expired token and with an ended session.
- 404 for another account's device, item or pairing.
- 409 for a stale base revision and for a second vault.
- 413 for the item limit and the quota.
- 429 on the anonymous endpoints.
- 503 when the fake Heimdall is unavailable or answers unexpectedly.

Every test that stores an item also asserts that the stored bytes contain none of the plaintext it was
built from.

## 8. App end-to-end testing standard

### 8.1 Scope

An end-to-end test drives the real web build in Chromium through Playwright, as the User would, across one
or two browser contexts standing for two devices.

### 8.2 External dependencies

`mosaic-api` and PostgreSQL run in containers built from the server's image, with the same fake Heimdall
and fake calendar endpoint as the server's functional tests. The tests never reach the internet.

### 8.3 Coverage per journey

Each use case that has a screen gets at least one journey for its main flow; the alternative flows are
covered by the unit and component tests unless they need two devices. Journeys with two contexts cover sync,
conflict copies, device sign-out, pairing and Pomodoro across devices. The Android, Linux and Windows
builds are checked by building them in CI; there are no UI tests of the installed apps in the first
release.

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

# mosaic-ui
npm test
npx playwright test
```

| Suite | Command |
| --- | --- |
| Server unit | `dotnet test --filter "Category=Unit"` |
| Server functional | `dotnet test --filter "Category=Functional"`, one test class at a time with `&FullyQualifiedName~<Class>` when memory is short |
| Server coverage | `dotnet test --collect:"XPlat Code Coverage"`, merged by ReportGenerator and gated at 90% line coverage |
| App unit and component | `npm test` (Vitest) |
| App coverage | `npm run coverage`, gated at 90% line coverage |
| App end to end | `npx playwright test` |

Server categories are separated by the `[UnitFact]` and `[FunctionalFact]` attributes, which set the
`Category` trait. App unit and component tests live beside the code and run under Vitest; end-to-end tests
live in `e2e/` and run only under Playwright.
