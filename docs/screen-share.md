# Screen Share

Live screen and webcam sharing inside a voice channel. Any approved
member can share their screen (window or whole monitor) plus an
optional webcam stream; everyone else in the channel sees the live
view in a viewer panel alongside the chat.

The media travels over **WebRTC through the hub**, which forwards each
stream to its viewers without decoding it (an SFU): the transport is
[screen-share-sfu.md](screen-share-sfu.md). This document covers what
sits around it: capture, audio, the sharer's and the viewer's UI,
permissions. Two transports came before: v1 relayed WebM chunks over the
WebSocket and was removed when the SFU landed (decisions.md, "Screen share
moves to WebRTC with the hub as an SFU"); v2, peer-to-peer WebRTC, was
partly built and removed earlier
([screen-share-webrtc.md](screen-share-webrtc.md)). Hub handlers:
Wavvon-server `crates/hub/src/routes/ws/handlers/screen.rs` (announcements)
and `crates/hub/src/stream_rtc.rs` (forwarding).

---

## Where it lives

| Concept | Lives on |
|---|---|
| Capture (sharer's MediaStream) | Client only — never leaves the sharer's machine in raw form |
| Encoded media in flight | Hub, forwarded over WebRTC to each viewer, never decoded |
| Stream metadata (who's sharing, source type) | Hub runtime state, not persisted |
| Viewer layout / volume | Client only — per-device prefs |

Screen share is **channel-scoped**, not hub-scoped. A user shares
into channel X; only members of channel X who currently have it
selected (or have its viewer panel open) receive the stream. No
persistent storage — the hub is a relay, not a recorder.

---

## Capture (sharer side)

Built on the browser `getDisplayMedia()` API, which is available in
the Tauri 2 webview on Windows, macOS, and Linux. The OS-native
picker handles source selection — we do not roll our own.

### Source types

| Source | `getDisplayMedia` reports | UI label |
|---|---|---|
| Whole monitor | `displaySurface: "monitor"` | "Entire screen" |
| Application window | `displaySurface: "window"` | "Window" |
| Single browser tab | `displaySurface: "browser"` | Not exposed (Wavvon doesn't run in a browser context for sharing) |

The picker is invoked once with broad constraints; the user's
selection dictates which surface is captured. Wavvon does not need
to filter by source type — the OS picker already presents the right
list per OS.

### Constraints

Requested on the sharer's `getDisplayMedia` call:

```
{
  video: {
    frameRate: { ideal: 30, max: 60 },
    width:     { max: 1920 },
    height:    { max: 1080 },
  },
  audio: <bool from host config>,   // see "Audio" below
}
```

Resolution caps at 1080p in v1. Higher resolutions are reachable via
a later "high quality" preset; in v1 the cap keeps bitrate bounded
and decoding cheap on weak viewer hardware.

### Webcam (optional second stream)

A separate `getUserMedia({ video: true, audio: false })` call,
encoded and sent as an **independent stream ID** over the same WS
session. The viewer sees it as a small overlay on top of the screen
share view (picture-in-picture style). Disabling the webcam toggles
the second stream off without affecting the screen share.

Webcam audio is **not** captured (the user's mic is already handled
by the voice pipeline in the `voice/` crate of Wavvon-desktop). Mixing
webcam mic into the screen-share audio path would double-mic the user.

Webcam-only sharing (no screen) is allowed: same path, just the
webcam stream and no screen stream. Useful for video calls.

---

## Transport

See [screen-share-sfu.md](screen-share-sfu.md). In short: `screen_share_start`
announces a stream, the sharer sends it once to the hub with
`stream_publish_offer`, and each viewer opens it with `stream_view_offer`;
the hub asks the sharer for a keyframe when a viewer joins or loses packets.
VP8 video, Opus audio.

The v1 chunk relay (MediaRecorder WebM over the WebSocket, an init-segment
cache and a WebM replay for late joiners, an MSE player in the viewer) is
gone: a chunk arriving out of place froze the picture for good, and the
transport had no notion of loss or keyframes to recover with. Its design is
in this file's history and in decisions-archive.md, "Screen share v1: hub-relayed WebSocket chunks, not WebRTC P2P".

---

## Audio

### Screen audio

Captured via `getDisplayMedia({ audio: true })`. Carries OS-level
output of the selected source (the window's audio for window
capture; system-wide for monitor capture, OS-permitting).

The host's **"Include system audio"** toggle in the source picker
flips the `audio` constraint before calling `getDisplayMedia`. Off
by default.

### macOS caveat

macOS does not expose system audio to `getDisplayMedia` without a
**virtual audio driver** (BlackHole, Loopback, etc.) routing system
output back as an input device. The picker UI on macOS shows a
notice: "System audio capture on macOS requires a virtual audio
driver. See [docs link]."

We do not bundle a driver. We document the well-known options. The
toggle stays available on macOS even without a driver — the call
simply produces silent audio if no driver is present, with no error.

### Webcam mic

Not captured. The user's mic is already in the voice channel via
the voice pipeline (`crates/voice/src/capture.rs` in Wavvon-clients on
desktop, `getUserMedia` on web). Capturing
it twice would echo or double-mic.

### Viewer volume

Pure client-side: an HTML `<video>` `volume` property on the
viewer's element. No round-trip to the hub, no per-viewer state on
the sharer side. Each viewer's setting is local and persists in
client prefs.

---

## Hub-side state

An in-memory `ActiveShare` map keyed `(channel_id, sharer_pubkey)`
(`crates/hub/src/state.rs`, `screen_shares`) holds each stream's metadata;
the WebRTC peers live in the relay's run loop. Starting a share needs
`voice.join` and `voice.screen_share` on the channel; several sharers per
channel are allowed. No DB schema, no persistent storage: active shares die
with the process. A sharer's socket closing ends its streams and announces
`screen_share_stopped`.

---

## Client-side — host (sharer) UI

### Share button

A new icon button in the voice channel toolbar (next to mute /
deafen / leave), visible only when the user is connected to that
channel's voice. Clicking it opens the source picker modal.

### Source picker modal

> **Desktop-native modal (partly built):** the Wavvon-native source
> picker with thumbnails from [screen-share-modal.md](screen-share-modal.md)
> exists on desktop (`ScreenShareModal.tsx`, `list_capture_sources`), but
> the chosen `sourceId` is not used yet, so `getDisplayMedia()` still
> shows the OS picker after it. Web uses the OS overlay described below.

| Element | Behaviour |
|---|---|
| Source list | Output of `getDisplayMedia()` OS picker — monitor and window thumbnails |
| Webcam toggle + device picker | Off by default; lists `enumerateDevices()` videoinput |
| "Include system audio" toggle | Off by default; macOS shows the driver notice when on |
| Quality preset | "Balanced" (v1 default), "Performance" (720p/lower bitrate), "High" (deferred) |
| Confirm button | Triggers `getDisplayMedia` + optional `getUserMedia`, starts the stream |

The OS picker is invoked when the user clicks Confirm, not on modal
open — this is a `getDisplayMedia` requirement (must be a user
gesture).

### Sharing-active UI

While sharing:

- The share button becomes a **Stop sharing** button (red).
- A small indicator strip above the channel content shows
  "You're sharing [Window Title] · [bandwidth] · Stop".
- The sharer does **not** see their own video echoed in the viewer
  panel (loop avoidance).

### Quality / bandwidth indicator

Reads the sending connection's `outbound-rtp` byte count once a
second and displays a rough kbps figure. Not a precise meter — just enough for the host
to know if their stream is healthy.

---

## Client-side — viewer UI

The viewer panel mounts inside the channel content area, above or
beside the chat depending on layout. Per-viewer settings persist in
client prefs.

### Layout options

| Layout | Where the video sits |
|---|---|
| Docked top | Above the message list; chat scrolls below |
| Docked side | Left/right of message list; chat fills remaining width |
| Floating overlay | Resizable, draggable popout that stays on top within the app window |
| Fullscreen | Takes over the content area; chat collapses to a sidebar |

Default: docked top. Layout is per-viewer, not enforced by the
sharer or hub.

### Frame size

Within docked layouts, a height slider (or three presets:
small/medium/large) controls how much vertical space the video
takes. The video maintains aspect ratio.

### Multiple streams (screen + webcam)

When both streams are active, the webcam renders as a small
draggable overlay on top of the screen share, **inside the same
panel**. The viewer can hide the webcam overlay without affecting
the screen share.

### Floating over a game (single monitor)

With two monitors, moving the Wavvon window to the second screen is
enough. On one monitor, the shares can float over the game:

- **Desktop:** each watched share has a pop-out button that opens its
  own always-on-top window, so several can float at once, each moved
  and resized on its own. Each window has an opacity slider (the last
  value is remembered) and a click-through button that lets the mouse
  fall to the game underneath. A click-through window cannot be
  clicked to turn that off, so the share in the main window shows a
  button that makes its pop-out clickable again. On macOS the window
  is not transparent, so the slider only dims it.
- **Web:** where the browser has Document Picture-in-Picture (Chrome
  and Edge 116+, Firefox desktop 151+) the Picture-in-Picture button
  floats every watched share in one small grid window. Safari and
  mobile browsers lack it and keep the single-video
  Picture-in-Picture, one share at a time.

An always-on-top window sits above games running in **borderless
windowed** mode, not above **exclusive fullscreen**. Covering exclusive
fullscreen would mean injecting into the game's renderer, as in-game
overlays do, and anti-cheat systems (Riot Vanguard among them) treat
injection as hostile, so Wavvon does not. Switch the game to borderless
windowed to see the shares over it.

### Volume slider

Standard slider, 0–100%, persisted per channel. Muted by default
until first interaction (browser autoplay policy). Separate
volume for screen audio and webcam audio if both are present
(though v1 webcam has no audio, so the slider only shows when
screen audio is present).

---

## Permissions

| Default | Behaviour |
|---|---|
| Anyone holding `voice.join` on the channel can share into it | Matches voice rules — sharing is "richer voice" |

The gate is checked hub-side on `screen_share_start`. There is no
separate screen-share permission and no hub-wide toggle (both were
planned here and not built): restricting sharing means restricting
`voice.join` on that channel.

**Who can watch** (`screenshare.audience`, 2026-11-27): the share dialog asks whether the stream is for the voice room only or for the whole hub. A room-only stream is invisible to everyone outside the room: not in the hub-wide live list, not announced, not relayed, not subscribable. Without the capability, or when the sharer picks the whole hub, nothing changes.

The home hub list (personal-axis) is not involved — screen share
is community traffic, flowing direct between the sharer and the
community hub.

---

## Open questions

- **Record-to-file** (sharer- or hub-side recording for later
  playback). Touches storage, retention, and consent. Deferred —
  not in v1. If added later, sharer-side recording (the sharer's
  own `MediaRecorder` output saved to disk) is the lowest-friction
  shape.
- **Codec choice**. The hub offers VP8 and Opus only. VP9, AV1 or
  simulcast would go through the same SDP negotiation; out of scope in
  screen-share-sfu.md.
- **PoW or rate-limit on `ScreenShareStart`**. Spamming starts is
  cheap. Probably fine while permissions gate sharing to members,
  revisit if abused.

**Shipped since this doc was written**: multiple concurrent sharers
per channel (no more one-sharer cap), watching a stream from another
channel, and OS-level picture-in-picture. See `shipped-log.md`.
