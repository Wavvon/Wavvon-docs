# Screen share v3: WebRTC through the hub as an SFU

> **Status:** designed and shipped 2026-12-13/14 (Wavvon-server#592, #593;
> Wavvon-clients#766, #767), unreleased. Replaced the transport of
> [screen-share.md](screen-share.md) (WebM chunks relayed over the WebSocket)
> and supersedes the peer-to-peer plan in
> [screen-share-webrtc.md](screen-share-webrtc.md). What a member sees (the
> Live tray, opening a stream, the stage, hub-wide lives, stream limits) does
> not change. Rationale: [decisions.md](decisions.md), "Screen share moves to
> WebRTC with the hub as an SFU".

## Why

The v1 relay forwards the bytes of a `MediaRecorder` file, cut wherever the
recorder cut them, and the viewer feeds them to Media Source Extensions as if
they were one file again. That only works when every chunk arrives, in order,
after the header. A viewer who opens a stream late gets a replay the hub
assembles by parsing the WebM itself (header plus the bytes since the newest
keyframe), and live chunks race that replay. Each race found so far froze the
picture for good (Wavvon-clients#486, #753, #761); the last one is only
contained, by a viewer that restarts a stalled stream. `MediaRecorder` cannot
be asked for a keyframe, does not adapt to bandwidth, and adds a few hundred
milliseconds of latency.

No live platform works this way. Broadcast platforms cut the stream
themselves into segments that each start on a keyframe (HLS, DASH); call
platforms use WebRTC through a selective forwarding unit, where a late or
lossy viewer asks for a keyframe and the protocol recovers. The second shape
fits a voice room: sub-second latency, and the hub already speaks WebRTC
(voice runs on str0m since [voice-transport-v3.md](voice-transport-v3.md)).

The peer-to-peer plan of screen-share-webrtc.md is not taken: the sharer
would upload once per viewer, about 26 Mbps for ten viewers at today's
default, which a home connection cannot carry.

## Shape

- **The sharer publishes each stream once to the hub** over a WebRTC peer
  connection: one connection per stream, so a screen and the camera shown
  with it stay two streams with two ids, exactly as today.
- **The hub forwards, never decodes.** It receives RTP from the publisher and
  writes it to every viewer's connection. It does not transcode or composite.
- **Each viewer opens one connection per stream it watches**, receive-only.
- **Keyframes on demand.** When a viewer's connection comes up, the hub asks
  the publisher for a keyframe; a viewer's own keyframe request (PLI/FIR after
  loss) is forwarded to the publisher too. Requests for one stream are merged
  to at most one every 500 ms, so a lossy room cannot make the sharer send
  nothing but keyframes.
- **Loss recovery is the protocol's**: NACK and retransmission between the hub
  and each side, handled by str0m and the browser.

### Codecs

Video is **VP8** and audio **Opus**, for every stream. The hub forwards and
never transcodes, so every viewer has to decode what the publisher sends, and
VP8 is the one video codec every browser and WebView decodes. VP9, AV1 and
simulcast (several qualities from the sharer, the hub picking per viewer) are
later steps, each behind its own capability string.

### Transport

The hub's WebRTC run loop (`voice_rtc.rs` today) owns one UDP socket for
every peer and demultiplexes by ICE credentials. Stream peers join the same
loop on the same socket (`WAVVON_VOICE_UDP_PORT`), so firewall guidance does
not change. The hub stays ICE-lite with host candidates on its public
address: no STUN, no TURN. The loop grows from voice peers (a data channel)
to three kinds of peer: voice, stream publisher, stream viewer.

### Signalling (WebSocket)

The stream metadata messages stay: `screen_share_start` still registers a
stream (kind, has_audio, declared quality) and broadcasts it,
`screen_share_stop` ends it, `stream_list` and the Live tray read the same
records. `mime` and `transport` leave `screen_share_start`.

| Client → hub | Hub → client | Meaning |
|---|---|---|
| `stream_publish_offer { stream_id, sdp }` | `stream_publish_answer { stream_id, sdp }` | The stream's sharer, from the session that started it, sends its media. Send-only: one VP8 video track, plus one Opus audio track when `has_audio`. |
| `stream_view_offer { stream_id, sdp }` | `stream_view_answer { stream_id, sdp }` | A viewer opens a stream, receive-only. Allowed to whoever may read the stream's channel or join its voice (the rule of today's hub-wide `stream_subscribe`, #282), and for a room-only stream to the room. A stream id names one stream wherever it is shared, so no channel is sent. |
| `stream_view_close { stream_id }` | | The viewer closes it. |
| | `stream_rtc_error { stream_id, message }` | An offer refused or a connection that failed. |

A refused offer answers `stream_rtc_error` and opens nothing. Ending a stream
(`screen_share_stop`, the sharer's session closing, a moderation removal)
closes its publisher and every viewer connection. A viewer connection that
loses ICE is dropped by the hub; the client opens it again.

### Limits

The per-hub stream limits and declared quality stay as they are. The
publisher caps its encoder at the declared bitrate
(`RTCRtpSender.setParameters`, `maxBitrate`). The hub measures each
publisher's media per second against the same cap and burst it holds the
relay to today, and drops what is over: an honest client never meets it.

### Confidentiality

Unchanged from v1: the hub sees the media it forwards (the v1 relay parsed
the WebM to find keyframes). Voice stays end-to-end sealed. Sealing shares
end to end (SFrame through encoded transforms) is a separate design, not part
of this one.

## Clients

- **One WebRTC stream module for both clients**, in `packages/core`: publish a
  `MediaStreamTrack` set under a stream id, open a stream and hand back a
  `MediaStream`, close; it takes a signalling `send` and is fed the hub's
  answers. Desktop runs it in its WebView, as it already captures there.
- **The viewer plays a `MediaStream`** (`srcObject`), the path
  `ScreenShareViewer.attachStream` already has. The MSE player, the chunk
  queue, the replay handling and the stall restart are deleted.
- **Desktop's pop-out window** opens its own viewer connection: its
  signalling travels through the main window, which owns the socket.
- Both clients branch on the `streams.webrtc` capability. A hub without it
  shows streams disabled with the reason, per the disabled-not-hidden rule.

## What is removed

As voice did when it left WebTransport, the old transport goes in the same
release: the binary chunk frames and their header message, the WebM replay
(`webm_replay.rs`), `init_chunk`, the client MSE player and the OS pop-out's
chunk feed. `POST /screenshare/start`, which let a program push chunks over
HTTP, goes with them; a program publishes through an SDK's WebRTC adapter
instead, which is later SDK work.

## Not in scope

- Cameras in a voice room stay peer-to-peer
  ([decisions.md](decisions.md), "Cameras stay peer-to-peer and show in their owner's tile"). Moving them onto the
  same forwarding is the next step once this ships, and the reason it is built
  stream-shaped rather than share-shaped.
- Simulcast, VP9/AV1, recording, end-to-end sealing of shares.

## Steps

1. Hub: stream peers in the WebRTC loop, forwarding and keyframe requests,
   the signalling messages, the `streams.webrtc` capability, integration tests
   that drive a publisher and viewers with str0m in process.
2. Web: the shared stream module, publishing and viewing on it; the live
   suite's media specs (P64, P80, P89, P93) assert decoded frames and must
   pass unchanged.
3. Desktop: the same module; the pop-out's own connection.
4. Remove the chunk transport from hub, clients and docs (ws-protocol.md,
   openapi.yaml, screen-share.md).
