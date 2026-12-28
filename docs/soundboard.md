# Soundboard & Bot Audio Injection

Two features, one theme: **non-microphone audio entering a voice
channel**. Designed together because each constrains the other; they
deliberately use *different* injection points, and this doc records
why.

**Status: built, hub and clients.** Hub: Wavvon-server
`crates/hub/src/routes/soundboard.rs`. Clients (web + desktop, shared UI
in Wavvon-clients `packages/ui`): `SoundboardPopover.tsx`,
`SoundboardAdminSection.tsx`, `useSoundboardChips.ts`; the mix is in
`crates/voice/src/soundboard.rs` (desktop) and
`apps/web/src/platform/soundboardMix.ts` (web).

---

## 1. Soundboard

Per-hub library of short clips members trigger in voice.

### Injection point: client-side mix, sender's own stream

The clip is decoded on the triggering user's client and **mixed into
their outgoing stream after RNNoise, before Opus encode** (the
`crates/voice` chain; web mixes PCM before its encoder the same way).

- **Zero relay changes** — the hub keeps relaying opaque frames (now
  E2E-sealed WebTransport datagrams, voice transport v2).
- Mixing after denoise means the clip isn't mangled by RNNoise; the
  user's mic stays live under it.
- Tradeoff accepted: the clip arrives as the *user's* audio — listeners'
  per-user volume for that user applies to the clip too. Attribution is
  handled out-of-band (below), not by a separate audio stream. A
  separate synthetic sender per clip would give per-clip volume control
  at the cost of relay/roster/UI changes everywhere; not worth it for
  ≤10-second effects.

### Clip library (hub-side)

```sql
CREATE TABLE IF NOT EXISTS soundboard_clips (
    id          TEXT   PRIMARY KEY,
    name        TEXT   NOT NULL,
    emoji       TEXT,              -- button face, optional
    uploader    TEXT   NOT NULL REFERENCES users(public_key),
    size_bytes  BIGINT NOT NULL,
    duration_ms BIGINT NOT NULL,
    created_at  BIGINT NOT NULL
);
```

Audio bytes go through the existing upload storage (`uploads.rs`
patterns). Format: **Opus-in-Ogg only**, validated server-side; caps:
**10s and 512KB per clip by default**, and no cap on how many clips a hub holds:
that is its operator's call (the 50-clip cap went in Wavvon-server#448).
How long a clip may be is the operator's call too: the hub setting
`soundboard_max_clip_secs` (1 to 60, default 10), with the byte cap following
it at the default's ratio (512KB per 10s), so there is one knob. Whoever holds
`voice.soundboard.manage` sets it with `PATCH /soundboard/settings`; any member
reads `GET /soundboard/settings` (`{max_clip_secs, max_clip_bytes}`), which is
what the client's trimmer shows as "of N s maximum". Lowering it leaves clips
already uploaded alone. Capability: `soundboard.cliplimit`
(Wavvon-server#510).
`GET /soundboard` pages in the hub's list dialect, by name.
A new hub starts with six clips of its own (Wavvon-server#447: airhorn,
applause, ding, drum roll, sad trombone, ta-da), synthesised for the
project and bundled under `crates/hub/assets/soundboard/`. They are installed
once, only into an empty library; a `soundboard_defaults_seeded` setting keeps
a deleted one from coming back. A shipped clip has no uploader, reported as
`""`. Both
clients already ship Opus decoders (audiopus native, opusscript web).

### Permissions

Two permissions in `crates/hub/src/permissions.rs`:

- `voice.soundboard.use` — play clips; hub and channel scope, so a
  serious-meeting channel can deny it on everyone.
- `voice.soundboard.manage` — upload/delete clips; hub scope only.

### Routes and events

- `GET /soundboard` (list), `POST /soundboard` (multipart upload,
  `voice.soundboard.manage`), `DELETE /soundboard/{id}`
  (`voice.soundboard.manage`), `GET /soundboard/{id}/audio` (bytes,
  cacheable). No rename route.
- In a voice room an allied hub owns, the clip comes from the member's own
  hub's library and the same request goes to that hub, which passes it to the
  owner over the hub link; the owner checks `voice.soundboard.use` for the
  alliance's roles and announces it on every hub.
- Playing: client mixes locally and POSTs `/soundboard/{id}/played`
  `{channel_id}` (`voice.soundboard.use` resolved channel-scoped), which
  broadcasts WS `soundboard_played { channel_id, clip_id, clip_name,
  emoji, public_key }` — the **attribution path**: clients show a transient
  "🔊 X played *airhorn*" chip in the voice roster, and a short burst of the
  clip's emoji (🔊 when it has none) rising from the player's avatar and video
  tile. The burst is skipped under reduced motion and can be turned off in
  Settings. The server cannot
  verify the mix actually happened (it's opaque audio); the event is
  UX, and the permission check is the enforcement that matters —
  a client that mixes without POSTing gains nothing a talking user
  couldn't already do with a virtual audio cable.

### Client UI (web first)

Soundboard popover on the voice bar (grid of emoji+name buttons),
visible only when in voice and `voice.soundboard.use` is effective in the
current channel. Manage view in hub admin. Rate-limit client-side (one clip
at a time; no overlap with your own previous clip).

A new clip is cut in the client (Wavvon-clients#579, the settings page
"Soundboard › Nuovo suono"): any file the platform can decode, a waveform with
a start and an end handle, "of N s maximum" from `GET /soundboard/settings`
(10 s on a hub without `soundboard.cliplimit`). The client decodes at 48 kHz,
keeps only the piece (at most two channels), encodes it with WebCodecs
`AudioEncoder` (`opus`) and muxes the packets into Ogg itself, so the hub
still only ever sees Opus-in-Ogg. WebCodecs is the one encoder every target
has: Chromium and WebView2 since 94, Firefox since 130, Safari (and so
WKWebView) since 26; where it is missing the page says so and adds nothing.
The hub counts a clip's length from the last granule position, pre-skip
included, so the client cuts the audio that much shorter than the limit; a
piece over the byte cap is encoded again at half the bitrate.

## 2. Audio injection by a program

**Status: nothing special to implement.** A program joins voice the way a
person does, under the same channel-scoped voice permissions. The capability
gate that once stood beside them was deleted with the bot subsystem
([decisions.md](decisions.md), "A bot is a client like any other"), and the
`/voice/ws` relay this section described is gone too — the transport is voice
v2 (`voice-transport-v2.md`).

The SDK helper (`join_voice`/`send_opus`) is designed in
[sdk-voice.md](sdk-voice.md), not built yet; until it is, a program that
wants to speak opens the transport and frames Opus packets itself, matching
what `voice.md` documents for the browser client.

**Injection point: the ordinary voice relay.** A program does what a
client does: authenticate, `voice_join` over the WS, open the
WebTransport session from `voice_joined`, exchange sender keys, and send
sealed `[key_id][ctr][ts][ciphertext]` datagrams
([voice-transport-v2.md](voice-transport-v2.md)). (This section first
described the deleted `/voice/ws` binary-frame relay.) A program is just
another such session:

- Gate: the channel-scoped voice permissions every joiner passes. There is
  no second gate — the capability that used to sit beside them went with
  the bot subsystem ([apps.md](apps.md)).
- It appears in the voice roster as a normal participant, gets its own
  `sender_id`, and listeners control its volume per-participant like
  anyone else — exactly why it gets a *stream* while soundboard clips do
  not: this audio is long-form (music, TTS, recordings) where per-source
  volume and mute matter.
- SDK addition: `join_voice` / `send_opus`, specified in
  [sdk-voice.md](sdk-voice.md) (20 ms Opus packets, the shape both clients
  produce and the only one the desktop decodes).
- No new relay machinery: fan-out, session binding, self-mute
  semantics all apply as-is. A program *receiving* voice is a participant
  like any other, holding the room's keys because the others wrapped them
  for it; [sdk-voice.md](sdk-voice.md) covers it. The hub still records
  nothing.

## 3. Deferred

- **Per-clip synthetic streams** — revisit only if long soundboard
  clips (music stingers) become a real ask.
- **Bot voice receive** — consent design needed first (see above).
- **Hub-configurable clip caps** and per-channel soundboard sets.

---

## Decisions

- **Soundboard mixes client-side into the sender's stream; bots get a
  real relay session.** One rule decides: is the audio short-form
  decoration (rides the user's stream, zero infra) or long-form
  content (needs its own roster presence, volume, mute)? Clips are
  decoration; bots are content.
- **Opus-in-Ogg only, hard caps.** Both platforms already decode Opus;
  accepting arbitrary formats means a transcoding pipeline and a
  moderation surface. 10s/512KB per clip keeps each clip a soundboard
  clip, not a file. The count cap (50) was dropped on 2026-11-22: how
  much a hub stores is its operator's decision, not ours.
- **`soundboard_played` is attribution UX, not enforcement.** The relay
  is audio-opaque by design; enforcement is the channel-scoped
  `voice.soundboard.use` check on the played-event POST plus the fact that
  mixing audio into one's own stream is already possible with a
  virtual cable — the feature adds convenience and *visibility*, not a
  new capability to abuse.
- **Bot injection reuses the voice relay wholesale.** A program is a
  first-class voice participant on the same transport as every client
  (originally the `/voice/ws` relay, WebTransport since voice v2). No
  parallel "bot audio API" to keep in sync with the relay.
