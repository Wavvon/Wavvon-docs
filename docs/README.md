# Wavvon Docs

A navigable map of Wavvon for humans and LLMs. Optimized for **why** and
**where**, not **what** — code is authoritative for what; this wiki tells
you the rationale and points you to the right files.

## Reading order

Never seen Wavvon before? Start with
[getting-started.md](getting-started.md) — what it is and why it is
self-hosted, for a reader who has not run one. Then read in this order:

1. [architecture.md](architecture.md) — what runs where, the four repos (hub server, the Wavvon-client monorepo, docs, discovery) and the crates inside Wavvon-server
2. [identity.md](identity.md) — keypairs, recovery, auth
3. [federation.md](federation.md) — how hubs talk to each other
4. [alliances.md](alliances.md) — multi-hub groups (Wavvon's differentiator)
   - [alliance-channels.md](alliance-channels.md) — **in progress** ([Wavvon-server#775](https://github.com/Wavvon/Wavvon-server/issues/775)): an allied channel behaves like any other channel; the link between hubs, forwarded requests, who the author is
5. [voice.md](voice.md) — Opus over WebTransport, the hub relay, the denoise pipeline
6. [data-model.md](data-model.md) — DB schema map
7. [client.md](client.md) — the clients: Tauri + React desktop, the web build, shared packages
8. [decisions.md](decisions.md) — design rationale, most recent entries (why federated, why no central server, etc.); older entries live in [decisions-archive.md](decisions-archive.md)
9. [threat-model.md](threat-model.md) — what we defend against, what we don't
10. [glossary.md](glossary.md) — terms

### Running a hub

- [hosting.md](hosting.md) — **deployment methods**: Docker Compose + Caddy, Docker behind an existing proxy, bare binary + systemd, build from source; TLS, firewall/UDP, web-client serving, backups, upgrades per method
- [hub-operations.md](hub-operations.md) — operator features: backup/restore, data retention, Prometheus `/metrics`, hub key rotation (built)
- [hub-operator-guide.md](hub-operator-guide.md) — **operating** a running hub: config reference, ownership, bootstrap, backup/restore, upgrade path, hardening
- [client-authors.md](client-authors.md) — for **third-party client authors**: how a client takes a hub's invite (`?invite=<full invite link>`, `wavvon://`), the "Open with..." list, what joining means
- [packaging.md](packaging.md) — cross-platform packaging, code signing, auto-update, CI/CD, hub Docker image
- [performance.md](performance.md) — load test plan for WS broadcast, search, voice relay; suspected ceilings and "good enough" thresholds (designed, not started)
- [hub-scaling.md](hub-scaling.md) — how one hub scales from a handful of users toward a million, and what changes at each threshold (Tantivy search and PostgreSQL shipped; read replicas removed unbuilt)

### Onboarding & anti-abuse

- [lobby-survey.md](lobby-survey.md) — security-level lobby, admission challenge, role questionnaire (built)
- [join-forms.md](join-forms.md) — one form engine for the pre-join application a moderator reviews and the post-join onboarding survey (hub built)
- [channel-browse.md](channel-browse.md) — channels shown on arrival, the rest in Browse channels or shown by a survey answer; hidden is a preference, locked is a permission (designed, not built)

### Built features (design docs)

These shipped — the doc is the design rationale behind the code (see
[shipped-log.md](shipped-log.md) for the delivery log; the roadmap has never
had a "recently shipped" section, whatever this line used to claim):

11. [farm-model.md](farm-model.md) — multi-hub server layer + 5-layer architecture; the "Multi-node data plane" section is designed, not built (farm↔node TLS, per-node PostgreSQL)
    - [farm-impl.md](farm-impl.md) — Phase 1 + 2 + 3 implementation design (auth move, multi-tenancy, creation policy)
    - [hub-creation-wizard.md](hub-creation-wizard.md) — **superseded**: a hub is self-hosted and no client creates one. Kept for the reasoning
12. [gaming.md](gaming.md) — game distribution platform: tiers, registry, hub admin install + permissions, six-call SDK, farm-level games
13. [multi-device.md](multi-device.md) — master+subkey identity, QR pairing protocol
    - [home-hub.md](home-hub.md) — personal-axis state: the home hub list, its replication, and DM canonicalization. Designation, device registry, revocations, pairing state, the encrypted prefs blob and DM mirror-forward are built; the canonical DM inbox the clients read from, and the friend list, are still design
    - [identity-control.md](identity-control.md) — **decided 2026-12-18, not built; ships with the multi-device DMs**: a stable identity id that never changes, one master device holding a movable controller key, slaves that do everything but manage devices, the signed control chain on the home hubs (genesis, transfer, recovery), what peers verify and pin. Replaces the phrase-derived master
      - [identity-recovery-guardians.md](identity-recovery-guardians.md) — recovery by guardians verified at the home hubs: phrase, authenticator app, passkey, Wavvon friend, hub admin; threshold, waiting period, the refusal of policies one hub could complete alone
        - [identity-recovery-flow.md](identity-recovery-flow.md) — recovering at any one home hub, the announcement to the others, the wait, cancel from any hub, the all-guardians lock, two requests at once, what each hub stores, how a friend's approval travels
      - [identity-control-security.md](identity-control-security.md) — threat model (stolen phrase, slave, master; two factors together; a dishonest home hub; hidden records) and how Matrix, Signal, WhatsApp, Argent, Safe and centralized providers do it
      - [identity-control-ux.md](identity-control-ux.md) — the screens: the warning dot and triangle, the setup wizard, guardians, devices for master and slave, a recovery in progress
      - [identity-control-rollout.md](identity-control-rollout.md) — what changes in the identity crate, hub, SDKs and clients, the work in order, effort, the code that designates a home hub automatically today and must stop, and the user's answers
14. [e2e-encryption.md](e2e-encryption.md) — E2E encrypted DMs: X25519 from Ed25519 seed, static ECDH + AES-GCM, signed envelopes, Double Ratchet
    - [multi-device-dms.md](multi-device-dms.md) — **decided 2026-12-18, not built**: every linked device reads and writes every DM. A DM key per device chained to the master, a pairwise ratchet per pair of devices, a v3 envelope with the body encrypted once and a key slot per device, the sender mirror, device lifecycle
      - [multi-device-dms-plan.md](multi-device-dms-plan.md) — history transfer at pairing (a backup on the home hubs considered, not now), the per-device idle setting that detaches an unused device, voice on device keys
      - [multi-device-dms-rollout.md](multi-device-dms-rollout.md) — the upgrade (no backward compatibility: every device linked again), the work in execution order with dependencies, and how Signal, WhatsApp, Matrix, Discord and Telegram do it
    - [identity-recovery.md](identity-recovery.md) — recovery UX beyond the phrase: passphrase-wrapped `.wavvon-backup` export/import (Part 1) + per-hub recovery contacts (Part 2, vouch not auto-grant) + the rejected hub-hosted vault ([identity-vault.md](identity-vault.md) — kept as the analysis of what moving key material off-device costs, not as a plan)
    - [recovery-attestation.md](recovery-attestation.md) — completes recovery contacts: the split request/attest flow, the `recovery-attestation/v1` signed envelope, and the signature verification that makes the threshold real (shipped 2026-07-20; note which key signs — roster identity, not master)
    - [wire-format.md](wire-format.md) — canonical byte-level spec for all signed envelopes in the identity crate (multi-device + E2E DM + identity verification); test vectors for client implementors
15. [server-tags.md](server-tags.md) — self-tags (discovery keywords) + portable signed hub badges
    - [hub-certifications.md](hub-certifications.md) — anti-spam Layer 2: hub-signs-user reputation certs, portable PoW credit
      - [achievement-badges.md](achievement-badges.md) — badges as a catalogue: earned by hand, by rule (membership age, presence, chat, voice, role held) or granted by programs; levels, conditional badges (designed, not built)
      - [certified-admission.md](certified-admission.md) — certificate types, badges never admit, and admission as a fast lane: trusted hubs or specific certificate types skip the lobby, everyone else takes the usual way or is refused (designed, not built)
    - [moderation-enhancements.md](moderation-enhancements.md) — federated ban lists (signed, opt-in), content reporting queue (the auto-moderation webhook was removed)
16. [browser-client.md](browser-client.md) — second client (no Tauri), platform adapter, IndexedDB identity
17. [android-client.md](android-client.md) — **removed 2026-07-12**: the Tauri 2 Android wrapper design; no APK was ever published. Kept for the reasoning
    - [install-android.md](install-android.md) — **obsolete**: the end-user APK guide for the removed Android client
    - [client-monorepo.md](client-monorepo.md) — **shipped (2026-06-13)**: the three client repos were consolidated into the one pnpm-workspace Wavvon-client monorepo (`packages/core|ui|i18n` + `apps/*`; the planned `packages/platform` was never created); staged migration, git-subtree history preservation, CI/release/updater cutover. Hub server stays separate. See [decisions.md](decisions.md).
    - [client-parity.md](client-parity.md) — **living tracker** of feature gaps across web / desktop (web leads; the Android client was removed 2026-07-12). Both clients read hub `capabilities`.
    - [state-access-design.md](state-access-design.md) — how App.tsx and the shared components get their state: **decided 2026-09-05**, containers only — `packages/ui` stays prop-only, React Context rejected, the store deferred behind a named trigger. Read it before proposing a state library
18. [apps.md](apps.md) — a program is a client: `apps.register`, slash commands, webhook dispatch, mini-apps, hub events. Replaced the three bot documents on 2026-09-26
19. [accessibility.md](accessibility.md) — keyboard navigation, ARIA / screen-reader support, i18n strategy across desktop / web
20. [forum.md](forum.md) — forum channel type: post-list variant, posts + reply threads, `forum.posts.create`/`forum.posts.manage` permissions, full-text search; §9 alliance federation (read-through proxy, owning hub authoritative — shipped 2026-07-19)
21. [banner-channels.md](banner-channels.md) — banner channel type: full-width image rows in the hub sidebar (decorative chrome, hub-uploaded or external URL), drag-drop ordered like regular channels
22. [screen-share-sfu.md](screen-share-sfu.md) — screen share v3: WebRTC through the hub as an SFU, keyframes on demand, VP8/Opus. **In progress**, replaces the chunk relay.
23. [screen-share-webrtc.md](screen-share-webrtc.md) — screen share v2: WebRTC P2P, hub as SDP/ICE signaler, optional TURN, v1-relay fallback floor, multi-sharer. **Built, then no longer used by any client** — screen share runs over the hub relay
23. [block-mute-ignore.md](block-mute-ignore.md) — user-level block / ignore / quiet-hours (DND): personal-axis prefs-blob state, client-side filtering, server-enforced DM block
24. [discovery-v2.md](discovery-v2.md) — Wavvon-discovery enhancements: global search and the skin gallery remain; uptime tracking, farm browsing and aggregate analytics shipped and were removed 2026-08-28
25. [invite-directory.md](invite-directory.md) — **designed, not built** — listing an identity that wants to be found and invited: one signed document for a person or a program, consent by publishing, and the open question of how the invite reaches them
25. [pubkey-bound-invites.md](pubkey-bound-invites.md) — **designed, not built** — an invite that names the key it admits, and why redeeming one is the admission challenge already answered. The companion to the directory above: it makes an identity findable, this makes the invite it receives exact
25. [client-qol.md](client-qol.md) — client quality-of-life: global search, drafts, custom emojis, events, polls, thread collapse, notification grouping
26. [store-trait-design.md](store-trait-design.md) — **historical**: the `HubStore` trait and `store` crate, since removed — the hub queries PostgreSQL directly (`AppState.db` is a `PgPool`). Kept for the reasoning
27. [custom-themes.md](custom-themes.md) — **superseded by themes.md** — user-created skins over the two built-in themes (dark / light): CSS token system, .wavvonskin file format, export/import, persistence
27. [themes.md](themes.md) — **designed, not built** — themes for the official client: one package of colours, icons, background, layout and font, no code; a hub default; the directory's two theme sections
27. [language-packs.md](language-packs.md) — **built 2026-11-17** — languages a hub or a user adds without a release, on the theme mechanism; the security strings stay locked
28. [brand.md](brand.md) — motto, one-liner, logo brief and asset checklist (final logo asset still pending)

### Recent and future designs (status per entry)

- [screen-share-modal.md](screen-share-modal.md) — unified desktop screen-share picker: Tauri `list_capture_sources` command, thumbnail grid, single-modal UX replacing the current two-step OS overlay. **Partly built**: the modal and the command exist, but the chosen source is not yet used, so the OS picker still appears
- [permissions.md](permissions.md) — **built 2026-09-16**: the permission model rebuilt: `admin` deleted in favour of owner-as-property, two role-scoped axes (hub + channel) and no per-user axis, dotted permission ids, the ~40-entry catalog and what each replaces
- [nested-channels-ux.md](nested-channels-ux.md) — **built**: nested-channel UX gaps: channel permalinks (breadcrumb resolution), deep-nesting sidebar strategy (capped indent + drill-in), and channel permission overwrites (net-new file-system-style cascade — data model, resolver, routes, UI)
- [settings-redesign.md](settings-redesign.md) — **designed 2026-12-05, building**: the A2 redesign of user and hub settings, screen by screen (the images are the requirement), plus alliance roles
- [settings-ia.md](settings-ia.md) — **implemented 2026-07-20** — unified Settings information architecture + profile model: one tab structure both clients render from `packages/ui`, converging desktop off the deleted profile-pool and onto multi-account (decided 2026-07-20); unblocks the `ProfileTab` + `IdentityBackupSection` parity passes
- [future-features.md](future-features.md) — intent settled, design pending: hub-menu entries, desktop parity, visibility push (the three single-piece entries became `help wanted` issues on 2026-09-16)
- [mini-apps.md](mini-apps.md) — the sandboxed webview an app opens in a channel: scoped session token, opaque relay, hub stays dumb about games; multiplayer input runs through the app
- [mini-app-bridge.md](mini-app-bridge.md) — **designed, not built**: the one thing a frame may ask its client, `wavvon:setVoicePosition` (own user, only in voice in the mini-app's room, the room map's send path, visible to the user)
- [sdk.md](sdk.md) — **tier 1 published**: thin SDKs in TypeScript, Rust, Python, C#, Java, Go for any program that talks to a hub, a bot or a new client; mechanism, never policy; tier 1 is auth, REST generated from `openapi.yaml`, hub events, slash commands, webhooks, mini-apps; tier 2 starts with voice and E2E DMs; one shared JSON conformance suite owned by the identity crate
- [sdk-voice.md](sdk-voice.md) — **designed, not built**: a program in a voice channel (radio, proximity): the join sequence, voice E2E with a published DH key, 20 ms Opus, pacing, positions, smoke test
- [sdk-dm.md](sdk-dm.md) — **designed, not built**: E2E DMs for a program: the 1:1 (static and double-ratchet) envelopes to implement, the `wavvon-identity` functions the Rust SDK reuses, which vectors exist and which are missing
- [clients-on-sdks.md](clients-on-sdks.md) — **planned 2026-12-16**: the web client onto the TypeScript SDK and the desktop shell onto the Rust SDK; per area (login, messages, DMs, devices, home hub, voice), what each SDK still lacks and the issue that tracks it
- [stickers.md](stickers.md) — **built 2026-11-01**: admin-managed sticker packs, and a personal collection kept on the home hub as a list without the images. When you send a sticker, the hub you post on fetches a deduplicated, origin-verified copy from the hub that published it, so a reader never contacts another hub. `stickers.packs.manage`, `stickers.external` and `stickers.moderate`, plus the stored-sticker admin page with hash blocking. There is deliberately no GIF feature (see decisions.md)
    - [sticker-storage.md](sticker-storage.md) — the hub side: normalize to WebP and then hash, dedup on the exact hash, two disk budgets (packs refuse additions at their cap; chat copies evict orphans and then least-recently-used ones, so a send is never refused), and every limit a hub setting with none per member
- [attachments.md](attachments.md) — **built 2026-11-01** ([Wavvon-server#249](https://github.com/Wavvon/Wavvon-server/issues/249)): attachments leave the `messages` row for disk. One upload route and one table (the existing `POST /channels/{id}/upload`, folded), hub-computed SHA-256 with dedup, magic-byte sniffing, images re-encoded to WebP (EXIF gone) unless sent as a file, everything else (executables and SVG included) always a download under `nosniff` and a sandbox CSP, operator retention, a disk budget that expires the oldest attachments instead of refusing anyone, and the fix for encrypted-DM attachments travelling in the clear
- [alliance-member-discovery.md](alliance-member-discovery.md) — **built** (decided 2026-10-17, [Wavvon-server#36](https://github.com/Wavvon/Wavvon-server/issues/36); capability `alliance.people`): finding *people* on allied hubs — an opted-in listing served read-through by each member's own hub, two consent switches, DM via the member's designation

### Archived designs

Kept for history; superseded by recorded decisions:

- [hub-admin-panel.md](hub-admin-panel.md) — **archived**: the hub web admin panel (`/admin/panel`) was removed; the `wavvon-hub admin` CLI remains. See [decisions.md](decisions.md) ("Hub admin panel removed").
- [admin-panel-auth.md](admin-panel-auth.md) — **archived**: the Ed25519+TOTP web-panel auth design was built, then reverted along with the panel itself. See [decisions.md](decisions.md).
- [monetization.md](monetization.md) — **superseded in part**: missions, sparks, and the cosmetic catalog were removed; Wavvon operates no monetization infrastructure. See [decisions.md](decisions.md) ("Missions, sparks, and cosmetic catalog removed").

## Find by feature

Reading order is for learning the system end-to-end. This section is for
"I know what I'm looking for" lookups. A feature can span multiple docs.

### Identity & access
- **Keypair, recovery phrase, auth** — [identity.md](identity.md)
- **Identity backup & recovery contacts** — [identity-recovery.md](identity-recovery.md); **hub-hosted vault, rejected 2026-09-05** — [identity-vault.md](identity-vault.md)
- **Multi-device pairing (QR, master+subkey)** — [multi-device.md](multi-device.md)
- **Stable identity, master device, transfer, recovery by guardians (decided, not built)** — [identity-control.md](identity-control.md), [identity-recovery-guardians.md](identity-recovery-guardians.md)
- **Wire format spec (signed envelopes, byte sequences, test vectors)** — [wire-format.md](wire-format.md)
- **Roles & permissions** — [data-model.md](data-model.md), [decisions.md](decisions.md)
- **Moderation (ban / mute / timeout / kick, approval queue)** — [data-model.md](data-model.md)
- **Federated ban lists, report queue** — [moderation-enhancements.md](moderation-enhancements.md)
- **Lobby, admission challenge, onboarding survey** — [lobby-survey.md](lobby-survey.md)
- **Hub certifications (reputation certs)** — [hub-certifications.md](hub-certifications.md)
- **Block / ignore / quiet-hours (DND)** — [block-mute-ignore.md](block-mute-ignore.md); legacy per-device store in [client.md](client.md)
- **Web admin panel login (removed)** — [admin-panel-auth.md](admin-panel-auth.md) (archived; see [decisions.md](decisions.md))

### Messaging
- **Banner channels (decorative image rows in sidebar)** — [banner-channels.md](banner-channels.md)
- **Text channels & categories** — [data-model.md](data-model.md), [client.md](client.md)
- **Drag-drop channel/category reorder, nested channels** — [client.md](client.md)
- **Channel permalinks, deep-nesting sidebar, channel permission overwrites** — [nested-channels-ux.md](nested-channels-ux.md)
- **Permission model and catalog** — [permissions.md](permissions.md)
- **Markdown, code blocks, /me actions** — [client.md](client.md)
- **Reactions (local + federated)** — [data-model.md](data-model.md), [federation.md](federation.md)
- **Replies / threading** — [data-model.md](data-model.md)
- **Mentions** — [data-model.md](data-model.md)
- **Edit / delete messages** — [data-model.md](data-model.md)
- **Attachments (on disk: dedup, content checks, retention, disk budget)** — [attachments.md](attachments.md)
- **Search per channel** — [data-model.md](data-model.md)
- **Forum channels (posts + reply threads)** — [forum.md](forum.md)
- **Typing indicators (channel + DM)** — [client.md](client.md)
- **Pin / unpin channels** — [client.md](client.md)
- **Direct messages (federated outbox)** — [federation.md](federation.md), [data-model.md](data-model.md)
- **E2E encrypted DMs (1:1 only)** — [e2e-encryption.md](e2e-encryption.md); on every device (decided, not built) — [multi-device-dms.md](multi-device-dms.md)
- **Friends (local + cross-hub via stored hub URL)** — [federation.md](federation.md)

### Voice (in `voice` channels; capability `channels.voice`)
- **Opus over WebTransport, web and desktop** — [voice.md](voice.md), [voice-transport-v2.md](voice-transport-v2.md); code in Wavvon-server: `crates/hub/src/voice_wt.rs`
- **RNNoise denoise + VAD** — [voice.md](voice.md)
- **Push-to-talk** — [voice.md](voice.md)
- **Audio quality profiles (Standard / Music / Custom)** — [voice-advanced-settings.md](voice-advanced-settings.md)
- **Self-mute / self-deafen** — [voice.md](voice.md)
- **Voice participant list in sidebar** — [client.md](client.md)
- **Per-participant volume / proximity voice** — [voice-volume.md](voice-volume.md), [proximity-voice.md](proximity-voice.md)
- **Whisper (targeted voice to users/channels/lists)** — [whisper.md](whisper.md)
- **AFK channel (auto-move idle voice users)** — [afk-channel.md](afk-channel.md)
- **Video / webcam in voice channels** — [video-voice.md](video-voice.md)
- **Voice transport v3 (WebRTC data channels behind a transport port, in progress)** — [voice-transport-v3.md](voice-transport-v3.md)
- **Voice transport v2 (WebTransport + E2E, shipped 2026-08-07; transport being replaced by v3, E2E kept)** — [voice-transport-v2.md](voice-transport-v2.md)
- **Cross-hub voice in alliance channels (shipped: hub 2026-08-22, web 2026-08-29)** — [alliances.md](alliances.md)
- **Networked voice fix + voice encryption plan** (Phase 1 shipped; Phases 1.5/2 superseded by voice-transport-v2) — [voice-networking-design.md](voice-networking-design.md)
- **Screen share** — [screen-share.md](screen-share.md) (capture, UI, permissions), [screen-share-sfu.md](screen-share-sfu.md) (the transport: WebRTC through the hub), [screen-share-webrtc.md](screen-share-webrtc.md) (v2 peer-to-peer, superseded)
- **Screen share unified modal (desktop, partly built)** — [screen-share-modal.md](screen-share-modal.md)

### Federation
- **Hub-to-hub auth** — [identity.md](identity.md), [federation.md](federation.md)
- **Alliances (multi-hub groups)** — [alliances.md](alliances.md)
- **Shared channels across alliance** — [alliances.md](alliances.md)
- **Voice in alliance channels (shipped: hub 2026-08-22, web 2026-08-29)** — [alliances.md](alliances.md) "Voice in alliance channels"
- **Federated DMs (outbox model)** — [federation.md](federation.md)
- **Federated reactions on alliance reads** — [federation.md](federation.md)
- **Forum post federation across alliances** — [forum.md](forum.md) §9 (shipped 2026-07-19)
- **Certification relay inside a farm (shipped 2026-08-29)** — [hub-certifications.md](hub-certifications.md) §11
- **Farm multi-node data plane (designed, not built)** — [farm-model.md](farm-model.md) "Multi-node data plane"

### Hosting & ecosystem
- **Farm → Server → Hub deployment model** — [farm-model.md](farm-model.md), [farm-impl.md](farm-impl.md), [architecture.md](architecture.md)
- **Setting a hub up** — `wavvon-hub setup` on your own machine, or `WAVVON_TEMPLATE_FILE`/`WAVVON_TEMPLATE` on first run — [hub-operator-guide.md](hub-operator-guide.md). The web wizard that once did this is superseded ([hub-creation-wizard.md](hub-creation-wizard.md))
- **Hub discovery (search, provider listings)** — [hub-discovery.md](hub-discovery.md), [discovery-v2.md](discovery-v2.md), [invite-directory.md](invite-directory.md) (the other direction: an identity listing itself). Uptime probing was built and removed; see [decisions.md](decisions.md)
- **Server tags & portable badges** — [server-tags.md](server-tags.md); **user-configurable trust roots (designed, not built)** — same doc, Part 4
- **Hub crest: a member wears their hub's mark everywhere, and the hub card (designed, not built)** — [hub-crest.md](hub-crest.md)
- **Database abstraction layer (trait-based store; removed, historical)** — [store-trait-design.md](store-trait-design.md)
- **Apps & integrations (`apps.register`, slash commands, mini-apps, hub events)** — [apps.md](apps.md), [mini-apps.md](mini-apps.md)
- **Gaming platform** — [gaming.md](gaming.md), [apps.md](apps.md)
- **Protocol contract (REST + WebSocket)** — [`../openapi.yaml`](../openapi.yaml) (REST), [ws-protocol.md](ws-protocol.md) (full WS message reference)

### Notifications & UI
- **Three-state notifications (all / mentions / silent)** — [data-model.md](data-model.md), [client.md](client.md), [decisions.md](decisions.md)
- **Quiet hours / DND (notification downgrade)** — [block-mute-ignore.md](block-mute-ignore.md)
- **System tray + OS notifications + sound** — [client.md](client.md)
- **Window title unread count** — [client.md](client.md)
- **Read marker, new-messages divider, mark as unread** — [client-qol.md](client-qol.md)
- **Saved messages and reminders** — [client-qol.md](client-qol.md)
- **Voice messages** — [client-qol.md](client-qol.md)
- **Web Push for a closed web client** — [browser-client.md](browser-client.md)
- **Themes (dark / light)** — [client.md](client.md), [custom-themes.md](custom-themes.md)
- **Custom user skins** — [custom-themes.md](custom-themes.md)
- **Themes (colours, icons, background, layout)** — [themes.md](themes.md)
- **Quick channel switcher (Ctrl+K)** — [client.md](client.md)
- **Hub drag-drop reorder, /info preview, clear local data** — [client.md](client.md)
- **Client QoL (search, drafts, emojis, events, polls, threads)** — [client-qol.md](client-qol.md)
- **Stickers (packs, personal collection, cross-hub copies)** — [stickers.md](stickers.md); storage and limits — [sticker-storage.md](sticker-storage.md)
- **Events (RSVP, role-slot sign-ups, reminders, hub-wide, propagation, voice-move staging)** — [events.md](events.md)

### Future direction (designed, not built)
- **Anti-spam proof-of-work** — [future-features.md](future-features.md), [hub-certifications.md](hub-certifications.md)
- **Home hub list (personal-axis state, DM canonicalization)** — [home-hub.md](home-hub.md)
- **Screen share unified modal (desktop, partly built)** — [screen-share-modal.md](screen-share-modal.md)

## How to use this wiki

- **For LLMs**: each file is self-contained and small enough to read whole.
  File:line pointers (e.g. `Wavvon-server: crates/hub/src/routes/messages.rs:42`) lead to authoritative code. Don't copy code from the
  wiki — read the source.
- **For humans**: same, but you can also follow the markdown cross-links.

## How to maintain this wiki

- **Add a "why" before a "what"**. If something is obvious from the code
  (a function name, a type signature), don't repeat it here.
- **File:line pointers, not code copies**. Code rots; pointers force you
  to look at current source.
- **Update on intent change, not on code change**. If the *reason* a thing
  exists changes, update the wiki. Renaming a function? Don't bother.
- **Keep files under ~200 lines**. Split when they grow past that.
- **Mark superseded docs, don't delete them**. A removed feature keeps its
  design doc with an archived banner pointing at the decision that
  removed it.

## Related docs

- [`../ROADMAP.md`](../ROADMAP.md) — index of the issue trackers / [future-features](future-features.md) / [Ideas](https://github.com/Wavvon/Wavvon-docs/discussions/categories/ideas), plus Won't do
- [`../README.md`](../README.md) — public-facing project intro
