# Permissions — Model and Catalog

**Status**: designed 2026-09-15 with the user; **built 2026-09-16** on the
hub ([Wavvon-server#40](https://github.com/Wavvon/Wavvon-server/pull/40), with
#38, #39, #43 and #44 before and after it) and in the clients (Wavvon-clients
#48, #49). The catalogue is declared once in `Wavvon-server:
crates/hub/src/permissions.rs`, which is authoritative for the list; §3 here
records why each entry exists. §0 describes the model this replaced, as it
stood on 2026-09-15 — read "today" there as "before the rebuild".

The channel overwrite cascade ([nested-channels-ux.md](nested-channels-ux.md)
§3) is the one piece that survives unchanged — this design reuses its
resolver, its tables and its rules.

---

## 0. Why this exists

Four things went wrong at once, and they are the same thing:

1. **`admin` is a wildcard that does 83 jobs.** `has()` returns true for any
   permission when the caller holds `admin`, and 83 check sites across 26
   files ask for nothing else. Delegating "look after the badges" means
   handing over bans, settings, recovery and federation.
2. **The catalog has four copies and no owner.** `ALL_PERMISSIONS` in
   `hub/src/permissions.rs` (20 strings), `ALL_PERMISSIONS` in
   `packages/ui/src/components/admin/RolesSection.tsx` (15),
   `CHANNEL_OVERWRITE_PERMISSIONS` in `packages/ui/src/utils/channelPermissions.ts`
   (18), and the strings actually consulted by the code. No two agree.
3. **The drift hides what is actually unreachable.** Six permissions the hub
   enforces are missing from the roles UI, which reads as "nobody can grant
   these" — but all six are in the overwrite list, so they are grantable per
   channel. The one genuinely unreachable grant is **hub-wide
   `create_events`**: `events.rs:552` requires the non-channel-scoped
   baseline, and only the roles UI grants that.
4. **Nothing keeps them honest.** `create_role` / `update_role` insert
   whatever string arrives into `role_permissions` with no validation, so
   `"banana"` is a storable permission. Only channel overwrites validate
   (`channel_permissions.rs:222`).

The drift produced four ghosts and one invisible gate:

| String | What it actually is |
|---|---|
| `manage_bots` | In the roles UI, absent from the entire Rust workspace. A checkbox that grants nothing. |
| `use_video` | Granted to `builtin-owner` in `migrations.rs:445`, consulted nowhere. |
| `manage_games` | Granted at bootstrap, offered as a channel overwrite, consulted nowhere. |
| `start_game` | Granted to `builtin-everyone`, offered as a channel overwrite, consulted nowhere. |
| `manage_voice` | A **real gate** (voice-zone creation, `ws/handlers/voice.rs:990`) written as a string literal, absent from every list — so no client can show it and the overwrite validator rejects it. **Server side since 2026-09-16**: catalogued, and both call sites use the constant, so validating `create_role` did not make an enforced permission ungrantable. Folded into `channels.manage` by the rebuild. |

## 1. The model

### 1.1 No wildcard. Owner is a property, not a permission.

`admin` is deleted from the catalog. "The owner can do everything regardless"
stops being a row in `role_permissions` and becomes a property of the caller:

```rust
pub fn has(&self, permission: &str) -> bool {
    self.is_owner || self.effective.contains(permission)
}
```

`is_owner` is computed from membership of `builtin-owner`. Ownership stays
that role — transfer already manipulates it, recovery already protects it, and
`roles.rs` already refuses to delete or empty it.

Two existing special cases collapse into this one:

- `fold_overwrites` no longer needs "`admin` is immune to a channel deny"
  (`permissions.rs:257`). Owner immunity lives in `has()`, above the fold.
- `channels_with_permission`'s admin shortcut becomes an `is_owner` shortcut.

**Consequence to accept deliberately**: there is no longer any way to hold
every permission except by being the owner. A "co-owner" is a role that
happens to carry the whole catalog, and it will not silently gain permissions
added later. That is the point.

### 1.2 Two axes, both role-scoped

|  | hub-wide | channel (ancestor cascade) |
|---|---|---|
| **role** | `role_permissions` | `channel_permission_overwrites` |
| **single user** | **deliberately absent** | **deliberately absent** |

Precedence is what already exists: the hub-wide baseline, then the channel's
ancestor chain folded root → target, allow beating deny within a level,
deeper levels beating shallower ones.

**Why no per-user axis** (decided 2026-09-15): it was considered and dropped.
A role with one member already expresses "this one person, here", so the axis
buys convenience rather than capability — and it buys it at the price of a
fourth place a grant can hide. The reason for dropping it was narrower than
tidiness: four resolution levels is where a permission bug stops being
visible. An escalation that lands in a per-user row is invisible to anyone
reading the roles screen, because the roles screen is not where it lives.
Two axes, both role-scoped, means every grant on the hub is reachable from
the list of roles.

### 1.3 Hierarchy stays one number

Moderating a person requires out-ranking them: `require_can_moderate`
(`routes/moderation/models.rs:48`) compares `max_priority` and refuses equal
or higher. That is kept as-is.

**Rejected**: TeamSpeak's numeric duel — a `*_power` on the actor paired with
a `*_needed_power` on the target, per action. It is two numbers per action to
express what one number per person already expresses, and the cases it buys
(out-rank someone for kicking but not for banning) are better said by holding
one permission and not the other.

### 1.4 Naming: dotted prefixes

`area.resource.qualifier` — `messages.send`, `moderation.ban.permanent`,
`banlist.sources.manage`. Matches the existing capability strings
(`voice.alliance`, `alliance.permissions`).

This is not cosmetic. The catalog is ~40 entries against today's 15, and 40
flat checkboxes is the TeamSpeak failure at smaller scale. With a prefix, the
roles UI groups by splitting the string, so the grouping cannot drift from the
catalog — there is no second list to keep in sync. Role templates
(`bootstrap.rs` already ships some) become the normal way to configure a hub;
nobody ticks 40 boxes by hand.

### 1.5 One source of truth

The server owns the catalog. Clients do not carry their own copies:

- The hub serves the catalog at `GET /permissions` — each entry with its id
  and its scope — behind the `permissions.catalogue` capability. The roles UI
  and the channel-overwrite UI both render from it, so the "which of these has
  a channel dimension" decision lives beside each id in the Rust declaration
  instead of in a TypeScript comment. `RolesSection.ALL_PERMISSIONS` survives
  only as the set of ids this client build has labels for; nothing renders
  from it.
- `create_role` / `update_role` validate against the catalog, and a channel
  overwrite is also refused when the id's scope is hub-only.
- Labels stay in the i18n catalogs keyed by id, as
  `hub.admin.roles.perm.<id>`. `templateLabels.test.ts` fails when an id has
  no label in one of the four languages, and that covers the overwrite UI too.
  A hub newer than the client can send an id with no label; the screen shows
  the raw id rather than hiding a permission that exists.
- A **derivation endpoint**, `GET /users/{pubkey}/permissions/why` — "why can
  this member do X here", answering *role Moderators, allowed on #general*,
  with sources in the order the resolver folds them. Two axes are debuggable
  by reading; they are not debuggable by guessing, and every operator question
  about permissions is this question.

### 1.6 The escalation ceiling, without which this is worse than `admin`

Deleting the wildcard makes `roles.manage` the most dangerous permission on
the hub, and before 2026-09-16 nothing bounded what it may hand out. The guard
below is built as `require_can_grant` in `permissions.rs`; this section is the
reason it is a precondition rather than hardening.

The channel-overwrite path already has the guard (`channel_permissions.rs:245`):
a caller may only *allow* permissions they themselves effectively hold on that
channel; denies are unrestricted, because removing power is safe. **The
hub-wide path has no equivalent.** `create_role` (`routes/roles.rs:89`) bounds
the new role's *priority* and nothing else, and `assign_role` bounds the
assigned role's priority — which stops nothing, since the escalation is a
role beneath your own priority carrying permissions above your own.

Masked today: `manage_roles` holders are usually admins anyway, and most of
the 15 usable strings are things a moderator already has. With `admin` gone
and ~40 named permissions, minting a role that carries
`banlist.sources.manage` and `certs.issue` at priority *yours − 1* and
assigning it to yourself is one call each. `roles.manage` becomes the wildcard
this design exists to delete.

So the same guard is required on `create_role`, `update_role` and role
assignment: the permission set a caller writes must be a subset of the one
they hold, with the owner exempt by `is_owner`. It is a precondition of the
catalogue, not a hardening pass to schedule afterwards — shipping the
catalogue without it moves the wildcard rather than removing it.

**There is a fourth door, and it is the widest** (found 2026-09-16 while
building the first three). `create_invite` with `grant_role_id`
(`routes/invites.rs`) is deferred role assignment — and it needs
`manage_channels`, **not** `manage_roles`, so it was reachable by everyone who
could invite people (since 2026-12-30 it needs `roles.manage` too). It bounded priority only, like the rest. `role_grants_admin`
already clamped uses and expiry for an invite carrying `admin`, so the
takeover shape had been seen there; but it looked for the one string this
design deletes. It is now `role_is_a_takeover_token` (`routes/invites.rs`),
which looks for `roles.manage` and for ownership instead. All four doors take
the guard — five, counting the lobby survey: answering one assigns the mapped
roles with nobody in the loop, so it takes the same ceiling.

Three consequences worth naming:

- The overwrite path's other special case, "cannot grant `admin` via a channel
  permission overwrite" (`channel_permissions.rs:238`), disappears with the
  string.
- A role can outlive the grantor's own permissions: revoking someone's
  `certs.issue` does not touch a role they already minted carrying it. The
  subset check is on write, not a standing invariant, and that is the intended
  reading — but it means demoting a delegate is two steps, not one.
- **The owner exemption was free, and had to stay free.** `has()` used to
  short-circuit on `admin`, so an owner cleared every subset check without
  anything being written for them. Deleting `admin` would have silently
  inverted that: the owner becomes a caller who holds only what
  `builtin-owner` was separately given, and cannot grant the rest. It holds
  because `has()` now short-circuits on `is_owner` instead, in the same change
  that removed the string.

## 2. Granularity rule

**One permission per resource. Split only where the acts differ in
reversibility or in blast radius — never because the verbs differ.**

Creating and deleting an emoji have the same audience; banning for an hour
and banning forever do not. The splits this rule licenses, and no others:

| Split | Why |
|---|---|
| `moderation.kick` / `ban.temporary` / `ban.permanent` | Escalating irreversibility. A kick is a door; a permanent ban is a decision. |
| `banlist.sources.manage` from the rest of the ban list | Adding a source imports a stranger's bans. The subject is not this hub's members and the authority is not this hub. |
| `certs.issue` / `certs.revoke` | A revocation invalidates trust that already left the hub. |
| `surveys.manage` / `surveys.responses.read` | The responses are personal data. Running a survey and reading who said what are different jobs. |
| `moderation.reports.read` / `moderation.reports.review` | Same shape: seeing the queue is triage, closing an item is a verdict. |
| `directory.publish` | Makes the hub publicly discoverable. Nothing un-indexes it. |
| alliance hub acts / per-alliance acts | Already designed — see [decisions.md](decisions.md), "Alliance permissions". Leaving an alliance destroys the mirrored state. |

**Owner-only, not a permission**: approving an identity recovery
(`recovery.rs` `admin_approve`) hands one person control of another person's
account. It is the single most dangerous act the hub offers and there is no
delegation of it that is worth the failure mode. Same for ownership transfer.

## 3. The catalog

`H` = grantable hub-wide. `C` = grantable as a channel overwrite. The channel
column is a subset by design: a permission gets `C` only when its object
lives in a channel. There is no channel-scoped hub administration.

### Messages

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `messages.read` | H C | `read_messages` | Reading a channel; also the visibility filter for lists and WS auto-subscribe |
| `messages.send` | H C | `send_messages` | Posting, polls, reactions |
| `messages.manage` | H C | `manage_messages`, `admin` on `delete_poll` | Deleting and editing others' messages, pinning, deleting a poll |
| `messages.masquerade` | H C | — | Posting a message under another name and avatar (bridges); the real sender stays visible |
| `messages.slowmode.bypass` | H C | — | Posting in a channel with slowmode without waiting between messages |
| `messages.mention_everyone` | H C | — | Mentioning `@everyone` and any role, mentionable or not, so that it notifies (without it both stay plain text, and only roles marked `mentionable` notify) |

### Forum

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `forum.posts.create` | H C | `create_posts` | Opening a thread, replying |
| `forum.posts.manage` | H C | `manage_posts` | Editing/deleting others' posts, lock, pin, tags |

### Channels

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `channels.manage` | H C | `manage_channels`, `manage_voice`, `admin` on `update_channel`, `set_talk_power` | Create, rename, move, delete, re-parent; voice zones; talk power |
| `channels.appearance` | H C | `manage_channel_icons` | Icons, colors, banners on a channel |
| `channels.permissions` | H C | `manage_roles` at channel level | Editing this channel's role overwrites |

`manage_voice` folds in here: a voice zone is channel configuration, not an
activity. `set_talk_power` likewise — it is a channel setting that was gated
hub-admin by accident.

### Voice

*Since written, voice became a kind of channel* ([decisions.md](decisions.md),
"Voice lives in voice channels"): `channel_type` now also includes `voice`, and
a voice join is refused anywhere but a `voice` (or `spawner`) channel
(`ws/handlers/voice.rs`). `voice.join` still decides *who* may join one; the
paragraph below is the reasoning as it stood when every channel could be
talked in.

Voice is not a kind of channel. `channel_type` is `text`, `forum`, `banner` or
`spawner` (`routes/channels.rs:218`) — every ordinary channel can be talked in.
So "who may speak here" has never been expressible except through "who may read
here", and that is the gap `voice.join` closes.

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `voice.join` | H C | — (**new gate**, see below) | Entering voice on a channel |
| `voice.screen_share` | H C | — (split from `voice.join`, 2026-11-04) | Starting a screen share, on top of `voice.join` |
| `voice.camera` | H C | — (split from `voice.join`, 2026-11-04) | Turning a camera on in voice, on top of `voice.join` |
| `voice.soundboard.use` | H C | `use_soundboard` | Playing a clip |
| `voice.soundboard.manage` | H | `manage_soundboard` | Uploading and deleting clips |
| `voice.move_members` | H C | `move_members` | Moving a participant; resolved against the **destination** channel |
| `voice.kick` | H C | — (new, 2026-12-03) | Taking a member out of one voice room without ending their membership; needs a higher role than the member |
| `voice.stage` | H C | — (new, 2026-11-27) | Pinning members to a voice room's stage for everyone in it; not a moderation power, so an event host can hold it on one room |

**`voice.join` is independent of `messages.read`** (decided 2026-09-15).
Neither implies the other, and both directions are meant to be used:

- a guild's `#raid` channel everyone sees and posts in, where only the *Raid
  Voice* role may join the call;
- a lobby anyone may talk in that carries no readable text.

Today neither is expressible. Voice admission *is* read admission
(`ws/handlers/voice.rs:127`), so the only way to keep someone out of a call is
to hide the channel, which takes the text with it.

*Requiring both was considered and rejected.* The argument for it was that a
hub-wide default grant of `voice.join` would open existing private calls on
upgrade — which is not true here: §6 drops and reseeds the overwrite table, so
there are no surviving deny rows to be opened. What independence actually
costs is that "private channel" becomes two denials rather than one. That is
the correct price, because it is two questions.

**Screen share and camera are separate grants** (2026-11-04, Wavvon-server
#277). Talking and streaming are different acts: a raid of accounts all
sharing a fake screen met no gate while `voice.join` covered both. Both are
granted to @everyone on a new hub and by a one-time step on an existing one,
so nothing changes until an admin restricts them; a hub advertises
`voice.media.permissions` so clients can hide the buttons where they are
refused.

#### The split that must not be got wrong

`channels_with_permission(READ_MESSAGES)` is called in two places today with
one meaning. Independence separates them, and conflating them afterwards is a
data leak rather than a UI bug:

| Call site | Becomes |
|---|---|
| Channel list (`routes/channels.rs:639`) | `messages.read` **OR** `voice.join` — otherwise a channel you may only talk in never reaches the client, and the permission is inert |
| WS auto-subscribe (`routes/ws/connection.rs:142`) | `messages.read` **only** — a channel you may only talk in must never be subscribed, or its messages, edits, typing and reactions arrive over the socket |

A channel that reaches the client on the second condition alone renders as
voice-only, with no text pane. The hub already has that idea: it reports such
a participant as `voice_only` (`routes/events.rs:1109`).

Individual gates move with the act, not with the channel:

| Site | Gate |
|---|---|
| `ws/handlers/voice.rs:127` — voice join | `voice.join` |
| `ws/handlers/screen.rs` — start a screen share (and the apps HTTP share) | `voice.join` **and** `voice.screen_share` |
| `ws/handlers/voice.rs` — `video_enable` | `voice.camera` (and being in the call) |
| `ws/handlers/screen.rs:32` — subscribe to a channel's events | `messages.read` |
| Message history, posts, pins, search | `messages.read` |

**A move does not consult the target's `voice.join`.** The mover holding
`voice.move_members` on the destination *is* the authorization, so the target
check at `ws/handlers/voice.rs:887` is deleted rather than converted. Asking
the target's own admission defeats the feature: a raid organizer pulls in
someone who does not hold the role yet, which is the case the move exists for.

The voice-only presence grant therefore **widens** rather than shrinks. Today
it is minted only on the event path (`ws/voice.rs:305`) while a generic
mod-tool move refuses outright; it becomes the one mechanism for "I am here
because someone with the authority put me here", minted on any move where the
target lacks `voice.join`.

The same ruling covers a move that is **queued** rather than immediate. An
event assignment ([events.md](events.md) §7.3) is authorized once, when the
organizer makes it, against the destination — `ws/handlers/voice.rs:797`
already resolves `voice.move_members` there rather than against the event's
anchor channel, so an organizer cannot assign into a room they have no
authority over. Applying it later re-checks nothing about the target. Two
things follow:

- The destination picker offers only channels where the organizer holds
  `voice.move_members`, so the refusal happens while choosing rather than at
  the event. `channels_with_permission` is that query and already exists.
- Authority is checked when the assignment is made, not when it fires, so a
  demoted organizer's queued moves still apply. Re-resolving `assigned_by`'s
  `voice.move_members` on the destination at apply time closes it — one query
  on a bounded, event-sized list.

`afk_worker.rs:92` is the exception that keeps a check, and keeps it on
`voice.join`: the hub moves an idle member with no `voice.move_members` holder
in the loop, so there is no authority to stand in for the target's own.

#### Talk power is not this, and is not the rejected numeric duel

Whether someone may *speak* once present is already a separate mechanism, and
it stays separate: `roles.talk_power` against the channel's
`min_talk_power` (`db/migrations.rs:389`, enforced at
`ws/handlers/voice.rs:277`). TeamSpeak's "talker granted" exists too under
another name — raising a hand clears the threshold (`has_raised_hand`) — but
inverted: you grant yourself and a moderator revokes, rather than asking and
being granted. See below.

**A talk grant lasts one voice session.** Leave the channel, lose it, exactly
as TeamSpeak does — a grant is permission to speak *now*, not a standing
property of the member. The mechanism to copy is in the same file: the
voice-only presence grant lives in memory, is keyed by `(pubkey, channel)`,
and is dropped in the shared teardown both an explicit leave and a socket
disconnect funnel through (`routes/ws/connection.rs:1129`). A talk grant takes
the same shape in the same block. Nothing about it belongs in the catalogue:
granting one is `moderation.mute`'s other direction, and holding one is
session state.

This is **not** the power/needed-power duel rejected in §1.3. That rejection
is about a pair of numbers *per action* standing in for a hierarchy; talk
power is one threshold for one thing, it already exists, and it works. Nobody
should delete it on the strength of that sentence.

Three things about it were wrong, and are fixed
([Wavvon-server#34](https://github.com/Wavvon/Wavvon-server/issues/34),
[#35](https://github.com/Wavvon/Wavvon-server/issues/35)):

- It gated **joining** rather than transmitting, so a member below the
  threshold could not enter and listen — and `routes/chat_models.rs` had
  documented the other verb all along. The verdict is now decided once on
  join and enforced in `voice_wt.rs`'s `relay_datagram`, beside the check
  that already drops a datagram racing ahead of session teardown. That is the
  only place audio passes the hub, and it runs per datagram, which is why the
  answer is computed in advance and parked in memory rather than asked of the
  database.
- `effective_power = user_talk_power.max(user_priority)` let role priority
  double as talk power, so raising a rank silently handed out the floor in
  every threshold channel. Only `talk_power` is read now. The owner still
  passes, as the property they already are: `builtin-owner` carries no
  `talk_power` row, so the column alone would have silenced them in their own
  channel — the same shape as `UserPermissions::has`.
- The grant was **self-service and permanent**: `raise_hand` wrote its row
  with no permission check, so any member cleared the threshold with one call
  and the refusal named the call to make. Raising a hand is now a request and
  nothing else. Answering it is `POST /channels/{id}/talk-grants/{pubkey}`,
  which wants `moderation.mute` — granting is that permission's other
  direction. A grant is the removal of an in-memory entry and nothing more,
  so it lasts one voice session: the shared teardown in `connection.rs` drops
  it on leave and on disconnect, the block the voice-only presence grant
  evaporates in, and no grant survives a restart because none was ever
  written down.

*No `voice.speak`.* Talk power governs speaking, `moderation.mute` silences an
individual, and `channels.manage` sets the threshold. A fourth way to say it
would be a permission with nothing left to gate.

### Stickers

Dedicated ids, as the soundboard has its own (stickers.md §4). Custom emoji
have `emojis.manage`; stickers have `stickers.packs.manage`. `stickers.external` is granted to
`builtin-everyone` once, by a numbered migration step, so revoking it sticks. An admin revokes it with
`PATCH /roles/builtin-everyone`, which accepts `permissions` and nothing else.

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `stickers.packs.manage` | H | — | Creating, renaming and deleting packs; adding and removing their stickers |
| `stickers.external` | H C | — | Making this hub fetch a sticker from another hub, and sending a sticker that is in no pack. This hub's own pack stickers need nothing beyond `messages.send` |
| `stickers.moderate` | H | — | The stored-sticker admin page: delete, delete and block, unblock |

Sending also needs `messages.send`. Revoked from everyone, `stickers.external`
means "our own packs only".

### Moderation

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `moderation.kick` | H | `kick_members` | Eject from the hub; the member may return |
| `moderation.mute` | H C | `mute_members` | Permanent text/voice mute, unmute, lower hand |
| `moderation.timeout` | H | `timeout_members` | Self-expiring mute |
| `moderation.ban.temporary` | H C | — (**new behavior**, see §5) | Ban with an expiry |
| `moderation.ban.permanent` | H C | `ban_members` | Ban with no expiry, unban, list |
| `moderation.reports.read` | H | `admin` | Seeing the report queue |
| `moderation.reports.review` | H | `admin` | Acting on a report |
| `moderation.settings` | H | `admin` | Moderation settings, challenge/PoW settings |

All of these keep the `max_priority` out-ranking check.

### Federated ban lists

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `banlist.read` | H | `admin` | Reading entries, sources and overrides |
| `banlist.sources.manage` | H | `admin` | Adding, editing, removing a source — importing another hub's bans |
| `banlist.overrides` | H | `admin` | Local override of an imported entry |
| `banlist.settings` | H | `admin` | Ban list settings |

### Roles and members

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `roles.manage` | H | `manage_roles` | Create, edit, delete roles and role categories; assign roles. Bounded by priority |
| `members.read` | H | `admin` on `list_members` | The member list with roles |

### Hub

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `hub.settings` | H | `admin` | Hub profile, lobby, PoW, channel depth, search reindex |
| `hub.appearance` | H | `manage_hub_icons`, `admin` on tags | Icon library, hub tags, theme |
| `emojis.manage` | H | `hub.appearance` on emojis | Add and delete custom emoji. A numbered migration step granted it to every role that held `hub.appearance`; capability `emojis.manage` |
| `hub.admission` | H | `admin` on `list_pending`/`approve_user` | The join queue and admission posture |
| `invites.create` | H | `invites.manage` | Make invites, and list one's own. An invite that gives a role also needs `roles.manage`, when it is made and when it is used |
| `invites.revoke` | H | `invites.manage` | List every invite and revoke any. Needed for one's own too |

The two were one permission, `invites.manage`, until 2026-12-30: a hub could not
let someone bring people in without letting them close every other way in. A
numbered migration step gives both to every role that held it; capability
`invites.permissions`.

### Events

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `events.create` | H C | `create_events` | Creating an event. Hub-wide events additionally require the hub-wide grant, as today |
| `events.manage` | H C | `admin` on `update_event`/`delete_event` | Editing and deleting others' events |

### Trust

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `certs.issue` | H | `admin` | Issuing a certificate, granting a cert badge |
| `certs.revoke` | H | `admin` | Revoking; listing |
| `certs.settings` | H | `admin` | Certificate requirement tier |
| `badges.manage` | H | `admin` | Badge CRUD, issue, revoke, pending accept/decline |
| `badges.programs` | H | — | A program's own badges: create, grant, revoke only those ([achievement-badges.md](achievement-badges.md)) |

### Federation and presence

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `alliances.manage` | H | `admin` | Create, accept, decline, leave — designed as `manage_alliances`, see [decisions.md](decisions.md) |
| `directory.publish` | H | `admin` | Signing for the directory, the public listing |

Per-alliance acts (invite another hub, share/unshare a channel, edit the
alliance's roles) stay on the `alliance_managers(alliance_id, role_id)` grant list from
the 2026-09-14 design, not on this catalog. Sharing a channel additionally
requires `channels.manage` on that channel.

Built 2026-09-24, with one thing the design could not name: **editing the grant
list is `roles.manage`**. The design said `admin`, written before the wildcard
went away, and `roles.manage` is what carries "hands out authority" in the
catalogue. Deliberately not `alliances.manage` and not the list itself — a
delegate who can add roles to the list can widen their own delegation. The same
escalation ceiling as direct role assignment applies: you cannot delegate an
alliance to a role at or above your own priority. Served on
`GET /alliances/{id}/managers`, edited with `PUT`/`DELETE
/alliances/{id}/managers/{role_id}`, behind the `alliance.permissions`
capability.

### Alliance roles are not in the catalogue

A visitor from an allied hub holds no role here. What they may do in a shared
channel is the base role "Alleati" plus the alliance roles their hub vouches
for, folded from that channel's overwrites for those roles
([alliances.md](alliances.md), "Alliance roles"). Only the catalogue's
channel-scoped entries may be granted to them, and never
`moderation.ban.temporary` or `moderation.ban.permanent`; the hub-scoped ones
(ban, hub kick, roles, invites, settings) are refused with 400. Moderation
acts by a visitor (delete a message, mute or kick from a room, delete a forum
post) work exactly when the channel grants the matching permission.

### Integrations

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `webhooks.incoming.manage` | H | `admin` | Incoming webhook CRUD, secret regeneration |
| `webhooks.outgoing.manage` | H | `admin` | Outgoing webhook CRUD, subscriptions, secret rotation, delivery log |
| `apps.register` | H | `admin`, `manage_roles` | Registering an app: profile, slash commands, event subscriptions, and authoring embeds and game launch cards |
| `audit.read` | H | `admin` | The hub audit log |
| `identity.recovery.approve` | H | (new) | Deciding, as the hub admin, recovery requests of identities that named this hub's admin as a guardian (`/admin/identity-recovery`) |

The three `bots.*` strings that stood here were deleted on 2026-09-26 with the
bot subsystem. Admission is the invite gate, for a program as for anyone;
what is left to gate is *speaking for a program*, which is `apps.register`.
See [apps.md](apps.md) and [decisions.md](decisions.md), "A bot is a client
like any other".

### Surveys

| Permission | Scope | Replaces | Covers |
|---|---|---|---|
| `surveys.manage` | H | `admin` | Defining the survey |
| `surveys.responses.read` | H | `admin` | Reading responses, including per-member |

**Owner only, ungrantable**: identity recovery review, ownership transfer.

## 4. Deleted

| String | Why |
|---|---|
| `admin` | Replaced by owner-as-property (§1.1) |
| `manage_bots` | Gated nothing even before the bot subsystem went; what it would have gated is now `apps.register` |
| `use_video` | Turning your own camera on is not a privilege. Stopping someone else's is moderation, and lives with mute |
| `manage_games` | Consulted nowhere. Starting an activity on a hub needs no gate |
| `start_game` | Same |

## 5. What this needs that does not exist

- ~~**A temporary ban**~~ — **done 2026-09-16**. `bans` gained `expires_at`,
  the same nullable column `mutes` already used to tell a timeout from a
  permanent mute, so no second table was needed. Which permission the route
  needs is decided by the request rather than the path: a duration asks for
  `moderation.ban.temporary`, its absence for `.permanent`.

  The part worth naming, because it is where this kind of change goes wrong:
  **an expired row is left in place** as the record of what was decided, so
  every reader has to filter on the expiry rather than trust the row exists.
  Six did — the session middleware, the cert worker, the alliance visitor
  door, the federated export, the admission helper and the list. A reader that
  forgets keeps enforcing a decision the hub has already dropped, and the
  federated export would hand another hub a ban this one no longer applies,
  with nothing to take it back.
- ~~**The `voice.join` gate itself**~~ — **done 2026-09-16**, with the
  channel-list/auto-subscribe split, the move path, and a migration backfill
  §6 does not call for: the rebuild that makes the split safe is a later
  change, so without it every already-hidden channel reopened on upgrade.
  Shipped with a `voice.permissions` capability and the client row behind it —
  the split is unusable until an operator can deny the voice half, and denying
  read alone no longer hides anything.
- ~~**The catalog endpoint and the derivation endpoint** (§1.5)~~ — **done
  2026-09-16**: `GET /permissions` and `GET /users/{pubkey}/permissions/why`.
- ~~**A capability string**~~ — **done 2026-09-16**: `permissions.catalogue`.
  Clients branch on capabilities, never on version numbers, and a client is
  multi-hub: one served by a rebuilt hub will talk to a hub still on the old
  catalogue. Against a hub without the string the roles screen offers nothing
  to tick, because the old snake_case ids share no spelling with the new ones.
- ~~**`openapi.yaml`**~~ — **done 2026-09-16**, in the same change.
- ~~**The hub-wide self-grant guard** (§1.6)~~ — **done 2026-09-16**, on all
  four doors including the invite one §1.6 had not listed. Its owner exemption
  moved from `admin` to `is_owner` in the change that deleted the string.
- ~~**Validation in `create_role` / `update_role`** (§0)~~ — **done
  2026-09-16**. It landed first, as predicted, and the first thing it caught
  was a dead permission string in the server's own test suite (`"kick"`, where
  the permission is `kick_members`). The catalogue is now generated from one
  declaration, so the constants and the validated list cannot disagree.

## 6. Migration

**Done 2026-09-16** (Wavvon-server#40). Alpha, no backward compatibility
([ROADMAP](../ROADMAP.md)). The catalog is
rebuilt rather than mapped: drop the rows in the old spelling from
`role_permissions` and `channel_permission_overwrites`, reseed
`builtin-everyone` and `builtin-owner`, and reseed the bootstrap role
templates with the new ids. The migration logs how many rows it dropped, so an
operator knows to re-grant what custom roles carried.
`builtin-everyone` carries `voice.join` among them — the whole "nothing
changes until someone denies it" property of an independent voice gate rests
on that one seeded row.
No old-to-new mapping table, and no dual-reading period.

`builtin-owner` loses its `admin` row and gains nothing in its place — its
power comes from `is_owner`.
