# Future features

**On the list to build, not yet designed.** The intent is settled; the
thinking is not. An entry graduates to an **issue** once it has a design
someone could execute from.

This is the one work file left. Designed work and open bugs are issues on
[Wavvon-server](https://github.com/Wavvon/Wavvon-server/issues) and
[Wavvon-clients](https://github.com/Wavvon/Wavvon-clients/issues); ideas we
have not committed to are [Ideas
discussions](https://github.com/Wavvon/Wavvon-docs/discussions/categories/ideas).
It stays a file because most of what is below is not one piece of work — see
[decisions.md](decisions.md). Anything shipped is removed from here — see
[shipped-log.md](shipped-log.md) for history.

Three entries that were single, nameable pieces of work became `help wanted`
issues on 2026-09-16 and are no longer described here: alliance member
discovery, Android QR pairing, and passkey registration from desktop (since
closed: passkeys were removed on 2026-11-21). What
stays below is what is not one piece of work — a set of small questions, a
backlog, or project work rather than a feature.

> See also: [farm-model.md](farm-model.md) (multi-hub server layer),
> [gaming.md](gaming.md), [apps.md](apps.md),
> [alliances.md](alliances.md).

---

## Members pick any theme their hub offers

A hub keeps several themes and wears one (decisions.md, "A hub keeps several
themes, and wears one"); today a member who uses hub themes sees only the one
in use. Intent settled 2026-12-07: a member may pick any theme the hub offers.
To design: where the picker lives (the hub card, the hub menu or Settings ›
Aspetto), whether the choice is per hub and travels with the member's
preferences on the home hub, and what happens when the hub deletes the theme
a member picked.

## Private calls without a hub channel

Voice calls between people outside any hub's voice channel: one to one, or a
group. Today voice exists only inside channels. Intent settled 2026-11-20,
narrowed 2026-12-11 with the removal of group DMs
([decisions.md](decisions.md), "Direct messages are 1:1 only"): a call is
**peer to peer only, between people who are online now**. The media goes
directly between the callers (a WebRTC mesh); no hub relays it, and no hub
holds the group: it exists while the call lasts and leaves nothing behind. Two
peers who cannot connect directly cannot call each other: there is no relay
fallback through a hub. It waits on [voice-transport-v3.md](voice-transport-v3.md),
whose transport port makes it an adapter.

To design: how callers find each other and exchange the connection offer with
nothing passing through a hub, ringing and presence, the largest group a mesh
carries, and key exchange between the callers.

**On hold (2026-12-12).** The user is taking time to choose the strategy for
private calls and anything beyond 1:1 DMs; nothing here is to be designed or
built until then. One idea noted for that discussion: adding someone directly
by sharing your own code, shown as a QR code to scan ("this is my code, add
me"), the way LINE does.

## Games on the hub card

A hub shows the games its community plays on its card, each with a name and an
icon, the way other platforms show a server's game. Intent settled 2026-12-06
during the hub card review; kept apart from the card's layout work. To design:
where an icon comes from (uploaded by the admin, the recommended start, versus
an external catalogue such as IGDB or Steam, which brings API keys, a third
party contacted by clients, and other people's trademarks); whether the name
is normalised like a self-tag so the directory can list "hubs that play X";
and how many a card shows. The same catalogue would serve a member's profile, whose
row of game icons the settings redesign dropped (agreed 2026-12-06 to bring it
back here rather than as a one-off).

## Hub menu — entries the reference clients have and this one does not

The gesture and the menu are both built: the chevron beside the hub name and a
right-click on the hub header open the same list — invite people, hub settings,
create channel, a notifications submenu, hide silenced channels, mark all as
read, and remove-from-this-device — with the admin-only entries gated on
permission. They render from one component since 2026-09-05, so an entry added
here appears under both gestures and cannot drift (they already had: same
items, different order).

What is left is which entries to add at all, each its own small question rather
than a given:

- **Create category** and **create event** — both exist elsewhere in the UI;
  the question is only whether the hub menu is a second door to them.
- **Per-hub profile** — Wavvon has hub profiles already
  ([client-parity.md](client-parity.md)); this would be a shortcut into the
  editor for the hub under the cursor.
- **Show all channels** — meaningful only once there is something hiding
  channels beyond `hide_silenced`.

None of it is blocking. Adding one is now a single edit in `HubMenuItems`
rather than two that have to agree.

## Desktop parity backlog

Named custom themes and LAN discovery UX (mDNS + QR). The measured list of
controls that reach only one client lives in
`clients/scripts/parity-baseline.json`, which is the one CI enforces. The whisper gaps, the `SoundboardPlayed` chip,
`hub_updated`/`channels_updated`/`member_updated`, the duplicate
channel-appearance modal and paired-device E2E (pairing Mechanism A) all
closed 2026-08-08. Details in [client-parity.md](client-parity.md).
**Desktop-only by definition** — deferred with desktop itself, and coupled to
the Windows code-signing blocker, which is an issue on
[Wavvon-clients](https://github.com/Wavvon/Wavvon-clients/issues).

## Project visibility push

Directory listings, launch post. Needed for adoption and for
the code-signing re-application ([code-signing.md](code-signing.md)). Not a
feature and not designed as a campaign.

## A client catalogue the admin panel picks from

A hub already serves a pinned third-party web client from a URL and hash
(decisions.md, "An operator chooses the web client a hub serves, from a pinned
download"). The intent is that an operator picks one from a list instead of
pasting a hash: client authors publish builds in the directory next to their
signed `.wavvonclient` listing, the admin panel shows them, and the hub downloads
and verifies the chosen one. Open questions: whether the listing carries the
hash or an author signature over each build, and how a hub follows an author’s
releases without auto-updating to code the operator never chose. Gated on a
third-party client existing to put in it.

---

> Demand-gated tails of shipped features live in their own docs, not here:
> forum federation ([forum.md](forum.md) §9 deferred list), gaming
> ([gaming.md](gaming.md)), LAN
> federation ([lan-mode.md](lan-mode.md) §6), farm follow-ups
> ([farm-model.md](farm-model.md)).

**Game launch / lobby federation across an alliance used to sit here and does
not belong** (removed 2026-09-14). A game is an app ([apps.md](apps.md)), and
cross-hub sessions are already ruled out: a mini-app session is scoped to one
hub and one channel ([mini-apps.md](mini-apps.md)), and a game session is
single-hub first ([gaming.md](gaming.md)). Underneath that, the multiplayer
lobby does not exist single-hub either — it is `gaming.md` "What's needed"
item 2, undesigned — so federating it was a plan for the tail of something
unbuilt. (Game-bot recommendation over an alliance was filed in the old
`apps.md` §11, which went with the bot docs on 2026-09-26; it is unclaimed.)
