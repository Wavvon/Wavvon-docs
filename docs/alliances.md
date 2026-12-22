# Alliances

Alliances are Wavvon's differentiator: named groups of hubs that share
channels, reactions, and (eventually) voice and games. A hub can be in
multiple alliances; users access alliance content through their home hub
without joining every member hub separately.

**And they do not merge.** A hub allied with one community for raids and
another for a hobby shares different channels into each, and the two partners
are not allied with each other. Every alliance route therefore asks *the
caller* which alliances it is in, not just which alliance a channel is shared
into — `require_alliance_visibility` in
`hub/src/routes/alliances/models.rs`. A local caller passes by definition
(their hub is in the alliance); the question is about a **federating peer**,
because a peer token is not a relationship: any key may authenticate with
`is_hub=true` and no invite, deliberately. Until 2026-09-14 nothing asked, and
a stranger hub could list every alliance a hub was in and read the channels
shared into them (shipped log). Proved by `e2e-topology`'s `alliancesplit`
stage, which needs three real hubs to pose the question.

```
"WoW Alliance" = Hub A + Hub B
  Hub A shares #raids
  Hub B shares #guild-chat
  Users on Hub A see both. Users on Hub B see both.
```

## Tables

Defined in `hub/src/db/migrations.rs` (Wavvon-server):

- `alliances` — alliance id, name, creator, created_at. The `name` here
  is the **local label** this hub uses for the alliance; there is no
  canonical cross-hub name (see "Local labelling" below).
- `alliance_members` — alliance_id × hub_pubkey, with hub_name + hub_url
- `alliance_shared_channels` — alliance_id × channel_id (local channels
  the hub has chosen to share), plus `include_descendants BOOLEAN NOT
  NULL DEFAULT FALSE`. When true, the row shares not just that space but
  the whole tree beneath it (see "Recursive space sharing" below).
Leaving also **drops the whole local mirror** — the other hubs' rows, the
shared channels, the alliance itself — rather than only cleaning up when the
last member walks out, and `GET /alliances/{id}` answers only for an alliance
this hub is actually in.

**Leaving tells the partners** (`DELETE /federation/alliance-member`): it
removes the calling hub's own row and nothing else, so the authenticated peer
is the whole authorisation. And because both announcements are best-effort, a
hub that misses one repairs itself: listing an alliance asks the members it
knows and adds whoever they name — additions only, from hubs already in the
alliance. A peer's own call does not reconcile, which is what keeps two hubs
from asking each other about each other forever.

**An alliance of three converges because the joiner says so.** A join tells
two hubs — the joiner pulls the member list from the inviter, the inviter
records the joiner — and every hub's fan-out walks its *own* member rows. So
the joiner also announces itself to every other member it just learned about
(`POST /federation/alliance-member`), authenticated as itself and carrying the
voucher the inviter returned from the join: a signature over the alliance id
and the new member's key, domain-tagged, that each member verifies against a
hub already in its own list *and* against the key that authenticated. A
stranger cannot write itself in, and one member's voucher vouches for nobody
else. Before
this (fixed 2026-09-14) a third hub's shared channels were invisible to the
member who was there first, permanently.

- `pending_alliance_invites` — alliance_id, from_hub_pubkey, from_hub_url,
  alliance_name (as labelled by the sender), optional message, invite
  token, created_at, and the alliance's member hub names and shared-channel
  count as the sender stated them (null from a sender that predates them).
  Holds push-invite cards until the receiving admin accepts or declines.

## Where sharing is edited

Two surfaces, one row. The hub admin panel's alliance list answers *what does
this alliance carry*; the **Alliances tab in a channel's settings** answers
*who can see this channel* — every alliance this hub is in, a checkbox each,
and for a category the choice between the space alone and everything beneath
it. Both write the same `alliance_shared_channels` row.

The tab follows the permission rather than defining it. Sharing and unsharing
want **two** things (decisions.md, "Alliance permissions: one hub permission
plus a per-alliance grant list"): the right to act on this alliance —
`alliances.manage`, or a role on that alliance's own grant list — **and**
`channels.manage` on the channel, because putting a channel in front of
outsiders is a channel act as much as an alliance one. Someone trusted with
one federation link cannot expose a private channel they cannot read.

## Routes

All in `hub/src/routes/alliances/` (Wavvon-server):

| Route                                                | Who      | Purpose                              |
|------------------------------------------------------|----------|--------------------------------------|
| `POST   /alliances`                                  | `alliances.manage` | Create alliance            |
| `GET    /alliances`                                  | any auth | List alliances this hub is in        |
| `GET    /alliances/:id`                              | any auth | Details + members                    |
| `POST   /alliances/:id/invite`                       | manager of this alliance | Mint a single-use invite token, 7 days (pull) |
| `POST   /alliances/:id/push-invite`                  | manager of this alliance | Push invite directly to a target hub |
| `GET    /alliances/pending-invites`                  | `alliances.manage` | List pending push invites received |
| `POST   /alliances/pending-invites/:id/accept`       | `alliances.manage` | Accept a pending push invite |
| `DELETE /alliances/pending-invites/:id`              | `alliances.manage` | Decline a pending push invite |
| `POST   /alliances/join`                             | `alliances.manage` | Joining side: paste an invite; calls the inviter and mirrors the alliance locally |
| `POST   /alliances/:id/join`                         | peer session | Inviter side: a remote hub redeems its token (hub-to-hub) |
| `DELETE /alliances/:id/leave`                        | `alliances.manage` | Leave alliance             |
| `GET    /alliances/:id/managers`                     | manager of this alliance, or `roles.manage` | Roles on this alliance's grant list |
| `PUT    /alliances/:id/managers/:role_id`            | `roles.manage` | Add a role to the grant list     |
| `DELETE /alliances/:id/managers/:role_id`            | `roles.manage` | Remove one                       |
| `POST   /alliances/:id/channels`                     | manager **+** `channels.manage` | Share a local space: only `channel_id` and `include_descendants` (see below) |
| `GET    /alliances/:id/roles`                        | any auth | The shared role list with holder counts (see "Alliance roles") |
| `POST   /alliances/:id/roles`                        | manager of this alliance | Add an alliance role; pushed to every member hub |
| `PUT    /alliances/:id/roles/:role_id`               | manager of this alliance | Rename or recolour |
| `DELETE /alliances/:id/roles/:role_id`               | manager of this alliance | Remove (a tombstone) |
| `GET    /alliances/:id/roles/:role_id/holders`       | `members.read` or manager | This hub's members holding the role |
| `PUT    /alliances/:id/roles/:role_id/holders/:pubkey` | `roles.manage` | Give the role to one of this hub's members |
| `DELETE /alliances/:id/roles/:role_id/holders/:pubkey` | `roles.manage` | Take it away |
| `DELETE /alliances/:id/channels/:ch_id/messages/:msg_id` | member, or a visitor granted `messages.manage` | Delete (relayed to the owning hub) |
| `GET/POST /federation/alliance-roles`                | peer session | Pull / push the role list between member hubs |
| `DELETE /alliances/:id/channels/:ch_id`              | manager **+** `channels.manage` | Unshare a space |
| `GET    /alliances/:id/channels`                     | any auth | Effective shared set (local + remote)|
| `GET    /alliances/:id/channels/:ch_id/messages`     | any auth | Read messages (local or via peer)    |
| `POST   /alliances/:id/channels/:ch_id/messages`     | sender   | Post (federated to owning hub)       |
| `/alliances/:id/channels/:ch_id/posts/...`           | see code | Forum federation: posts, replies, reactions, deletes |
| `GET    /alliances/:id/uploads/:upload_id`           | public   | Stream an attachment from the member hub holding it |
| `GET    /alliances/:id/people`                       | alliance members | Member discovery ([alliance-member-discovery.md](alliance-member-discovery.md)) |
| `PUT    /alliances/:id/people-visibility`            | manager of this alliance | Alliance-level opt-in switch for member discovery |
| `POST   /alliances/:id/voice-grant`                  | see Voice | Mint a cross-hub voice grant (see Voice below) |

Code (`server.rs` route table) is authoritative; this table is the map.

## Join flow

```
Hub A creates alliance        →  alliance_id (local)
Hub A: POST .../invite        →  single-use invite token
Hub A → Hub B (out of band: paste link, etc.)
Hub B: POST .../join          →  authenticates to Hub A,
                                  Hub A verifies invite,
                                  both hubs persist membership
```

Out-of-band delivery is intentional — it's the same trust model as
sharing a server invite link in any community tool.

## Push invite flow (additive)

The pull flow above stays. Push invites are useful when the inviting
admin already knows the target hub's URL.

```
Hub A admin: Settings → Alliances → pick alliance → Invite tab
             "Send invite directly" — enters Hub B's URL + optional note
Hub A: POST /alliances/:id/push-invite { target_url, message? }
Hub A → Hub B: POST /federation/alliance-invite
               { alliance_id, alliance_name (Hub A's local label),
                 from_hub_url, from_hub_name, message?,
                 invite_token (Hub A-minted),
                 member_hub_names, shared_channel_count }
Hub B: row in pending_alliance_invites; admins see card in
       Settings → Alliance invites (Accept / Decline)
Accept → same POST /alliances/:id/join as the pull flow,
         reusing the stored invite_token
Decline → DELETE /alliances/pending-invites/:id; row deleted, no callback
```

The receiving hub **polls `/alliances/pending-invites` on mount** of
the Alliance invites tab — no WebSocket push for this. The volume
(admin-to-admin, rare) doesn't justify a new realtime channel.

The invite card names the alliance's members and counts its shared channels
("con Tavola Rotonda e Vento Freddo · 2 canali condivisi"). Hub B is not a
member yet, so it cannot ask `GET /alliances/{id}` — every alliance route
refuses a peer outside the alliance. Hub A states both in the invite instead,
computed when it is sent: the count walks every member's shared set over
federation, the same reads `GET /alliances/{id}/channels` does, categories not
counted. That makes them a snapshot, like `alliance_name` already was, and
the invite token bounds its age at seven days. Fetching them from Hub A at
read time would stay fresh, but it needs a new federation route that admits
a non-member on the strength of an unspent token, and one round trip per
card on every page load. Capability `links.names`; `GET /alliances` also
carries `member_hub_names` (its members other than this hub), but not the
count, which would be one federation fan-out per alliance per list.

### Federation endpoint trust

`POST /federation/alliance-invite` takes a federation (peer hub) token, and
`from_hub_public_key` must be the hub that authenticated; a sender may have
five cards pending at a time. Any hub can obtain such a token, so the trust
that matters comes from the **invite token** inside the payload, an invite
Hub A minted and stored (the same single-use, seven-day row as the pull
flow): accepting a card triggers the normal join path, and the join only
succeeds if Hub A finds the token unspent. A fake push invite at worst
clutters the pending list; it cannot create membership. The names and the
count on a card are the sender's word, shown, never acted on.

Invite tokens were a bare signature over the alliance id until 2026-10-16:
deterministic, so one token per alliance, valid forever, impossible to revoke,
and forwarded to every member in the join announcements. The join endpoint
took no session and recorded whatever key the joiner's `/info` reported.
Now the token is a stored row and the join needs the joiner's peer session
(Wavvon-server#131).

### Local labelling

The `alliance_name` shipped in the push payload is **Hub A's local
label** for the alliance. Hub B may store its own label after accept
and is never forced to adopt Hub A's. This matches the sovereignty
rule already implicit in the schema (`alliances.name` is per-hub) and
keeps the design symmetric with the pull flow, where Hub B picks the
name it stores at join time.

## Reading remote alliance messages

When Hub B fetches messages for an alliance channel that's owned by Hub A,
Hub B's `get_alliance_channel_messages` calls Hub A's federation endpoint
and caches results. For local channels, it loads from PostgreSQL directly.
**Reactions are loaded in both branches** via
`messages::load_reactions` (the helper was made `pub(crate)` for this).

## Recursive space sharing

Sharing extends beyond text/forum leaves: **any space type** is
shareable, and sharing a container shares the tree beneath it. "Space"
is the same nested unit as in
[nested-channels-ux.md](nested-channels-ux.md): banner / channel /
category / forum, and spaces nest.

**Sharing.** `POST /alliances/:id/channels` accepts an optional
`include_descendants` (defaults false). Clients send `true` when
sharing a category, so the whole subtree comes along. Sharing a single
leaf leaves it false.

**Effective set (computed at read time).** The effective shared set is
`explicit shares ∪ all descendants of include_descendants shares`,
resolved on each `GET` via a recursive CTE, depth-guarded at 32. This
gives **live semantics**:

- a sub-channel created after a category was shared is automatically
  shared;
- unsharing the root removes the whole subtree;
- a channel moved out of a shared category stops being shared.

No per-descendant rows are materialized — see
[decisions.md](decisions.md) (2026-07-05).

**Response shape.** `GET /alliances/:id/channels` entries gain:

- `channel_type` — `"text"` | `"voice"` | `"forum"` | `"banner"` | `"spawner"`;
- `parent_id` — null unless the parent is **itself in the shared set**,
  so entries always form well-rooted trees;
- `is_category` — whether the entry is a container.

Old peers omit these fields; responses parse via serde defaults
(`channel_type` `"text"`, `parent_id` null, `is_category` false), so
the change is wire-compatible with un-upgraded alliance members.

**Message endpoints** resolve against the effective set (descendants
included). `POST` to a banner / category / spawner returns **400**;
`GET` on those returns an empty list.

**Client.** The web client (Wavvon-web) renders the shared tree in the
sidebar — categories as non-clickable folders, text/forum clickable,
banner/spawner dimmed — and now wires alliance channel open/post
(previously stubbed).

## Voice in alliance channels

**Status**: **shipped** — hub side 2026-08-22, web client 2026-08-29. Web
client + hub only; no desktop work, since both clients speak the same
WebTransport voice stack ([voice-transport-v2.md](voice-transport-v2.md),
shipped 2026-08-07). What is still deferred is listed at the end.

Two things below were wrong, and both were found by the tests rather than by
re-reading, so they are corrected in place with the reason kept:

- **The visitor's session cannot live in `sessions`.** That table has
  `public_key REFERENCES users(public_key)`, so a row for someone with no
  `users` row is impossible, and the additive-only migration rule rightly
  forbids dropping the constraint. The visit *is* the session — see the table
  below.
- **`voice_key_request` is not a client message.** It is `WsServerMessage`:
  the hub asks a sender to re-offer, and the client answers with another
  `voice_key_offer`. It is out of the WS allowlist.

> **Maintenance note**: this section pushes the file past the wiki's ~200-line
> budget. Split it out to `alliance-voice.md` (and relink from
> [README.md](README.md) and [voice.md](voice.md)) on the next edit that
> touches it.

### Decision — the owning hub's relay *is* the room; visitors dial it directly

A member of Hub B who joins voice in an alliance channel owned by Hub A
gets a **short-lived, voice-scoped session on Hub A** and talks to Hub
A's relay directly. One room, on one hub, one sender-id space, one E2E
key fan-out. Hub B's only job is to sign a grant saying "this pubkey is
my member and this channel is shared with us."

Same stance as alliance messages and forum federation — owning hub
authoritative ([forum.md](forum.md) §9). Voice is the one surface where
the client can skip the middle hop entirely, because it already dials a
hub's voice endpoint directly rather than through any proxy; that same
property is why the farm never proxies voice
([farm-impl.md](farm-impl.md)).

Note this **contradicts the old "needs a relay redesign" claim** this
section used to carry: nothing in the relay changes.

### Alternatives considered

- **Relay-to-relay mesh** — Hub B forwards its participants' datagrams
  into Hub A's room and mirrors the roster back. Rejected: `sender_id`
  is a per-channel u16 allocated locally, so two hubs collide; it needs
  a virtual-participant lifecycle in `voice_channels`, hub-to-hub
  relaying of `voice_key_offer` bundles, and a third failure domain
  (mid-hub down, both endpoints up). It buys one thing — the client
  keeps a single hub connection — and the web client is already
  multi-hub, so that is worth nothing.
- **Merge rooms across every member hub** — rejected on the same ground
  forum federation rejected replication: no authoritative copy means
  roster reconciliation and split-brain, for a surface where "one room
  on one server" is simply correct.

### Tradeoff

**Availability for simplicity.** Hub A offline ⇒ its shared voice
channel is unjoinable, exactly as its shared text channel already is. In
exchange: no change to the relay, the sender-id allocator, the E2E
construction, or the datagram format — so **no
[wire-format.md](wire-format.md) entry and no three-way identity-crate
mirror.** Second cost, named: a visitor's IP reaches Hub A. Disclosed in
the join affordance.

### The grant

An Ed25519-signed assertion by the origin hub, `{payload, signature}` —
the same primitive as the alliance invite token and hub badges
([server-tags.md](server-tags.md)), deliberately **not** a new
identity-crate envelope: only the two hubs and the client ever read it,
and no client must reproduce it byte-for-byte.

```
AllianceVoiceGrant {
  alliance_id, owner_hub_pubkey, channel_id,
  subject_pubkey,                       // visitor's canonical (master) pubkey
  origin_hub_pubkey, origin_hub_url,
  display_name,                         // roster only; hub-vouched
  issued_at, expires_at                 // issued_at + 300
}
```

Five minutes. A ticket to open one session, not a membership.

The origin signs `"wavvon/alliance-voice-grant/v1\0" || payload_json`, so the
grant can neither pass for anything else the hub key signs nor be forged from
one (Wavvon-server#111; layout and vector in
[wire-format.md](wire-format.md), "Alliance voice grant"). The owner still
accepts an untagged grant from a hub that predates the tag; that goes at a
major.

### Routes

**Origin hub — mint.** `POST /alliances/:id/voice-grant` body
`{ channel_id }`, in `hub/src/routes/alliances/voice.rs` (new,
Wavvon-server). Gates: caller is a member in good standing (not banned,
not muted, approved — the only local permission that means anything
about a remote channel); `channel_id` is in the alliance's **effective
shared set** via the existing resolver in
`hub/src/routes/alliances/channels.rs`, so `include_descendants` and the
depth-32 guard apply unchanged; entry `channel_type == "text"` else
`400 not_a_voice_space`; entry is remote, else `409 channel_is_local`
(use plain `voice_join`). Per-caller rate limit mirroring the
`badge_offer` limiter in `hub/src/federation/handlers.rs`.

**Owning hub — admit.** `POST /auth/verify`
(`hub/src/auth/handlers.rs`) gains one optional field,
`alliance_voice_grant`. When present and the pubkey is not already a
member, Hub A verifies: signature against `origin_hub_pubkey`;
`owner_hub_pubkey` is this hub; `origin_hub_pubkey` is in
`alliance_members` and `channel_id` is in **Hub A's own** shared set for
that alliance (Hub A re-resolves — it never trusts B's view); not
expired; `subject_pubkey` equals the pubkey the challenge-response just
authenticated through `resolve_canonical_identity`; subject not banned
locally and not on a `block`-policy federated ban source.

The visitor's **identity is proven to Hub A by its own signature**, not
vouched by Hub B. Only `display_name` is hub-vouched.

On success Hub A issues a session with `scope = "alliance_voice"` and
**creates no `users` row** — no roles, no approval-queue entry, nothing
in `/users`. Visitor state is one additive table in
`hub/src/db/migrations.rs`:

```
alliance_voice_visitors(
  subject_pubkey PK, token UNIQUE, origin_hub_pubkey, origin_hub_url,
  display_name, channel_id, admitted_at, expires_at)
```

**The `token` is the point, not an extra.** A visitor holds no `sessions` row
at all, because `sessions.public_key` references `users` and a visitor has no
user row by design. Putting the bearer token here instead leaves `sessions`
meaning exactly what it always meant, and makes "a visitor is not a member"
structural rather than something a loosened join has to keep remembering. Both
auth paths — the HTTP extractor and `validate_ws_token` — try `sessions` first
and fall back to this table, in that order, so a member who also holds a visit
somewhere never loses their member session to the fallback.

Swept by the existing retention worker; `expires_at` also bounds the token,
so a late sweep cannot extend a visit.

### Scope enforcement — allowlist, not denylist

`hub/src/auth/middleware.rs` already carries `member` / `lobby`;
`alliance_voice` is a third value. It is an **allowlist** because a
denylist grows a hole every time a route is added. Reachable: `GET
/info` (capabilities, which name `voice.webrtc`), `POST /ws/ticket` (a browser
opens its socket with a one-time ticket rather than the token in the URL;
the ticket stands for the same token and the socket confines it the same
way) and the WS. A visitor's
E2E key needs no route: its device record rides inside `voice_join`.
Everything else → `403 alliance_voice_scope`.

On the WS only `voice_join`, `voice_leave`, `voice_speaking`,
`voice_key_offer` and `ping` are handled (`voice_key_request` is
server→client, see the status note above); every
other variant is dropped **with a log line**, not an `Other => {}`
no-op — the silent-fallthrough bug class `Wavvon-server`'s CLAUDE.md
names. `voice_join` is additionally checked against
`alliance_voice_visitors.channel_id`, so a visitor admitted for one
shared channel cannot join another.

### What does not change

`hub/src/voice_wt.rs`, `voice_channels`, `voice_sender_ids`,
`voice_next_sender_id`, `voice_pending_binds`, `voice_relay_active` —
untouched; a visitor is an ordinary pubkey in Hub A's maps. E2E sender
keys fan out over Hub A's WS to Hub A's participants, visitors included,
wrapped between device DM keys, the visitor's **sent inline in its own
`voice_join`** as a signed `DeviceKeyRecord` that the hub checks and hands to
the room — no hub asserts a key for anyone, and nothing is published on Hub A. The datagram format is unchanged.

"One voice session per identity" ([decisions.md](decisions.md),
2026-08-21) holds *per hub*, so the hub will happily let a user hold a
local room on B and the visited room on A at once. That is correct — two
hubs — but the client must not, or the mic is live in two places.

### Web client

`clients/apps/web` plus the shared surface in `clients/packages/ui`.

- **Capability gate**, and one correction to the original plan: the
  affordance is gated on **our own** hub advertising `voice.alliance`,
  not the owner's. Our hub has to sign the grant, and we know its
  capabilities for free; the owner's half is checked when the grant is
  redeemed, and a hub that does not do alliance voice is refused before
  any signature of ours is sent. Gating on the owner at render time
  would mean asking every allied hub for `/info` on every load, for a
  button almost nobody presses.
- **Join**: the voice affordance on an alliance channel row calls
  `handleAllianceVoiceJoin(allianceId, channelId, confirm)` — `POST
  /alliances/:id/voice-grant` on the current hub, then `/auth/challenge`
  + `/auth/verify` (carrying the grant) on the returned
  `owner_hub_url`, then a WS to the owner, then `voice_join`, then
  `VoiceSession` with the returned `voice_token`, whose WebRTC offer goes
  over that same visitor socket (voice-transport-v3.md).
  `VoiceSession` (`clients/apps/web/src/platform/voice.ts`) needs nothing
  visit-specific. The visitor session is deliberately **not** in the hub
  session map: it is not a hub the user joined, and everything walking
  `allSessions()` (hub list, restore, DM delivery, account switch) would
  be wrong about it.
- **One live session**: the join tears down any existing voice session,
  local or remote, first. The structural change this needed is that the
  socket owning the room is now a **parameter** through join, leave,
  watch, key offers and speaking, rather than implicitly the active
  hub's — leaving a room on the wrong socket is how a ghost is left in
  someone else's roster.
- **Roster**: visitors render `name · HubName` from `visiting_from` on
  the participant payload, muted rather than badged — the name is
  hub-asserted, so it must never read as a verified marker. The hub
  resolves it in `voice_identity`, which answers from `users` for a
  member and from `alliance_voice_visitors` (joined to the vouching
  hub's name) for everyone else.
- **Disclosure**: the join confirmation names the address being dialed,
  before anything is minted.
- If the user is already a full member of Hub A, the hub answers
  `/auth/verify` with their normal member session and ignores the grant
  entirely — the client needs no branch for it.

### Moderation

- **Owner sovereign**: Hub A can force-leave and ban a visitor; the ban
  is re-checked at every grant redemption. Whether visitors may join a
  room at all is the `voice.join` permission of "Alleati" and the
  alliance roles on that channel (see "Alliance roles"); it replaced the
  per-share `voice_remote_join` column, and a room is closed to allies by
  denying it there, also on a descendant of a recursively shared category.
- **Origin hub** can stop minting for its own members. It cannot evict
  an admitted visitor from Hub A's room; the 5-minute grant TTL and the
  session expiry bound that. Cross-hub push revocation is the
  coordination cost this design refuses to pay.
- **Visitor moderation is whatever the channel grants.** The visitor scope
  reaches only `voice-kick` and the channel `voice-mutes` routes, in the
  one room admitted to, and the handler asks the visit's own record for
  what that channel grants its roles. Ban and hub kick are never
  grantable.

### Threat-model deltas

Over [threat-model.md](threat-model.md): an allied hub becomes an
**admission path into your voice rooms** — contained by
the `voice.join` grant, the mint limiter on the origin, a per-origin-hub
redemption limiter on the owner, unsharing, or leaving the alliance.
**Display-name spoofing** is advisory only and must never feed anything
assuming a proven name — in particular it never touches
`cert_issuances` ([hub-certifications.md](hub-certifications.md)).
**Not a membership escalation**: no `users` row, no roles, no message
read access.

### Deferred

Whisper *lists* defined on the origin hub (whispering a visitor already
works — targets resolve on Hub A). Screen share
([screen-share-webrtc.md](screen-share-webrtc.md)), soundboard and video
([video-voice.md](video-voice.md)) in a visited room — each needs its
own allowlist entries; additive later.

**A visit has never carried audio in a test.** The topology harness proves
admission across two real hubs — grant, redemption, confinement, policy — and
stops at the relay URL, exactly as the local suites do. Two clients on a real
network remains the only thing that proves a visitor is audible.

## Alliance roles

Decision: [decisions.md](decisions.md), "Alliance roles: names shared, holders
vouched by their hub, powers set by the channel's owner". Three owners, kept
apart:

- **The names belong to the alliance.** `alliance_roles(id, alliance_id, name,
  colour, updated_at, deleted)` is one list per alliance, replicated to every
  member hub. Whoever manages the alliance on *any* member hub (`alliances.manage`
  or the alliance's grant list) adds, renames and removes; the hub pushes the
  entry to every member (`POST /federation/alliance-roles`). Last write wins by
  `updated_at`; a removal is a tombstone, so a hub that missed it cannot bring
  the role back, and a hub that was down catches up by pulling
  (`GET /federation/alliance-roles`) at join and whenever a local caller reads
  the list. A role id already used by another alliance is ignored, and a hub
  outside the alliance cannot push. Names are unique within the alliance, and
  **Alleati**, the base role every visitor holds, is not a row: its id is
  `alleati-{alliance_id}`, it cannot be renamed, removed or assigned.
- **Who holds a role is the holder's home hub's word.** `alliance_role_holders`
  lists this hub's own members only (`roles.manage` to edit); a partner's
  holders are never listed, only counted (`holders_total` on the list). When the
  hub speaks for a member to an allied hub it states the roles the member holds:
  in the voice grant as `alliance_role_ids` (signed with the rest of the payload,
  omitted when empty so a grant stating none is byte-identical to the old one),
  and on relayed calls (messages, forum, deletes) as `X-Wavvon-Alliance` and
  `X-Wavvon-Alliance-Roles` headers, which ride the hub's own authenticated
  session. The owning hub ignores any id its copy of the list does not hold.
  The same calls name the member in `X-Wavvon-Alliance-Member`; the owning
  hub answers `me` on forum reactions for that key, since a proxied reaction
  is recorded under the member, never under the relaying hub.
  Ending a membership removes the holder rows.
- **What a role may do is set by the channel's owner**, in
  `channel_alliance_overwrites`, through the same `PUT /channels/:id/permissions/:role_id`
  as a local role (the id may be an alliance role id or `alleati-{alliance_id}`).
  Any channel-scoped permission may be granted, moderation included; a
  hub-scoped permission, and the two ban permissions, are refused with 400. A
  visitor's effective permissions in a shared channel are the fold of those rows
  over the channel's ancestors for "Alleati" plus the vouched roles, from an empty
  baseline: `@everyone` never enters, so changing it no longer reaches visitors.

The per-share `voice_remote_join` and `forum_remote_write` columns are gone.
Their meaning is now `voice.join` (joining a room), `forum.posts.create` (a new
post), `messages.send` (a reply or reaction, as at home) and `messages.read`
(reading) on the roles. Migration step 31 translated each share into overwrites
on "Alleati" and dropped the columns. A newly shared channel is given
`messages.read`, `messages.send` and `voice.join` for "Alleati" once, which is
what the old defaults allowed, and a channel that already has alliance
permissions keeps them. `events.create` (step 60) and `stickers.external`
(step 61, so a visitor can send their own hub's stickers) joined those
defaults later, each granted wherever a share already allowed `messages.send`. An audit entry by a visitor records the hub they came
from (`origin_hub_pubkey`). Capability: `alliance.roles`.

A read the roles do not allow is refused by the owning hub with **403
`alliance_read_not_granted`** (messages, the forum post list and a post with
its replies), the read-side sibling of the voice grant's
`voice_join_not_granted`. The visitor's own hub relays every 4xx the owning hub
answers unchanged, reads and writes alike; only a peer it cannot reach, or one
that answers something unreadable, becomes a 502. Until 2026-12 the read
relays parsed the body before looking at the status, so this refusal reached
the visitor as "Invalid messages response" over an empty channel, which looked
like a broken partner.

## What's not done

- ~~Member discovery beyond invite tokens~~ — built
  (`routes/alliances/people.rs`); see
  [alliance-member-discovery.md](alliance-member-discovery.md).

**Game launch/lobby federation across an alliance** used to be listed here as
not-done, which read as a plan. It is a **refusal**, not a backlog entry: a
mini-app session is scoped to one hub and one channel
([mini-apps.md](mini-apps.md)), and the multiplayer lobby it would federate is
itself undesigned ([gaming.md](gaming.md), "What's needed" item 2). The
game-bot *recommendation* idea lived in the bot docs replaced by
[apps.md](apps.md) on 2026-09-26 and is unclaimed.

(Forum post/reply/reaction federation over alliance-shared channels
**shipped 2026-07-19** — [forum.md](forum.md) §9. This section used to
list it as not done.)

See [ROADMAP](../ROADMAP.md) and [future-features.md](future-features.md).
