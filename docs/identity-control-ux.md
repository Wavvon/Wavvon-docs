# Identity control: settings and screens

> **Status (2026-12-18): decided, the user's direction; not built.** One of six pages, for
> [identity-control.md](identity-control.md) and
> [identity-recovery-guardians.md](identity-recovery-guardians.md). Web and
> desktop render the same screens from `packages/ui` (web/desktop parity is
> required). Unavailable controls are shown disabled with the reason, never
> hidden.

## 1. Creating an identity

The first-run screen (Wavvon-clients: `IdentitySetupScreen`) keeps
"Create an identity" and "Link to a device" and gains **"Recover an
identity"**. "Paste your recovery phrase" goes: the phrase no longer *is* an
identity.

Creating one makes the genesis key, the controller key and the device subkey,
signs the genesis record and destroys the genesis key. **No phrase is shown, no
home hub is designated, no recovery is set up** (the user's rule, confirmed
2026-12-18: nothing automatic, the home hub included). The identity works on
the hubs it joins (the chain travels inline at auth). Everything that needs a
home hub (DMs, linking a device, synced preferences, recovery) is shown
**disabled, never hidden**, with "Choose a home hub first" and a link to the
setup.

## 2. The warning until home hub and recovery are set up

- **A dot on the Settings entry** in the sidebar, on every device of the
  identity, while any of these holds: no home hub, no valid recovery policy, or
  the post-recovery review (§4) is pending.
- **A yellow warning triangle** on the "Identity & recovery" tab and a banner at
  the top of that page. With no home hub: "You have no home hub. Direct
  messages, linked devices and recovery are off, and if you lose this device
  you lose this identity." Button: **Choose a home hub**. With a home hub but no
  recovery: "Recovery is not set up. If you lose this device, you lose this
  identity, and nobody can give it back." Button: **Set up recovery**.
- **On a slave** (possible only once a home hub exists) the same dot and banner
  appear, because the state belongs to the identity, but the button is
  disabled: "Only your master device (Laptop) can set up recovery."
- Nothing nags beyond this: no modal, no blocking. Ignoring it is the user's
  choice and the banner says what it costs.

## 3. Setting up recovery (master only)

The user chooses every guardian, and nothing counts until **Sign and save**. A
setup left unsigned stays in memory until the app closes, says so, and asks
before it is lost.

**Simple recovery** comes first: once there is a home hub, one screen with one
guardian and the wait. The five kinds are offered with the passkey first, marked
recommended; the wait is preset to 3 days. Where the guardian is kept is not
asked, since that only warns about two of them sharing a place. A guardian that
is the only one has to be reachable without the master device, and the screen
says so.

**Stronger recovery**, a button on the same screen and on the page afterwards,
keeps what was added and goes through these steps. With one guardian or none, it
can go back to the simple one.

1. **Home hubs.** The hubs the identity has joined are offered, none
   preselected. Add others by address. Text: "You can recover your identity at
   any of your home hubs. More home hubs mean more places to recover, and every
   one of them is trusted to run a recovery honestly."
   ([identity-recovery-guardians.md](identity-recovery-guardians.md) §3).
   Saving this step alone signs the `HomeHubList` and turns on DMs, linking and
   synced preferences; the recovery banner stays.
2. **Guardians.** Cards for the five kinds; "Hub admin" is disabled with "No
   home hub of yours offers this" when no hub has `recovery.admin.guardian`.
   Each card enrolls one factor:
   - *Recovery phrase*: 24 words, shown with the identity's home hub addresses
     and short id beside them ("write these down together"), confirmed by typing
     three of the words back.
   - *Authenticator app*: scan the QR; type one code. The card then says
     "Every home hub can check this code, so every home hub's admin knows this
     one factor."
   - *Passkey / security key*: registered once per home hub. The wizard walks
     through them, one ceremony each on that hub's page (a new tab on web, the
     system browser on desktop), showing "registered on 2 of 3 home hubs"; a
     hub skipped just cannot check it.
   - *Wavvon friend*: pick a contact; they get an invitation and the card shows
     "waiting for Anna to accept".
   - *Hub admin*: pick any of your home hubs that offers it; its own text
     explains how it decides.
   After each factor: **"Where will you keep it?"** (a password manager by name,
   this device, my phone, paper, a hardware key, somewhere else; "this device" is
   saved by the device's name, since the others read it too). Kept in the encrypted
   prefs blob, used only for the warnings.
3. **How many must agree (K).** From 1 to the number of guardians, of which
   this way needs two or more. No default is selected.
4. **Waiting period.** "How long should a recovery wait, so that you can stop
   it from your master device?" Choices: 1, 3, 7, 14, 30 days (1 day is the
   floor). No default is selected.
5. **Review.** The whole policy in words, and the warnings.

**Warnings, not refusals**, in yellow on the simple screen and in the review
([identity-recovery-guardians.md](identity-recovery-guardians.md) §4):

- a home hub that could complete a recovery by itself: "Whoever runs hub A could
  take your identity, on every hub you are in. You have 3 days to cancel it from
  your master device.";
- a single guardian: losing it too leaves no way back;
- guardians that never lock a recovery: whoever steals the master device could
  cancel every recovery;
- K equal to the number of guardians, when they do lock: the master will not be
  able to cancel any recovery;
- guardians kept in the same place.

Only a home hub without the capability `recovery.simple` stops the signature, for
a policy it would refuse: it is named, with what to choose instead. Then the
master signs the policy and writes it, and the private friend table, to every
home hub.

## 4. Managing guardians and after a recovery

**Identity & recovery** page, on every device; editable only on the master:
the home hubs (adding one asks to register each passkey there too, and copies
the authenticator secret to it); each guardian (kind, label, where kept, date
added, for a passkey the hubs it is registered on) with **Replace** and **Remove** (Remove is disabled when it would leave
none or fewer than K); **Regenerate phrase**; K; the waiting period.
Every change goes through the review step and a signature. A slave sees the
same page read-only with "Managed by your master device (Laptop)". A passkey
registration whose hub no longer answers is marked "hub B is unreachable: this
passkey can't be checked there"; when no registration is left, "This guardian
can't be used. Replace it." While a locked recovery is pending (§6), every
edit is disabled with the reason.

**Words.** The badges are **Master** and **Linked** (Italian: "Master",
"Collegato"), answered by the user 2026-12-18.

**After a recovery** the new master shows a yellow banner: "You just recovered
access. Regenerate your recovery phrase and check your guardians: whoever
helped, or tried, may still hold them." It stays until the master signs a new
policy, even an unchanged one confirmed in the review step. Nothing is
regenerated for the user.

## 5. Devices

Settings → **Devices**, one list on every device: name, **Master** or
**Linked** badge, last used, idle limit, date linked, this-device marker.

- **On the master:** Link a device (the pairing QR; the link dialog asks for
  the idle limit, 90 days preselected: the one default the user approved), and
  per slave **Unlink**, **Idle limit** (7, 30, 90, 180, 365 days, Never),
  **Make this the master** (the transfer of
  [identity-control.md](identity-control.md) §7, with both fingerprints shown).
- **On a slave:** the same list, read-only, with "Your master device is Laptop.
  Devices are managed from there." The one action on itself is **Remove this
  device**, which signs its own retirement and deletes the account locally.
- **When the master changes**, every device shows a notice: "Desktop is now
  your master device."

## 6. A recovery in progress

- **On the recovering device:** a status page: the factors still needed, the
  ones proven, the vouches, and "Your identity moves to this device on 3 March
  at 14:00 unless your master device cancels." It can close; the request lives
  on the hubs.
- **On the master:** a red banner on every screen: "Someone is recovering your
  identity on a new device (Chrome on Windows, via hub A) since 1 March.
  Proven so far: recovery phrase, authenticator app." Buttons: **Cancel this
  recovery** and "It's me". After a cancel: "Replace the recovery phrase and the
  authenticator app: someone used them." with a link to the guardians page.
- **Once every guardian is proven**, and they lock the recovery (two or more, not
  all provable by one home hub), the master's banner loses Cancel: "This
  recovery used all your guardians and cannot be cancelled. It completes on 3
  March at 14:00." Otherwise Cancel stays until the recovery completes.
- **On a slave:** the same red banner without Cancel: "Only Laptop can cancel
  this. If it wasn't you, open Laptop now."
- **A friend's app:** an item in Activity and a push: "Marco is recovering his
  identity on a new device, via hub A. Approve only if Marco asked you himself,
  by voice or in person." **Approve** / **Decline**.

## 7. Recovering on a new device

"Recover an identity": the home hub address (typed, or filled in from a backup
file), then how to find the identity (phrase, passkey, backup file, a link from
a friend), then the guardian page from the policy, then the status page of §6.
When it completes: the yellow banner of §4, and Devices shows only this device.

## 8. What contacts see

Nothing on a transfer. On a recovery, one line in each conversation: "Marco
recovered access to his identity, vouched by hub A." His old devices
leave, and new ones appear with the existing new-device notice
([multi-device-dms.md](multi-device-dms.md) §7). A fork shows the identity
conflict block.

## 9. The backup file

`.wavvon-backup` stops carrying a key. It holds the identity id, its label and
the home hub list, in the same Argon2id envelope (the hub list is private).
Importing it fills in the recovery screen; it restores nothing by itself.
