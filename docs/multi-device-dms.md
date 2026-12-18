# Multi-device E2E DMs: every device reads and writes every conversation

> **Status (2026-12-18): decided, the user's direction (decisions.md, "Every
> linked device reads and writes every DM"). The identity crate (0.10.0) and the
> hub are built (Wavvon-server#645: `dms.devices`, `voice.devicekeys`); the SDKs
> and clients are not.** It replaces the
> shared-DH-key model in [e2e-encryption.md](e2e-encryption.md)
> ("Multi-device", "Subkey-only devices") and the interim kept-sessions fix
> (Wavvon-sdk-js#117, Wavvon-sdk-rust#124, Wavvon-clients#1006), which is
> deleted. Voice moves to the same device keys in the same release. These are
> in [multi-device-dms-plan.md](multi-device-dms-plan.md): history at pairing,
> automatic detaching of unused devices, voice on device keys, how Signal,
> WhatsApp, Matrix, Discord and Telegram do it, and the work in order.
>
> **Superseded in part (2026-12-18, decided, not built):
> [identity-control.md](identity-control.md).** The master is no longer derived
> from the phrase. An identity is a stable id; one master device holds a
> movable controller key; every other device is a slave. Below, read "master"
> as "the identity id" where something is pinned or named, and as "the
> controller key" where something is signed. Device DM keys, the pairwise
> ratchet, the v3 envelope and voice on device keys are unchanged. The
> passages that change are marked in §3 and §7.

## 1. The goal, and why the current model cannot reach it

Every linked device receives every DM from the moment it is linked, can send,
and can read what the user's other devices sent. Today it cannot. Every device
shares **one** canonical DH key (`crates/hub/src/routes/dh_keys.rs`, handed over
in `PairingComplete.wrapped_dh_seed_hex`). The double ratchet
([e2e-encryption.md](e2e-encryption.md), v2) is a two-party protocol, so as
soon as one device replies, the user's other devices lose the chain. And what a
device sends is readable only on that device (`own/<id>`). There is also a hub
gap: **nobody copies a DM to the sender's other home hubs**
(`queue_home_hub_mirrors` in `crates/hub/src/routes/dms/messages.rs` skips the
sender).

## 2. The design in one paragraph

Use client fan-out, as Signal and WhatsApp do. Each install gets its own
random X25519 **device DM key**. The device signs it, and the signature is
chained to the master through the existing `SubkeyCert`. To send, a device
encrypts the message body **once** under a fresh 32-byte key K. It then wraps
K separately for every device of the recipient and every *other* device of the
sender, each through a double-ratchet session for that pair of devices. The
hub stores one row per message, holding the body and all the wraps. Every
device reads the same row and opens its own slot.

## 3. Device DM keys

**Record** `DeviceKeyRecord`, tag `wavvon/device-dh-key/v1\0`, fields in
length-prefixed order: `master_pubkey`, `device_id` (16 random bytes, hex),
`signer_pubkey`, `dh_pubkey_hex`, `label`, `issued_at` (u64). It carries the
signer's `SubkeyCert` beside the signature. A verifier checks the cert
against `master_pubkey`, then the record against `cert.subkey_pubkey`. That
works for every device, because each one now holds a cert: a paired device
holds its own, and an install with the phrase holds the self-cert for subkey 0
(decisions.md, "Devices stay subkeys"). *(Superseded: there is no subkey 0 and
no phrase install. Every device, the master included, holds a random subkey
whose cert v2 is signed by the controller key; `master_pubkey` becomes
`identity_id`. See [identity-control.md](identity-control.md) §5 and §8.)*

- **Random, one per install, never derived.** The key is not derived from the
  signing key. Two installs restored from the same phrase share subkey 0, so a
  derived key would recreate today's bug for them. `device_id` is what keeps
  those two installs apart.
- **A key never changes.** A device never rotates its DM key. A new key means
  a new `device_id`. So "same `device_id`, different key" is never routine
  (see §7).
- **Retirement.** A paired device is retired by the existing
  `RevocationEntry` for its subkey, which retires every record that subkey
  signed. An install that holds the phrase signs with subkey 0, which cannot
  be revoked, so it needs a new `DeviceKeyRetirement`, tag
  `wavvon/device-retire/v1\0`: `master_pubkey`, `device_id`, `retired_at`. It
  is signed by the master, or by the retired device itself (a device may always
  give itself up). A home hub can also **detach** an unused device on the
  user's own signed instruction; see
  [multi-device-dms-plan.md](multi-device-dms-plan.md) §2. *(Superseded: with
  no subkey 0, every device is retired by a `RevocationEntry` from the
  controller key or by its own retirement; a recovery ends every device at once
  because its cert is no longer carried. See
  [identity-control.md](identity-control.md) §4.)*
- **No limit on the number of devices** (the user's direction). The envelope
  grows by about 250 bytes per device (§5).

**Publication.** On connect, a device PUTs its record to every hub in its home
hub list. This runs on the same path as `ensureSelfDeviceCert` and after it.
Storage is a new table `device_keys (master_pubkey, device_id, record_json,
published_at, retired_at)`, replicated between home hubs the way certs are.
`GET /identity/{master}/device-keys` returns the live records and the
retirements. Revocations stay at `/identity/{master}/revocations`.

**Discovery across federation.** A client asks **its own home hub** for any
master, including its own. If that hub is a home hub of the master, it answers
from its table. Otherwise it fetches from the master's designated home hubs
(the designation lookup `fetch_remote_designation` already exists in
`dms/messages.rs`) and caches the result for 10 minutes. The client verifies
every record chain and checks revocations itself, so the hub is trusted only
to be available. It cannot add a device (it holds no master signature). It can
hide one, which then misses messages and shows its owner "not encrypted for
this device". It can hide a retirement, which is the residual risk: a
compromised device keeps receiving until a fetch from another home hub shows
it. To bound that, the client reads every home hub of the master it can reach
and takes the union of the retirements.

## 4. Session model: one ratchet per pair of devices

**Chosen for 1:1: a pairwise double ratchet.** A session is keyed by
`(conv_id, my device_id, their device_id)`. It is initialised as v2 is today:
static×static and then ephemeral×static. The difference is that the statics
are now the two **device** keys, with a new info string `wavvon/dr-init/v3`.
The KDFs, the skip cache and the `dr_session` vector shape carry over.

**The alternative was a Megolm-style sender key** (one ratchet per sender per
conversation, shared with each device). Its saving, one body encryption, the
body-plus-wraps layout already has. It still needs a pairwise channel to
deliver the key, a revoked device keeps it so every other device must rotate,
and its post-compromise recovery is weaker. Matrix uses it because rooms are
groups; Wavvon has no group DMs (decisions.md, "Direct messages are 1:1
only"). **Pairwise wins**: the ratchet code and vectors carry over, every pair
keeps forward secrecy and post-compromise recovery, and revoking a device
needs no rekeying: senders stop wrapping for it.

**Both sides starting at once** yields two sessions for one pair; the receiver
adopts the incoming one and keeps the previous one for messages in flight.
That is the only kept second session left, scoped to one pair of devices,
never a conversation-wide guess.

## 5. Envelope v3

```json
{ "v": 3, "conv_id": "...", "message_id": "<uuid, sender-chosen>",
  "sender_pubkey": "<canonical>", "sender_device_id": "...", "signer_cert": {...},
  "body_nonce_hex": "...", "body_ct_hex": "...",
  "slots": [ { "device_id": "...", "dh_pubkey_hex": "<ratchet key>",
               "message_index": 0, "prev_count": 0, "key_ct_hex": "..." } ],
  "signature_hex": "..." }
```

- **Body:** AES-256-GCM(K, random nonce, `{"content","attachments"}`), with
  AAD `conv_id || message_id`.
- **Slot:** AES-256-GCM(mk, `derive_nonce(mk)`, K), where mk is the ratchet
  message key. That is 48 bytes, about 250 bytes of JSON per slot.
- **Signing bytes:** `wavvon/dm-ciphertext/v3\0`, then `lp(conv_id)`,
  `lp(message_id)`, `lp(sender_device_id)`, `lp(body_nonce)`, `lp(body_ct)`,
  `u32 slot_count`, then each slot sorted by `device_id`: `lp(device_id)`,
  `lp(dh_pubkey)`, `u32 index`, `u32 prev`, `lp(key_ct)`. The signature is the
  device's key, cert-chained as v2 is today (`verify_tiered_signature`).
- **Size:** the body travels once. DM attachments are still inline inside it
  ([attachments.md](attachments.md) §8), and that is why the body is not
  encrypted per device. Two plus three devices add about 1 KB. With no
  device limit, the only bound is the hub's request-body limit, which
  thousands of slots would still fit under.

## 6. Hub: storage, delivery, federation

- **Storage is unchanged.** One `dm_messages` row per message, with the
  envelope in `ciphertext_json`. The row id becomes the sender's
  `message_id`, checked to be a fresh UUID, which also dedupes mirror copies.
  There is no per-device mailbox: unlike Signal's server queue, which is
  emptied on delivery, a home hub *keeps* the history, so every device can
  page the same rows.
- **`send_dm` checks the device set.** It verifies v3 the same way at every
  hub. Where it knows the lists, it checks that every live device of the
  sender (other than `sender_device_id`) and of the recipient has a slot or
  is named in the request's `left_out_devices`, the devices the sender
  blocked (§7), carried beside the envelope so the signed bytes do not
  change. On a mismatch it answers 409 `devices_changed` with the current
  lists, and the client refreshes and seals again, as Signal's server does.
  For a remote recipient it does not know, it accepts.
- **Federation.** `FederatedDmRequest` carries the envelope unchanged. New:
  the hub where the message is sent also queues mirror copies to the
  **sender's** other home hubs, which closes the gap from §1.
- **Events, cleanup, capability.** `dm_devices_changed { master }` goes to
  local sessions sharing a conversation with that master when its device set
  changes (the 10-minute TTL is the fallback). `device_keys` rows join the
  member cleanup in `routes/moderation/exit.rs`. Capability `dms.devices`.

## 7. Device lifecycle

- **Linking.** N creates its DM key at claim and publishes the record once its
  cert arrives. Every message sealed after that includes N. History from
  before the link is a separate choice
  ([multi-device-dms-plan.md](multi-device-dms-plan.md)).
- **Revoking or retiring.** Senders drop the device on `dm_devices_changed`,
  or after 10 minutes at the latest. Nothing is rekeyed. The device keeps
  whatever it had already decrypted, as in every messenger.
- **Offline for a long time.** Its slots wait in the rows on the home hub.
  Reading them in order needs no skipped keys. Only hub retention, which
  deletes rows, takes them away, unless the device's own idle setting detaches
  it first ([multi-device-dms-plan.md](multi-device-dms-plan.md) §2).
- **Restored from the phrase on a new device.** *(Superseded: the phrase no
  longer restores anything. A recovery by guardians unlinks every device and
  gives every device a new `device_id`; a transfer changes no device. See
  [identity-control.md](identity-control.md) §7 and §8.)* The install creates a new
  `device_id`, and peers see a new device. The old installs' records stay
  until retired: Settings → Devices lists them, and a device that holds the
  phrase can retire them.
- **Unknown device, and the changed-key warning (Wavvon-clients#919).** Trust
  is anchored on the **master**, pinned on first use per peer *(superseded: on
  the identity id plus the highest control sequence seen,
  [identity-control.md](identity-control.md) §6)*:
  - *A new device under the pinned master* (the user's own or the peer's) is
    a notice in the conversation, not a block. Its chain proves the master
    consented, which is the trust Matrix's cross-signing gives.
  - *A known `device_id` whose key changed* is the #919 blocking warning,
    scoped to that device: only that device is left out of fan-out until the
    user accepts it.
  - *A different master for the same peer pubkey* blocks the whole
    conversation, as #919 does today.
- **Voice moves too, in the same release.** Voice sender keys are wrapped to
  the device that joined, and the join carries that device's record. Pairing
  stops handing out the canonical scalar, and a revoked device can no longer
  unwrap voice keys ([multi-device-dms-plan.md](multi-device-dms-plan.md) §3).

## 8. Migration and gating

**No backward compatibility at all** (the user's direction). v1, v2, the
interim fix and the canonical DH key are deleted. Every pairing is dropped, and
every device is linked again. Old messages remain only where a device kept a
local copy, or arrive through history transfer when a device is linked again.
A peer behind a hub without `dms.devices` is detected before sending, and
sending stays off. The exact steps and what the user sees on each device are
in [multi-device-dms-rollout.md](multi-device-dms-rollout.md) §1.

## 9. Questions answered

The work, in execution order with its dependencies (about 30-35
engineer-days, all in the current minor release), is in
[multi-device-dms-rollout.md](multi-device-dms-rollout.md) §2.

Answered by the user on 2026-12-18: history by transfer at pairing (no backup
for now), no backward compatibility, no device limit, a per-device idle
setting, voice plus the Go and Python SDKs in the same release, and an idle
default of **90 days** for a new device, with choices of 7, 30, 90, 180 and
365 days, or Never ([multi-device-dms-plan.md](multi-device-dms-plan.md) §2).
No question is open.
