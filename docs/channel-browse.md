# Channel browse: shown by default, hidden until chosen

A hub decides which channels a newcomer sees on arrival; every other channel
they can read waits in **Browse channels** until they choose it there or the
onboarding survey shows it to them. A channel a member cannot read is a
different thing and stays one: that is a permission, opened by a role.

**Status: built 2026-12-12 on the hub and in both clients; SDKs to follow.** Work:
[Wavvon-server#573](https://github.com/Wavvon/Wavvon-server/issues/573),
[Wavvon-clients#737](https://github.com/Wavvon/Wavvon-clients/issues/737). Decision record: [decisions.md](decisions.md),
"Channel browse: what you see is yours, what you can read is the hub's".

---

## Two things that must not be confused

| | **Hidden** (a preference) | **Locked** (a permission) |
|---|---|---|
| Who decides | the member | the hub, through roles |
| Can they read it? | yes: showing it is one click | no, until they hold a role that grants it |
| Opened by | Browse channels, or a survey answer | a role, mapped from a survey answer |
| Where it lives | per member, on the community hub | `channel_permission_overwrites` ([permissions.md](permissions.md)) |

A hidden channel is **not private**. Anyone who can read it finds it in Browse
channels. The admin editor says so beside the switch, because an operator who
hides a staff channel believing it protected has made a leak, not a choice.
To keep someone out, deny read on a role.

## Hub side: "shown on arrival"

- `channels.default_shown BOOLEAN NOT NULL DEFAULT true`, set per channel and
  per category. Default true, so every existing hub looks exactly as it does
  today until an operator changes something.
- A channel inherits its category's value unless it sets its own (null on the
  channel = inherit; the column on a category is never null).
- Editing it needs `channels.manage`, like any other channel setting.
- `GET /channels` carries `default_shown` on each channel so the client can
  render Browse channels and the admin switch without a second call.
- Capability string: `channels.browse`. A client hides nothing and offers no
  Browse button on a hub without it.

## Member side: what is shown

Per member, the hub stores the **exceptions** to the default, not a list of
shown channels:

```
channel_visibility (user_public_key, channel_id, shown BOOLEAN, set_at, source)
  source: 'member' | 'survey'
```

A channel with no row follows `default_shown`. That makes a channel the
operator adds later behave as the operator meant: a default-shown channel
appears for everyone, an opt-in one only in Browse channels.

- A member may hide a default-shown channel too (decided 2026-12-11), so an
  announcements channel they never read can go.
- `PUT /channels/{id}/visibility { shown }` writes the member's own row;
  `DELETE` removes it (back to the default). Only for a channel the caller can
  read — no row is ever written for a channel they could not see.
- `GET /channels` gains `shown` per channel, resolved (row, else default).
  The hub still sends **every readable channel**: hiding is the client's
  rendering, so Browse channels needs no other endpoint.
- Rows for a channel are deleted with it. Rows survive a lost permission and
  apply again if it comes back: they say what the member wanted, not what
  they could read.

### Why on the community hub, not in the synced prefs blob

Pinned channels and collapsed categories ride the prefs blob on the home hub
([multi-device.md](multi-device.md)). This does not, for three reasons:

1. **The survey writes it.** A survey answer that shows channels is applied by
   the community hub at submit time; it cannot write into a blob only the
   member can decrypt.
2. **Counts are the hub's.** Unread counts and the notifications inbox are
   computed by the community hub (decisions.md, "Notifications are kept by the
   community hub…"). It can leave hidden channels out of the tab's count
   directly, instead of every client and every SDK re-filtering.
3. **Nothing new is learned.** The hub already knows which channels a member
   reads; which ones they show tells it no more.

It is an exception to the two-axis rule, argued as: which channels you follow
in a community is part of your membership there, like your roles.

## Browse channels

- A **Browse channels** button at the top of the channel list (fixed place,
  always there on a hub with `channels.browse`).
- It lists every channel grouped by category, each with a Show / Hide switch
  and its topic. A whole category can be switched at once.
- "Every channel" means every channel the member **can read**. A locked
  channel joins the list the moment a role opens it to them, shown or not by
  its own default (or by the survey answer that mapped it), and leaves it if
  the role goes.
- Channels the member **cannot read** are not in it at all, as they are not
  anywhere else today: the hub never sends them. This is a deliberate
  exception to "disabled, not hidden" (decided 2026-12-11): a locked channel
  is not an unavailable feature but something the hub keeps to those it
  opened it for, and listing it would publish its name to everyone.
- The channel the member is in stays in the sidebar until they leave it, even
  just hidden, so it does not vanish under them.
- A hidden channel is reachable from a link, a search result or a
  notification; opening it offers "Show this channel" in its header.

## The onboarding survey

A survey choice ([lobby-survey.md](lobby-survey.md), Feature 3) can now map to
**channels to show**, beside the roles it already maps to:

```
survey_choice_channels (choice_id, channel_id)
```

- **Showing is applied at once**, even when a free-text answer sends the
  submission to review: it grants nothing, so there is nothing to approve.
  Role mappings keep their current rule (multiple-choice only, the escalation
  ceiling at save time).
- Shown-by-survey rows carry `source = 'survey'`.
- A choice may map to a channel the member cannot read yet *and* to the role
  that opens it: the role is applied (or reviewed) as today, and the channel
  is shown as soon as it is readable.
- Example: "What do you play?" → *Minecraft* shows `#minecraft` and
  `#minecraft-voice`; "I want to run tournaments" maps to the role Organizer,
  which opens `#tournament-staff`.

### Answering again

Today `POST /survey/submit` answers once (409 after). A member can now answer
again from Browse channels ("Change my answers"):

- Channels: rows with `source = 'survey'` are replaced by the new answers'
  channels. A member's own choices (`source = 'member'`) are never touched.
- Roles: the hub records which roles each submission granted
  (`survey_granted_roles`). Answering again removes the ones the previous
  answers granted and the new ones do not, and adds the new ones. A role an
  admin gave by hand is never removed by the survey, even when an answer also
  maps to it.
- A resubmission with free text goes to review like the first one; until it
  is decided, the previous roles stay. A member already approved is not sent
  back to pending: pending keeps someone out of the hub entirely, so they stay
  in, and a moderator reads the new answers in the survey responses and
  changes roles by hand.

## Notifications and counts

- A hidden channel shows no unread dot and adds nothing to the hub tab's
  count; `GET /channels/unread` leaves it out of the tab total but still
  reports it, so Browse channels can mark "new activity".
- A **direct mention or a reply** to the member still reaches the
  notifications inbox and pings as today. Opening it opens the channel with
  "Show this channel" in the header.
- Role and `@everyone` mentions in a hidden channel do not ping: the member
  said they do not follow it.

## SDK

The SDKs expose what a client can do ([sdk.md](sdk.md)): `setChannelShown`,
`resetChannelShown`, `shown` / `defaultShown` on the channel type, and the
survey channel mappings in the admin surface.

## Not covered

- **Self-assignable roles** (a role a member takes with a button). Considered
  and left out on 2026-12-11: the survey is the one way a member earns a role
  by choice, so every role grant stays reachable from the survey editor or a
  moderator's action.
- **Alliance channels.** They have their own visibility
  ([alliances.md](alliances.md)) and stay always shown.
