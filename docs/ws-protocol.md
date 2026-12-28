# WebSocket Protocol Reference

This is the complete wire contract for the hub's WebSocket endpoint. Together
with [`openapi.yaml`](../openapi.yaml) (REST) it is sufficient to implement a
client in any language without reading the hub's Rust source.

Source of truth: Wavvon-server `crates/hub/src/routes/chat_models.rs`
(`WsClientMessage`, `WsServerMessage`) and `crates/hub/src/routes/ws/`
(dispatch loop in `connection.rs`, handlers in `handlers/`). Every field
listed here matches the serde wire output exactly.

---

## Connecting and authenticating

```
GET /ws?token=<token>
Upgrade: websocket
```

- The endpoint is `GET /ws` on the same host/port as the REST API.
- Authentication is a **`token` query parameter** (not a header): a session
  token from `POST /auth/verify`. A program uses the same session token;
  there is no separate token kind.
- The token is checked with the same rules as HTTP requests: session expiry,
  revocation, approval status, and bans all apply. Failure rejects the upgrade
  with an HTTP error status before the WebSocket is established.

On successful connect the hub immediately:

1. Sends a [`hello`](#hello) message containing the current hub-event sequence
   number.
2. Auto-subscribes the connection to **every non-category channel the user is
   not banned from**. You do not need to send `subscribe` for existing
   channels; `subscribe` is needed for channels created after connect.
3. Replays a [`screen_share_started`](#screen_share_started) message for
   every screen share already in progress in a subscribed channel.

DM conversation membership is loaded at connect time and then kept live: a
`dm_member_changed` that adds the connection's identity (which creating a
conversation sends too) puts the conversation in the connection's set, so no
reconnect is needed (`routes/ws/connection.rs`, the DM branch; the Rust SDK's
DM smoke relies on it).

The same goes for being an **app socket**. At upgrade the hub checks whether
the socket's identity has an app profile (`PUT /me/app/profile`), and that
answer holds for the life of the connection. Only an app socket may send
`resume`, `app_announce` and `app_dismiss`, receives `hub_event` pushes, and
receives players' `mini_app_message`s; from any other socket the first three
are silently ignored. A program registers its profile first, then connects —
or reconnects after registering.

## Message framing

All protocol messages are JSON text frames. Both directions use an
**internally tagged** envelope: a `type` field selects the message, and the
payload fields sit at the same level as `type` (serde `#[serde(tag = "type")]`):

```json
{ "type": "voice_join", "channel_id": "abc" }
```

Conventions:

- Field names are `snake_case` exactly as listed below.
- "nullable" means the field is always present but may be `null`.
- "omitted when absent" means the field is left out of the JSON entirely when
  it has no value (serde `skip_serializing_if`).
- Unknown or malformed client messages are **silently ignored** — the hub
  sends no error for an unparseable frame.
- Timestamps are Unix seconds (integer) unless stated otherwise.

**No binary frames.** Every frame is JSON text. Screen-share media travels
over WebRTC through the hub ([screen-share-sfu.md](screen-share-sfu.md)); the
binary chunk frames of the earlier relay are gone.

---

## Client → server messages

### Channel subscription

#### `subscribe`
Subscribe to a channel's events (needed only for channels created after
connect, or to re-subscribe). On a new subscription the hub replays
`screen_share_started` for every active share in that channel.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |

#### `unsubscribe`
Stop receiving events for a channel.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |

### Chat

#### `typing`
Broadcasts a typing indicator to other subscribers of the channel (never
echoed back to the sender).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `typing` | boolean | `true` = started typing, `false` = stopped |

#### `dm_typing`
Typing indicator in a DM conversation (delivered to other members only).

| field | type | notes |
|---|---|---|
| `conversation_id` | string | |
| `typing` | boolean | |

#### `component_interaction`
User clicked a component (button, select) on an app-authored message. Rate limited to one
interaction per `(user, custom_id)` per 3 seconds; exceeding it returns an
[`error`](#error) with context `component_interaction`. The interaction is
forwarded to the authoring app's HTTP webhook (not over WS).

| field | type | notes |
|---|---|---|
| `message_id` | string | id of the message containing the component |
| `custom_id` | string | component identifier set by the app |
| `values` | array of string | optional, defaults to `[]`; selected values for selects |

### Voice

> Transport note: the events below are the channel-WS control plane and
> apply to all clients. **Audio packets** travel out of band over a
> WebRTC data channel bound with [`voice_rtc_offer`](#voice_rtc_offer)
> and the `voice_token` from [`voice_joined`](#voice_joined) (voice
> transport v3, [voice-transport-v3.md](voice-transport-v3.md); the
> hub advertises `voice.webrtc`). Packets are E2E
> AEAD-sealed; keys travel over THIS control plane via
> [`voice_key_offer`](#voice_key_offer) /
> [`voice_key_received`](#voice_key_received) /
> [`voice_key_request`](#voice_key_request). See [voice.md](voice.md).

#### `voice_join`
Join a voice channel. Only `voice` channels carry voice (and a `spawner`,
which is swapped for a fresh temp voice room — see
[temp-voice-channels.md](temp-voice-channels.md)); any other channel type is
rejected. Requires `voice.join` on the channel, unless a voice-move grant or
an alliance-voice visit covers it. Also rejected with an [`error`](#error)
(context `voice_join`) when the user is voice-muted hub-wide or in the
channel, or for a mini-app session. A `min_talk_power` the member does not meet is **not** a rejection:
they join and listen, and the relay drops what they send until a moderator
grants them the floor ([permissions.md](permissions.md), "Talk power is not
this").
On success the hub sends [`voice_joined`](#voice_joined), broadcasts
[`voice_participant_joined`](#voice_participant_joined) and
[`voice_roster_update`](#voice_roster_update) to the channel, and sends the
joiner a [`voice_zone_state`](#voice_zone_state) snapshot (if any zones exist)
and a [`video_participants`](#video_participants) snapshot (if anyone has
video enabled).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `device_record` | [DeviceKeyRecord](wire-format.md), optional | The joining device's DM and voice key (multi-device-dms-plan.md §3), behind `voice.devicekeys`. The hub checks its signatures, that the session is the record's master or its signer, and that the device is not revoked, retired or detached as far as it knows; otherwise it answers `error` (context `voice_join`) before anything is registered. It hands the record to the room's peers with the roster. Without one the join is keyless: peers wrap nothing for it. |

(An extra `udp_port` field from pre-v2 clients is ignored harmlessly.)

#### `voice_key_offer`
Distribute your wrapped voice sender key to other participants
(voice transport v2 — [voice-transport-v2.md](voice-transport-v2.md)).
The hub relays each bundle to its recipient as
[`voice_key_received`](#voice_key_received) without reading it.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `bundles` | array | `{recipient_pubkey, recipient_device_id, ciphertext_hex, nonce_hex}` — wrapped between the two **device** DM keys, see [wire-format.md](wire-format.md). A bundle whose `recipient_device_id` is not the device the recipient joined with is dropped, as is any offer from a keyless join |

#### `voice_rtc_offer`
Bind a WebRTC transport to your voice session (voice transport v3 —
[voice-transport-v3.md](voice-transport-v3.md)), the alternative to the
WebTransport session. Behind the `voice.webrtc` capability. The offer must
include one data channel negotiated out of band on stream id `0`, label
`voice`, unordered, `maxRetransmits: 0`; sealed voice packets travel on it
exactly as they do over WebTransport datagrams. Consumes the single-use
token. Answered with [`voice_rtc_answer`](#voice_rtc_answer), or an
[`error`](#error) with context `voice_rtc_offer` (unknown, used or expired
token; a token minted for another identity; no WebRTC relay on this hub).

| field | type | notes |
|---|---|---|
| `token` | string | the `voice_token` from [`voice_joined`](#voice_joined) |
| `sdp` | string | the client's SDP offer |

#### `voice_leave`

| field | type | notes |
|---|---|---|
| `channel_id` | string | |

#### `voice_speaking`
Broadcast a speaking indicator to the voice channel.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `speaking` | boolean | |

#### `voice_self_state`
Report your own mute and deafen state to the room (hubs with
`voice.mute.state`, Wavvon-server#452). Informational: a muted client sends
no audio anyway. Kept while you are in voice and relayed as
[`voice_participant_self_state`](#voice_participant_self_state).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `muted` | boolean | |
| `deafened` | boolean | |

#### `voice_whisper_start`
Open a whisper session to a set of targets. The hub resolves the targets to
currently-connected voice participants and notifies them with
[`voice_whisper_started`](#voice_whisper_started). The resolved set is
re-computed automatically when participants join or leave voice.

| field | type | notes |
|---|---|---|
| `targets` | array of [WhisperTarget](#whispertarget) | |

#### `voice_whisper_stop`
Close the active whisper session. No payload fields:
`{"type":"voice_whisper_stop"}`. Previously-resolved recipients receive
[`voice_whisper_stopped`](#voice_whisper_stopped).

#### `voice_whisper_optout`
Opt out of (or back into) **receiving** whispers. While opted out, the
sender's pubkey is excluded from every whisper target resolution (user,
channel, and role targets alike), including live re-resolution of whisper
sessions already in progress. Sending whispers is unaffected. The flag is
ephemeral hub state keyed by pubkey — clients persist the preference
locally and re-send it on every (re)connect. No reply message.

| field | type | notes |
|---|---|---|
| `enabled` | boolean | `true` = stop receiving whispers |

#### `voice_watch`
Watch a voice room without joining it: who is talking, muted or has a camera on. Requires `voice.join` or `messages.read` on the
channel; silently ignored otherwise. No reply message.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |

#### `voice_unwatch`
Stop watching. No payload fields: `{"type":"voice_unwatch"}`.

#### `voice_move`
Ask the hub to move `target_pubkey` into the voice channel
`target_channel_id` ([events.md](events.md) §7.1). Requires
`voice.move_members` on the destination, which must be a `voice` channel. The
hub never forces the move: it pushes [`voice_move`](#voice_move-1) to the
target, whose own client runs its normal join. If the target lacks
`voice.join` there, the hub mints a one-off voice-only grant so the join
passes. With `event_id` and the target not in voice, the move is queued for
their next join. Failures produce an [`error`](#error); success sends nothing
to the mover.

| field | type | notes |
|---|---|---|
| `target_pubkey` | string | |
| `target_channel_id` | string | |
| `event_id` | string | optional; set by an event staging panel |

### Connection probe

#### `ping`
Round-trip probe. The hub echoes `nonce` in a [`pong`](#pong) and keeps no
state; clients use their send timestamp as the nonce.

| field | type | notes |
|---|---|---|
| `nonce` | integer (i64) | opaque, echoed verbatim |

### Proximity voice (zones)

#### `voice_zone_create`
Create a proximity-voice zone in the sender's current voice channel. Requires
hub-level `channels.manage` (the error text still says "manage_voice", the
pre-dotted name it absorbed). Must be in voice. Failures produce an
[`error`](#error) with context `voice_zone_create`. Success broadcasts
[`voice_zone_created`](#voice_zone_created) to the channel.

| field | type | notes |
|---|---|---|
| `zone_id` | string | client-chosen id |
| `name` | string | |
| `coordinate_system` | string | optional, default `"2d"` |
| `attenuation` | [Attenuation](#attenuation) | required object; its fields each have defaults |
| `auth_mode` | string | optional, default `"any_channel_member"`; also `"creator_only"`; `"session_roster"` (game sessions are gone) now refuses every position update |
| `session_id` | string | optional; stored opaquely, nothing checks it |

#### `voice_zone_destroy`
Destroy a zone in the sender's current voice channel. Allowed for the zone
creator or anyone with hub-level `channels.manage`. Silently ignored otherwise.
Success broadcasts [`voice_zone_destroyed`](#voice_zone_destroyed).

| field | type | notes |
|---|---|---|
| `zone_id` | string | |

#### `voice_position_update`
Update the sender's position in a zone. Ignored unless the sender is in voice,
the zone exists, the zone's `auth_mode` admits the sender, and `position` has
1–3 elements. Accepted updates broadcast
[`voice_position_updated`](#voice_position_updated) to the channel.

| field | type | notes |
|---|---|---|
| `zone_id` | string | |
| `position` | array of number | 1–3 coordinates; empty or >3 is dropped |

### Video (webcam signaling)

#### `video_enable`
Announce webcam availability in a voice channel. Requires being in voice on
that channel (else [`error`](#error) with context `video_enable`). Broadcasts
[`video_participant_enabled`](#video_participant_enabled).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |

#### `video_disable`
Broadcasts [`video_participant_disabled`](#video_participant_disabled).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |

#### `video_offer` / `video_answer`
WebRTC SDP relay to one peer; delivered as
[`video_offer_in`](#video_offer_in) / [`video_answer_in`](#video_answer_in)
to `to_pubkey` only.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `to_pubkey` | string | target peer |
| `sdp` | string | opaque SDP text — the hub does not parse it |

#### `video_ice`
ICE candidate relay; delivered as [`video_ice_in`](#video_ice_in) to
`to_pubkey` only.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `to_pubkey` | string | |
| `candidate` | string | opaque candidate JSON string |

#### `video_request`
Ask someone with the camera on for their video, or say it is no longer watched.
Delivered as [`video_request_in`](#video_request_in); they answer with a
`video_offer`. Behind `voice.camera.request`.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `to_pubkey` | string | whose camera |
| `watch` | boolean | `false` = closed |

### Screen share

#### `screen_share_start`
Register a stream and broadcast [`screen_share_started`](#screen_share_started)
to the channel. Multiple concurrent sharers per channel are allowed; each
(channel, sharer) pair has its own slot and may carry multiple streams.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `stream_id` | string | client-chosen id, unique per sharer |
| `kind` | string | e.g. `"screen"` or `"webcam"` |
| `mime` | string | what the stream carries, e.g. `"video/vp8"`; informational |
| `has_audio` | boolean | |
| `width`, `height`, `fps`, `kbps` | integer, optional | what the sharer intends to send. On hubs advertising `screenshare.limits` a value above the hub's `stream_limits` (see `/info`) is refused with [`error`](#error) context `screen_share_start`; an undeclared value is not checked. |
| `audience` | string, optional | `"room"` on hubs advertising `screenshare.audience`: the stream is announced, listed in [`hub_streams`](#hub_streams) and viewable only by the sharer and the members of that voice room; a member who joins the room later is sent its `screen_share_started`. Absent or any other value: the whole hub, as before. |

#### `screen_share_stop`
Remove the stream and broadcast
[`screen_share_stopped`](#screen_share_stopped); its WebRTC connections close.
A sharer whose socket closes ends its streams the same way.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `stream_id` | string | |

#### `stream_list`
Request a snapshot of all active streams in channels visible to this
connection. No payload fields: `{"type":"stream_list"}`. The hub replies with
[`hub_streams`](#hub_streams).

#### `stream_publish_offer`
Carries one of the sender's streams to the hub over WebRTC
([screen-share-sfu.md](screen-share-sfu.md)); hubs with `streams.webrtc`.
Only the session that sent the stream's `screen_share_start` may send it.
Send-only: one VP8 video line and, on a stream with `has_audio`, one Opus
audio line. A second offer for the same stream replaces the first
connection. Answered with [`stream_publish_answer`](#stream_publish_answer)
or [`stream_rtc_error`](#stream_rtc_error).

| field | type | notes |
|---|---|---|
| `stream_id` | string | the stream from `screen_share_start` |
| `sdp` | string | the SDP offer |

#### `stream_view_offer`
Opens a stream for this session, receive-only (`streams.webrtc`). Allowed
to whoever may read the stream's channel or join its voice, and for a
room-only stream to the room. The hub asks the publisher for a keyframe when
the connection comes up and whenever the viewer asks. A second offer from the
same session for the same stream replaces the first connection. Answered with
[`stream_view_answer`](#stream_view_answer) or
[`stream_rtc_error`](#stream_rtc_error).

| field | type | notes |
|---|---|---|
| `stream_id` | string | |
| `sdp` | string | the SDP offer |

#### `stream_view_close`
Closes this session's viewer connection for a stream. Closing the WebSocket
closes all of them; a stream that ends closes its connections on its own.

| field | type | notes |
|---|---|---|
| `stream_id` | string | |

### Apps

#### `resume`
App sockets only (see [Connecting](#connecting-and-authenticating);
silently ignored otherwise). Requests replay of
`hub_event` envelopes after `since_seq`. The hub replays matching events, then
sends [`replay_complete`](#replay_complete) — or
[`replay_unavailable`](#replay_unavailable) if `since_seq` has aged out of the
72-hour retention window. Live events arriving during replay are buffered and
flushed afterwards in order.

| field | type | notes |
|---|---|---|
| `since_seq` | integer (i64) | last sequence number the app has processed |

### Mini-apps

#### `app_announce`
*App sockets only.* The app announces a mini-app session in a channel. The
hub fans this to all channel subscribers as [`app_launch`](#app_launch), with
the sender's identity as `app_id`.

| field | type | notes |
|---|---|---|
| `title` | string | display name for the launch card |
| `description` | string | one-line description shown below the title |
| `channel_id` | string | channel to announce in |

#### `app_join`
Any connection. Sent when a user clicks "Join" on a launch card. The hub
answers it itself — nothing reaches the app. If `app_id` has a profile with a
`mini_app_url` and still holds `apps.register`, the hub mints a 4-hour scoped
session token bound to this user, channel and app, then replies with
[`app_open`](#app_open) targeted only at this connection; otherwise nothing
is sent.

| field | type | notes |
|---|---|---|
| `app_id` | string | public key of the app that announced the session |
| `channel_id` | string | channel the session was announced in |

#### `app_dismiss`
*App sockets only.* The app closes the mini-app session. The hub fans
[`app_close`](#app_close) to all channel subscribers.

| field | type | notes |
|---|---|---|
| `channel_id` | string | channel the session is running in |

#### `mini_app_message`
Opaque relay between an app and the players' mini-app webviews
([mini-apps.md](mini-apps.md)). The hub never inspects `payload`. From an
app socket, it goes to every session `to_pubkey` has open, and is dropped
when `to_pubkey` is absent (there is no channel-wide broadcast). From any
other socket, it goes to every app socket of `app_id`, tagged with the
sender. Received as [`mini_app_message`](#mini_app_message-1).

| field | type | notes |
|---|---|---|
| `app_id` | string | the app's public key (ignored from an app socket, which is always the sender) |
| `channel_id` | string | |
| `payload` | string | opaque, conventionally JSON-encoded |
| `to_pubkey` | string | optional; **app → player only**, the recipient |

### Presence

#### `set_status`
Sets the sender's presence. Broadcast to everyone as
[`member_status`](#member_status); `invisible` is broadcast as
[`member_offline`](#member_offline) instead, and leaving it re-announces
[`member_online`](#member_online) first.

| field | type | notes |
|---|---|---|
| `status` | string | `online` (clears), `away`, `dnd` or `invisible` |
| `custom` | string | optional short status text |

---

## Server → client messages

Delivery rules worth knowing:

- Channel-scoped events go to all connections subscribed to that channel.
- Voice events (`voice_participant_speaking`, `voice_roster_update`) go only to
  connections currently **in that voice channel** (or watching it with
  [`voice_watch`](#voice_watch)), and a participant's own speaking events are
  not echoed back to them. `voice_participant_joined` and
  `voice_participant_left` go to every connected client, the actor included.
- Messages described as *targeted* are delivered only to the named recipient
  even though they carry a channel id.

### Connection lifecycle

#### `hello`
First message after connect.

| field | type | notes |
|---|---|---|
| `live_seq` | integer (i64) | current hub-event sequence number (an app uses this with `resume`) |

#### `error`
Generic error for a failed client message. `context` is a machine-readable
hint matching the originating message type (e.g. `voice_join`,
`screen_share_start`).

| field | type | notes |
|---|---|---|
| `context` | string | |
| `message` | string | human-readable description |

#### `pong`
Reply to [`ping`](#ping), to the sending connection only.

| field | type | notes |
|---|---|---|
| `nonce` | integer (i64) | echoed from the `ping` |
| `outbound_loss_pct` | number (f32) | omitted when absent; your outbound voice packet loss, present only once you are in voice and have sent enough packets to measure |

#### `lagged`
The hub dropped events for this connection because it read the broadcast
channel too slowly. Re-fetch recent state for whatever you care about.

| field | type | notes |
|---|---|---|
| `count` | integer (u64) | events dropped since the last delivery |

### Hub-wide signals

Delivered to every connection regardless of channel subscription. No payload
fields; refetch over REST.

#### `channels_updated`
The channel list changed (created, updated, deleted, reordered, or a temp
room spawned). Refetch `GET /channels`.

#### `hub_updated`
Hub branding or settings changed. Refetch `GET /info`.

#### `roles_updated`
Roles changed: one was created, edited, deleted or reordered, or someone was
given or lost one (by an admin, the onboarding survey, a program's role, or an
approved identity recovery). Refetch `GET /me` for your own roles and
`GET /roles` for the list the composer offers.

#### `identity_control_changed`
The identity's control chain moved: a transfer, a recovery or a new controller.
Sent to every open session of the identity. Fields: `identity_id`,
`sequence`. Refetch `GET /identity/{id}/control`.

#### `identity_recovery_requested`
A recovery request exists for this identity
([identity-recovery-flow.md](identity-recovery-flow.md) §1). Sent to every open
session of the identity at every home hub that holds the request, and as a push
to every subscribed device. Fields: `identity_id`, `request_id`,
`request_hash`, `running_hub`, `device_label`, `opened_at`,
`wait_ends_at` (null until the running hub has announced it). The master
shows Cancel (`POST /identity/{id}/recovery/cancel`); a slave shows the request
and who can cancel it.

#### `recovery_approval_requested`
A member was named as a recovery guardian and a request needs their approval
([identity-recovery-flow.md](identity-recovery-flow.md) §3). Sent to every open
session of the friend, and as a push. Fields: `friend_id`, `identity_id`,
`request_id`, `request_hash`, `factor_id`, `salt`, `running_hub_url`,
`device_label`, `opened_at`. A hint only: the app fetches the request from
the running hub before it shows anything, then posts its approval to the
proofs route there.

#### `recovery_admin_decision_needed`
A recovery request names this hub's admin as a guardian
([identity-recovery-guardians.md](identity-recovery-guardians.md), "Admin") and
waits for a decision. Sent, once per admin factor, to every open session of
each member who holds `identity.recovery.approve` (the owner included), and as
a push of kind `identity_recovery_admin`. Fields: `identity_id`, `request_id`,
`request_hash`, `factor_id`, `device_label`, `opened_at`. A hint only: the
decision is made at `GET /admin/identity-recovery` and
`POST /admin/identity-recovery/{request_hash}/decision`.

#### `webhook_disabled`
An outgoing webhook was auto-disabled after too many consecutive delivery
failures ([outgoing-webhooks.md](outgoing-webhooks.md)). Hub-wide; the admin
settings UI is the consumer.

| field | type | notes |
|---|---|---|
| `webhook_id` | string | |
| `reason` | string | |
| `last_error` | string | omitted when absent |

#### `recovery_attestation_requested`
*Targeted* to a recovery contact: a rotation request naming you just opened.
Refetch `GET /recovery/requests/to-attest`
([recovery-attestation.md](recovery-attestation.md)).

| field | type | notes |
|---|---|---|
| `request_id` | string | |

### Chat

#### `message`
New chat message in a subscribed channel. Also used for system messages such
as poll announcements. If the embedded message has `visible_to_pubkey` set,
it is delivered **only** to that user (ephemeral app replies).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `message` | [Message](#message-object) | |

#### `message_edited`

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `message` | [Message](#message-object) | full updated message |

#### `message_deleted`

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `message_id` | string | |

#### `reactions_updated`
Full replacement of a message's reaction summary (not a diff). The `me` flag
inside each entry is always `false` in this broadcast — it is per-viewer and
the client must recompute it locally.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `message_id` | string | |
| `reactions` | array of [ReactionSummary](#reactionsummary) | |

#### `typing`
Another user's typing indicator (never your own).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `public_key` | string | |
| `display_name` | string | nullable |
| `typing` | boolean | |

#### `message_pinned`

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `message_id` | string | |

#### `message_unpinned`

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `message_id` | string | |

#### `channel_members_changed`
`GET /channels/{id}/members` has a different answer now. Behind
`alliance.channels`.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |

#### `channel_resync`
Events of this allied channel were missed while the link between the two hubs
was down: read it again, edits and deletions included. Behind
`alliance.channels`.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |

#### `forum_event`
Forum post/reply lifecycle event. The `event` object carries:
`type` (one of `post_created`, `post_updated`, `post_deleted`,
`reply_created`, `reply_updated`, `reply_deleted`), `channel_id`, `post_id`,
`reply_id` (present only on `reply_*` events) and `author_pubkey` (on
`post_created` and `reply_created`). Note that pin/lock/tag
changes are broadcast as `post_updated`. Clients re-fetch the post over REST.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `event` | object | see above |

#### `poll_deleted`
A poll was deleted. The card message stays, with no poll to show.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `poll_id` | string | |

#### `poll_vote_updated`
Live vote tally, broadcast after every vote upsert.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `poll_id` | string | |
| `totals` | object | map of option id → vote count (integer) |

### Direct messages

#### `dm`
New direct message. It goes to every connection of both people except the one
that sent it; a hub before 0.13 sends it to none of the sender's.

| field | type | notes |
|---|---|---|
| `conversation_id` | string | |
| `message_id` | string | missing from a hub before 0.13; tells a late copy of a message already read from one never seen |
| `sender` | string | sender pubkey |
| `sender_name` | string | nullable |
| `content` | string | |
| `timestamp` | integer (i64) | when it was sent, as in the stored message, also for a copy that arrives late |

#### `dm_delivery_failed`
No home hub of the other person took a message of yours, after about 35 minutes
of tries ([home-hub.md](home-hub.md#dm-delivery--list-based-failover)). Sent
once, to every connection of the sender; the stored message has
`delivery_failed` from then on. From a hub since 0.13.

| field | type | notes |
|---|---|---|
| `conversation_id` | string | |
| `message_id` | string | |

#### `dm_typing`
Typing in a DM conversation (not echoed to the sender).

| field | type | notes |
|---|---|---|
| `conversation_id` | string | |
| `sender` | string | |
| `sender_name` | string | nullable |
| `typing` | boolean | |

#### `dm_member_changed`
A conversation was created; delivered to both members, the creator included.
Direct messages are 1:1 only, so `added` holds the two members and
`removed` is empty.

| field | type | notes |
|---|---|---|
| `conversation_id` | string | |
| `added` | array of string | pubkeys added |
| `removed` | array of string | pubkeys removed |

#### `dm_devices_changed`
A master's list of device DM keys changed here: a device was published, retired
or detached. Delivered to the master's own sessions and to sessions that share a
conversation with it. Refetch `GET /identity/{master}/device-keys` (with `?hub=`
for a master on another hub) and re-seal what you had pending; a send against a
stale list is answered `409 devices_changed` anyway. Behind `dms.devices`.

| field | type | notes |
|---|---|---|
| `master` | string | the master pubkey whose list changed |

### Voice

#### `voice_joined`
Direct reply to a successful `voice_join`.

| field | type | notes |
|---|---|---|
| `channel_id` | string | may differ from the requested id when you joined a spawner |
| `sender_id` | integer (u16) | your own relay id (also in your `participants` entry) |
| `participants` | array of [VoiceParticipant](#voiceparticipant) | current participants, including you |
| `voice_token` | string | 64 hex chars, single-use, 30 s TTL. Send it in [`voice_rtc_offer`](#voice_rtc_offer), which consumes it and binds your WebRTC session to (channel, you). **No audio is relayed to or from you until the session is bound.** |
| `may_speak` | boolean | `false` when the channel's `min_talk_power` is above what the joiner carries and nobody has granted them the floor: they are in the room and hearing it, and the relay drops what they send. Behind the `voice.talk` capability — an older hub omits the field, and a missing field must not be read as muted |

#### `voice_rtc_answer`
Direct reply to [`voice_rtc_offer`](#voice_rtc_offer). The hub is ICE-lite:
the answer carries its host candidates on its public address, so no STUN or
TURN server is involved. The session is bound as soon as this is sent;
packets sent before the data channel opens are dropped.

| field | type | notes |
|---|---|---|
| `sdp` | string | the hub's SDP answer |

#### `voice_key_received`
Relayed voice sender-key bundle (voice transport v2). Unwrap with your
device DM scalar and the sending device's key from the record that came with
the roster.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `from_sender_id` | integer (u16) | |
| `from_pubkey` | string | |
| `sender_device_id` | string | filled by the hub from the sender's joined record |
| `recipient_device_id` | string | the device the key was wrapped to |
| `ciphertext_hex` | string | |
| `nonce_hex` | string | |

#### `voice_key_request`
Sent to existing participants when someone joins voice: wrap your
current sender key for `new_pubkey` and reply with a one-bundle
[`voice_key_offer`](#voice_key_offer).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `new_sender_id` | integer (u16) | |
| `new_pubkey` | string | |
| `new_device_id` | string, optional | the joining device, whose record is in the roster entry; absent for a keyless join (wrap nothing) |

#### `voice_participant_joined`
Broadcast to every connected client, so sidebar rosters stay current for
clients that are not in the channel. The joiner receives it too (a client
that is already listed from `voice_joined` ignores the duplicate).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `participant` | [VoiceParticipant](#voiceparticipant) | |

#### `voice_participant_left`
Broadcast to every connected client. The leaver receives it too, which is what
clears their own sidebar entry for the channel they left.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `public_key` | string | |

#### `voice_participant_speaking`
Broadcast to the voice channel (not echoed to the speaker).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `public_key` | string | |
| `speaking` | boolean | |

#### `voice_participant_self_state`
A participant's mute, deafen and camera state, to the voice channel and to
whoever watches it ([`voice_watch`](#voice_watch)): someone outside sees that a
camera is on, and joins to open it. The same
fields ride on every voice roster entry (`voice_joined` participants,
`GET /voice/participants`) for whoever looks later. Only on hubs with
`voice.mute.state`; elsewhere their absence means unknown, not unmuted.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `public_key` | string | |
| `muted` | boolean | |
| `deafened` | boolean | |
| `camera` | boolean | their camera is on; absent from an older hub |

#### `voice_roster_update`
Full roster (with the relay `sender_id` mappings) broadcast after every voice join
and leave. Replace local state with this list.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `participants` | array of [VoiceRosterEntry](#voicerosterentry) | |

#### `voice_hands`
Who has a hand raised in this voice channel, oldest first. Sent to everyone
in the channel when a hand goes up (`POST /channels/{id}/raise-hand`), comes
down (`DELETE .../raise-hand/{pubkey}`) or is answered with a talk grant.
A snapshot: replace local state with it. Behind `voice.hands`.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `public_keys` | string[] | |

#### `voice_talk_granted`
A moderator gave `public_key` the floor (`POST /channels/{id}/talk-grants/{pubkey}`):
their `may_speak` is true until they leave. Sent to everyone in the channel,
the grantee included. Behind `voice.hands`.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `public_key` | string | |

#### `voice_pins`
Who is pinned to this voice room's stage, in pin order. Sent to everyone in
the channel when someone holding `voice.stage` pins a member (`POST /channels/{id}/voice-pins/{pubkey}`),
someone is unpinned (`DELETE`, by `voice.stage` or the member themselves), or a
pinned member leaves. A snapshot: replace local state with it. Read the
current stage with `GET /channels/{id}/voice-pins`. Behind `voice.pins`.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `public_keys` | string[] | pin order |

#### `voice_kicked`
*Targeted* to the member taken out of a voice room: by a moderator
(`POST /channels/{id}/voice-kick/{pubkey}`), because they may no longer join it,
or by a ban, which closes the socket right after. The connection has already left
the room when this arrives: close the call UI and do not rejoin on your own.
Except after a ban, the socket stays open. Behind `voice.kick`.

| field | type | notes |
|---|---|---|
| `channel_id` | string | the room they were taken out of |

#### `voice_move`
*Targeted* to the member being moved (see the client
[`voice_move`](#voice_move)). `auto: true` (they claimed a slot or RSVP'd
"going" on `event_id`) means leave-and-join at once; `false` means prompt.
Declining is client-side only; the hub is never told.

| field | type | notes |
|---|---|---|
| `target_channel_id` | string | |
| `target_channel_name` | string | for labelling a room the target may not see in its channel list |
| `source_channel_id` | string | nullable |
| `event_id` | string | nullable |
| `auto` | boolean | |

#### `soundboard_played`
Attribution after `POST /soundboard/{id}/played`, to the channel's
subscribers. Informational only: the hub cannot verify the clip was mixed into
the sender's audio ([soundboard.md](soundboard.md)).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `clip_id` | string | |
| `clip_name` | string | |
| `emoji` | string | nullable; the clip's emoji, which clients animate on the player's avatar |
| `public_key` | string | who played it |

#### `voice_whisper_started`
*Targeted*: delivered only to the resolved whisper recipients.

| field | type | notes |
|---|---|---|
| `sender_pubkey` | string | the whispering user |

#### `voice_whisper_stopped`
*Targeted*: delivered only to the previously resolved recipients.

| field | type | notes |
|---|---|---|
| `sender_pubkey` | string | |

### Proximity voice (zones)

#### `voice_zone_created`
Broadcast to the channel.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `zone_id` | string | |
| `name` | string | |
| `coordinate_system` | string | |
| `attenuation` | [Attenuation](#attenuation) | |

#### `voice_zone_destroyed`

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `zone_id` | string | |

#### `voice_position_updated`
Broadcast on every accepted position update.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `zone_id` | string | |
| `pubkey` | string | the user who moved |
| `position` | array of number | |

#### `voice_zone_state`
Snapshot of all active zones, sent to a client on voice join (only when at
least one zone exists).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `zones` | array of [VoiceZoneSnapshot](#voicezonesnapshot) | |

### Video (webcam signaling)

#### `video_participant_enabled`
Broadcast: a participant enabled their webcam.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `pubkey` | string | |

#### `video_participant_disabled`
Broadcast: a participant disabled their webcam (also sent automatically when
they leave voice or disconnect).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `pubkey` | string | |

#### `video_participants`
Snapshot of video-enabled pubkeys, sent to a joining voice participant (only
when non-empty).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `pubkeys` | array of string | |

#### `video_offer_in` / `video_answer_in`
*Targeted* SDP relay (`to_pubkey` is you).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `from_pubkey` | string | originating peer |
| `to_pubkey` | string | |
| `sdp` | string | opaque |

#### `video_ice_in`
*Targeted* ICE relay.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `from_pubkey` | string | |
| `to_pubkey` | string | |
| `candidate` | string | opaque |

#### `video_request_in`
*Targeted*: `from_pubkey` opened (or closed) your camera.

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `from_pubkey` | string | |
| `to_pubkey` | string | |
| `watch` | boolean | |

### Screen share

#### `screen_share_started`
Broadcast when a share starts; also sent on connect and on `subscribe` for
shares already in progress. Open one with
[`stream_view_offer`](#stream_view_offer).

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `stream_id` | string | |
| `sharer_pubkey` | string | |
| `kind` | string | |
| `mime` | string | |
| `has_audio` | boolean | |

#### `screen_share_stopped`

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `stream_id` | string | |
| `sharer_pubkey` | string | |

#### `hub_streams`
Reply to `stream_list`.

| field | type | notes |
|---|---|---|
| `streams` | array of [HubStreamInfo](#hubstreaminfo) | |

#### `stream_publish_answer`
The hub's SDP answer to [`stream_publish_offer`](#stream_publish_offer),
with its ICE-lite candidates on the voice UDP port.

| field | type | notes |
|---|---|---|
| `stream_id` | string | |
| `sdp` | string | the SDP answer |

#### `stream_view_answer`
The hub's SDP answer to [`stream_view_offer`](#stream_view_offer).

| field | type | notes |
|---|---|---|
| `stream_id` | string | |
| `sdp` | string | the SDP answer |

#### `stream_rtc_error`
A stream offer refused (no such stream, no access, not the sending session)
or one the hub could not answer. Nothing was opened.

| field | type | notes |
|---|---|---|
| `stream_id` | string | |
| `message` | string | human-readable |

### Mini-apps

#### `app_launch`
Broadcast to all subscribers of the channel when an app calls
[`app_announce`](#app_announce). Clients render a launch card with a
"Join" button.

| field | type | notes |
|---|---|---|
| `app_id` | string | public key of the announcing app |
| `title` | string | |
| `description` | string | |
| `channel_id` | string | |

#### `app_open`
*Targeted* — delivered only to the connection that sent `app_join`.
Contains the URL and a scoped session token the client passes to the webview.

| field | type | notes |
|---|---|---|
| `app_id` | string | |
| `channel_id` | string | |
| `mini_app_url` | string | URL the client should load in a sandboxed webview |
| `session_token` | string | 4-hour token scoped to this user + channel + app; injected as `window.__WAVVON_TOKEN__` |
| `requires_camera` | boolean | `true` only when the app declared `requires_camera` **and** the hub operator has enabled `apps_allow_camera`; clients gate the webview camera permission on this flag |

#### `app_close`
Broadcast to all subscribers of the channel when an app calls
[`app_dismiss`](#app_dismiss). Clients close any open webview for
this session.

| field | type | notes |
|---|---|---|
| `app_id` | string | |
| `channel_id` | string | |

#### `mini_app_message`
The receiving leg of the client [`mini_app_message`](#mini_app_message). An
app socket receives players' messages with `from_pubkey` set; a player
receives the app's messages without it.

| field | type | notes |
|---|---|---|
| `app_id` | string | the app's public key |
| `channel_id` | string | |
| `payload` | string | opaque, passed through unchanged |
| `from_pubkey` | string | omitted when absent; the sending player, **player → app only** |

### Presence

Hub-wide: delivered to every connection regardless of channel subscription.

#### `member_online`
A user's first socket connected, or they left `invisible`. Never sent for an
invisible user.

| field | type | notes |
|---|---|---|
| `public_key` | string | |

#### `member_offline`
A user's last socket disconnected, they switched to `invisible`, or they left,
were kicked or were banned.

| field | type | notes |
|---|---|---|
| `public_key` | string | |
| `left` | bool | `true` when they are no longer a member; absent otherwise |

#### `member_status`
A user changed their presence with [`set_status`](#set_status).

| field | type | notes |
|---|---|---|
| `public_key` | string | |
| `status` | string | nullable; `away` or `dnd`, `null` for plain online |
| `custom` | string | nullable; short status text |

#### `member_updated`
A user changed their display name, avatar or worn crest; update in place
without re-fetching `/users`.

| field | type | notes |
|---|---|---|
| `public_key` | string | |
| `display_name` | string | nullable |
| `avatar` | string | nullable |
| `name_color` | string | nullable; server-resolved nickname color |
| `crest` | object | nullable; the worn crest as `GET /users` gives it, `null` when none. Absent from older hubs: leave the crest as it was |

### App-only messages

These are pushed only to an app socket (see
[Connecting](#connecting-and-authenticating)): one whose identity had an app
profile when it connected.

#### `hub_event`
Audit-log event matching one of the app's subscriptions. Live events carry the
first shape; events re-sent during a `resume` replay additionally carry
`actor_pubkey`, `target_pubkey`, `channel_id`, and `replayed: true`.

| field | type | notes |
|---|---|---|
| `seq` | integer (i64) | monotonically increasing event sequence |
| `event` | string | event type, e.g. `member.joined` (hub admission), `voice.joined`, `message.created` |
| `hub_url` | string | public URL of this hub |
| `at` | integer | Unix timestamp |
| `payload` | object | event-specific payload (delivered only where the subscriber can read the channel) |
| `actor_pubkey` | string | nullable; **replay only** |
| `target_pubkey` | string | nullable; **replay only** |
| `channel_id` | string | nullable; **replay only** |
| `replayed` | boolean | **replay only**, always `true` |

#### `replay_complete`
Sent after a successful `resume` replay; live events resume after this.

| field | type | notes |
|---|---|---|
| `replayed` | integer | number of events replayed |
| `live_from_seq` | integer (i64) | sequence number live delivery continues from |

#### `replay_unavailable`
`resume` requested a sequence older than the 72-hour retention window.

| field | type | notes |
|---|---|---|
| `earliest_seq` | integer (i64) | oldest sequence still available |
| `earliest_at` | integer | timestamp of that event |

> `token_expiring_soon` and `bot_removed` stood here. Both went on 2026-09-26
> with the 30-day bot session and `/auth/renew` that produced it — an ordinary
> session does not expire, so there is nothing to warn about
> ([decisions.md](decisions.md), "A bot is a client like any other").

---

## Shared objects

### Message object
The same shape as the REST `Message` schema in `openapi.yaml`.

| field | type | notes |
|---|---|---|
| `id` | string | |
| `channel_id` | string | |
| `sender` | string | pubkey |
| `sender_name` | string | nullable |
| `content` | string | |
| `created_at` | integer | |
| `edited_at` | integer | nullable |
| `attachments` | array | references, not bytes: `{ id, url, name, mime, kind, size, width, height, state }`; fetch from `url` (`/uploads/{id}`), see [attachments.md](attachments.md) |
| `reactions` | array of [ReactionSummary](#reactionsummary) | |
| `reply_to` | object | nullable; `{ message_id, sender, sender_name (nullable), content_preview }` |
| `visible_to_pubkey` | string | omitted when absent; when set, only that user receives/should display the message |
| `reply_count` | integer (i64) | direct replies (non-zero only on thread roots) |
| `embeds`, `game`, `components`, `masquerade`, `sticker` | object/array | each omitted when absent; shapes as in `openapi.yaml` |

### ReactionSummary

| field | type | notes |
|---|---|---|
| `emoji` | string | |
| `count` | integer (i64) | |
| `me` | boolean | whether *you* reacted; always `false` in WS broadcasts |

### VoiceParticipant

| field | type | notes |
|---|---|---|
| `public_key` | string | |
| `display_name` | string | nullable; for a visitor, hub-asserted, not proven |
| `sender_id` | integer (u16) | nullable; relay id carried in every downlink datagram header |
| `visiting_from` | string | omitted when absent; set only for an alliance-voice visitor, the name of the hub that vouched for them. Render as "name · HubName", never as a local member ([alliances.md](alliances.md)) |
| `device_record` | [DeviceKeyRecord](wire-format.md) | omitted for a keyless join; the record this participant joined with, verified by the hub, which is what peers wrap the voice key to. Present in `voice_joined`, `voice_participant_joined` and `GET /voice/participants` entries |
| `device_chain` | array of [ControlRecord](wire-format.md) | omitted when the joiner presented none; the control chain it presented with the record. Present wherever `device_record` is |

### VoiceRosterEntry

| field | type | notes |
|---|---|---|
| `sender_id` | integer (u16) | id carried in the WebTransport voice datagram header |
| `public_key` | string | |
| `display_name` | string | omitted when absent |
| `device_record` | [DeviceKeyRecord](wire-format.md) | omitted for a keyless join; same as in [VoiceParticipant](#voiceparticipant), so a client that learns a participant from a roster update can wrap the voice key without waiting for a rejoin |
| `device_chain` | array of [ControlRecord](wire-format.md) | omitted when none was presented |

### WhisperTarget

| field | type | notes |
|---|---|---|
| `type` | string | `"user"`, `"channel"`, or `"role"` (unknown types ignored) |
| `id` | string | pubkey, channel id, or role id respectively |

### Attenuation
All fields optional in client → server messages (defaults shown); always
present in server → client messages.

| field | type | notes |
|---|---|---|
| `model` | string | default `"linear"` |
| `max_radius` | number (f64) | default `200.0` |
| `ref_dist` | number (f64) | default `20.0` |
| `rolloff` | number (f64) | default `1.0` |

### VoiceZoneSnapshot

| field | type | notes |
|---|---|---|
| `zone_id` | string | |
| `name` | string | |
| `coordinate_system` | string | |
| `attenuation` | [Attenuation](#attenuation) | |
| `positions` | object | map of pubkey → position array |

### HubStreamInfo

| field | type | notes |
|---|---|---|
| `channel_id` | string | |
| `stream_id` | string | |
| `sharer_pubkey` | string | |
| `kind` | string | |
| `mime` | string | |
| `has_audio` | boolean | |
