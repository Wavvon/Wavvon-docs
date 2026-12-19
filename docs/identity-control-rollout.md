# Identity control: work order, effort, the user's answers

> **Status (2026-12-18): decided, the user's direction; not built.** Last of six pages, for
> [identity-control.md](identity-control.md),
> [identity-recovery-guardians.md](identity-recovery-guardians.md),
> [identity-recovery-flow.md](identity-recovery-flow.md),
> [identity-control-security.md](identity-control-security.md) and
> [identity-control-ux.md](identity-control-ux.md). It runs together with the
> multi-device DM work ([multi-device-dms-rollout.md](multi-device-dms-rollout.md) §2),
> which is merged on `develop` and unreleased: the identity crate 0.10.0, the
> hub, and the SDK DM work (Wavvon-sdk-js#124, Wavvon-sdk-rust#128). Those are
> changed in place on `develop`. **Release plan (the user's call, 2026-12-18):
> no intermediate release.** Identity control and the multi-device DMs ship
> together in the next release.

## 1. Upgrade

**No backward compatibility**, as for the DM work. **Everybody creates a new
identity** (answered 2026-12-18): memberships, roles and authorship on hubs
stay with the old keys, and hub owners are re-seated with `wavvon-hub admin
users set-owner`. The clients drop every stored phrase-based identity on first
run and say so. Every device is linked again. The old per-hub
recovery contacts (`routes/recovery.rs`, tables `recovery_settings`,
`recovery_contacts`, `key_rotation_requests`, `rotation_attestations`) are
deleted: an identity that keeps its id after losing its key no longer needs a
per-hub key rotation.

## 2. What changes where

**`server/crates/identity`** (still unreleased at 0.10.0, so no second bump is
needed unless 0.10.0 is published first):

- New: `ControlRecord` (genesis, transfer, recovery) and a chain verifier
  (`verify_control_chain`, the era validity check, fork detection);
  `ControllerCandidate`; `RecoveryPolicy`; `RecoveryRequest` v2;
  `FactorAttestation`; `GuardianApproval`; `GuardianAcceptance`;
  `RecoveryVouch`; `RecoveryCancel`; the phrase key derivations
  (`recovery-phrase/v1`, `recovery-phrase-dh/v1`); a WebAuthn assertion
  verifier (ES256, RS256, EdDSA; `p256` and `rsa`, both MIT/Apache, keep the
  crate's licence rule).
- Changed: `SubkeyCert`, `HomeHubList`, `RevocationEntry`, `DeviceIdlePolicy`
  (controller only), `DeviceKeyRetirement`, `PairingOffer` to v2 with
  `identity_id` and `control_seq`; `DeviceKeyRecord` renames `master_pubkey`;
  `SignedPrefsBlob` v2 signed by a device subkey.
- Deleted: `MasterIdentity::derive_from_*` and `secret_seed`,
  `Identity::master`, `Identity::as_subkey_zero` and
  `DeviceSubkey::subkey_zero_from_entropy`, the phrase-to-identity functions,
  `recovery_request_signing_bytes` and `recovery_attestation_signing_bytes` v1.
- Vectors in `wire-vectors.json` for every new and changed type, including a
  three-record chain (genesis, transfer, recovery) and one WebAuthn assertion
  per algorithm.

**`server/crates/hub`:** tables `identity_control` and the recovery tables
([identity-recovery-flow.md](identity-recovery-flow.md) §2);
`users.master_pubkey` dropped (the id is the roster key), `master_of` resolving
a subkey to the id through certs and the chain; `/auth/verify` with the inline
chain; routes for the chain, candidates, policy, friend table, TOTP enrolment
and check, the passkey page and its result, requests, proofs, approvals,
vouches, cancels, the admin queue; federation for head forwarding, for the
running hub forwarding the request, proofs and lock state to the other home
hubs, for cancels forwarded from any home hub, for copying the TOTP secret to
every home hub, and for friend approval requests; the lower-hash rule when two
records extend one head; a worker that signs the vouch when a wait ends and
expires requests; WebSocket events
`identity_control_changed`, `identity_recovery_requested`,
`recovery_approval_requested`; the permission `identity.recovery.approve`;
capabilities `identity.control`, `recovery.guardians`, `recovery.totp`,
`recovery.passkey`, `recovery.admin.guardian`; the new rows in the member exit
cleanup; the old recovery feature deleted. `e2e-topology` stages: transfer seen
by a peer on another hub; a recovery run at the second of two home hubs with
phrase plus TOTP (the TOTP enrolled at the first); a cancel posted only to the
hub not running the recovery; a locked all-guardians recovery refusing a
cancel; two concurrent requests at two hubs (one wins, the other is voided); a
friend on a third hub approving; a passkey missing on one hub.

**`docs`:** `openapi.yaml`; wire-format.md; identity.md, multi-device.md,
home-hub.md, threat-model.md, e2e-encryption.md, sdk-dm.md, sdk-voice.md,
ws-protocol.md, permissions.md; identity-recovery.md and recovery-attestation.md
marked superseded. The decisions.md entry is written ("Identity control: a
stable id, one master device, recovery by guardians").

**SDKs (js, rust, go, python):** identity creation (genesis, then destroy the
genesis key), chain fetch, verify, pin and rollback refusal for every peer;
cert v2 everywhere; the WebAuthn verifier for peer checks (WebCrypto in JS, the
crate in Rust, the standard library in Go, `cryptography` in Python); the
recovery mechanism as plain calls (open a request, submit a proof, approve as a
friend, cancel, transfer), with no policy of their own; decrypted DMs persisted
in the store (Wavvon-docs#53). A program is a one-device identity: its key file
holds the controller key and its subkey, and it never sets up recovery. A
program names its home hub explicitly (a call the program makes, with the hub
its operator configured); the SDK never designates one by itself.

**`clients` (web and desktop):** the screens of
[identity-control-ux.md](identity-control-ux.md); the identity store keeps the
id, the controller key (master only) and the pinned head instead of the seed;
`holdsMasterSeed` becomes "holds the current controller key"; the backup file
payload; the desktop shell's `identity.rs` mirror and vectors; live specs for
transfer, recovery with cancel, a locked recovery, a friend's approval, a
peer's notice, and an identity with no home hub (DMs and linking disabled with
the reason).

**No automatic home hub, anywhere** (the user's rule, 2026-12-18). A home hub
exists only when the user picks it in the setup wizard. The code that designates
one today, all of which stops:

- Wavvon-sdk-js `src/homeHub.ts` `ensureHomeHubDesignation` (publishes a list
  naming the hub just reached when the identity has none) and Wavvon-sdk-rust
  `src/home_hub.rs` `ensure_home_hub_designation`: removed; the SDKs keep only
  "publish this signed list", which the caller builds from the user's choice.
- Wavvon-clients web `apps/web/src/platform/commands/hubs.ts` (`if
  (isFirstHub) await ensureHomeHubDesignation(id, url)`) and its wrapper in
  `apps/web/src/platform/commands/identity.ts`, with
  `apps/web/src/platform/__tests__/homeHubDesignation.test.ts`.
- Wavvon-clients desktop `apps/desktop/src-tauri/src/hub_session.rs`
  (`crate::home_hub::ensure_designation` on connect) and
  `apps/desktop/src-tauri/src/home_hub.rs`.
- The docs that describe it: multi-device.md ("Migration of existing
  single-key identities", step 3), home-hub.md, and multi-device-dms-plan.md §3
  ("names the hub it reached as its home hub").

## 3. Work, in execution order

One PR at a time. "Needs" names what must be merged first. The SDK DM work is
already merged; steps 4 to 7 change it in place on `develop`, so each SDK is
changed once more, not twice.

| # | Repo | Work | Needs | Size |
|---|---|---|---|---|
| 1 | `server/crates/identity` | §2 identity crate | nothing | L, 6 d |
| 2 | `server/crates/hub` | §2 hub, integration tests, `e2e-topology` stages | 1 | XL, 12 d |
| 3 | `docs` | §2 docs (route shapes) | 2 | M, 2-3 d |
| 4 | `sdks/Wavvon-sdk-js` | §2 SDKs, plus the remaining DM work of multi-device-dms-rollout.md step 4 | 1, 2, 3 | L, 6 d |
| 5 | `sdks/Wavvon-sdk-rust` | the same as 4 | 1, 2, 3 | L, 6 d |
| 6 | `sdks/Wavvon-sdk-go` | chain, certs, pins, peer checks, program identity, DMs as in the DM rollout | 1, 2, 3; 5 for the cross-SDK smoke | M, 3-4 d |
| 7 | `sdks/Wavvon-sdk-python` | the same as 6 | 1, 2, 3; 5 | M, 3-4 d |
| 8 | `clients` (web + desktop) | §2 clients, plus multi-device-dms-rollout.md step 8 | 4, 5 | XL, 12 d |
| 9 | release | One release for both features, no intermediate one: SDKs, then clients, then the server (the hub no longer bundles a client, so nothing to bump); release notes say every identity is created again, every hub owner is re-seated, and every device is linked again | 1-8 | S |

**Effort:** about 50-55 engineer-days for identity control, plus what is left
of the DM work in the clients and in the Go and Python SDKs. Most of the risk is in step 2
(federation of requests, vouches and heads) and step 8 (the passkey hand-off on
desktop, and the setup wizard).

## 4. Deferred

- A local lock (PIN, OS keystore, biometrics) on the controller key. With the
  uncancellable all-guardians recovery it is the remaining mitigation of a
  stolen unlocked master ([identity-control-security.md](identity-control-security.md) §1).
- Recovering preferences: the prefs blob is not wrapped to the phrase; after a
  recovery the user configures preferences again (answered 2026-12-18).
- History after a recovery: nothing old is readable on a recovered identity
  unless a re-linked install kept its local store. A backup on the home hubs
  stays "not now" ([multi-device-dms-plan.md](multi-device-dms-plan.md) §1).
- Hub key rotation inside a policy: a home hub that rotates its key is
  followed through its published rotation; reissuing the policy is not
  automated.
- Guardians that are hubs the user is not a member of (a "recovery service"
  hub) work with the same records but get no product surface now.

## 5. Answered by the user on 2026-12-18

1. **Existing identities:** everybody creates a new identity, as with the DMs
   (§1).
2. **Home hub:** never automatic. Until the user picks one in the setup, DMs,
   linking, synced preferences and recovery are shown disabled with the reason,
   and the dot and triangle cover the home hub as well as recovery (§2,
   [identity-control-ux.md](identity-control-ux.md) §1-§2). This overrides an
   earlier answer the same day that kept the first home hub automatic.
3. **One hub able to recover alone:** refused at save, not only warned; since
   answer 6, "one hub" means any single home hub, and TOTP counts as producible
   by every home hub
   ([identity-recovery-guardians.md](identity-recovery-guardians.md) §4).
4. **Stolen unlocked master:** a recovery that proves every configured guardian
   cannot be cancelled ([identity-recovery-flow.md](identity-recovery-flow.md) §1).
5. **Shortest waiting period:** 1 day; choices 1, 3, 7, 14, 30 days.
6. **Which hub recovers:** any one of the user's home hubs runs and vouches
   for a recovery alone; there is no vouch quorum. This replaces an earlier
   answer the same day ("Q = 2 recommended"). The TOTP secret is copied to every
   home hub, a passkey is registered on every home hub, an admin guardian may be
   the admin of any home hub, and a policy any single home hub could complete by
   itself is refused ([identity-recovery-guardians.md](identity-recovery-guardians.md) §2-§4,
   [identity-recovery-flow.md](identity-recovery-flow.md) §1).
7. **A slave removing itself:** allowed; it signs only its own retirement.
8. **Friend consent:** a friend accepts before becoming a guardian.
9. **Passkey tied to a hub:** acceptable; since answer 6 it is registered on
   every home hub, and the app flags each registration whose hub is
   gone.
10. **Preferences after a recovery:** not recoverable through the phrase; the
    user configures them again.
11. **Words on screen:** "Master" and "Linked" (Italian "Master",
    "Collegato").
12. **Expiry and limits:** a request expires 14 days after its wait ends; at
    most 3 open per identity.

No question is open.
