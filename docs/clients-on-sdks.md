# Clients on the SDKs: what each SDK still lacks

> **Status (2026-12-16): planned, step 0 in progress.** The web client moves
> onto the TypeScript SDK ([Wavvon-sdk-js](https://github.com/Wavvon/Wavvon-sdk-js)),
> the desktop's Rust shell onto the Rust SDK
> ([Wavvon-sdk-rust](https://github.com/Wavvon/Wavvon-sdk-rust)). Why, and
> why area by area: [decisions.md, "Our clients are built on the SDKs"](decisions.md#our-clients-are-built-on-the-sdks).
> Parent: [sdk.md](sdk.md) §8.

This page is the working checklist for that migration: for each area, what
the SDK still lacks before the client can delete its own copy. Each area has
one issue in Wavvon-clients and one per SDK; the issues track progress, this
page tracks the gap. When an area lands, cut its section down to a line.

## Step 0: take the SDKs as dependencies

[Wavvon-clients#856](https://github.com/Wavvon/Wavvon-clients/issues/856).
Prerequisites:

- [Wavvon-sdk-js#46](https://github.com/Wavvon/Wavvon-sdk-js/issues/46) —
  build on install, so a git dependency works. **Done.**
- [Wavvon-sdk-rust#46](https://github.com/Wavvon/Wavvon-sdk-rust/issues/46) —
  native TLS roots. The desktop supports hubs behind a corporate CA; the
  SDK's WebSocket trusts the webpki roots only.

## Area 1: login and session

[Wavvon-clients#857](https://github.com/Wavvon/Wavvon-clients/issues/857) ·
[Wavvon-sdk-js#50](https://github.com/Wavvon/Wavvon-sdk-js/issues/50) ·
[Wavvon-sdk-rust#47](https://github.com/Wavvon/Wavvon-sdk-rust/issues/47).

Missing in both SDKs:

- construct a client from an existing token, and report new tokens to the caller;
- `canonical_pubkey`;
- paired-device login: sign with a subkey and present its `SubkeyCert`; the
  DH key is the master's ([multi-device.md](multi-device.md));
- the proof-of-work fields `security_nonce` / `security_level`;
- `challenge_token` (the lobby);
- `alliance_voice_grant`;
- auth against `/info.farm_url` when the hub is farm-hosted;
- following a key rotation (TypeScript only).

Rust also: accept an injected `reqwest` client.

## Area 2: hubs, channels, messages

[Wavvon-clients#858](https://github.com/Wavvon/Wavvon-clients/issues/858) ·
[Wavvon-sdk-js#51](https://github.com/Wavvon/Wavvon-sdk-js/issues/51) ·
[Wavvon-sdk-rust#48](https://github.com/Wavvon/Wavvon-sdk-rust/issues/48).

REST is covered by the clients generated from `openapi.yaml`. Missing:

- typed WebSocket frames: the TypeScript SDK types 18 of about 40, the Rust SDK about 12;
- client-sent messages: typing, unsubscribe, voice and video signalling;
- RTT statistics;
- TypeScript: the pager's capability gate and page cap.

Both SDKs retried writes after a 5xx
([Wavvon-sdk-js#48](https://github.com/Wavvon/Wavvon-sdk-js/issues/48),
[Wavvon-sdk-rust#45](https://github.com/Wavvon/Wavvon-sdk-rust/issues/45)).
Neither client retries REST calls today — the desktop shell has no retry at
all, the web client none either — so the SDK's behaviour here is new to them.

## Area 3: E2E DMs

[Wavvon-clients#859](https://github.com/Wavvon/Wavvon-clients/issues/859) ·
[Wavvon-sdk-js#52](https://github.com/Wavvon/Wavvon-sdk-js/issues/52) ·
[Wavvon-sdk-rust#49](https://github.com/Wavvon/Wavvon-sdk-rust/issues/49).

- TypeScript: entirely missing ([sdk-dm.md](sdk-dm.md) is the spec).
- Rust: exists; lacks per-hub canonical publishing, home-hub routing, a
  persistent plaintext cache, and the paired device's DH scalar.

The desktop's existing ratchet state (`dr_sessions.json`, pins) needs a
one-off migration into the SDK's store. Losing it makes existing
conversations unreadable.

## Area 4: devices, pairing, recovery, backup

[Wavvon-clients#860](https://github.com/Wavvon/Wavvon-clients/issues/860) ·
[Wavvon-sdk-js#53](https://github.com/Wavvon/Wavvon-sdk-js/issues/53) ·
[Wavvon-sdk-rust#50](https://github.com/Wavvon/Wavvon-sdk-rust/issues/50).

Missing in both SDKs. The design is [multi-device.md](multi-device.md),
[identity-recovery.md](identity-recovery.md) and the `.wavvon-backup` section
of [wire-format.md](wire-format.md).

## Area 5: home hub and prefs

[Wavvon-clients#861](https://github.com/Wavvon/Wavvon-clients/issues/861) ·
[Wavvon-sdk-js#54](https://github.com/Wavvon/Wavvon-sdk-js/issues/54) ·
[Wavvon-sdk-rust#51](https://github.com/Wavvon/Wavvon-sdk-rust/issues/51).

Missing in both SDKs. The design is [home-hub.md](home-hub.md).

## Area 6: voice

[Wavvon-clients#862](https://github.com/Wavvon/Wavvon-clients/issues/862) ·
[Wavvon-sdk-js#55](https://github.com/Wavvon/Wavvon-sdk-js/issues/55) ·
[Wavvon-sdk-rust#52](https://github.com/Wavvon/Wavvon-sdk-rust/issues/52).

- TypeScript: the transport is Node-only (`werift`). The browser needs
  `RTCPeerConnection`, voice signalling on the main socket, and whisper,
  floor, pins and alliance voice.
- Rust: whisper send, floor, pins, kick/move, alliance voice.

The desktop's native audio pipeline (the `crates/voice` capture, denoise,
Opus and playback) stays in the shell: the SDK carries the session, not the
sound card.

## What stays in the desktop shell regardless

The accounts registry, the local store, the archive, the updater, deep
links, windows (screen-share PiP, mini-apps), local soundboard playback, and
file dialogs. None of it is protocol.

## Quick win, independent of the SDK

The desktop's `identity.rs` (about 1,400 lines) mirrors Wavvon-server's
`wavvon-identity` crate. It can be replaced by depending on that crate
directly, which removes one of the three wire mirrors before any area moves.

## Expected deletions

| Client | Protocol lines today | Expected to go |
|---|---|---|
| Web | about 8.7k | about 4–5k |
| Desktop shell + voice crate | about 22.5k | about 5.5–6.3k |
