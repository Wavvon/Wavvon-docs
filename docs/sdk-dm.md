# SDK E2E DMs: a program in an encrypted conversation

> **Status (2026-11-17): built in the Rust SDK** (Wavvon-sdk-rust#20, `Client::dms()`,
> smoke-tested against a real hub) **and the Go SDK** (Wavvon-sdk-go#16, `Client.DMs()`,
> smoke-tested against a real hub and against the Rust SDK) **and the
> Python SDK** (Wavvon-sdk-python#15, `client.dms()`, same smoke against the Rust
> `dm_echo`). Ships with voice in the SDKs
> that get voice ([sdk-voice.md](sdk-voice.md)): Rust first
> ([Wavvon-sdk-rust#19](https://github.com/Wavvon/Wavvon-sdk-rust/issues/19)),
> then Go and Python. TypeScript, C# and Java have voice since the move to
> WebRTC but no E2E DMs yet; nothing blocks them. Parent: [sdk.md](sdk.md) §8. The scheme is
> [e2e-encryption.md](e2e-encryption.md); the bytes are
> [wire-format.md](wire-format.md). This page says which parts a program must
> implement and what is pinned by vectors.
>
> **Envelope v3 (multi-device, 2026-12-18).** Every linked device reads and
> writes every DM, so a program sends and receives only **v3** and holds a
> **device DM key** of its own ([multi-device-dms.md](multi-device-dms.md)).
> The static DH key, the v1 and v2 envelopes and `GET/PUT /identity/{pubkey}/dh-key`
> are gone. The SDK steps below are being rebuilt on this; until each SDK
> ships it, its DMs do not work against a v3 hub (capability `dms.devices`).

No hub change is needed to *use* E2E DMs from a program: the hub stores and
relays envelopes and verifies their signatures, exactly as for the clients.
Server work is needed only to give the SDKs shared vectors and reusable
primitives (§5).

## 1. Prerequisites

- **A device DM key**: a random X25519 key per install (`generate_device_dh_keypair`),
  never derived and never rotated, with a `device_id` (16 random bytes as 32
  hex characters). The program signs a `DeviceKeyRecord` with its subkey and
  publishes it to every home hub (`PUT /identity/{id}/device-keys`), then
  reports use with `POST .../{device_id}/seen` on connect. A program is a
  one-device identity: it holds the controller key and a subkey cert
  ([identity-control.md](identity-control.md) §8). It names its home hub by an
  explicit call, with the hub its operator configured; nothing designates one
  for it ([identity-control-rollout.md](identity-control-rollout.md) §2), and
  until it does, its DMs fail with a typed "no home hub" error. Voice needs no
  home hub: the record travels inline in the join. Same key for DMs and voice
  ([sdk-voice.md](sdk-voice.md) §2).
- **A peer's devices**: `GET /identity/{id}/device-keys` (with `?hub=` for an
  identity on another hub), keyed by identity id. Verify the control chain and
  every record against it (cert, then record signature), take the union of the
  retirements from every home hub that answers, and compare the chain with the
  **identity pin**: id, sequence and head hash, never allowed to go back
  ([identity-control.md](identity-control.md) §6). A chain below the pin is
  refused and its hub flagged behind; two transfers on the same head are a
  typed **identity conflict** that blocks the conversation until the user
  accepts the new head, and nothing is encrypted to it meanwhile. A peer with no live record is
  `RecipientHasNoDevices`. A 429/5xx/timeout is retried ([sdk.md](sdk.md) §5)
  and never read as either.
- **No silent downgrade.** The SDK never sends a DM in the clear because
  encryption was impossible. Plaintext is a separate, explicit call
  (`send_plaintext`, signing the federated plaintext v2 bytes where the hub
  advertises it); whether to make it is the program's choice.

## 2. Transport

- Create: `POST /conversations` (`createConversation`) with exactly one
  other member: direct messages are 1:1 only (decisions.md, "Direct messages
  are 1:1 only"). List and fetch:
  `listConversations`, `getConversation`.
- Send: `POST /conversations/{id}/messages` with `{ encrypted_envelope,
  left_out_devices }`, a v3 envelope and the `device_id`s of the live devices
  the SDK left out because they are blocked (§3). The list sits beside the
  envelope, not inside it: it is not signed and the wire format does not
  change. A **409 `devices_changed`** means a live device has neither a slot
  nor an entry in that list, and carries the current device lists: refresh,
  seal again and resend. A blocked device is never a reason to stop writing to
  the others.
  Attachments travel inside
  the ciphertext, never beside it ([attachments.md](attachments.md) §8).
- Receive: the WebSocket `dm` event announces a new message; for an
  encrypted one its `content` is the placeholder `[encrypted]`, so the SDK
  fetches `GET /conversations/{id}/messages` (`listConversationMessages`,
  keyset-paged) and decrypts `encrypted_envelope` from the rows. A socket keeps its set of conversations live from
  `dm_member_changed` ([ws-protocol.md](ws-protocol.md)), so a conversation
  opened after connect delivers `dm` events with no reconnect. The Rust SDK
  turns the event into `Dms::poll(conv)`, which returns the messages it has
  not handed out yet, and keeps the plaintext of what it decrypted in the
  store (§4): a ratchet message key is spent by its first read, so reading
  history again would otherwise fail.
- Plaintext JSON inside every ciphertext: `{"content": "...",
  "attachments": [...]}`, `attachments` omitted when empty.

## 3. 1:1 conversations

A program **sends** and **receives** the v3 envelope ([wire-format.md](wire-format.md),
"DM envelope v3"). Nothing older is accepted by a hub.

- **Send.** Pick a fresh `message_id` (UUID) and a random message key K. Seal
  the body once: `AES-256-GCM(K, body_nonce, plaintext)`, associated data
  `conv_id || message_id`. For **every live device** of the peer and of the
  program's own master other than the sending one, take the pairwise double
  ratchet session between the two device keys (init info `wavvon/dr-init/v3`,
  the rest as v2), take its next message key `mk`, and wrap K:
  `AES-256-GCM(mk, derive_nonce(mk), K)`. That is one slot. Sign the signing
  bytes with the subkey (a `signer_cert` rides along when it is not the
  canonical key).
- **Receive.** Verify the signature (and the cert chain, against the sender's
  pinned master), find the slot whose `device_id` is the program's own, advance
  that pair's ratchet to `message_index`, open K, then open the body. A message
  with no slot for the program's device (it was linked or reinstalled after the
  message) is shown as not readable on this device, not as an error.
- **Own messages.** What the program sent is readable on its own other devices
  through their slots. Keep a copy of the plaintext for the sending device
  itself: a ratchet cannot decrypt its own outbound messages.
- **Verify** every envelope before decrypting. The hub checked it too; the SDK
  does not rely on that.
- **Device changes.** `dm_devices_changed` ([ws-protocol.md](ws-protocol.md))
  says a master's list changed; refetch it. A changed `dh_pubkey_hex` for a
  known `device_id` is never accepted (a new key is a new device): that device
  is **blocked**, gets no slot, and goes in `left_out_devices` on every send
  (§2) while the other devices keep getting theirs.

## 4. State the SDK keeps

One store interface (get, put, delete by key), the one sdk-voice.md uses,
with an in-memory default. It holds: identity pins, device pins, the program's own device key and
id, one ratchet session per (conversation, peer device), and **the plaintext
of every message it decrypted or sent**, keyed by conversation and
`message_id`, with the verdict of the signature check made on arrival. Clients
and SDKs persist decrypted DMs on the device (the user's decision, 2026-12-18,
Wavvon-docs#53); an SDK writes them to whatever store the program gives it, so
a program that passes a persistent store keeps its history across restarts.
With identity control ([identity-control.md](identity-control.md) §6) the pins
become identity id plus the highest control sequence seen. Losing the ratchet sessions
(an in-memory store across a restart) leaves the conversations they belong to
unreadable from then on, the same as a client that wipes its storage; the SDK
reports a decryption failure per message and does not try to repair it.

**The history bundle** a device hands to one it is pairing (Wavvon-docs#53),
as the JS and Rust SDKs implement it: UTF-8 JSON
`{"format":"wavvon-dm-history","v":1,"messages":[...]}`, gzip-compressed, then
`nonce(12) || AES-256-GCM(H, nonce, gz, aad "wavvon/dm-history/v1")` with a
fresh 32-byte key H, at most 100 MB. `history_sha256` is the lowercase hex
SHA-256 of the whole bundle as uploaded; H is wrapped to the claiming subkey in
`PairingComplete.wrapped_history_key_hex`. The vector is `history_wrap`.

## 5. Reuse and vectors

**Rust reuses from `wavvon-identity`** (Wavvon-server `crates/identity/src/`,
0.10.0 and later): `DeviceKeyRecord`, `DeviceKeyRetirement`, `DeviceIdlePolicy`
(`signing_bytes`, `verify`), `is_valid_device_id`, `DmEnvelopeV3` and `DmSlot`
(`to_signing_bytes`, `dm_v3_signing_bytes`), `federated_plaintext_dm_v2_signing_bytes`,
`SubkeyCert::verify`, `verify_signature`, and the `dm` module:
`generate_device_dh_keypair`, `device_dh_public`, `generate_device_id`,
`generate_message_key`, `dm_v3_body_seal`/`dm_v3_body_open`,
`dm_v3_slot_seal`/`dm_v3_slot_open`, `dr_root_key`, `dr_kdf_rk`, `dr_kdf_ck`,
`dr_derive_nonce`, `dr_message_seal`/`dr_message_open`, `dr_initiator_init`,
`dr_responder_init` and `dr_dh`. The module is pure: nonces and ephemeral
scalars are arguments. Keeping sessions (the skip cache, the DH-ratchet step
on a new remote key) is still the caller's job. The desktop shell and
`packages/core` keep their own implementations, as for voice, and assert the
same vectors.

**Vectors** in `crates/identity/wire-vectors.json`, asserted by every
DM-capable SDK. Signing bytes and signatures: `device_dh_key`, `device_retire`,
`device_idle`, `dm_envelope_v3`, `federated_plaintext_dm_v2`, `subkey_cert`. The
encryption itself (layout in [wire-format.md](wire-format.md)):

| Vector | Pins |
|---|---|
| `dr_session_v3` | two device scalars and both ephemeral scalars → `rk0`, initiator `rk`/`cks`, message key, nonce, ciphertext of message 0; the responder's `rk`/`ckr`/`cks`, its reply ciphertext, and the initiator's DH-ratchet step on that reply |
| `dm_envelope_v3` | message key, body nonce, plaintext, two slots → body ciphertext, each slot's wrapped key, the signing bytes (slots listed unsorted) and signature |
| `history_wrap` | the history key wrapped to a subkey, and the bundle's SHA-256 |

## 6. Deferred

X3DH prekeys (deferred in e2e-encryption.md for everyone); a session-reset
handshake for a lost ratchet.
