# Use Case Specification Document — Mosaic

## 1. Introduction

### 1.1 Purpose

This document specifies the use cases for **Mosaic**. Each use case describes actor interactions,
preconditions, postconditions, main flows, and alternative and exception flows, and cites the requirements
of the [System Requirements Document](System%20Requirements%20Document.md) it implements.

Every `{id}` in these flows is a public identifier: an item's UUID generated on the device, or the
server's public UUID of an account, device or pairing
([identifier strategy](System%20Requirements%20Document.md#40-identifier-strategy)). Most use cases run on
the device over the account's own data and reach the server only through sync (UC-15).

### 1.2 Actors

| Actor | Description |
| --- | --- |
| **Visitor** | A person who is not signed in: may read the privacy notice, register with an invitation, sign in and recover a password |
| **User** | A signed-in person with a Mosaic account, working on one of their devices; the Owner is a User too |
| **Other device** | Another signed-in device of the same account, receiving changes and able to approve a pairing |
| **Heimdall** | The identity service, which `mosaic-api` calls for registration, sign-in, challenges, recovery and identity checks |
| **Calendar provider** | A service publishing an iCalendar feed the User subscribed to |
| **Other app** | An editor, file manager or backup tool changing files in the vault folder |
| **Scheduler** | The server's daily job that purges expired Trash items |

### 1.3 Use Case Overview

```mermaid
graph LR
    subgraph Actors
        V(("Visitor"))
        U(("User"))
        OD(("Other device"))
        H(("Heimdall"))
        CP(("Calendar provider"))
        OA(("Other app"))
        S(("Scheduler"))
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
        UC09[UC-09: Create the vault]
        UC10[UC-10: Unlock the vault on a device]
        UC11[UC-11: Pair a device with a QR code]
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
        UC34[UC-34: Move a task on its board or list]
        UC35[UC-35: Make a task repeat]
        UC36[UC-36: Complete a task]
        UC37[UC-37: Turn a checklist line into a task]
    end

    subgraph "Today and Calendar"
        UC38[UC-38: View the Today dashboard]
        UC39[UC-39: Plan a task for today]
        UC40[UC-40: Browse the calendar]
        UC41[UC-41: Manage an event]
        UC42[UC-42: Reschedule a task on the calendar]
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

    V --> UC01
    V --> UC02
    V --> UC03
    V --> UC04
    UC01 --> H
    UC02 --> H
    UC03 --> H
    UC04 --> H
    UC05 --> H
    U --> UC06
    U --> UC07
    U --> UC08
    U --> UC09
    U --> UC10
    U --> UC11
    OD --> UC11
    U --> UC12
    U --> UC13
    U --> UC14
    U --> UC15
    OD --> UC15
    U --> UC16
    OA --> UC17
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
    U --> UC33
    U --> UC34
    U --> UC35
    U --> UC36
    U --> UC37
    U --> UC38
    U --> UC39
    U --> UC40
    U --> UC41
    U --> UC42
    U --> UC43
    UC43 --> CP
    U --> UC44
    U --> UC45
    U --> UC46
    OD --> UC46
    U --> UC47
    U --> UC48
    U --> UC49
    U --> UC50
    U --> UC51
    U --> UC52
    S --> UC53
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
| **Postconditions** | A Heimdall User exists in Mosaic's scope, a Mosaic account is linked to it, the device is registered and holds a device session, and the app continues to UC-09 |
| **Requirements** | FR-AC-01, FR-AC-02, FR-AC-08, FR-AC-09, FR-AC-16, FR-AC-17 |

**Main Flow**

1. The Visitor opens the invitation link; the app shows the registration form with the code filled in and
   the privacy notice.
2. The app asks the server to check the code; the server relays the check to Heimdall and reports it valid.
3. The Visitor enters a name, an email and a password, accepts the privacy notice, and submits.
4. The server relays the registration to Heimdall in Mosaic's scope; Heimdall creates the User.
5. The server signs the identity in through Heimdall, creates the Mosaic account, registers the device with
   its name and platform, and returns a device session.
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
| **Preconditions** | The person has a Heimdall identity in Mosaic's scope with a password |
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
| AF-03 | Heimdall reports the identity locked after repeated failures | The app relays that sign-in is paused and when to retry |
| AF-04 | The identity belongs to another scope | The app says the credentials are wrong |
| AF-05 | The challenge code is wrong or the challenge expired | The app says so; an expired challenge returns to step 1 |
| AF-06 | Heimdall is unavailable or answers unexpectedly | The server answers 503; the app says sign-in is unavailable |
| AF-07 | Too many attempts | The server answers 429 |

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

1. The Visitor chooses to continue with Google; the app obtains a Google ID token.
2. The app sends the token to the server, with the invitation code when it came through an invitation link.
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
| AF-04 | Heimdall is unavailable or answers unexpectedly | The server answers 503 |

---

### UC-04: Reset a forgotten password

| Field | Value |
| --- | --- |
| **ID** | UC-04 |
| **Name** | Reset a forgotten password |
| **Actors** | Visitor, Heimdall |
| **Description** | A person who forgot their Heimdall password sets a new one through an emailed link |
| **Preconditions** | Mosaic's scope has its password-reset link set to the app's reset page |
| **Postconditions** | The identity has a new password; the vault and its passphrase are untouched |
| **Requirements** | FR-AC-06, FR-AC-07, FR-AC-17 |

**Main Flow**

1. The Visitor asks to reset their password and enters their email.
2. The server relays the request to Heimdall and answers the same whether or not the address is registered.
3. Heimdall emails a reset link; the Visitor opens it, and the app's reset page asks for a new password.
4. The server relays the token and the new password to Heimdall, which sets the password.
5. The app says the password changed and that the vault passphrase did not, and offers to sign in.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The token is invalid, used or expired | The app says the link no longer works and offers to request another |
| AF-02 | The new password does not meet Heimdall's rules | The app shows why |
| AF-03 | Heimdall is unavailable | The server answers 503 |
| AF-04 | Too many requests | The server answers 429 |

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
| AF-02 | Heimdall reports the identity deleted, outside the scope or with another role | The server ends the device session and answers 401 |
| AF-03 | Heimdall is unavailable | The server answers 503 without ending the session; the app keeps working offline and retries |
| AF-04 | A protected request arrives with a missing, expired or ended access token | The server answers 401 |

---

### UC-06: Sign out

| Field | Value |
| --- | --- |
| **ID** | UC-06 |
| **Name** | Sign out |
| **Actors** | User, Heimdall |
| **Description** | The User signs the current device out |
| **Preconditions** | The device is signed in |
| **Postconditions** | The device session is ended; the device holds no tokens and no vault key; the vault folder of an installed app is left in place |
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

---

### UC-07: View the account

| Field | Value |
| --- | --- |
| **ID** | UC-07 |
| **Name** | View the account |
| **Actors** | User |
| **Description** | The User sees their identity details, their storage use and the privacy notice |
| **Preconditions** | The device is signed in |
| **Postconditions** | None |
| **Requirements** | FR-AC-14, FR-AC-16 |

**Main Flow**

1. The User opens the account screen.
2. The server returns the identity's name and email, the account's creation date, and the stored bytes and
   quota.
3. The app shows them, with links to the privacy notice, the devices (UC-14), the passphrase (UC-12) and
   account closure (UC-08).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The device is offline | The app shows the details it last received and says they may be out of date |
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
| **Postconditions** | The account's items, revisions, envelopes, devices, sessions and pairings are deleted from the server; vault folders on devices stay as plain files; the Heimdall identity is not deleted |
| **Requirements** | FR-AC-15, FR-AC-17 |

**Main Flow**

1. The User asks to close the account; the app explains what is deleted and what stays on devices.
2. The User re-authenticates with their password (and challenge) or Google, and confirms.
3. The server verifies the re-authentication through Heimdall.
4. The server deletes every record and stored content of the account in one operation, and closes the live
   connections of its devices.
5. Every device of the account, on its next contact, removes its secrets and shows the sign-in screen.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The re-authentication fails | Nothing is deleted; the app says why |
| AF-02 | The User cancels | Nothing is deleted |
| AF-03 | Heimdall is unavailable | The server answers 503; nothing is deleted |
| AF-04 | The device is offline | The app says closing needs a connection |

---

### 2.2 Vault and Devices

---

### UC-09: Create the vault

| Field | Value |
| --- | --- |
| **ID** | UC-09 |
| **Name** | Create the vault |
| **Actors** | User |
| **Description** | On the account's first device, the User chooses the vault folder and a vault passphrase, saves the recovery key, and the vault is created |
| **Preconditions** | The device is signed in; the account has no vault |
| **Postconditions** | The server holds both envelopes; the device holds the vault key; the Inbox exists with three columns; the vault's existing files are uploaded |
| **Requirements** | FR-VK-01, FR-VK-02, FR-VK-03, FR-VK-04, FR-VK-05, FR-VK-06, FR-VK-08, FR-VK-13, FR-VK-14, FR-PJ-03, FR-PJ-04 |

**Main Flow**

1. On an installed app, the User picks the vault folder, empty or already holding notes; on Android the
   folder is in shared storage, picked through the system picker. The web version has no folder.
2. The User chooses a vault passphrase and enters it twice.
3. The app creates a random vault key, derives a key from the passphrase with Argon2id and wraps the vault
   key with it.
4. The app generates a recovery key, wraps the vault key with it too, shows the recovery key once with the
   warning that losing both makes the vault unrecoverable, and asks the User to confirm they saved it.
5. The app sends both envelopes to the server, which stores them.
6. The app stores the vault key in secure storage, creates the Inbox with *To do*, *Doing* and *Done*, and
   indexes the folder.
7. Sync (UC-15) encrypts and uploads the folder's files and the Inbox; the app opens the Today dashboard.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The two passphrase entries differ, or the passphrase is empty | The app asks again |
| AF-02 | The User does not confirm saving the recovery key | The app does not continue |
| AF-03 | The account already has a vault (another device created it meanwhile) | The server refuses with 409; the app continues to UC-10 |
| AF-04 | The chosen folder cannot be read or written | The app says so and asks for another folder |
| AF-05 | The folder's files exceed the quota | Sync reports the quota error (UC-15 AF-04); the vault exists and the files stay local |
| AF-06 | The device is offline | The app says creating the vault needs a connection |

---

### UC-10: Unlock the vault on a device

| Field | Value |
| --- | --- |
| **ID** | UC-10 |
| **Name** | Unlock the vault on a device |
| **Actors** | User |
| **Description** | On a signed-in device without the vault key, the User enters the vault passphrase once |
| **Preconditions** | The device is signed in; the account has a vault; the device has no vault key |
| **Postconditions** | The device holds the vault key in secure storage and syncs the vault into its folder |
| **Requirements** | FR-VK-06, FR-VK-07, FR-VK-08, FR-VK-14 |

**Main Flow**

1. On an installed app, the User picks the folder the vault syncs into.
2. The app fetches the envelopes and the User enters the vault passphrase.
3. The app derives the key with the envelope's salt and parameters and unwraps the vault key, on the device.
4. The app stores the vault key in secure storage, and sync (UC-15) downloads the vault.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The passphrase is wrong (unwrapping fails) | The app says so and offers the recovery key (UC-13) |
| AF-02 | The User prefers to pair from another device | The app offers UC-11 |
| AF-03 | The chosen folder already holds files | The app merges them into the vault through sync, as new items or conflict copies |
| AF-04 | The device is offline | The app says unlocking needs a connection the first time |

---

### UC-11: Pair a device with a QR code

| Field | Value |
| --- | --- |
| **ID** | UC-11 |
| **Name** | Pair a device with a QR code |
| **Actors** | User, Other device |
| **Description** | A new device signs in and receives the vault key by scanning a QR code shown on an unlocked device, with no password or passphrase typed |
| **Preconditions** | The Other device is signed in and unlocked; the new device has a camera (Android or a browser) |
| **Postconditions** | The new device holds a device session and the vault key; the pairing is claimed and can no longer be used |
| **Requirements** | FR-VK-08, FR-VK-09, FR-VK-10, FR-AC-09 |

**Main Flow**

1. On the Other device, the User chooses to add a device; the server opens a pairing and the device shows a
   QR code with the pairing identifier and a one-time secret.
2. The new device scans it, creates a key pair, and sends its public key, its name and platform with the
   secret.
3. The server notifies the Other device, which shows the new device's name and asks the User to approve.
4. The Other device encrypts the vault key to the new device's public key and sends it with the approval.
5. The new device claims the pairing with the secret; the server registers it, returns a device session and
   the encrypted vault key, and marks the pairing claimed.
6. The new device decrypts the vault key, stores both in secure storage, and continues as in UC-10 step 1
   and step 4.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The pairing expired before it was claimed | The server refuses; both devices say to start again |
| AF-02 | The secret is wrong | The server refuses without saying whether the pairing exists |
| AF-03 | The User declines on the Other device | The pairing is closed; the new device says it was declined |
| AF-04 | A second device tries to request an already requested pairing | The server refuses |
| AF-05 | The new device has no camera | The app offers sign-in and the passphrase instead (UC-02, UC-10) |

---

### UC-12: Change the vault passphrase

| Field | Value |
| --- | --- |
| **ID** | UC-12 |
| **Name** | Change the vault passphrase |
| **Actors** | User |
| **Description** | The User replaces the vault passphrase without re-encrypting the vault |
| **Preconditions** | The device is signed in, unlocked and online |
| **Postconditions** | The server holds a new passphrase envelope; the recovery envelope and every item are unchanged |
| **Requirements** | FR-VK-11 |

**Main Flow**

1. The User enters the current passphrase and the new one twice.
2. The app checks the current passphrase by unwrapping the current envelope.
3. The app wraps the vault key with a key derived from the new passphrase, with a new salt.
4. The server replaces the passphrase envelope.
5. The app says the passphrase changed on every device, which keep their vault key.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The current passphrase is wrong | Nothing changes |
| AF-02 | The new entries differ or are empty | The app asks again |
| AF-03 | The device is offline | The app says changing needs a connection |

---

### UC-13: Recover the vault

| Field | Value |
| --- | --- |
| **ID** | UC-13 |
| **Name** | Recover the vault |
| **Actors** | User |
| **Description** | The User who forgot the passphrase unlocks the vault with the recovery key and sets a new passphrase |
| **Preconditions** | The device is signed in and online; the User has the recovery key |
| **Postconditions** | The device holds the vault key; the server holds a new passphrase envelope |
| **Requirements** | FR-VK-05, FR-VK-12 |

**Main Flow**

1. The User chooses to use the recovery key and enters it.
2. The app unwraps the recovery envelope with it.
3. The User chooses a new passphrase; the app wraps the vault key with it, and the server replaces the
   passphrase envelope.
4. The app stores the vault key and continues to sync, reminding the User to keep the recovery key safe.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The recovery key is wrong | The app says so and repeats that without passphrase and recovery key the vault cannot be recovered |
| AF-02 | The new passphrase entries differ | The app asks again |
| AF-03 | The device is offline | The app says recovery needs a connection |

---

### UC-14: Manage devices

| Field | Value |
| --- | --- |
| **ID** | UC-14 |
| **Name** | Manage devices |
| **Actors** | User, Other device |
| **Description** | The User sees every signed-in device and signs out one that is lost or unused |
| **Preconditions** | The device is signed in and online |
| **Postconditions** | The chosen device's session is ended and it has removed its secrets at its next contact |
| **Requirements** | FR-DV-01, FR-DV-02, FR-DV-03, FR-DV-04 |

**Main Flow**

1. The User opens the devices list; the server returns each device's name, platform, sign-in date and last
   activity, marking the current device.
2. The User chooses to sign out another device and confirms.
3. The server ends that device's session, sends `DeviceSignedOut` on its live connection and closes it.
4. The signed-out device removes its tokens and vault key, and in the browser its cached vault, leaving an
   installed app's vault folder in place.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User picks the current device | The app offers to sign out (UC-06) instead |
| AF-02 | The device belongs to another account | The server answers 404 |
| AF-03 | The signed-out device is offline | It finds its session ended at its next renewal (UC-05 AF-01) and removes its secrets then |

---

### 2.3 Sync

---

### UC-15: Sync changes

| Field | Value |
| --- | --- |
| **ID** | UC-15 |
| **Name** | Sync changes |
| **Actors** | User, Other device |
| **Description** | Every change on a device is encrypted, uploaded and announced, and every other device fetches, decrypts and merges it, within seconds when online |
| **Preconditions** | The device is signed in and unlocked |
| **Postconditions** | Every device of the account holds the same current version of every item, merged |
| **Requirements** | FR-SY-01, FR-SY-02, FR-SY-03, FR-SY-04, FR-SY-06, FR-SY-08, FR-SY-09, FR-SY-10, FR-SY-11, FR-SY-12, FR-SY-13, FR-SY-14, FR-SY-15, FR-SY-16, FR-SY-18, FR-VK-13 |

**Main Flow**

1. The User changes something: a note, a file, or a record.
2. The app encrypts the item's content and name with the vault key and uploads it, naming the revision it
   was based on.
3. The server checks the base, the item limit and the quota, stores the content as the item's only
   revision with the account's next revision number, and announces `ItemsChanged`.
4. Each Other device online fetches the announced revision, decrypts it, applies it, and for notes stores
   it as the new merge base.
5. The app shows the state as synced.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The base revision is stale (another device uploaded first) | The server answers 409 with the current revision; the app downloads it, merges (notes three-way, records field by field, files as a conflict copy, see UC-16) and uploads again |
| AF-02 | The device is offline | The app queues the change, shows offline, and uploads when the connection returns |
| AF-03 | The device reconnects | The app fetches the change feed from the last revision it saw and applies every newer item |
| AF-04 | The upload would exceed the quota | The server answers 413 with the use and the quota; the app keeps the change local and shows the quota error |
| AF-05 | The item is larger than the item limit | The server answers 413; the app shows which file is too large |
| AF-06 | The access token is rejected | The app renews the session (UC-05) and retries |
| AF-07 | The web version is installed and offline | It opens with the notes and records it cached and queues changes |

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

---

### UC-17: Pick up outside changes

| Field | Value |
| --- | --- |
| **ID** | UC-17 |
| **Name** | Pick up outside changes |
| **Actors** | Other app, User |
| **Description** | Files changed, added, moved or deleted in the vault folder by other apps are detected, indexed and synced |
| **Preconditions** | An installed app with a vault folder |
| **Postconditions** | The index and the server match the folder |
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
| **Requirements** | FR-NO-04, FR-NO-05, FR-NO-06, FR-NO-07, FR-NO-08 |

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
| AF-01 | The file is larger than the item limit | The app refuses it before copying and says the limit |
| AF-02 | The upload would exceed the quota | The file stays local; sync shows the quota error (UC-15 AF-04) |
| AF-03 | The file type cannot be shown inside notes | The embed shows as a link that opens it with the system |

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
| AF-02 | A pinned note is deleted | Its pin is removed with it |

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

---

### 2.5 Projects and Tasks

---

### UC-28: Create a project

| Field | Value |
| --- | --- |
| **ID** | UC-28 |
| **Name** | Create a project |
| **Actors** | User |
| **Description** | The User creates a project to organize a body of work, and sees it among their projects |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | The project exists with *To do*, *Doing* and *Done*, and syncs |
| **Requirements** | FR-PJ-01, FR-PJ-04, FR-PJ-09 |

**Main Flow**

1. The User opens the projects list, which shows each project with its open tasks, and chooses to create
   one.
2. The User enters a name.
3. The app checks the name is unique ignoring case, and creates the project and its three columns.
4. The app opens the new project's board.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The name is empty | The app asks for one |
| AF-02 | Another project has the name, ignoring case | The app says so |

---

### UC-29: Rename a project

| Field | Value |
| --- | --- |
| **ID** | UC-29 |
| **Name** | Rename a project |
| **Actors** | User |
| **Description** | The User changes a project's name |
| **Preconditions** | The project exists |
| **Postconditions** | The project has the new name |
| **Requirements** | FR-PJ-02 |

**Main Flow**

1. The User renames the project.
2. The app checks the new name is unique ignoring case, and saves it.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The name is empty or taken | The app says why |

---

### UC-30: Manage board columns

| Field | Value |
| --- | --- |
| **ID** | UC-30 |
| **Name** | Manage board columns |
| **Actors** | User |
| **Description** | The User adds, renames, reorders and removes a board's columns, keeping between 2 and 8 |
| **Preconditions** | The project's board is open |
| **Postconditions** | The board has the User's columns; no task was lost |
| **Requirements** | FR-PJ-05, FR-PJ-06, FR-PJ-07, FR-PJ-08 |

**Main Flow**

1. The User adds a column with a name, renames one, or drags one to another position.
2. The app checks the count and the name's uniqueness, and saves.
3. The User removes a column; if it holds tasks, the app asks which column they move to, suggesting the
   one to its left (or the right one for the first column), moves them, and removes the column.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The board already has 8 columns | Adding is not offered |
| AF-02 | The board has 2 columns | Removing is not offered |
| AF-03 | The name is empty or used in the board | The app says why |
| AF-04 | A reorder changes which column is last | Tasks in the new last column become done; tasks in the old last column reopen (UC-34) |

---

### UC-31: Delete a project

| Field | Value |
| --- | --- |
| **ID** | UC-31 |
| **Name** | Delete a project |
| **Actors** | User |
| **Description** | The User deletes a project, choosing what happens to its tasks |
| **Preconditions** | The project exists and is not the Inbox |
| **Postconditions** | The project is in the Trash; its tasks are in the Inbox or in the Trash |
| **Requirements** | FR-PJ-03, FR-PJ-10, FR-TR-01 |

**Main Flow**

1. The User asks to delete the project.
2. The app asks whether its tasks move to the Inbox or go to the Trash with it.
3. The app moves the tasks to the Inbox's first column, or trashes them, and trashes the project.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The project is the Inbox | Deleting is not offered |
| AF-02 | The project has no tasks | The app trashes it without asking |
| AF-03 | The User cancels | Nothing changes |

---

### UC-32: Create a task

| Field | Value |
| --- | --- |
| **ID** | UC-32 |
| **Name** | Create a task |
| **Actors** | User |
| **Description** | The User creates a task with a title and any details |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | The task is in its project's first column and syncs |
| **Requirements** | FR-TK-01, FR-TK-02, FR-TK-03, FR-TK-04, FR-TK-05, FR-TK-06, FR-TK-07 |

**Main Flow**

1. The User creates a task from the dashboard, a list or a board, and enters its title.
2. The User optionally sets a description, due date and time, tags, a Pomodoro estimate, links to notes and
   subtasks, and picks a project.
3. The app validates and saves the task in the project's first column, or the Inbox's if no project was
   picked.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The title is empty or longer than 200 characters | The app says why |
| AF-02 | A time is set without a date | The app asks for the date |
| AF-03 | The estimate is below 1 | The app refuses it |
| AF-04 | A linked note does not exist | The app offers to create it (UC-18) |

---

### UC-33: Edit a task

| Field | Value |
| --- | --- |
| **ID** | UC-33 |
| **Name** | Edit a task |
| **Actors** | User |
| **Description** | The User changes a task's details, subtasks, links or project |
| **Preconditions** | The task exists |
| **Postconditions** | The task holds the changes and syncs |
| **Requirements** | FR-TK-02, FR-TK-03, FR-TK-04, FR-TK-05, FR-TK-06, FR-TK-07, FR-TK-08 |

**Main Flow**

1. The User opens the task and changes any of its fields, ticks or adds subtasks, or opens a linked note.
2. The app validates and saves the changes.
3. If the User moved it to another project, the app puts it in that board's first column.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A field is invalid | As UC-32 AF-01 to AF-03 |
| AF-02 | Another device changed the task meanwhile | Sync merges field by field, the later change to each field winning |

---

### UC-34: Move a task on its board or list

| Field | Value |
| --- | --- |
| **ID** | UC-34 |
| **Name** | Move a task on its board or list |
| **Actors** | User |
| **Description** | The User works a project's tasks in the list or on the board, moving them between columns, which completes or reopens them at the last column |
| **Preconditions** | The project's list or board is open |
| **Postconditions** | The task is in its new column and position; its done state matches the column |
| **Requirements** | FR-TK-09, FR-TK-10, FR-TK-11, FR-TK-12 |

**Main Flow**

1. The User switches between the list and the board; both show the same tasks.
2. The User drags a card to another column or position, or moves it with the keyboard.
3. The app saves the column and position; a task moved into the last column is done, and one moved out of
   it is reopened.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User ticks a task in the list | It moves to the last column and is done (UC-36) |
| AF-02 | The User unticks a done task in the list | It moves to the first column and reopens |
| AF-03 | The task repeats and enters the last column | The next occurrence is created (UC-36) |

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
| AF-01 | The interval or number of days is below 1, or no weekday is picked | The app says why |
| AF-02 | The User stops the repeat | The recurrence is removed; the current occurrence stays |
| AF-03 | A day of the month does not exist in a month (the 31st) | That month's occurrence falls on its last day |

---

### UC-36: Complete a task

| Field | Value |
| --- | --- |
| **ID** | UC-36 |
| **Name** | Complete a task |
| **Actors** | User |
| **Description** | The User marks a task done; a repeating task gets its next occurrence |
| **Preconditions** | The task is open |
| **Postconditions** | The task is in the last column and done; a repeating task has a new open occurrence |
| **Requirements** | FR-TK-11, FR-TK-15 |

**Main Flow**

1. The User ticks the task, from the dashboard, the list or the board.
2. The app moves it to its board's last column and records its completion time.
3. If the task repeats, the app creates the next occurrence with the next due date (from the schedule, or
   the completion date plus the days), in the first column, carrying the task's details.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The repeating task already has an open next occurrence | No second one is created |
| AF-02 | The User reopens a completed occurrence | It reopens; the next occurrence stays |

---

### UC-37: Turn a checklist line into a task

| Field | Value |
| --- | --- |
| **ID** | UC-37 |
| **Name** | Turn a checklist line into a task |
| **Actors** | User |
| **Description** | The User promotes a checklist line in a note to a full task |
| **Preconditions** | A note with a checklist line is open |
| **Postconditions** | A task exists with the line's text; the line is a link to it |
| **Requirements** | FR-TK-17, FR-TK-18 |

**Main Flow**

1. The User chooses *turn into task* on a checklist line.
2. The app offers the Inbox, or another project the User picks.
3. The app creates the task titled with the line's text in that project's first column.
4. The app rewrites the line as a link to the task, and saves the note.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The line's text is longer than 200 characters | The app proposes the first 200 for the title and puts the rest in the description |
| AF-02 | The User only ticks the line | Only the note changes; no task is touched or shown elsewhere |

---

### 2.6 Today and Calendar

---

### UC-38: View the Today dashboard

| Field | Value |
| --- | --- |
| **ID** | UC-38 |
| **Name** | View the Today dashboard |
| **Actors** | User |
| **Description** | The app opens on today: tasks, events, notes, tools and Pomodoro |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | None |
| **Requirements** | FR-TD-01, FR-TD-02, FR-TD-03, FR-TD-06, FR-TD-07, FR-TD-08 |

**Main Flow**

1. The User opens the app on any platform; it shows the Today dashboard.
2. The app lists the open tasks due today or overdue from every project, marking overdue ones, and the open
   tasks planned for today or an earlier day.
3. The app lists today's events from Mosaic's calendar and the subscribed calendars.
4. The app shows the recent and pinned notes, a new-note action, links to the calendar, boards, drawings
   and Pomodoro, and the Focus button.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Nothing is due or planned | The app says the day is clear and offers to plan a task (UC-39) |
| AF-02 | A subscription could not refresh | Its events show from the cache, marked as possibly out of date |
| AF-03 | The day changes while the dashboard is open | The lists refresh for the new day |

---

### UC-39: Plan a task for today

| Field | Value |
| --- | --- |
| **ID** | UC-39 |
| **Name** | Plan a task for today |
| **Actors** | User |
| **Description** | The User adds an open task to today's list by hand, or takes it off |
| **Preconditions** | The task is open |
| **Postconditions** | The task has a today plan for today, or none |
| **Requirements** | FR-TD-04, FR-TD-05 |

**Main Flow**

1. The User chooses *add to today* on a task, from a list, a board or the dashboard's suggestions.
2. The app records a today plan with today's date; the task appears on the dashboard until done.
3. The User may remove it from today; the app deletes the plan.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The task is already due today or overdue | It is already listed; the action is not offered |
| AF-02 | The task is done | The action is not offered |

---

### UC-40: Browse the calendar

| Field | Value |
| --- | --- |
| **ID** | UC-40 |
| **Name** | Browse the calendar |
| **Actors** | User |
| **Description** | The User looks at events and due tasks by month, week, day or agenda |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | None |
| **Requirements** | FR-CA-01, FR-CA-05, FR-CA-06 |

**Main Flow**

1. The User opens the calendar and picks a view.
2. The app shows Mosaic's events, the occurrences of repeating events, the subscribed calendars' events and
   the tasks with a due date, each in its color.
3. The User moves between periods and opens an entry.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User opens a subscribed event | It shows read-only |
| AF-02 | The User opens a task | It opens in the task view (UC-33) |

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
3. At a reminder's time, each signed-in device notifies the User.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The title is empty, or the end is not after the start | The app says why |
| AF-02 | The User deletes the event | It goes to the Trash and its reminders are cancelled |
| AF-03 | The User edits one occurrence of a repeating event | The app asks whether to change this occurrence or the whole series |

---

### UC-42: Reschedule a task on the calendar

| Field | Value |
| --- | --- |
| **ID** | UC-42 |
| **Name** | Reschedule a task on the calendar |
| **Actors** | User |
| **Description** | The User drags a due-dated task to another day |
| **Preconditions** | The task has a due date and shows on the calendar |
| **Postconditions** | The task's due date is the new day, its time unchanged |
| **Requirements** | FR-CA-07 |

**Main Flow**

1. The User drags the task to another day.
2. The app changes the task's due date, keeping its time, and saves.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The User drags a subscribed event | It does not move |
| AF-02 | The task is an occurrence of a repeating task | Only this occurrence moves; the rule is unchanged |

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

---

### 2.7 Pomodoro

---

### UC-45: Start a session

| Field | Value |
| --- | --- |
| **ID** | UC-45 |
| **Name** | Start a session |
| **Actors** | User, Other device |
| **Description** | The User starts a focus session, alone or for a task, from the dashboard or the Pomodoro view |
| **Preconditions** | The vault is unlocked |
| **Postconditions** | One running session exists with its end time; every signed-in device shows it and has a notification scheduled |
| **Requirements** | FR-PO-01, FR-PO-02, FR-PO-03, FR-PO-04, FR-PO-05, FR-TD-09 |

**Main Flow**

1. The User presses Focus, or ▶ on a task.
2. The app creates a running focus session with its end time (now plus the focus length), tied to the task
   if one was chosen, and schedules a notification for the end.
3. Sync announces the session; each Other device shows the countdown computed from the end time and
   schedules its own notification.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A session is already running or paused | The app asks whether to stop it; on yes it stops it and starts the new one, on no nothing changes |
| AF-02 | The device is offline | The session starts locally and syncs when the connection returns |
| AF-03 | Notifications are not allowed on the device | The app asks for permission and shows the countdown anyway |

---

### UC-46: Pause, resume or stop a session

| Field | Value |
| --- | --- |
| **ID** | UC-46 |
| **Name** | Pause, resume or stop a session |
| **Actors** | User, Other device |
| **Description** | The User pauses, resumes or stops the running session from any signed-in device |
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

---

### UC-47: Finish a session

| Field | Value |
| --- | --- |
| **ID** | UC-47 |
| **Name** | Finish a session |
| **Actors** | User, Other device |
| **Description** | A session reaches its end; the end rings everywhere, the focus counts toward its task, and a break is offered |
| **Preconditions** | A session is running |
| **Postconditions** | The session is completed; a focus session tied to a task counts toward its estimate |
| **Requirements** | FR-PO-04, FR-PO-08, FR-PO-11 |

**Main Flow**

1. The end time arrives; every signed-in device's scheduled notification rings, even in the background.
2. The first device to see it marks the session completed.
3. For a focus session tied to a task, the app adds it to the task's count shown against its estimate.
4. The app offers a short break, or a long break after the configured number of focus sessions; the User
   starts it or skips it.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | No device was running when the end passed | The next device to open marks it completed |
| AF-02 | The session was a break | The app offers the next focus session |
| AF-03 | The task now exceeds its estimate | The count shows above the estimate |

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
2. The app sums the completed focus sessions per day, per project and per task, and shows them.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | No sessions in the period | The app says so |
| AF-02 | A session's task was deleted | Its time shows under "deleted task" |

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

---

### 2.8 Trash

---

### UC-50: Delete to the Trash

| Field | Value |
| --- | --- |
| **ID** | UC-50 |
| **Name** | Delete to the Trash |
| **Actors** | User |
| **Description** | The User deletes a note, drawing, attachment, folder, task or event; it goes to the Trash |
| **Preconditions** | The item exists |
| **Postconditions** | The item is trashed on every device and on the server, with its deletion time |
| **Requirements** | FR-TR-01, FR-TR-05 |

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
| AF-02 | A task's project no longer exists | The task is restored to the Inbox's first column |
| AF-03 | A task's column no longer exists | The task is restored to its project's first column |

---

### UC-52: Delete permanently

| Field | Value |
| --- | --- |
| **ID** | UC-52 |
| **Name** | Delete permanently |
| **Actors** | User |
| **Description** | The User removes an item from the Trash for good, or empties the Trash |
| **Preconditions** | The item is in the Trash; the device is online |
| **Postconditions** | The item is gone from every device and the server |
| **Requirements** | FR-TR-04 |

**Main Flow**

1. The User deletes an item permanently, or empties the Trash, and confirms.
2. The server deletes each item and its content, and announces the change.
3. Every device removes it from its Trash.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The device is offline | The app queues the deletion and runs it when online |
| AF-02 | The item belongs to another account | The server answers 404 |

---

### UC-53: Purge expired Trash items

| Field | Value |
| --- | --- |
| **ID** | UC-53 |
| **Name** | Purge expired Trash items |
| **Actors** | Scheduler |
| **Description** | Once a day, the server deletes every item trashed more than 30 days earlier |
| **Preconditions** | The server is running |
| **Postconditions** | No item trashed more than 30 days ago remains on the server |
| **Requirements** | FR-TR-06 |

**Main Flow**

1. The daily job finds every item whose trash time is more than 30 days old.
2. It deletes each item and its stored content, lowering the account's stored total.
3. It announces the removals; devices remove the items from their Trash at their next sync.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | An item was restored before the job ran | Its trash time is cleared, so it is not purged |
| AF-02 | Deleting a stored content file fails | The job logs it and retries on its next run |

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
| UC-09: Create the vault | FR-VK-01, FR-VK-02, FR-VK-03, FR-VK-04, FR-VK-05, FR-VK-06, FR-VK-08, FR-VK-13, FR-VK-14, FR-PJ-03, FR-PJ-04 |
| UC-10: Unlock the vault on a device | FR-VK-06, FR-VK-07, FR-VK-08, FR-VK-14 |
| UC-11: Pair a device with a QR code | FR-VK-08, FR-VK-09, FR-VK-10, FR-AC-09 |
| UC-12: Change the vault passphrase | FR-VK-11 |
| UC-13: Recover the vault | FR-VK-05, FR-VK-12 |
| UC-14: Manage devices | FR-DV-01, FR-DV-02, FR-DV-03, FR-DV-04 |
| UC-15: Sync changes | FR-SY-01, FR-SY-02, FR-SY-03, FR-SY-04, FR-SY-06, FR-SY-08, FR-SY-09, FR-SY-10, FR-SY-11, FR-SY-12, FR-SY-13, FR-SY-14, FR-SY-15, FR-SY-16, FR-SY-18, FR-VK-13 |
| UC-16: Resolve a conflict copy | FR-SY-05, FR-SY-07, FR-SY-19 |
| UC-17: Pick up outside changes | FR-SY-17, FR-NO-19 |
| UC-18: Create a note | FR-NO-01, FR-NO-02, FR-NO-03, FR-NO-17 |
| UC-19: Write a note | FR-NO-04, FR-NO-05, FR-NO-06, FR-NO-07, FR-NO-08 |
| UC-20: Organize the vault | FR-NO-09, FR-NO-10, FR-NO-17 |
| UC-21: Link notes | FR-NO-11, FR-NO-12 |
| UC-22: Search the vault | FR-NO-13, FR-NO-14, FR-NO-15 |
| UC-23: Add an attachment | FR-NO-16, FR-SY-13 |
| UC-24: Pin a note | FR-NO-18 |
| UC-25: Write a Mermaid diagram | FR-DG-01, FR-DG-02, FR-DG-03 |
| UC-26: Make a drawing | FR-DG-04, FR-DG-05, FR-DG-06 |
| UC-27: Export a diagram or drawing | FR-DG-07, FR-DG-08 |
| UC-28: Create a project | FR-PJ-01, FR-PJ-04, FR-PJ-09 |
| UC-29: Rename a project | FR-PJ-02 |
| UC-30: Manage board columns | FR-PJ-05, FR-PJ-06, FR-PJ-07, FR-PJ-08 |
| UC-31: Delete a project | FR-PJ-03, FR-PJ-10, FR-TR-01 |
| UC-32: Create a task | FR-TK-01, FR-TK-02, FR-TK-03, FR-TK-04, FR-TK-05, FR-TK-06, FR-TK-07 |
| UC-33: Edit a task | FR-TK-02, FR-TK-03, FR-TK-04, FR-TK-05, FR-TK-06, FR-TK-07, FR-TK-08 |
| UC-34: Move a task on its board or list | FR-TK-09, FR-TK-10, FR-TK-11, FR-TK-12 |
| UC-35: Make a task repeat | FR-TK-13, FR-TK-14, FR-TK-16 |
| UC-36: Complete a task | FR-TK-11, FR-TK-15 |
| UC-37: Turn a checklist line into a task | FR-TK-17, FR-TK-18 |
| UC-38: View the Today dashboard | FR-TD-01, FR-TD-02, FR-TD-03, FR-TD-06, FR-TD-07, FR-TD-08 |
| UC-39: Plan a task for today | FR-TD-04, FR-TD-05 |
| UC-40: Browse the calendar | FR-CA-01, FR-CA-05, FR-CA-06 |
| UC-41: Manage an event | FR-CA-02, FR-CA-03, FR-CA-04, FR-TR-01 |
| UC-42: Reschedule a task on the calendar | FR-CA-07 |
| UC-43: Subscribe to a calendar | FR-CA-08, FR-CA-09, FR-CA-10, FR-CA-11, FR-CA-12 |
| UC-44: Remove a subscription | FR-CA-13 |
| UC-45: Start a session | FR-PO-01, FR-PO-02, FR-PO-03, FR-PO-04, FR-PO-05, FR-TD-09 |
| UC-46: Pause, resume or stop a session | FR-PO-06, FR-PO-07 |
| UC-47: Finish a session | FR-PO-04, FR-PO-08, FR-PO-11 |
| UC-48: Review focus history | FR-PO-10 |
| UC-49: Adjust Pomodoro settings | FR-PO-09 |
| UC-50: Delete to the Trash | FR-TR-01, FR-TR-05 |
| UC-51: Restore from the Trash | FR-TR-02, FR-TR-03 |
| UC-52: Delete permanently | FR-TR-04 |
| UC-53: Purge expired Trash items | FR-TR-06 |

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
    [*] --> Open : unlocked device shows the QR code
    Open --> Requested : new device sends its public key
    Requested --> Approved : user approves on the unlocked device
    Requested --> Expired : user declines
    Approved --> Claimed : new device claims key and session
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
    Active --> Ended : signed out from another device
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
    Current --> [*] : account closed
```
