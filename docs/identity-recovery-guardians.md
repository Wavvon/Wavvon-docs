# Identity recovery by guardians

> **Status (2026-12-18): decided, the user's direction (decisions.md, "Identity
> control: a stable id, one master device, recovery by guardians"); not
> built.** Second of six pages; the model is
> in [identity-control.md](identity-control.md). When built, this replaces the
> recovery phrase as "the identity", the per-hub recovery contacts of
> [identity-recovery.md](identity-recovery.md) Part 2 and
> [recovery-attestation.md](recovery-attestation.md), and the key-restoring
> role of the `.wavvon-backup` file.

## 1. The user's rules

- Recovery is by **guardians** verified at the user's **home hubs**. The user
  picks any combination of five kinds, **at least 1 guardian, no maximum**,
  and how many must agree (**threshold K**, from 1 to the number of guardians).
  It was at least 2 until 2026-12-29.
- **Any one of the user's home hubs can run a recovery and vouch for it on
  its own** (answered 2026-12-18): the user goes to whichever home hub they
  remember. One vouch suffices; there is no vouch quorum.
- The hub verifies automatically and signs a **vouch**. Vouches are visible.
- A **waiting period**, chosen by the user (at least 1 day), runs before a
  recovery takes effect. Every device is notified at once; **only the master
  can cancel**; a slave cannot cancel and cannot speed anything up. A recovery
  that proves **every** configured guardian cannot be cancelled (answered
  2026-12-18): it still waits and still notifies. This holds only with two or
  more guardians that no single home hub could all prove (2026-12-29).
- A policy one hub could complete alone is allowed, with a **warning** that
  names the hub (§4).
- A completed recovery **unlinks every slave**; the new master links again.
- **Nothing is automatic.** Every setting is chosen and signed by the user.
- Rejected: email recovery, a dedicated guardian-device app, the phrase alone,
  fixed waits imposed by Wavvon.

## 2. The five guardian kinds

| Kind | Proof at recovery | Who checks it | What the hubs store | Can a peer re-check it? |
|---|---|---|---|---|
| **Recovery phrase** | Ed25519 signature over the request by the **phrase key** | any home hub | the phrase key's public half, in the policy | yes |
| **Authenticator app** (TOTP, RFC 6238: Authy, Google Authenticator, Bitwarden…) | a 6-digit code sent to the hub running the recovery | any home hub; it signs a `FactorAttestation` | the shared secret, **on every home hub** | only the hub's signature |
| **Passkey / security key** (WebAuthn: Bitwarden, a YubiKey, Windows Hello) | a WebAuthn assertion whose challenge is `SHA-256(request bytes)` | any home hub where it is registered | per home hub: relying-party id, credential id, COSE public key, algorithm, in the policy | yes |
| **Wavvon friend** | a `GuardianApproval` signed by one of the friend's devices | any home hub | in the policy a salted commitment `SHA-256(salt‖friend_id)`; the friend id itself in a private table | yes (the approval reveals salt and id) |
| **Hub admin** (the admin of any one home hub that offers it) | the admin's decision, however that hub decides | that admin's hub; it signs a `FactorAttestation`, forwarded to the hub running the recovery | its own decision log | only the hub's signature |

- **Phrase key.** 24 BIP39 words, generated when the user adds this guardian
  (never at identity creation). It derives, by HKDF, an Ed25519 key (info
  `wavvon/recovery-phrase/v1`) and an X25519 key (`wavvon/recovery-phrase-dh/v1`)
  and nothing else. Regenerating it writes a new policy with a new public key;
  the old words are then worthless.
- **TOTP** reuses the farm's `totp-rs` (Wavvon-server: `crates/farm`).
  **Enrolled once, held by every home hub** (answered 2026-12-18), so that any
  of them can check it. The first home hub creates the secret, shows it once
  as an `otpauth://` QR, and keeps it after the user proves one code; it then
  copies it to the other home hubs over federation
  (`POST /federation/recovery-totp/{id}`), and to any home hub added later,
  only to hubs named in the identity's current signed `HomeHubList`. Every
  admin of a home hub therefore knows this one factor (§4).
  Each hub refuses a reused time step for its own requests and allows 5 wrong
  codes per request.
  A setup dropped after the code was confirmed takes the secret back
  (`DELETE /identity/{id}/recovery/totp/{factor_id}`, copied to the hubs that
  hold it). A hub refuses it while a recovery can still ask for that code, and
  by itself drops a secret no policy has named for a day.
- **Passkey.** WebAuthn binds a credential to one relying party, so the
  passkey is **registered on every home hub** during setup: the wizard walks
  through them, and adding a home hub later asks the user to register it there
  too. It stays **one factor** holding one credential per hub; a hub where it is
  missing simply cannot check it. The ceremony runs on a page the hub serves
  (`/recovery/passkey`), in the browser or, from the desktop app, in the system
  browser. That avoids the desktop problems that removed sign-in passkeys
  (decisions.md, "Passkeys removed"): the desktop never talks WebAuthn itself.
  Verification is pure Rust (`p256`, `rsa`, `ed25519-dalek`; ES256, RS256 and
  EdDSA), no OpenSSL, in the identity crate. A credential whose hub has gone is
  flagged on the guardians page ("its hub is unreachable"); the factor still
  works at the other hubs.
- **Friend.** The friend must accept the role (a `GuardianAcceptance` signed by
  one of their devices) before the master can put them in the policy.
- **Admin.** A hub offers it or not (capability `recovery.admin.guardian`).
  The user may pick the admin of any of their home hubs, and each admin picked
  is one factor. Who decides is that hub's business; the default is the owner,
  or a role holding the new permission `identity.recovery.approve`. When the
  recovery runs at another home hub, the admin's hub signs the attestation and
  forwards it there.
- Each guardian is one **factor** with a random `factor_id`; two passkeys
  (say a YubiKey and Windows Hello) are two factors, while one passkey
  registered on three hubs is one. K counts distinct factors.

## 3. The recovery policy

New envelope `RecoveryPolicy`, tag `wavvon/recovery-policy/v1\0`, signed by the
controller: `identity_id`, `control_seq`, `sequence` (highest wins),
`threshold` K, `wait_seconds`, `home_hubs` `[{url, hub_pubkey}]` (every home
hub, matching the `HomeHubList`; any of them may vouch), `factors`
`[{factor_id, kind, admin_hub?, public_data}]` (a passkey's `public_data` is
one credential per hub), `issued_at`. Changing the home hub list re-signs the
policy too. A hub refuses a policy with no factors, K outside
`1..=factors`, or a wait under 86 400 seconds or over 90 days. Hubs before the
capability `recovery.simple` still refuse fewer than 2 factors, K = 1 and a
policy one hub could complete: a client names the home hub to update.

**The control chain carries the policy** (2026-12-23). A policy counts only when
its hash is in `carried_records` of the control record a recovery extends
([identity-control.md](identity-control.md) §4). Saving guardians is therefore: sign the policy, sign a transfer
to a **new controller key on the same device** that carries the policy with
every other live record, publish the chain, then store the policy. The user sees
one Save. A hub answers `422` to a policy the head does not carry. Policies
saved before this rule must be saved once more.

It is served publicly at `GET /identity/{id}/recovery-policy`, because
a peer needs it to check a recovery; that is why friends appear only as
commitments. What the user said about where each factor is kept ("Bitwarden",
"phone", "paper") lives in the encrypted prefs blob, not in the policy.

**Why there is no quorum** (answered 2026-12-18, replacing an earlier "Q of
the home hubs must vouch"): the user should be able to recover at whichever
home hub they remember, and a dead or unfriendly hub must not stop them. More
home hubs therefore mean more places to recover, not more vouches. The price is
in [identity-control-security.md](identity-control-security.md) §1: every home
hub is trusted to announce a recovery it runs.

## 4. The warnings

Nothing here is refused (2026-12-29; the first was, until then).

**One home hub could produce K proofs by itself.** A
hub produces by itself the attestations it signs: every TOTP factor (every home
hub holds every TOTP secret) and its own admin factor. So for each home hub H,
"TOTP factors + H's admin" reaching K is that case: an authenticator alone, a
hub's admins alone, or the two together with K = 2. The screen names the hub and
says that whoever runs it could take the identity, and that the master has the
wait to cancel. When the hub could prove **all** the guardians, the recovery
never locks ([identity-recovery-flow.md](identity-recovery-flow.md) §1).

**Also warned**, at setup and on every policy change:

- A single guardian: losing it means there is no recovery.
- Guardians that never lock: whoever steals the master device, unlocked, can
  cancel the owner's recovery.
- Two factors the user said are kept in the same place (TOTP and a passkey both
  in Bitwarden; the phrase saved in the same password manager).
- K equal to the number of guardians, with two or more that lock: every recovery then proves every
  guardian, so the master can never cancel one
  ([identity-recovery-flow.md](identity-recovery-flow.md) §1). Adding one more
  guardian than K keeps the cancel.

## 5. The flow

Recovering at whichever home hub the user goes to, the announcement to the
other home hubs, the wait, cancel from any hub, the all-guardians lock, two
requests at different hubs, what each hub stores, and how a friend's approval
travels are in [identity-recovery-flow.md](identity-recovery-flow.md).
