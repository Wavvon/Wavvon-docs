# Hub crest: a member wears their hub's mark on every hub

**Status**: built (2026-12-04), unreleased. Wavvon-server#502 (crest routes,
#504, #505); Wavvon-clients#568 (display and choice), #569 (crest editor),
#570 (hub card), #567 (explicit save in hub settings).

A **crest** (Italian UI: *stemma*) is a small mark a hub gives its members. A
member picks one crest and it shows next to their name on every hub they are
in: in messages, in the member list, in voice rooms and on their profile. A
click opens the **hub card**, which says what that hub is and how to get in.
Discord calls the same idea a "server tag"; the word *tag* is taken here by
self-tags and badges ([server-tags.md](server-tags.md)), hence *crest*.

The canvas with every screen, before and after:
<https://claude.ai/artifact/5RBebZMXeukbF8dtf7ApbC> (page "Nell'app").

## What a crest is

- **The right to wear it is membership.** A member of hub A may wear A's
  crest; leaving, a kick or a ban takes it away with the membership
  ([decisions.md](decisions.md), "Leaving a hub ... leaves only the record
  behind").
- **Levels come from a badge.** The admin may link the crest to one badge of
  the catalogue ([achievement-badges.md](achievement-badges.md)). Each level
  of that badge gets its own crest, and the thresholds are the badge's: the
  crest has no rules of its own. With no badge linked there is one level, the
  member's.
- **Each level is drawn freely**, in one of two ways, chosen inside the
  level's *Edit* dialog:
  - **editor**: an icon (one emoji), a text of up to 10 characters, a
    background of one colour or a two-colour gradient;
  - **image**: the hub's own picture, PNG or WebP, 72 px high, at most 288 px
    wide (4:1), at most 64 KB, with alt text, which is required. Static only
    in the first version.
- **Size**: 18 px high in lists, 24 px on the profile. A crest never
  disappears and never changes shape: a long name truncates first, with the
  full name on hover. The 4:1 cap is what makes that hold in the narrowest
  column (the voice room in a 220 px channel sidebar).

## Who chooses what

| Who | Chooses | Where |
|---|---|---|
| A member | which crest to wear, or none | Settings › Profile, "Crest" block above "Badges and certificates" |
| Hub A's admin | whether A gives a crest, the badge, each level's look | Hub settings › Badges, a third tab "Crest" |
| Hub A's admin | the hub card, including the join button | Hub settings › General › Identity, edited in place |
| Hub B's admin | which other hubs' crests B shows | Hub settings › Connections, "Other hubs' crests": all / allies only / none, plus a block list |

The member's choice is personal-axis state: it lives in the prefs blob on
their home hubs, like theme and blocks, and the client applies it to every hub
it connects to. The level is never chosen: hub A decides it.

## The hub card

One component, two places:

1. **The invite landing.** Its left half today shows background, name,
   description and member count; it becomes the hub card. The steps stay on
   the right, and there is no join button (the steps are the way in).
2. **A click on a crest**, anywhere: a popover anchored to the crest, closed
   by Esc or a click outside.

It shows: banner (the invite landing background, cropped), the hub icon, name,
a verified mark, description, online and member counts, spoken languages,
self-tags, this person's crest with the whole ladder of levels, and a button
that follows the hub's way in: *Join*, *Apply to join*, *Open the hub* (already
a member), or nothing at all when the admin turns the button off (*showcase
only*: a clan that gives crests to its own and admits only people a member
brings). When the hub does not answer, the card says the crest is unverified
and keeps what was last seen.

The data comes from hub A **only when the card is opened**: scrolling a list
never contacts A.

It reads two public routes on A: `/info` (name, icon, description, landing,
languages, self-tags, how to get in) and `/crest` (the ladder, the join
button and the counts). The counts appear on `/crest` only while the hub gives
a crest, members rounded down to ten as the directory shows them: enabling a
crest is choosing to have a public card.

### Editing it

General › Identity becomes a WYSIWYG of the card. Name, description,
background, icon (the hub icon; there is no second one), spoken languages,
self-tags and the join button are all edited on the card itself. The Tags
section of General folds into it. Crest levels stay in Badges › Crest, linked
from the card, because they belong to a badge.

### Saving

Hub settings stop autosaving (clients#567): edits are a draft until the admin
presses *Save* in one shared floating notice at the bottom of the settings
pane, which appears on the first edit. The card is the hub's public face, so a
confirmation before it changes everywhere is the point.

## How hub B learns what a member wears

```
member's client ──PATCH /me {crest_hub_url: A}──▶ hub B
hub B ──GET A/crest/{master_pubkey}──▶ hub A   → { level } or 404
hub B ──GET A/crest──▶ hub A                   → name, icon, levels and their looks
hub B caches both, serves the crest with the member's profile,
      and serves A's crest images itself
```

- **Hub A is the authority on its own crest.** `GET /crest/{pubkey}` answers
  with the level a current member holds, or 404 for anyone else, the same
  facts `GET /identity/{pubkey}/certs` already makes public. No new signed
  envelope: B asks A at A's URL, and what B shows always includes A's verified
  name and address, on hover and on the card, so a look-alike hub elsewhere
  is visible as one.
- **B caches and re-checks.** The answer is kept for a TTL like the portfolio
  cache's and re-fetched after it. A 404 removes the crest: leaving A takes
  the crest off everywhere within one TTL. A failure keeps the last answer,
  marked unverified ("could not ask" is not "holds none").
- **Privacy**: B fetches and serves A's crest images, so members of B never
  contact A while reading a channel. Only opening the card does.
- **B's policy is applied when serving**: with *none*, or with A blocked, B
  stores nothing new and serves no crest; with *allies only*, only hubs in an
  alliance with B.

### In an allied channel

A member of an allied hub shows, in the member list, beside their messages and
on their card, the crest they wear on their own hub. That hub sends the look
over the link with the person's name; the hub that owns the channel applies its
own policy to it. The image stays an address on the hub the reader is connected
to: that hub fetches the bytes from its ally the first time, checks them against
the hash and keeps them, so nobody's client contacts a hub it did not choose.

## Hub API (first version)

| Route | Who | What |
|---|---|---|
| `GET /crest` | public | `{ enabled, badge_id, show_join_button, levels: [{ level, name, kind, icon, text, colors, image_url, alt }] }` |
| `GET /crest/{pubkey}` | public | `{ level }` for a current member, 404 otherwise |
| `GET /crest/image/{level}` | public | the level's image |
| `PUT /admin/crest` | `badges.manage` | the whole crest definition |
| `PATCH /me` | member | `crest_hub_url`, empty to wear none |
| `GET`/`PATCH /hub/settings` | `hub.manage` | `crest_policy` (`all` / `allies` / `none`), `crest_blocklist`, `spoken_languages` |
| `GET /crests/image/{hash}` | members | B's cached copy of another hub's crest image |

The crest a member wears comes back with their profile on B: hub URL, hub name,
level name and the look, image as B's cached URL. Capability: `hub.crest`.

## Out of scope for now

- Animated crest images.
- A crest per role, or more than one crest worn at once.
- The crest on the hub card's directory listing.

## Open questions

- Spoken languages are a new hub setting (codes, at most 5). The directory
  publish form could prefill its `language` from it.
