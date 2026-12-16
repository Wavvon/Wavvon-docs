# Clients on the SDKs

> **Status (2026-12-16): all six areas landed on both clients.** The web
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

The desktop's `identity.rs` mirror of the hub's identity crate was replaced
by a dependency on `wavvon-identity` along the way, removing one of the
three wire mirrors.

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

## Still open

- **Desktop voice for cert-seated and paired-device identities** still runs
  on the desktop's own carrier (`crates/voice/src/legacy.rs`): the Rust SDK
  cannot yet join a room as a signer-held identity
  ([Wavvon-sdk-rust#74](https://github.com/Wavvon/Wavvon-sdk-rust/issues/74)),
  and the paired device needs a scalar key wrap
  ([Wavvon-server#604](https://github.com/Wavvon/Wavvon-server/issues/604)).
  When both land, the legacy carrier is deleted and the frame-duration
  setting goes with it (the SDK seals 20 ms frames).
- Not verified against real hubs: farm-hosted hubs, the alliance-visit farm
  path, desktop backup export through the native save dialog, a revoked
  device refused at login.

## What stays in the desktop shell regardless

The accounts registry, the local store, the archive, the updater, deep
links, windows (screen-share PiP, mini-apps), local soundboard playback, file
dialogs, and the native audio pipeline (capture, denoise, Opus, playback):
the SDK carries the session, not the sound card.
