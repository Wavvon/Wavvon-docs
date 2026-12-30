# Apps

A program that talks to a hub is a client. That is the whole model.

It holds an Ed25519 keypair, answers the same challenge every other client
answers, carries the same session token, and is bound by the same
permissions. There is no bot account, no bot admission path, no bot
capability layer, and no way for a caller to declare itself a different kind
of thing. What used to be "a bot" is a member whose role carries
**`apps.register`**.

This replaced `bots.md`, `bot-capability-layer.md` and `bot-media.md` on
2026-09-26. The reasoning is in [decisions.md](decisions.md), "A bot is a
client like any other"; what follows is how the surface works now.

---

## 1. Getting in

Exactly like a person: `POST /auth/challenge`, sign, `POST /auth/verify`, and
on an `invite_only` hub present an invite code. A program can hold a code —
it is a string.

The one thing a program genuinely cannot do is solve the admission puzzle,
because the puzzle asks "are you a person" and the honest answer is no. A
**bound invite** closes that gap (2026-10-04, Wavvon-server#66): an invite
carrying `bound_pubkey` can be redeemed only by that key and stands in for
the challenge, because the admin who minted it already named the program.

For the same reason it also seats the program **approved** (2026-12-05,
Wavvon-server#541): a hub with `require_approval` or an enabled join
application does not queue it and does not ask it to apply, since the admin who
bound the invite to that key has already decided. A ban-evasion match is the
one hold that still applies. The hub records that the member was seated this
way (`users.bound_invite_seat`), and the mark lasts as long as the membership:
leaving, a kick or a ban clears it. Settings › Programmi adds a program exactly
like this: its public key, then a single-use invite bound to it.

There used to be a second admission path — `POST /bots` wrote a `users` row
with `is_bot = TRUE` and the caller asserted `is_bot: true` at verify to skip
the invite gate. It is gone, and so is the hole underneath it: a stranger's
pubkey could be flagged before its owner had ever arrived, and that person
then joined normally, kept the flag, and was silently excluded from DMs with
no way for them or an admin to see why.

## 2. `apps.register`

One permission, granted by a role like every other. It gates:

- `PUT /me/app/profile` — name, avatar, description, webhook URL, homepage,
  mini-app URL, an optional game descriptor and the program's `needs`; also
  open to a member seated through a bound invite (below)
- `PUT /me/app/commands` — the slash commands this identity answers
- `PUT /me/app/subscriptions` — the hub events it wants pushed
- authoring **embeds** and **game launch cards** on a message

That last one is why the permission exists at all. An embed nobody vouched
for is a forgery with a nice border, so the hub needs to know which members
speak for a program. It is not a kind of account: it is revocable by dropping
the role, visible in the roles UI, and never self-declared.

A member seated through an invite bound to its key may call `PUT /me/app/profile`
and `GET /me/app` without `apps.register`. Declaring a profile and its needs
grants nothing, and the admin who bound the invite has already named the
program, so this is what lets a program that has just arrived appear in
`GET /admin/apps` with its needs. `apps.register` is then a need like any other
("Usare i comandi /" on the Programmi page), granted with Concedi. Hubs
advertise both halves of this as `apps.boundinvite`.

`GET /me/app` reads back the caller's own registration. `GET /apps` lists
every registered app with its commands, for any member — that is what a
client's slash-command autocomplete reads, and what an app says about itself
in public needs no permission to read.

### Needs: saying what the program needs

A program can list the permissions it needs, so an admin sees what is missing
instead of guessing from 403s. The list is part of the profile:

```json
PUT /me/app/profile
{
  "name": "Meteo di bordo",
  "needs": [
    { "permission": "messages.read",  "channel_id": "<#meteo id>" },
    { "permission": "messages.send",  "channel_id": "<#meteo id>" },
    { "permission": "messages.send" },
    { "permission": "members.read" }
  ]
}
```

- Each entry is `{ permission, channel_id? }`. `permission` is an id from
  `GET /permissions`; an unknown one is a 400. `channel_id` is optional and
  allowed only on a permission whose scope is `hub_and_channel` (a hub-wide-only
  permission with a channel is a 400, as is a channel that does not exist).
- `needs` replaces the stored list. Omit it and the list stays as it was; send
  `[]` to clear it. At most 64 entries; duplicates collapse.
- It is a declaration. **Nothing is granted from it.** The only thing that
  grants is a role, as for any member (decisions.md, "A program says what it
  needs; the admin grants it in one click").
- `GET /me/app` returns `needs` back with `held` per entry, so a program
  can tell whether it has what it asked for.

An admin with `roles.manage` sees every program at `GET /admin/apps`: profile,
commands, its own role, the roles it holds, who added it, and its `needs` with
`held` per entry (does the program's role set give it that, in that channel
when one is named). From there:

- `POST /admin/apps/{pubkey}/needs/grant` with `{ permission, channel_id? }`
  grants one declared need.
- `POST /admin/apps/{pubkey}/needs/grant-all` grants every need not yet held.

The first grant creates a role named after the program and assigns it to the
program; later grants add the permission to that role, as a channel overwrite
when the entry names a channel. If a role with that name already exists, the
new one is named `<name> (<first six characters of the key>)`. The role is
an ordinary role afterwards, listed and editable in Roles. Only a declared need
can be granted, only a permission the admin holds themselves (in that channel,
for a channel entry), and the role is made beneath the admin's own rank. The
role is deleted when the program leaves, is kicked or banned, unless someone
else was given it in the meantime.

Hubs advertise this as the `apps.needs` capability; an SDK or client checks for
it before declaring or showing needs.

## 3. Slash commands

An app registers commands with `PUT /me/app/commands`; each carries a name, a
description, optional args, a scope (`channel` or `hub`), a `privileged`
flag and a cooldown.

The cooldown (`cooldown_seconds`, default 3, `0` = none) is enforced per user
per command: a repeat by the same member inside the window is refused with an
ephemeral-style message naming the seconds left, and is not delivered to the
app. Other members are unaffected. It is held in memory, so a hub restart
clears it.

When a message starts with `/`, the hub looks for a registered command with
that name and POSTs an invocation to the app's `webhook_url` (https only, 5s
timeout). The reply is inserted as a message and broadcast like any other. A
reply may be ephemeral, may carry embeds and components, and may carry a game
launch card.

Component interactions (buttons, selects) travel the same way: the hub POSTs
the interaction to the webhook of the app that authored the message, and
applies the response. The app must be able to read the channel its own
component was clicked in — the same `messages.read` check a person passes.

Both are signed by the hub key. Verify `X-Wavvon-Signature-V1` against
`X-Wavvon-Hub-Pubkey` — it covers `X-Wavvon-Timestamp` and the body
([wire-format.md](wire-format.md), "Webhook delivery") — and refuse a request
more than 300 s old. The body-only `X-Wavvon-Signature` it replaced was
removed before 1.0: an invocation carries no time of its own, so on that
signature alone a captured invocation replayed forever.

## 4. Mini-apps and the game modal

An app that declares a `mini_app_url` can be opened as an embedded view: the
client sends `app_join`, the hub mints a **scoped session token**
(`scope = 'mini_app'`, bound to one channel, four hours, no voice) and
answers `app_open`. Web promotes it to a modal; desktop opens a native
window. The hub relays opaque `mini_app_message` payloads between the app and
every client that joined the modal, and knows nothing about rosters, games or
turns.

The host must still hold `apps.register` when a client joins, re-checked per
join rather than trusted from the profile row, so losing the role stops new
sessions immediately.

Camera inside the webview stays behind an operator switch
(`WAVVON_APPS_ALLOW_CAMERA`, default off) on top of the app's own
`requires_camera` declaration.

See [mini-apps.md](mini-apps.md) for the session-scoping details and
[gaming.md](gaming.md) for why games need no SDK of their own (a game is an
app with a mini-app URL).

## 5. Hub events

`PUT /me/app/subscriptions` names the events an app wants. A `message.*`
subscription must name its channels; hub-wide it would be every conversation
at once.

Delivery is filtered by **the subscriber's own read access to the channel the
event happened in** — the same answer `GET /messages` would give them. This
replaced two mechanisms that were the permission model rewritten by hand: a
per-pubkey channel-scope table, and a capability that delivered message
events with the content stripped.

Two transports, same events:

- **WebSocket** — an app with a registered profile gets a `hub_event` push on
  its socket, and `Resume` replays the last 72 hours from the audit log.
  One envelope serves live push, replay and outgoing webhooks: `type`, `seq`,
  `event`, `hub_url`, `at`, `payload` and, when the event has them,
  `actor_pubkey`, `target_pubkey` and `channel_id` (absent, not null, when
  empty). A replayed event also carries `replayed: true`. Outgoing
  webhooks add `webhook_id` and, when cut to the size cap, `truncated: true`.
- **HTTP polling** — `GET /me/events?cursor=<seq>` for a client that holds
  no persistent socket. It reads the same audit log `Resume` does, so it
  returns the same envelopes; the client keeps the last `seq`, nothing is
  acknowledged, and a cursor older than the window is a 410 with the
  `replay_unavailable` body.

Membership events: `member.joined` fires when someone becomes a member of the
hub (hub-wide, no `channel_id`; `actor_pubkey` and `target_pubkey` are the new
member, `payload.display_name` is set when the profile already has one, which
is usually not yet at first contact) and `member.left` when a member leaves
with `DELETE /me`. Kicks and bans stay `member.kicked` / `member.banned`.
Joining and leaving a voice channel are `voice.joined` / `voice.left`, with
the `channel_id`; a moderator taking someone out of a room is `voice.kicked`
(actor, target and `channel_id`), and membership is untouched. A hub advertises `events.member.joined` in its capabilities;
on an older hub `member.joined` still meant a voice join.

What staff do is recorded too, for the activity log: `role.assigned` /
`role.unassigned` (actor, the member as target, `payload.role_id` and
`role_name`), `hub.updated` (`payload.fields`: the `PATCH /hub` fields
whose stored value actually changed, so saving a whole form unchanged records
nothing), `invite.created` (`payload.code`, `max_uses`, `expires_at`,
`grant_role_id`; a bound invite's recipient is the target) and
`message.deleted_by_moderator` (actor, the author as target, the
`channel_id`, `payload.message_id`; a report review adds `report_id`). A
ban from the report queue is `member.banned` like any other, and lifting a
ban (`DELETE /moderation/bans/{pubkey}`) is `member.unbanned` (actor, the
unbanned key as target); unbanning a key that was not banned records nothing.

An event whose payload is itself something only a permission may read is
delivered only to a subscriber holding it, checked at delivery like channel
access: `invite.created` carries a code that admits whoever holds it, so a
program or a webhook's creator receives it only with `invites.revoke`, the
permission that shows every invite.

`GET /admin/audit-log` is the same stream as an admin view, gated on
`audit.read`. `staff_only=true` narrows it to what administrators and
moderators did; the set is `STAFF_EVENT_TYPES` in the hub's
`apps/events.rs`, and an event a new staff action publishes belongs in it.
A hub advertises all of this as `moderation.pages`.

## 6. Media

An app pushes video into a channel the way a person shares a screen: the
ordinary `screen_share_start` on the WebSocket, then the stream over WebRTC
to the hub ([screen-share-sfu.md](screen-share-sfu.md)), under the same
channel-scoped `voice.join` and `voice.screen_share` as everyone else. That
needs an SDK with a WebRTC adapter, which is later SDK work. The HTTP routes
that let a program push WebM chunks with no socket (`POST /screenshare/start`,
`DELETE /screenshare/stop`, capped by `WAVVON_HTTP_VIDEO_STREAM_BUDGET`) went
with the chunk relay.

Audio works the same way — an app joins voice under the voice permissions
everyone else has. `DELETE /voice/leave` exists for a client that cannot drop
a socket to leave.

## 7. Incoming webhooks

Unchanged and unrelated: a webhook is a URL that posts into one channel, with
no identity and no session. `users.is_webhook` still exists, and a message
from one still carries an **APP** badge, because a webhook really is not a
member — nobody holds its key, since there is no key.

See [outgoing-webhooks.md](outgoing-webhooks.md) for the other direction.

## 8. What a program cannot do

Nothing special. It cannot do what its roles do not allow, and that is the
entire list. Two consequences worth stating, because they used to be
hard-coded:

- **DMs.** The guard that refused bots is gone. A client with no published DH
  key sits exactly where a person with no DH key has always sat: the
  conversation can only carry cleartext, and federates onward in the clear. A
  program that publishes a DH key and runs a ratchet is a participant like
  any other. If this should be policy rather than crypto, it belongs in the
  catalogue as a permission, not as a flag.
- **Sessions.** An app's session does not expire on a 30-day clock any more,
  because that clock was the bot token's and nothing else used it.
