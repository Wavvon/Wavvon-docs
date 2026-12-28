# Allied channels are ordinary channels

> **Decided 2026-12-28, in progress** ([Wavvon-server#775](https://github.com/Wavvon/Wavvon-server/issues/775)).
> Replaces the read-on-request relay of [alliances.md](alliances.md) and
> [forum.md](forum.md) §9, and the opt-in member discovery of
> [alliance-member-discovery.md](alliance-member-discovery.md).

**The rule: to a member, a channel an allied hub shares is a channel like any
other.** Same screen, same controls, same real time, same member list. A
difference between the two is a bug, with two exceptions: when the owning hub is
down the channel shows as unreachable, and its settings are changed on the hub
that owns it.

Words used here: the **owner** is the hub the channel lives on; the **guest hub**
is an allied hub whose members use it; a **visitor** is one of those members.

## What was wrong

- The guest hub asked for the last 50 messages each time a client asked, and
  clients asked every 8 seconds. Nobody published anything between hubs.
- A visitor's message was stored with the guest *hub* as its sender and the
  person's name pasted in front of the text, so it could not be edited, deleted
  or shown with an avatar.
- Every feature had an alliance copy (`/alliances/{id}/channels/{ch}/...`) and
  its own screen. What nobody copied was missing: replies, edits, message
  reactions, typing, pins, unread counts, search, mentions, member list, screen
  share, camera.

## One copy, on the owner

A channel's content stays on its owner only. The guest hub stores none of it.
An alliance can hold any number of channels and forums, on any of its hubs.

## The link between two hubs

The guest hub opens **one WebSocket** to each allied hub, authenticated with its
hub key, and keeps it open for as long as the alliance lasts. It reconnects with
backoff. Two hubs that both share channels hold one link each way.

The owner sends:

- **the shared channels**, on connect and whenever they or their permissions
  change, with the alliance permission rows of each, so the guest hub folds a
  visitor's permissions with the same code the owner uses, and with who among
  its members the owner has banned, there or everywhere: the guest hub closes
  the channel to them at once and says why;
- **everything that happens in them**: messages, edits, deletions, reactions,
  typing, polls, events, pins, forum activity. Never an event addressed to one
  person;
- **each voice room whole**, its people and its streams, whenever it changes. The
  guest hub compares it with what it had and tells its members who came, left or
  started sharing. A room is therefore right after any lost message, and empties
  when the link drops. Who is speaking is sent only for rooms somebody on the
  guest hub has open.

The guest hub sends the members who may read each channel, with name, avatar,
alliance roles and presence, and what changes about them.

The guest hub hands each event to its members who may read the channel, over the
WebSocket they already hold, in the same envelope as an event of its own. After
a dropped link the clients are told to read the open channel again.

**Trust.** The guest hub already states which roles its members hold, so
filtering readers there gives it nothing it could not claim before. The owner
sends a channel only if some alliance role may read it.

## Requests are forwarded, not copied

A client calls its own hub at the ordinary path (`/channels/{id}/...`). When the
channel belongs to an allied hub, the guest hub checks its own mutes and rate
limits and forwards the same request to the owner, naming the alliance, the
member and the member's alliance roles. Routes whose path has no channel (polls,
events, reports) take `?channel_id=`.

On the owner a relayed call is a **channel caller**, a different type from a
signed-in member. Only handlers written for it can be reached, and it answers
permission questions from the channel's alliance rows and nothing else.

The owner accepts 600 writes a minute from one guest hub, whoever the authors:
the guest hub names them, so a limit per author alone would stop nothing.

**A member of both hubs** writes as a member. The owner refuses a relayed write
for one of its own members (403 `member_of_owning_hub`), because it would carry
their name on another hub's word; their client holds a session with the owner
already and uses the channel there. A client that knows only the guest hub (another
device, or the client a hub serves) is told by `my-permissions`
(`member_of_owner`): it shows the channel to read, everything that would write is off
with the reason, and a button opens the owning hub. The one exception is the read marker, which is
theirs: it is kept by the owner, either hub may move it, and the guest hub counts
their mentions from it, so a mention read on one hub is read on the other. In the
client a channel that two of the person's hubs show counts once in the totals.

## Who wrote it

**Moderation.** A visitor is moderated like a member, except for the kick: it
ends a membership, and they have none here, so it is refused
(`member_of_allied_hub`) and shown disabled. A ban leaves the name and picture
their hub gave, which they get back with the channel when it ends.

The sender is the person. A visitor gets a `users` row that is not a member (the
state someone who left is already in), holding the name and avatar their hub
gave, so nothing changes in how messages, reactions, votes or reads are stored.

Content written through a guest hub records that hub. "Your own message" means
the same person **through the same hub**: an allied hub cannot edit or delete
what someone wrote elsewhere. It can still attribute a new message to anyone,
which is the trust an alliance already implies; the origin hub is on the
person's card.

## Member list

One list, everyone who may read the channel, from every hub in the alliance,
grouped like any member list: online by alliance role, then offline. No grouping
by hub. Someone invisible shows as offline and is in no list of a voice room, as
for a member. While the owner hub does not answer, only the reader's own hub knows
who is online: everyone else shows as offline. A name has the color of the person's
alliance role, else the one their own hub shows.

The owner stores the people each guest hub presents (`allied_people`), so after a
restart they are listed, offline, before their hub links again, or while it is down.
The card of someone whose hub does not answer shows what the owner holds, and says
which hub is missing (`unreachable_hub`).

The "findable by allied hubs" option, the alliance's people switch and the People
panel are removed. Being in a hub makes you visible to that hub; being allowed in
a shared channel makes you visible there.

Each entry carries the person's hub and its address (`hub_url`). A private
message or a friend request to someone met there goes to that address: our own
hub holds neither their keys nor their home hub list.

## Voice, screen share, camera

A visitor's client connects to the owner directly with the signed grant
([alliances.md](alliances.md), "Voice in alliance channels"): a second relay
would only add delay. The visit also covers publishing and watching screen
shares and cameras, under the channel's permissions, and there is one per room, so
watching a share does not require joining the room or leaving another.

Screen shares go through the owner. Cameras are peer to peer, which shows each
side the other's IP address, so for everyone, visitor or not, a camera is
announced on its owner's tile and opens on a click: `video_request` asks for it
([Wavvon-clients#1202](https://github.com/Wavvon/Wavvon-clients/issues/1202)).
Whoever looks at the room without being in it sees who has a camera on, and
that opening one means joining.

A visitor whispers only to people in that room: the owner knows none of the
visitor's own channels and roles, so those targets are shown disabled. The
refusal to receive whispers is told to the owner when the visit starts. A
soundboard clip comes from the visitor's own hub and plays under the room's
`voice.soundboard.use`.

In a room that gives the floor on request a visitor holds no talk power, so they
listen, raise a hand and are given the floor like a member without it. Giving
the floor, lowering a hand, pinning to the stage and taking someone out of the
room are theirs too when the channel grants it to their alliance role.

## What goes away

The `/alliances/{id}/channels/{ch}/...` content routes, `/federation/forum`,
`/federation/polls` and `/federation/events`, the `alliance.*` capabilities that
announced them, the allied channel screen and its hook, and the 8 second timer.
No compatibility path: both hubs of an alliance need this version, announced by
the capability `alliance.channels`.

## How it is proven

Three real hubs, because a visitor must also see visitors of another hub, with
the web and desktop clients: every row of an ordinary channel, live in both
directions, with a hub killed and restarted halfway; and a person who belongs to
both hubs, whose member permissions must not follow them through the other one.
