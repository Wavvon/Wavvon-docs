# Multi-device E2E DMs: upgrade, work order, comparison

> **Status (2026-12-18): decided, the user's direction; not built.** The third
> page of the design. [multi-device-dms.md](multi-device-dms.md) holds the keys,
> sessions, envelope and lifecycle;
> [multi-device-dms-plan.md](multi-device-dms-plan.md) holds history at
> pairing, idle devices and voice. This page covers what the upgrade does to
> users, the work in execution order, and what other messengers do.
>
> **Superseded in part (2026-12-18, decided, not built):** the identity control
> work ([identity-control.md](identity-control.md)) changes the identity crate
> and hub again before the SDK steps, so steps 4 to 8 below are merged into the
> order in [identity-control-rollout.md](identity-control-rollout.md) §3 and
> each SDK changes once. In §1, "the device with the recovery phrase" becomes
> "the master device", and a paired device is linked again from the master.

## 1. Upgrade: nothing old is kept

**No backward compatibility at all** (the user's direction). The old is
thrown away, every pairing is dropped, and every device is linked again.

- **Code deleted.** v1 and v2 send and receive go from the SDKs, together with
  the interim fix: `dr-alt/<conv>`, `ALT_CAP`, `otherDeviceWrote`, `setAside`,
  `adopt` and `DrMeta` in `sdk-js/src/dm.ts` and `sdk-rust/src/dm.rs`, the
  `own_message` error, and the clients' mappings of those keys
  (`apps/web/src/platform/dmStore.ts`, `apps/desktop/src-tauri/src/dm_store.rs`).
  Old ratchet sessions are deleted from every store. The canonical DH key goes
  too ([multi-device-dms-plan.md](multi-device-dms-plan.md) §3).
- **Pairings dropped, from both ends.** On its first run, the updated client on
  a device that holds the phrase signs a `RevocationEntry` for every paired
  subkey in its registry (`GET /identity/{master}/devices`), through the
  existing revocation path. Independently, the updated client on a device that
  was paired before the update sees that it has no device record from a v3
  pairing, stops, and deletes that account locally. So whichever device updates
  first, the old pairing ends. On the hub, the only migration is a schema step
  that drops `dh_keys`. It keeps the old DM rows.
- **What the user meets on upgrade.**
  - *On the device with the recovery phrase:* a notice: "The update unlinked
    your other devices (Phone, Laptop). Link them again to use them with
    encrypted messages and voice." Its conversations stay. Old messages show
    where this device still has its local copy (`rx/`, `own/`). Everything else
    collapses into one line: "Older messages from before the update can't be
    read on this device".
  - *On a device that was paired:* "This device was unlinked by the update.
    Link it again from a device that has your recovery phrase." Its account
    and local copies are removed, so a message that only this device could
    read is gone.
  - *When linking again:* the new device can take "Transfer message history"
    ([multi-device-dms-plan.md](multi-device-dms-plan.md) §1), which carries
    over whatever old messages the confirming device
    still shows. That is the only way old messages reach a re-linked device.
  - *Peers* see each re-linked device as a new device under the same master,
    which is a notice and not a block
    ([multi-device-dms.md](multi-device-dms.md) §7).
- Conversation ids and members do not change.

**Hubs of different ages.** A client sends v3 only when two things hold: its
home hub advertises `dms.devices`, and the peer has at least one device record.
An old hub serves no records, so a peer behind one is detected before
sending. Then the conversation says so and sending is off. There is no
automatic plaintext, and the explicit plaintext path stays as it is. A v3
envelope that still reaches an old hub fails its signature check there, and
the outbox marks it `delivery_failed`, as it does today. Voice follows the same
rule, through its own capability string: a hub without device-keyed voice
cannot host a call with an updated client.

## 2. Work, in execution order

All of it goes into the current minor release. The steps run one repo at a
time. "Needs" names what must already be merged.

| # | Repo | Work | Needs | Size |
|---|---|---|---|---|
| 1 | `server/crates/identity` | `DeviceKeyRecord`, `DeviceKeyRetirement` (signed by the master or the device itself), `DeviceIdlePolicy`; v3 envelope signing bytes, body seal/open, `dr-init/v3`; `voice-key/v2` wrap; `PairingComplete` without `wrapped_dh_seed_hex` and with `wrapped_history_key_hex` and `history_sha256`; `DhKeyRecord` deleted. Vectors in `wire-vectors.json`: `device_dh_key`, `device_retire`, `device_idle`, `dr_session_v3`, `dm_envelope_v3`, `voice_key_wrap_v2`, `history_wrap`; old DH, v1/v2 DM and voice v1 vectors removed. Crate version bump (published with the hub release). | nothing | M, 3 d |
| 2 | `server/crates/hub` | `device_keys` table (records, policies, `last_seen_at`, `detached_at`) and a schema step dropping `dh_keys`; PUT/GET/`seen` routes, federated fetch and cache, replication including `last_seen_at`; the idle worker; the revocation and retirement cascade; v3 in `send_dm`/`receive_federated_dm`, the 409 `devices_changed`, the sender mirror; `dm_devices_changed`; `voice_join` carrying the record, voice key messages with device ids; the history blob route; the `dh-key` routes deleted; exit cleanup; capability `dms.devices` and one for device-keyed voice; integration tests; `e2e-topology` stages: 2+2 devices on two hubs for DMs, an idle detach, and alliance voice with a visitor | 1 | L, 6-7 d |
| 3 | `docs` | `openapi.yaml` (new routes, removed `dh-key`); wire-format.md; e2e-encryption.md and sdk-dm.md (v3); sdk-voice.md and voice-transport-v2.md (device keys); multi-device.md (pairing fields, re-link); ws-protocol.md (`dm_devices_changed`, voice fields); threat-model.md (the own-DMs line goes) | 2 (route shapes) | S, 1-2 d |
| 4 | `sdks/Wavvon-sdk-js` | device record, retirement, idle policy and `seen`; device directory and master pins; pairwise sessions; v3 seal/open and the 409 retry; voice on device keys; history export/import in pairing; the upgrade step (§1); v1, v2, the interim fix and `dh.ts` publish deleted; REST regenerated from step 3; tier-2 smoke with step 7f now passing | 1, 2, 3 | L, 5 d |
| 5 | `sdks/Wavvon-sdk-rust` | the same as step 4 (the desktop shell's DMs and native voice use it); asserts the vectors through the `wavvon-identity` crate | 1, 2, 3 | L, 5 d |
| 6 | `sdks/Wavvon-sdk-go` | DMs v3 and voice on device keys, as far as it implements them (sdk-dm.md: Go has DMs); vectors; smoke against step 5's Rust `dm_echo` | 1, 2, 3; 5 for the cross-SDK smoke | M, 3 d |
| 7 | `sdks/Wavvon-sdk-python` | the same as step 6 | 1, 2, 3; 5 for the cross-SDK smoke | M, 3 d |
| 8 | `clients` (web + desktop) | pin the SDKs from steps 4 and 5; device publish and `seen` on connect; the upgrade notices (§1); device notices and the per-device #919 warning; history choice on both pairing screens; Settings → Devices with retire, idle setting and last used; stores and i18n; vectors resynced; live specs: two paired browsers per side reading each other's DMs, voice from a paired device, an alliance visitor's voice | 4, 5 | L, 4-5 d |
| 9 | release | SDKs published (npm, crates, Go, PyPI), then the clients, then the server with `clients.ref` bumped. The release notes say that every device must be linked again | 1-8 | S |

Total: about 30-35 engineer-days. Steps 4 to 7 could run in parallel once 1
to 3 have merged, but by the one-PR-at-a-time rule they run in the order shown.
Step 8 is the only step that needs two SDKs.

## 3. How others do it

| | E2E for 1:1 text | Device keys | Fan-out | History on a new device |
|---|---|---|---|---|
| **Signal** | Yes | Linked devices are provisioned with the account's identity key; each device has its own sessions *(per-device session detail from the protocol docs; uncertain wording)* | Sender encrypts per device | Optional at linking (2025): the primary builds an encrypted archive, its key goes in the provisioning message, and the server only relays. Media from the last 45 days. Separately, Secure Backups on the server, opened with a recovery key |
| **WhatsApp** | Yes | Each device has its own identity key; companions are linked by the phone | Client fan-out to every device of both sides; groups use Sender Keys | The phone sends an encrypted bundle of recent messages; the key goes in a separate E2E message and is deleted after import (2021 design) |
| **Matrix** | Yes (rooms, DMs included) | Per-device keys; cross-signing: master → self-signing → each device | Megolm session per sender per room, shared to each device over Olm | Server-side key backup encrypted to a recovery key; unverified devices are flagged |
| **Discord** | No: text is not E2E, by policy (content moderation) | None for text | Not applicable: the server holds plaintext | Everything, from the server. Calls are E2E (DAVE, introduced 2024, default for calls since early 2026) |
| **Telegram** | Only in "secret chats" | Secret chats belong to the two devices they started on | None: a secret chat does not sync | Cloud chats (not E2E) sync to every device; secret chats never do |

**What follows.** Signal, WhatsApp and Matrix all encrypt per device and differ
only in how a new device gets history, which is the choice made in
[multi-device-dms-plan.md](multi-device-dms-plan.md) §1.
Discord and Telegram get multi-device by keeping the text readable on the
server. Wavvon has already refused that for DMs, so they are not models here.
WhatsApp is closest to this design: its own key per device, linked by an
existing device, client fan-out for 1:1, history pushed at linking.

## Sources

- Signal, [A Synchronized Start for Linked Devices](https://signal.org/blog/a-synchronized-start-for-linked-devices/); [Introducing Signal Secure Backups](https://signal.org/blog/introducing-secure-backups/)
- WhatsApp, [How WhatsApp enables multi-device capability](https://engineering.fb.com/2021/07/14/security/whatsapp-multi-device/)
- Matrix, [Client-Server spec, end-to-end encryption](https://spec.matrix.org/latest/client-server-api/#end-to-end-encryption); cross-signing [MSC1756](https://github.com/matrix-org/matrix-spec-proposals/pull/1756)
- Discord, [Meet DAVE](https://discord.com/blog/meet-dave-e2ee-for-audio-video); [Every voice and video call on Discord is now end-to-end encrypted](https://discord.com/blog/every-voice-and-video-call-on-discord-is-now-end-to-end-encrypted)
- Telegram, [FAQ: secret chats](https://telegram.org/faq#secret-chats)
