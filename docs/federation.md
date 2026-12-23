# Federation

Hubs are independent PostgreSQL-backed servers. Federation lets them talk
without a central authority. Two federation features ship today:

- **Federated DMs** — sender's hub → recipient's hub via an outbox
- **Alliances** — named groups of peers sharing channels (see [alliances.md](alliances.md))

## Peer auth

Every hub has its own Ed25519 keypair. Hub A authenticates to Hub B with
the same challenge-response primitive used for users
([identity.md](identity.md)), just acting as itself rather than on behalf
of a user.

Code: `Wavvon-server: crates/hub/src/federation/client.rs` (outbound),
`crates/hub/src/federation/handlers.rs` (inbound).

## Federated DMs

Mailbox model — store-and-forward, not a sync protocol.

```
User on Hub A sends DM to User on Hub B
  ↓
Hub A writes to its outbox table
  ↓
dm_worker (Wavvon-server: crates/hub/src/dm_worker.rs) picks it up
  ↓
Hub A POSTs to Hub B's federation endpoint, signed as Hub A
  ↓
Hub B verifies, stores in recipient's inbox
  ↓
Hub B pushes via WebSocket if recipient is online
```

Retry logic and failover live in the worker. The outbox survives
restarts because it's a database table.

Routes: `Wavvon-server: crates/hub/src/routes/dms/`. Models:
`crates/hub/src/routes/dm_models.rs`.

### Why outbox-style

- The recipient's hub may be offline; the sender's hub holds the message.
- It maps to a familiar mental model (email).
- It avoids the "pick a home hub" problem — the message just lives in two
  places by design.

## Federated reactions on alliance reads

When Hub B reads messages from Hub A's shared alliance channel, Hub B
gets the messages *and* their reactions in one shot.
`get_alliance_channel_messages` (Wavvon-server:
`crates/hub/src/routes/alliances/`) loads reactions for both local and remote rows by
reusing `messages::load_reactions` (made `pub(crate)` for this).

## Cross-hub friends

Friends are personal-axis state kept on each person's home hubs. A request,
an acceptance and a removal are applied on the hub the person used and queued
to the home hubs of both people through `POST /federation/friends`, retried
from the `friend_outbox` until the other hub answers, the way a DM travels
(decisions.md, "Friend requests travel between home hubs").

- The asker's hub finds the other person's home hubs in the list it holds, or
  reads their signed list from `hub_url`, a hub where they were met, or else
  from one of the asker's own other home hubs, which holds it when the two
  share it. When a `hub_url` is given and none of these holds a list for
  them, the request
  is refused (`friend_home_hubs_unknown`) rather than reported sent: nothing
  would carry it. A hub that is neither person's home hub cannot answer that
  today, for DMs too. Since Wavvon-clients#1108 a client hands its list to
  every hub it connects to, so this is left to people whose client has not
  connected there since, or who chose no home hub.
- An acceptance carries the accepting person's name and comes from one of
  their home hubs, which the requester's side keeps as their `hub_url`: a
  later removal starts from there, not from where they were first met.
  Asking again refreshes `hub_url` and the name.
- A receiving hub applies the operation only when it holds the home hub list
  of one of the two people, and only from a hub on the acting person's signed
  list that answers `/info` with the key it authenticated with.
- A row is (requester, target). The requester's side caches the target's name
  and `hub_url`; the target's side caches `requester_name` and
  `requester_hub_url`, the home hub the request came from.
- Nothing is sent when neither home hub list is known: the request waits on
  this hub, which still serves two people who share it.

Code: `Wavvon-server: crates/hub/src/routes/friends.rs`,
`crates/hub/src/friend_worker.rs`.

## Alliance push invites

`POST /federation/alliance-invite` is an **unauthenticated** federation
endpoint — by design. Trust comes from the invite token inside the
payload, which is a hub-identity signature over the alliance id, the
same primitive the pull-flow join verifies. A fake push invite at
worst clutters a target hub's pending list; accepting it triggers the
normal `POST /alliances/:id/join`, which fails for unsigned/forged
tokens. Full design in [alliances.md](alliances.md) and rationale in
[decisions.md](decisions.md).

## Profile federation (favorite hubs) — deferred

A member's favorite hubs are visible only on hubs where they're a member;
an allied hub reading their messages in a shared channel can't show them.
Federating this is **deferred** (alpha, no demand, web-only delivery) —
see [decisions.md](decisions.md). The design below is settled so it isn't
re-derived; it reuses machinery that already ships.

**Do not mint a new envelope.** `wavvon/public-hub-profile/v1`
(`PublicHubProfile` in `server/crates/identity/src/wire.rs`, spec in
[wire-format.md](wire-format.md)) already carries a master-signed list of
hubs and is stored/verified on the hub via `GET`/`PUT /profile/{pubkey}`
(`crates/hub/src/routes/profile.rs`, table `public_hub_profiles`). Today the
desktop context menu is its only consumer; the web Hubs tab uses a
separate, *unsigned* per-hub `favorite_hubs` column instead. The work is
to reconcile these, not to add a primitive.

**When picked up:**
- **Publish**: when a user saves the Hubs tab with `show_hubs = true`, the
  client re-signs a `PublicHubProfile` from the `favorite_hubs` list and
  `PUT`s it. `show_hubs = false` ⇒ publish empty / don't publish. Publication
  is the privacy gate, so the gate holds cross-hub with no reader-side
  enforcement (the signed blob simply carries no hubs).
- **Fetch**: an allied hub renders a non-member's favorites by fetching the
  owning hub's `GET /profile/{pubkey}` and calling `verify()` before trust —
  the read-through-proxy shape used for forum federation ([forum.md](forum.md) §9).
- **Staleness**: re-sign on change; consumers keep the highest `issued_at`
  and ignore older. No TTL (matches the "TTL on the profile is wrong"
  decision in [decisions.md](decisions.md)).

**Two soft spots to fix on pickup** (both in the identity crate):
- `display_name` and `avatar` are struct fields but are **not** in
  `PublicHubProfile::signing_bytes` — unauthenticated today. Either add them
  (a `v2` tag) or drop them and take name/avatar from the profile row.
- The envelope's `PublicHubEntry` has no `icon`; the Hubs tab's
  `{url, name, icon}` does. Adding `icon` is also a `v2` bump.

## What federation does **not** do

- **No global directory**. There's no DHT or seed list; the `seed` crate
  scaffold was deleted. Users connect by URL, and the optional
  Wavvon-discovery directory is opt-in ([hub-discovery.md](hub-discovery.md)).
- **No automatic peer discovery**. Alliance members are added explicitly
  via invite tokens.
- **No cross-hub user identity sync**. Your pubkey is the same; your
  membership rows on each hub are independent.
- **No membership sync between community hubs.** Multi-device is built
  ([multi-device.md](multi-device.md)), but the personal axis replicates
  only across *your* home hubs ([home-hub.md](home-hub.md)), not across the
  communities you join.

## Where to look in code

All paths below live in `Wavvon-server: crates/hub/src/`.

| Concern              | File |
|----------------------|------|
| Outbound HTTP client | `federation/client.rs` |
| Inbound handlers     | `federation/handlers.rs` |
| Module root          | `federation/mod.rs` |
| DM outbox worker     | `dm_worker.rs` |
| Alliance routes      | `routes/alliances/` |
