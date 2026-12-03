# Development Workflow Document — Mosaic

## 1. Purpose

This document defines **how a use case moves from backlog to merged**: the branches, the issue status
transitions, the testing gate and the pull requests. It is the standard every contributor, human or agent,
follows so that each use case in the
[Use Case Specification Document](Use%20Case%20Specification%20Document.md) is delivered the same way. It
formalizes the approved [Workflow](../initial/Workflow.md), which an implementer follows step by step.

It complements the [Testing Specification Document](Testing%20Specification%20Document.md), which defines
*how* the tests themselves are written; this document defines *when* they happen in the delivery flow.

> **One use case = one issue = one branch per repository it touches = one pull request per branch.**

Mosaic is three repositories on Forgejo, mirrored to GitHub:

| Repository | Holds |
| --- | --- |
| `artur-rios/mosaic-docs` | These specifications and the backlog: one issue per use case, the milestones, and the README that tracks them |
| `artur-rios/mosaic-api` | The sync server |
| `artur-rios/mosaic-ui` | A workspace with the shared core, the app for Android, Linux, Windows and the web, and the CLI |

Every use case has exactly one issue, in `mosaic-docs`. A use case touching both code repositories has a
branch with the same name in each, and a pull request in each, both referencing that issue
(`artur-rios/mosaic-docs#<n>`). Every use case also has a branch of the same name in `mosaic-docs`, whose
pull request marks it done in the README backlog.

## 2. Workflow at a glance

```mermaid
flowchart TD
    A["Pick a use case<br/>(issue in Todo)"] --> B["Load the specifications"]
    B --> C["Refine design and plan"]
    C --> C1{Owner approves?}
    C1 -->|Changes| C
    C1 -->|Yes| D["Create feature/uc-##-name from develop<br/>in each repository touched"]
    D --> E["Move issue → In Progress"]
    E --> F["Implement main flow and every AF"]
    F --> F1{Owner approves<br/>moving to Testing?}
    F1 -->|Changes| F
    F1 -->|Yes| G["Move issue → Testing"]
    G --> H["Write and run the tests"]
    H --> I{All pass and<br/>coverage ≥ floor?}
    I -->|No| J["Fix code or tests"]
    J --> H
    I -->|Yes| I1{Owner approves<br/>opening the PRs?}
    I1 -->|Yes| K["Open the PRs into develop<br/>(server first when the app depends on it)"]
    K --> L["Jenkins checks"]
    L --> M["Owner review"]
    M -->|Changes requested| J
    M -->|Approved| N["Owner merges and deletes the branches"]
    N --> N1{Owner approves<br/>close-out?}
    N1 -->|Yes| O["Move issue → Done and close it"]
```

## 3. Issue status lifecycle

| Order | Status | Set when |
| --- | --- | --- |
| 1 | **Todo** | The use case has not been started (default). |
| 2 | **In Progress** | The branches exist and implementation has begun; the only transition made without asking. |
| 3 | **Testing** | Implementation is finished and approved; tests are being written, run and fixed until green. |
| 4 | **Done** | Every pull request of the use case was reviewed and merged; the issue is then **closed**. |

An issue only moves **forward** during normal flow. If review requests changes, work continues on the same
branches, linked to the same issue, until the tests pass again and the pull requests are re-reviewed.

## 4. Stage gates

| Gate | Before | Who decides |
| --- | --- | --- |
| G1 | Writing any code: the design and plan are presented | Owner |
| G2 | Moving the issue to Testing: the implementation is summarized | Owner |
| G3 | Opening the pull requests: the passing results and coverage are reported | Owner |
| G4 | Merging, after review and green Jenkins checks | Owner, who also deletes the branches |
| G5 | Moving the issue to Done | Owner |

The Owner may authorize unattended transitions for a named run or range of use cases. The authorization
names the gates it replaces and the automated verification that stands in for each, and is recorded before
the run starts. It does not include merging, self-approval, closing issues or deleting branches unless it
names them. One issue per use case and one pull request per branch hold in unattended runs too.

## 5. Step-by-step

### Step 1 — Load the specifications

Read from disk the target use case and its alternative flows, the traced requirements and data model, this
document, the Testing Specification, the Technology Stack and the applicable parts of the Operations &
Infrastructure Document. Locate the use case's issue in `mosaic-docs` and confirm its scope and dependencies.

### Step 2 — Refine the design and plan

Turn the traced requirements into a design for each repository the use case touches: the server's handlers,
validators, endpoints and hub messages, following Heimdall's patterns; the core's domain, storage, sync and
encryption code; the app's stores and screens; and the CLI's commands and their JSON output. Map each
alternative flow to an error response, an on-screen message or a CLI error. Write
a step-by-step plan, sequenced test-first, naming the repository of each step. Present both at gate G1.

### Step 3 — Branch from `develop`

In each repository the use case touches, create the branch from an up-to-date `develop`:

```bash
git switch develop
git pull
git switch -c feature/uc-01-register-with-an-invitation
```

**Branch naming pattern:**

```
feature/uc-##-use-case-name
```

| Use case | Branch | Repositories |
| --- | --- | --- |
| UC-01: Register with an invitation | `feature/uc-01-register-with-an-invitation` | `mosaic-api`, `mosaic-ui`, `mosaic-docs` |
| UC-19: Write a note | `feature/uc-19-write-a-note` | `mosaic-ui`, `mosaic-docs` |
| UC-53: Purge expired Trash items | `feature/uc-53-purge-expired-trash-items` | `mosaic-api`, `mosaic-ui`, `mosaic-docs` |

A defect found after a use case is merged is fixed on `fix/<topic>` from `develop`, with its own issue.

### Step 4 — Move the issue to **In Progress**

As soon as the branches exist and work starts, set the issue's status to **In Progress**.

### Step 5 — Implement

Implement the main flow and every alternative flow, following the approved plan, the repositories' patterns
and the [Technology Stack Document](Technology%20Stack%20Document.md). All commits go on the branches. No
passphrase, unwrapped key or plaintext may reach the server or a drive, in code, logs or tests, and an agent
device never receives a key outside its projects. At gate G2, summarize what
was built in each repository; once approved, move the issue to **Testing**.

### Step 6 — Test until green

Following the [Testing Specification Document](Testing%20Specification%20Document.md):

1. Write the tests for the main flow and each applicable `AF-xx`, in each repository touched.
2. **Run the suites**:

   ```bash
   # mosaic-api, from the solution directory
   dotnet test --filter "Category=Unit"
   dotnet test --filter "Category=Functional"

   # mosaic-ui, at the workspace root
   npm test
   npx playwright test
   npm run test:cli-e2e
   ```

3. **Fix** any failure, in the implementation or the tests.
4. **Re-run** until every test passes and merged line coverage is at or above 90% in each code repository.

A use case does not leave the Testing stage until the suites are green. Report the results at gate G3.

### Step 7 — Open the pull requests

Push the branches and open a pull request into `develop` in each repository, the server's first when the app
depends on a new server contract. Each description says what changes and why, how it was tested and what the
Owner must do after merging, references the issue, and ends with the generated-by line. The `mosaic-docs`
pull request marks the use case done in the README backlog and carries any correction to the
specifications the work brought up. Jenkins runs every check of `yggdrasil.yml` and posts it as a commit
status.

### Step 8 — Review and merge

- The Owner reviews each pull request. Requested changes are made on the same branch, back to Step 6 whenever
  code changes.
- Once the checks are green and the Owner approves, the Owner **merges** with a merge commit and **deletes
  the branch**.

> Review and merge are the Owner's. An agent may prepare and push a pull request, but must not approve or
> merge it.

### Step 9 — Close the issue

After every pull request of the use case is merged, and with the Owner's go-ahead at gate G5, set the issue
to **Done** and **close** it.

## 6. Releases

Releases follow each repository's CONTRIBUTING.md: a CHANGELOG pull request into `develop`, then a
`release/x.y.z` branch and its pull request into `main`. Jenkins deploys the release to development and
homologation, waits for the Owner's approval before production, then merges and tags it. An agent may push
`release/*` and open its pull request, and never merges `main` or creates tags. A pull request that changes
`yggdrasil.yml` or a `Jenkinsfile` is merged by the Owner. Every user-visible change has a CHANGELOG entry
under `[Unreleased]`.

## 7. Definition of Done

A use case is done only when **all** of the following hold:

- [ ] Implemented on `feature/uc-##-use-case-name` branches from `develop`, one per repository touched.
- [ ] The main flow and every alternative flow from the specification are implemented.
- [ ] Tests cover the use case at the right layers in each repository, per the Testing Specification.
- [ ] The full suites pass and merged line coverage is at or above 90% in each code repository.
- [ ] The end-to-end encryption, the account ownership and the agent device rules still hold.
- [ ] Every pull request was reviewed by the Owner and merged, and its branch deleted.
- [ ] The issue is in **Done** and closed, and the README backlog shows the use case done.

## 8. References

- [Workflow](../initial/Workflow.md) — the approved operational form of this process.
- [Use Case Specification Document](Use%20Case%20Specification%20Document.md) — the use cases and their flows.
- [Testing Specification Document](Testing%20Specification%20Document.md) — how the tests are written.
- [System Requirements Document](System%20Requirements%20Document.md) — functional and non-functional requirements.
- [Technology Stack Document](Technology%20Stack%20Document.md) — technologies and versions used.
- [Operations & Infrastructure Document](Operations%20%26%20Infrastructure%20Document.md) — CI, environments and delivery.
