# Use Case Specification Document — Mosaic

## 1. Introduction

### 1.1 Purpose

This document specifies the use cases for **Mosaic**. Each use case describes actor interactions,
preconditions, postconditions, main flows, and alternative and exception flows, and cites the requirements
of the [System Requirements Document](System%20Requirements%20Document.md) it implements.

Every `{id}` in these flows is a public identifier: an item's UUID generated on the device, or the
server's public UUID of an account, device or pairing
([identifier strategy](System%20Requirements%20Document.md#40-identifier-strategy)). Most use cases run on
the device over the vault's own data and reach the remote only through sync (UC-15).

**The app and the CLI.** Every use case covers both. Where a flow says "the app", the CLI offers the same
operation as a command (FR-CL-02), unless the use case says otherwise; the CLI's commands are designed in
each use case's design step, with their JSON output. Where a use case's actors include the Agent device,
an agent device may run it through the CLI in its own projects, within the limits of FR-CL-12.

### 1.2 Actors

| Actor | Description |
| --- | --- |
| **Visitor** | A person who is not signed in to a Mosaic server: may read the public page and the privacy notice, register with an invitation, sign in and recover a password |
| **User** | A person using Mosaic on one of their full devices, with or without a Mosaic account; a Subscriber and the Owner are Users too |
| **Agent device** | A CLI device paired for an agent such as Claude, holding only the keys of the projects it was given |
| **Other device** | Another device of the same vault, receiving changes and able to approve a pairing |
| **Owner** | The Scope Admin of Mosaic's scope, who grants plans on the hosted server |
| **Moneta** | The Owner's own billing engine, which takes card payments through the Owner's Stripe account, decides renewals, retries, suspension, cancellation, refunds and disputes, and sends signed events to the server |
| **Drive** | Dropbox or OneDrive, holding the encrypted vault in Mosaic's app folder |
| **Heimdall** | The identity service, which `mosaic-api` calls for registration, sign-in, challenges, recovery and identity checks |
| **Calendar provider** | A service publishing an iCalendar feed the User subscribed to |
| **Other app** | An editor, file manager or backup tool changing files in the vault folder |
| **Scheduler** | The server's daily jobs: purging expired Trash items, ending grants past their end, reading back from Moneta the cancelled subscriptions still not ended past their period, and deleting the vaults of ended subscriptions |

### 1.3 Use Case Overview

```mermaid
graph LR
    subgraph Actors
        V(("Visitor"))
        U(("User"))
        AG(("Agent device"))
        OD(("Other device"))
        H(("Heimdall"))
        CP(("Calendar provider"))
        OA(("Other app"))
        S(("Scheduler"))
        OW(("Owner"))
        MO(("Moneta"))
        DR(("Drive"))
    end

    subgraph "Accounts and Identity"
        UC01[UC-01: Register with an invitation]
        UC02[UC-02: Sign in with a password]
        UC03[UC-03: Sign in with Google]
        UC04[UC-04: Reset a forgotten password]
        UC05[UC-05: Renew a device session]
        UC06[UC-06: Sign out]
        UC07[UC-07: View the account]
        UC08[UC-08: Close the account]
    end

    subgraph "Vault and Devices"
        UC09[UC-09: Create the vault's keys]
        UC10[UC-10: Unlock the vault on a device]
        UC11[UC-11: Pair a device]
        UC12[UC-12: Change the vault passphrase]
        UC13[UC-13: Recover the vault]
        UC14[UC-14: Manage devices]
    end

    subgraph "Sync"
        UC15[UC-15: Sync changes]
        UC16[UC-16: Resolve a conflict copy]
        UC17[UC-17: Pick up outside changes]
    end

    subgraph "Notes and Diagrams"
        UC18[UC-18: Create a note]
        UC19[UC-19: Write a note]
        UC20[UC-20: Organize the vault]
        UC21[UC-21: Link notes]
        UC22[UC-22: Search the vault]
        UC23[UC-23: Add an attachment]
        UC24[UC-24: Pin a note]
        UC25[UC-25: Write a Mermaid diagram]
        UC26[UC-26: Make a drawing]
        UC27[UC-27: Export a diagram or drawing]
    end

    subgraph "Projects and Tasks"
        UC28[UC-28: Create a project]
        UC29[UC-29: Rename a project]
        UC30[UC-30: Manage board columns]
        UC31[UC-31: Delete a project]
        UC32[UC-32: Create a task]
        UC33[UC-33: Edit a task]
        UC34[UC-34: Move a work item across columns]
        UC35[UC-35: Make a task repeat]
        UC36[UC-36: Complete a task]
        UC37[UC-37: Turn a checklist line into a work item]
    end

    subgraph "Today and Calendar"
        UC38[UC-38: View the Today dashboard]
        UC39[UC-39: Plan a work item for today]
        UC40[UC-40: Browse the calendar]
        UC41[UC-41: Manage an event]
        UC42[UC-42: Reschedule a work item on the calendar]
        UC43[UC-43: Subscribe to a calendar]
        UC44[UC-44: Remove a subscription]
    end

    subgraph "Pomodoro"
        UC45[UC-45: Start a session]
        UC46[UC-46: Pause, resume or stop a session]
        UC47[UC-47: Finish a session]
        UC48[UC-48: Review focus history]
        UC49[UC-49: Adjust Pomodoro settings]
    end

    subgraph "Trash"
        UC50[UC-50: Delete to the Trash]
        UC51[UC-51: Restore from the Trash]
        UC52[UC-52: Delete permanently]
        UC53[UC-53: Purge expired Trash items]
    end

    subgraph "Remotes, Keys and Agents"
        UC54[UC-54: Choose where to keep the data]
        UC55[UC-55: Move the vault to another remote]
        UC56[UC-56: Sync through a folder on the computer]
        UC57[UC-57: Sync through Dropbox]
        UC58[UC-58: Sync through OneDrive]
        UC59[UC-59: Replace keys after removing a device]
        UC60[UC-60: Change an agent device's projects]
    end

    subgraph "Issue Projects, Views and History"
        UC61[UC-61: Create an issue]
        UC62[UC-62: Edit an issue]
        UC63[UC-63: Close or reopen an issue]
        UC64[UC-64: Comment on an issue]
        UC65[UC-65: Manage milestones]
        UC66[UC-66: Manage a project's views]
        UC67[UC-67: Work in a table]
        UC68[UC-68: Plan on the roadmap]
        UC69[UC-69: Review and undo an item's history]
    end

    subgraph "Command-Line Interface"
        UC70[UC-70: Set up the CLI]
    end

    subgraph "Paid Hosting"
        UC71[UC-71: Read the plans and policies]
        UC72[UC-72: Subscribe to a plan]
        UC73[UC-73: Change the plan]
        UC74[UC-74: Manage billing in Moneta's customer area]
        UC75[UC-75: Apply a Moneta event]
        UC76[UC-76: End a subscription]
        UC77[UC-77: Grant or remove a plan]
    end

    V --> UC01
    H --> UC01
    V --> UC02
    H --> UC02
    V --> UC03
    H --> UC03
    V --> UC04
    H --> UC04
    U --> UC05
    H --> UC05
    U --> UC06
    H --> UC06
    U --> UC07
    U --> UC08
    H --> UC08
    U --> UC09
    U --> UC10
    U --> UC11
    OD --> UC11
    U --> UC12
    U --> UC13
    U --> UC14
    OD --> UC14
    U --> UC15
    OD --> UC15
    U --> UC16
    OA --> UC17
    U --> UC17
    U --> UC18
    U --> UC19
    U --> UC20
    U --> UC21
    U --> UC22
    U --> UC23
    U --> UC24
    U --> UC25
    U --> UC26
    U --> UC27
    U --> UC28
    U --> UC29
    U --> UC30
    U --> UC31
    U --> UC32
    AG --> UC32
    U --> UC33
    AG --> UC33
    U --> UC34
    AG --> UC34
    U --> UC35
    U --> UC36
    AG --> UC36
    U --> UC37
    U --> UC38
    U --> UC39
    U --> UC40
    U --> UC41
    U --> UC42
    U --> UC43
    CP --> UC43
    U --> UC44
    U --> UC45
    OD --> UC45
    U --> UC46
    OD --> UC46
    U --> UC47
    OD --> UC47
    U --> UC48
    U --> UC49
    U --> UC50
    U --> UC51
    U --> UC52
    S --> UC53
    OD --> UC53
    U --> UC54
    U --> UC55
    OD --> UC55
    U --> UC56
    OD --> UC56
    U --> UC57
    DR --> UC57
    OD --> UC57
    U --> UC58
    DR --> UC58
    OD --> UC58
    U --> UC59
    OD --> UC59
    U --> UC60
    OD --> UC60
    U --> UC61
    AG --> UC61
    U --> UC62
    AG --> UC62
    U --> UC63
    AG --> UC63
    U --> UC64
    AG --> UC64
    U --> UC65
    AG --> UC65
    U --> UC66
    AG --> UC66
    U --> UC67
    U --> UC68
    U --> UC69
    U --> UC70
    AG --> UC70
    OD --> UC70
    V --> UC71
    U --> UC71
    U --> UC72
    MO --> UC72
    U --> UC73
    MO --> UC73
    U --> UC74
    MO --> UC74
    MO --> UC75
    S --> UC75
    S --> UC76
    U --> UC76
    OW --> UC77
```

---

## 2. Use Case Specifications

### 2.1 Accounts and Identity

---

### UC-01: Register with an invitation

| Field | Value |
| --- | --- |
| **ID** | UC-01 |
| **Name** | Register with an invitation |
| **Actors** | Visitor, Heimdall |
| **Description** | A person invited by the Owner creates their identity in Mosaic's scope and signs in their first device |
| **Preconditions** | The Visitor holds an invitation code for Mosaic's scope, from the link in Heimdall's invitation email |
| **Postconditions** | A Heimdall User exists in Mosaic's scope, a Mosaic account is linked to it, the device is registered and holds a device session, and the app continues to UC-09 or UC-10 |
| **Requirements** | FR-AC-01, FR-AC-02, FR-AC-08, FR-AC-09, FR-AC-16, FR-AC-17 |

**Main Flow**

1. The Visitor opens the invitation link; the app shows the registration form with the code filled in and
   the privacy notice.
2. The app asks the server to check the code; the server relays the check to Heimdall and reports it valid.
3. The Visitor enters a name, an email and a password, accepts the privacy notice, and submits.
4. The server relays the registration to Heimdall in Mosaic's scope; Heimdall creates the User.
5. The server signs the identity in through Heimdall, creates the Mosaic account, registers the device with
   its name, platform and public keys, and returns a device session.
6. The app stores the device session in secure storage and continues to vault creation (UC-09).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The code is invalid, used, revoked or expired | The app says the invitation cannot be used and offers no form |
| AF-02 | A required field is missing or the password does not meet Heimdall's rules | The app shows the field errors Heimdall's rules produce, in Mosaic's words; nothing is created |
| AF-03 | The email already has an identity in Mosaic's scope | The app says to sign in instead (UC-02); nothing is created |
| AF-04 | Heimdall is unavailable or answers unexpectedly | The server answers 503; the app says registration is unavailable and to try later |
| AF-05 | Too many attempts from the address | The server answers 429; the app asks to wait |
| AF-06 | The Visitor does not accept the privacy notice | The form cannot be submitted |

---

### UC-02: Sign in with a password

| Field | Value |
| --- | --- |
| **ID** | UC-02 |
| **Name** | Sign in with a password |
| **Actors** | Visitor, Heimdall |
| **Description** | A registered person signs a device in with their email and password, completing a two-factor challenge when Heimdall asks for one |
| **Preconditions** | The person has a Heimdall identity in Mosaic's scope with a password, as a User; the Owner signs in as Scope Admin with UC-77 |
| **Postconditions** | The device is registered and holds a device session; a Mosaic account exists for the identity |
| **Requirements** | FR-AC-03, FR-AC-04, FR-AC-08, FR-AC-09, FR-AC-17 |

**Main Flow**

1. The Visitor enters an email and a password.
2. The server relays the sign-in to Heimdall in Mosaic's scope; Heimdall authenticates the identity.
3. The server creates the Mosaic account if the identity has none, registers the device and returns a
   device session.
4. The app stores the device session and continues to UC-10 if the account has a vault, or UC-09 if not.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Heimdall returns a two-factor challenge | The app asks for the code from the authenticator app or email, or a recovery code; the server relays it to Heimdall and, on success, continues at step 3. The Visitor may ask to resend the email code |
| AF-02 | The email or password is wrong | The app says the credentials are wrong, without saying which |
| AF-03 | Heimdall has locked the identity after repeated failures | Heimdall answers as for wrong credentials, so the lockout cannot be told apart (Heimdall FR-AU-09, FR-AU-12): the app says the credentials or the code are wrong, as AF-02 and AF-05 |
| AF-04 | The identity belongs to another scope | The app says the credentials are wrong |
| AF-05 | The challenge code is wrong or the challenge expired | The app says so; an expired challenge returns to step 1 |
| AF-06 | Heimdall is unavailable or answers unexpectedly | The server answers 503; the app says sign-in is unavailable |
| AF-07 | Too many attempts, from the address or relayed from Heimdall | The server answers 429 with `Retry-After`; the app asks to wait that long |

---

### UC-03: Sign in with Google

| Field | Value |
| --- | --- |
| **ID** | UC-03 |
| **Name** | Sign in with Google |
| **Actors** | Visitor, Heimdall |
| **Description** | A person signs in, or registers with an invitation, through Google Sign-In |
| **Preconditions** | Google Sign-In is enabled for Mosaic's scope in Heimdall |
| **Postconditions** | The device is registered and holds a device session; a Mosaic account exists for the identity |
| **Requirements** | FR-AC-05, FR-AC-08, FR-AC-09, FR-AC-17 |

**Main Flow**

1. The Visitor chooses to continue with Google; the app obtains a fresh Google ID token bound to a nonce,
   which Heimdall accepts once: in the browser through a redirect to Google and back to `/sign-in/google`, on Linux and Windows and in the
   CLI (`mosaic sign-in --google`) through the system browser and a loopback redirect, and on Android through
   the Credential Manager.
2. The app sends the token and its nonce to the server, with the invitation code when it came through an
   invitation link.
3. The server relays it to Heimdall in Mosaic's scope; Heimdall signs in the Google User, creating it on
   first use with the invitation.
4. The server creates the Mosaic account if needed, registers the device and returns a device session.
5. The app continues to UC-10 or UC-09.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The Google account has no identity in the scope and no valid invitation came with it | The app says Mosaic is invite-only for now |
| AF-02 | The Google token is invalid or expired | The app asks to try again |
| AF-03 | The Visitor cancels the Google prompt | The app returns to the sign-in screen |
| AF-04 | Heimdall is unavailable or answers unexpectedly, or Google Sign-In is disabled for the scope | The server answers 503 |
| AF-05 | The Google account's email already has a password identity in the scope | The app says to sign in with the password instead (UC-02) |
| AF-06 | Google has not verified the account's email | The app says to verify the email with Google first |
| AF-07 | The build has no Google client for the platform | The app does not offer Google; the CLI's `--google` fails saying so |
| AF-08 | Too many attempts for the Google account | The server answers 429 with `Retry-After`; the app asks to wait |

---

### UC-04: Reset a forgotten password

| Field | Value |
| --- | --- |
| **ID** | UC-04 |
| **Name** | Reset a forgotten password |
| **Actors** | Visitor, Heimdall |
| **Description** | A person who forgot their Heimdall password sets a new one through an emailed link |
| **Preconditions** | Mosaic's scope has its password-reset link set to the app's reset page; the identity is a User of the scope, or the Owner, whose recovery names Mosaic's scope as its Scope Admin's (Heimdall FR-PR-09, UC-77) |
| **Postconditions** | The identity has a new password; the vault and its passphrase are untouched |
| **Requirements** | FR-AC-06, FR-AC-07, FR-AC-17 |

**Main Flow**

1. The Visitor asks to reset their password and enters their email: in the app from the sign-in screen
   (`/forgot-password`), in the CLI with `mosaic forgot-password`.
2. The server relays the request to Heimdall and answers the same whether or not the address is registered.
3. Heimdall emails a reset link; the Visitor opens it, and the app's reset page (`/reset-password`) asks for a
   new password, or passes the link to `mosaic reset-password --token`.
4. The server relays the token and the new password to Heimdall, which sets the password.
5. The app says the password changed and that the vault passphrase did not, and offers to sign in.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The token is invalid, used or expired | The app says the link no longer works and offers to request another |
| AF-02 | The new password does not meet Heimdall's rules | The app shows why |
| AF-03 | Heimdall is unavailable | The server answers 503 |
| AF-04 | Too many requests, from the address, for the email or relayed from Heimdall | The server answers 429 with `Retry-After`; the app asks to wait |

---

### UC-05: Renew a device session

| Field | Value |
| --- | --- |
| **ID** | UC-05 |
| **Name** | Renew a device session |
| **Actors** | User, Heimdall |
| **Description** | A signed-in device keeps working without signing in again, while Heimdall still reports the identity active |
| **Preconditions** | The device holds a renewal token; its access token is expired or about to expire |
| **Postconditions** | The device holds a new access token and a new renewal token; the previous renewal token no longer works |
| **Requirements** | FR-AC-10, FR-AC-11, FR-AC-12 |

**Main Flow**

1. The app sends its renewal token to the server.
2. The server finds the device session, checks the token's hash and expiry, and asks Heimdall whether the
   identity is still an active User or Scope Admin of Mosaic's scope.
3. The server issues a new access token and renewal token, invalidates the used one, and updates the
   device's last activity.
4. The app replaces the stored tokens and retries the request that needed them.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The renewal token is unknown, already used or expired | The server answers 401 and ends the session; the app asks to sign in again |
| AF-02 | Heimdall reports the identity deleted, outside the scope, with another role or with its processing restricted | The server ends the device session and answers 401 |
| AF-03 | Heimdall is unavailable | The server answers 503 without ending the session; the app keeps working offline and retries |
| AF-04 | A protected request arrives with a missing, expired or ended access token | The server answers 401 |

> **Step 2 waits on Heimdall.** Heimdall cannot yet tell another service whether an identity is still active:
> it has no refresh tokens, its person tokens last an hour, and an application token cannot look up people.
> Until Heimdall offers an identity-status endpoint for applications, and Mosaic holds an application
> credential for it, the server renews without asking Heimdall, behind an interface that AF-02 and AF-03 are
> built and tested against. A session then lasts until its renewal tokens expire, or until the device signs out
> or is removed.

---

### UC-06: Sign out

| Field | Value |
| --- | --- |
| **ID** | UC-06 |
| **Name** | Sign out |
| **Actors** | User, Heimdall |
| **Description** | The User signs the current device out |
| **Preconditions** | The device is signed in |
| **Postconditions** | The device session is ended; the device holds no tokens, no device keys and no vault key; the vault folder of an installed app is left in place |
| **Requirements** | FR-AC-13 |

**Main Flow**

1. The User chooses to sign out; the app warns about changes not yet uploaded, if any.
2. The server ends the device session and, for a Google identity, relays the sign-out to Heimdall.
3. The app removes the tokens and the vault key from secure storage, and in the browser the cached vault.
4. The app shows the sign-in screen.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Changes are waiting to upload and the User cancels | Nothing is signed out |
| AF-02 | The device is offline | The app removes its local secrets; the server session expires with its renewal token, or is ended from another device (UC-14) |

> **The Google sign-out is not relayed yet.** Heimdall's Google sign-out takes the Google User's own Heimdall
> token, which lasts an hour and which Mosaic does not keep, and it revokes nothing. The server calls it behind
> an interface that does nothing until Heimdall offers a sign-out Mosaic can call with its own credential.
> The CLI signs out with `mosaic sign-out`, and asks before discarding changes not yet uploaded (`--yes`).

---

### UC-07: View the account

| Field | Value |
| --- | --- |
| **ID** | UC-07 |
| **Name** | View the account |
| **Actors** | User |
| **Description** | The User sees their identity details, their plan, their storage use and the privacy notice |
| **Preconditions** | The device is signed in |
| **Postconditions** | None |
| **Requirements** | FR-AC-14, FR-AC-16 |

**Main Flow**

1. The User opens the account screen.
2. The server returns the identity's name and email, as last copied from Heimdall at sign-in, the account's
   creation date, the plan and its renewal date on the hosted server, and the stored bytes and quota. A
   self-hosted server shows no plan, and no quota limit unless `MOSAIC_QUOTA_ACCOUNT_BYTES` is set; the hosted
   server shows "no plan yet" until the account subscribes. The CLI shows them with `mosaic account`.
3. The app shows them, with links to the privacy notice, the devices (UC-14), the passphrase (UC-12) and
   account closure (UC-08).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The device is offline | The app shows the details it last received for the signed-in account, kept on the device without secrets until it signs out, and says they may be out of date |
| AF-03 | The device is an agent device | The server answers 403; agent devices cannot read the account |
| AF-02 | The access token is rejected | The app renews the session (UC-05) and retries |

---

### UC-08: Close the account

| Field | Value |
| --- | --- |
| **ID** | UC-08 |
| **Name** | Close the account |
| **Actors** | User, Heimdall |
| **Description** | The User deletes everything Mosaic's server stores for them |
| **Preconditions** | The device is signed in and online |
| **Postconditions** | The account, with its name and email, and its items, revisions, envelopes, content keys, devices, sessions and pairings are deleted from the server, and its paid subscription is cancelled in Moneta at once; vault folders on devices stay as plain files; the Heimdall identity is not deleted |
| **Requirements** | FR-AC-15, FR-AC-17 |

**Main Flow**

1. The User asks to close the account; the app explains what is deleted and what stays on devices.
2. The User re-authenticates with their password (and challenge) or Google, and confirms.
3. The server verifies the re-authentication through Heimdall's sign-in, as UC-02 and UC-03 do: the password
   against the email it last copied, or a fresh Google token; the identity Heimdall answers for must be the
   account's own. A subject-rights-only token, which Heimdall gives an identity whose processing is restricted,
   is accepted here and nowhere else, so a restricted person can still erase their data.
4. The server cancels the account's paid subscription in Moneta at once, deletes every record and stored content
   of the account in one operation, and closes the live connections of its devices.
5. Every device of the account, on its next contact, removes its secrets and shows the sign-in screen.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The re-authentication fails | Nothing is deleted; the app says why |
| AF-02 | The User cancels | Nothing is deleted |
| AF-03 | Heimdall is unavailable | The server answers 503; nothing is deleted |
| AF-04 | The device is offline | The app says closing needs a connection |
| AF-05 | The re-authentication is another identity's, or the account has no email copied yet | The server answers 403, or 409 asking to sign in again; nothing is deleted |
| AF-06 | The device is an agent device | The server answers 403; nothing is deleted |
| AF-07 | Moneta cannot be reached to cancel the paid subscription | Nothing is deleted; the app says to try again |

> Every table that belongs to an account cascades from it, and a model test fails when a new one does not; the
> stored content of later use cases is erased through an extension point after the deletion commits. When Moneta
> cannot be reached to cancel the paid subscription, nothing is deleted and the closure can be retried; Moneta
> refusing a cancellation counts as cancelled when it reports the subscription already cancelled. An ended
> session, whatever ended it, removes the device's keys and cached details on its next contact. The CLI closes
> with `mosaic account close`.

---

### 2.2 Vault and Devices

---

### UC-09: Create the vault's keys

| Field | Value |
| --- | --- |
| **ID** | UC-09 |
| **Name** | Create the vault's keys |
| **Actors** | User |
| **Description** | When sync is first turned on for a vault, the User chooses a vault passphrase and saves the recovery key, and the vault's keys are created and stored in the remote |
| **Preconditions** | The vault has a remote (UC-54) that holds no keys yet: a signed-in server account without a vault, or an empty folder or drive |
| **Postconditions** | The remote holds both envelopes and the content keys wrapped by the vault key; the device holds the vault key and every content key; the vault's existing data is encrypted and uploaded |
| **Requirements** | FR-VK-01, FR-VK-02, FR-VK-03, FR-VK-04, FR-VK-05, FR-VK-08, FR-VK-13, FR-VK-14, FR-VK-15, FR-VK-16 |

**Main Flow**

1. The User chooses a vault passphrase and enters it twice; the app says that losing both the passphrase and
   the recovery key makes the vault unrecoverable.
2. The app creates a random vault key, a personal content key and a content key for each project, derives a
   key from the passphrase with Argon2id and wraps the vault key with it.
3. The app generates a recovery key, wraps the vault key with it too, shows the recovery key once with the
   same warning, and asks the User to confirm they saved it.
4. The app wraps each content key with the vault key and stores the envelopes and the wrapped content keys
   in the remote: through the server, which keeps them per account, or as files in the folder or drive.
5. The app keeps the vault key and the content keys in secure storage.
6. Sync (UC-15) encrypts each item with its content key, naming the key, and uploads the vault.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The two passphrase entries differ, or the passphrase is empty | The app asks again |
| AF-02 | The User does not confirm saving the recovery key | The app does not continue; the vault stays on the device, unencrypted |
| AF-03 | The remote already holds keys (another device created them meanwhile) | The server refuses with 409, or the app finds the envelope files; the app continues to UC-10 |
| AF-04 | The vault's data exceeds the remote's quota | Sync reports the quota error (UC-15 AF-04); the keys exist and the data stays local |
| AF-05 | The device is offline | The app says turning on sync needs a connection |

> The vault's keys are created in the app, never in the CLI: the CLI joins a vault (UC-70, FR-CL-06), and
> `mosaic sign-in` on an account without a vault says to create it in the app. The keys are wrapped on the
> device before anything is stored, and keys never count toward the quota. When the device cannot keep the
> keys in its secure storage after storing them, it continues to UC-10 as in AF-03.
---

### UC-10: Unlock the vault on a device

| Field | Value |
| --- | --- |
| **ID** | UC-10 |
| **Name** | Unlock the vault on a device |
| **Actors** | User |
| **Description** | On a device connected to a remote that already holds the vault, the User enters the vault passphrase once and the device joins as a full device |
| **Preconditions** | The device is connected to the vault's remote (signed in to the server, or connected to the folder or drive); it has no vault key |
| **Postconditions** | The device holds its own key pairs, the vault key and every content key in secure storage, is on the vault's device list, and syncs the vault |
| **Requirements** | FR-VK-06, FR-VK-07, FR-VK-08, FR-VK-14, FR-VK-17, FR-DV-07 |

**Main Flow**

1. The vault folder was chosen when the remote was (UC-54 step 2); the CLI uses its own data folder.
2. The app fetches the envelopes and the User enters the vault passphrase.
3. The app derives the key with the envelope's salt and parameters and unwraps the vault key, on the device,
   and then the content keys.
4. The app keeps the vault key and the content keys in secure storage, next to the device's encryption and
   signing key pairs, which it created when it signed in.
5. With a server, the device's public keys were registered at sign-in; in a folder or drive, the app adds
   the device to the signed device list, signing it with its own key.
6. Sync (UC-15) downloads the vault.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The passphrase is wrong (unwrapping fails) | The app says so and offers the recovery key (UC-13) |
| AF-02 | The User prefers to pair from another device | The app offers UC-11 |
| AF-03 | The chosen folder already holds files | The app merges them into the vault through sync, as new items or conflict copies |
| AF-04 | The device is offline | The app says unlocking needs a connection the first time |

> The CLI unlocks with `mosaic vault unlock`, reading the passphrase without echo or from standard input. A
> device refuses an envelope whose salt or Argon2id limits fall outside the bounds it accepts, so a hostile
> remote cannot make it derive with huge limits. The personal content key is the one whose kind is `Personal`.
---

### UC-11: Pair a device

| Field | Value |
| --- | --- |
| **ID** | UC-11 |
| **Name** | Pair a device |
| **Actors** | User, Other device |
| **Description** | A new device joins the vault, as a full device or as an agent device limited to chosen projects, by scanning a QR code or typing a code shown on an unlocked full device, with no password or passphrase typed |
| **Preconditions** | The Other device is an unlocked full device; the new device can reach the vault's remote |
| **Postconditions** | The new device holds its key pairs and the keys sealed to it (the vault key, or the chosen projects' content keys) and, with a server, a device session; the pairing is used and can no longer be used again |
| **Requirements** | FR-VK-08, FR-VK-09, FR-VK-10, FR-VK-18, FR-AC-09, FR-DV-05, FR-DV-08, FR-RM-06 |

**Main Flow**

1. On the Other device, the User chooses to add a device and picks its kind: a full device, or an agent
   device and the projects it gets.
2. The remote opens a pairing; the Other device shows a QR code with the pairing identifier and a one-time
   secret, and an 8-character code without look-alike characters.
3. The new device scans the QR code, or the User types the code (the CLI's only way); it creates its key
   pairs and sends its public keys, its name, platform and client with the secret or the code.
4. The Other device shows the new device's name, kind and key fingerprint, the new device shows the same
   fingerprint, and the Other device asks the User to approve only if the two match.
5. The Other device seals the vault key, or the chosen projects' content keys, to the new device's
   encryption key and sends them with the approval.
6. The new device claims the pairing; with a server, the server registers it with its kind and projects
   and returns a device session; in a folder or drive, the Other device adds it to the signed device list.
7. The new device opens the keys sealed to it, stores them in secure storage, and continues as in UC-10
   step 1 and step 6.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The pairing expired before it was claimed | The remote refuses; both devices say to start again |
| AF-02 | The secret or code is wrong | The remote refuses without saying whether the pairing exists |
| AF-03 | The User declines on the Other device | The pairing is closed; the new device says it was declined |
| AF-04 | A second device tries to request an already requested pairing | The remote refuses |
| AF-05 | The new device has no camera | The User types the code instead |
| AF-06 | An agent device is paired through a folder or drive | The Other device warns that it can reach every file of Mosaic's folder there, though it can decrypt only its projects, before showing the code |
| AF-07 | An agent device is chosen with no project | The app asks for at least one project |
| AF-08 | The fingerprints differ | The User declines; the remote may have substituted the new device's keys |

> The fingerprint, shown as the "security code", is 4 space-separated groups of 4 Crockford base32 characters:
> the first 80 bits of a BLAKE2b hash of `mosaic:device-fingerprint:1` and the new device's two public keys, so a remote that substitutes them cannot receive the vault key unnoticed. Only the Mosaic CLI
> can be an agent device. In the CLI, `mosaic pair --code` joins and `mosaic device add` adds a device, asking
> for approval at a terminal. The app scans the QR code with the device's camera: on Android through Tauri's
> barcode scanner, in the web version and the Windows and Linux apps through the browser's or the web view's
> camera, read on the device. A scan joins with the pairing identifier and the secret the QR code holds, never
> the code; a QR code that is not a pairing's is refused, and scanned again. Where there is no camera, or it
> is refused or cannot be used, the app says so and the code is typed (AF-05): every platform can type the
> code, and the CLI only types it.
---

### UC-12: Change the vault passphrase

| Field | Value |
| --- | --- |
| **ID** | UC-12 |
| **Name** | Change the vault passphrase |
| **Actors** | User |
| **Description** | The User replaces the vault passphrase without re-encrypting the vault |
| **Preconditions** | The device is an unlocked full device, online |
| **Postconditions** | The remote holds a new passphrase envelope; the recovery envelope and every item are unchanged |
| **Requirements** | FR-VK-11 |

**Main Flow**

1. The User enters the current passphrase and the new one twice.
2. The app checks the current passphrase by unwrapping the current envelope.
3. The app wraps the vault key with a key derived from the new passphrase, with a new salt.
4. The remote replaces the passphrase envelope.
5. The app says the passphrase changed on every device, which keep their vault key.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The current passphrase is wrong | Nothing changes |
| AF-02 | The new entries differ or are empty | The app asks again |
| AF-03 | The device is offline | The app says changing needs a connection |
| AF-04 | The passphrase was changed on another device meanwhile | The remote refuses and nothing changes; the app asks for the current passphrase again |

> In the CLI, `mosaic vault change-passphrase` asks for the current passphrase and the new one twice without echo;
> `--passphrase-stdin` reads two lines, the current passphrase and then the new one.

---

### UC-13: Recover the vault

| Field | Value |
| --- | --- |
| **ID** | UC-13 |
| **Name** | Recover the vault |
| **Actors** | User |
| **Description** | The User who forgot the passphrase unlocks the vault with the recovery key and sets a new passphrase |
| **Preconditions** | The device is connected to the vault's remote and online; the User has the recovery key |
| **Postconditions** | The device holds the vault key; the remote holds a new passphrase envelope |
| **Requirements** | FR-VK-05, FR-VK-12 |

**Main Flow**

1. The User chooses to use the recovery key and enters it.
2. The app unwraps the recovery envelope with it.
3. The User chooses a new passphrase; the app wraps the vault key with it, and the remote replaces the
   passphrase envelope.
4. The app stores the vault key and continues to sync, reminding the User to keep the recovery key safe.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The recovery key is wrong | The app says so and repeats that without passphrase and recovery key the vault cannot be recovered |
| AF-02 | The new passphrase entries differ | The app asks again |
| AF-03 | The device is offline | The app says recovery needs a connection |
| AF-04 | The passphrase was changed on another device meanwhile | The remote refuses and nothing changes; the User unlocks with the current passphrase or recovers again |

> The device keeps the vault key only once the remote holds the new passphrase envelope, so a failed recovery
> changes nothing. The unlock screen always offers the recovery key. In the CLI, `mosaic vault recover` asks for
> the recovery key and the new passphrase twice without echo; `--passphrase-stdin` reads two lines, the recovery
> key and then the new passphrase.

---

### UC-14: Manage devices

| Field | Value |
| --- | --- |
| **ID** | UC-14 |
| **Name** | Manage devices |
| **Actors** | User, Other device |
| **Description** | The User sees every device of the vault and removes one that is lost, unused or no longer trusted |
| **Preconditions** | The device is an unlocked full device and online |
| **Postconditions** | The removed device's session is ended, it is off the device list, the keys it held are being replaced (UC-59), and it removes its secrets at its next contact |
| **Requirements** | FR-DV-01, FR-DV-02, FR-DV-03, FR-DV-04, FR-DV-05, FR-DV-09, FR-VK-22 |

**Main Flow**

1. The User opens the devices list; the remote returns each device's name, platform, kind, an agent
   device's projects, sign-in date and last activity, marking the current device.
2. The User chooses to remove another device and confirms.
3. With a server, the server ends that device's session, sends `DeviceSignedOut` on its live connection and
   closes it; in a folder or drive, the app removes the device from the signed device list.
4. The app starts the key replacement (UC-59) and offers to change the vault passphrase (UC-12) and, with a
   server, reminds the User to change their account password.
5. The removed device removes its tokens and keys, and in the browser its copy of the vault, leaving an
   installed app's vault folder in place.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User picks the current device | The app offers to sign out (UC-06) instead |
| AF-02 | The device belongs to another account | The server answers 404 |
| AF-03 | The removed device is offline | It finds its session ended at its next renewal (UC-05 AF-01), or itself off the device list, and removes its secrets then |
| AF-04 | The current device is an agent device | Removing devices is not offered |
| AF-05 | The User changes an agent device's projects | The app continues in UC-60 |

> Until the key replacement (UC-59) exists, removing a device records the keys it held as due to be replaced,
> and the app says so. In the CLI, `mosaic device list` lists the devices and `mosaic device remove <id>` asks
> to confirm at a terminal or takes `--yes`.
---

### 2.3 Sync

---

### UC-15: Sync changes

| Field | Value |
| --- | --- |
| **ID** | UC-15 |
| **Name** | Sync changes |
| **Actors** | User, Other device |
| **Description** | Every change on a device is encrypted, signed and uploaded to the remote, and every other device fetches, checks, decrypts and merges it, within seconds when online |
| **Preconditions** | The device is unlocked and connected to the vault's remote |
| **Postconditions** | Every device holds the same current version of every item it may receive, merged |
| **Requirements** | FR-SY-01, FR-SY-02, FR-SY-03, FR-SY-04, FR-SY-06, FR-SY-08, FR-SY-09, FR-SY-10, FR-SY-11, FR-SY-12, FR-SY-13, FR-SY-14, FR-SY-15, FR-SY-16, FR-SY-18, FR-SY-20, FR-SY-21, FR-SY-22, FR-VK-13, FR-VK-16, FR-BL-02 |

**Main Flow**

1. The User changes something: a note, a file, or a record.
2. The app encrypts the item's content and name with its content key, signs the revision with the device's
   signing key, and uploads it, naming the revision it was based on and the content key.
3. A server checks the base, the device's rights, the plan's item limit and quota, stores the content as
   the item's only revision with the account's next revision number, and announces `ItemsChanged` to the
   devices that may receive the item; a folder or drive stores it only if unchanged (UC-56 to UC-58).
4. Each Other device online fetches the new revision, checks that its signature belongs to a device of the
   vault allowed to make that change, decrypts it, applies it, and for notes stores it as the new merge base.
5. The app shows the state as synced.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The base revision is stale (another device uploaded first) | The remote refuses with the current revision; the app downloads it, merges (notes three-way, records field by field, files as a conflict copy, see UC-16) and uploads again |
| AF-02 | The device is offline | The app queues the change, shows offline, and uploads when the connection returns |
| AF-03 | The device reconnects | The app fetches the change feed from the last revision it saw and applies every newer item |
| AF-04 | The upload would exceed the quota | The server answers 413 with the use and the quota; the app keeps the change local, shows the quota error and, on the hosted server, offers a bigger plan (UC-73) |
| AF-05 | The item is larger than the item limit | The server answers 413; the app shows which file is too large |
| AF-06 | The access token is rejected | The app renews the session (UC-05) and retries |
| AF-07 | The web version is installed and offline | It opens with the notes and records it holds and queues changes |
| AF-08 | A downloaded revision's signature is missing, invalid, or from a device not allowed to make the change | The app rejects it, keeps its own version, and reports the rejection in the sync state |
| AF-09 | The device is an agent device | The server sends it only its projects' items and refuses its other uploads and every deletion |
| AF-10 | The account on the hosted server has no active subscription | The server refuses the upload; the app keeps working on the device and offers the plans (UC-72) |

> A revision signed by a device whose session has since ended stays valid up to the last revision the server
> recorded for it, so removing a device does not hide what it wrote. Installed apps reach the sync hub by long
> polling. In the CLI, `mosaic sync` syncs once and `mosaic sync status` reports what waits or was rejected.
> Until billing exists, a hosted server with payments on refuses every upload (AF-10). Notes and files are kept in
> SQLite on the device until the vault folder exists (UC-17, UC-18).
---

### UC-16: Resolve a conflict copy

| Field | Value |
| --- | --- |
| **ID** | UC-16 |
| **Name** | Resolve a conflict copy |
| **Actors** | User |
| **Description** | When two devices changed the same lines of a note, or the same drawing or attachment, both versions are kept and the User reconciles them |
| **Preconditions** | A merge found overlapping changes |
| **Postconditions** | The note holds the version the User settled on; the conflict copy is gone |
| **Requirements** | FR-SY-05, FR-SY-07, FR-SY-19 |

**Main Flow**

1. During a merge, the app keeps its own version in the note and writes the other version next to it, named
   after the note, the other device and the date; the conflict copy syncs like any file.
2. The app marks the note as having a conflict copy.
3. The User opens the note and its copy side by side and edits the note.
4. The User deletes the conflict copy, which goes to the Trash (UC-50).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A drawing or attachment changed on both sides | The other version is saved as a conflict copy next to it, without a line merge |
| AF-02 | The User keeps the conflict copy | It stays an ordinary file in the vault |
| AF-03 | Changes do not overlap | The three-way merge combines them; no copy is written |

> The device whose upload came second merges: it keeps its own version and writes the other device's version as a
> new item, so every device ends with the same note and the same copy, and a note never holds conflict markers. A
> copy is named `<name> (conflict copy from <device>, <YYYY-MM-DD>)` with the UTC date, numbered ` 2`, ` 3`… when the
> name is taken, in the same folder; the editor, the canvas and the merge all name it this way. A file has a copy
> while a file of that name sits beside it, and renaming or moving the file takes its copies along. The copy shows
> read-only beside the note (one pane at a time on narrow screens); opening it alone edits it as any file. In the
> CLI, `mosaic note conflicts` lists the files that have copies, and the `delete` commands delete one.

---

### UC-17: Pick up outside changes

| Field | Value |
| --- | --- |
| **ID** | UC-17 |
| **Name** | Pick up outside changes |
| **Actors** | Other app, User |
| **Description** | Files changed, added, moved or deleted in the vault folder by other apps are detected, indexed and synced |
| **Preconditions** | An installed app with a vault folder |
| **Postconditions** | The index and the remote match the folder |
| **Requirements** | FR-SY-17, FR-NO-19 |

**Main Flow**

1. The app starts or returns to the foreground.
2. The app scans the vault folder and compares each file's modification time and hash with the index.
3. For each new or changed file the app updates the index and syncs it (UC-15); for each missing file it
   treats the file as deleted to the Trash.
4. The dashboard and search reflect the changes.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The index is missing or the User asks to rebuild it | The app rebuilds the index from the files |
| AF-02 | A file cannot be read | The app skips it and lists it in the sync state |
| AF-03 | The Android folder permission was revoked | The app asks the User to pick the folder again |

> **How it was built.** The installed apps scan the vault folder when the vault opens and when they return to the
> foreground, one scan at a time; the CLI scans before `mosaic sync` and the commands that open notes, the Trash or
> today. The web version's vault, in the browser's storage, is out of other apps' reach and is not scanned. A file is
> compared by size and modification time, then by its hash; hidden (dot-prefixed) paths are ignored, and a scan never
> runs beside a sync. A new file becomes a note, a drawing or an attachment in its folder; a changed one a new revision,
> dated by the file; a file moved or renamed outside, matched by a single hash, keeps its identity, its links followed
> as UC-20 follows them; an open note takes the change as from "another app" (UC-19 AF-01). A missing note goes to the
> Trash with the text Mosaic last read; a missing synced attachment or drawing with the remote's copy, unless another
> device changed it meanwhile (FR-SY-27), and offline it waits; content never uploaded is forgotten, kept only by the
> other app's own trash; a missing folder is one Trash entry. The index is rebuilt at start when lost, and on request
> (*Rebuild the index* in the settings, `mosaic index rebuild`), matching files by path, then by their bytes, so
> nothing is duplicated or uploaded again (AF-01). An unreadable file is skipped, listed with its reason, and retried
> at the next scan (AF-02). A vault folder that is missing, unreadable, refused (AF-03) or suddenly empty while the
> index holds files deletes nothing: the app asks for the folder again with UC-54's chooser, and is never made again
> empty.

---

### 2.4 Notes and Diagrams

---

### UC-18: Create a note

| Field | Value |
| --- | --- |
| **ID** | UC-18 |
| **Name** | Create a note |
| **Actors** | User |
| **Description** | The User creates a note in a folder, blank or from a template |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | A Markdown file exists in the folder, indexed and synced |
| **Requirements** | FR-NO-01, FR-NO-02, FR-NO-03, FR-NO-17 |

**Main Flow**

1. The User chooses to create a note, from the dashboard or the file tree, optionally picking a template
   from the templates folder.
2. The User enters a name and picks a folder (the dashboard's action uses the vault root).
3. The app validates the name and creates the file, with the template's content if one was picked.
4. The app opens the note for writing; sync uploads it.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The name is empty, used in the folder, has a forbidden character, is reserved by Windows or ends with a space or period | The app says why and asks again |
| AF-02 | No templates folder is set | The app offers to choose one, or creates a blank note |

> Until the dashboard exists (UC-38), notes are created from the file tree of the Notes screen. A note is an item
> of kind `note` named by its path in the vault. In the CLI, `mosaic note create <name> [--folder] [--template]`
> creates a note, and `mosaic note templates-folder` sets the templates folder.

---

### UC-19: Write a note

| Field | Value |
| --- | --- |
| **ID** | UC-19 |
| **Name** | Write a note |
| **Actors** | User |
| **Description** | The User writes in live preview or in edit and read modes, with or without the toolbar |
| **Preconditions** | A note is open |
| **Postconditions** | The note's file holds the User's Markdown, unchanged elsewhere |
| **Requirements** | FR-NO-04, FR-NO-05, FR-NO-06, FR-NO-07, FR-NO-08, FR-CL-04 |

**Main Flow**

1. The app opens the note in the device's writing mode: live preview, or edit mode with a switch to read
   mode.
2. The User writes, using Markdown or the toolbar if it is on.
3. The app saves the file as plain Markdown, changing only what the User changed; sync uploads it.
4. The User may switch the writing mode or the toolbar in the device's settings; the setting stays on this
   device.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The file changed on disk while open (another app or a sync) | The app merges the outside change into the editor, or writes a conflict copy (UC-16) |
| AF-02 | The file can no longer be written | The app keeps the text in the editor and says why |
| AF-03 | The User writes the note from the CLI (`mosaic note edit`) | The CLI opens it in the editor named by `$VISUAL` or `$EDITOR`, or reads it from a file or standard input, and saves and syncs it when the editor closes |

> The writing mode and the toolbar are set on the app's Settings screen, which holds this device's settings. On
> overlapping changes the note keeps the User's text and the other version is written as a conflict copy (UC-16).
> `mosaic note edit` applies what the editor saved as changes to the text, so line breaks or a byte order mark the
> editor rewrote on its own are kept as they were; `--from <file>` and `--stdin` replace the editor.

---

### UC-20: Organize the vault

| Field | Value |
| --- | --- |
| **ID** | UC-20 |
| **Name** | Organize the vault |
| **Actors** | User |
| **Description** | The User creates, renames and moves folders, notes, drawings and attachments in the file tree, with links kept working |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | The files are where the User put them, and every link and embed to them points to the new place |
| **Requirements** | FR-NO-09, FR-NO-10, FR-NO-17 |

**Main Flow**

1. The User creates a folder, or renames or moves a folder or file, in the file tree.
2. The app validates the new name.
3. The app renames or moves it on disk and updates every link and embed to it in other notes.
4. Sync uploads the changed files.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The name is invalid or taken in the target folder | The app says why |
| AF-02 | A folder is moved into itself | The app refuses |
| AF-03 | A note with links to it is deleted | It goes to the Trash (UC-50); links to it remain and show as missing |

> A rename or move changes the item's encrypted name, so it keeps its identity. Links resolve as Obsidian's do:
> relative paths, then the exact vault path, then the path beside the linking note, then the shortest matching
> path; only a link that would stop finding its target is rewritten, in its own style, and links in code are
> left alone. When two devices rename the same entry, the name that sorts first wins on both. In the CLI,
> `mosaic folder create|rename|move` and `mosaic note rename|move` organize the vault.

---

### UC-21: Link notes

| Field | Value |
| --- | --- |
| **ID** | UC-21 |
| **Name** | Link notes |
| **Actors** | User |
| **Description** | The User links notes with `[[...]]` and follows links and backlinks |
| **Preconditions** | A note is open |
| **Postconditions** | The index holds the note's links; the target shows the note among its backlinks |
| **Requirements** | FR-NO-11, FR-NO-12 |

**Main Flow**

1. The User types `[[` and the app suggests notes by name; the User picks one, optionally with an alias or a
   heading.
2. The app indexes the link when the note is saved.
3. The User follows the link to the target note, which lists its backlinks with their context.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The link names a note that does not exist | The link shows as missing; following it offers to create the note (UC-18) |
| AF-02 | The heading does not exist | The app opens the note at its start |

> A link is followed with Ctrl or Cmd and a click, Alt+Enter, Enter in read mode, or a plain click in live preview
> outside the line being written. A missing note is offered in the folder Obsidian would use: the top of the vault
> for a bare name, otherwise the link's own folder. A link to a file that is not a note opens it with the system
> (UC-23 AF-03). In the CLI, `mosaic note links` and `mosaic note backlinks` list a note's links and the notes linking to it.

---

### UC-22: Search the vault

| Field | Value |
| --- | --- |
| **ID** | UC-22 |
| **Name** | Search the vault |
| **Actors** | User |
| **Description** | The User searches the full text of the vault or lists the notes with a tag |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | None |
| **Requirements** | FR-NO-13, FR-NO-14, FR-NO-15 |

**Main Flow**

1. The User types a search, or picks a tag.
2. The app queries its index and lists the matching notes with highlighted context.
3. The User opens a result.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Nothing matches | The app says so |
| AF-02 | The search runs in the web version | The results say they cover only the downloaded notes |

> Typed words match as prefixes and quoted words as a phrase; nothing typed is read as search syntax. Tags are
> read as Obsidian reads `#tags`, in any case, and a tag also finds the tags nested under it; front-matter `tags:`
> are not read. In the web version, the downloaded notes are those in the browser as of its last sync. In the CLI,
> `mosaic note search` and `mosaic note tags` search the vault and list its tags.

---

### UC-23: Add an attachment

| Field | Value |
| --- | --- |
| **ID** | UC-23 |
| **Name** | Add an attachment |
| **Actors** | User |
| **Description** | The User adds an image, a PDF or another file to a note |
| **Preconditions** | A note is open |
| **Postconditions** | The file is in the vault, embedded in the note and synced |
| **Requirements** | FR-NO-16, FR-SY-13 |

**Main Flow**

1. The User picks, drops or pastes a file into the note.
2. The app copies it into the vault's attachments folder under a valid, unused name.
3. The app inserts `![[name]]` at the cursor; images and PDFs show inside the note.
4. Sync uploads the file.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The file is larger than the item limit (the plan's, on the hosted server) | The app refuses it before copying and says the limit |
| AF-02 | The upload would exceed the quota | The file stays local; sync shows the quota error (UC-15 AF-04) |
| AF-03 | The file type cannot be shown inside notes | The embed shows as a link that opens it with the system |

> A pasted image is named `Pasted image YYYYMMDDHHMMSS`; a taken name gets a number. Images are shown from the vault's
> bytes, an SVG only as an image so it runs nothing, and PDFs page by page with pdf.js. The web version downloads a
> file it cannot show; programs and scripts are never opened. In the CLI, `mosaic note attach <note> <file>` adds an
> attachment and `mosaic note attachments-folder` sets the folder.

---

### UC-24: Pin a note

| Field | Value |
| --- | --- |
| **ID** | UC-24 |
| **Name** | Pin a note |
| **Actors** | User |
| **Description** | The User pins a note so it appears on the Today dashboard, or unpins it |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | The pin syncs to every device |
| **Requirements** | FR-NO-18 |

**Main Flow**

1. The User pins a note from the note or the file tree.
2. The app records the pin, which syncs as a record.
3. The dashboard lists the note among the pinned notes.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The note is already pinned | The action unpins it |
| AF-02 | A pinned note is deleted | Its pin is removed with it; a note restored or brought back from the Trash stays unpinned |

> Until the Today dashboard (UC-38) exists, pinned notes are listed in a Pinned section above the file tree; UC-38
> lists the same notes. A note restored from the Trash comes back unpinned. In the CLI, `mosaic note pin`,
> `mosaic note unpin` and `mosaic note pinned` pin, unpin and list notes.

---

### UC-25: Write a Mermaid diagram

| Field | Value |
| --- | --- |
| **ID** | UC-25 |
| **Name** | Write a Mermaid diagram |
| **Actors** | User |
| **Description** | The User writes a Mermaid code block and sees the diagram as it is typed |
| **Preconditions** | A note is open |
| **Postconditions** | The note holds the code block; the diagram shows in live preview and read mode |
| **Requirements** | FR-DG-01, FR-DG-02, FR-DG-03 |

**Main Flow**

1. The User writes a code block with the `mermaid` language.
2. The app renders the diagram in place of the block outside the lines being edited, in the theme's colors.
3. The diagram updates as the User edits the block.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The diagram text is invalid | The app shows the error in place of the diagram; the rest of the note renders normally |
| AF-02 | The theme switches between light and dark | The diagram redraws in the new colors |

> While the cursor is in the block, the diagram is drawn below its text as it is typed; elsewhere it replaces the
> block. Diagram links and outside images are not followed. A block inside a quote stays text in live preview and
> is drawn in read mode. The CLI keeps the block as text.

---

### UC-26: Make a drawing

| Field | Value |
| --- | --- |
| **ID** | UC-26 |
| **Name** | Make a drawing |
| **Actors** | User |
| **Description** | The User creates or edits an Excalidraw drawing and embeds it in notes |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | The `.excalidraw` file holds the drawing; notes embedding it show its preview |
| **Requirements** | FR-DG-04, FR-DG-05, FR-DG-06 |

**Main Flow**

1. The User creates a drawing in a folder, or opens one; the app opens the full-screen canvas.
2. The User draws; the app saves to the file and sync uploads it.
3. The User embeds it in a note with `![[name.excalidraw]]`; the note shows a preview, which opens the
   canvas when clicked.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The name is invalid or taken | The app says why (as UC-18 AF-01) |
| AF-02 | The file is not a valid drawing | The app says it cannot open it and leaves the file unchanged |
| AF-03 | The embedded drawing does not exist | The embed shows as missing |

> A drawing changed on another device while it is open reloads if nothing was drawn here; otherwise this device's
> drawing is kept and the other becomes a conflict copy. A drawing is embedded by its full name: `![[name]]`
> without `.excalidraw` names a note. In the CLI, `mosaic drawing create` makes an empty drawing and
> `mosaic drawing list` lists them (FR-CL-02).

---

### UC-27: Export a diagram or drawing

| Field | Value |
| --- | --- |
| **ID** | UC-27 |
| **Name** | Export a diagram or drawing |
| **Actors** | User |
| **Description** | The User saves a Mermaid diagram or a drawing as a PNG or SVG image |
| **Preconditions** | The diagram renders, or the drawing is open |
| **Postconditions** | An image file exists where the User chose |
| **Requirements** | FR-DG-07, FR-DG-08 |

**Main Flow**

1. The User chooses to export a diagram or drawing and picks PNG or SVG.
2. The app renders the image and asks where to save it (in the browser, it downloads it).
3. The app saves the file.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The diagram is invalid | Export is not offered |
| AF-02 | The User saves the image into the vault | It becomes an attachment and syncs |
| AF-03 | The User exports a drawing from the CLI | The CLI writes the PNG or SVG file; drawings cannot be edited in a terminal |

> The image uses the theme shown, at twice the size for PNG; a diagram's file is named "<note> diagram". "Save to
> the vault" adds it as an attachment, in the attachments folder and within the item limit; installed apps save
> elsewhere through the system's save dialog. In the CLI, `mosaic drawing export <drawing> --format png|svg
> [--output <file>] [--force]` syncs once, draws the drawing light, never replaces a file without `--force`, and
> refuses agent devices.

---

### 2.5 Projects and Tasks

---

### UC-28: Create a project

| Field | Value |
| --- | --- |
| **ID** | UC-28 |
| **Name** | Create a project |
| **Actors** | User |
| **Description** | The User creates a normal project of tasks or an issue project of issues and milestones, with a name and a key, and sees it among their projects |
| **Preconditions** | The vault is unlocked on a full device |
| **Postconditions** | The project exists with its kind, key, content key, three columns and a *Board* view, and syncs |
| **Requirements** | FR-PJ-01, FR-PJ-03, FR-PJ-04, FR-PJ-09, FR-PJ-11, FR-PJ-12, FR-PJ-13, FR-VW-02, FR-VK-15 |

**Main Flow**

1. The User opens the projects list, which shows each project with its kind, key and open work items, and
   chooses to create one.
2. The User picks the kind, normal or issue, and enters a name; the app suggests a key from the name, which
   the User may change.
3. The app checks the name is unique ignoring case and the key is valid and unique, creates the project
   with a new content key, its columns (*To do*, *Doing* and *Done*, or *To do*, *Doing* and *Closed*) and a
   board view named *Board*, and, for an issue project, its issue counter.
4. The app opens the new project's board.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The name is empty | The app asks for one |
| AF-02 | Another project has the name, ignoring case | The app says so |
| AF-03 | The key is empty, longer than 20 characters, has other characters than lowercase letters, digits and hyphens, or is taken | The app says why |
| AF-04 | The device is an agent device | The CLI refuses: an agent device cannot create a project |
| AF-05 | Another device created a project with the same name, ignoring case, or the same key before the two synced | The project created first keeps it; the newer one gets a numbered name or key (FR-PJ-13) |
| AF-06 | The vault has no Inbox | A full device makes it when the vault is created, unlocked, recovered or paired, before the User creates a project (FR-PJ-03) |

> **How it was built.** The Inbox is made with the vault, and an existing vault gets it on its first unlock on a
> full device; its identifiers and content key derive from the vault key, so two devices make the same Inbox
> (SRD §4.10). A project's content key is stored with `PUT /api/keys/{id}` before its items upload; a device that
> gets 409 compares the stored key with its own and keeps it when they match. The CLI creates and lists projects
> with `mosaic project create --kind normal|issue <name> [--key <key>]` and `mosaic project list`. Content keys do
> not count toward the storage quota, the server tells other devices of a new key only through their next
> `GET /api/keys`, and the number of keys an account may hold has no limit yet.
---

### UC-29: Rename a project

| Field | Value |
| --- | --- |
| **ID** | UC-29 |
| **Name** | Rename a project |
| **Actors** | User |
| **Description** | The User changes a project's name or key |
| **Preconditions** | The project exists |
| **Postconditions** | The project has the new name or key; its issues are addressed by the new key |
| **Requirements** | FR-PJ-02, FR-PJ-11, FR-PJ-13 |

**Main Flow**

1. The User renames the project.
2. The app checks the new name is unique ignoring case, and saves it.
3. The User may change the project's key; the app checks it is valid and unique, and saves it.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The name is empty or taken | The app says why |
| AF-02 | The key is invalid or taken | The app says why |
| AF-03 | The device is an agent device | The CLI refuses: an agent device cannot rename a project |

> **How it was built.** The Inbox can be renamed and given another key; the name *Inbox* and the key `inbox` stay
> refused for every other project. The old key addresses nothing once changed: records refer to a project by its
> identifier, so its issues follow the new key. Two devices renaming one project keep the latest change of each
> field; two projects ending with one name or key follow FR-PJ-13. Other devices reject any change to a project
> signed by an agent device. The CLI renames with `mosaic project rename <key> [--name <name>] [--key <key>]`.

---

### UC-30: Manage board columns

| Field | Value |
| --- | --- |
| **ID** | UC-30 |
| **Name** | Manage board columns |
| **Actors** | User |
| **Description** | The User adds, renames, reorders and removes a board's columns, keeping between 2 and 8 |
| **Preconditions** | The project's board is open |
| **Postconditions** | The board has the User's columns; no work item was lost |
| **Requirements** | FR-PJ-05, FR-PJ-06, FR-PJ-07, FR-PJ-08 |

**Main Flow**

1. The User adds a column with a name, which goes before the last column, renames one, or drags one to another
   position.
2. The app checks the count and the name's uniqueness, and saves.
3. The User removes a column; if it holds work items, the app asks which column they move to, suggesting the
   one to its left (or the right one for the first column), moves them, and removes the column.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The board already has 8 columns | Adding is not offered |
| AF-02 | The board has 2 columns | Removing is not offered |
| AF-03 | The name is empty or used in the board | The app says why |
| AF-04 | A reorder or a removal changes which column is last | Tasks in the new last column become done and issues there close as *completed*; those in the old last column reopen (UC-34, UC-63) |
| AF-05 | The device is an agent device | The CLI refuses: an agent device cannot change a board's columns |

> **How it was built.** A new column goes before the last one, which keeps holding what is done; the User can drag it
> to the end. Names are compared ignoring case. A removed column keeps its record, naming where its work items went,
> so an item another device moved into it offline follows them (§4.10 of the System Requirements Document). Boards
> merged from several devices keep more than 8 columns until some are removed, get back the column removed last when
> under 2, and number the newer of two columns with one name. Other devices reject any change to a column signed by
> an agent device. Moving work items and AF-04 wait for tasks and issues (UC-32, UC-34, UC-61, UC-63). The CLI
> manages columns with `mosaic project column add|rename|move|remove|list`.

---

### UC-31: Delete a project

| Field | Value |
| --- | --- |
| **ID** | UC-31 |
| **Name** | Delete a project |
| **Actors** | User |
| **Description** | The User deletes a project, choosing what happens to its work items |
| **Preconditions** | The project exists and is not the Inbox; the device is a full device |
| **Postconditions** | The project is in the Trash; a normal project's tasks are in the Inbox or the Trash; an issue project's issues and milestones are in another issue project or the Trash |
| **Requirements** | FR-PJ-03, FR-PJ-10, FR-TR-01, FR-IS-06 |

**Main Flow**

1. The User asks to delete the project.
2. For a normal project, the app asks whether its tasks move to the Inbox or go to the Trash with it; for an
   issue project, whether its issues and milestones move to another issue project the User picks or go to
   the Trash with it.
3. The app moves the tasks to the Inbox, the open ones to its first column and the done ones to its last, still
   done, or the issues and milestones to the other project,
   where the issues get new numbers on their next sync, or trashes them, and trashes the project.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The project is the Inbox | Deleting is not offered |
| AF-02 | The project has no work items | The app trashes it without asking |
| AF-03 | The User cancels | Nothing changes |
| AF-04 | No other issue project exists | Moving the issues is not offered |
| AF-05 | The device is an agent device | The CLI refuses: an agent device cannot delete |

> **How it was built.** A deleted project is one Trash entry with its board's columns, its views and an issue
> project's counter, restored, deleted permanently and purged together (§8 of the System Requirements Document). In
> the Trash it frees its name and key; restored when another project has them, it gets numbered ones (FR-PJ-13). A
> change another device made to the project before the deletion reached it brings the whole project back, and the
> app says which device did. After deleting the open project, the app shows the Inbox's board. Moving and trashing
> work items and milestones wait for tasks, issues and milestones (UC-32, UC-61, UC-65); work items trashed with the
> project come back with it. The CLI deletes with `mosaic project delete <key> [--tasks inbox|trash] [--issues
> <key>|trash] [--yes]`, and `mosaic trash` lists, restores and deletes projects.

---

### UC-32: Create a task

| Field | Value |
| --- | --- |
| **ID** | UC-32 |
| **Name** | Create a task |
| **Actors** | User, Agent device |
| **Description** | The User creates a task with a title and any details |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | The task is in its project's first column and syncs |
| **Requirements** | FR-TK-01, FR-TK-02, FR-TK-03, FR-TK-04, FR-TK-05, FR-TK-06, FR-TK-07 |

**Main Flow**

1. The User creates a task from the dashboard or any view of a normal project, and enters its title.
2. The User optionally sets a description, start date, due date and time, tags, a Pomodoro estimate, links to
   notes and subtasks, and picks a project.
3. The app validates and saves the task in the project's first column, or the Inbox's if no project was
   picked.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The title is empty or longer than 200 characters | The app says why |
| AF-02 | A time is set without a date | The app asks for the date |
| AF-03 | The estimate is below 1 | The app refuses it |
| AF-04 | A linked note does not exist | The app offers to create it (UC-18) |
| AF-05 | The start date is after the due date | The app says why |
| AF-06 | The device is an agent device | It creates tasks only in its projects and links no notes; other devices reject a task it puts in another project |

> **How it was built.** The task form picks the project, preselected to the open board's; a task saved in another
> project says where it went and offers to open that board. Links name the note's item id, so they follow renames
> and moves. Removing a column moves its tasks (UC-30), and deleting a project moves them to the Inbox, a done one
> still done, or trashes them with it (UC-31). The dashboard's entry comes with it (M-05). The CLI creates with
> `mosaic task create <title>` and its options, and lists with `mosaic task list`.

---

### UC-33: Edit a task

| Field | Value |
| --- | --- |
| **ID** | UC-33 |
| **Name** | Edit a task |
| **Actors** | User, Agent device |
| **Description** | The User changes a task's details, subtasks, links or project |
| **Preconditions** | The task exists |
| **Postconditions** | The task holds the changes and syncs |
| **Requirements** | FR-TK-02, FR-TK-03, FR-TK-04, FR-TK-05, FR-TK-06, FR-TK-07, FR-TK-08 |

**Main Flow**

1. The User opens the task and changes any of its fields, ticks or adds subtasks, or opens a linked note.
2. The app validates and saves the changes.
3. If the User moved it to another project, the app puts it in that board's first column, reopened if it was done.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A field is invalid | As UC-32 AF-01 to AF-03 |
| AF-02 | Another device changed the task meanwhile | Sync merges field by field, the later change to each field winning |
| AF-03 | The device is an agent device | It edits tasks in its projects and moves them only between them; it cannot delete a task or change its links |

> **How it was built.** A task opens from its card in a dialog with its details, project, subtasks, links and
> Delete; only the fields the User changed are written. A deleted task is its own Trash entry (UC-50 to UC-52), and
> is restored to its column, to the first column when that one is gone, or to the Inbox when its project is gone or
> in the Trash. The CLI has `mosaic task show`, `mosaic task edit`, `mosaic task subtask add|check|uncheck|rename|
> move|remove` and `mosaic task delete`, naming a task by its id or an unambiguous prefix.

---

### UC-34: Move a work item across columns

| Field | Value |
| --- | --- |
| **ID** | UC-34 |
| **Name** | Move a work item across columns |
| **Actors** | User, Agent device |
| **Description** | The User works a project's work items in its views, moving them between columns, which completes or closes them at the last column and reopens them out of it |
| **Preconditions** | A view of the project is open |
| **Postconditions** | The work item is in its new column and position; its done or closed state matches the column |
| **Requirements** | FR-TK-09, FR-TK-10, FR-TK-11, FR-TK-12 |

**Main Flow**

1. The User opens any view of the project; every view shows the same work items.
2. The User drags a card to another column or position, or moves it with the keyboard.
3. The app saves the column and position; a task moved into the last column is done, an issue is closed as
   *completed* (UC-63), and one moved out of it is reopened.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User ticks a task in a list or table | It moves to the last column and is done (UC-36) |
| AF-02 | The User unticks a done task in a list or table | It moves to the first column and reopens |
| AF-03 | The task repeats and enters the last column | The next occurrence is created (UC-36) |

> **How it was built.** Only the board view exists yet (the list and table views come with UC-66 and UC-67): a card
> is dragged to a column or before or after another card, or moved from the keyboard with Alt+Arrow keys (up and
> down within its column, left and right to the neighbouring column at the same place), each move announced; its Done
> box completes it to the last column or reopens it to the first. A moved work item takes a position between its new
> neighbours, renumbering its column only when there is no room. When reordering or removing a column changes which
> column is last, its tasks become done and the old last column's reopen (UC-30 AF-04). The CLI has `mosaic task move
> <task> [--column <name>] [--to <n>]` (1-based, the end by default), `mosaic task done` and `mosaic task reopen`.
> The list view (UC-66) has the same Done box, and the table (UC-67) has it in its State cell, which ticks and unticks
> by Space (AF-01, AF-02).

---

### UC-35: Make a task repeat

| Field | Value |
| --- | --- |
| **ID** | UC-35 |
| **Name** | Make a task repeat |
| **Actors** | User |
| **Description** | The User sets a task to repeat on a schedule or a number of days after completion, or stops it repeating |
| **Preconditions** | The task exists |
| **Postconditions** | The task carries its recurrence, or none |
| **Requirements** | FR-TK-13, FR-TK-14, FR-TK-16 |

**Main Flow**

1. The User opens the task's repeat setting.
2. The User picks *on a schedule* (days of the week, a day of the month, or every N days, weeks or months),
   or *after completion* (N days).
3. The app validates and saves the recurrence; if the task has no due date, the app sets the first one from
   the rule.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The interval or number of days is below 1 or above 999, the day of the month is outside 1 to 31, or no weekday is picked | The app says why |
| AF-02 | The User stops the repeat | The recurrence is removed; the current occurrence stays |
| AF-03 | A day of the month does not exist in a month (the 31st) | That month's occurrence falls on its last day |

> **How it was built.** The task dialog has a Repeat setting (never, on a schedule, after completion) with Save
> repeat and Stop repeating, and a repeating task's card shows ↻, named with its rule in words. A task without a due
> date gets the first day the rule allows from today, today included, or from its start date when that is later; a
> due date already set is kept. An issue never repeats. The CLI has `mosaic task repeat <task>` with one of
> `--weekdays`, `--day-of-month`, `--every <n> --unit days|weeks|months`, `--after-completion <days>` or `--stop`,
> and `mosaic task show` prints the rule. Every N months keeps the day the rule started on (the 31st falls on a
> shorter month's last day and comes back after it), which UC-36 applies when it makes the next occurrence.

---

### UC-36: Complete a task

| Field | Value |
| --- | --- |
| **ID** | UC-36 |
| **Name** | Complete a task |
| **Actors** | User, Agent device |
| **Description** | The User marks a task done; a repeating task gets its next occurrence |
| **Preconditions** | The task is open |
| **Postconditions** | The task is in the last column and done; a repeating task has a new open occurrence |
| **Requirements** | FR-TK-11, FR-TK-15 |

**Main Flow**

1. The User ticks the task, from the dashboard or any view.
2. The app moves it to its board's last column and records its completion time.
3. If the task repeats, the app creates the next occurrence with the next due date (from the schedule, or
   the completion date plus the days), in the first column, carrying the task's details.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The repeating task already has a next occurrence, open, done or in the Trash | No second one is created |
| AF-02 | The User reopens a completed occurrence | It reopens; the next occurrence stays |

> **How it was built.** A task becomes done, and a repeating one gets its next occurrence, by its Done box, a move
> into the last column (drag, keys, `mosaic task move`), `mosaic task done`, an edit, or a change of which column is
> last; settling done states after a sync and restoring from the Trash make none. A schedule's next due date is the
> next the rule allows after the due date, stepping past days already gone, and every N months keeps the rule's
> anchor day; a start date moves with it. The board's announcement and the CLI say "Next on" its date (`--json`:
> `next`). An agent device's next occurrence carries no links, which its tasks may not hold (§7). The dashboard's
> tick comes with M-05.

---

### UC-37: Turn a checklist line into a work item

| Field | Value |
| --- | --- |
| **ID** | UC-37 |
| **Name** | Turn a checklist line into a work item |
| **Actors** | User |
| **Description** | The User promotes a checklist line in a note to a task, or to an issue in an issue project |
| **Preconditions** | A note with a checklist line is open on a full device |
| **Postconditions** | A task or an issue exists with the line's text; the line is a link to it |
| **Requirements** | FR-TK-17, FR-TK-18 |

**Main Flow**

1. The User chooses *turn into a work item* on a checklist line.
2. The app offers the Inbox, or another project the User picks.
3. The app creates a task titled with the line's text in that project's first column, or an issue when the
   project is an issue project (UC-61).
4. The app rewrites the line as a link to the work item, and saves the note.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The line's text is longer than 200 characters | The app proposes the first 200 for the title and puts the rest in the description |
| AF-02 | The User only ticks the line | Only the note changes; no work item is touched or shown elsewhere |
| AF-03 | The note changed meanwhile, and the line is gone or its text is on more than one line | The work item stays; the note is left as it is, and the app says the line was not rewritten |

> **How it was built.** A checklist line is an unticked `[ ]` list item with text, outside code, comments, front
> matter and block quotes. The rewritten line is a plain list item, its checkbox dropped and its indentation and
> marker kept, whose text links to the task: `- [ ] Buy paint` becomes `- [Buy paint](mosaic://task/<id>)`. `[` and
> `]` in the text are escaped, so a wikilink on the line becomes plain text. Following the link opens the task on
> its board, or says it is in the Trash or gone; installed apps open `mosaic://task/<id>` links from other apps. The
> work item links back to its note. The CLI does the same with `mosaic task from-line <note> <line>`. Issue projects
> are offered with UC-61.

---

### 2.6 Today and Calendar

---

### UC-38: View the Today dashboard

| Field | Value |
| --- | --- |
| **ID** | UC-38 |
| **Name** | View the Today dashboard |
| **Actors** | User |
| **Description** | The app opens on today: work items, events, notes, tools and Pomodoro |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | None |
| **Requirements** | FR-TD-01, FR-TD-02, FR-TD-03, FR-TD-06, FR-TD-07, FR-TD-08 |

**Main Flow**

1. The User opens the app on any platform; it shows the Today dashboard.
2. The app lists the open work items due today or overdue from every project, the open issues of milestones
   due today or overdue, marking overdue ones, and the open work items planned for today or an earlier day.
3. The app lists today's events from Mosaic's calendar and the subscribed calendars.
4. The app shows the recent and pinned notes, a new-note action, links to the calendar, projects, drawings
   and Pomodoro, and the Focus button.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Nothing is due or planned | The app says the day is clear and offers to plan a work item (UC-39) |
| AF-02 | A subscription could not refresh | Its events show from the cache, marked as possibly out of date |
| AF-03 | The day changes while the dashboard is open | The lists refresh for the new day |
| AF-04 | The User runs `mosaic today` | The CLI prints the same lists, and JSON with `--json` |

> **How it was built.** The dashboard is the app's home once the vault is unlocked; a signed-out or locked
> device keeps the home screen, and the version, server and data status moved into the dashboard's "This
> device" part. It lists open tasks due today or overdue (a due date before today, marked in words), overdue
> first and oldest first, then today's by due time, then by title; the pinned notes by title; and the 8
> notes changed most recently on any device, newest first, the pinned left out, ordered by the change time
> each revision carries encrypted (owner's decision of 2026-12-09). The drawings link opens a list of the
> vault's drawings. The lists follow sync and refresh when the local day changes. `mosaic today --json` gives
> `{date, due, recentNotes, pinnedNotes}`; on an agent device the notes are `null` and it says notes are not
> available there. Planned items (UC-39), the calendar link (UC-40), events (UC-41, UC-43, AF-02), Pomodoro
> and Focus (UC-45) and milestones' issues (UC-61, UC-65) are each added to the dashboard and to
> `mosaic today` by their own use case.

---

### UC-39: Plan a work item for today

| Field | Value |
| --- | --- |
| **ID** | UC-39 |
| **Name** | Plan a work item for today |
| **Actors** | User |
| **Description** | The User adds an open work item to today's list by hand, or takes it off |
| **Preconditions** | The work item is open |
| **Postconditions** | The work item has a today plan for today, or none |
| **Requirements** | FR-TD-04, FR-TD-05 |

**Main Flow**

1. The User chooses *add to today* on a work item, from any view or the dashboard's suggestions.
2. The app records a today plan with today's date; the work item appears on the dashboard until done
   or closed.
3. The User may remove it from today; the app deletes the plan.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The work item is already due today or overdue | It is already listed; the action is not offered |
| AF-02 | The work item is done or closed | The action is not offered |

> **How it was built.** *Add to today* is offered in the task's dialog, on its board card, among the dashboard's
> suggestions and by `mosaic today add`; *remove from today* wherever a planned task shows, and by
> `mosaic today remove`. The dashboard's due part offers neither: a task due today is on today already. The
> suggestions (owner's decision of 2026-12-09) are the open tasks not on today whose start date has come, latest
> first, then those due within the next 7 days, soonest first, at most 8, each saying why; on a clear day they
> follow the message "Nothing is due or planned: the day is clear." Planned tasks are listed after the due ones,
> oldest plan first, an earlier day's marked with its date; a task both due and planned shows once, as due. A
> repeating task's next occurrence is not planned. An agent device, which may edit its projects' work items, may
> plan them too.

---

### UC-40: Browse the calendar

| Field | Value |
| --- | --- |
| **ID** | UC-40 |
| **Name** | Browse the calendar |
| **Actors** | User |
| **Description** | The User looks at events and due work items by month, week, day or agenda |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | None |
| **Requirements** | FR-CA-01, FR-CA-05, FR-CA-06 |

**Main Flow**

1. The User opens the calendar and picks a view.
2. The app shows Mosaic's events, the occurrences of repeating events, the subscribed calendars' events and
   the work items with a due date, each in its color.
3. The User moves between periods and opens an entry.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User opens a subscribed event | It shows read-only |
| AF-02 | The User opens a work item | It opens in its detail view (UC-33 or UC-62) |

> **How it was built.** The calendar is Mosaic's own views, with no calendar library (owner's decision of
> 2026-12-09): FullCalendar, which the Technology Stack Document named, moves focus between days with no arrow
> key, as NFR-16's grid needs, adds about 1 MB, and lays out by measuring the page. The month shows whole weeks from
> Monday, a full day "+N more"; the week and day an hour grid under an all-day row; the agenda the days with entries
> from the date through the next 30 days. The view and the date are kept in the address. A work item with a due
> date shows on it, done ones muted and marked done, those in the Trash not; each entry names its kind, title,
> project, time and done state, so the kind is never told by color alone: events take the accent color, work items
> a second color, and a subscribed calendar its own. Mosaic's events and their occurrences (FR-CA-05) come with
> UC-41, and subscribed events, read-only (AF-01), with UC-43, as further kinds of entry. `mosaic calendar` lists
> the entries of a range, today and the next 7 days unless given; the calendar is a full device's (§7), so an agent
> device is refused, as for notes.

---

### UC-41: Manage an event

| Field | Value |
| --- | --- |
| **ID** | UC-41 |
| **Name** | Manage an event |
| **Actors** | User |
| **Description** | The User creates, edits or deletes an event of Mosaic's calendar, with reminders |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | The event is saved and synced, or in the Trash; its reminders are scheduled on each device |
| **Requirements** | FR-CA-02, FR-CA-03, FR-CA-04, FR-TR-01 |

**Main Flow**

1. The User creates an event, or opens one, and sets its title, start and end or all-day date, and
   optionally place, notes, reminders and repeat rule.
2. The app validates and saves it; each device schedules a notification for each reminder.
3. At a reminder's time, each full device notifies the User.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The title is empty, or the end is not after the start | The app says why |
| AF-02 | The User deletes the event | It goes to the Trash and its reminders are cancelled |
| AF-03 | The User edits one occurrence of a repeating event | The app asks whether to change this occurrence or the whole series |

> **How it was built.** Events are created from the calendar (a New event button, or a day or a time slot) and by
> `mosaic event`; a timed event without an end given on the command line lasts an hour. The repeat choices are every N
> days, weeks on chosen weekdays, months on the start's day or years, ending never, on a date or after N times (at most
> 999); a rule set elsewhere that the form can't show is kept and shown as "Custom repeat". Deleting an occurrence of
> a repeating event asks the same question as editing one (owner's decision of 2026-12-09): this occurrence is
> skipped, the whole series goes to the Trash. Moving the whole series' start moves its changed and removed
> occurrences with it. Reminders (owner's decision of 2026-12-09): Android schedules them with the system, up to 200
> within the next 30 days, topped up at each start, sync and change, so they come while the app is closed, on time
> (exact alarms since UC-45, owner's decision of 2026-12-10: the notification plugin makes every alarm of the app
> exact once the Pomodoro's exact-alarm permission is declared; before UC-45 they were inexact); the desktop app and the web
> version notify while open, and on starting, the reminders missed in the last 15 minutes; the CLI does not notify.
> Each device notifies a reminder once, asks for the permission to notify with the first reminder saved, and forgets
> its scheduled reminders at sign-out. Agent devices are refused (§7).

---

### UC-42: Reschedule a work item on the calendar

| Field | Value |
| --- | --- |
| **ID** | UC-42 |
| **Name** | Reschedule a work item on the calendar |
| **Actors** | User |
| **Description** | The User drags a due-dated work item to another day |
| **Preconditions** | The work item has a due date and shows on the calendar |
| **Postconditions** | The work item's due date is the new day, its time unchanged |
| **Requirements** | FR-CA-07 |

**Main Flow**

1. The User drags the work item to another day.
2. The app changes the work item's due date, keeping its time, and saves.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User drags a subscribed event | It does not move |
| AF-02 | The task is an occurrence of a repeating task | Only this occurrence moves; the rule is unchanged |

> **How it was built.** A task is dragged onto a day of any view, its due time kept even when dropped on a time slot,
> or moved from the keyboard (Alt and the arrows: a day or a week); the move is announced. Its start date moves by
> the same number of days (owner's decision of 2026-12-09). A moved occurrence of a repeating task keeps the day the
> rule gave it (`ScheduledFor`), so its next occurrence keeps the rule's schedule (owner's decision of 2026-12-09):
> an every-3-days task moved a day later stays on its grid, a Monday task moved to Wednesday comes back the next
> Monday. Changing the due date in the task's form still moves the whole series. Only work items move: events and
> subscribed events are refused. Done tasks move too. `mosaic task reschedule` does what a drag does.

---

### UC-43: Subscribe to a calendar

| Field | Value |
| --- | --- |
| **ID** | UC-43 |
| **Name** | Subscribe to a calendar |
| **Actors** | User, Calendar provider |
| **Description** | The User adds an outside calendar by its private iCalendar address, shown read-only |
| **Preconditions** | The vault is unlocked and the device online |
| **Postconditions** | The subscription syncs, encrypted; each device fetches and caches its events |
| **Requirements** | FR-CA-08, FR-CA-09, FR-CA-10, FR-CA-11, FR-CA-12 |

**Main Flow**

1. The User enters a name and the calendar's private address, and picks a color.
2. In the web version, the app states that the server will see the calendar in transit.
3. The app fetches the feed: directly on installed apps, through the server's pass-through on the web.
4. The app parses the events, caches them and saves the subscription.
5. Each device refreshes the feed periodically and on request; the events show read-only.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The address is not `http` or `https` | The app refuses it |
| AF-02 | The address resolves to a private or local network (web version) | The server refuses it |
| AF-03 | The feed cannot be fetched or parsed | The app says why and does not save the subscription |
| AF-04 | The feed is too large or too slow (web version) | The server stops and answers with an error |
| AF-05 | A later refresh fails | The cached events stay, marked as possibly out of date |
| AF-06 | The web version has no Mosaic server | The app says subscribed calendars cannot be shown on the web without one; installed apps and the CLI still fetch them |

> **How it was built.** Subscribed calendars, on the calendar, lists the subscriptions with when this device last
> refreshed each, refreshes them and subscribes to another: a name (1 to 100 characters), the private address
> (`https` or `http`; a `webcal` one is refused, pointing to its `https` form) and a color of a palette of 8, the first
> unused preselected (owner's decision of 2026-12-10). The feed is fetched and read before anything is saved, within
> the same bounds everywhere: 10 MB, 20 seconds and 3 redirects (owner's decision of 2026-12-10), and up to 20,000
> events. Installed apps and the CLI fetch directly; the web version through `POST /api/calendar-feed`, open to signed-in
> full devices only, 60 fetches an hour per account, every hop's resolved addresses checked against private and local
> networks and connected to as checked, so DNS rebinding cannot pass; neither the address nor the feed is logged or
> kept. The feed is cached on each device alone, cleared at sign-out. Each device refreshes at start, every 30 minutes
> while open, once a sync brings a subscription it never fetched, and on request; Android does not refresh in the
> background. A failed refresh keeps the events, dashed and named possibly out of date. Events show in every view
> read-only, in their calendar's color, opened as plain text. The CLI adds `mosaic calendar subscribe`, `subscriptions`
> and `refresh`, and `mosaic calendar` refreshes feeds older than 30 minutes first.

---

### UC-44: Remove a subscription

| Field | Value |
| --- | --- |
| **ID** | UC-44 |
| **Name** | Remove a subscription |
| **Actors** | User |
| **Description** | The User removes an outside calendar |
| **Preconditions** | The subscription exists |
| **Postconditions** | The subscription and its cached events are gone from every device |
| **Requirements** | FR-CA-13 |

**Main Flow**

1. The User removes the subscription and confirms.
2. The app deletes it and its cached events; sync removes it from the other devices, which delete their
   caches.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User cancels | Nothing changes |

> **How it was built.** Each subscribed calendar has Remove, with a confirmation naming it; `mosaic calendar unsubscribe`
> does the same (`--yes` without a terminal). Removing deletes it at once (owner's decision of 2026-12-10): it passes
> through the Trash only on its way to its permanent deletion (UC-52), is never listed there and cannot be restored, and
> this device forgets its cached feed at once; its events leave every view. Each other device drops it and its feed at
> its next sync. The removal wins over a rename or color change another device had not synced (owner's decision of
> 2026-12-10): unlike FR-SY-27 and FR-SY-28, that change is dropped, in whichever order the two meet. A refresh in
> flight for a removed subscription caches nothing of it.

---

### 2.7 Pomodoro

---

### UC-45: Start a session

| Field | Value |
| --- | --- |
| **ID** | UC-45 |
| **Name** | Start a session |
| **Actors** | User, Other device |
| **Description** | The User starts a focus session, alone or for a work item, from the dashboard or the Pomodoro view |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | One running session exists with its end time; every full device shows it and has a notification scheduled |
| **Requirements** | FR-PO-01, FR-PO-02, FR-PO-03, FR-PO-04, FR-PO-05, FR-TD-09 |

**Main Flow**

1. The User presses Focus, or ▶ on a work item.
2. The app creates a running focus session with its end time (now plus the focus length), tied to the work
   item if one was chosen, and schedules a notification for the end.
3. Sync announces the session; each Other device shows the countdown computed from the end time and
   schedules its own notification.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A session is already running or paused | The app asks whether to stop it; on yes it stops it and starts the new one, on no nothing changes |
| AF-02 | The device is offline | The session starts locally and syncs when the connection returns |
| AF-03 | Notifications are not allowed on the device | The app asks for permission and shows the countdown anyway |

> **How it was built.** Focus, on the Today dashboard and the Pomodoro view (`/pomodoro`), starts a focus session on
> its own; ▶ on a task due or planned today starts one for it. Its length comes from the Pomodoro settings, the defaults
> 25, 5, 15 and 4 until UC-49 adds them. The session is an encrypted synced record with its end time; the countdown is
> computed from the clock. A session running or paused asks whether to stop it (AF-01): the stopped one is `Stopped`,
> never counted. Two sessions started on two devices offline (owner's decision of 2026-12-10): once a sync brings them
> together, every device keeps the later start (by id at the same instant) and marks the earlier `Stopped`, naming the
> later one, when it was still on at that start; its device says the session was stopped by one started later on the
> other device. A session's end rings: Android schedules it with the system as an exact alarm, firing under battery
> saving (owner's decision of 2026-12-10: `USE_EXACT_ALARM`, and `SCHEDULE_EXACT_ALARM` up to Android 12L), which
> makes UC-41's event reminders exact too; the desktop app and the web version notify while open, and on starting
> the end missed in the last 15 minutes; the CLI does not notify. The countdown shows before the permission is
> answered (AF-03). The CLI adds `mosaic focus` and `mosaic focus start [<task>] [--yes]`, and `mosaic today` shows
> the session. Agent devices are refused (§7).

---

### UC-46: Pause, resume or stop a session

| Field | Value |
| --- | --- |
| **ID** | UC-46 |
| **Name** | Pause, resume or stop a session |
| **Actors** | User, Other device |
| **Description** | The User pauses, resumes or stops the running session from any full device |
| **Preconditions** | A session is running or paused |
| **Postconditions** | Every device shows the session's new state; notifications match it |
| **Requirements** | FR-PO-06, FR-PO-07 |

**Main Flow**

1. The User pauses the session on any device; the app records the pause time and cancels the notification.
2. The User resumes it; the app sets a new end time from the remaining time and schedules the notification.
3. The User stops it; the app marks it stopped and cancels the notification.
4. Each change syncs live; the Other devices update their countdown and notifications.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Two devices change the session at the same time | The later change wins (record merge) |
| AF-02 | A device was offline | It applies the session's state when it reconnects |

> **How it was built.** Pause (Resume once paused) and Stop are on the running session, on the Today dashboard and
> the Pomodoro view; `mosaic focus pause|resume|stop` do the same. Pausing records the pause time and cancels the end's
> notification; resuming sets the end to the resume time plus the time left at the pause and schedules it again
> (Android's exact alarm, the in-app notifier elsewhere); stopping marks the session `Stopped`, never counted, with
> no question asked. Each change writes the state, the pause time and, on resume, the end together, so two devices
> changing the session at once (AF-01) end with the later change's whole state, paused exactly when a pause time is
> set; every stop clears it. A session past its end is not on: pause and stop refuse it, leaving it to UC-47. Pausing
> a paused session or resuming a running one is refused.

---

### UC-47: Finish a session

| Field | Value |
| --- | --- |
| **ID** | UC-47 |
| **Name** | Finish a session |
| **Actors** | User, Other device |
| **Description** | A session reaches its end; the end rings everywhere, the focus counts toward its work item, and a break is offered |
| **Preconditions** | A session is running |
| **Postconditions** | The session is completed; a focus session tied to a work item counts toward its estimate |
| **Requirements** | FR-PO-04, FR-PO-08, FR-PO-11 |

**Main Flow**

1. The end time arrives; every full device's scheduled notification rings, even in the background.
2. The first device to see it marks the session completed.
3. For a focus session tied to a work item, the app adds it to the work item's count shown against its
   estimate.
4. The app offers a short break, or a long break after the configured number of focus sessions; the User
   starts it or skips it.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | No device was running when the end passed | The next device to open marks it completed |
| AF-02 | The session was a break | The app offers the next focus session |
| AF-03 | The work item now exceeds its estimate | The count shows above the estimate |

> **How it was built.** Each device marks a session `Completed` once its end has passed: when it reads the sessions,
> at start, after each sync and at the end of the session shown, so a device opened later completes one that ended
> while none ran (AF-01), and two devices completing it at once write the same. Every full device's notification
> rings at the end, a break's saying the break is over. A completed focus session tied to a work item counts for it,
> counted from the sessions, never stored: "1 of 2 sessions" on the card, "3 of 4 done" in the task's details, above
> the estimate when past it (AF-03), and in `mosaic task show`. After a focus session the app offers a short break, or
> a long one once the focus sessions completed since the last long break, on the same local day, reach the settings'
> number (owner's decision of 2026-12-10: stopped sessions never count, a skipped break does not reset the count, a
> new day starts it again); after a break it offers the next focus session (AF-02). The offer is the device's own, not
> synced, and a skip is kept on that device. Breaks are sessions of their kind, for no work item. The CLI completes a
> passed session when it reads them, shows the offer, and adds `mosaic focus break [--short|--long]`.

---

### UC-48: Review focus history

| Field | Value |
| --- | --- |
| **ID** | UC-48 |
| **Name** | Review focus history |
| **Actors** | User |
| **Description** | The User sees how much focus time went where |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | None |
| **Requirements** | FR-PO-10 |

**Main Flow**

1. The User opens the focus history and picks a period.
2. The app sums the completed focus sessions per day, per project and per work item, and shows them.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | No sessions in the period | The app says so |
| AF-02 | A session's work item was deleted | Its time shows under "deleted work item" |

> **How it was built.** The focus history opens from the Pomodoro view (*Focus history*) on this week, and the User
> picks today, this week or this month, each with previous and next, or a range of days (owner's decision of
> 2026-12-10). Weeks start on Monday, as the calendar's (UC-40), and days are the device's local days. It sums the
> completed focus sessions only, never stopped ones or breaks, each on the local day it ended, per day, per project and
> per work item, with the total, in captioned tables; a session for no work item shows under "No work item". A session
> counts the length it was started with, which it keeps (`Length`, owner's decision of 2026-12-12), so a pause never
> counts as focus; one recorded before it was kept counts from its start to its end. A period with none says so
> (AF-01). Only a work item deleted for good, whose record this device no longer holds, shows under "Deleted work
> item"; one in the Trash keeps its title and project, marked "in the Trash" (AF-02, owner's decision of 2026-12-10).
> The CLI adds `mosaic focus history [--today|--week|--month|--from <date> --to <date>]`, with `--json`; an agent
> device is refused.

---

### UC-49: Adjust Pomodoro settings

| Field | Value |
| --- | --- |
| **ID** | UC-49 |
| **Name** | Adjust Pomodoro settings |
| **Actors** | User |
| **Description** | The User changes the focus and break lengths and the sessions before a long break |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | The settings sync and apply to the next session on every device |
| **Requirements** | FR-PO-09 |

**Main Flow**

1. The User opens the Pomodoro settings, showing 25, 5, 15 minutes and 4 sessions until changed.
2. The User changes them; the app validates and saves.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A value is below 1 | The app says why |
| AF-02 | A session is running | It keeps its end time; the settings apply from the next session |

> **How it was built.** The Pomodoro view links to *Pomodoro settings*, a form showing the current values, which are
> 25, 5 and 15 minutes and 4 sessions until changed. They are one record per vault, synced: its id is derived from
> the personal key, as the Inbox's is, so two devices creating it offline make one item, merged field by field, and a
> change writes only the values it changes. Each value is a whole number from 1 to a maximum (owner's decision of
> 2026-12-12): focus at most 240 minutes, each break at most 120, at most 12 sessions before a long break. A value
> outside it is refused with the reason, under its field, and nothing is saved (AF-01). A session reads the settings
> only when it starts, so a running or paused one keeps its end and its length (AF-02); the break offer uses the
> number in force when it is made. The settings cannot go to the Trash. The CLI adds `mosaic focus settings [--focus N]
> [--short-break N] [--long-break N] [--sessions N]`, with `--json`; an agent device is refused.

---

### 2.8 Trash

---

### UC-50: Delete to the Trash

| Field | Value |
| --- | --- |
| **ID** | UC-50 |
| **Name** | Delete to the Trash |
| **Actors** | User |
| **Description** | The User deletes a note, drawing, attachment, folder, work item, milestone or event; it goes to the Trash |
| **Preconditions** | The item exists |
| **Postconditions** | The item is trashed on every device and in the remote, with its deletion time |
| **Requirements** | FR-TR-01, FR-TR-05, FR-IS-11, FR-SY-27 |

**Main Flow**

1. The User deletes the item.
2. The app moves it to the Trash: a file leaves the vault folder for the app's Trash area, a record is
   hidden from every view.
3. Sync uploads a revision marking the item trashed with its deletion time.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A folder is deleted | Its contents go to the Trash with it |
| AF-02 | A project is deleted | As UC-31 |
| AF-03 | The Inbox | Cannot be deleted |
| AF-04 | A milestone is deleted | It is cleared from its issues |
| AF-05 | The device is an agent device | The CLI refuses: an agent device cannot delete |
| AF-06 | Another device changed the item before it synced the deletion | The change wins (FR-SY-27): the item comes back out of the Trash with both sides' changes, and this device says which device brought it back; a folder's other contents stay in the Trash |

> A file in the Trash leaves the vault folder for the device's Trash area, outside the vault, keeping its last content
> and original path; the folder a deletion empties stays. Text or strokes still waiting to be saved when another
> device's deletion arrives are saved and bring the item back. In the CLI, `mosaic note delete`, `mosaic drawing
> delete`, `mosaic attachment delete` and `mosaic folder delete` move an item to the Trash. Projects (AF-02), the
> Inbox (AF-03) and milestones (AF-04) come with their use cases.

---

### UC-51: Restore from the Trash

| Field | Value |
| --- | --- |
| **ID** | UC-51 |
| **Name** | Restore from the Trash |
| **Actors** | User |
| **Description** | The User brings back a deleted item within 30 days |
| **Preconditions** | The item is in the Trash and has not been purged |
| **Postconditions** | The item is back where it was, on every device |
| **Requirements** | FR-TR-02, FR-TR-03 |

**Main Flow**

1. The User opens the Trash, listing each item with its deletion date and days left.
2. The User restores an item.
3. The app puts it back, recreating its folder if needed, and sync uploads the restored revision.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A file with the same name now exists in the folder | The app restores it with a numbered name |
| AF-02 | A task's project no longer exists or is in the Trash | The task is restored to the Inbox: its first column, or its last when it is done, still done |
| AF-03 | A task's column no longer exists | The task is restored to its project's first column |
| AF-04 | An issue's or a milestone's project is in the Trash | The project is restored with it |
| AF-05 | An issue's or a milestone's project is gone for good | The app asks for an issue project to restore it into |
| AF-06 | A project's name or key now belongs to another project | The project is restored with the next numbered name or key (FR-PJ-13) |

> A folder deleted with its contents is one entry in the Trash and is restored whole; a folder that exists again is
> merged into, and only a file whose name is taken gets a number. Days left count calendar days in the User's time
> zone, 30 from the deletion. A restore never shows UC-50's notice that another device's change brought the item
> back. The Trash is not available to agent devices. In the CLI, `mosaic trash list` and `mosaic trash restore` list
> and restore entries. A project is one entry with its board and views (UC-31). Tasks, issues and milestones (AF-02 to AF-05) come with
> their use cases. An issue whose project is in the Trash is restored with it; one whose project is gone for good is
> restored into the issue project the User picks (`mosaic trash restore <entry> --project <key>`), numbered there on
> the next sync, and never into the Inbox (UC-62).

---

### UC-52: Delete permanently

| Field | Value |
| --- | --- |
| **ID** | UC-52 |
| **Name** | Delete permanently |
| **Actors** | User |
| **Description** | The User removes an item from the Trash for good, or empties the Trash |
| **Preconditions** | The item is in the Trash |
| **Postconditions** | The item and its history are gone from every device and the remote, which keeps only the fact that it was deleted |
| **Requirements** | FR-TR-04, FR-SY-28 |

**Main Flow**

1. The User deletes an item permanently, or empties the Trash, and confirms.
2. The remote deletes each item, its content and its history, and the change reaches the other devices.
3. Every device removes it from its Trash.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The device is offline | The app queues the deletion and runs it when online |
| AF-02 | The item belongs to another account | The server answers 404 |
| AF-03 | The device is an agent device | The CLI refuses, and the server answers 403: an agent device cannot delete |
| AF-04 | Another device restored the item first | The server refuses the deletion with 409; the item comes back and the app says it was restored on another device |
| AF-05 | Another device holds the item outside its Trash with changes not yet synced | That device keeps its version as a new item, at the same path or under a numbered name, and says why it came back (FR-SY-28) |

> The server keeps a deleted item's row as a tombstone (`Item.DeletedAt`) with a new revision number, so the change
> feed reports the deletion to devices that were offline; an upload over a tombstone answers 410, and the item's
> content answers 404. Deleting an item already deleted answers 404, which the app treats as done. A folder entry
> deletes its whole group. Text waiting in an open editor and strokes waiting in a canvas count as unsynced changes
> for AF-05. In the CLI, `mosaic trash delete <path|id>` and `mosaic trash empty` ask for confirmation at a terminal,
> or take `--yes`.

---

### UC-53: Purge expired Trash items

| Field | Value |
| --- | --- |
| **ID** | UC-53 |
| **Name** | Purge expired Trash items |
| **Actors** | Scheduler, Other device |
| **Description** | Once a day, every item trashed more than 30 days earlier is deleted: by the server's job, or in a folder or drive by the first full device to sync that day |
| **Preconditions** | The server is running, or a full device syncs through a folder or drive |
| **Postconditions** | No item trashed more than 30 days ago remains in the remote |
| **Requirements** | FR-TR-06, FR-TR-07 |

**Main Flow**

1. The server's daily job finds every item whose trash time is more than 30 days old.
2. It deletes each item, its stored content and its history, lowering the account's stored total.
3. It announces the removals; devices remove the items from their Trash at their next sync.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | An item was restored before the job ran | Its trash time is cleared, so it is not purged |
| AF-02 | Deleting a stored content file fails | The job logs it and retries on its next run |
| AF-03 | The vault syncs through a folder or drive | The first full device to sync each day deletes the expired items' files, and records the day so that other devices skip it |

> The server's job runs at 03:00 UTC and purges an item trashed more than `MOSAIC_TRASH_RETENTION_DAYS` (30) days
> earlier, in batches, through the same deletion as UC-52, so a device learns of it as of a permanent deletion and
> keeps its own unsynced changes as a new item (FR-SY-28). An item exactly 30 days in the Trash is kept, and running
> the job twice, or on two instances, deletes each item once. The Trash labels an item's last day "Last day", since
> it goes at the next run. For AF-03, a folder remote can purge expired files and record the day in `vault/purged`;
> running it on sync, and other devices noticing the files are gone, come with UC-56.
---

### 2.9 Remotes, Keys and Agents

---

### UC-54: Choose where to keep the data

| Field | Value |
| --- | --- |
| **ID** | UC-54 |
| **Name** | Choose where to keep the data |
| **Actors** | User |
| **Description** | When the app or the CLI first opens, the User chooses how the vault is kept: on this device only, a folder on this computer, Dropbox, OneDrive, or a Mosaic server |
| **Preconditions** | The app or the CLI opens with no vault on the device |
| **Postconditions** | The device has its key pairs and a vault with the Inbox and its *Board* view, kept on the device or connected to the chosen remote |
| **Requirements** | FR-RM-01, FR-RM-02, FR-VK-06, FR-VK-17, FR-VK-23, FR-PJ-03, FR-PJ-04, FR-VW-02 |

**Main Flow**

1. The app asks how to keep the data, offering a folder on this computer only on Linux and Windows, and a
   Mosaic server at an address, the hosted one by default.
2. On an installed app, the User picks the vault folder, empty or already holding notes such as an Obsidian
   vault; the CLI uses its own data folder.
3. The app creates the device's encryption and signing key pairs, the Inbox with its three columns and its
   *Board* view, and indexes the folder.
4. For a folder, Dropbox or OneDrive, the app connects to it (UC-56 to UC-58); for a Mosaic server, the User
   registers or signs in (UC-01 to UC-03).
5. If the remote holds no vault yet, the app continues to UC-09; if it does, to UC-10 or UC-11; on this
   device only, the app opens the Today dashboard with the vault unencrypted.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User picks *on this device only* in the web version | The app keeps the vault in the browser's storage and warns that clearing the site's data deletes it |
| AF-02 | The chosen folder cannot be read or written | The app says so and asks for another folder |
| AF-03 | The server address does not answer as a Mosaic server | The app says so and keeps the choice open |
| AF-04 | The User changes the answer later | The app continues in UC-55 |

> **How it was built.** A device that opens with no vault asks, as a radio group, where to keep the data: on this
> device only, or a Mosaic server; a folder on this computer (Windows and Linux), Dropbox and OneDrive are listed,
> each saying it comes later (UC-56 to UC-58). A server's address, the build's by default, is checked with
> `GET /api/about`, which must answer its version; one that does not answer, or not as Mosaic, is said and the
> question stays open (AF-03). The web version shows its own server read-only, since its content security policy
> reaches no other. On this device only, the vault has no passphrase, envelope or account: it is unencrypted in
> FR-VK-23's sense, its records kept by the same sync engine with a vault key and a personal content key that stay
> in the device's secure storage, signed by an identifier of the device's own. It opens on the Today dashboard with
> the Inbox and its *Board* view, numbers issues on the device, and never uploads; the web version warns first that
> clearing the site's data deletes it (AF-01). The Windows and Linux apps ask for the vault folder, which the shell
> checks it can read and write (AF-02); Android picks one through the Storage Access Framework. A device signed in,
> or holding a vault's keys, from before keeps the build's server and is never asked. The settings show the answer,
> changing it coming with UC-55 (AF-04), which must wrap the device-only keys for the account and register the
> device under a new identifier, earlier history naming the local one. The CLI adds
> `mosaic init [--keep device|server] [--server <url>]`; another command run before it exits 9 (`no-vault`), and
> with the vault kept on the computer the sync, sign-in, pairing and account commands exit 3 (`kept-on-device`).

---

### UC-55: Move the vault to another remote

| Field | Value |
| --- | --- |
| **ID** | UC-55 |
| **Name** | Move the vault to another remote |
| **Actors** | User, Other device |
| **Description** | The User moves the whole vault from one way of keeping it to another, such as from this device to a drive, or from the hosted server to a drive when a subscription ends |
| **Preconditions** | The device is an unlocked full device and online |
| **Postconditions** | The vault and its keys are in the new remote; the old remote records the move; every other device asks to be connected to the new remote |
| **Requirements** | FR-RM-05, FR-BL-10 |

**Main Flow**

1. The User chooses the new remote, and connects to it or signs in as in UC-54 step 4.
2. If the vault has no keys yet, the app creates them (UC-09); otherwise it stores the existing envelopes,
   wrapped content keys and device list in the new remote.
3. The app uploads every item to the new remote, showing its progress.
4. The app records the move in the old remote and stops using it.
5. Each Other device, at its next sync with the old remote, finds the move and asks the User to connect it
   to the new remote.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The new remote already holds a vault | The app refuses, so as not to mix two vaults |
| AF-02 | The upload is interrupted | The app resumes it at its next start; the old remote stays in use until the move completes |
| AF-03 | The vault exceeds the new remote's quota | The app says how much is over and stops before recording the move |
| AF-04 | The old remote is the hosted server after the subscription ended | The server still serves the vault for download until it deletes it (UC-76) |
| AF-05 | The User moves the vault back to this device only | The app keeps the vault on the device and stops syncing; the keys stay in secure storage |

> **How it was built.** The settings' *Change where the data is kept* and `mosaic move --keep device|server` move the
> vault between this device only and a Mosaic server, or between two servers; a folder, Dropbox and OneDrive are
> listed as coming later, each to add itself as a target and a source (the owner's decision of 2026-12-13). A server
> is checked and signed in to, or registered at, as in UC-54. A vault kept on the device gets its passphrase, recovery
> key and envelopes around the keys it already has, in the CLI too, which is the one case where the CLI wraps keys
> (UC-09); from a server, the envelopes, content keys and devices are copied. Every item is uploaded with *n of m*
> shown, signed by the moving device, and the old remote's devices go along as former devices (§4.5), named
> "<name> (before the move)". The old server records the move and refuses syncing and writes from then on, keeping
> the vault for download whatever the subscription (AF-04), and tells the online devices at once; a move never
> deletes the old copy, so moving back to an account that still holds it is refused (AF-01). An interrupted move
> resumes at the next start, the old remote in use meanwhile, and a cancelled one says what it left on the new
> remote (AF-02). Another device finding the move stops syncing and offers to connect to the new server, joining
> with the keys it holds when it was one of the vault's devices and they open the new remote's keys, else as UC-10,
> UC-11 or UC-13 do; after a move to one device only, it says "The vault was moved to <device> and no longer syncs."
> and offers to keep a copy as a vault of its own or to remove it (AF-05, the owner's decision). The web version
> reaches the new server in a move, started or followed there (the owner's decision of 2026-12-13): the target must
> allow the web version's origin (`MOSAIC_CORS_ORIGINS`), and the web version says so when it does not answer. The
> CLI exits 10 (`vault-moved`) on a moved vault. A device's comments written before a move are no longer its own to
> edit after it. Moving to a server taking payments, whose account has no subscription or grant, is refused before
> anything is sent (`move-subscription-required`): subscribing there comes first (UC-72).

---

### UC-56: Sync through a folder on the computer

| Field | Value |
| --- | --- |
| **ID** | UC-56 |
| **Name** | Sync through a folder on the computer |
| **Actors** | User, Other device |
| **Description** | The desktop app and the CLI on one Linux or Windows computer sync through an encrypted folder the User picks, with no account, drive or server |
| **Preconditions** | The device is the desktop app or the CLI on Linux or Windows |
| **Postconditions** | The folder holds the encrypted vault; each program sees the other's changes at once |
| **Requirements** | FR-RM-02, FR-RM-04, FR-SY-24, FR-SY-25, FR-DV-07, FR-DV-08 |

**Main Flow**

1. The User picks a folder for the remote, other than the vault folder.
2. The app writes there only encrypted items under random names, the envelopes, the wrapped content keys,
   the signed device list and the issue counters.
3. Each upload takes a short lock in the folder and writes the item only if its current revision is the one
   the change was based on.
4. Each program watches the folder and syncs the other's changes as they appear.
5. A second program joins with the passphrase (UC-10) or a pairing carried as files (UC-11).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The item changed since the change's base | The upload is refused as a conflict (UC-15 AF-01) |
| AF-02 | A lock is left behind by a program that stopped | The lock expires after a short time and the next writer takes it |
| AF-03 | The folder becomes unreachable | The app shows the sync state as failing with the reason and queues the changes |

> **How it was built.** The Windows and Linux apps and the CLI offer the folder, never the web version or Android. In
> the app, first open's *A folder on this computer* asks for the vault folder, then for the folder to sync through:
> the desktop shell refuses the vault folder, a folder inside it or holding it (links resolved, case ignored on
> Windows), checks it can be read and written, keeps the choice beside the vault folder's and admits it to the file
> access at every start. An empty folder gets a new vault (UC-09), one holding a Mosaic vault is joined, anything else
> is refused. `mosaic init --keep folder --folder <path>` does the same in the CLI, and creates the vault's keys in an
> empty folder, the one case besides UC-55's where the CLI makes keys, as no app may be there to make them first. The
> folder holds layout 1: `items/` with one file per revision named `<number>-<128 random bits>`, the number one above
> the revision it was based on, so a device refuses a revision whose number is not above the one it holds as it
> refuses a rollback from a server (FR-SY-24), and the count of an item's edits is visible there as it is to a server;
> `keys/` with the content keys wrapped by the vault key; `vault/envelopes`, `vault/devices`, `vault/purged`,
> `vault/moved` and `vault/lock`; and `pairing/<id>/` while a pairing runs. Every write takes the lock, made
> exclusively and naming its program; a lock older than 30 seconds is taken over (AF-02), a live one is waited for up
> to about 60 seconds, then the sync fails "the remote folder is locked by <program>" and the changes stay queued.
> Files are written whole, and an upload whose base is no longer the current revision is a conflict (AF-01). The
> desktop app watches the folder (one second's debounce); the CLI syncs at each command, having no process left to
> watch. Each device makes its own identifier, and the device list is signed by a full device and, for full devices,
> checked with a MAC keyed from the vault key; devices pair through files in the folder and are listed and removed
> there, renaming does not exist, and a removed device's key replacement comes with UC-59. A folder that is gone,
> unreadable, no longer permitted or no longer holding the vault fails the sync with that reason, the changes waiting
> (AF-03); a folder keeps no tombstones, so an item missing from a listing is removed here only when that listing was
> complete. A folder is also a move's source and target (UC-55).

---

### UC-57: Sync through Dropbox

| Field | Value |
| --- | --- |
| **ID** | UC-57 |
| **Name** | Sync through Dropbox |
| **Actors** | User, Drive, Other device |
| **Description** | The vault syncs, end-to-end encrypted, through Mosaic's app folder in the User's Dropbox, with no Mosaic account |
| **Preconditions** | The User has a Dropbox account |
| **Postconditions** | Mosaic's app folder holds the encrypted vault; changes reach the other online devices within 5 seconds |
| **Requirements** | FR-RM-03, FR-RM-04, FR-RM-07, FR-SY-24, FR-SY-25, FR-SY-26 |

**Main Flow**

1. The User chooses Dropbox; the app signs in with OAuth and PKCE, asking only for Mosaic's app folder (in
   the CLI, the User copies the code the browser shows), and keeps the tokens in secure storage.
2. The app writes there only encrypted items under random names, key envelopes, the signed device list,
   pairing files and the issue counters.
3. Each upload is conditional on the file's current revision.
4. The app waits on Dropbox's long polling and fetches the changed files as soon as it answers.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The file's revision changed since the change's base | Dropbox refuses; the app treats it as a conflict (UC-15 AF-01) |
| AF-02 | Dropbox limits the requests | The app waits at least as long as Dropbox asks, and shows the sync state as delayed |
| AF-03 | The sign-in expires or is revoked | The app asks the User to connect again and queues the changes |
| AF-04 | The User disconnects Dropbox | The app removes its tokens; the vault stays on the device |
| AF-05 | The Dropbox account is full | The app shows the drive's storage error |

> **How it was built.** Dropbox is offered by the web version, the Windows, Linux and Android apps and the CLI: in
> first open's question, `mosaic init --keep dropbox`, and as a move's source and target (UC-55), a device following a
> move into Dropbox after connecting it. Connecting is OAuth 2.0 with PKCE and offline access, scoped to Mosaic's app
> folder (`Apps/Mosaic`, the app being an "App folder" app): the web version goes to Dropbox's page and back to
> `/dropbox/callback`, the installed apps open it in the system browser and take the code on the fixed loopback
> address `http://127.0.0.1:53917/` (Dropbox matches redirect addresses exactly, port included; a port in use fails
> the connection, naming it), and the CLI prints the address and takes the code Dropbox shows. The tokens live only
> in secure storage, the web version's included. A build without the public app key (`VITE_DROPBOX_APP_KEY`) shows
> Dropbox as not configured. Dropbox holds the folder remote's layout 1 through the same code (UC-56), so the rollback
> rule, the signed device list, pairing files, the move record, the purge and the issue numbers are the same on both.
> **Step 3 and AF-01 hold as on a folder, not by Dropbox's update on a revision:** a revision is always a new file and
> none is ever overwritten, so no file's Dropbox revision stands for an item's current one. Every write takes the lock
> `vault/lock`, created with Dropbox's upload that refuses an existing file; under it the change's base is checked
> against the current revision in the listing, a stale base being the conflict of UC-15 AF-01; and the revision file
> is created the same way (decided while building it, in place of `mode: update`). Each change reaches the
> other online devices through Dropbox's long polling, within 5 seconds; the CLI syncs at each command. Dropbox
> limiting the requests, or its long polling asking to back off, is waited out at least as long as asked, the sync
> shown as delayed (AF-02); an expired access token is refreshed silently, and a refused refresh asks to connect
> Dropbox again, the changes queued (AF-03). *Disconnect Dropbox* in the settings and `mosaic dropbox disconnect`
> revoke the token when Dropbox answers and forget it in any case, the vault staying on the device unsynced until
> Dropbox is connected again (AF-04); a full Dropbox says so, the changes queued (AF-05). The tests use a local fake
> of Dropbox's HTTP API and never reach Dropbox; the real-account `drives` check is still to come.

---

### UC-58: Sync through OneDrive

| Field | Value |
| --- | --- |
| **ID** | UC-58 |
| **Name** | Sync through OneDrive |
| **Actors** | User, Drive, Other device |
| **Description** | The vault syncs, end-to-end encrypted, through Mosaic's app folder in the User's OneDrive, with no Mosaic account |
| **Preconditions** | The User has a Microsoft account with OneDrive |
| **Postconditions** | Mosaic's app folder holds the encrypted vault; changes reach the other online devices within 15 seconds |
| **Requirements** | FR-RM-03, FR-RM-04, FR-RM-07, FR-SY-24, FR-SY-25, FR-SY-26 |

**Main Flow**

1. The User chooses OneDrive; the app signs in with OAuth and PKCE, asking only for Mosaic's app folder (in
   the CLI, through the device code flow), and keeps the tokens in secure storage.
2. The app writes there only encrypted items under random names, key envelopes, the signed device list,
   pairing files and the issue counters.
3. Each upload is conditional on the item's current version tag.
4. The app checks the folder's delta every few seconds and fetches the changed files.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The item's version tag changed since the change's base | OneDrive refuses; the app treats it as a conflict (UC-15 AF-01) |
| AF-02 | OneDrive limits the requests | The app waits at least as long as OneDrive asks, and shows the sync state as delayed |
| AF-03 | The sign-in expires or is revoked | The app asks the User to connect again and queues the changes |
| AF-04 | The User disconnects OneDrive | The app removes its tokens; the vault stays on the device |
| AF-05 | The OneDrive account is full | The app shows the drive's storage error |

The design step of this use case starts with a spike that confirms OneDrive refuses an upload whose
version tag is stale; if it does not, the use case stops there and goes back to the owner.

---

### UC-59: Replace keys after removing a device

| Field | Value |
| --- | --- |
| **ID** | UC-59 |
| **Name** | Replace keys after removing a device |
| **Actors** | User, Other device |
| **Description** | After a device is removed, every key it held is replaced and what those keys protected is re-encrypted, so the removed device cannot read anything written afterwards |
| **Preconditions** | A device was just removed (UC-14) or taken off a project (UC-60); the current device is an unlocked full device |
| **Postconditions** | Every key the removed device held is replaced and retired; every affected item is re-encrypted; the remaining devices hold the new keys |
| **Requirements** | FR-VK-19, FR-VK-20, FR-VK-21, FR-DV-09 |

**Main Flow**

1. The app lists the keys the removed device held: the content keys of an agent device's projects, or, for
   a full device, the vault key and every content key.
2. For a full device, the User enters the vault passphrase; the app creates a new vault key, wraps it with
   the passphrase and a fresh salt, generates a new recovery key, shows it once and asks the User to confirm
   they saved it.
3. The app creates a new content key for each affected key, wraps it with the vault key, and seals it to
   each remaining device that held the old one.
4. The app re-encrypts every affected item with its new content key and uploads it, showing its progress.
5. When every item is re-encrypted, the app retires the old keys; the remote deletes them.
6. The Other devices receive the new keys at their next sync and continue.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The replacement is interrupted, the app quitting included | The app resumes it at its next start until it completes |
| AF-02 | Another device changes an item during the replacement | Sync merges as usual; the item is re-encrypted with the new key |
| AF-03 | The User does not confirm saving the new recovery key | The app does not continue past step 2 and asks again at its next start |
| AF-04 | The device goes offline | The replacement pauses and resumes when the connection returns |

> **How it was built.** The replacement runs on a full device right after it removes a device, and otherwise at the
> first sync after start or unlock of any full device that finds keys due, those left by earlier removals included
> (the removal of UC-14 had only recorded them); an agent device's keys are replaced without asking, as no
> passphrase is needed, and an agent device never replaces keys. A full device's removal makes due the vault key and
> every content key; an agent device's, its projects' keys. For the vault key the User enters the passphrase, checked
> first (in the CLI before the device is even removed, so a wrong one removes nothing), and sees the new recovery key
> once; nothing is kept or sent before *I saved it*, so an unconfirmed attempt leaves nothing behind and the next start
> asks again with a new key (AF-03). The device then claims the replacement, one at a time per vault for two minutes
> renewed while it runs, the other device being told who holds it; keeps the new keys in its secure storage before
> sending them; commits them in one step (a server's `PUT /api/vault/envelopes`; on a folder or Dropbox, under the
> lock, `sealed/<device>` files for the remaining devices, the removed device's deleted, the envelopes last), keys it
> did not hold being only wrapped again; re-encrypts every affected item with *n of m* shown, keeping each item's
> `changedAt`, history and authorship, the re-keying device only signing and uploading; and retires each old key once
> nothing the vault keeps uses it, the remote refusing before that. A revision a device refused (UC-15 AF-08) is
> superseded rather than re-signed: an item it holds gets its kept version uploaded under the new key, one it never
> accepted is checked again and, still refused, deleted for good, so that it cannot keep an old key in use. An
> interrupted or offline replacement resumes from the device's state, sending nothing twice (AF-01, AF-04). The other
> devices take the new keys at their next sync (`KeysChanged` on a server; the sealed files and the device list,
> whose MAC is checked again only when the envelopes name a newer vault key version, on a folder or Dropbox) and
> re-key their unsent changes before uploading them (AF-02). At the end the app offers to change the vault
> passphrase and, on a server, reminds the User to change the account password (FR-VK-22). In the CLI, `mosaic device
> remove` runs it and `mosaic keys replace` finishes keys left due. A vault with keys due cannot be moved (UC-55)
> until they are replaced; UC-60 replaces one project's key through the same code.

---

### UC-60: Change an agent device's projects

| Field | Value |
| --- | --- |
| **ID** | UC-60 |
| **Name** | Change an agent device's projects |
| **Actors** | User, Other device |
| **Description** | The User gives an agent device another project, or takes one away |
| **Preconditions** | The current device is an unlocked full device; the vault has an agent device |
| **Postconditions** | The agent device holds the content keys of exactly its projects; a project taken away has a new content key |
| **Requirements** | FR-DV-01, FR-DV-06, FR-VK-18, FR-SY-22 |

**Main Flow**

1. The User opens the agent device in the devices list (UC-14), which shows its projects.
2. To add a project, the app seals the project's content key to the agent device; the remote then sends it
   that project's items.
3. To take a project away, the app replaces that project's content key (UC-59) and seals the new key only to
   the devices that keep it.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User takes away the agent device's last project | The app offers to remove the device instead (UC-14) |
| AF-02 | The agent device is offline | It receives the change at its next sync |

> **How it was built.** A full device changes an agent device's projects from its entry in Account › Devices, which
> names them (*Change projects*: a checklist of the vault's projects, normal and issue projects alike), or with `mosaic
> device projects <device> --add <project> --remove <project>`; several changes are made in one edit, an agent device
> cannot make them (FR-CL-12), and on a server they need the connection, nothing changing offline. Projects are given
> first: each one's current content key is sealed to the agent device alone (`PUT /api/devices/{id}/keys`; on a folder
> or Dropbox, under the lock, its entry in the signed device list and its sealed file). Then each project taken away,
> in turn, loses its grant and has its key recorded as due (`DELETE /api/devices/{id}/keys/{keyId}`, or the folder's
> device list), and the same device replaces that key at once through UC-59, with *n of m* shown, sealing the new key
> only to the devices that keep the project; an interrupted replacement resumes as UC-59 AF-01. Both changes take
> UC-59's claim for that moment only, so they never interleave with a replacement. From then on the remote refuses the
> agent's uploads to that project and leaves its items out of the agent's feed. The agent device reads its keys at
> every sync (AF-02): a project given is read from the start of the feed, so its older items arrive too; a project
> taken away is dropped with its items, an item under a key whose successor it holds being re-keyed rather than
> dropped, and it says once how many unsent changes there were lost, then refuses commands on that project. Taking
> away the last project changes nothing and offers to remove the device instead (AF-01), as an agent device always
> keeps one (UC-11 AF-07). While building it, `mosaic device add --kind agent` was found never to offer a project; the
> CLI was fixed with this use case, and the app's *Add a device*, which has the same gap, is left for its own fix.

---

### 2.10 Issue Projects, Views and History

---

### UC-61: Create an issue

| Field | Value |
| --- | --- |
| **ID** | UC-61 |
| **Name** | Create an issue |
| **Actors** | User, Agent device |
| **Description** | The User or an agent creates an issue in an issue project, which gets its number on its first sync |
| **Preconditions** | An issue project exists and the device holds its key |
| **Postconditions** | The issue is in the project's first column, numbered once synced, with a first history entry |
| **Requirements** | FR-IS-01, FR-IS-02, FR-IS-03, FR-SY-23, FR-CL-08, FR-HI-01 |

**Main Flow**

1. The User creates an issue from a view of the project, the dashboard or the CLI (`mosaic issue create`),
   with a title and, optionally, a description, start and due dates, labels, an estimate, note links,
   subtasks and a milestone.
2. The app validates it and saves it in the project's first column as a draft, recording a signed history
   entry.
3. On its first sync, the app reads the project's issue counter, takes its number, and uploads the counter
   incremented, on condition that it is unchanged; then it uploads the issue with its number.
4. The app shows the issue as `#12`, and the CLI returns `app#12`.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The title is empty or longer than 200 characters | The app says why |
| AF-02 | The start date is after the due date | The app says why |
| AF-03 | Another device took the number first | The counter upload is refused; the app reads the current counter and tries again with the next number |
| AF-04 | The app is offline | The issue stays a draft, shown without a number, until the next sync |
| AF-05 | The CLI is offline | `issue create` fails unless `--draft` is given, which creates the draft |
| AF-06 | The project is a normal project | The app creates a task instead (UC-32) |

> **How it was built.** An issue is a work item of kind Issue with a task's details, created from *New issue* on an
> issue project's board, from the dashboard's *New task* (whose form becomes the issue form when an issue project is
> picked; the dashboard's entry for tasks, promised with M-05 in UC-32, comes with it), from a checklist line (UC-37)
> or with `mosaic issue create <project-key> --title …`. It is a draft until its first sync and is never uploaded
> without its number: the sync reads the project's issue counter, uploads it incremented on condition of the
> revision it read, retrying with the current counter when another device took the number (AF-03), and then uploads
> the issue numbered; drafts are numbered in the order they were made. A draft shows "Draft — no number yet" (AF-04).
> The CLI fails offline and creates nothing unless `--draft` is given (AF-05); on a normal project it creates a task
> and says so (AF-06). The milestone is set from UC-65, which builds milestones.
>
> Every change now records its item's history (FR-HI-01, owner's decision of 2026-12-12), from this use case on for
> what was built before it too: creating a work item, each change of one (edits and moves included), creating a
> project with its view, and renaming one. An entry is its own synced record, encrypted with the item's content key,
> holding each field's old and new value, one field as the item's merge keeps them (a label, a link or a subtask is
> one), signed by the device; one whose signature is not a device's of the vault that may make that change is
> rejected, as a revision is. Showing, undoing and removing history come with UC-69.

---

### UC-62: Edit an issue

| Field | Value |
| --- | --- |
| **ID** | UC-62 |
| **Name** | Edit an issue |
| **Actors** | User, Agent device |
| **Description** | The User or an agent changes an issue's details, milestone or project |
| **Preconditions** | The issue exists and the device holds its project's key |
| **Postconditions** | The issue holds the changes, recorded in its history, and syncs |
| **Requirements** | FR-IS-02, FR-IS-06, FR-IS-08, FR-HI-01 |

**Main Flow**

1. The User opens the issue (in the CLI, `app#12`) and changes any of its fields, sets or clears its
   milestone, or ticks or adds subtasks.
2. The app validates and saves the changes, recording a signed history entry with each field's old and new
   values.
3. If the User moved it to another issue project, the app puts it in that board's first column; it gets a
   new number there on its next sync.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A field is invalid | As UC-61 AF-01 and AF-02 |
| AF-02 | The milestone belongs to another project | The app offers only the project's milestones |
| AF-03 | Another device changed the issue meanwhile | Sync merges field by field, the later change to each field winning |
| AF-04 | An agent device moves the issue to a project it was not given | The CLI refuses |

> **How it was built.** Every detail of an issue is edited in its detail (*Edit issue*) or with `mosaic issue edit
> app#12` (a draft by its id), and its subtasks with `mosaic issue subtask`; each change records its history. Issues
> have a task's optional due time too (owner's decision of 2026-12-12). An issue moves only to an issue project, at
> the end of its board's first column, re-encrypted under its key and numbered there on the next sync; other devices
> see its old number until then. An issue keeps the project its number was given in (`NumberedIn`): one whose
> project differs is numbered again, so two devices moving it to two projects at once leave it numbered where the
> move won (AF-03). An agent device moves issues, and tasks, only between its own projects, and the CLI names the
> rule (AF-04, FR-CL-12). Restoring an issue from the Trash (UC-51 AF-04, AF-05) is built with it. The milestone is
> set from UC-65, which builds milestones.

---

### UC-63: Close or reopen an issue

| Field | Value |
| --- | --- |
| **ID** | UC-63 |
| **Name** | Close or reopen an issue |
| **Actors** | User, Agent device |
| **Description** | The User or an agent closes an issue as completed or not planned, moving it to the last column, or reopens it |
| **Preconditions** | The issue exists and the device holds its project's key |
| **Postconditions** | The issue is closed with its reason in the last column, or open outside it |
| **Requirements** | FR-IS-04, FR-IS-05 |

**Main Flow**

1. The User closes the issue, choosing *completed* or *not planned*.
2. The app moves it to its board's last column, records the reason and the time, and a history entry.
3. The User reopens it later; the app moves it to the first column and clears the reason.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User drags an open issue into the last column | It closes as *completed*; the reason can be changed |
| AF-02 | The User drags a closed issue out of the last column | It reopens in that column |
| AF-03 | The issue's milestone is open | The milestone's progress changes accordingly |

> **How it was built.** An issue shows its state, *Open*, *Closed — completed* or *Closed — not planned*, in place
> of a task's done box, and is closed or reopened from its detail, its card or `mosaic issue close <ref>
> [--not-planned]` and `mosaic issue reopen <ref>`. Closing moves it to the end of the last column with its reason
> and time; reopening on request moves it to the first column. Every way into the last column closes it as
> *completed* (a drag, the keys, `mosaic task move` or `task done`, or a column becoming last), and the reason then
> changes in place; every way out reopens it where it lands (AF-01, AF-02). Its number never changes. After a sync,
> an issue in the last column without a reason is settled as *completed* and one outside it loses its reason and
> time, without a history entry, as a task's done state is settled. An agent device closes and reopens issues in
> its projects. The milestone's progress comes with UC-65, which builds milestones.

---

### UC-64: Comment on an issue

| Field | Value |
| --- | --- |
| **ID** | UC-64 |
| **Name** | Comment on an issue |
| **Actors** | User, Agent device |
| **Description** | The User or an agent writes in an issue's thread, and edits or deletes a comment |
| **Preconditions** | The issue exists and the device holds its project's key |
| **Postconditions** | The thread holds the comment with its device and time, or no longer holds a deleted one, which stays in the history |
| **Requirements** | FR-IS-12, FR-IS-13, FR-IS-14 |

**Main Flow**

1. The User opens the issue, which shows its comments in order with each one's device and time, marking
   those written by agent devices.
2. The User writes a comment in Markdown (in the CLI, `mosaic issue comment app#12 "…"`).
3. The app saves it with the device and the time, and records a history entry.
4. The User edits or deletes a comment; a deleted comment is removed at once and stays in the issue's
   history.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The comment is empty or longer than 65,536 characters | The app says why |
| AF-02 | An agent device edits or deletes a comment another device wrote | The CLI refuses, and other devices would reject the change |

> **How it was built.** An issue's detail shows its thread in order, each comment with its device, marked when an
> agent device wrote it, its time and whether it was edited, rendered as Markdown; the CLI adds `mosaic issue
> comment <ref> "…"` (or `--body-file`, `--stdin`), `mosaic issue comments`, and `mosaic issue comment edit` and
> `delete`. A comment is a record of the issue's project. Deleting one uploads it emptied and marked deleted, never
> asking the server to delete (owner's decision of 2026-12-12), so an agent device deletes its own comments as it
> edits them, FR-SY-22 unchanged; the deletion wins over any edit, every device drops the comment at once, and its
> history entry keeps the text. A comment's history entries name its issue, for the issue's history (UC-69). An
> agent device's edit or deletion of another device's comment is refused by the CLI and rejected by the other
> devices, as a revision with a wrong signature is (AF-02).

---

### UC-65: Manage milestones

| Field | Value |
| --- | --- |
| **ID** | UC-65 |
| **Name** | Manage milestones |
| **Actors** | User, Agent device |
| **Description** | The User or an agent creates, edits, closes and reopens a project's milestones and follows their progress; the User deletes one |
| **Preconditions** | An issue project exists and the device holds its key |
| **Postconditions** | The project's milestones hold the changes, recorded in their history |
| **Requirements** | FR-IS-07, FR-IS-09, FR-IS-10, FR-IS-11 |

**Main Flow**

1. The User opens the project's milestones, listed with their state, due date and progress (closed issues
   over all of the milestone's issues).
2. The User creates a milestone with a title and, optionally, a description and a due date, or edits one.
3. The User closes a milestone, whether or not it has open issues, or reopens it.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The title is empty, longer than 200 characters, or used in the project ignoring case | The app says why |
| AF-02 | The User deletes a milestone | It goes to the Trash and is cleared from its issues |
| AF-03 | An agent device deletes a milestone | The CLI refuses |
| AF-04 | The milestone has no issues | Its progress shows as none |

> **How it was built.** An issue project's board opens its *Milestones*: open ones first by due date, undated after,
> then closed ones, each with its progress, the closed issues over all its issues not in the Trash, or "No issues"
> (AF-04); the CLI adds `mosaic milestone list|create|edit|close|reopen|delete`, a milestone named by its project key
> and title or its id. A milestone is a record of its project; two devices giving one title before syncing leave it
> to the milestone created first, the other numbered, as projects are (FR-PJ-13), and so is one restored or moved
> into a taken title. An issue's milestone is set when it is created or edited, from its project's open milestones
> (or the closed one it has); an issue moved or restored into another project loses it. A deleted milestone is
> cleared from its issues, those in the Trash too, and restored onto none of them; restoring follows UC-51 AF-04 and
> AF-05. A deleted issue project's milestones move or go to the Trash with its issues. An agent device's deletion is
> refused by the CLI and rejected by the other devices (AF-03). The dashboard and `mosaic today` list the open
> issues of the open milestones due today or overdue, by milestone (owner's decision of 2026-12-12: a closed
> milestone's are not), an issue due by its own date staying in the due list.

---

### UC-66: Manage a project's views

| Field | Value |
| --- | --- |
| **ID** | UC-66 |
| **Name** | Manage a project's views |
| **Actors** | User, Agent device |
| **Description** | The User shows a project as lists, tables, boards and roadmaps, each a named view with its own filters, sorting and grouping |
| **Preconditions** | The project exists and the device holds its key |
| **Postconditions** | The project has between 1 and 20 views, synced; it opens on the view last used on the device |
| **Requirements** | FR-VW-01, FR-VW-03, FR-VW-04, FR-VW-05, FR-VW-08, FR-VW-09, FR-TK-09 |

**Main Flow**

1. The User opens the project; the app shows the view last used on this device, or the first view.
2. The User adds a view, with a name and a type: list, table, board or roadmap.
3. The User sets the view's filters (state, column, tags or labels, milestone, dates, text), sorting and
   grouping; every view shows the same work items under its own settings.
4. The User renames a view, changes its type, or deletes it; the app saves the views as records of the
   project.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The project has 20 views | Adding is not offered |
| AF-02 | The project has 1 view | Deleting is not offered |
| AF-03 | The name is empty, longer than 50 characters, or used in the project ignoring case | The app says why |
| AF-04 | An agent device deletes a view | The CLI refuses |
| AF-05 | The CLI shows a view | It prints the view's work items as a list or a table, and as JSON with `--json` |

> **How it was built.** A project's screen switches between its views, opening on the one last used on the device
> (kept on the device, not synced) or else the first; views are in the order they were made, nothing reordering them
> yet. A filter matches any of its values, and a work item must match every filter: state, column, tags or labels
> (ignoring case), milestone, start and due date ranges of fixed days (an item without the date is outside), and
> text in the title or description. Views sort by title, start, due or creation, undated last, and group by column,
> state or milestone. A board view keeps its columns, a column filter hiding the others, and in a sorted board a
> card dropped lands at its column's end. Until UC-67 a table was read only, and until UC-68 a roadmap listed its dated
> items by date and the undated apart. A deleted view keeps its record, marked removed, as a column does (UC-30), and
> views merged from several devices follow the columns' rules: more than 20 kept until some are deleted, the one
> deleted last back when none is left, and the newer of two with one name numbered. An agent device's deletion is
> refused by the CLI and rejected by the other devices (AF-04). The CLI adds `mosaic view list|add|rename|type|edit|
> show|delete`.

---

### UC-67: Work in a table

| Field | Value |
| --- | --- |
| **ID** | UC-67 |
| **Name** | Work in a table |
| **Actors** | User |
| **Description** | The User edits work items' fields directly in a table view's cells, and chooses its columns |
| **Preconditions** | A table view of the project is open |
| **Postconditions** | The edited work items hold the changes, recorded in their history; the view holds its columns |
| **Requirements** | FR-VW-05, FR-VW-06 |

**Main Flow**

1. The User picks which fields are columns and in what order.
2. The User edits a cell: a title, a date, a column, labels, a milestone or an estimate.
3. The app validates and saves the change as an edit of the work item.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The value is invalid | The app keeps the old value and says why |
| AF-02 | The User sorts or filters by a column | The view keeps the sorting or filter |
| AF-03 | The User edits by keyboard only | Every cell can be reached and edited by keyboard |

> **How it was built.** A table view's *Table columns* adds any field, moves it left or right, removes it but the
> last, or goes back to the default columns, each a change of the view. A cell edits a title, start, due date and
> time, tags or labels, estimate, or an issue's milestone, saving as the item's detail does, with the detail's
> messages when a value is refused (AF-01); the Column cell moves the item as the board does, and the State cell holds
> a task's Done box (UC-34 AF-01, AF-02) or closes, re-reasons and reopens an issue (UC-63). The number and a task's
> milestone are read only, and a row's *Details* opens its detail. Header menus sort and filter by a column, setting
> the view's own sorting and filters (AF-02); rows stay in place while a cell is edited, then move with the focus,
> and a row the filter now hides is said to be gone, the focus on the row taking its place. The table is a grid with
> one tab stop: arrows, Home and End move, Enter or F2 edits, Enter or Tab saves, Escape cancels (AF-03). Leaving a
> cell saves it, and a sync meanwhile keeps what was typed. The CLI needs nothing new: `mosaic view edit --columns`,
> `task edit`, `issue edit` and `task move` do what a cell does.

---

### UC-68: Plan on the roadmap

| Field | Value |
| --- | --- |
| **ID** | UC-68 |
| **Name** | Plan on the roadmap |
| **Actors** | User |
| **Description** | The User lays out a project's work items and milestones on a timeline, changing their dates by dragging |
| **Preconditions** | A roadmap view of the project is open |
| **Postconditions** | The work items carry the dates set on the timeline |
| **Requirements** | FR-VW-07 |

**Main Flow**

1. The app draws a work item with a start and a due date as a bar, one with only a due date as a point, and
   a milestone with a due date as a marker with its issues grouped under it; items with no dates are listed
   beside the timeline.
2. The User drags a bar to move it, or its ends to change its start or due date.
3. The User drags an undated item onto the timeline, which gives it dates.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A drag would put the start after the due date | The app keeps them in order |
| AF-02 | The User zooms out or in | The timeline shows weeks, months or quarters |

> **How it was built.** The timeline counts days and marks today. An item with only a start date is a point at its
> start, saying it has no due date; a milestone without a due date still gathers its issues, with no marker, and
> closed milestones keep their markers unless the view's filter leaves them out. A roadmap ignores its view's sorting
> and grouping, keeping them for when the view changes type: an issue project's rows are always grouped by milestone,
> "No milestone" last, and a task project's are not grouped. Dates change as the item's detail changes them, keeping
> the due time and a repeating task's rule; a milestone's marker changes its due date. A point grows a start handle
> to become a bar. An undated item placed on a day becomes a bar one zoom unit long (a week, a month or three months);
> by Enter or a click it starts today. The zoom (months at first) and the first day shown are kept on the device for
> each view. Every shape can be moved from the keyboard: Left and Right by a day, with Shift by a week, Alt for the
> start alone and Alt+Shift for the due date alone, each change announced. Drags follow the pointer, by mouse or
> touch, and Escape cancels one. The CLI's `mosaic view show` keeps listing a roadmap's items by date.

---

### UC-69: Review and undo an item's history

| Field | Value |
| --- | --- |
| **ID** | UC-69 |
| **Name** | Review and undo an item's history |
| **Actors** | User |
| **Description** | The User reviews who changed what in an item, or everything a device such as an agent changed, and undoes a change |
| **Preconditions** | The vault is unlocked on a full device |
| **Postconditions** | An undone change is reversed by a new change, itself recorded in the history |
| **Requirements** | FR-HI-02, FR-HI-03, FR-HI-04, FR-HI-05 |

**Main Flow**

1. The User opens an item's history, newest first, with each entry's device and time, agent devices marked;
   or a device's recent changes across the vault.
2. The User picks a change and undoes it.
3. The app makes the opposite change and records it as a new entry.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A field the undo would restore has changed since | The app warns and asks whether to restore it anyway |
| AF-02 | The change was a deleted comment | Undoing writes the comment back |
| AF-03 | An entry is older than 1 year | It is no longer listed; the devices remove it |
| AF-04 | An agent device asks to undo | The CLI refuses |

> **How it was built.** A task's or an issue's detail, a milestone, a project's board and a view open a *History*
> panel, 50 entries at a time, each field's old and new values in words; an issue's lists its comments' entries too.
> The device list and an entry's device open *Changes by this device*, across the items the device holds keys for.
> An undo changes back every field of its entry through the item's own edits, and its entry names the one undone, so
> an undo can be undone. Undoing a creation moves the item to the Trash after asking; undoing a move to the Trash
> restores it as UC-51 does; undoing a move between projects moves it back, unless the project is gone; a value the
> item no longer allows, or an item in the Trash, is refused with the reason. Undoing a comment's deletion writes it
> back, its edit restores the old text, and its writing deletes it (AF-02). AF-01 compares every field the user
> edits, never restoring a number, a kind or a creation time. Full devices remove entries past a year at sync, and an
> agent device, which may read its projects' histories, is refused an undo by the CLI (AF-04). The CLI adds
> `mosaic history task|issue|milestone|project|view`, `history device` and `history undo [--anyway]`.

---

### 2.11 Command-Line Interface

---

### UC-70: Set up the CLI

| Field | Value |
| --- | --- |
| **ID** | UC-70 |
| **Name** | Set up the CLI |
| **Actors** | User, Agent device, Other device |
| **Description** | The User installs the `mosaic` executable, joins the vault as a full device or as an agent device, and uses Mosaic from a terminal or hands it to an agent |
| **Preconditions** | A Linux or Windows computer; the vault has a remote and an unlocked full device |
| **Postconditions** | The CLI is a device of the vault, with its own data folder, its keys in the keychain or a key file, and answers commands in text or JSON |
| **Requirements** | FR-CL-01, FR-CL-02, FR-CL-03, FR-CL-05, FR-CL-06, FR-CL-07, FR-CL-09, FR-CL-10, FR-CL-11, FR-CL-12 |

**Main Flow**

1. The User downloads the `mosaic` executable for the platform and runs `mosaic init`.
2. The CLI asks where the data is kept (UC-54) and joins with a typed pairing code (UC-11), as a full or an
   agent device, or as a full device with the passphrase (UC-10).
3. The CLI keeps its keys and device session in the system keychain.
4. The User or an agent runs commands that each do one thing and return, such as `mosaic today`,
   `mosaic issue list --project app` or `mosaic issue comment app#12 "…"`, addressing projects by key,
   issues as `app#12` and other items by an 8-character identifier prefix.
5. The CLI syncs before answering a read and after a write, and answers in JSON with `--json`, with a
   non-zero exit status on any error.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | There is no system keychain, as on a headless server | The CLI offers a key file readable only by its user, after warning that it is weaker; without the User's opt-in it stops |
| AF-02 | The input is not a terminal, or `--no-input` is given, and a value is missing | The CLI fails with a message naming the option to pass, without waiting |
| AF-03 | A prefix matches more than one item | The CLI refuses and lists the matches |
| AF-04 | The CLI is an agent device and a command reaches outside its projects or deletes | The CLI refuses, naming the rule |
| AF-05 | The remote does not answer in time | The CLI answers from its own data and says it may be out of date |
| AF-06 | The User asks for help | The CLI prints the command's usage, options and examples |

> **How it was built.** The CLI grew with every use case; this one checked each step and requirement against it and
> closed what was missing. The release attaches `mosaic-cli-<version>-linux-x64.tar.gz` and `-windows-x64.zip`, each the
> executable with its keychain add-on, and the CLI's README says how to install them. `mosaic init` asks where the data
> is kept and then joins: by a pairing code (`--pair-code`, a full or an agent device) or as a full device with the
> passphrase (`--email --password-stdin` on a server, `--passphrase-stdin` on a folder or drive); with `--no-input` and
> no way to join given, it keeps the answer and says how to join (`joined: false`). Without a keychain it stops, naming
> `MOSAIC_CLI_KEY_FILE=1`, the opt-in to a key file readable only by its user (AF-01). Every item other than a project
> or an issue is taken by a prefix of at least 8 characters of its identifier, notes, drawings, folders and attachments
> also by their path; a shorter prefix is refused naming the rule, and a prefix or path matching several items is
> refused listing them, in JSON as the error's `matches` (AF-03). A read that could not reach the remote within 15
> seconds answers from the CLI's data with `outOfDate` (AF-05). Every command's help gives its usage, options, examples
> and JSON shape, the one error shape included, and a test walks every command so none goes without them (AF-06);
> `mosaic help <command>` prints the same. On an agent device a project not given to it is refused naming the rule,
> without saying whether it exists (AF-04). The CLI offers what the app does but drawing on a canvas, approving a
> pairing, Google sign-in and creating a server account's vault (made in the app, UC-09), and OneDrive until UC-58 is
> built; its commands for plans and billing come with UC-71 to UC-77. Diagrams are listed and exported as PNG, SVG or
> their Mermaid source. Without a terminal, a sign-in waiting for its emailed code keeps its challenge in the keychain
> or key file, so that `mosaic sign-in --code`, `--recovery-code` or `--resend-code` can finish it from a later command
> (owner's decision of 2026-12-14); it is deleted once used, refused, expired or replaced, and at sign-out.

---

### 2.12 Paid Hosting

---

### UC-71: Read the plans and policies

| Field | Value |
| --- | --- |
| **ID** | UC-71 |
| **Name** | Read the plans and policies |
| **Actors** | Visitor, User |
| **Description** | Anyone reads the public page with Mosaic's features, the plans and prices, the terms, the refund policy and the privacy notice, and a User sees the plans in the app |
| **Preconditions** | None |
| **Postconditions** | None |
| **Requirements** | FR-BL-01, FR-BL-13, FR-BL-14 |

**Main Flow**

1. The Visitor opens the public page served by the web version's host.
2. The page shows the features, the plans (storage, item size, monthly and yearly prices in USD and BRL),
   the terms, the refund policy and the privacy notice.
3. In the app, connected to a server, the User opens the plans; the server says payments are enabled and
   returns the plans and prices.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The server is self-hosted with payments disabled | The server says so; the app shows no plans, only the server's limits |
| AF-02 | The server cannot be reached | The app says the plans cannot be shown now |

> **How it was built.** The server keeps the plans of §4.9.1 in one catalog in its code, and the app another tested
> against the same table; Moneta's price ids stay in the server's configuration and are never shown. `GET
> /api/server`, anonymous and cached for five minutes, answers whether payments are enabled, the plans with their
> storage, item size and monthly and yearly prices, and, payments disabled, the server's own limits instead, null
> where there is none (AF-01). The prices are read from Moneta's catalogue, in BRL and USD, kept for an hour, and
> empty until Moneta first answers. A server with payments enabled and a Moneta setting missing or malformed refuses
> to start, naming the setting (IR-24). In the app, Account › Plans shows the plans, or this server's limits, or that
> the plans cannot be shown now with *Try again* (AF-02); `mosaic plans` answers the same, exiting 6 when the server
> cannot be reached; a vault kept without a server has no plans. The public page is five pages (features, prices,
> terms, refund policy, privacy) rendered from the app's own components into static HTML when the web version is
> built, readable without JavaScript, and shown by the app at the same paths; the privacy notice shown before
> registration is the privacy page's text. The features name only what is built. The terms, the refund policy and the
> privacy notice say only what the requirements fix, each with a note that the Owner's full text replaces it before
> the hosted service opens.
>
> Under #162 the prices come from Moneta's catalogue through `ArturRios.Billing`, read at most once an hour and the
> last ones served while Moneta cannot be reached. The app shows each price in both currencies, as `$4 / R$19,90`,
> and *Price at checkout* for a plan not yet priced. The public page names the Owner as the seller, Moneta as the
> Owner's own billing system and Stripe as the card processor, takes cards only and has a *Late payments* section;
> the Owner approved that wording on 2026-12-17.

---

### UC-72: Subscribe to a plan

| Field | Value |
| --- | --- |
| **ID** | UC-72 |
| **Name** | Subscribe to a plan |
| **Actors** | User, Moneta |
| **Description** | A User of the hosted server pays for a plan through Moneta's hosted checkout and starts syncing |
| **Preconditions** | The device is signed in to the hosted server; the account has no active subscription or grant |
| **Postconditions** | The account has an active subscription; uploads are accepted within the plan's limits |
| **Requirements** | FR-BL-02, FR-BL-03, FR-BL-04 |

**Main Flow**

1. The User picks a plan and a period, monthly or yearly.
2. The server starts a Moneta checkout for that plan and period, carrying the account's public identifier as its
   reference and, when Heimdall verified it, the account's email, which the checkout shows and does not let change;
   the app opens Moneta's hosted checkout. Without a verified email the User types one there, and an email that is
   already a Moneta customer's is sent a code to confirm first.
3. The User pays on Moneta's page by card, in BRL or USD as the billing country settles. Pix comes with a later
   release of Moneta's.
4. Moneta sends the server its events, which the server applies once their signature is verified (UC-75).
5. The server announces `SubscriptionChanged`; the app shows the plan and starts syncing (UC-15).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User closes the checkout without paying | Nothing changes; the app keeps offering the plans |
| AF-02 | The payment fails | Moneta says so on its page; nothing changes on the server |
| AF-03 | The event has not arrived when the checkout closes | The app shows the subscription as pending and refreshes it when `SubscriptionChanged` arrives |
| AF-04 | The account already has an active subscription | The app offers to change the plan instead (UC-73) |

> **How it was built.** Account › Plans offers *Subscribe* for each plan and period on a server taking payments, and
> `mosaic subscribe <plan> --period monthly|yearly` does the same; until then the sync status says syncing through that
> server needs a plan and links to the plans, the vault working on the device meanwhile. No payment data passes
> through Mosaic. After opening a checkout the app shows the subscription as waiting, refreshing it every few seconds,
> on reconnecting and on `SubscriptionChanged`, until it is active (AF-03), then shows the plan and syncs at once, the
> uploads refused meanwhile going up; *I closed the checkout without paying* ends the wait, and the plans stay offered
> whatever happens on the checkout's page (AF-01, AF-02). With a grant that accepts uploads, or a paid subscription
> that is live, an unpaid one included, the server refuses a checkout (409), the app shows the current plan without
> *Subscribe*, and the CLI exits 8 with `subscription-exists` (AF-04). Checkouts are limited to 20 an hour per account.
>
> Under #162 the server asks Moneta for a hosted checkout through `ArturRios.Billing`, with the account's public
> identifier as its reference, proved in the checkout's metadata, and answers its address. The app opens it in the
> system browser on Windows, Linux and Android and in a new tab on the web, and the CLI prints it and opens it at a
> terminal; each accepts only an `https` address on a host name. Moneta sends the User back to one of two static
> pages of the web version's host, `/subscribed` and `/checkout-closed`, which say to go back to Mosaic. An unpaid
> subscription is refused a checkout with a message to pay the bill first, the CLI exiting 8 with
> `subscription-unpaid`, and Moneta out of reach answers 503.

---

### UC-73: Change the plan

| Field | Value |
| --- | --- |
| **ID** | UC-73 |
| **Name** | Change the plan |
| **Actors** | User, Moneta |
| **Description** | A Subscriber moves to another plan or period: a bigger plan or a longer period applies at once, a smaller plan or a shorter period at the next renewal, as Moneta times it |
| **Preconditions** | The account has an active paid subscription |
| **Postconditions** | The subscription has the new plan, or Moneta holds the change for the next renewal |
| **Requirements** | FR-BL-05, FR-BL-06, FR-BL-07 |

**Main Flow**

1. The User picks another plan or period; the app says when it applies and the new price.
2. For a smaller plan, the server checks that the stored data fits it.
3. The server sends the change to Moneta. A bigger plan on the same period applies at once, Moneta charging the
   prorated difference, and a longer period applies at once, with credit for the unused time; a shorter period,
   or a smaller plan on the same period, is scheduled for the next renewal. Moneta's event applies the new plan
   or records the scheduled change (UC-75).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User changes the plan in Moneta's customer area | The server sees the change only when Moneta applies it (UC-75), so a change scheduled there is neither shown nor warned about beforehand; a smaller plan the data does not fit then refuses uploads until it does |
| AF-02 | The stored data does not fit the smaller plan | The server refuses the change and says how much to delete |
| AF-03 | The data grows past the smaller plan before it applies | A set number of days before the renewal, the server warns the devices; when Moneta applies the smaller plan it applies anyway, uploads are refused until the data fits, and the app says how much to delete |
| AF-04 | The User keeps the current plan instead of a scheduled change | The server sends the current price to Moneta, which clears its scheduled change, and clears it too |

> **How it was built.** Account › Plans offers *Change to …* for every other plan and period, and `mosaic subscription
> change <plan> --period monthly|yearly` does the same, asking at a terminal unless `--yes` is given. A smaller plan
> is accepted only when the stored data fits it, else the server says how much to delete (AF-02). From the set number
> of days before the renewal, when the data no longer fits the smaller plan, the devices are warned how much to
> delete; when the smaller plan applies, uploads past its quota are refused (AF-03). *Keep my plan* and `mosaic
> subscription keep` clear a scheduled change (AF-04). The preview says when a change applies and its new price,
> without asking Moneta. One change is scheduled at a time; a grant, or a past-due, unpaid or cancelled subscription,
> offers no change, and says why. Changes are limited to 30 an hour per account; previews spend none.
>
> Under #162 the server sends every change to Moneta at once: Moneta times it, and a change it holds for the renewal
> is recorded as the scheduled change until Moneta's event applies it, so Mosaic keeps no job of its own to send it
> later; the downgrade warning stays Mosaic's. Keeping the plan sends the current price, which clears Moneta's
> scheduled change. The preview shows the catalogue price, never a prorated amount, and spends none of the limit.
> Moneta refusing a change answers 409 `change-refused`, and Moneta out of reach 503 `billing-unavailable`.

---

### UC-74: Manage billing in Moneta's customer area

| Field | Value |
| --- | --- |
| **ID** | UC-74 |
| **Name** | Manage billing in Moneta's customer area |
| **Actors** | User, Moneta |
| **Description** | A Subscriber updates the payment methods, reads bills and receipts, pays an overdue bill, asks for a refund or cancels, in Moneta's customer area |
| **Preconditions** | The account has a paid subscription |
| **Postconditions** | Moneta holds the change; a cancelled subscription keeps its plan until the end of the period paid |
| **Requirements** | FR-BL-08, FR-BL-15 |

**Main Flow**

1. The User chooses to manage billing; the server asks Moneta for a session link to its customer area, which
   the app opens.
2. The User updates the payment methods, reads bills and receipts, pays an overdue bill, or cancels the
   subscription.
3. Moneta sends the server events of any change to the subscription (UC-75).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User cancels | The subscription shows as cancelled and active until the end of the period paid, then ends when Moneta reports it (UC-76) |
| AF-02 | The User asks for a refund | Moneta's rules apply: within 7 days of a payment, the customer area refunds it in full and Moneta cancels the subscription at once, which then ends (UC-75, UC-76); any other refund is the Owner's call in Moneta |
| AF-03 | The payment is overdue and Moneta has suspended the subscription | The app says so and opens the customer area to pay the bill; once Moneta reports it paid, syncing resumes (UC-75) |

> **How it was built.** Account › Plans, for a paid subscription, offers *Manage billing*, and `mosaic subscription
> portal` does the same; a grant has nothing to manage. Each click asks the server for a new link, which is temporary
> and never stored or logged. The app reads the subscription again when it comes back into view after opening the
> customer area, and on `SubscriptionChanged`, so a cancellation shows as cancelled and active until the end of the
> period paid (AF-01). Links are limited to 20 an hour per account.
>
> Under #162 the link is a session link to Moneta's customer area for the account's Moneta customer, opened as the
> checkout is, and Moneta's customer area links back to the web version's `/billing-done` page. It is offered for an
> unpaid subscription too, as *Pay the overdue bill* (AF-03), and Account › Plans says that within 7 days of a
> payment its refund is asked for there (AF-02). Moneta out of reach answers 503.

---

### UC-75: Apply a Moneta event

| Field | Value |
| --- | --- |
| **ID** | UC-75 |
| **Name** | Apply a Moneta event |
| **Actors** | Moneta, Scheduler |
| **Description** | The server applies an event from Moneta about a subscription, once, after its signature is verified |
| **Preconditions** | Payments are enabled on the server |
| **Postconditions** | The account's subscription matches Moneta's; the event is recorded as processed |
| **Requirements** | FR-BL-04, FR-BL-15, FR-BL-16 |

**Main Flow**

1. Moneta sends an event: a subscription created, updated, renewed, past due, suspended, reactivated or
   cancelled, or another event, which the server answers without acting on.
2. `ArturRios.Billing.Moneta` verifies its Standard Webhooks signature and its timestamp with the integration's
   webhook secret.
3. The server finds the account by the reference the checkout carried, once its proof verifies, or by the
   Moneta subscription the account holds, and applies the subscription's plan, period, status (§4.9.2 of the
   System Requirements Document), period end and scheduled change.
4. The server records the event as processed, answers Moneta, and announces `SubscriptionChanged` to the
   account's devices.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The signature does not verify, or the timestamp is more than 5 minutes off | The server refuses it and changes nothing |
| AF-02 | The event was already processed | The server answers success and changes nothing |
| AF-03 | Events arrive out of order | The server applies them in the order they occurred |
| AF-04 | The event names no Mosaic account: another app's of the same seller, or an account since closed | The server answers it and records nothing |
| AF-05 | A renewal fails | The subscription shows as past due and the app says the payment is late; syncing continues while Moneta retries |
| AF-06 | Moneta suspends the subscription | Uploads are refused and nothing is scheduled for deletion; the app says the payment is overdue and how to pay it in Moneta's customer area (UC-74); when Moneta reports it paid, syncing resumes |
| AF-07 | Moneta cancels the subscription, whatever the cause | A cancellation at the end of the period shows as cancelled until then; one that ends it now ends it (UC-76) |
| AF-08 | A cancelled, past-due or unpaid subscription is still not ended a day past its period end | The daily job reads it back from Moneta and, when Moneta answers that it has ended, ends it (UC-76): a cancelled one at its period end, a past-due or unpaid one then |

> **How it was built.** It was built before UC-72, whose step 4 it is. The account's devices are told
> `SubscriptionChanged`, and `GET /api/subscription` answers the subscription, its scheduled change, the vault's
> deletion date and the limits.
>
> Under #162 Moneta's events arrive at `POST /api/billing/events`, limited to 120 a minute, and
> `ArturRios.Billing.Moneta` verifies them (AF-01). Only `subscription.*` events are applied, each recorded by its
> id in `billing_event` (AF-02), and an event older than the last one applied is skipped (AF-03); the save is
> retried three times. An event that names no Mosaic account is answered, never recorded, counted in
> `mosaic.billing.events` as `unknown-subscription` and logged without identifiers (AF-04). Moneta's Suspended is
> stored as Unpaid: uploads are answered 402 with the payment overdue, nothing is scheduled for deletion, and the
> app pauses syncing without retrying until `SubscriptionChanged` or Sync now, the changes waiting on the device
> (AF-06); `mosaic sync` exits 8 with `payment-overdue`. The daily `subscription-end` job reads back a cancelled,
> past-due or unpaid subscription still not ended a day past its period end (AF-08); the owner asked on 2026-12-18
> that past-due and unpaid ones be read back too, so a lost event never leaves one paused for good.
> `/internal/health` has a `billing` check.

---

### UC-76: End a subscription

| Field | Value |
| --- | --- |
| **ID** | UC-76 |
| **Name** | End a subscription |
| **Actors** | Scheduler, User |
| **Description** | When a subscription ends, syncing stops, every device keeps its data, and the server keeps the encrypted vault for 30 days before deleting it |
| **Preconditions** | A subscription ended: Moneta reported it cancelled, whatever the cause, or a grant reached its end or was removed |
| **Postconditions** | The server accepts no uploads from the account; after 30 days without a new subscription, the vault is deleted from the server and the account stays |
| **Requirements** | FR-BL-09, FR-BL-10 |

**Main Flow**

1. The server marks the subscription ended, stops accepting uploads and sets the date it deletes the vault,
   30 days later.
2. The app keeps working on the device and offers to subscribe again (UC-72) or to move the vault to another
   remote (UC-55), showing the deletion date.
3. On that date, the server's daily job deletes the account's items, revisions and keys.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User subscribes again within 30 days | The deletion date is cleared and syncing resumes |
| AF-02 | The User moves the vault to another remote | The server serves the vault for download until the move completes |
| AF-03 | The account is closed meanwhile | Everything is deleted at once (UC-08) |

> **How it was built.** One rule decides that a subscription ended, for what `GET /api/subscription` shows, for
> whether uploads are accepted and for the daily jobs: Moneta reported it cancelled (UC-75), or a grant is past its
> end. A past-due or unpaid subscription never ends here: Moneta ends it once its retries and its suspension run out,
> and its event, or the daily read-back of UC-75's AF-08, ends it then. The sync status and Account › Plans say syncing stopped, the data stays on the device and the
> day the server deletes its copy, with Subscribe again (AF-01) and Move the vault (AF-02), and `mosaic sync` exits 8
> with `subscription-ended`. On that day the `ended-vault-deletion` job checks again, under the subscription's
> concurrency token, that no subscription is live, deletes the items, revisions, content keys, envelopes, grants and
> pairings, sets the stored bytes to 0 and the account's `VaultDeletedAt`, and then erases the stored contents; it
> logs counts only. The account stays (AF-03: closing it before then deletes everything at once, UC-08). Afterwards
> the server answers 410 `vault-deleted` for the vault, the change feed and the keys, and each device stops syncing
> for good, across restarts, keeping its data. What follows was decided while building it and is the owner's to
> change: a full device that holds the vault can upload it again once a subscription is live, under a passphrase
> chosen then and a new recovery key, the old one no longer working; the vault key and content keys stay the ones the
> devices hold, the first device to upload wins, and the other full devices catch up by themselves, sending what the
> server lacks. A device signing in over a deleted vault is told to upload it from a device that holds it, never
> offered a new empty vault, which the server refuses; with no device holding it, closing the account is the only way
> to start over. An agent device lost its projects' keys with the deletion and is given its projects again from a full
> device (UC-60).
>
> Under #162 a paid subscription ends only on Moneta's cancellation that ends it now, or on the daily read-back of
> UC-75's AF-08; a subscription cancelled at the end of its period keeps accepting uploads until then, and only a
> grant ends by Mosaic's own clock.

---

### UC-77: Grant or remove a plan

| Field | Value |
| --- | --- |
| **ID** | UC-77 |
| **Name** | Grant or remove a plan |
| **Actors** | Owner |
| **Description** | The Owner gives an account a plan for free, until a date or with no end, or removes it |
| **Preconditions** | The Owner's device is signed in to the hosted server as Scope Admin of Mosaic's scope; that sign-in, which Heimdall makes without a scope ID (Heimdall FR-AU-02), is designed with this use case |
| **Postconditions** | The account has the granted plan, or no grant |
| **Requirements** | FR-BL-11 |

**Main Flow**

1. The Owner runs `mosaic admin grant` with the account's email, the plan and an optional end date.
2. The server checks the caller is the Owner, finds the account, and records the grant as an active
   subscription.
3. The account's devices receive `SubscriptionChanged` and start syncing.
4. The Owner removes a grant with `mosaic admin grant --remove`; the subscription ends (UC-76).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The caller is not the Owner | The server answers 403 |
| AF-02 | No account has the email | The server says so |
| AF-03 | The account has a live paid subscription, an unpaid one included | The server refuses the grant until it ends |
| AF-04 | A grant reaches its end date | The subscription ends (UC-76) |

> **How it was built.** The Owner's sign-in, which UC-02 and UC-04 leave to this use case, is an explicit choice,
> never a fallback: "Sign in as the server's owner" in the app and `mosaic sign-in --owner` send `owner: true`,
> which the server relays to Heimdall without a scope ID (Heimdall FR-AU-02) and accepts only for the Scope Admin
> that owns Mosaic's scope. The Owner's account is then an ordinary one, with its own vault, devices and plan; a
> failed User sign-in is never retried as the Owner's, and there is no Google path for the Owner. The Owner's
> password recovery names Mosaic's scope with `scopeAdmin: true` (Heimdall FR-PR-09, #161), so Heimdall's email
> comes from Mosaic's sender and links to the web version's reset page, as a User's does; were the scope ever to
> have a second owner, Heimdall would link to its own page instead. The session that sign-in gives carries no admin
> authority, because the server cannot ask Heimdall again whether an identity is still the Owner when a session is
> renewed: each grant and removal comes from a full device of the Owner's account and signs in to Heimdall again,
> with the password and the two-factor code when asked, under that account's own email; the server accepts it only
> for the Scope Admin of Mosaic's scope with the account's own identity, keeps nothing, and limits it per account
> (AF-01: `not-owner`). This was decided while building it and is the owner's to change.
> `mosaic admin grant <email> --plan <plan> [--until <date>]` grants a plan through the end of that day, or with no
> end; `--remove` removes it. The account is found by the email copied from Heimdall at its last sign-in (AF-02),
> and a grant is refused while a paid subscription is live, an unpaid one included (AF-03). A grant replaces an
> earlier grant, or an ended paid subscription, clears the vault's deletion date, and reaches the account's devices
> as `SubscriptionChanged`, so they sync. Removing a grant ends it now as UC-76 ends any subscription, deletion date
> included, and a grant reaching its end date is ended by UC-76's daily job (AF-04). The app and the CLI show a
> grant as "Granted by the server's owner", with its end date or no end, and never say it renews. The server logs
> the plan granted, never an email or an identity.

---

## 3. Use Case — Requirements Traceability

| Use Case | Requirements |
| --- | --- |
| UC-01: Register with an invitation | FR-AC-01, FR-AC-02, FR-AC-08, FR-AC-09, FR-AC-16, FR-AC-17 |
| UC-02: Sign in with a password | FR-AC-03, FR-AC-04, FR-AC-08, FR-AC-09, FR-AC-17 |
| UC-03: Sign in with Google | FR-AC-05, FR-AC-08, FR-AC-09, FR-AC-17 |
| UC-04: Reset a forgotten password | FR-AC-06, FR-AC-07, FR-AC-17 |
| UC-05: Renew a device session | FR-AC-10, FR-AC-11, FR-AC-12 |
| UC-06: Sign out | FR-AC-13 |
| UC-07: View the account | FR-AC-14, FR-AC-16 |
| UC-08: Close the account | FR-AC-15, FR-AC-17 |
| UC-09: Create the vault's keys | FR-VK-01, FR-VK-02, FR-VK-03, FR-VK-04, FR-VK-05, FR-VK-08, FR-VK-13, FR-VK-14, FR-VK-15, FR-VK-16 |
| UC-10: Unlock the vault on a device | FR-VK-06, FR-VK-07, FR-VK-08, FR-VK-14, FR-VK-17, FR-DV-07 |
| UC-11: Pair a device | FR-VK-08, FR-VK-09, FR-VK-10, FR-VK-18, FR-AC-09, FR-DV-05, FR-DV-08, FR-RM-06 |
| UC-12: Change the vault passphrase | FR-VK-11 |
| UC-13: Recover the vault | FR-VK-05, FR-VK-12 |
| UC-14: Manage devices | FR-DV-01, FR-DV-02, FR-DV-03, FR-DV-04, FR-DV-05, FR-DV-09, FR-VK-22 |
| UC-15: Sync changes | FR-SY-01, FR-SY-02, FR-SY-03, FR-SY-04, FR-SY-06, FR-SY-08, FR-SY-09, FR-SY-10, FR-SY-11, FR-SY-12, FR-SY-13, FR-SY-14, FR-SY-15, FR-SY-16, FR-SY-18, FR-SY-20, FR-SY-21, FR-SY-22, FR-VK-13, FR-VK-16, FR-BL-02 |
| UC-16: Resolve a conflict copy | FR-SY-05, FR-SY-07, FR-SY-19 |
| UC-17: Pick up outside changes | FR-SY-17, FR-NO-19 |
| UC-18: Create a note | FR-NO-01, FR-NO-02, FR-NO-03, FR-NO-17 |
| UC-19: Write a note | FR-NO-04, FR-NO-05, FR-NO-06, FR-NO-07, FR-NO-08, FR-CL-04 |
| UC-20: Organize the vault | FR-NO-09, FR-NO-10, FR-NO-17 |
| UC-21: Link notes | FR-NO-11, FR-NO-12 |
| UC-22: Search the vault | FR-NO-13, FR-NO-14, FR-NO-15 |
| UC-23: Add an attachment | FR-NO-16, FR-SY-13 |
| UC-24: Pin a note | FR-NO-18 |
| UC-25: Write a Mermaid diagram | FR-DG-01, FR-DG-02, FR-DG-03 |
| UC-26: Make a drawing | FR-DG-04, FR-DG-05, FR-DG-06 |
| UC-27: Export a diagram or drawing | FR-DG-07, FR-DG-08 |
| UC-28: Create a project | FR-PJ-01, FR-PJ-03, FR-PJ-04, FR-PJ-09, FR-PJ-11, FR-PJ-12, FR-PJ-13, FR-VW-02, FR-VK-15 |
| UC-29: Rename a project | FR-PJ-02, FR-PJ-11, FR-PJ-13 |
| UC-30: Manage board columns | FR-PJ-05, FR-PJ-06, FR-PJ-07, FR-PJ-08 |
| UC-31: Delete a project | FR-PJ-03, FR-PJ-10, FR-TR-01, FR-IS-06 |
| UC-32: Create a task | FR-TK-01, FR-TK-02, FR-TK-03, FR-TK-04, FR-TK-05, FR-TK-06, FR-TK-07 |
| UC-33: Edit a task | FR-TK-02, FR-TK-03, FR-TK-04, FR-TK-05, FR-TK-06, FR-TK-07, FR-TK-08 |
| UC-34: Move a work item across columns | FR-TK-09, FR-TK-10, FR-TK-11, FR-TK-12 |
| UC-35: Make a task repeat | FR-TK-13, FR-TK-14, FR-TK-16 |
| UC-36: Complete a task | FR-TK-11, FR-TK-15 |
| UC-37: Turn a checklist line into a work item | FR-TK-17, FR-TK-18 |
| UC-38: View the Today dashboard | FR-TD-01, FR-TD-02, FR-TD-03, FR-TD-06, FR-TD-07, FR-TD-08 |
| UC-39: Plan a work item for today | FR-TD-04, FR-TD-05 |
| UC-40: Browse the calendar | FR-CA-01, FR-CA-05, FR-CA-06 |
| UC-41: Manage an event | FR-CA-02, FR-CA-03, FR-CA-04, FR-TR-01 |
| UC-42: Reschedule a work item on the calendar | FR-CA-07 |
| UC-43: Subscribe to a calendar | FR-CA-08, FR-CA-09, FR-CA-10, FR-CA-11, FR-CA-12 |
| UC-44: Remove a subscription | FR-CA-13 |
| UC-45: Start a session | FR-PO-01, FR-PO-02, FR-PO-03, FR-PO-04, FR-PO-05, FR-TD-09 |
| UC-46: Pause, resume or stop a session | FR-PO-06, FR-PO-07 |
| UC-47: Finish a session | FR-PO-04, FR-PO-08, FR-PO-11 |
| UC-48: Review focus history | FR-PO-10 |
| UC-49: Adjust Pomodoro settings | FR-PO-09 |
| UC-50: Delete to the Trash | FR-TR-01, FR-TR-05, FR-IS-11, FR-SY-27 |
| UC-51: Restore from the Trash | FR-TR-02, FR-TR-03 |
| UC-52: Delete permanently | FR-TR-04, FR-SY-28 |
| UC-53: Purge expired Trash items | FR-TR-06, FR-TR-07 |
| UC-54: Choose where to keep the data | FR-RM-01, FR-RM-02, FR-VK-06, FR-VK-17, FR-VK-23, FR-PJ-03, FR-PJ-04, FR-VW-02 |
| UC-55: Move the vault to another remote | FR-RM-05, FR-BL-10 |
| UC-56: Sync through a folder on the computer | FR-RM-02, FR-RM-04, FR-SY-24, FR-SY-25, FR-DV-07, FR-DV-08 |
| UC-57: Sync through Dropbox | FR-RM-03, FR-RM-04, FR-RM-07, FR-SY-24, FR-SY-25, FR-SY-26 |
| UC-58: Sync through OneDrive | FR-RM-03, FR-RM-04, FR-RM-07, FR-SY-24, FR-SY-25, FR-SY-26 |
| UC-59: Replace keys after removing a device | FR-VK-19, FR-VK-20, FR-VK-21, FR-DV-09 |
| UC-60: Change an agent device's projects | FR-DV-01, FR-DV-06, FR-VK-18, FR-SY-22 |
| UC-61: Create an issue | FR-IS-01, FR-IS-02, FR-IS-03, FR-SY-23, FR-CL-08, FR-HI-01 |
| UC-62: Edit an issue | FR-IS-02, FR-IS-06, FR-IS-08, FR-HI-01 |
| UC-63: Close or reopen an issue | FR-IS-04, FR-IS-05 |
| UC-64: Comment on an issue | FR-IS-12, FR-IS-13, FR-IS-14 |
| UC-65: Manage milestones | FR-IS-07, FR-IS-09, FR-IS-10, FR-IS-11 |
| UC-66: Manage a project's views | FR-VW-01, FR-VW-03, FR-VW-04, FR-VW-05, FR-VW-08, FR-VW-09, FR-TK-09 |
| UC-67: Work in a table | FR-VW-05, FR-VW-06 |
| UC-68: Plan on the roadmap | FR-VW-07 |
| UC-69: Review and undo an item's history | FR-HI-02, FR-HI-03, FR-HI-04, FR-HI-05 |
| UC-70: Set up the CLI | FR-CL-01, FR-CL-02, FR-CL-03, FR-CL-05, FR-CL-06, FR-CL-07, FR-CL-09, FR-CL-10, FR-CL-11, FR-CL-12 |
| UC-71: Read the plans and policies | FR-BL-01, FR-BL-13, FR-BL-14 |
| UC-72: Subscribe to a plan | FR-BL-02, FR-BL-03, FR-BL-04 |
| UC-73: Change the plan | FR-BL-05, FR-BL-06, FR-BL-07 |
| UC-74: Manage billing in Moneta's customer area | FR-BL-08, FR-BL-15 |
| UC-75: Apply a Moneta event | FR-BL-04, FR-BL-15, FR-BL-16 |
| UC-76: End a subscription | FR-BL-09, FR-BL-10 |
| UC-77: Grant or remove a plan | FR-BL-11 |

---

## 4. State Diagrams

### 4.1 Task Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open : created in the first column
    Open --> Open : moved between columns
    Open --> Done : moved to the last column or ticked
    Done --> Open : moved out of the last column or unticked
    Done --> NextOccurrence : repeating task completed
    NextOccurrence --> Open : new occurrence in the first column
    Open --> Trashed : deleted
    Done --> Trashed : deleted
    Trashed --> Open : restored
    Trashed --> [*] : purged or deleted permanently
```

### 4.2 Pomodoro Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Running : started
    Running --> Paused : paused
    Paused --> Running : resumed with a new end time
    Running --> Completed : end time reached
    Running --> Stopped : stopped, or replaced by a new session
    Paused --> Stopped : stopped, or replaced by a new session
    Completed --> [*]
    Stopped --> [*]
```

### 4.3 Pairing Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open : unlocked full device shows the QR code and the code
    Open --> Requested : new device sends its public keys
    Requested --> Approved : user approves on the unlocked device
    Requested --> Expired : user declines
    Approved --> Claimed : new device claims its sealed keys and session
    Open --> Expired : lifetime passes
    Requested --> Expired : lifetime passes
    Approved --> Expired : lifetime passes
    Claimed --> [*]
    Expired --> [*]
```

### 4.4 Device Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active : sign-in, registration or pairing
    Active --> Active : renewed while Heimdall reports the identity active
    Active --> Ended : signed out on the device
    Active --> Ended : removed from another device
    Active --> Ended : renewal token expired or reused
    Active --> Ended : identity no longer active in Heimdall
    Active --> Ended : account closed
    Ended --> [*]
```

### 4.5 Item Lifecycle on the Server

```mermaid
stateDiagram-v2
    [*] --> Current : first revision uploaded
    Current --> Current : new revision replaces the previous
    Current --> Trashed : revision marks it trashed
    Trashed --> Current : restored
    Trashed --> [*] : deleted permanently, or purged after 30 days
    Current --> [*] : account closed, or vault deleted after a subscription ended
```

### 4.6 Issue Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft : created
    Draft --> Open : numbered on first sync
    Open --> Open : moved between columns, edited, commented
    Open --> Closed : closed as completed or not planned, or moved to the last column
    Closed --> Open : reopened, or moved out of the last column
    Open --> Trashed : deleted by a full device
    Closed --> Trashed : deleted by a full device
    Draft --> Trashed : deleted by a full device
    Trashed --> Open : restored
    Trashed --> [*] : purged or deleted permanently
```

### 4.7 Subscription Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active : paid through Moneta, or granted by the Owner
    Active --> Active : renewed, or its plan changed at once or at the renewal
    Active --> PastDue : a renewal payment fails
    PastDue --> Active : Moneta collects the payment
    PastDue --> Unpaid : Moneta suspends it
    Unpaid --> Active : the overdue bill is paid in Moneta's customer area
    Unpaid --> Ended : Moneta cancels it
    Active --> Cancelled : cancelled at the end of the period in Moneta
    Cancelled --> Active : the cancellation is undone before the period ends
    Cancelled --> Ended : Moneta ends it at the end of the period
    Active --> Ended : Moneta cancels it at once, or a grant reaches its end or is removed
    Ended --> Active : subscribed again within 30 days
    Ended --> [*] : vault deleted after 30 days
```
