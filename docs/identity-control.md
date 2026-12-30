# Identity control: one stable identity, one master device

> **Status (2026-12-18): decided, the user's direction (decisions.md, "Identity
> control: a stable id, one master device, recovery by guardians"); not built.
> Ships with the multi-device DMs in the next release.** First of six pages. Recovery by
> guardians is in [identity-recovery-guardians.md](identity-recovery-guardians.md)
> and [identity-recovery-flow.md](identity-recovery-flow.md),
> the threat model and the comparison with other systems in
> [identity-control-security.md](identity-control-security.md), the settings
> screens in [identity-control-ux.md](identity-control-ux.md), and the work order
> with the user's answers in [identity-control-rollout.md](identity-control-rollout.md).
> It changes the device model of [multi-device-dms.md](multi-device-dms.md) and
> replaces the phrase-derived master of [multi-device.md](multi-device.md).

## 1. What is wrong today

The master key is derived from the 24-word phrase
(Wavvon-server: `crates/identity/src/master.rs`, HKDF `wavvon/master/v1`), and
the roster pubkey ("subkey 0") *is* the phrase entropy used as an Ed25519 seed.
Anyone who types the phrase **is** the master, on any number of devices, and
nobody is told. The only answer to a leaked phrase is a new identity
([threat-model.md](threat-model.md), "Master key compromise"). The user
rejects that.

## 2. The model in one paragraph

An identity is a **stable identifier** that never changes: contacts pin it,
hubs seat it, messages are attributed to it. Who may act for it is a separate,
movable fact: a **controller key** held by exactly one **master device**. The
link between the two is a short **control chain** of signed, sequence-numbered
records kept on the user's home hubs, like a smart-contract wallet whose address
stays fixed while its signing key is replaced (the comparison is in
[identity-control-security.md](identity-control-security.md) §3). The chain
moves by **transfer** (the master hands the role over, signed by the outgoing
controller) or by **recovery** (guardians verified at the home hubs, vouched by
those hubs, after a waiting period the master can cancel). The phrase, when the
user picks it, is one recovery guardian among others and derives nothing else.

## 3. Terms

| Term | Meaning |
|---|---|
| **Identity id** | The public half of a one-time **genesis key**, 64 hex. The genesis private key signs the genesis record and is then destroyed (zeroized on the creating device, never stored). It keeps the shape of today's pubkeys, so every `users.public_key`-style column and the proof-of-work over the pubkey ([identity.md](identity.md)) keep working. |
| **Controller key** | A random Ed25519 key on the master device. Signs device certs, unlinks, idle limits, the home hub list, the recovery policy, transfers, and recovery cancels. Never signs daily traffic. |
| **Master device** | The one device holding the current controller key. |
| **Slave device** | Every other linked device. Holds its own subkey and device DM key; receives every message; does everything the master does except device and identity management. |
| **Device subkey** | Random Ed25519 key per install, as today. Signs auth challenges, DMs, voice joins. The master device has one too. |
| **Control chain** | Records `0..n`; the last one is the **head**. Its `sequence` is the identity's **control sequence**. |
| **Era** | The span during which one control record is the head. A record signed by a controller names the era it was signed in (`control_seq`). |

## 4. The control record

New envelope `ControlRecord`, tag `wavvon/identity-control/v1\0`, signing bytes
in the crate's length-prefixed style:

`lp(identity_id)`, `u64 sequence`, `lp(prev_hash)` (empty for genesis),
`lp(kind)` (`genesis` | `transfer` | `recovery`), `lp(controller_pubkey)`,
`lp(controller_subkey)` (the master device's own subkey),
`u32 n` + `lp(subkey)`… for `carried_subkeys` (sorted),
`u32 n` + `lp(hash)`… for `carried_records` (sorted SHA-256 hex of each signed
record carried into the new era), `u64 issued_at`, `lp(evidence_hash)` (empty
unless `recovery`).

The record's hash is `SHA-256(signing bytes || signature)`; the next record's
`prev_hash` is that hash. Who signs, per kind:

- **genesis** (`sequence` 0): the genesis key, that is, the identity id itself.
  Names the first controller key and the creating device's subkey. Carries
  nothing.
- **transfer**: the **outgoing** controller. Names the incoming controller and
  the new master's subkey. Carries the full live state: every live subkey
  (every device stays linked, the old master included) and the hashes of the
  live `HomeHubList`, `RecoveryPolicy` and each `DeviceIdlePolicy`.
- **recovery**: the **incoming** controller (proof it holds the key), plus the
  evidence: the request, the factor proofs and the vouch of the home hub that
  ran it ([identity-recovery-flow.md](identity-recovery-flow.md) §1).
  Carries the `HomeHubList` and `RecoveryPolicy` the request was made against,
  and **no subkeys**: a recovery unlinks every device.

**The validity rule, one sentence.** A record signed by a controller is valid
now if it was signed in the head's era, or the head carries it (subkeys by
pubkey, other records by hash). Everything from older eras that the head does
not carry is dead. This is what makes the old phrase, an old controller key on
a stolen laptop, or a certificate signed before a recovery worthless.

**Historical checks are separate.** A message or a vouch received in the past
was verified when it arrived, against the head of that moment, and the client
keeps that verdict with the plaintext (DMs are persisted on the device, see
[sdk-dm.md](sdk-dm.md) §4). A peer meeting the identity for the first time
walks the whole chain: genesis against the id, each transfer against the
previous controller, each recovery against its evidence (§6). Old controller
keys stay in the chain as public keys, so old signatures still verify.

## 5. Records that change signer

Every record that `MasterIdentity` signs today is signed by the **controller
key** and gains `identity_id` (replacing `master_pubkey`) and `control_seq`:
`SubkeyCert` v2, `HomeHubList` v2, `RevocationEntry` v2, `DeviceIdlePolicy` v2
(controller only: a slave no longer sets its own limit),
`DeviceKeyRetirement` v2 (controller, or the device retiring itself), and
`PairingOffer` v2 (carries the head hash). The prefs blob moves the other way:
`SignedPrefsBlob` v2 is signed by **any linked device's subkey** with its cert,
because slaves change preferences too. The blob key stays a random key wrapped
per device at pairing (`BlobKeyShare`); it is no longer derived from a master
seed (`MasterIdentity::secret_seed` goes).

## 6. What a peer verifies, and what it pins

A peer (client, SDK, or hub) pins **(identity id, highest control sequence
seen, head hash)**.

- **Fetching.** `GET /identity/{id}/control` on any home hub returns the chain;
  a client reads every home hub it reaches and keeps the one the fork rule
  below prefers, or the longest when one continues the other.
- **Verifying.** Genesis is signed by the id. Each record's `prev_hash` links
  to the one before. A transfer is signed by the previous controller. A
  recovery is signed by its new controller and carries a valid evidence bundle
  checked against the policy the record before it carries by hash
  ([identity-recovery-guardians.md](identity-recovery-guardians.md) §3): a vouch from one of the
  home hubs listed in that policy, and every factor proof a peer can check
  itself (phrase, passkey and friend proofs; TOTP and admin are hub attestations).
- **Refusing rollback.** A chain whose head is below the pinned sequence is
  refused, unless it leaves the pinned chain by a recovery that wins the fork, and the serving hub is flagged "behind or hiding" in the UI. A hub can
  hide newer records from a client that has not seen them; it cannot make a
  client that has seen them go back.
- **Fork.** Two chains are compared at the first record where they part. A
  recovery wins over a transfer, however long the transfer's branch is; between
  two recoveries the lower record hash wins everywhere (§9). Two transfers (only
  possible with a stolen controller key) are an **identity conflict** that
  blocks the conversation, like today's different-master warning
  (Wavvon-clients#919).
- **What contacts see.** A transfer: nothing. A recovery: a notice in each
  conversation, "Marco recovered access to his identity, vouched by hub A",
  and his old devices leave the device list (§8).

## 7. Transfer ("trasloco")

The target must already be a linked slave; moving to a brand-new device is
"link, then transfer".

1. On the master, Settings → Devices → a slave → **Make this the master**.
2. The slave generates a new controller key C' and posts a
   `ControllerCandidate {identity_id, head_hash, candidate_pubkey, subkey}`
   signed by its subkey to every home hub (new short-lived route, like the
   pairing offer). The master polls and shows C's fingerprint on both screens.
3. The user confirms on the master. It signs the transfer record, posts it to
   every home hub, waits for at least one to accept, then **zeroizes its
   controller key** and shows itself as a slave.
4. Hubs verify, store, replicate (§9), and send `identity_control_changed` to
   the identity's sessions. The new master starts signing. Nothing else
   changes: no cert is re-issued, no DM or voice key moves, peers see nothing.

A hub refuses a transfer while it holds a **locked** recovery request for the
identity, one that has proven every guardian of a policy that locks
([identity-recovery-flow.md](identity-recovery-flow.md) §1).

A transfer can name the device that is already the master: that is how a new
recovery policy enters the chain
([identity-recovery-guardians.md](identity-recovery-guardians.md) §3).

A master that is lost cannot hand anything over. That is what recovery is for:
it ends the old era without any signature from it.

## 8. Devices, certificates, DM and voice keys

- **Who signs a slave's cert:** the controller of the era it was linked in. A
  transfer carries it, so it stays valid without re-issue. A recovery does not,
  so every slave is unlinked; the new master links again what it wants.
- **Linking** is pairing as in [multi-device.md](multi-device.md), with step 4
  allowed only on the master (it signs the cert, the slave's idle policy, and
  can send history). A slave's Settings → Devices has no "Link a device".
- **Device DM keys and voice** are unchanged in mechanism
  ([multi-device-dms.md](multi-device-dms.md),
  [multi-device-dms-plan.md](multi-device-dms-plan.md) §3). `DeviceKeyRecord`
  keeps its signer (the device subkey) and swaps `master_pubkey` for
  `identity_id`; its embedded cert is v2. A recovery leaves every old record
  without a valid cert, so senders drop those devices without any retirement.
  After a recovery every device, the new master included, gets a fresh
  `device_id`: a device never comes back as itself.
- **Re-linking the same install** after a recovery keeps its local DM store,
  because the identity id did not change; it gets a new `device_id`.
- **Idle limits** ([multi-device-dms-plan.md](multi-device-dms-plan.md) §2) are
  set per slave by the master only, 90 days when the master does not choose.
  The master device is never detached for being idle.

## 9. Home hubs: storage and replication

New table `identity_control (identity_id, sequence, kind, record_json,
record_hash, received_at)` on every home hub, plus the recovery tables of
[identity-recovery-flow.md](identity-recovery-flow.md) §2.
Replication follows [home-hub.md](home-hub.md): the client writes every record
to every reachable home hub, and devices re-publish what a hub is missing. One
addition, because a recovery is made by hubs and a lost master cannot carry
anything: **a home hub that accepts a higher head forwards it to the other home
hubs in the carried `HomeHubList`** (`POST /federation/identity-control/{id}`),
and each verifies it independently. A recovery runs at one home hub, so that
hub also forwards the request, every proof, and its lock state to the others,
and every hub forwards a cancel it receives
([identity-recovery-flow.md](identity-recovery-flow.md) §1). If two records
extend the same head and one is a recovery, every hub and peer keeps the lower
record hash.

**Auth on every hub.** `/auth/verify` takes `{subkey_sig, subkey_cert (v2),
control_chain}`. The chain travels inline, so a hub that is no home hub of the
identity (or an identity whose user has not chosen a home hub yet) can still
verify the cert without a fetch. The hub caches the chain, keeps the highest head it has seen
from anyone, and refuses a cert that is dead at that head. The six-hour worker
that polls revocations (`subkey_revocation_worker.rs`) also polls the head.
