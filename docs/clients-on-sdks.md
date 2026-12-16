# Clients on the SDKs

> **Status (2026-12-16): all seven areas landed on both clients.** The web
> client runs on the TypeScript SDK ([Wavvon-sdk-js](https://github.com/Wavvon/Wavvon-sdk-js)),
> the desktop's Rust shell on the Rust SDK
> ([Wavvon-sdk-rust](https://github.com/Wavvon/Wavvon-sdk-rust)). Why, and
> why area by area: [decisions.md, "Our clients are built on the SDKs"](decisions.md#our-clients-are-built-on-the-sdks).
> Parent: [sdk.md](sdk.md) §8.

Until a clients release, both clients take the SDKs from GitHub at a pinned
commit (`node scripts/pin-sdk.mjs <sha>` in Wavvon-clients); the SDKs are
published once per clients release.

## What landed

| Area | Clients | TypeScript SDK | Rust SDK |
|---|---|---|---|
| 0. SDKs as dependencies | [#856](https://github.com/Wavvon/Wavvon-clients/issues/856) | build on install | `native-roots` feature |
| 1. Login and session | [#857](https://github.com/Wavvon/Wavvon-clients/issues/857) | [#50](https://github.com/Wavvon/Wavvon-sdk-js/issues/50) | [#47](https://github.com/Wavvon/Wavvon-sdk-rust/issues/47) |
| 2. Hubs, channels, messages | [#858](https://github.com/Wavvon/Wavvon-clients/issues/858) | [#51](https://github.com/Wavvon/Wavvon-sdk-js/issues/51) | [#48](https://github.com/Wavvon/Wavvon-sdk-rust/issues/48) |
| 3. E2E DMs | [#859](https://github.com/Wavvon/Wavvon-clients/issues/859) | [#52](https://github.com/Wavvon/Wavvon-sdk-js/issues/52) | [#49](https://github.com/Wavvon/Wavvon-sdk-rust/issues/49) |
| 4. Devices, pairing, recovery, backup | [#860](https://github.com/Wavvon/Wavvon-clients/issues/860) | [#53](https://github.com/Wavvon/Wavvon-sdk-js/issues/53) | [#50](https://github.com/Wavvon/Wavvon-sdk-rust/issues/50) |
| 5. Home hub and prefs | [#861](https://github.com/Wavvon/Wavvon-clients/issues/861) | [#54](https://github.com/Wavvon/Wavvon-sdk-js/issues/54) | [#51](https://github.com/Wavvon/Wavvon-sdk-rust/issues/51) |
| 6. Voice | [#862](https://github.com/Wavvon/Wavvon-clients/issues/862) | [#55](https://github.com/Wavvon/Wavvon-sdk-js/issues/55), [#70](https://github.com/Wavvon/Wavvon-sdk-js/issues/70) | [#52](https://github.com/Wavvon/Wavvon-sdk-rust/issues/52) |
| 7. Screen share and camera | [#889](https://github.com/Wavvon/Wavvon-clients/issues/889) | [#74](https://github.com/Wavvon/Wavvon-sdk-js/issues/74) | not needed: video runs in the webview, on the TypeScript SDK |
| Desktop's REST calls | [#886](https://github.com/Wavvon/Wavvon-clients/issues/886) | – | [#72](https://github.com/Wavvon/Wavvon-sdk-rust/issues/72), [#77](https://github.com/Wavvon/Wavvon-sdk-rust/issues/77) |
| Web uploads, and the old crypto removed | [#887](https://github.com/Wavvon/Wavvon-clients/issues/887) | [#75](https://github.com/Wavvon/Wavvon-sdk-js/issues/75), [#76](https://github.com/Wavvon/Wavvon-sdk-js/issues/76) | – |

The desktop's `identity.rs` mirror of the hub's identity crate was replaced
by a dependency on `wavvon-identity`, and the TypeScript mirror in
`packages/core` was deleted: no client holds its own copy of the wire format.

## Behaviour that changed for users

- Received DMs survive a reload: the plaintext is kept locally (web:
  `localStorage`, desktop: the account's store). The desktop imports its old
  ratchet files on first start and keeps them as `.bak`.
- A write is never repeated after a 5xx; a REST 401 triggers one re-login.
- A desktop or paired-device identity that presents a cert logs in at the
  hub, not at the farm.
- Pairing tokens are 16 bytes.
- Web voice seals and sends audio from the encode worker, not the main
  thread (the data channel is transferred to it at creation).
- Every desktop identity, paired devices included, joins voice through the
  Rust SDK (`join_voice_as` with a DH signer); the desktop's own voice
  carrier and key-wrap mirror are deleted. The frame-duration setting is
  gone: voice is sealed in 20 ms frames.

- The desktop's list of live streams reconnects by itself; it used to stop
  updating when its socket dropped. Its camera signalling goes to the hub of
  the voice room, even while another hub is open.
- A voice room on the desktop survives a dropped connection: the camera and the
  mute state come back by themselves. A rejoin the hub refuses leaves the room
  and says why.
- On web, a screen share belongs to the voice room and ends with it.

## What still calls a hub without the SDK

Public reads that need no session: `/info`, hub themes and languages,
certifications, the directory and the galleries. (Web also asks
`/lobby/status` once with a token, before it opens the session.) There is no token to renew
and nothing to sign, so a plain `fetch` with a timeout is enough.

## Still open

- Live pushes the shared UI does not act on yet: `access_changed` on web,
  `forum_event` and `mini_app_message` on both
  ([Wavvon-clients#884](https://github.com/Wavvon/Wavvon-clients/issues/884)).
- Not verified against real hubs: farm-hosted hubs, the alliance-visit farm
  path, desktop backup export through the native save dialog, a revoked
  device refused at login.

## What stays in the desktop shell regardless

The accounts registry, the local store, the archive, the updater, deep
links, windows (screen-share PiP, mini-apps), local soundboard playback, file
dialogs, and the native audio pipeline (capture, denoise, Opus, playback):
the SDK carries the session, not the sound card.
