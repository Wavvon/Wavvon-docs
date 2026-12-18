# Multi-device E2E DMs: history, idle devices, voice

> **Status (2026-12-18): decided, the user's direction; not built.** Companion
> to [multi-device-dms.md](multi-device-dms.md), which holds the design. This
> page covers history at pairing (option (a), chosen), the per-device idle
> setting and voice on device keys. The upgrade, the work order and the
> comparison are in [multi-device-dms-rollout.md](multi-device-dms-rollout.md).
>
> **Superseded in part (2026-12-18, decided, not built):
> [identity-control.md](identity-control.md).** Only the master device confirms
> a pairing (so history comes from the master), only the master sets a slave's
> idle limit (90 days when it does not choose), and the master device itself is
> never detached. "The device holding the phrase" below reads "the master
> device". Voice on device keys (§3) is unchanged.

## 1. History for a newly linked device

From the moment it is linked, a device is in every slot
([multi-device-dms.md](multi-device-dms.md) §5). The rows sent *before* that
carry no slot for it. **Chosen: (a), transfer at pairing.** (b), a backup on
the home hubs, is not built now. It is kept below as the record of what it
would cost.

### (a) Transfer from a linked device at pairing, as WhatsApp and Signal do (chosen)

**How.** At pairing step 4 ([multi-device.md](multi-device.md)), E (the device
confirming the pairing) asks "Transfer message history?". If yes:

1. E builds a bundle from what it can already show: its local plaintext of
   every DM row, received (`rx/`) and sent (`own/`), as
   `{conv_id, message_id, sender, created_at, content, attachments}`.
2. E compresses the bundle and encrypts it under a fresh AES-256 key H, then
   uploads it to the home hub N claimed against
   (`POST /identity/pairing/history/{token}`). The upload expires with the
   pairing offer plus an hour and is deleted after its first download.
3. `PairingComplete` gains `wrapped_history_key_hex` (H, ECIES-wrapped to N's
   subkey, exactly like `wrapped_blob_key_hex`) and `history_sha256`.
4. N downloads the bundle, checks the hash, decrypts it and imports it into its
   local store by `message_id`. The rows it lists from the hub then render from
   that store.

**What the hub holds:** an opaque ciphertext for at most an hour, with its key
never on the hub. The rule "a hub may hold what you sign or encrypt, never
what can reconstitute you" (decisions.md) is met with room to spare.
**Security:** nothing long-lived is added. A later key compromise plus an old
database dump opens nothing new. The bundle is E's word, and E is the user's
own device, confirmed by fingerprint at pairing.
**UX:** one question at pairing, and every conversation on the new device
looks like the old one.
**Limits:**

- N gets only what E holds. If E is itself recent, or its browser storage was
  cleared, N gets the same gaps.
- E must be online, but pairing already needs E to confirm.
- A device restored from the phrase, with no other device left, gets nothing.
- Inline attachments can make the bundle large, so it needs a cap (for
  example 100 MB, with attachments optional).

**Effort:** S-M. Two `PairingComplete` fields plus a vector, one short-lived
blob route, the bundle format in both SDKs, and one choice in both pairing
screens.

### (b) Encrypted backup on the home hubs, as Matrix does (not now)

**How it would work.** Each device appends `message_id → K`, encrypted under a
backup key B, to a store on its home hubs. B is derived from the phrase and
wrapped to paired devices at pairing, and it is never stored on a hub, so the
vault rule holds. A new device holding B would open every body.

**Why not now.** It is the only way to get history back after losing every
device. But B is long-lived, so history loses forward secrecy: anyone who ever
held B, plus a database dump, reads every past message. And a revoked device
keeps B unless B rotates on every revocation. Effort: M-L. If it comes back,
it needs its own decision on those key rules.

## 2. Unused devices detach themselves (a per-device setting)

**The user's rule:** each device has a setting, "if this device is not used
for X days, unlink it". The device cannot enforce this itself, because an
unused device is exactly the one that does not run. So the setting lives on
the home hubs, signed by the user, and the home hubs measure and act on it.
The final step is always signed by the user's own keys, never by a hub.

**Where the threshold lives.** A new signed record `DeviceIdlePolicy`, tag
`wavvon/device-idle/v1\0`, with `master_pubkey`, `device_id`, `max_idle_days`
(u32, where 0 means never), `sequence` (u64) and `issued_at`.

- *Who signs it:* the device it applies to (cert-chained, like its key
  record), or the master. That is the same power as retiring a device: a
  device sets its own value, and only the device holding the phrase can set
  another device's. *(Superseded: the controller key only, that is, the master
  device; a slave can view its limit, not change it.)*
- *How it is set:* the device publishes it beside its `DeviceKeyRecord` when
  it is linked, carrying the default. It is changed in Settings → Devices.
  *(Superseded: the master signs it in the link dialog, and changes it per
  slave in Settings → Devices.)*
- *Where it is stored:* in `device_keys`, replicated to every home hub like
  the record, with the highest `sequence` winning. Because it sits on the
  hubs, it survives the device being off.

**Default and "never".** The default is **90 days**, so a long holiday does
not unlink anyone, while a lost or abandoned laptop stops receiving within a
season. The choices are 7, 30, 90, 180 and 365 days, or **Never**
(`max_idle_days = 0`), which no hub ever acts on.

**Who measures "not used".** The home hubs, from authenticated activity:

- On connect, and every 24 hours while running, a device calls
  `POST /identity/{master}/device-keys/{device_id}/seen` with a session whose
  key is that record's signer. The hub stores `last_seen_at`. A `device_id` is
  needed because installs restored from the same phrase share subkey 0.
- Home hubs exchange `last_seen_at` during replication and keep the maximum,
  so a device that talks to only one home hub is not unlinked by another.
- `last_seen_at` is served only to the owner's own sessions, not to peers.

**What "detached" does.** A daily worker on each home hub compares the time
since the latest `last_seen_at` against the policy. When it is over:

- The hub marks the record `detached_at` and stops listing it as live.
- It lists it under `detached`, with the policy, so the owner sees why.
- It emits `dm_devices_changed`, and senders stop wrapping for it.
- It refuses that device's DM and voice keys on itself, and for a paired
  subkey it also refuses that subkey's sessions.

No signature is needed for this step. On the user's own signed instruction,
the hub is hiding a device, which a hub can always do; it is not adding one.
A hub that detaches too early is hiding a device. A hub that never detaches is
hiding a retirement, the residual risk named in
[multi-device-dms.md](multi-device-dms.md) §3: clients take the union of what
the reachable home hubs report.

**Made final by the user's keys, never the hub's:**

- *The detached device*, when it next connects, sees its record detached and
  signs a `DeviceKeyRetirement` for itself. It then deletes its DM keys and
  shows "This device was unlinked after N days without use. Link it again."
  A paired device then removes its account. A device that holds the phrase
  instead registers a fresh `device_id`: it needs no re-link, but messages
  sent while it was detached carry no slot for it.
- *The device holding the phrase* (now: *the master device*), when it next
  runs, signs a `RevocationEntry` for a detached paired subkey, so that every
  other hub refuses it too. This is automatic and comes with a notice.

A detached device never comes back as itself. Linking it again creates a new
`device_id`.

**How the person's other devices learn.**

- The device list and `dm_devices_changed` carry the detachment, and the
  conversation shows a notice ("Laptop was unlinked after 90 days without
  use").
- Settings → Devices shows each device's setting and "last used N days ago",
  from `last_seen_at`.
- Seven days before a device would be detached, the other devices show "Laptop
  will be unlinked in 7 days unless it is used."

**What the hub holds** is a signed setting and a last-seen timestamp. That is
metadata it already sees as session activity, and nothing that can
reconstitute anyone.

## 3. Voice on device keys (same release)

Today a voice sender key is wrapped to the recipient's **canonical** DH key
(`voice_key_wrap`, wire-format.md), which is why every paired device is handed
the canonical scalar. With this change, voice uses the same device DM key that
DMs use:

- **Joining.** `voice_join` carries the joining device's `DeviceKeyRecord`
  together with its cert. The hub checks the chain, checks that its master is
  the session's master, and checks that the record is not retired or detached
  as far as the hub knows. It then hands the record to the room's peers with
  the roster.
- **No cross-hub lookups.** Because the record travels inline, a peer verifies
  it against the master it pinned and needs no device list. Alliance visitors
  included: today a visitor has to publish a DH key on the host hub
  (Wavvon-clients `CLAUDE.md`, "a lookup pointed at the wrong hub"), and that
  step disappears.
- **Wrapping.** Peers wrap to that device:
  `X25519(own device scalar, recipient device DH pub)`, with HKDF info
  `wavvon/voice-key/v2` and the salt still `channel_id`. `voice_key_request` and
  `voice_key_received` gain `sender_device_id` and `recipient_device_id`. A
  changed key for a known `device_id` still skips that peer, as a changed key
  does today.
- **Revocation now reaches voice.** A revoked, retired or detached device
  cannot join, because the hub refuses its record. No key is ever wrapped to
  it, because wraps go only to the record of the device that joined. So a
  revoked device can no longer unwrap voice keys.

**What is deleted, in the same release:**

- `PairingComplete.wrapped_dh_seed_hex` (a wire-format change).
- `DhKeyRecord` and the `dh_keys` table.
- `GET/PUT /identity/{pubkey}/dh-key`.
- The vectors `master_dh_pubkey`, `dh_key_record` and `voice_key_wrap` v1,
  which a v2 vector replaces.
- The desktop's zero-signature `PublishedDhRecord`.
- `dh_keys` in the member cleanup in `routes/moderation/exit.rs`, replaced by
  `device_keys`.

**Programs.** An SDK program gets a device record the same way a client does:
it derives a master from its seed, self-certifies, names the hub it reached as
its home hub, and publishes. *(Superseded: a program holds a controller key and
a subkey ([identity-control.md](identity-control.md)), and names its home hub
by an explicit call with the hub its operator configured; nothing designates a
home hub automatically.)* The SDK does this before the program's first DM
or voice join, so "publish the DH key" (sdk-voice.md §2) becomes "publish the
device record". The program decides nothing about it.

The upgrade path, the work in execution order and the comparison with other
messengers are in [multi-device-dms-rollout.md](multi-device-dms-rollout.md).
