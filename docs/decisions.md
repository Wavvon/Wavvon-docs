# Design Decisions

Why Wavvon is shaped the way it is. Each entry: the decision, the
alternative we considered, and why we chose this. New decisions go at
the top. This file holds the most recent entries; older ones are
relocated verbatim to [decisions-archive.md](decisions-archive.md)
so this file stays small enough to read whole.

## Recovery with one guardian, and warnings instead of refusals

**Decision** (2026-12-29, the user): one guardian is enough to set up recovery,
and guardians that one home hub could complete by itself are allowed with a
warning. A recovery locks against its cancel only with two or more guardians that
no single hub could all prove. Setup offers a simple way first (one guardian,
passkey recommended, three days of wait) and today's steps for who wants more.

**Alternatives.** Keeping the refusals: members of a real hub gave up, and
someone with no recovery at all is worse off than someone with one guardian. The
hub operator resetting an identity by email: a hub would then hold what can
reconstitute its members.

**Tradeoff.** The operator of a hub that can prove every guardian can take the
identity if the owner does not cancel during the wait. Whoever steals the master
device, unlocked, can cancel such a recovery again and again. Both are said on
the setup screen. Hubs on an older version refuse these policies.

**Outcome.** Wavvon-server#782, Wavvon-clients#1239. Changes "Identity control: a
stable id, one master device, recovery by guardians" below.

## Creating an invite and revoking one are two permissions

**Decision** (2026-12-29, the user): `invites.manage` becomes `invites.create`
and `invites.revoke`. Whoever creates an invite cannot revoke it without the
second, even if it is theirs. An invite that gives a role also needs
`roles.manage`. Creating alone lists only one's own invites.

**Alternatives.** Letting the creator revoke their own: refused, letting people in
and closing the door are different trusts. A third permission for roles on an
invite: `roles.manage` already means giving roles.

**Tradeoff.** Someone who may only create cannot take back a code sent by
mistake, and has to ask. An invite with a role made before the change by someone
without `roles.manage` still lets people in but no longer gives the role.

**Outcome.** Wavvon-server#781. Migration: whoever held the old one has both.

## An allied channel is an ordinary channel

**Decision** (2026-12-28, the user): to a member, a channel an allied hub shares
is a channel like any other: same screen, same controls, same real time, same
member list. Two allied hubs hold a permanent link on which the owner publishes
what happens in its shared channels. Requests are forwarded to the owner at the
ordinary paths, and what a visitor writes is stored as theirs. Everyone who may
read the channel is in its member list, so the "findable by allied hubs" option
is removed. Visitors can share their screen and camera.

**Alternatives.** Asking every few seconds, as before: late, and a request per
viewer. Fixing the missing features one at a time in the separate alliance
screen and routes: each new feature would open the same gap again. Copying the
channel to every hub: several copies to reconcile, and no hub to decide.

**Tradeoff.** The channel is unavailable while its owner is down. An allied hub
is trusted to name its own members, as it already was for their roles. People
with access to a shared channel are visible to the allied hubs without being
asked. Both hubs need the new version.

**Outcome.** Wavvon-server#775. Design: [alliance-channels.md](alliance-channels.md).
Supersedes "Alliance member discovery" and forum.md §9's "no live push".

## The time in a signed envelope is the hub's

**Decision** (2026-12-27, the user): a device's clock may be off, so nothing a
person does may depend on it. `GET /info` carries `now`, the hub's clock, and a
client signs with it wherever the hub compares the signed time with its own: a
recovery request, a signed plaintext DM, a pairing offer. The new device does
not judge whether a pairing code has expired: the hub it claims on does.

**Alternatives.** Refusing with "check the time on the device", as before: the
person is stopped by something they did not cause, in a recovery after losing
every device. Dropping the hub's checks: they refuse a replayed DM, and a
request dated ahead would stretch its own wait.

**Tradeoff.** One more `GET /info` before each of the three. Where an envelope
goes to several home hubs, their clocks must agree among themselves.

**Outcome.** Wavvon-server#771.

## The card for all hubs and the list of hubs follow the person

**Decision** (2026-12-26, the user): the card for all hubs is synced between a
person's devices through the home hubs, inside the encrypted settings
(`wavvon.defaultProfile`). The last change that reaches the server wins. The
list of joined hubs, which web already shared (`wavvon:saved_hubs`), is shared
by desktop too, with the same three-way merge.

**Alternatives.** A card per device: a linked device wrote its own, older card
over the newer one on every hub. Asking the person which card to keep: two
devices edited at the same moment are too rare to deserve a question.

**Tradeoff.** Of two edits made at the same moment one is lost. A device that is
open shows the other's change when the profile page opens or at the next start.
Removing a hub from the list on one device removes it on the others; it is still
not leaving the hub. Without a home hub both stay on the device.

**Outcome.** Wavvon-clients#1163 and #1172.

## Every message is idempotent, under an id the client makes

**Decision** (2026-12-26, the user): the client makes the UUID of whatever a
person sends, and the hub adopts it as the id of the row. The same request sent
again answers with what is stored: no second row, broadcast, notification or
count. The id is refused with 409 `id_taken` when it belongs to someone else or
to another place. It covers channel messages, direct messages, forum posts and
replies, polls, events and incoming webhooks, and an allied hub passes the id on
to the hub that owns the channel. A card names its poll by id (`poll_id`).

**Alternatives.** An `Idempotency-Key` header with a table of answers: a second
id for the same thing, and answers to expire. Matching by author, text and time:
two people, or one, can well send the same words in the same second, which is
how two polls with the same question came to show as one.

**Tradeoff.** `id` is optional, so a program that sends none can still store the
same message twice. A copy that arrives while the first is being stored waits
for it. A message deleted in between is stored again by a late copy.

**Outcome.** Wavvon-server#766 and #767; the hub's rule is one module,
`idempotent.rs`.

## A direct message arrives, or its sender knows it did not

**Decision** (2026-12-24, the user): someone with no home hub receives no
direct messages, not even while their app is open: the send is refused and
nothing waits. A message for someone whose home hubs are down is tried on the
whole list for about 35 minutes, then the sender is told. A message that
arrives but does not open is read again with a fresh device list and from the
reader's other home hubs, and if that fails its sender is told which one to
send again.

**Alternatives.** Letting a message wait on the hub where the two met until
the other person chooses a home hub, as it did until now: it was readable by
that hub, and could wait for ever. Trying for a day and a half, as the outbox
did: the sender learned of a failure when it no longer mattered. A receipt
from the hub for each message read: the hub would learn who reads what.

**Tradeoff.** A home hub down for longer than 35 minutes costs the sender a
second send. The notice of an unopened message is an encrypted message like a
vote, so an older app shows it as a sentence.

**Outcome.** Wavvon-server#755, Wavvon-clients#1126;
[home-hub.md](home-hub.md#dm-delivery--list-based-failover) and
[wire-format.md](wire-format.md) "DM plaintext" have the rules.

## Guardians are anchored in the control chain, and a change leaves a way back

**Decision** (2026-12-23, approved by the user): a recovery is valid only under
a policy whose hash the control record it extends already carries; a recovery
wins over a transfer where two chains part, whatever their length; and for 30
days after a transfer, new guardians, a new home hub list or the end of the
membership, a home hub accepts a recovery from what was set before, with every
guardian proven. Such a request is not cancelled by the key made since, takes
no place in the limit of three, and waits at most 90 days. No new screen and no new kind of record: saving guardians
signs a transfer to a new controller key on the same device.

**Alternatives.** The lower hash between a recovery and a transfer: the
outcome would be chance. Only the 30 days, without anchoring: a peer could not
tell from the chain which guardians were set at that point. A delay before new guardians take effect: it slows every
honest change and needs a screen to explain it.

**Tradeoff.** Guardians saved before this must be saved once more. A home hub
the user drops or leaves keeps what a recovery needs for 30 days instead of
deleting it at once. Someone who notices after the 30 days, or who no longer
has every guardian, cannot come back.

**Outcome.** Wavvon-server#742, capability `recovery.anchored`;
[identity-recovery-flow.md](identity-recovery-flow.md) §4 has the rules.

## Entering a hub says who you are and how to reach you

**Decision** (2026-12-23, the user): "when a user enters a hub they say: this
is who I am, and this is how you can contact me". Who is the profile, how is
the signed home hub list. Someone with no home hub yet sends the profile
alone; as soon as they choose one, every hub they are on is updated.

**Alternatives:** asking for consent per hub before the list is sent (a DM or
a friend request from a hub where nobody consented has nowhere to go, which
is the problem); the hub asking the person's other hubs (it does not know
which they are).

**Tradeoff:** the list is readable on every hub the person is on without
signing in, as it already was on their home hubs, so whoever knows their id
and one of their hubs can see where they are reached. Being listed to allied
hubs ("Findable by allied hubs") is a different thing and stays a choice.

**Outcome:** Wavvon-clients#1108, for Wavvon-server#735. The hub already
verified the list and used it for friend requests. For DMs it asked for it only
when it already knew the person, so a first message to someone met on another
hub was lost or unreadable until Wavvon-server#738.

## A directory listing of a controlled identity carries its chain

**Decision** (2026-12-23, Wavvon-sdk-js#133): a listing names the identity
id, carries the identity's control chain in `control`, and is signed by the
controller key at the head of that chain. The directory verifies the chain
from genesis and keeps the one it has seen for that id. A listing or delete
is taken only under the same chain or one that follows on from it by the
clients' own rule (`compareChains`, identity-control.md §6): an extension,
or a recovery that wins a fork. A shorter chain, a losing branch or a second
transfer off a record the held chain already continues is refused, so a
controller key that a transfer or a recovery retired cannot publish again,
not even by forking a branch of its own. A listing without `control` is a
plain key's (a program's seed), signed by the key it names, as before.

**Alternatives.** Signing with a device subkey and carrying its cert, so any
paired device could publish: the directory cannot see a revocation (they live
on the home hubs), so a stolen device would keep publishing after it was
unlinked. Fetching the chain from `contact.home_hub`: a program with an
`endpoint` has no hub to ask, and the directory would fetch on every submit
from a URL the publisher chose.

**Tradeoff.** Only the master device publishes, as the clients already said.
A directory that never saw the newer chain still takes an old controller's
listing once. **Superseded in part (Wavvon-discovery#51):** it no longer keeps
the place. When a second transfer off the same record arrives, the directory
keeps both chains as the proof and lists neither, the rule clients already
follow (identity-control.md §6). The cost is that a retired controller can take
a listing down; showing nobody was preferred to showing the wrong person. Only
a recovery forking at that same record ends it. A
recovery built on the owner's own branch does not, and that is the only kind
the clients make today, so in practice the way back is a new identity.

**Outcome.** Wavvon-discovery verifies with `verifyControlChain` from
`@wavvon/sdk`; both SDKs sign this way for an identity with a chain, and the
clients turn "Findable in the directory" back on for the master device.

## Friend requests travel between home hubs

**Decision** (2026-12-23, the user): a friend request follows the same path as
a DM. "We set home hubs to receive users' DMs so they are delivered when they
come back online: why shouldn't requests follow this flow?" The hub a person
asks from stores the request and queues it, in an outbox retried until the
other hub answers, to the home hubs of the person asked and to the asker's own
other home hubs; an acceptance and a removal travel the same way, so both
people's home hubs hold the same list. A receiving hub applies an operation
only when it holds the home hub list of one of the two people, and only from a
hub that is on the acting person's controller-signed home hub list and answers
`/info` with the key the call was authenticated with.

**Alternatives:** a request signed by the person's device, verified by every
hub it reaches (a new wire format across the identity crate, both client
mirrors and the SDKs); keeping requests on one hub and having the recipient's
client poll the sender's hub (needs the client to know it, and reads stop when
that hub is down).

**Tradeoff:** a person's own home hubs are trusted to speak for them, as they
already are for DMs in the clear and for recovery. A dishonest home hub can
invent a request or an acceptance for someone who chose it, which yields a
friend-list entry and nothing more: a friend becomes a recovery guardian only
through their own signed acceptance. A person whose home hubs are unknown
(no list held here, none readable from the hub given as a hint) is asked on
this hub only, as before.

**Outcome:** `POST /federation/friends` and the `friend_outbox`
(Wavvon-server#733, Wavvon-clients#1059). A request with a `hub_url` is no
longer recorded accepted on the sender's side alone.

## Every chat is the same chat

**Decision** (2026-12-21, the user): a channel, an alliance shared channel and
a direct message are all chats and offer the same features in the same
composer: emoji, stickers, attachments, voice notes, polls and events. "Two
hubs that want to organise a common event in an alliance channel must be able
to." Where a feature lives on the hub (a poll, an event), it works through the
alliance as it does in a channel; in a DM, which the hub cannot read, it is
carried inside the end-to-end encrypted messages.

**Alternatives:** a reduced composer in DMs and alliances (no polls or events
there).

**Tradeoff:** polls and events in a DM need their own encrypted form (the vote
and the RSVP are messages too), and alliance polls and events cross hubs like
alliance messages do.

**Outcome:** one composer for every chat (Wavvon-clients#843).

## Hub refusals carry a stable code

**Decision** (2026-12-21, the user): every refusal a hub sends carries a
stable machine-readable `code` next to its English `error` text. Clients
translate by code, through language-pack keys named after the codes, and show
the text only for a code they do not know.

**Alternatives:** matching the English text (what the clients did for three
refusals).

**Tradeoff:** every route's refusals get a code, and the language packs get
one key per code; a code, once published, is never renamed.

**Outcome:** no refusal reaches a user in English when their language has it
(Wavvon-server#633).

**How it is carried** (2026-12-22): in two response headers,
`x-wavvon-error-code` and `x-wavvon-error-args` (the values that filled the
template's holes, an ASCII-escaped JSON array), never in the body. The body
stays the English text it always was, so no client or SDK broke, and the
code did not need ~900 refusal sites rewritten: the hub's response layer
matches the text against a registry of templates
(Wavvon-server: `crates/hub/refusal-codes.json`), and a test that reads the
source fails on a refusal with no entry. Rewording a refusal edits its
template and keeps its code. A body in another field would have meant a JSON
shape every client parses differently; a code inside the text would have
shown up on screen.

## A recovery request counts toward the cap after its first proof

**Decision** (2026-12-21, the user): the cap of 3 open recovery requests per
identity counts only requests that have passed at least one guardian's proof.
A request with no proof yet does not hold a place.

**Alternatives:** a per-IP and per-identity rate limit; a proof of work.

**Tradeoff:** unproven requests still need a cleanup of their own (they
expire); but a stranger, who can never pass a proof, can no longer fill the
cap, whatever their IPs or computing power.

**Outcome:** junk requests cannot block a real recovery (Wavvon-server#665).

## Passkey recovery: found by the passkey, or by a typed identity id

**Decision** (2026-12-21, the user): recovering with a passkey offers both
ways. A user who does not know their identity id lets the passkey find it and
uses it a second time as the proof. A user who knows the id types it, and the
passkey is used once, as the proof.

**Alternatives:** two passkey uses always; or one use always, with the id
required.

**Tradeoff:** one more choice on the recovery screen. The proof signs a
request that names the identity, so a single use needs the id up front: a
lookup cannot be folded into the proof.

**Outcome:** nobody is made to remember a long id, and nobody who knows it is
made to go through the passkey twice (Wavvon-clients#1034).

## A hub dropped from the home hubs forgets the recovery

**Decision** (2026-12-21, the user): a hub removed from an identity's home hubs
is no longer a recovery hub. As soon as it learns of the removal it deletes
everything it holds for that identity's recovery, and it learns of it even if
it was down: the hubs still listed owe it the new list until it takes it.

**Alternatives:** a separate master-signed "withdraw" record; or leaving the
old policy in place until the user reviews it.

**Tradeoff:** the trigger is the home hub list the master already signs, so
there is no new record type; a hub keeps its URL for the identity in the
policy it holds, and one whose advertised URL changed while it had no policy
is not recognised as dropped (it holds nothing then).

**Outcome:** a removed hub cannot run a recovery under an older, weaker
policy (Wavvon-clients#1039).

## A guardian invitation is a direct message

**Decision** (2026-12-21): the invitation to be a recovery guardian, and the
friend's answer, travel as **end-to-end direct messages** between the two
identities. The DM plaintext gains an optional `guardian` object beside
`content` ([wire-format.md](wire-format.md), "DM plaintext"): an
`invitation` naming the inviter's identity id, then from the friend either
an `acceptance` carrying the signed `GuardianAcceptance` or a `decline`. The
inviter's app keeps "waiting for Anna to accept" in its encrypted prefs blob
and puts the friend in the policy once a verified acceptance arrives. The
`content` of each message is a readable sentence, so a client that does not
know the field still shows what happened.

**Alternatives.** New hub routes: the inviter posts an invitation to the
friend's home hub, the friend's devices read a list there, and the acceptance
goes back to the inviter's home hubs, the way an approval request travels
([identity-recovery-flow.md](identity-recovery-flow.md) §3).

**Tradeoff.** The hub routes would give a list the friend can reopen after
dismissing a notification, at the cost of two tables, a federation forward, a
socket event and a push on each side, and of one more place where a hub reads
who guards whom before the policy exists. A DM already reaches every device of
both people through their home hubs with a push, already sits in a history the
friend can scroll back to, and is sealed. Both need home hubs on each side,
which a friend needs anyway (no home hub, nobody vouches for you). An approval
request stays on hub routes: it must reach a friend who may never have talked
to the person recovering, from a device that holds no DM keys yet.

**Outcome.** Wavvon-sdk-js#132: the SDKs carry the field (encode and decode, no
policy of their own); the clients render the invitation with Accept and
Decline and run the inviter's side.

## Identity control: a stable id, one master device, recovery by guardians

**Decision** (2026-12-18, the user's direction): an identity is a **stable id**
that never changes, and who may act for it is a separate, movable fact. Design
in [identity-control.md](identity-control.md), with
[identity-recovery-guardians.md](identity-recovery-guardians.md),
[identity-recovery-flow.md](identity-recovery-flow.md),
[identity-control-security.md](identity-control-security.md),
[identity-control-ux.md](identity-control-ux.md) and
[identity-control-rollout.md](identity-control-rollout.md).

- **The id** is the public half of a one-time genesis key, destroyed after it
  signs the genesis record. It is not derived from the phrase. Contacts pin it;
  hubs seat it; it survives every device move, transfer, recovery and phrase
  change.
- **One master device** holds the controller key, which signs device links and
  unlinks, each slave's idle limit (90 days unless the master chooses), the
  home hub list, the recovery policy and transfers. Every other device is a
  **slave** ("Linked" on screen): it receives every message and does
  everything else, and can only view the devices and remove itself.
- **A signed control chain** on the home hubs (genesis, transfer, recovery,
  sequence-numbered and hash-linked) says who controls the id. Clients keep the
  highest sequence seen and refuse rollback; a hub can hide a record, never
  forge one. A record from an older era is valid only if the head carries it,
  so an old phrase, an old controller key or a pre-recovery cert is worthless.
- **Transfer**: the master hands the role to a linked slave; nothing changes
  for contacts.
- **Recovery by guardians** verified at the home hubs: any combination, at
  least 2, of a recovery phrase, an authenticator app (TOTP), a passkey or
  security key, a Wavvon friend (who accepts first) and the admin of any home
  hub that offers it; the user sets the threshold (at least 2) and the waiting
  period (1, 3, 7, 14 or 30 days).
- **Any one home hub can run a recovery and vouch for it alone**: the user
  goes to whichever home hub they remember, and that hub's single, visible
  vouch suffices. So the TOTP secret is enrolled once and copied to every home
  hub, a passkey is registered on every home hub, and the running hub forwards
  the request, every proof and its lock state to the other home hubs. Every
  device is told at once; only the master can cancel, from any home hub, and a
  recovery that proves **every** guardian cannot be cancelled. Two requests at
  two hubs: the first to complete wins, the other is voided (a tie goes to the
  lower record hash). A recovery unlinks every slave. Requests expire 14 days
  after the wait; at most 3 are open per identity.
- **Nothing automatic.** The identity is born with no home hub and no
  recovery. The user picks the home hub and every recovery setting and signs
  them; until then an attention dot and a yellow triangle point to the setup,
  and what needs a home hub (DMs, linking, synced preferences, recovery) is
  shown disabled with the reason. After a recovery a yellow warning asks the
  user to regenerate the phrase and check the guardians.
- **A policy in which any single home hub could produce K proofs by itself is
  refused** at save. Since every home hub holds the TOTP secret, reaching K must
  always need a factor the user holds: the phrase, a passkey or a friend.
- **Existing identities are not carried over**: everybody creates a new one,
  as with the DMs. Preferences are not recoverable through the phrase.
- **Release**: no intermediate release. This ships together with the
  multi-device DMs in the next release.

**Alternatives considered.**

- *Keep the phrase-derived master.* Anyone with the phrase is the master on any
  number of devices, silently, and a leaked phrase ends the identity. Rejected
  by the user.
- *The identity id as the first controller key, without a separate genesis
  key.* Simpler, but a lost or stolen first master would still hold the key the
  id is made of; anything that verified "signed by the id" directly would
  accept it.
- *Email recovery, a dedicated guardian-device app, the phrase alone, a fixed
  wait imposed by Wavvon.* Rejected by the user: email needs a mail provider
  per hub, a guardian app is another install nobody can use, the phrase alone is
  the model being replaced, and the wait is the user's to choose.
- *Hub vouches only, with no peer re-checking.* Less code in the SDKs, but one
  dishonest hub could then fake a passkey or friend proof. Peers re-check every
  proof that is not a hub attestation.
- *A vouch quorum: Q of the home hubs must vouch* (designed first, then
  dropped by the user the same day). Q = 2 stops one dishonest hub from
  completing a recovery, but one dead or unfriendly hub then blocks it, and the
  user must reach several hubs to recover. The user chose recovering at any
  one home hub.
- *Carry existing identities over with a signed one-time rebind on every hub.*
  Keeps memberships, but is a large change across every hub table, and a phrase
  leaked before the rebind could win the race.

**Tradeoff.**

- Every home hub holds the TOTP secret, so every home hub's operator knows
  that one factor; the refusal of single-hub policies keeps it below a
  threshold.
- Every home hub is trusted to announce a recovery it runs. A dishonest home
  hub that also obtains one user-held factor can recover silently: the user's
  devices learn of it only when the new head reaches them. In exchange no
  single hub can block a recovery, since the user can go to another.
- A stolen, unlocked master can still race a recovery (void it by a transfer
  or a policy change before the last guardian is proven) or replace the
  guardians first. A local lock on the controller key is deferred.
- With K equal to the number of guardians, no recovery can ever be cancelled.
- A passkey credential is bound to one hub, so it is registered on each home
  hub; a hub where it is missing, or that has gone, cannot check it, and the
  app says so.
- Every identity is created again, every hub owner is re-seated, and every
  device is linked again.

**Outcome.** Decided 2026-12-18, not built. The work runs in the order in
identity-control-rollout.md §3: identity crate, hub, docs, the four SDKs (the
merged DM work changed in place), clients, one release. It supersedes or amends
these entries, each marked:

- "A hub may hold what you sign or encrypt, never what can reconstitute you":
  amended. A hub may also hold **one of your factors, never a threshold of
  them**. The vault rejection stands: no key that signs for the identity is
  ever on a hub; recovery makes a new key on the user's device.
- "Passkeys removed": partly reversed. Passkeys come back as a recovery
  factor, not as sign-in; the ceremony runs on the hub's own page, so the
  desktop never does WebAuthn itself.
- "Every linked device reads and writes every DM": its device-management parts.
  Only the master links, unlinks and sets idle limits; "the device with the
  phrase" becomes the master device; peers pin the identity id instead of the
  master key.
- "Devices stay subkeys, and a device certifies itself at first auth": subkey 0
  and the phrase-derived master go; every device holds a random subkey whose
  cert is signed by the controller key.
- "Recovery attestation: out-of-band id, K=2 default, 14-day expiry, new-key
  proof": the per-hub recovery contacts and key rotation are deleted.
- The project invariant "Identity is a keypair, not an account" (in the repos'
  `CLAUDE.md` files and [identity.md](identity.md)) becomes: identity is a
  **key-controlled stable id**, still with no email, password or username.

## Every linked device reads and writes every DM

*(2026-12-18: its device-management parts are superseded by "Identity control:
a stable id, one master device, recovery by guardians" above: only the master
links, unlinks and sets idle limits, and peers pin the identity id.)*

**Decision** (2026-12-18, the user's direction): every device linked to an
identity receives every direct message from the moment it is linked, can send,
and can read what the user's other devices sent. Design in
[multi-device-dms.md](multi-device-dms.md), with
[multi-device-dms-plan.md](multi-device-dms-plan.md) and
[multi-device-dms-rollout.md](multi-device-dms-rollout.md).

- **Per-device keys.** Each install has its own random X25519 key, signed by
  the device and chained to the master through its `SubkeyCert`.
- **One ratchet per pair of devices.** A message body is encrypted once, under
  a fresh key, and that key is wrapped for every device of the recipient and
  every other device of the sender, each through a double-ratchet session for
  that pair of devices (envelope v3).
- **Voice** moves to the same device keys in the same release, so no device
  holds the canonical DH scalar any more, and a revoked device can no longer
  unwrap voice keys.
- **History** for a newly linked device is transferred at pairing by the
  confirming device: an encrypted bundle on the home hub for an hour, with its
  key in `PairingComplete`.
- **No limit** on the number of devices.
- **Idle devices.** Each device carries a user-chosen idle setting (default
  90 days, or Never). The home hubs detach a device unused for longer, and the
  user's own keys make the detachment final.
- **No backward compatibility.** v1 and v2 DMs, the canonical DH key and the
  interim kept-sessions fix are deleted. Every pairing is dropped and every
  device is linked again.
- **Release.** All of it, including the Go and Python SDKs, ships in the
  current minor release.

**This supersedes an assumption that was never decided.** Until now the wiki
treated "your own DMs are readable only on the device that sent them" as
settled. That framing is in threat-model.md, in the outcome of "A hub may hold
what you sign or encrypt", and in "Devices stay subkeys". It was a conclusion
drawn while closing other questions, never the user's decision. The same goes
for the September note that called it "decided". The interim fix of
2026-12-17 (Wavvon-sdk-js#117, Wavvon-sdk-rust#124, Wavvon-clients#1006) kept
up to three ratchet sessions per conversation and followed the newest. It was
not approved either, and it made devices take turns rather than all read.

**Alternatives considered.**

- *A Megolm-style sender key per conversation*, as Matrix uses for rooms.
  Its one advantage, encrypting the body once, the body-plus-wraps layout
  already has. It still needs a pairwise channel to deliver the key, a revoked
  device keeps the key unless everyone rotates, and its post-compromise
  recovery is weaker. Wavvon has no group DMs, so the scaling argument for it
  does not apply.
- *A device DM key derived from the device's signing key.* This needs no new
  record, but two installs restored from the same phrase share subkey 0, so
  they would share a key and recreate the bug.
- *History as an encrypted backup on the home hubs*, as Matrix and Signal's
  Secure Backups do. It is the only way to recover history after losing every
  device. But its long-lived key ends forward secrecy for history, and a
  revoked device keeps it unless it rotates on every revocation. Not now.
- *Keeping v2 readable for a release.* Refused: alpha, no backward
  compatibility.

**Tradeoff.**

- The envelope grows by about 250 bytes per device.
- Every client and every DM-capable SDK changes in one release.
- Every user links every device again, and loses old messages that no device
  holds a local copy of.
- A home hub can hide a device or a retirement; it can never add a device.
  That is the same residual trust as the device list in Signal and WhatsApp.

**Outcome.** Designed 2026-12-18, not built. The work runs in the order in
multi-device-dms-rollout.md §2: identity crate, hub, docs, sdk-js, sdk-rust,
sdk-go, sdk-python, clients. This entry supersedes these, each marked:

- "Paired-device DMs attribute to canonical via cert-chained envelopes; DH
  capability is a wrapped canonical scalar": its DH half; attribution stays.
- "A peer's DH key is pinned on first use": the pin moves to the master, with
  a per-device check.

## A hub hosts the client its admin names, and an invite offers the clients they list

**Decision** (2026-12-18, the user's direction): a hub no longer ships a web
client of its own choosing. Two separate things replace it.

- **The hosted client: zero or one, named in the server's configuration.**
  One variable, `WAVVON_WEB_CLIENT`, replaces `WAVVON_WEB_CLIENT_DIR`,
  `WAVVON_WEB_CLIENT_URL` and `WAVVON_WEB_CLIENT_SHA256`. Its value is read by
  one rule: with a scheme (`<scheme>://`) it is a network address, without one
  it is a path on the hub's machine.
  - `https://` or `http://` (a LAN server): the hub downloads the archive
    **once**, keeps the copy, and serves that copy on every later start. It
    downloads again only when the value changes; an upgrade is a new address.
  - Any other scheme (`ftp://`, `sftp://`, ...) is refused at start with a
    sentence naming what is supported, never ignored.
  - A path is a directory holding `index.html`, or a `.tar.gz` of one, served
    as it is on each start. A network share mounted by the system
    (`/mnt/nas/...`, `\\nas\...`, `Z:\...`) is a path.
  - Unset or empty: the hub hosts no client.
  No address is special. Our client is an address like any other: each clients
  release notes the line to copy (`.../releases/download/vX/web-dist-hub.tar.gz`).
  The hub image carries no client and `clients.ref` goes; the setup wizard asks
  for the value with the rest of the configuration.
- **"Open with...": the clients an invite offers, any number, set by the hub
  admin in the app.** The hub's invite link opens a page of the hub's own that
  lists the hosted client, if there is one, and the entries the admin adds in
  the hub settings: a name, an address, a kind (web, or an installed app
  opened by a `wavvon://` link) and an optional "recommended" mark. The list is
  public through the API, so other clients can read it too.
- **How a client takes an invite:** `<client address>?invite=<the full invite
  link>`. The invite link already carries the hub and the code, so one rule
  lets any client that follows it open any hub's invite. It is documented for
  client authors.

**Why.** The image baked the client pinned by `clients.ref`, so every hub
served our client unless its operator overrode a default they might not know
was there, and a client release reached hubs only through a server release.
The user wants no default imposed: the admin chooses, may choose none, may
offer several, and may host one without needing our desktop app or our hosted
page to get in on first start (the first-boot owner invite opens the hosted
client).

**Why one hosted client, and why not from the app.** Two clients served from
one origin share the browser's storage, so either could read the keys the
other saved. And the hosted client holds the keys of everyone who uses it: if
an admin account could swap it from the app, stealing that account would be
enough to serve a client that takes every member's keys. Changing it needs
the machine's configuration, a higher trust level. The list, by contrast, is
only links to other origins, so it lives in the app.

**Why download once instead of a pinned hash.** The hash protected against
the code changing under the users after the operator chose it. Keeping the
first download gives the same protection without asking anyone to find a hash:
what is trusted is that first download, the same trust the operator gives the
hub binary they fetched. What is lost is a check of that first download
against a value from somewhere else.

**Alternatives.** Keeping the bundled default with an override (the default
is the problem). The pinned URL plus a required SHA-256 (an admin without
GitHub cannot find the hash). An `official:<version>` shorthand (a mapping of
versions to addresses inside the hub, and a special case for our client). A
`web-client` command to pick versions (a new tool for something one line of
configuration says). No hosted client at all, only links (the first start then
needs our desktop app or our hosted page).

**Tradeoff.** One click more from an invite to a hub when the admin lists
several clients. Existing configurations break: an operator moves their
`WAVVON_WEB_CLIENT_DIR` or URL to `WAVVON_WEB_CLIENT`, and an image user who
relied on the baked client names one. Acceptable before 1.0.

*Supersedes* "An operator chooses the web client a hub serves, from a pinned
download" and the hub-build half of "Two web clients: one per hub, one per
user" (the hub build remains the archive a hub hosts; it is no longer baked
in).

## Our clients are built on the SDKs

**Decision** (2026-12-16, the user's direction): the web and desktop clients
stop carrying their own implementation of the protocol and use the SDKs. The
SDK is the library that holds the functionality; a client is the interface on
top of it. The clients' TypeScript (web, and the desktop's webview) uses the
TypeScript SDK (`@wavvon/sdk`); the desktop's Rust shell and native voice use
the Rust SDK. What goes from Wavvon-clients: the protocol in `packages/core`
(signing, identity, E2E, pairing, backup, voice keys), the hand-written hub
calls in `apps/web/src/platform/commands`, and the desktop's wire mirror
`identity.rs`. `packages/core` keeps only what is not protocol, or goes.

**Why.** The protocol is written three times today — SDK, web client,
desktop shell — because the clients predate the SDKs (2026-10-17). Every hub
change is three changes, and the shared vectors catch only the signed bytes,
not retries, reconnection or event parsing. With the clients on the SDKs,
what we ship is exactly what a third party building its own client gets, and
a gap in the SDK shows up in our own clients first.

**Alternatives.** The Rust SDK as the single core, compiled to WebAssembly
for the browser (one implementation, on the hub's own `wavvon-identity`
crate; but a wasm bundle, a JS/wasm boundary to debug, and the WebSocket and
voice media still browser-side). Keeping `packages/core` and syncing it with
the SDK by tests (what we have; it is the duplication).

**How.** Area by area, not in three global phases: for each area the code
moves into the SDK (taken from the client that has it — the web client's
TypeScript into the TypeScript SDK, the desktop shell's Rust into the Rust
SDK), is checked against what the client did, and the client switches to the
SDK and deletes its copy in the same stretch of work. Six areas: (1) login
and session, (2) hubs, channels and messages, (3) E2E DMs, (4) devices,
pairing and backup, (5) home hub and prefs, (6) voice. Login goes first: while
a client is half on the SDK, both halves must share one session with the hub,
so the SDK owns it from the start. Before the first area, both clients take
the SDKs as dependencies without using them (step 0). "Checked" means a table
per area — client function to SDK method — plus the SDKs' smoke tests
against a real hub and the clients' live suite running through the SDK.
During the work the clients take the SDKs from GitHub at a pinned commit
(`github:Wavvon/Wavvon-sdk-js#<sha>`, a cargo `git` + `rev` dependency, as
the Rust SDK already does with `wavvon-identity`): an area is a commit, not a
registry release, and the SDKs are published once per clients release.
What stays in the desktop's Rust shell is what a browser cannot do: native
audio (the `voice` crate), files on disk, windows, the updater.

**Tradeoff.** For a while a client is half on the SDK and half on its own
code. Code moves from the clients (AGPL) into the SDKs (Apache-2.0): every
commit in Wavvon-clients is the maintainer's or dependabot's, so it can be
relicensed; the opposite direction (an SDK wrapping `packages/core`) stays
refused, as on 2026-10-18. A clients release now waits on an SDK release.

**Outcome.** Supersedes "The rest of tier 2 … waits" in sdk.md §8: tier 2
in the TypeScript and Rust SDKs is now the priority. Tracked in issues on
Wavvon-clients, Wavvon-sdk-js and Wavvon-sdk-rust.

## Status colours are a layer over any theme

**Decision** (2026-12-15, designed by Claude from the user's request to keep
colour-blind support and custom colours as separate work): the status colours
get tokens of their own, and a *Colour vision* choice in Appearance (theme
colours, red–green, blue–yellow) plus per-token custom colours apply over
whichever theme is on. They follow the identity through the prefs blob. Full
design: [themes.md](themes.md), "Status colours and colour vision".

**Alternatives**: a colour-blind variant of each theme — rejected, it
multiplies every theme by the number of deficiencies and loses the user's
choice when they switch theme. Custom colours only, no palettes — rejected,
most people want a sensible preset, not a colour picker. Recolouring
`--danger` for the trusted/distrusted badges — rejected, it would recolour
every destructive button too.

**Tradeoff**: four layers of colour (built-in, theme, palette, custom) to
reason about; the order is fixed and the user's own choice is always last.

**Outcome**: built 2026-12-15 (Wavvon-clients#830, unreleased).

## The widget's words are the admin's, its layout is a few fixed choices

**Decision** (2026-12-15, the user): a saved widget stops carrying a language.
The hub's page translations (en/it/es/de, Wavvon-server#552) and the `lang`
field go. Instead:

- **The admin writes the labels**: the word after the online count, the Join
  button (already editable), and the word after "+N" when names are cut off.
  The number stays in front ("12 peons", "+3 peons"), so there is no
  placeholder syntax to get wrong. An empty label falls back to **English**,
  and only English. The member-name fallback and "Not found" stay fixed
  English text.
- **Layout is a set of choices, not free positioning**: the order of the three
  parts (header, who's there, button), alignment (left or centred), where the
  button sits (below, full width or compact, or on the header row), and
  density (compact, normal, roomy). The default spacing becomes roomier than
  today's.
- **An admin note**: a short private description of what a widget is for,
  shown in the widgets list and never rendered on the page.

All of it is edited from the preview: labels in each part's popover, order by
dragging the parts, the rest in the bar under the preview.

**Alternatives**: keep the per-widget language — rejected: a menu on every
widget for five words. Follow the visitor's `Accept-Language` — considered,
then dropped by the user in favour of the admin's own words with English as
the only default. Free positioning of each part — rejected: widgets range from
160 to 1200 pixels a side, and hand-placed parts overlap or fall out as soon
as the size changes; fixed choices hold at any size.

**Tradeoff**: a site in another language gets English until its admin writes
the labels. Embeds that pass `?lang=` turn English; alpha, no migration.
**Outcome**: built 2026-12-15 (Wavvon-server#602, Wavvon-clients#821, unreleased). The widgets list also drops its "Last modified" column.

## A profile says which hubs its badges come from, and you mark hubs trusted or distrusted

**Decision** (2026-12-15, the user): the single list of "trust roots" that
turned an unverified badge solid is replaced by **two lists of hubs**, kept by
the viewer: *trusted* and *distrusted*. A profile card shows the badges its
owner chose to show, as it does today, each naming its hub; the viewer's lists
mark each badge by the hub that signed it. The viewer decides what to do about
it with the actions that already exist (ignore, block, leave).

- **One template for all three cases.** A badge from a hub on neither list
  looks as it does today. A trusted hub's badge is outlined in green, a
  distrusted hub's badge is filled with a red wash and outlined in red; no
  icons. Under the badges, one line per list, only when it has a match:
  "You trust: Angeli", "You distrust: Cattivissimi". Neutral hubs get no line.
- **Colour is never the only signal.** Outlined against filled tells the two
  apart in greyscale, the lines say it in words, and a screen reader hears the
  state on the badge itself.

- **The lists are the viewer's alone.** They are never published, never sent
  to the hubs on them, and never shown on the viewer's own profile.
- **Nothing new is shown about the profile's owner.** No extra list of hubs:
  only the badges the owner already shows, marked.
- **Keyed by hub key, labelled by the viewer.** A hub's name is self-declared
  and can change or be copied; the lists hold `{pubkey, label}`, as the trust
  roots did, in the encrypted prefs blob's `settings` map.
- **Every badge shown is one whose signature checks out**, so the
  verified/unverified styling goes: what the viewer thinks of the issuing hub
  is the list, not the badge.
- **Proof runs one way.** A badge proves its holder was given it by that hub;
  a missing badge proves nothing, since badges can be hidden
  (`badges.hide`) and a hub can be left. The copy says "shows badges from",
  never "is a member of" or "is only in".
- **Rendering only.** Neither list hides anyone, blocks anyone or clears any
  hub's entry bar (that stays the admin's `cert_trusted_issuers`).
- **Where:** a badge in a profile card becomes clickable and opens a small
  menu (trust this hub, distrust this hub, clear); Settings › Privacy lists
  both, with remove and add by address or key. Both web builds: the hub build shows only its own
  hub, but its members carry badges from others.

**Alternatives**: keep the one-way trust list (the 2026-08-22 design) —
rejected by the user: "trust this badge" answers a question nobody asks, while
"this person shows badges from hub X" is the fact people act on. Hiding or
collapsing profiles linked to a distrusted hub — rejected: the viewer decides,
the client informs. Matching hubs by name — rejected, names are not unique.

**Tradeoff**: someone can hide a badge from a distrusted hub, so the mark
can be avoided by the person it is about; it is information, not a filter.
The two colours are the theme's `--success` and `--danger` for now; choosing
them, and colour-blind palettes in general, is separate work (see the
Wavvon-clients#796).
**Outcome**: built 2026-12-15 (Wavvon-clients#829, unreleased). Supersedes the
rendering half of "Trust roots are a personal preference" below; its storage
choice and its "never clears an admin's bar" rule stand. Alpha: the old key
is dropped, no migration.

## Screen share moves to WebRTC with the hub as an SFU

**Decision** (2026-12-13, the user): screen shares stop travelling as
`MediaRecorder` WebM chunks over the WebSocket. The sharer publishes each
stream once to the hub over WebRTC, the hub forwards the RTP to each viewer
without decoding it, and keyframes are requested on demand when a viewer
joins or loses packets. Video is VP8, audio Opus. The chunk relay, the WebM
replay, the MSE player and `POST /screenshare/start` are removed in the same
release, behind the `streams.webrtc` capability. Design:
[screen-share-sfu.md](screen-share-sfu.md).

*Why now*: the chunk relay cannot recover from a chunk that arrives out of
place. A viewer opening a stream late gets a replay the hub builds by parsing
the WebM, live chunks race it, and each race found froze the picture for
good (Wavvon-clients#486, #753, #761); the last is only contained by a viewer
that restarts a stalled stream. The condition that justified v1 ("no media
stack on the hub") stopped holding when voice moved to WebRTC on str0m.

*Alternatives*: keep the chunk relay and keep fixing races — rejected, the
transport has no notion of loss or keyframes, so the fixes never end.
Peer-to-peer WebRTC (the plan in screen-share-webrtc.md) — rejected, the
sharer uploads once per viewer, about 26 Mbps for ten viewers. Segmenting on
the hub into HLS/CMAF — rejected, it means parsing or transcoding media on
the hub and seconds of latency, wrong for a voice room.

**Tradeoff**: the hub terminates DTLS and forwards RTP for every share, a
larger subsystem than byte relaying; hub egress stays what it is today. The
hub still sees share media, as it did. A client meeting a hub without
`streams.webrtc` cannot show its streams, the same break voice accepted when
it left WebTransport. Programs lose `POST /screenshare/start` until an SDK
publishes through its WebRTC adapter. **Outcome**: shipped 2026-12-14,
unreleased: the hub forwards streams (Wavvon-server#592), the clients publish
and view through it (Wavvon-clients#766), and the chunk relay is gone from
both (Wavvon-server#593, Wavvon-clients#767). The live suite's decoded-frame
specs pass on it.

## Private calls are withdrawn until the architecture is redesigned

**Decision** (2026-12-13, the user): private calls outside a hub's voice
channel, one to one or a group, are no longer a planned feature. The entry
in future-features.md is removed, together with the peer-to-peer-only shape
settled on 2026-12-11 (below, "Calls follow the same line") and the idea of
adding someone by sharing your own code as a QR. The user wants to redesign
the architecture for private calls and anything beyond 1:1 DMs from scratch,
and to plan that work when the next release cycle is organised.

*Alternative*: keep the entry on hold with its settled shape — rejected: a
shape kept on file reads as decided, and the redesign should not start from
it.

**Tradeoff**: nothing in the wiki says what a private call will be until the
redesign lands; voice stays inside hub channels. **Outcome**: entry removed
2026-12-13; nothing was built.

## Direct messages are 1:1 only: group DMs are removed

**Decision** (2026-12-11, the user): Wavvon drops group DMs. A direct
message is a conversation between exactly two people; a group of people who
want to talk privately makes a channel on a hub, their own if need be. Group
conversations, their sender-key distribution, the add / leave endpoints, the
federated member-change route and its outbox, and the `dms.group.*`
capabilities go from the hub, the clients, the SDKs and the specs. Alpha
rules apply: existing group conversations are deleted, not migrated, and a
client shows none.

This came out of Wavvon-clients#546 / Wavvon-server#501: a group's sender key
was wrapped for whatever member list the reader's own hub served, and that
list lived as one copy per member hub, each free to disagree or to lie. The
1:1 half was already closed client-side (exactly one other member, pinned on
first send). Closing the group half meant either a signed membership chain
verified by every client, or moving the group into the clients.

*Alternative considered*: keep the group on the hubs and have clients verify a
signed chain of membership changes (root signed by the creator, each add by a
current member, each leave by the leaver) — rejected by the user: the group
stays an object the hubs hold, in as many copies as member hubs, with open
questions about groups without a chain, foreign hubs that cannot produce one,
and hub-initiated removals. *Alternative*: one custodian hub per group —
rejected for the same reason, and it stops the group when that hub is down.
*Alternative*: groups held by the clients, the hub a mailbox, membership
changes as signed encrypted messages (Signal's first group design) —
the user's preferred shape for groups, then dropped as well: it moves
ordering of concurrent changes and multi-device state into every client and
SDK for a feature hubs already offer. *Alternative*: MLS (RFC 9420) —
rejected: large private groups belong on a hub of their own, not on other
people's hubs.

> **Withdrawn 2026-12-13** — the paragraph on calls below no longer holds; see
> "Private calls are withdrawn until the architecture is redesigned" above.

Calls follow the same line (the user, the same day): a private call outside a
hub's voice channel, one to one or a group, is peer to peer between people who
are online, and nothing passes through a hub: no relay, no stored group, no
fallback when a direct connection fails (future-features.md, "Private calls
without a hub channel").

**Tradeoff**: three or more people can no longer write to each other privately
without a hub that hosts them; a private channel on any hub they share, or on
one they run, is the answer. Outcome: done 2026-12-11 (Wavvon-server#578,
Wavvon-clients#743, the six SDKs).

## Channel browse: what you see is yours, what you can read is the hub's

**Decision** (2026-12-11, with the user): a hub marks each channel (or
category) "shown on arrival", default on. A member sees those plus the ones
they choose in **Browse channels**, and may hide default ones too; the
onboarding survey can map an answer to channels to show, beside the roles it
already maps to. Showing is a preference and grants nothing, so a survey
applies it even when free text sends the submission to review. Opening a
channel the member cannot read stays a permission, granted by a role; the
survey is the only way a member earns a role by choice. The member's
exceptions to the default are stored **on the community hub**, per member,
with their source (member or survey), and the survey can be answered again.
Design: [channel-browse.md](channel-browse.md).

This is an explicit exception to the two-axis rule, which puts personal
preferences on the home hub. Which channels you follow in a community is
argued to be part of your membership there, like your roles: the survey,
which runs on the community hub, has to write it; the community hub computes
unread counts and the notifications inbox and must leave hidden channels out;
and the hub learns nothing it did not know, since it already sees what you
read.

*Alternative considered*: keep the shown set in the synced prefs blob, beside
pinned channels — rejected: the community hub cannot write into a blob only
the member decrypts, so the survey could not apply its answers, and every
client and SDK would have to filter counts itself. *Alternative*:
self-assignable roles, unlocked from a button in Browse channels — rejected by
the user in favour of the survey, so every role grant stays reachable from the
survey editor or a moderator. *Alternative*: list locked channels in Browse
channels, disabled with the role that opens them (all of them, or those an
operator opts in) — rejected by the user: a channel you cannot read stays
out of Browse channels as it is out of everything else, a deliberate
exception to "disabled, not hidden", since listing it publishes its name.

**Tradeoff**: a hidden channel is not private, and an operator can mistake one
for the other; the admin switch says so beside it. Outcome: designed, issues
open on server and clients.

## Whispers: a short toast, the history in Activity

**Decision** (2026-12-10, user request after seeing the whisper inbox on
desktop): an inbound whisper shows a toast ("X is whispering to you") for as
long as the whisper lasts; when it stops, a thin bar along the toast's
bottom edge drains over 2 seconds and the toast closes as it empties. One
toast per whisperer; a whisper that resumes before the bar empties keeps
the toast and refills the bar. The record of it ("X whispered to you · 4 min
ago") is an entry in the Activity panel. The fixed "Whispers" overlay goes.
Whisper entries are made by the client from voice events, stay for the
session only and never reach a hub; they carry no count on any tab, like
the plain unread dot. This supersedes the inbox part of "Whisper round 2"
below; its keybinds and the hub-enforced opt-out stand.

*Alternative considered*: keep the overlay and auto-dismiss finished entries
after five minutes — rejected: a second notification list beside Activity,
and the point of the overlay (seeing a whisper you missed while away) is
exactly what Activity is for. *Alternative*: store whispers on the hub with
the other notifications — rejected: whispers are voice, nothing is kept of
them, and a hub-side record would be a new log of who whispered to whom.

**Tradeoff**: until Activity ships (clients #705) a missed whisper has only
the toast. Outcome: built with #705.

## Notifications are kept by the community hub, counted on its tab, and listed in Activity

**Decision** (2026-12-09, with the user, while closing the web/desktop parity
audit): every community hub keeps, per member, the notifications addressed to
them: a mention by name, a reply to their message, and (new) a mention of a
role they hold or of `@everyone`. `GET /notifications` lists them newest first
in the usual array-plus-cursor dialect, and `GET /channels/unread` gains a
per-channel `mention_count`. A notification is read when the member's read
marker for its channel has passed it, so there is no second read state and
every device agrees. Rows go with their message, with the membership (the
`exit.rs` cleanup), and after 30 days. Capability `notifications.inbox`.

The clients show it in three places, identical on web and desktop:

- **Counts, as Discord does.** A red number on a channel, a hub tab, a folder
  and "Hubs · N" counts only mentions and replies; messages that are not for
  you show a white dot with no number. The rule of 2026-11-03 holds: a
  notification is counted in exactly one place in the bar, so the new
  Activity button carries no number of its own.
- **Activity**, a fixed button beside the DMs button: one list across every
  hub, filtered by all / mentions / replies and by unread, with "mark all
  read". A hub that does not answer is named in the list with a retry, never
  dropped in silence.
- **A summary at start**, when anything arrived while the client was closed:
  a Windows notification on desktop, a browser notification on web when
  permitted and an in-app notice otherwise.

The design is the canvas "Wavvon — notifiche: numeri sugli hub e pannello
Attività" (claude.ai artifact, private to the maintainer).

**Why.** A desktop client that is closed hears nothing, and neither does a
browser that is not running; Web Push only narrows the gap. Discord and Slack
close it by fetching what was missed at start. Today the client keeps the
"there is a mention" mark in memory, built from live events only: after a
reload or a restart a hub shows its unread count and loses the fact that
somebody asked for you.

**Alternatives.** *Queue them on the home hub*: mentions and replies are
community state, and the two-axis rule keeps them on the hub where the message
lives; forwarding them home would ship a member's activity to a second server.
*Close-to-tray and autostart on desktop instead*: real-time delivery while the
app runs, still nothing after a quit; it stays a possible later addition, no
longer the fix. *Only the Activity list*: the user rejected it, because the
per-hub numbers are where people look. *A number on Activity too*: counts the
same mention twice in one bar.

**Tradeoff.** One table and a fan-out at send time on each hub, bounded by
the members a message names; a client asks every joined hub at start, which it
already does for unread counts. Role and `@everyone` mentions are a feature of
their own: a role is mentionable only when the admin marks it so, and
`@everyone` needs a permission, or any member could ping a whole hub.

**Outcome.** Wavvon-server and Wavvon-clients issues.

## A hub keeps several themes, and wears one

**Decision** (2026-12-07, with the user, while designing the theme editor,
Wavvon-clients#630): a hub holds a collection of themes instead of one, with
exactly one **in use**. Members who chose "Use each hub's theme" see the one
in use, and only that one for now; letting members pick any theme the hub
offers is in [future-features.md](future-features.md). The hub settings page
shows the collection as the same tiles as Settings › Aspetto: a pencil opens
the editor, a ⋯ menu holds Use, Duplicate, Export, Delete, and "+ New theme"
starts from empty, a theme of one's own or a file. "Replace from file"
disappears: a file creates a new theme.

**Why.** Nothing in the design asked for one theme; it was how the first
version was built (`PUT /hub/theme` replaces). With an editor, one slot means
a seasonal theme overwrites the usual one and has to be rebuilt every year.
Languages already work as a collection, and the two pages sit side by side.

**Alternatives.** *Keep one theme and let the editor export a backup*: the
admin carries files around to do what a list does. *Let members choose among
the hub's themes now*: a second picker per hub before anyone has asked for it.

**Tradeoff.** A list, an in-use marker and a capability on the hub, and a
client that branches on it; a client without it keeps reading the single
theme, which is the one in use.

## A hub offers languages, it no longer picks one

**Decision** (2026-12-06, with the user, during the settings QA): the hub's
default language is removed (`default_language`, `PUT /hub/languages/default`,
`default` on `GET /hub/languages` and on `/info`). The client starts in the
user's browser language, English when it does not ship that one, on every
build. A hub still uploads packs; they appear in the user's language list, and
the hub build tells a newcomer once, in their own language, which languages
the hub offers, with a way to switch. Supersedes the default-language part of
[language-packs.md](language-packs.md) §3 and of "Language packs ride the
theme mechanism" below.

**Why.** Someone opening a hub's site for the first time could land in a
language they cannot read, and the way out (Settings › Aspetto › Lingua) is
written in that same language. The user's choice already won, but only once
the user knew how to make it; the first screen is exactly when they do not.

**Alternatives.** *Keep the default and explain it on the settings page*: the
admin would understand it, the newcomer it lands on still would not. *A
language switcher on every screen*: permanent chrome for a one-time choice.

**Tradeoff.** A hub whose members mostly speak a pack's language makes each
of them switch once. The one-time offer keeps that to a click.

**Outcome.** Wavvon-server and Wavvon-clients issues.

## The farewell message is removed, like the welcome banner

**Decision** (2026-12-06, with the user, during the settings QA): the
operator-written farewell (`farewell_label`, shown in the dialog where someone
removes a hub from their device) is removed: the setting, its field on `/info`
and `PATCH /hub`, the Comportamento section and the dialog's attributed quote.
This supersedes the farewell part of "Removing a hub" below and the move of the
farewell to Comportamento in "Settings A2".

**Why.** It is the welcome banner's twin and outlived it alone. It is read once,
by someone already on their way out, and as a single line of plain text it did
little; an empty field already turned it off, but the page did not say so and
it read as a required field.

**Alternatives.** *Keep it and make it worth having*: a switch, multi-line text,
a preview of the dialog, and a link back in ("the door is always open").
Plausible as a way to win back someone leaving, but nobody asked for it, and a
hub-written message at the moment of leaving is exactly where the old entry
warned a hub has an incentive to mislead.

**Tradeoff.** A hub loses its one word at the exit. The dialog keeps the app's
own words, which were always the part that mattered.

**Outcome.** Wavvon-server and Wavvon-clients issues, linked from the
shipped-log entry once built.

## A bound invite seats a program approved, and lets it say what it needs

**Decision** (2026-12-05, with the user, for the Programmi page of
[settings-redesign.md](settings-redesign.md)): a member seated through an
invite bound to its key may set its app profile and needs (`PUT /me/app/profile`,
`GET /me/app`) without holding `apps.register`, and redeeming such an invite
seats it `approved`, skipping `require_approval` and the join application. The
hub records the seat as `users.bound_invite_seat`, cleared when the membership
ends. Capability `apps.boundinvite`. This amends "A bot is a client like any
other", where a member running a program had to hold `apps.register` before it
could register anything, and "One form engine, two forms", where an invite and
an application could both be required: for a bound invite they no longer both
apply.

**Why.** The page adds a program in two steps, its key and then a single-use
invite bound to it, and promises that it enters with no form and no approval
and that its needs appear as soon as it does. With the old gates it could not:
the invite gives no role, so the program could not declare itself and never
appeared in `GET /admin/apps`; and on a hub with approval on it sat in the
queue behind a form it cannot fill. The admin who pasted the key has already
made the decision both gates ask for, which is the same argument that already
exempts a bound invite from the admission puzzle.

**Alternatives.** *Grant `apps.register` with the invite* (`grant_role_id`):
hands commands, embeds and launch cards out before the admin has seen what the
program asks for. *Let every member declare a profile*: anyone could list
themselves as a program on the admin page. *A separate "program invite"
kind*: a second admission path, which is what the bot removal took away.

**Tradeoff.** A person given a bound invite also skips the approval queue and
the application, and may declare a profile that grants nothing. Accepted: the
admin named that person's key, and nothing they declare holds power until
Concedi. A ban-evasion match still holds the joiner pending.

**Outcome.** Wavvon-server#541, for Wavvon-clients#590.

## Settings A2: every setting open on its page, one menu, one Save

**Decision** (2026-12-05, with the user): the user settings and the hub
settings are redrawn as [settings-redesign.md](settings-redesign.md) shows,
screen by screen. One grouped menu per side whose labels are the page titles;
every setting open on its page, with a second level only for one item of a list
or for expert audio; one draft and one Save notice for every page, Raid lock and
actions on a person being the only immediate ones. The profile is one card edited
in place, which absorbs the Stemma e badge page. Emoji, Sticker and Soundboard
are three pages with three permissions. The crest becomes a section of Badge e
stemma with its levels edited inline, superseding the third tab and the level
dialog of [hub-crest.md](hub-crest.md). The welcome banner is removed and its
two neighbours move: the waiting-room text to Chi può entrare, the farewell
message to Comportamento.

**Alternatives.** *B, a summary that opens on what needs doing* and *C, a list
and detail split*: both further from what members already know. *A as first
drawn*: every page open, but crowded; A2 is A with fewer, calmer sections.

**Tradeoff.** Long pages scroll instead of hiding parts behind "Open"; the
menu grows to 24 hub entries, which search and grouping carry.

**Outcome.** Building; the images in `assets/settings-redesign/` are the
requirement, and a pull request lists every element of its screens.

## Alliance roles: names shared, holders vouched by their hub, powers set by the channel's owner

**Decision** (2026-12-05, with the user): a visitor from an allied hub no longer
gets `@everyone`'s permissions on a shared channel. An alliance has a shared
list of **alliance roles**, managed by whoever holds `alliances.manage` on any
member hub. The visitor's home hub states, in what it signs for its member,
which of those roles they hold. The hub that owns the channel grants each
alliance role any **channel-scoped** permission in that channel's permissions,
moderation included; hub-scoped permissions (ban, hub kick, roles, invites,
settings) are never grantable. Every visitor holds the base role **Alleati**.
The per-share policies `voice_remote_join` and `forum_remote_write` fold into
these permissions, so sharing a channel is only add or remove. Extends "Alliance
permissions: one hub permission plus a per-alliance grant list" below, which
still decides who manages an alliance; supersedes its per-share policies.

**Alternatives.** *Keep `@everyone`*: a hub cannot let its own members write
where allies only read. *One "Allies" pseudo-role*: one level for everyone
from outside. *Roles that carry their own permissions across hubs*: another
hub's admin would decide what happens in your channels. *A per-role filter of
which hubs to trust*: rejected by the user, an admin's grants are the admin's
business.

**Tradeoff.** A new signed statement from the home hub, mirrored in every
client, and a role list replicated across member hubs.

**Outcome.** Built in Wavvon-server#512 (capability `alliance.roles`); client
screens in Wavvon-clients. Two details the decision left open: the home hub's
statement rides its own authenticated hub session on relayed calls and is part
of the signed payload in the voice grant, and sharing a channel for the first
time gives "Alleati" read, write and join-voice there, so a share is usable
before its owner opens the channel's permissions.

## No message leaves a hub unannounced

**Decision** (2026-12-05, with the user): the **auto-moderation webhook is
removed**. It POSTed every channel message, before storing it, to an
operator-chosen URL, and nothing told the members; part (2) of "Moderation
enhancements" in [decisions-archive.md](decisions-archive.md) is superseded. An
**outgoing webhook** that receives message content stays, and the hub card says
so to everyone: "I messaggi di #canale vengono inviati a dominio", derived from
the subscriptions, not a setting the admin can turn off.

**Alternatives.** *Keep the filter and disclose it*: blocking before
publication is the only thing lost, and a program with moderation rights
deletes right after, as a visible member. *Restrict outgoing webhooks to events
without content*: loses what they are for.

**Outcome.** Wavvon-server#508, #509; Wavvon-clients#577, #578.

## A program says what it needs; the admin grants it in one click

**Decision** (2026-12-05, with the user): a program lists the permissions it
needs in its app profile. Settings › Programmi shows the list with ✓ or
Concedi; Concedi adds the permission to a role created for that program and
named after it. The request grants nothing by itself, so there is still one
grant system, the roles ("A bot is a client like any other"). Each program gets
its own role instead of a shared one.

**Alternatives.** *A free-text message from the program*: the admin cannot
see what is missing. *A Discord-style add link carrying permissions*: more
machinery than the list needs.

**Outcome.** Wavvon-server#507 and one issue per SDK.

## Clip length and emoji rights are the operator's

**Decision** (2026-12-05, with the user): the soundboard's maximum clip
duration becomes a hub setting (default 10 s, 1–60 s, the byte cap following
it), as the clip count already was on 2026-11-22; the client cuts a clip from
any audio file and uploads only the piece. Custom emoji get their own
permission, `emojis.manage`, instead of sharing `hub.appearance` with the
theme, so emoji, stickers and sounds can go to three different people.

**Outcome.** Wavvon-server#510, #511; Wavvon-clients#579.

## A crest is worn by choice and drawn by its hub

> **Partly superseded 2026-12-05** by "Settings A2" above: the crest is edited
> in a section of Badge e stemma, not in a third tab with a level dialog.

**Decision** (2026-12-04): a hub can give its members a **crest**, a small mark
shown next to their name on every hub they are in; a click opens the **hub
card**. The right to wear it is membership; its levels, if any, are the levels
of one badge from the hub's catalogue, so the crest has no rules of its own.
Each level is drawn freely, with a simple editor (emoji, up to 10 characters,
background) or as the hub's own image capped at 4:1, so a crest never has to
shrink or vanish: a long name truncates first. A member wears one crest or
none, chosen once for the account. The hub showing it asks the crest's hub for
the member's level, caches the answer and the images, and applies its own
policy (all, allies only, none, plus a block list). The hub card is one
component, used both for the invite landing and when a crest is clicked, and
it is edited in place in General › Identity. Hub settings move to an explicit
Save in one shared notice (clients#567). Design: [hub-crest.md](hub-crest.md).

**Alternatives.** *Discord's server tag, an emoji and four letters*: one fixed
shape for every hub, nothing to grow into. *A pill with rank pips*: the pips
were arbitrary and duplicated thresholds the badge already holds. *A shield or
a banner* (proposals B and D): heavier in a member list and harder to keep
readable at 18 px. *A signed crest certificate the member presents*: a new
envelope to version and verify, when the crest's hub can simply be asked, as
admission already asks issuers for portfolios. *A compact icon for narrow
columns*: a second asset per level for one place; the 4:1 cap makes it
unnecessary. *A separate preview per surface* (invite landing and card): two
things to keep in step showing the same facts.

**Tradeoff.** A displaying hub depends on the crest's hub answering; when it
does not, the crest stays as last seen, marked unverified, rather than
disappearing. A look-alike hub can copy a crest's look, so the verified name
and address of the crest's hub are always one hover away. Spoken languages
become a new hub setting.

**Outcome.** Designed; not built.

## Leaving a hub, by choice or not, leaves only the record behind

**Decision** (2026-12-03): leaving, a hub kick and a ban end membership the
same way. Afterwards the hub keeps the person's display name and what they
wrote (messages, posts, replies, poll votes, audit entries) and nothing that
lets them act or be reached there: profile fields, sessions, push
subscriptions, DM group seats, DH keys, event RSVPs, raised hands, the
certificates this hub issued them, its conditional badges, the programs and
webhooks they registered, and the home-hub services it ran for them
(encrypted prefs, pairing offers, recovery settings) all go. Badges kept for
good stay in their portfolio: "won the August tournament" stays true after
they leave, and shows again if they come back; a moderator who thinks one was
not earned revokes that badge on its own. Badges given by hand or by a
program are kept for good. Each exit still sends its own hub event
(`member.left`, `member.kicked`, `member.banned`), so a program can hide the
person from what it keeps, a leaderboard for instance, and show them again on
`member.joined`. Every former member looks the same
to other members, whatever the cause: their name, marked as no longer a
member, with no avatar, profile or Message action. Only moderators see why
and when.

There are two kicks. A **voice kick** takes someone out of a voice room and
nothing else; they may rejoin a moment later. A **hub kick** is a ban that
lasts no time: membership ends as above, and coming back means the front
door again, with invite, proof-of-work, approval and certificates. The PoW
floor is checked at that door only; a seated member is never re-gated by a
later change to it.

**Alternatives.** *Keep the profile of a kicked or banned member, as before*:
a hub that ejected someone went on serving their avatar and bio to anyone who
clicked their name. *Blank the name on leaving, as leaving used to*: a display
name is not sensitive and anyone can pick the same one, while a history of
nameless messages is unreadable. *Show "banned" to everyone*: a public mark
of a moderation decision whose reasons other members cannot see. *Keep
home-hub services through a ban*, since they are identity rather than
community: a hub that wants nothing to do with someone owes them no service,
and an identity can name several home hubs ([home-hub.md](home-hub.md)).

**Tradeoff.** A member whose only home hub bans them loses their synced
preferences and pending pairings there and has to name another home hub; the
keys themselves live on their devices and are untouched. A kick now costs as
much as a ban that expires at once, so moderators who only want someone out
of a room use the voice kick.

**Outcome.** Designed, not built.

## A presented certificate admits only after its issuer confirms it

**Decision** (2026-11-28): a certificate a joiner presents at
`/auth/verify` no longer earns the certified fast lane by itself. It names
the issuer to ask first; the receiving hub pulls that issuer's live
portfolio for the subject (at the configured `cert_issuer_urls` address,
or else at the `issuer_url` the cert signs) and admits only on what the
issuer still lists. Supersedes "The pushed path stays as the fast path" in
[hub-certifications.md](hub-certifications.md) §11.

**Alternatives.** Keep a revocation set per trusted issuer, synced from
`/certs/revocations`, and check presented certs against it: no network hop
at admission, but a second sync loop that is only as fresh as its last
poll (the existing worker runs every six hours), and the revocation list is
unpaginated.

**Tradeoff.** Every fast-lane admission now needs the issuer reachable
(2 s timeout, answers cached 10 minutes). An unreachable issuer means the
usual way in, never a pass. Within a farm the call is loopback.

**Outcome.** Built (Wavvon-server#477, fixes Wavvon-server#469): a copy kept
after a ban on the issuing hub (which revokes since #463) no longer gets its
holder past invite_only, approval, PoW and the challenge.

## The role list hides the owner and orders everyone like any role

**Decision** (2026-11-27): hub settings › Roles no longer lists the owner
role, and `everyone` takes a place in the role order (`PUT /roles/order`
accepts it, capability `roles.order.everyone`), so an admin can rank a role
below it.

**Alternatives.** Keep both pinned at the two ends, as first designed: the
owner row is there on every hub and nothing about it can be edited, and a
fixed `everyone` forbids a role ranked under the base one, which an admin
asked for.

**Tradeoff.** A role below `everyone` outranks nobody: priority decides who
can manage whom, and every member already holds `everyone`. Old clients
leave `everyone` out of the order they send, and the hub keeps it where it
is.

**Outcome.** Built (Wavvon-server#468, Wavvon-clients#533).

## Block is the only per-person control

**Decision** (2026-11-27): Ignore is removed and Block covers everything it
did and more: a blocked person's messages are hidden, they cannot DM you,
their voice is muted for you, their soundboard clips make no sound, chip or
burst, they never light up as speaking, and their mentions do not notify.
The block confirmation is an ordinary toast with Undo, no longer the red
hub-error banner. Design: [block-mute-ignore.md](block-mute-ignore.md).

**Alternatives.** Keep both, as designed (Ignore chat-only, Block severing):
the two differed in ways nobody guessed from the names, and someone who
does not want to hear from a person wants all of it. Make Ignore silence voice
too: two names for nearly the same act.

**Tradeoff.** The softer "noisy in chat, but still let them DM me" case
loses its control. Alpha: an existing ignore list was dropped rather than
converted into blocks, which a user might not have meant.

**Outcome.** Built (Wavvon-clients#521).

## A certificate is a fast lane into a hub, and a badge never opens a door

**Decision** (2026-11-27): certificates gain a type from the issuing hub's
catalogue, and only certificates count for admission: a badge (a cert with a
`label`) never does, which closes a hole where any badge from a trusted hub
admitted its holder. An admin trusts whole hubs, or specific hub and type
pairs. A newcomer matching either skips the lobby, approval and challenges;
everyone else comes in the usual way, or is refused on a strict hub, by the
admin's choice. A separate switch lets a trusted certificate stand in for an
invite. Replaces `cert_mode` and `cert_require`. Design:
[certified-admission.md](certified-admission.md).

**Alternatives.** Keep `cert_mode` as a gate (`none` / `any` / `trusted`): a
hub had to choose between refusing the uncertified and ignoring certificates,
with nothing in between. Trust whole hubs only: an official hub that issues
many kinds of certificate could not be trusted for one of them. Keep the
property rule (`cert_require`): a type named by the issuer says the same thing
and can be picked from a list.

**Tradeoff.** The type is a new field in the hub-signed certificate payload;
appended as an optional field, certificates already issued keep verifying.
`cert_mode` and the property rule go, so a hub configured with them falls back
to no fast lane until its admin sets the new lists.

**Outcome.** Designed, not built.

## Badges are a catalogue the hub, its rules and its programs award from

**Decision** (2026-11-27): a badge becomes an entry in the hub's catalogue (name, icon, description, how it is earned) instead of free text typed on each grant. It is earned by hand, by a rule the hub checks (membership age, presence, chat, voice, role held, with levels, kept or conditional) or by a program holding `badges.programs`, which can create and award its own badges so a tournament runs without supervision. Every award is still the signed badge cert of [hub-certifications.md](hub-certifications.md), so badges stay portable and revocable. Design: [achievement-badges.md](achievement-badges.md).

**Alternatives.** Keep one-off grants and add a bulk form: still no way to reward time or activity without someone counting by hand. Let the hub measure bot play itself: the hub does not know what a game or a win is, and the program does. A single badge per threshold ("1 month", "1 year" as separate badges): a portfolio full of stale tiers; levels replace the previous cert instead.

**Tradeoff.** The hub starts keeping running totals it never kept (presence time, voice time, chat counters), and programs get a way to put things in members' portfolios, bounded by a per-program cap, a grant rate limit and admin deletion. A message counter rewards spam, so the chat rule can count active days instead.

**Outcome.** Designed, not built.

## Who is on a voice room's stage is the room's, not each viewer's

**Decision** (2026-11-27): the stage of a voice room (who is pinned) is held
by the hub and is the same for everyone in the room. A member holding
`voice.stage` (channel-scoped, so it can be one room's) pins and unpins;
anyone may step off the stage themselves.
The hub keeps the pins in memory for one voice session: a pinned member who
leaves loses their pin, and an empty room loses its stage. Clients keep their
own order for the grid of everyone else.

**Alternatives.** Pins as a viewer's preference, which is how the stage
started: kept per device in local storage, so a host running an event could
not put the speaker on everyone's stage, and the pins outlived the call.
Persisting pins per channel: a stage is about who is speaking now, and a
standing pin would put someone on the stage of a room they are not in.
Gating pins on `moderation.mute`, as the first cut did because it already
runs the floor: running a stage is not moderation, and an event host would
have needed the power to mute people to put a speaker on stage.

**Tradeoff.** A member can no longer pin someone just for themselves; the
grid order stays theirs. A hub restart clears every stage, like it clears
talk grants.

**Outcome.** `voice.pins` capability; Wavvon-server voice pins PR and the
clients PR that follows it.

## Cameras stay peer-to-peer and show in their owner's tile

**Decision** (2026-11-22): a camera in a voice call keeps travelling over the
peer-to-peer video session (`video_offer`/`video_answer`, one
RTCPeerConnection per pair) and is shown in its owner's tile of the voice
room: on the stage, and everywhere while the room has 12 people or fewer;
otherwise the audience tile carries a CAM badge. The in-page floating window
(web) and the active-speaker grid (desktop) are gone.

**Alternatives.** Send cameras through the hub's live relay as
`kind: "webcam"` streams, which the stage already knew how to open:
it scales to big rooms because each sender uploads once, but it adds the
MediaRecorder latency of a few hundred milliseconds and shared the
late-viewer freeze of Wavvon-clients#486. Keep the floating window as a
fallback.

**Tradeoff.** Peer-to-peer means each sender uploads once per viewer, which
grows with the room. The design already limits what opens to the stage and
small rooms; a big room that needs every camera is the case that would move
cameras onto the relay.

**Outcome.** Wavvon-clients#488.

## Free layout on the voice stage, mirrored by a picture-in-picture window

**Decision** (2026-11-22, the user's call): the voice stage gets a "Free
layout" option beside the grid of "Client layout: hub tabs with pinned
folders, a stage and an audience in voice, media on request" (below), which
stays the default. In free layout a member places and sizes each stage tile
(cameras, pinned avatars, opened lives) where they want. There are exactly
**two layers**, lives and people: tiles on one layer never overlap each
other, a camera may overlap a live, and the member picks which layer is on
top. Positions are percentages of the stage, kept per member on the device
like pins. The audience stays a grid.

The room's picture-in-picture is a **read-only copy of the stage as the
member arranged it** (grid or free), or of everyone in the call when there
is no stage. It uses Document Picture-in-Picture only, opens only on
request, and is disabled with an explanation where the browser lacks the
API. The in-page floating camera window (`VideoPipWindow`) goes away: cameras
belong in their owner's tile.

**Alternatives.** Arrange the picture-in-picture window itself, which needs
drag handling inside a second document and a second layout to keep in step.
One picture-in-picture window per kind (cameras, lives), which browsers do
not reliably allow: one Document Picture-in-Picture window per tab, and a
browser may close one when another opens. Free overlap with any z-order,
which turns a layout into a compositor (OBS already exists). Keeping the
in-page floating window as a fallback for browsers without the API.

**Tradeoff.** "Nobody moves" from the stage design holds for the grid only:
in free layout the member moves tiles, and nobody else does. Two layers mean
two lives cannot overlap and neither can two cameras, which is a limit and
the point. Safari and Firefox for Android get no picture-in-picture at all.

**Outcome.** Wavvon-clients#488 (cameras in their owner's tile),
Wavvon-clients#496 (free layout), Wavvon-clients#495 (picture-in-picture).

## Passkeys removed

*(2026-12-18: partly reversed by "Identity control: a stable id, one master
device, recovery by guardians" at the top of this file. Passkeys return as a
recovery factor, verified at the home hubs, not as sign-in.)*

**Decision** (2026-11-21, the user's call): passkeys leave the hub and both
clients. They come back as a new design if somebody asks for them.

Passkeys were brought in to carry the identity: the PRF output would be the
seed, so a user could keep it in Bitwarden or another password manager
instead of copying 24 words, the way crypto wallets work. That path was
removed on 2026-07-19 ("Passkey PRF output is the identity entropy", and the
status notes in [webauthn-auth.md](webauthn-auth.md)) when the providers
could not serve it. What stayed was a different, smaller thing: a credential
that signs in to one hub from that hub's own page, restoring nothing. It was
kept by inertia, and it is what Wavvon-clients#40 (registration from the
desktop) was trying to extend.

**Alternatives.** Keep the per-hub sign-in and close only #40. Register from
the desktop by handing off to the system browser, which needs a new
session-transfer token for a credential the desktop never uses. A native
platform-authenticator plugin, which on macOS requires every hub to publish
an associated-domains file naming our app. Re-run the PRF provider matrix
and restore the identity path.

**Tradeoff.** Someone who signed in to a hub's page with a passkey now signs
in with the identity they hold (phrase, backup file, or a paired device), as
every other client already does. In exchange the hub drops four
unauthenticated auth routes, a table, a relying-party setup at boot that had
already taken a farm down once, and webauthn-rs with OpenSSL and rsa under
it. Reviewing those routes found that registration accepted any identity
from the request body; that was fixed (Wavvon-server#436) before the removal.

**Outcome.** Wavvon-server#437, Wavvon-clients#479; #40 closed as not
planned. The PRF design stays in [webauthn-auth.md](webauthn-auth.md).

## Discovery drops Next.js

**Decision** (2026-11-21, the user's call): Wavvon-discovery leaves Next.js
for Hono on Node, with React used only to render HTML on the server. Pages,
URLs, the API and the look are unchanged.

**Alternatives.** Keep Next.js and set `agentRules: false`, which stops the
immediate annoyance (Next 16 writes an `AGENTS.md` into the repo whenever an
AI agent runs `next dev`, and restores it if removed). Drop React as well, for
plain templates or `hono/jsx`: lighter still, but every component would be
rewritten instead of moved.

**Tradeoff.** The routing table, security headers, CORS, font hosting and the
docs cache that Next provided are now about 170 lines in `src/server.tsx`
and `src/lib/docs.ts`, and nothing hydrates, so any interactivity is a few
lines of plain script. In exchange the site is twelve pages and fourteen JSON
routes with no framework moving under them: Next.js changed its API at every
major, and the filters-are-links design never used what it was for.

**Outcome.** Wavvon-discovery#38. Superseded the one-line opt-out, #37.

## Voice transport v3: WebRTC data channels behind a transport port

**Decision** (2026-11-20, the user's call): voice leaves WebTransport for
WebRTC, using unordered, non-retransmitting **data channels** that carry the
existing sealed packets unchanged, and every implementation splits voice logic
from a transport port so the next change is an adapter. Design:
[voice-transport-v3.md](voice-transport-v3.md). No release until it lands.

**Alternatives.** Stay on WebTransport and patch the codepoints
(BiagioFesta/wtransport#340): cheap, but the protocol is an IETF draft still
changing, and Node, .NET and Java have no client, so voice stays missing from
three SDKs. WebRTC audio tracks (RTP) instead of data channels: the browser's
media stack for free, but it replaces our codec, crypto and jitter buffer and
needs encoded transforms to keep E2E; data channels change only the transport.

**Tradeoff.** About one to two months across hub, web, desktop and six SDKs,
and the hub runs a small WebRTC endpoint (ICE-lite on the same single UDP
port, DTLS per peer) instead of a QUIC listener. Operators see no change. In
exchange voice sits on a finished standard with libraries everywhere, and the
transport no longer leaks into the logic.

**Why the earlier choice went the other way.** "Voice transport v2" below
rejected WebRTC because "voice is hub-relayed by design" — but no decision
ever made voice hub-relayed: it was how the first UDP relay was built, and the
June web-voice entry had named WebRTC "the right answer for a future P2P
upgrade". The v2 entry weighed implementation simplicity and checked browser
support; it did not weigh that the standard was a draft. From now on, the
maturity of a standard and of its ecosystem is an explicit criterion for any
dependency the product rests on, beside simplicity.

**Outcome.** Tracked in issues on Wavvon-server, Wavvon-clients and the SDK
repositories. Private calls without a hub channel become possible on the same
port ([future-features.md](future-features.md)).

## Voice transport stays on `wtransport`; we contribute upstream and fork if it stalls

> **Superseded the same day** by "Voice transport v3" above: WebTransport is
> being removed. The upstream PR stays useful to others; nothing here is
> carried into the hub.

**Decision** (2026-11-20): the hub's voice relay and the desktop/Rust SDK
voice clients keep `wtransport`. It is essentially one maintainer's crate
(BiagioFesta: 395 of ~460 commits), but it is the thin WebTransport/HTTP/3
layer only (~13k lines with `wtransport-proto`); QUIC and TLS underneath are
`quinn` and `rustls`, both widely maintained. We fix what we need upstream
ourselves (BiagioFesta/wtransport#340 announces `SETTINGS_WT_ENABLED` and
accepts `webtransport-h3`, for Wavvon-server#417), and if the crate stops
moving we fork it and carry it.

**Alternatives.** `h3` + `h3-quinn` + `h3-webtransport` (hyperium, about
three active maintainers): its README calls it "very experimental", nothing
has been released since May 2025, its WebTransport issues include session
close and a wrong `session_id()`, and it has **no client**, so the desktop
client and the Rust SDK would stay on `wtransport` anyway. Writing our own
WebTransport stack: more code to own than the fork we would fall back to.

**Tradeoff.** One person's review pace gates upstream fixes (several PRs
there have waited since August), so a fix we need urgently may have to ride
a `[patch.crates-io]` on a pinned commit of our fork for a while. In
exchange the voice path stays on the only Rust WebTransport crate with both
a client and a server, over `quinn`.

**Outcome.** BiagioFesta/wtransport#340, verified against
`quic-go/webtransport-go` v0.11.1 (refused before, datagram round trip
after). Clients on `webtransport-go` >= 0.12 additionally need QUIC
`RESET_STREAM_AT` from `quinn` (quinn-rs/quinn#2954), which no WebTransport
crate can provide on its own; until then the Go SDK keeps its draft-02
client. Revisit `h3` when `h3-webtransport` ships a client and a recent
release.

## A mini-app moves its own user in voice through the client

**Decision** (2026-11-16): a mini-app frame sets its user's proximity-voice
position by posting `wavvon:setVoicePosition` to its own client, which checks
that the user is in voice in the mini-app's room and sends the position on
its own voice socket through the room map's path, coalesced to one every
50 ms. The user sees that the app is moving them, and the room map yields
while it does ([mini-app-bridge.md](mini-app-bridge.md)). It is the only
request a frame may make of the client.

**Alternatives.** Let the frame's scoped socket send `voice_position_update`
itself, which needs a hub change (positions come only from the socket in
voice, and a mini-app session cannot join voice) and would make a mini-app
token a voice credential; or the first design's game-SDK surface (zone
creation, an `"auto"` zone bound to a game session, a `voice_zone`
capability), whose game sessions no longer exist.

**Tradeoff.** A client-side bridge has two implementations (iframe
`postMessage` on web, an injected listener plus one runtime-scoped Tauri
command on desktop) instead of one hub path. In exchange the hub and its
30 ms rule stay untouched, the token stays chat-only, and moving yourself
remains something only your own client does.

**Outcome.** Wavvon-clients#423. Zone creation from a frame and forwarding
others' positions to it are deferred; the app process can do both over its
own session.

## SDK voice and E2E DMs: the SDK offers the mechanism, the program sets the policy

> **Correction (2026-11-16, same day):** "every vector needed already
> exists" holds for voice only. The DM vectors pin signing bytes, not the
> encryption: the v1 key, the ratchet KDFs and the group ratchet and wrap
> have no shared vectors and live only in the clients. That server work is in
> [sdk-dm.md](sdk-dm.md) §6. Also: "C# and Java closed" means voice only;
> E2E DMs need no WebTransport and remain possible in C#, Java and
> TypeScript ([sdk.md](sdk.md) §8).

**Decision** (2026-11-16): a program joins voice exactly as a client does
([sdk-voice.md](sdk-voice.md)). It publishes its seed-derived DH key before
its first join and takes part in voice key distribution. No hub change and no
voice-only key. Because a published key makes both clients encrypt DMs to it,
E2E DMs ship in the same SDK release as voice. The SDK sends 20 ms Opus only
(anything else is inaudible to the desktop) and owns send pacing; everything
that is a choice (AFK moves, pin persistence, channel count, receive jitter
buffering) is left to the program, with events and hooks to make it.

**Why.** There is no cleartext voice: a participant without a DH key is
skipped by every key distributor, so a program without one can neither hear
nor be heard. **Alternatives:** a cleartext voice path for programs, which
would let the operator listen to any room with a program in it, undoing voice
E2E; a separate voice-only DH key, which is a new signed record type, three
mirrors and new vectors; or shipping voice alone and letting a voice program
lose its DMs, rejected because a DM-driven program is a use case in its own
right and the SDK should not take capabilities away.

**Tradeoff.** More per-language crypto in one release (DM envelopes on top of
the voice key wrap), paid once; the Rust SDK gets both from `wavvon-identity`.
The 20 ms rule is set by the desktop decoder, whose buffer holds exactly 20 ms.

**Outcome.** Rust first (Wavvon-sdk-rust#19), then Go, then Python after a
spike; TypeScript waits for WebTransport in Node; C# and Java closed. Every
vector needed already exists.

## `member.joined` means the hub; voice joins are `voice.joined`

**Decision** (2026-11-16): `member.joined` / `member.left` are published when
someone becomes a member of the hub or leaves it. The events that carried those
names, fired on joining and leaving a voice channel, are renamed
`voice.joined` / `voice.left` (same payload, `channel_id` kept).

**Why.** A welcome app needs to know about newcomers, and the only name that
says so was already taken by a different event. **Alternatives:** a new name
for the hub event (`hub.member_joined`) and leaving the voice pair alone, which
keeps a misnomer forever; or keeping both meanings under one name, which no
subscriber can disambiguate without reading `channel_id`.

**Tradeoff.** An app subscribed to the old `member.joined` for voice activity
silently stops getting it. Accepted in alpha; the hub advertises
`events.member.joined` so an app can tell which meaning a hub has.

**Outcome.** Every admission path goes through `admit_member`, which publishes
the event; `DELETE /me` publishes `member.left`.

## Language packs ride the theme mechanism, with the security strings locked

**Decision** (2026-11-14): a hub owner or a user can add a language to the
official client without a release. A `.wavvonlang` package carries one
language's strings; it installs, switches, is offered by a hub and is listed
in the directory exactly as a theme is, as a separate package. Design:
[language-packs.md](language-packs.md).

**Why now.** The entry in future-features.md waited for a fifth language and
for desktop delivery, because the measured cost of shipping catalogues was
small. That measured the bundle, not the feature: what an owner wants is to
offer the language of their community, and the theme work builds the whole
mechanism a pack needs.

**Why separate from themes.** The choices are independent (one theme, any
language), and a theme is safe precisely because it cannot change what the
interface says. Folding strings into themes would give every gallery theme
that power.

**The rules that make text safe**: the strings of the recovery phrase, backup,
key confirmation, pairing and security warnings are locked to the official
catalogue; a translation is never rendered as HTML; a translated string must
keep the English placeholders. *Found while designing it*: the client renders
seven translated strings as HTML today (`dangerouslySetInnerHTML` over
`t(...)`, Wavvon-clients `packages/ui`), harmless with catalogues we ship
and an injection point with one we do not. Those go first.

*Alternatives considered*: (a) **strings inside themes** — rejected above;
(b) **a hub setting that only picks among the shipped languages** — covers
nobody whose language we do not ship, which is the person this is for;
(c) **review packs before listing them** — the directory does not gatekeep
(decisions.md, "Every listing on the directory is signed"); the locked keys
are what make an unreviewed pack safe.

*Tradeoff*: a community translation can be wrong or stale. Missing keys fall
back to English and the picker shows coverage, so it degrades visibly.

## Themes are packages for the official client; the directory lists them in two sections

**Decision** (2026-11-14): a **theme** replaces the skin entirely: the skin,
the `.wavvonskin` format and its import go, with no migration (alpha). It is a `.wavvontheme` package (colours, icons, background, layout
options, font, sounds) for the **official Wavvon client**, with no code and no free
CSS. A user installs it, switches it and shares it as a file; a hub owner can
set one as the hub's default, and the user's own choice always wins. The
directory lists themes in two sections: **themes for the Wavvon client**,
which that client installs after checking a pinned hash, and **themes for
other clients**, which the author describes in free text and the directory
only lists. Design: [themes.md](themes.md).

**Why.** Colours alone do not let somebody make the client theirs: what people
mean by a theme (TeamSpeak calls them user themes) also moves icons, changes
how the channel and member lists look and puts an image behind the
interface. We want people on the official client, so the format targets it,
and the directory still lists themes made for other clients rather than
pretending they do not exist.

**No code is the line.** A theme from a stranger runs in the window that
holds the user's keys. Free CSS can draw "type your recovery phrase here" over
the interface or hide a warning; script can read the key. A theme therefore
picks values from closed sets the client defines, and layout changes only
among the variants the client implements. A layout no option covers is a
variant of the client, not a theme.

*Alternatives considered*: (a) **colours only, files only** (the entry below,
same day) — superseded within hours: it removed the gallery because skins
could not say which client they fit, and it answered a smaller question than
the one being asked; (b) **free CSS with a sanitiser** — rejected: a CSS
sanitiser that blocks overlays, `content:` and every exfiltration trick is a
moving target, and one miss is a phishing kit; (c) **themes for any client**,
with a vocabulary every client declares — rejected for now: it designs a
protocol for clients that do not exist, and it serves the goal of people
using the official client worse.

*Tradeoff*: a theme can only do what the client exposes. Every new layout
option is client work, and every theme gains it at once.

*Also found*: the skin gallery being replaced had been broken: discovery
accepted only the old base names (`calm`, `classic`, `linear`, `light`)
while the clients accept only `dark` and `light`.

*Supersedes* "The directory drops the skin gallery; skins travel as files"
(below) and [custom-themes.md](custom-themes.md) §11.

## The directory drops the skin gallery; skins travel as files

> **Superseded the same day** by "Themes are packages for the official client; the directory lists them in two sections" (above). Kept as the record.

**Decision** (2026-11-14): the discovery skin gallery is removed:
`/api/skins` in Wavvon-discovery and `SkinsGallery` in both clients. A skin
is shared the way it already could be: Export writes a `.wavvonskin` file,
Import validates it and previews it before applying, the synced settings carry
it to the user's other devices, and the full backup keeps it.

**Why.** Once a hub can serve a third-party client (the entry below), a skin
stops being universal: it is a map of the official client's CSS tokens, and
on a client with other tokens it does nothing or applies half. A gallery would
have to know which client every skin fits, and a client listing has no stable
id to point at (its id is the hash of its signed document, new on every
republish). That machinery buys a browse page few people used; a file passed
in a chat buys the same sharing.

*Alternatives considered*: (a) **tag skins with a token vocabulary**
(`"tokens": "wavvon/1"`) that client listings declare they accept: workable,
and the right shape if a gallery comes back, but a protocol for a feature with
no demand; (b) **keep the gallery for the official client only**: a directory
that silently means "for our client" is the gatekeeping the directory avoids.

*Tradeoff*: no place to browse skins strangers made. Accepted until somebody
asks for one; option (a) is the way back.

*Supersedes* [custom-themes.md](custom-themes.md) §11 "Discovery skin gallery".

## An operator chooses the web client a hub serves, from a pinned download

> **Superseded 2026-12-18** by "A hub hosts the client its admin names, and an
> invite offers the clients they list": one `WAVVON_WEB_CLIENT` variable, a
> network address downloaded once and kept instead of a required hash.

**Decision** (2026-11-14): the hub can serve a web client it fetches from the
internet, not only one already on its disk. Two settings name it:
`WAVVON_WEB_CLIENT_URL` (an `https` archive of a built client) and
`WAVVON_WEB_CLIENT_SHA256` (its hash). The hash is **required**: without it
the hub refuses to start. At boot the hub downloads the archive, checks the
hash, unpacks it into a cache keyed by that hash and serves it exactly as it
serves `WAVVON_WEB_CLIENT_DIR` today. A failed download or a mismatched hash
is an error, never a silent fallback to something else. Docker needs no
code: an image that copies its client into a shared volume, with the hub's
`WAVVON_WEB_CLIENT_DIR` pointing at that volume, is a compose example in the
operator guide.

**Why.** "Two web clients" (below) put the invite link on the hub's own
origin so the operator owns how people arrive. A directory setting already
let an operator serve any client, but only one they had built and copied onto
the box, which in practice meant only ours. Letting an operator pick a client
someone else publishes gives client authors a reason to build and advertise
one, and every such client advertises Wavvon with it.

**The constraint that shapes it.** A web client holds its users' private keys.
A hub that fetched "whatever is at this URL" would hand every identity on the
hub to whoever controls that URL, today or on any later boot. Pinning the hash
makes the operator's choice an exact build: the author cannot change the code
under them, and an upgrade is the operator changing URL and hash together.

*Alternatives considered*: (a) **a URL without a hash**, trusting TLS and the
host — rejected: it moves the trust from a build to a domain, and a compromised
release page would ship itself to every hub at its next restart; (b) **a
signature by the client's author instead of a hash** — deferred, not rejected:
it lets an operator follow a trusted author's releases, but it needs the key
distribution the directory catalogue below provides, and a hash works on day
one; (c) **only document the volume approach** — it covers Docker operators
and nobody running the binary.

*What stays the hub's*: the Content-Security-Policy. A third-party client must
run under the hub's CSP (Wavvon-server: `crates/hub/src/web_client.rs`, `HTML_CSP`), which is a security
floor, not a styling choice: inline scripts beyond the pinned hash, remote
script origins and framing stay forbidden. A client that needs more is a
client to change, not a policy to relax.

*Tradeoff*: an operator who pins a hash also pins every bug in that build
until they update it. Accepted; that is already the deal with the bundled
client and the image tag.

*Later*: a catalogue of clients in the directory (clients already publish
signed `.wavvonclient` listings), from which an admin panel picks a build and
the hub downloads and verifies it as above. Built when there is a third-party
client to put in it.

## Interim web hosting: the pilot on Cloudflare Pages, the nightly on GitHub Pages

**Decision** (2026-11-11): until there is a VPS and a final domain, the user
build ("Two web clients", below) runs as a **pilot** at `wavvon.pages.dev`,
built by Cloudflare Pages from Wavvon-clients `main`, so it follows releases.
A **nightly** of `develop` is published on every merge to GitHub Pages at
`wavvon.github.io/Wavvon-clients/`. Each carries a banner: the pilot says it
is a trial and that moving to the final client means bringing the identity
across; the nightly says it may break and wants a throwaway identity. The hub
build's handover points at the pilot (`USER_CLIENT_ORIGIN`).

This reverses a call made the day before, never written here, to leave the
user build undeployed until the VPS: a client people can open is worth more
for demos than one home for every public surface.

**Alternatives considered**: both channels on GitHub Pages. Every Pages site
of an organization shares the origin `wavvon.github.io`, so the nightly's
`develop` code would read and write the pilot's IndexedDB, where the
identity keys live. With no client data migrations in alpha, one schema
change on `develop` could corrupt pilot identities. Namespacing storage per
channel avoids the corruption but not the shared origin, and touches every
stored key. Two hosts give two origins for free. Cloudflare takes the pilot
because it can send headers (`_headers`, so the pilot gets the hub's CSP,
`frame-ancestors` included) and serves the app on every path, so it needs no
base-path support; the nightly accepts a `<meta>` CSP and a subpath. A
`*.workers.dev` address was rejected because it carries the account's
subdomain.

**Tradeoff**: identity storage is per origin, so the pilot's users must move
to the final domain explicitly: a banner pointing there, the existing
`postMessage` handover with the pilot as sender, the backup file as the
fallback, and a redirect only after a grace period, since an early redirect
strands anyone who has not moved. Hub images released meanwhile have
`wavvon.pages.dev` baked in as their handover target, so that host stays up
and forwards. Buying the final domain now and putting it in front of
Cloudflare would have avoided the move entirely; there is no name yet.

**Outcome**: pilot deployed 2026-11-11. Work in Wavvon-clients#38 (banner,
CSP, handover target), #379 (nightly) and #380 (the move to the final
domain).

## A peer's DH key is pinned on first use; a change blocks sending until accepted

> **Status (2026-12-18): amended** by "Every linked device reads and writes
> every DM" (top of this file). There is no single DH key any more. The pin is
> on the peer's master. A new device under it is a notice. A changed key for a
> known device blocks that device only, and a changed master blocks the
> conversation.

**Decision** (2026-11-09): each client remembers the first verified DH key it
sees for a peer (per account, on the device). A different key later, even one
the peer's identity key validly signed, is treated as a change: the
conversation shows a warning asking the user to check with the peer another
way, sending is off, and only "Accept the new key" lets it resume. Elsewhere a
changed key is refused rather than trusted: voice key distribution skips that
peer and their messages do not decrypt until it is accepted.

**Alternatives considered**: a warning that does not block sending, or a
prompt only at send time. Both leave the first message after a change going
to a key nobody looked at, and that message is the one an attacker who
obtained the identity key is waiting for. Not pinning at all, which is where
the signed record (Wavvon-clients#295) left things, stops the hub from
substituting a key but not anyone holding the peer's identity key.

**Tradeoff**: a false alarm costs a manual check. It should be rare: the DH
key is derived from the identity seed, so for one pubkey it never changes
legitimately, and restoring from the recovery phrase restores the same key.
A pin lives on one device, so a new device trusts on first use again. A peer
seated under different pubkeys on different hubs has one pin per pubkey.

**Outcome**: Wavvon-clients#349, both clients.

## A hub that changes key without its old key's signature is a new hub

**Decision** (2026-11-07): a hub is its Ed25519 key. When a saved hub's
address answers with a different key, the client follows only if the old key
signed the new one (the `rotate-key` endorsement in `/info`). Without that
signature it is a new hub at a familiar address: the old entry is dropped,
the client says the hub was reinstalled, and joining it is an explicit act
of the member's through the normal join flow, never automatic. Operators keep
the same identity across a reinstall by keeping `hub_identity.json`; a hub
already restarted under a new key can still be endorsed from the old file.

**Alternatives considered**: the new hub declaring "I used to be X". Anyone
who controls the address can say that, an expired domain bought back or a
hijacked DNS record, and would inherit the old hub's members and their trust;
only the old key can vouch for the new one. Following any new key at a known
address silently has the same flaw without even the declaration. Keeping the
old entry with whatever refusal the new hub returns (today's behaviour) is
safe but reads as a broken membership: the member sees "this hub requires an
invite" for a hub they were in, with nothing saying the hub itself changed.

**Tradeoff**: an operator who loses the key loses continuity, and every
member joins again; no support process can recover it, by design. An
endorsement keeps the hub in members' lists but does not restore membership
if the database was wiped too.

**Outcome**: the endorsement path exists (`Wavvon-server: rotate-key`,
`Wavvon-clients: rotationAppliesTo`). Planned:
[Wavvon-server#342](https://github.com/Wavvon/Wavvon-server/issues/342) for
the operator side and
[Wavvon-clients#312](https://github.com/Wavvon/Wavvon-clients/issues/312) for
the client side. Operator guidance: [hub-operator-guide.md](hub-operator-guide.md),
"Reinstalling or moving a hub". Found when a real hub was reinstalled
with a fresh key and a browser that had joined before it could not get in.

## Settings open as a modal over the app

**Decision** (2026-11-04): user settings and hub settings open in one large
dialog over the dimmed app (about 1100 by 860 pixels at most, full screen
under 768 pixels), on both clients. Escape, a click on the backdrop or the
close buttons dismiss it, and the app behind it stays where it was.

**Alternative considered**: settings as a full page in place of the app, as
before. Web drew it as a fixed overlay and desktop by swapping the layout
out, so the two clients already disagreed; and the web overlay was a child
of the main layout, whose height rule for the columns under the top bar
cut it 48 pixels short, with the composer showing underneath.

**Tradeoff**: less room than a full page for the widest hub settings
(members, roles, bans), which scroll inside the dialog. A backdrop click
can close it by accident. Almost every section saves as it goes; the
survey editor has a Save button, and a stray click drops an unsaved draft
there exactly as the close button always did.

**Outcome**: one `SettingsModal` frame in `Wavvon-clients: packages/ui`,
mounted on `document.body` so no layout rule reaches it, wrapping both
`SettingsShell` pages and `HubAdminPage`.

## Client layout: hub tabs with pinned folders, a stage and an audience in voice, media on request

**Decision** (2026-11-03): the clients get one layout, designed in a single
session and recorded here so the issues that implement it can point at one
place.

- **Hubs are tabs in a top bar, not a rail.** A member pins hubs *and
  folders of hubs*; pinned items are icon tabs (only the active one shows
  its name), a folder tab sums its hubs' notifications and opens a list
  ordered by most recent notification. Everything unpinned lives behind one
  "Hubs · N" button that behaves as the folder of the unpinned: it carries
  their notification total and opens a drawer listing them first, then
  folders and pinned hubs for management. **A notification is counted in
  exactly one place in the bar.** Global search (Ctrl K) and the member's
  avatar sit at the right of the same bar.
- **The avatar opens the user menu**: presence and custom status, one entry
  per settings section (the backup attention marker moves here from the
  gear), the device's accounts, help, about, shortcuts. The gear goes.
- **The channel sidebar starts with the hub's banner card** (name, members,
  online), then the channels, then the voice core: mic, deafen, leave. The
  member list groups people by role with a status line.
- **A voice channel shows people and media only**: no messages, events or
  composer. Pinned people and opened media form the *stage*; everyone else
  is the *audience*, in a fixed order (friends, then arrival), whose tiles
  shrink to a floor and then scroll. Nobody moves when they speak; the
  speaker lights up in place. The stage enlarges a tile in place (mosaic)
  and a separator gives the stage more room, down to an audience strip. With
  nothing pinned, there is no stage and no "audience" label.
- **Screen shares never open by themselves.** A "Live" tray of fixed width
  lists them, with search and filters past what fits; opening one puts it on
  the stage. Cameras open by themselves for pinned people, and for everyone
  only while the channel is small *(superseded by allied channels: a camera,
  a share's own included, opens only on a click)*.
- **Controls have one home each**: mic, deafen and leave in the sidebar
  (they must work while reading another channel); share, camera, whisper
  and soundboard as icon-only buttons with tooltips in the voice view.
  Fullscreen exists only on a stream tile.
- **Sharing quality is the sharer's choice** of resolution and frame rate,
  with the estimated upload shown; a hub may cap it.
- **Forum posts show as a list or a grid**, the member's choice.
- **Onboarding puts the place first.** Arriving from an invite, the inviting
  hub fills the left half of every step; the hub chooses its image and
  colours, and the client keeps a scrim under the text so any image stays
  readable. Arriving with no invite, that half explains Wavvon instead.
  The profile step is the full profile card, edited in place, and becomes
  the default profile every hub copies. A member with no invite picks
  interests and languages, kept on the device, and gets hubs from the
  public directory matched on tags and language, ordered by latency the
  client measures; each suggestion says why it was suggested. "Later"
  lands on an empty home with the same suggestions.

**Why.** Each rule came from a failure of the alternative. The old voice
view reused the text-channel layout and cramped the share under the tabs.
Auto-opening every stream is a flood vector: forty accounts sharing a fake
screen fill everyone's view and bandwidth, so *opening* has to be a
member's act, and *sharing* needs its own permission (today `voice.join`
is enough). A list that reorders around whoever speaks is unreadable at
forty people. Tabs read better than a rail and show notifications in
place, but forty tabs do not fit, which is what pinning and folders solve.

**Alternatives.** Separate host and viewer layouts (rejected: the sharer
should see what everyone sees). A dedicated "speaking now" row (rejected:
people jump between rows). Recent-hub tabs plus an "all hubs" panel, and
folders as the only tabs (both kept in part: the drawer is the former, the
pinned folder the latter). Mic and leave only in the voice view (rejected:
unreachable from a text channel).

**Tradeoff.** Opt-in media needs the hub to forward a stream only to the
members who opened it; today every subscriber to the channel receives every
stream's bytes. That is server work before the client rule pays off.

**Outcome.** Open. Implemented through Wavvon-clients and Wavvon-server
issues that link here.

## Attachments move to disk; a full disk expires the oldest, never refuses a member

**Decision** (2026-11-01): message and forum attachments leave the database
row for disk. The existing `POST /channels/{id}/upload` becomes the only way
bytes enter, `upload_files` is replaced by a per-upload `attachments` row over
a hash-keyed `attachment_blobs` table, and messages send `attachment_ids`.
The hub computes SHA-256 and dedups on it, and decides the type from magic
bytes, refusing only a name that contradicts them. Images are re-encoded to
WebP with the sticker pipeline; "send as file" keeps the original as a
download. Everything that is not a re-encoded image, **executables and SVG
included**, is accepted and only ever served as a download, under `nosniff`
and `default-src 'none'; sandbox`, and the client warns before downloading
an executable type. Retention is an operator setting, default never. At the
disk budget the hub expires the oldest attachments to make room; the upload
always succeeds. Existing inline attachments become "attachment expired"
tombstones rather than being converted, and uploaded banners must be
re-uploaded. Encrypted-DM attachments, which travel in the clear today, are
fixed first by implementing the existing spec (attachments inside the
encrypted plaintext); files on disk for DMs come later. Design:
[attachments.md](attachments.md).

**Why.** Base64 in `messages.attachments` adds a third to every file, bloats
backups and every message query, and stores whatever type the client
declared. The upload route already wrote to disk, so folding into it adds no
second route family.

**Alternatives.**

- *Keep the original beside the re-encoded image*: full quality on demand,
  but twice the disk, and the original still carries the EXIF location the
  re-encode exists to remove. Instead a member can **send an image as a
  file**: stored as is, served only as a download, with the client saying
  that location data stays in it.
- *No re-encode, strip metadata chunks only*: keeps JPEG quality, but leaves
  polyglot payloads and needs a stripper per format.
- *Refuse native executables and SVG at the hub*: the first draft of this
  entry. Rejected: gaming communities share mods and tools, and a ZIP carries
  an executable past any such check anyway. What makes a file dangerous to
  the hub's origin is being rendered, so the rule is that nothing but a
  re-encoded image is ever served inline, and the member gets a warning.
- *Block attachments on encrypted DMs until files on disk can be encrypted*:
  it stops the leak, but removes a feature the spec already describes how
  to provide inline.
- *Refuse uploads at the cap*: the simplest budget, but it blocks members
  for storage, which Wavvon does not do. *Per-member quotas*: rejected for
  the same reason, as for stickers.
- *Evict largest files first*: frees space fastest, but which messages lose
  their files becomes unpredictable. Age matches retention, so readers meet
  one rule.
- *Hash-addressed URLs*, as stickers have: they let anyone holding a file ask
  whether a hub has it, private channels included. The URL is the random row
  id instead.
- *Convert existing inline attachments*: a one-shot import through the new
  pipeline. Alpha allows breaking history, and tombstones cost one SQL step.

**Tradeoff.** On a small, busy hub, old attachments expire before retention
says so, and one member flooding uploads can push others' files out; that is
a moderation problem, handled by `messages.manage` and the message rate
limits, as with stickers. Existing attachments and uploaded banners are lost
at the upgrade. Executables reach members, guarded by a warning, not a
refusal. Encrypted DM attachments stay inline, under the per-message cap,
until their files can travel with the DM to the recipient's home hubs.

**Outcome.** Wavvon-server#249 carries the hub work and a clients issue the
rendering, gated on the capability `attachments.stored`. The encrypted-DM
fix is a separate pair of issues that does not wait for either.

## No GIF feature: links and attachments only

**Decision** (2026-11-01): Wavvon has no GIF feature: no provider, no hub GIF
library, no GIF search. GIFs keep working as they already do. A link to a GIF
shows through the link preview, whose image the hub fetches and re-hosts, so
no reader's address leaves the hub. A GIF file can be sent as an ordinary
attachment. This **supersedes** "GIFs come from GIPHY" (2026-10-31) below.

**Why.** A provider can only be used without exposing readers if the hub
proxies its search and media. GIPHY forbids proxying. KLIPY allows it only by
written agreement, per its integration requirements as quoted by third
parties. That arrangement is what Discord has: its clients talk only to
Discord, which proxies GIF search and media.

Without such an agreement, every **reader's** IP address goes to the
provider, not just the sender's. For an operator in the EU that is a GDPR
exposure: a German court awarded damages for passing a visitor's IP to Google
by embedding Google Fonts (LG München I, 20 January 2022, 3 O 17493/20). It
also breaks the rule that the hub is the only party a member has to trust.

A GIF library run by the hub would avoid the provider. But it starts with an
empty picker, and it puts the copyright and moderation burden of a public
media shelf on every operator.

**Alternatives.**

- *GIPHY*: client-side only. No proxying, caching or storing.
- *KLIPY without proxy approval*: readers' addresses go to KLIPY.
- *KLIPY with approval*: a written agreement that each self-hosted operator
  would have to obtain.
- *Stoat's Gifbox*: a GIF service hosted by Stoat
  (https://stoat.chat/updates/introducing-gifbox). Using it sends readers to
  a third party just the same.
- *A hub GIF library*, designed and dropped the same day: the cold start and
  the operator burden above.
- *Imgur*: image hosting, not a GIF picker.

**Tradeoff.** There is no GIF picker, which members of comparable platforms
expect. Stickers ([stickers.md](stickers.md)), link previews and attachments
cover the use; finding a GIF happens outside Wavvon.

**Outcome.** Wavvon-server#243 is closed as not planned, linking this entry.

**When to reopen.** If a provider appears that needs no account, key or
agreement, and that a hub can use without any reader's address reaching it
(it allows the hub to proxy search and media, or it can be self-hosted), a
provider is reconsidered in a new entry. Until then, no provider.

## Stickers: a personal collection, a copy on every hub that shows one

**Decision** (2026-11-01): admins publish sticker packs on their hub, and a
member saves any sticker they see into a personal collection. The collection
is a list kept in the encrypted prefs blob on the member's home hub(s), never
the bytes. When a saved sticker is sent on a hub that lacks it, **that hub
fetches it from the origin hub** (whose pack it belongs to), checks the hash,
and records the origin as verified. The copy is normalized to WebP and
deduplicated on the hash the hub computes, and the message references that
hub's copy. Clients never upload sticker bytes. The origin serves only its
own pack stickers, and only while its `stickers_export` setting is on (the
default). Three permissions govern it:
`stickers.packs.manage`, `stickers.external` and `stickers.moderate`. Every
limit is a hub setting, and none applies per member. Disk is split in two:

- packs refuse additions at their cap;
- chat copies never refuse a send, and the hub evicts orphans and then the
  least recently used copies instead.

Design: [stickers.md](stickers.md), [sticker-storage.md](sticker-storage.md).

**Why.** Members expect to carry stickers between communities, as on
Telegram, and communities expect to curate their own, as on Discord. In a
federated system the first wish only works if the message never depends on a
hub other than the one holding it.

**Alternatives.** *Reference the copy on the sender's home hub*: no upload and
no duplicate bytes, but every reader's client would fetch from a hub the
reader never chose, handing it their IP address, and the sticker would vanish
whenever that hub was down; the hub showing it could not moderate what it does
not hold. *Hub-local stickers only*: the simplest, and already how custom
emoji work, but it drops the half of the feature members asked for.
*An external sticker service*: one shared catalog would make discovery and
dedup trivial, but it is the central server Wavvon exists not to have, and
every send would leak to it.

*Merge perceptually similar images automatically*: it would save more disk,
but two different images can collide, so readers would see a picture the
sender never sent, and an attacker could craft collisions on purpose. It
stays a hint at upload, never a merge. *Per-member quotas*: rejected, because
a member must never be refused a sticker because of storage. A member
flooding new stickers to push other people's copies out is a moderation
problem, handled by deleting and blocking hashes and by the existing message
rate limits.

*The sending client uploads the bytes*, the first draft of this entry. It
works when the origin is offline, but the origin label is only the sender's
claim, and a copy of a copy escapes the origin's removal and its export
choice. *Copies served onward by any hub that holds them*: more available,
but the same escape.

**Tradeoff.** The same image is stored once per hub it is posted on, and each
hub carries content its members brought in. Accepted: holding the content is
what lets a hub moderate it, the hash makes every later send free, and
`stickers.external` lets a community refuse copies altogether.

**On a small, full hub, old messages lose their stickers.** Eviction turns
them into "sticker no longer available" until someone sends the image again.

**A hub that does not already hold a sticker cannot get it** while the origin
is offline, has removed it, or has export off. With no client upload path,
that is the price of a verified origin.

Export off is a deterrent, not DRM: anyone who saw the pixels can post them
as a plain attachment. What it stops is the sticker flow and the origin
label. In v1 the collection is editable only on the device holding the
phrase.

**Outcome.** Designed; server and client work tracked as Wavvon-server#248 and
Wavvon-clients#225. Moving message attachments to disk with the same pipeline
is a separate design.

Revised the same day:

- a hub-to-hub fetch from the origin replaced the client upload and its byte
  cache;
- the origin label became verified and links to the origin hub;
- the `stickers_export` setting was added;
- "Allow stickers from other hubs" is shown in the admin UI as a toggle over
  `stickers.external`.

## GIFs come from GIPHY, loaded by the client, and each member opts in

**Status: superseded 2026-11-01** by "No GIF feature: links and attachments
only" above.

**Decision** (2026-10-31): GIF search uses GIPHY with the hub operator's API
key. Searches and media go from the member's client straight to GIPHY, and the
picker stays off for each member until they turn it on, with one line saying
where the GIFs come from.

**Why.** GIPHY's developer docs require exactly that shape: calls made from the
client, no proxying of API calls or media, no caching or storing, and
"Powered By GIPHY" attribution
(https://developers.giphy.com/docs/api/#best-practices). Tenor, the other
widely used API, shut down on 2026-06-30.

**Alternatives.** *Proxy everything through the hub*, as link-preview images
and masquerade avatars are: the only way to keep a member's address and
searches from the provider, but forbidden by GIPHY. *A provider that allows
proxying*: smaller libraries, some carrying ads in results. *No GIFs*: the
feature members of every comparable platform expect.

**Tradeoff.** For the first time a feature sends a member's IP address and
search terms to a third party. Accepted only because it is twice opt-in: the
operator enables it with a key, and each member enables it for themselves.

**Outcome.** Tracked in Wavvon-server#243.

## One form engine, two forms: the application before joining, the survey after

**Decision** (2026-10-29): a hub can ask a joiner to fill an **application**
before membership, which a moderator reads and approves or rejects. It runs on
the same form engine as the onboarding survey, extended with multi-select and
consent questions, but it stays a separate form with its own purpose. Design:
[join-forms.md](join-forms.md).

**Why.** A hub that is not for everyone needs to say so before someone is
inside, and to ask enough that a moderator can decide. The survey runs after
membership and feeds role mapping, so it does neither.

**Alternatives.** *Move the survey before joining and make it the
application*: one form would then answer two questions for two readers, role
mappings would apply to someone not yet approved, and a hub wanting only role
setup would gain a review step it did not ask for. *A second, separate engine*:
two implementations of the same question kinds, which drift.

**Tradeoff.** Two forms for an admin to configure where some hubs might have
wanted one. Accepted: each is optional, and the questions they ask differ.

**Outcome.** Hub side built in Wavvon-server#216; clients in Wavvon-clients#199.

## A ban stays on the identity; an IP is a signal, never a wall

**Decision** (2026-10-29): a ban keeps targeting the master public key. The
hub may remember, for a short window, a keyed hash of the IP a banned
identity last used, and a new identity that authenticates from the same
address is **flagged to moderators**, not refused. There is no hardware ban.

**Why.** A ban on a key is evaded by making a new key, which costs nothing.
`invite_only` (the default) and the lobby's proof-of-work already raise that
cost; what moderators lack is a hint that the newcomer is the person they
just banned. The hub already sees the address: the rate limiter derives it,
from `X-Forwarded-For` when a trusted proxy sits in front.

**Alternatives.** *Refuse by IP*: one address is often many people (carrier
NAT on mobile, a shared house, a venue, a school), so a ban would exclude
strangers; meanwhile IPv6 rotation and a VPN lift it for free, and a hub
behind a misconfigured proxy would see one address for everyone and ban the
whole hub. *Ban by hardware*: the web client cannot read hardware, only a
browser fingerprint, which is unreliable and hostile to privacy; a native
client would report a machine id itself, and since the client is open source
anyone can patch it to report another. The only identifier a client cannot
forge is Android key attestation, which says the key lives in secure
hardware, not that the phone is the same one as before.

**Tradeoff.** A determined evader behind a fresh address is not caught; the
flag only helps with the casual case, and the moderator still decides. An IP
is personal data, so the hub keeps a keyed hash, not the address, drops it
when the window ends, and never puts it on a federated ban list: a hub does
not hand its users' addresses to another hub.

To know a banned identity's last address the hub has to have recorded it
before the ban, so it keeps the hash of every identity's last address (at
sign-in and at each socket) for seven days, then sweeps it. A ban copies that
one hash into the flag list for thirty days. The HMAC key is derived from the hub's own key, so the hashes are
not reversible by hashing the IPv4 space and do not match across hubs; a key
rotation starts them afresh.

**Outcome.** Built in Wavvon-server#214 (`admission.banevasion`). A flagged
newcomer is seated `pending` even where `require_approval` is off, an
invite does not auto-approve them, and `GET /hub/pending` names the match.

Loopback, private and link-local addresses are ignored (Wavvon-server#215).
They name a proxy or a LAN, not a person: a hub behind a reverse proxy it
does not trust sees the proxy for everyone, and the first build held every
newcomer for review after one ban. The clients' live e2e, where every browser
is 127.0.0.1, found it the same day.

## The hub schema carries a version, and a step runs once

**Decision** (2026-10-27): the hub database records its schema version in a
one-row `schema_version` table. What existed until today is a frozen,
idempotent **baseline** that still runs on every start; every change after it
is a numbered **step** that runs once, in its own transaction, and moves the
recorded version. A database whose version is newer than the binary's is
refused before anything runs.

**Why.** The migrations were one function rerun in full at every boot, written
for a time when no database was in the field. A hub has been since August.
Rerunning is harmless for `CREATE TABLE IF NOT EXISTS`, but not for a data
migration: the voice-channel conversion (entry below) turned the AFK channel
and temporary rooms into voice rooms at every restart, undoing an admin who
had switched one back to text. And an older binary started on an upgraded
database ran its own baseline, `DROP TABLE IF EXISTS` included, against a
schema it did not know. This is also the precondition of the additive-only
rule that binds from 1.0: a rule about how a schema may change needs a record
of which schema a database is at.

**Alternatives.** `sqlx::migrate!` with SQL files: the baseline seeds
permissions from Rust constants and loops over table lists, so it would have
to be rewritten as SQL first, and the version table it keeps is the same
idea with a checksum per file. A version number per table: more state, and
nothing needs it. Keep rerunning and make every data migration idempotent by
construction: true of the conversion only by accident, and the next one would
have to be argued again.

**Tradeoff.** The baseline is frozen in place rather than folded into steps,
so a database's history before 2026-10-27 is still "whatever the baseline did".
Accepted: the baseline is idempotent and tested as such, and nothing older
than it has an upgrade path to keep. Until 1.0 a step may still be
destructive; from 1.0 steps are additive only.

The refusal also ends "the schema downgrades safely by construction", which
the operator guide promised: an older binary no longer starts on an upgraded
database at all. The promise was already false before 1.0, when a step may
drop a table, and it never covered data the newer binary wrote. Restoring the
pre-upgrade backup was already the supported rollback; it is now the only one.
If an additive-only world after 1.0 wants downgrades back, the marker is what
makes that a decision rather than an accident.

**Outcome.** Wavvon-server#195. The farm's migrations keep the old shape for
now: every statement in them is additive, none migrates data, and no farm runs
in the field. They take the same marker with their first data migration or
before 1.0, whichever comes first.

## Voice lives in voice channels

**Decision** (2026-10-27): a new `channel_type`, `voice`, is the only kind of
channel a member can join voice in. A voice channel keeps a text chat of its
own. `text`, `forum` and `banner` channels stop accepting voice joins, and a
`spawner` spawns `voice` rooms. Supersedes "Channels are unified text +
voice" ([decisions-archive.md](decisions-archive.md)).

**Why.** The unified model makes clicking a channel mean "read its chat", so
there is no place to open a room and see who is in it before joining: the
voice stage (Wavvon-clients#159) needs a channel that *is* the room. People
coming from other community apps look for a list of rooms to walk into, and
a sidebar where every channel is silently also a call reads as having none.
What the unified model was right about survives: a voice channel still has
its chat, so a raid team keeps one "raids" room rather than two.

**Alternatives.** Keep unified and add a per-channel "voice enabled" flag
(the same split under another name, with every text channel still one
toggle away from being a call). Voice channels with no chat (the AFK notice,
temp rooms and squad rooms post into a channel, and would need a new home).

**Tradeoff.** Existing hubs have voice everywhere today. On upgrade only the
channels that can only have been voice rooms convert by themselves, once
(schema step 1, entry above): temporary
rooms and the AFK channel. Any other channel stays `text`; an admin switches
it in the channel's settings, both ways, keeping its chat history. That is an
operator step after the upgrade, and the release notes say so. Clients test
the `channels.voice` capability: against a hub without it they offer voice in
every channel, as before.

**Outcome.** Wavvon-server#188 (hub: the type, the join check, temp and squad
rooms, AFK and voice-move targets, alliance voice), Wavvon-clients#159 (the
sidebar and the stage view).

## App polling reads the audit log; there is no per-app queue

**Decision** (2026-10-25): `GET /me/events` returns the `hub_event`
envelopes `Resume` replays, read from the same audit log with the same
subscription and channel-read filters, paged by `cursor` = the last `seq`.
`DELETE /me/events` and the `app_event_queue` table are gone.

**Why.** Nothing but tests ever wrote the queue, so polling always returned
nothing (Wavvon-server#170). Its rows were also a second shape — an id, a
JSON string, a `created_at` cursor — so a program would have needed two
decoders for one stream. The audit log already holds every event for 72
hours with a monotonic `seq`, which is exactly what a poller needs.

**Alternatives.** Enqueue envelopes per subscriber for programs with no live
socket (a write per event per app, an ack protocol, a cleanup job, and still
a second copy of what the log holds). Drop polling and require a socket
(sdk.md tier 1 promises polling to programs that cannot hold one).

**Tradeoff.** A poller that falls more than 72 hours behind loses events,
the same as a socket that reconnects that late; it is told so with a 410
rather than handed a silent gap. The SDKs' 0.1 poll and ack helpers target
the old shape and must follow.

**Outcome.** Wavvon-server#170.

## The wire-format crate is Apache-2.0; the hub stays AGPL

**Decision** (2026-10-18): Wavvon-server `crates/identity` (`wavvon-identity`)
is licensed Apache-2.0. Everything else in that repo, the hub included, stays
AGPL-3.0.

**Why.** The crate is the protocol, not the product: the signed envelopes,
signing bytes and crypto every client and SDK must reproduce byte for byte.
Under the AGPL, the Apache-2.0 SDKs (question 2 of [sdk.md](sdk.md) §10)
could not link it without handing every bot the AGPL, so the Rust SDK had to
reimplement its primitives, and a third-party Rust client would have faced
the same choice for all of tier 2 (E2E DMs, multi-device, voice). The AGPL's
purpose here — a modified hub must offer its source — is untouched, because
the hub is where that applies.

**Alternatives.** Keep it AGPL and let every SDK reimplement (works for tier
1, where it is a few dozen lines, and the conformance vectors keep them
equal; expensive and drift-prone at tier 2). Dual-license AGPL/commercial (a
revenue model this project does not have).

**Tradeoff.** Someone can build a closed client on the reference
implementation of the format. That is the intended outcome: more clients is
the point of the SDKs. The crate must stay free of AGPL code, so it may
depend only on permissive crates and never on another crate of the
workspace (Wavvon-server `CLAUDE.md`). Every commit to the crate was by the
copyright holder, so no other consent was needed.

**Outcome.** Wavvon-server#175. The Rust SDK depends on the crate instead of
its own copy; publishing the crate to crates.io is a separate step.

## SDKs: one repo per language, generated REST, one shared conformance suite

**Decision** (2026-10-17, proposal in [sdk.md](sdk.md)): Wavvon ships SDKs in
TypeScript, Rust, Python, C#, Java and Go, **one repo per language**. The
first tier is programs only — auth (including the `tagged-v1` challenge
scheme), REST, WebSocket hub events, app registration, slash commands,
webhook verification and mini-app hosting — because it needs only Ed25519,
SHA-256, HMAC and HKDF, so all six languages can ship it before any of the E2E,
multi-device or voice crypto. REST clients are generated from `openapi.yaml`.
Wire-format vectors become one JSON conformance suite owned by Wavvon-server's
`identity` crate, published with each release and asserted by every SDK's CI.
SDKs branch on `capabilities`, never on versions, and are versioned
independently of the hub.

**Why.** A program is a client ([apps.md](apps.md)), so an SDK is the
cheapest way to grow the number of clients without growing the hub. Generation
is viable only because `check-openapi-coverage.mjs` keeps the spec honest.
Hand-copied vectors already need three mirrors kept in step; nine is certain
drift, so the vectors have to be data with one authority.

**Alternatives.** A single SDK monorepo (one PR per cross-SDK change and one
CI, but six release toolchains in one repo and a contributor needing all of
them; every registry's tooling assumes one package root per repo). Shipping
the full client tier first (what a client author eventually needs, but most
of `wire-format.md` reimplemented six times before anyone can write a bot).
Hand-written REST clients (idiomatic, but six chances to disagree with the
spec). Copying vectors into each SDK (the status quo, and what fails).

**Tradeoff.** A change that touches every SDK is six PRs; the conformance
suite turns the drift that invites into a red CI in the repo that drifted.
Generated clients are less idiomatic than hand-written ones, and the core
layer above them is still hand-written per language. Replay protection for
app webhooks is open: `X-Wavvon-Timestamp` is outside both signatures, and a
slash invocation carries no signed timestamp (sdk.md §2, open question 6).

**Outcome.** Draft for review; nothing is built and no repo exists. Rollout
starts on Wavvon-server (vector export), then TypeScript and Rust, then Python
and Go, then C# and Java. Open questions are listed in sdk.md §10.

*Status (2026-10-18):* the open questions are settled in sdk.md §10 —
Apache-2.0, the TypeScript SDK on `@noble` alone rather than wrapping `packages/core`, `wavvon-identity` kept off crates.io while it is AGPL (an Apache SDK linking it would inherit the AGPL — superseded the same day: the crate is now Apache-2.0, see the entry above), C# moved
up beside Python, Java and Go community / experimental. Replay protection
landed as `X-Wavvon-Signature-V1` (Wavvon-server#160).

## A group DM's roster changes on its members' signatures, not a peer's word

**Decision** (2026-10-17, [Wavvon-server#119](https://github.com/Wavvon/Wavvon-server/issues/119)):
a hub that holds a group conversation's roster treats it as the roster. A
federated DM from someone not on it is refused, and the block check reads it
rather than the member list the sending hub attached. Adds and leaves reach
the other members' hubs as a change the **actor signs**
(`wavvon/dm-member-change/v1`, [wire-format.md](wire-format.md)), carried by
the actor's hub through an outbox. A receiving hub applies it only from
someone already on its roster, only removes the actor themself, and keeps the
newest change applied per member, so a replayed add cannot undo a later leave.

**Why.** Each DM carried `members`, written by whichever hub sent it, and a
hub used it to decide who was in the conversation; anyone who knew a
conversation id could post into it through a hub of their own. Checking the
stored roster alone would have closed that and broken groups instead, because
adds and leaves never left the hub they happened on: a member added on one
hub would have been refused everywhere else.

**Alternatives.** Keep trusting `members` (the hole). A change the *hub*
attests, authenticated by the peer session (no client change, but the peer
session is exactly what a self-asserted `is_hub` key passes, so the trust is
the same one that failed). A single owning hub per conversation that every
other hub defers to (a coordination point federated DMs have never had, and a
group that stops changing when that hub is down).

**Tradeoff.** A client has to sign membership changes, and an unsigned change
from an older client stays on its own hub. A DM that outruns its change is
refused once and delivered on the sender's outbox retry. A remote hub cannot
verify a paired device's change unless it already knows that device's master,
the same limit plaintext DMs have.

**Outcome.** Shipped hub-side with `dms.group.signedmembers`. Neither client
has a control that adds to or leaves a group yet; the signing call sites come
with that control.

## Desktop restores a full archive by merge-or-create, in the web's format

**Decision** (2026-10-17, [Wavvon-clients#35](https://github.com/Wavvon/Wavvon-clients/issues/35)):
the full data-export archive comes to desktop with the same semantics web has
and the same file. Restoring an archive whose identity is already on the device
merges into that account — union, never overwrite, as web's `planRestore`
does; an identity the device does not have becomes a new account, and the app
switches to it. Desktop reads and writes the web's `wavvon-archive` envelope,
pinned by one shared test vector, so an archive made on either client opens on
the other.

**Why.** The archive's reason to exist is surviving the loss of a device; a
restore that only accepted the active account would be useless to exactly that
person. Merge-or-create is also the rule the phrase restore follows since
Wavvon-clients#110, so one rule covers every "bring an identity onto this
device" path. And a portable export that only one client can read is not
portable: data sovereignty is the feature ([data-export.md](data-export.md)).

**Alternatives.** Restore into the active account only (simpler, fails the
lost-device case). Separate per-client formats, declared not interchangeable
(less work now, a reconciliation owed later, and two envelope specs to review).

**Tradeoff.** The envelope needs a written spec and a cross-client test vector
before desktop ships it — the same discipline as `.wavvon-backup`.

## Alliance member discovery: browse opted-in members, anonymous, reachable only

> **Superseded 2026-12-28** by "An allied channel is an ordinary channel".

**Decision** (2026-10-17, [Wavvon-server#36](https://github.com/Wavvon/Wavvon-server/issues/36)):
the proposal in [alliance-member-discovery.md](alliance-member-discovery.md) is
adopted with its recommended answers. A member of an allied hub can **browse
and search** the members of one hub who opted in; the consent switch is **per
hub**, in that hub's profile beside `show_hubs`; the asking hub does **not**
tell the answering hub who is browsing; and only members **reachable by DM**
(master pubkey with a home-hub designation) are listed.

**Why.** "Who is over there?" is the question, and search-only stops no
scraper. A per-hub switch is one control with one home. Not passing the viewer
keeps the answering hub from learning who looks at its people. Listing only the
reachable means every entry's "Message" works.

**Alternatives.** Search-only with a minimum length; a switch per alliance;
passing the viewer so the answering hub can subtract its bans and rate-limit
per person; listing unreachable members too. See the proposal, §8.

**Tradeoff.** Without the viewer, the answering hub cannot hide its members
from someone it banned when that person browses from an ally. The opt-in is
the guard: a member who would mind is not listed.

## A peer hub has its own session scope, and is never a member

**Decision** (2026-10-04, [Wavvon-server#107](https://github.com/Wavvon/Wavvon-server/pull/107)):
a non-member that authenticates with `is_hub=true` is a **peer**: recorded in
`peers`, no membership, no roles, a session scoped `peer`. Peer sessions are
default-deny in the middleware and refused on the WebSocket; the alliance and
federation routes they need are allowlisted, and each still checks the alliance
relationship itself. A peer's alliance post is capped by the shared channel's
everyone floor. A key that is already a member is a person, whatever it claims.

**Why.** The invite-gate exemption for `is_hub` (needed so two default hubs can
federate) was followed by the full human admission, so any key claiming to be a
hub became a member of an invite-only hub — roster, profiles, reads and posts.
Any key can claim `is_hub`; the claim cannot be what grants access.

**Alternatives.** Refusing peers on `/users*` only: closes the roster and
leaves every other member route open to the same free key. Requiring an alliance
before any peer session: breaks the handshake that forms the alliance.

**Tradeoff.** The federation client had to move to the alliance routes, and the
legacy peer-mirror routes, which only worked by reading a hub as a member, were
deleted. An older hub reading or posting into an upgraded hub's shared channels
is refused until it upgrades.

**Outcome.** Peer keys previously admitted as members (no role, no profile, no
linked device) are demoted once by migration.

## Membership is a field, and `everyone` is the floor under it

**Decision** (2026-10-04, [Wavvon-server#58](https://github.com/Wavvon/Wavvon-server/issues/58)):
"is this identity a member" is `users.is_member`, nothing else. `user_permissions`
and every role read go through the `member_roles` view (explicit `user_roles`
rows, plus `builtin-everyone` for each member), so the everyone role is a floor
an admin tunes once for all members, not a row we happened to hand out.
`user_roles` carries only grants on top of it. The invite gate, first-contact
admission, `DELETE /me`, bans/kicks, recovery and the farm-token path all read
or write the field; leaving, banning and recovery clear it in the same
transaction that drops the roles.

**Alternatives.** Reusing `approval_status`: rejected, it is a different
axis (`approved`/`pending`/`left`/`bot_pending`) — a *pending* member already
holds roles and is a member, and conflating the two would make approving a
survey answer change who counts as in the community. Keeping "zero roles = not a
member": the status quo, which made "what may you do" and "are you here" one
number.

**Tradeoff.** One more column and a view to keep in step with writes; in return
a banned or departed key cannot keep the floor by accident, and the admission
gate has one place to ask "is this a stranger".

**Outcome.** Existing databases are backfilled once (column absent -> `is_member`
= holds any role; explicit `builtin-everyone` rows deleted). Bootstrap owner
seeding sets the field too — without it the seeded owner is a stranger to an
invite-only hub. `GET /roles/builtin-everyone/members` and `/users/{pk}/roles`
still list everyone for members (synthesised by the view); the API shape is
unchanged.

## Static analysis: small checkers we wrote, not a platform we host

**Decision** (2026-10-02): no SonarQube for now. Instead, in this order:
**ESLint** on the clients repo starting with `react/no-danger`
([Wavvon-clients#69](https://github.com/Wavvon/Wavvon-clients/issues/69)),
more **small custom checkers** in the style of the eight that already exist,
**`knip`** for unused TypeScript exports, and **re-enabling rustc's own
`dead_code`** by dropping the unnecessary `pub` and the blanket allows
([Wavvon-server#70](https://github.com/Wavvon/Wavvon-server/issues/70),
[Wavvon-clients#65](https://github.com/Wavvon/Wavvon-clients/issues/65)).

**The list above was clients-heavy and that was a gap, caught the same day.**
ESLint is a JavaScript linter, so the server needs no equivalent — it already
gates `fmt`, `clippy -D warnings`, `check` and `test` on every PR, and that
job earns its keep. Two things it still does not ask, now filed as
[Wavvon-server#77](https://github.com/Wavvon/Wavvon-server/issues/77): nothing
runs `cargo audit` or `cargo-deny`, so a RustSec advisory against a version
already in `Cargo.lock` goes unnoticed between Dependabot bumps, and nothing
checks for unused dependencies — `uuid` sits in the farm's `[dependencies]`
while only tests use it, and `dirs` is kept alive by a function with no
callers.

**The larger asymmetry is inside the clients repo, not between the two.** It
holds **18,526 lines of Rust** — `apps/desktop/src-tauri` and `crates/voice` —
and its CI contains no `cargo` step at all. That code, which owns the invoke
allowlist and the command returning the BIP39 master phrase, compiles for the
first time on release day. Filed as
[Wavvon-clients#70](https://github.com/Wavvon/Wavvon-clients/issues/70); it is
also why the eleven blanket `#![allow(dead_code)]` have been invisible, since
nothing compiles the crate to report what they hide.

**How the question was settled, which is the part worth copying.** A review
sweep the previous day had just produced 19 filed issues, so the proposal was
tested against those rather than against a feature list: *which of these 19
would it have caught?*

One category out of five. Duplication detection would have found the
duplicated client types and the twice-copied `backgroundProcessor.ts`, and
that is a real problem here. Everything else it misses: the two protocol flaws
([server#75](https://github.com/Wavvon/Wavvon-server/issues/75),
[server#76](https://github.com/Wavvon/Wavvon-server/issues/76)) are domain
logic no analyzer infers; the dead `pub` items are invisible because the hub
is a `[lib]`; dead CSS classes and dead i18n keys need cross-language
correlation it does not do; and the one XSS worth automating — hub JSON into
string interpolation into `innerHTML` — needs **taint analysis, which is a
commercial edition rather than Community**.

**Alternatives considered.**

*SonarQube Community.* Rejected on the arithmetic above. Its Rust analysis is
recent and leans on clippy output, and `cargo clippy --workspace --all-targets
-- -D warnings` already gates every server PR — so roughly half the codebase
gains nothing. Against that sits a first-run backlog on ~120,000 lines, which
is weeks of triage for one category.

*SonarQube Developer Edition, for the taint analysis.* Not rejected on merit —
it is the only option that finds the emoji-URL XSS by itself. Deferred because
a targeted lint answers the same question here for free, and because the
finding it would have caught is already filed and about to be fixed.

*`jscpd` for duplication alone.* Available if duplication detection is wanted
without hosting anything. Not scheduled; the duplications already found are
[clients#61](https://github.com/Wavvon/Wavvon-clients/issues/61).

**The fact that decided it.** The clients repo has **no ESLint at all** — CI
runs typecheck, tests, builds and the custom checkers, and no linter. The gap
is a missing linter on the TypeScript half, not a missing platform. Three of
the five security issues filed on 2026-10-02 are a hub-controlled string
reaching `dangerouslySetInnerHTML`, and two of them sit in files that already
import `sanitizeSvgMarkup` and call it a few lines away. A lint that forces
every such call to justify itself is the smallest thing that would have asked.

**Tradeoff.** Custom checkers give no governance: no quality gate trend, no
debt dashboard, no number that moves over time. That is a real loss and it is
accepted while this is one person's project. The eight checkers that exist
(`check-i18n`, `check-hardcoded`, `check-untranslated`, `check-parity-props`,
`check-hub-build`, `check-doc-links`, `check-doc-paths`,
`check-openapi-coverage`) each catch something that actually went wrong here
once, which is a different and narrower bargain than a rule catalogue.

**What would reopen this.** More than one person working on the code and
wanting governance rather than detection — PR quality gates, debt over time,
a dashboard somebody reads. Or taking Developer Edition specifically for taint
analysis on the web client, once there is a reason to pay for it.

## The clients look like one product: the receiver, and one setting row

**Decision** (2026-10-01): the web and desktop clients get one visual
identity and one settings pattern. The direction is **the receiver** — the
information design of radio equipment, not its materials, so no textures and
no dials. **One accent**, amber `#e8b33c`, meaning exactly one thing
everywhere: live, active, you. IBM Plex Sans, with its mono sibling reserved
for data that is actually data — latency, key fragments, hub addresses, the
recovery phrase — and never for labels. Hairline rules carry the groupings
that tracked-out capitals used to carry badly. **Two themes**, `dark` and
`light`, replacing four. And every settings tab, in both clients, is a list
of **setting rows**: one line stating what the setting is set to right now,
opening to the form that changes it.

**The problem, and it was structural rather than aesthetic.** The clients
read as Discord rendered in grey because underneath they partly were. **218
declarations in `styles.css` referenced CSS variables that were never defined
anywhere** — `--bg-primary`, `--border-color`, `--text-normal`,
`--accent-color` and 24 more. Each fell through to its hardcoded fallback,
and those fallbacks were Discord's palette. Whole panels — whisper, the app
card popover, screen share, the game modal — rendered identical colours in
all four themes, because no theme could reach them. A token system can be
present and bypassed, and from the outside that is indistinguishable from not
having one.

The settings had the matching problem in interaction rather than colour: 25
tabs that each behaved differently — some a column of forms, some a table,
some a stack of cards — so a tab was a list of controls you had to read to
learn what the hub or the account was actually *set to*, and anything below
the fold did not exist until you went looking.

**Alternatives considered.**

*Keep the four themes and fix the tokens.* Rejected. `classic` was Discord's
violet and `linear` was Linear's; shipping two other products' identities as
options is the opposite of having one. Four themes also meant every new
surface had four chances to be wrong, which is how the phantom tokens stayed
invisible for so long.

*An accent per feature — voice one colour, alerts another.* Rejected. A
single amber pixel can only carry meaning across a screen if nothing
decorative is coloured. The moment a second colour means something, the first
one means less.

*Leave each settings tab the shape that suits it.* Rejected as the thing that
produced 25 dialects. Two structures did earn an exception and kept their own
shape: the **profile editor**, which is a live WYSIWYG of the card other
people see, and the **audit log**, which is a record and is now grouped by
day. A row whose whole form is one checkbox or one select carries that
control inline instead — opening a row to reveal a single checkbox is a
disclosure that discloses nothing.

*A fallback value on each token read, so a missing token degrades.* Rejected,
and this is the rule the whole entry exists to state: **every token the
stylesheet reads must be defined** — by the stylesheet, or by a component
that sets it per element, which is how an avatar gets its hue and a role its
colour — and **no read may carry a colour fallback**, because the fallback is
exactly what makes a missing token look like a working one. The rule gets a
guard rather than a promise, because writing this change we added a 219th
phantom (`--border-subtle`, in three separators): an invalid custom property
invalidates the whole declaration, so all three rendered no border and the
rows they separated ran together.

**Tradeoff.** Four, taken knowingly:

1. **A disclosure costs a click.** Everything used to be on screen at once,
   badly; now the thing you are changing is one click away and the thing you
   wanted to *know* is on screen without one. That is the trade, and it is
   why a row that cannot state its own value is a heading with extra steps.
2. **Removing a glyph changes a button's accessible name.** The category
   header carried its glyphs as text, `"Voice▾+⚙"`, so an exact-name match
   for `"Voice"` happened to miss it; with icons its name is just `"Voice"`,
   which collides with the settings tab of the same name. Both names are
   right. Anything matching by name has to say which one it means.
3. **Two themes is fewer choices**, and someone preferred one of the two that
   went. Custom themes remain personal-axis state; the shipped set is the
   identity.
4. **A test that reaches for a control now has to open its row first.** The
   form is not in the DOM until it does. That caught twenty-four live specs,
   which is the cost showing up where it should — in the suite, not in a
   user's hands.

**Outcome.** The defects this surfaced are the argument for it. `.btn-icon-header`
never set `color` and inherited near-black on a dark surface — invisible for
as long as those buttons were emoji, because emoji ignore `color`. A hub with
a 32 ms ping was reported **offline**, because one failed probe set the ping
to `null` and `null` was also how "never measured" was spelled. Two rows
answered before they knew, saying "no sources" and "no one is waiting" from
first paint until their fetch returned. Four native dialogs took their button
labels from the operating system, so an Italian machine answered an English
hub with "OK / Annulla". And `check-i18n` reported complete coverage for
**104 strings that shipped as English**, because a key that exists in every
locale and parses as ICU passes every question it asks.

Three guards ship with the changes they came from — modal Escape coverage,
token definition and fallbacks, and untranslated strings — each written
because a promise had already been broken once by the person making it.

## A bot is a client like any other

**Decision** (2026-09-26): the bot distinction is deleted across all four
repos. There is no bot account, no bot admission path, no bot capability
layer, no bot directory. A program holds a keypair, authenticates on the
ordinary session flow, presents an invite like anybody else, and is bound by
its roles. A member running one holds **`apps.register`**, a permission in the
catalogue like every other. `bots.md`, `bot-capability-layer.md` and
`bot-media.md` were replaced by [apps.md](apps.md).

**The problem.** `is_bot` was consulted sixty-five times across twelve files
and nothing ever checked it against anything true. It was *declared*: `POST
/bots` wrote the flag for a pubkey, and every later read believed it. The
review that started this
([Wavvon-server#29](https://github.com/Wavvon/Wavvon-server/issues/29)) drove
the hole end to end and found that a **stranger's** pubkey invited as a bot
keeps `is_bot = TRUE` and `approval_status = 'bot_pending'` after its owner
authenticates normally as a person — full read access, silently excluded from
DMs, with no way for them or an admin to see why.

Underneath that was a second admission path, a second grant system (requested
∩ granted, per pubkey), a second session lifetime, a second event-scoping
mechanism and a second video budget. Each of them answered a question the
permission model already answered, for one category of caller.

**What replaced each behaviour.** Every row of the table came out the same
way — the flag was standing in front of something that was already true:

| Gated by `is_bot` | Now |
|---|---|
| Skipping the invite gate | The invite gate. A program can hold a code |
| No default role | Invites already carry `grant_role_id` |
| Voice admission | The voice permissions that already gated it alongside the flag |
| Game launch cards, embeds | `apps.register` |
| The mini-app modal | `apps.register`, re-resolved per join |
| Event fan-out scope | The subscriber's own `messages.read` on the channel |
| Exclusion from DMs | Nothing — see the tradeoff |
| 30-day session expiry | Nothing; `/auth/renew` went with it |
| The BOT badge | Nothing |

**Alternatives considered.**

*Keep the flag, fix the hole.* Rejected. The hole was a symptom: a label that
nobody verifies will drift again the next time something writes it. And the
cost of the flag was never the bug, it was the sixty-five reads and the five
parallel mechanisms hanging off it.

*Keep the capability layer, rename it.* Rejected. A second grant system keyed
on a pubkey is the bot distinction wearing a different name; authority is
roles, for everyone, or it is two models that disagree.

*Delete the features too* (mini-apps, slash commands, programmatic
screenshare, the event transport). Rejected: they are ordinary API surface any
client can use, and deleting them would have been deleting working product to
make a refactor tidier.

**Tradeoff.** Three things got worse or looser, deliberately:

1. **DMs are open to any identity.** The four-door guard read `is_bot`, so it
   went. A client with no published DH key now sits exactly where a person
   with no DH key has always sat: the conversation can only carry cleartext
   and federates onward in the clear. If the rule should survive, it belongs
   in the catalogue as something like `dms.initiate` — a permission, not a
   flag. Left open on purpose rather than smuggled back in.
2. **A published capability string was removed.** `/info` drops
   `bots.external` and gains `apps.register`. Removals normally wait for a
   major; this one is taken in beta because the alternative is an admin panel
   that looks alive and 404s.
3. **Admission is one path, and a program cannot solve a puzzle.** With
   `challenge_mode` on, an unattended client cannot get in at all. That is the
   open design question, and it is being answered separately rather than by
   leaving a hole named `is_bot`.

**Outcome.** Two checks that were never about bots now apply to everyone,
which is the clearest evidence the distinction was in the way: starting a
screen share checks channel-scoped `voice.join` (the check existed, but only
inside `if cs.is_bot`, so it applied to nobody else), and event delivery
checks the subscriber's own read access to the channel. Net −7,600 lines on
the hub, two crates deleted (`bot-kit`, `ttt-bot`), and one model of authority
where there were two.

## Open work moves to GitHub issues; the wiki keeps the why

**Decision** (2026-09-16): designed work in flight, blocked work and open bugs
left `docs/next-up.md` and became issues on
[Wavvon-server](https://github.com/Wavvon/Wavvon-server/issues) and
[Wavvon-clients](https://github.com/Wavvon/Wavvon-clients/issues). The
wishlist became [Ideas
discussions](https://github.com/Wavvon/Wavvon-docs/discussions/categories/ideas).
Sixteen issues and four discussions opened the same day, and both emptied
files were **deleted** — see the rejected alternatives. `future-features.md`
stays a file, and is now the only work file.

**The problem.** All four public repos had **zero issues**, while
`Wavvon/.github` already shipped org-wide issue templates. An empty tracker on
a public repo reads as abandoned, and visibility is a project goal
([code-signing.md](code-signing.md) — the signing application was refused for
lack of popularity). Underneath that, an operator who hit a bug had no door:
the bug list lived in a Markdown file nobody outside the project reads, and
nothing there could be closed by a fix.

**The rule that decided what moved.** *What a stranger could act on goes to
issues; what only we need in order to plan stays in files.* So a bug, a
blocked item and a designed piece of work moved; rationale, the shipped log,
the design docs and the undesigned bucket did not.

**Alternatives considered.**

*Move everything, files included.* Rejected in part. `future-features.md`
entries are mostly not one piece of work — "hub menu entries" is five small
questions, "desktop parity backlog" is a list, "project visibility push" is
not a feature — and an issue per container is an issue nobody can close. Three
entries that *were* single nameable pieces of work did move, as `help wanted`.

*Keep everything in files, and open issues only for inbound reports.*
Rejected: it leaves the tracker looking dead, which is the original problem,
and it means a fix can never close anything.

*Put the wishlist in issues too.* Rejected. An open issue reads as an accepted
request and its age reads as neglect, while the file's own premise is that a
long-standing wish "is not overdue — it is doing its job". Discussions say
that; issues cannot. The upside that nearly carried it — 👍 as the demand
signal two entries are explicitly gated on — is available in discussions too.

*Mirror issues back into the files.* Rejected outright: two homes for one item
always drift. Whatever moved, moved wholly.

*Keep `next-up.md` and `wishlist.md` as pointer files.* This is what was built
first, and it was wrong — caught the same day by the user asking why the files
were still there. A pointer file restating what is in the tracker **is** the
duplication the rule above forbids: `wishlist.md` had grown a four-bullet
summary of the four discussions within the hour. Both files were deleted. The
navigation they carried belongs in `ROADMAP.md`, which was already the index;
the conventions belong in `CONTRIBUTING.md` and `CLAUDE.md`, which already had
them.

**Tradeoff, and it is real.** Three things got worse. `next-up.md` was free
context every session and an issue list costs a `gh` call plus knowing to make
it — mitigated only by saying so in `CLAUDE.md`, which is a weaker guarantee
than a file that was simply *there*. Cross-document links in an issue
body are not checked by `check-doc-links.mjs`, so issues use absolute
`blob/main` URLs and keep rationale in the wiki rather than restating it. And
the three-file split by level of commitment was information architecture that
labels imitate badly — kept by leaving `future-features.md` alone and letting
the two ends be GitHub-native.

**The mechanism.** An issue closes when the work merges to `develop` — `Fixes
#N` in the PR body, no manual step, since `develop` is the default branch on
all three code repos. A **milestone** is the version the work is *released*
in and closes when the tag leaves `main`. "Fixed" and "you can have it" are
different answers and both are now public.

**Outcome.** Done 2026-09-16. `docs/next-up.md` and `docs/wishlist.md` are
gone; `docs/future-features.md` is the only work file left, and `ROADMAP.md`
is the index.

Two items were not issue-shaped and needed real homes rather than an exception
file. **Bot DMs** — a settled scope decision an open issue would misread as a
promise — moved into [apps.md](apps.md), beside the reason underneath it
(a bot publishes no DH key). **The external operator pilot** — a sequence of
our own steps on someone else's box — left the public repos entirely, to the
workspace-root pilot runbook, which is where the project's own rule says
pilot-specific material belongs. Neither was ever a bullet a stranger could
act on, which is why neither became an issue.

## No wildcard permission: the owner is a property, and everything else is named

**Status**: built 2026-09-16 (Wavvon-server#40).

**Decision** (2026-09-15, designed with the user): the `admin`
permission is deleted. Its job — "this person can do everything" — becomes a
property of the caller (`is_owner`, from membership of `builtin-owner`)
checked in `has()`, and the 83 routes that asked for `admin` each get a named
permission. Full catalogue in [permissions.md](permissions.md).

**The problem.** `admin` is a wildcard that answers 83 checks across 26 files.
Delegating "look after the badges" means handing over bans, hub settings,
identity recovery and federation. There is no smaller thing to give. The
catalogue had also drifted into four disagreeing copies with no validation
behind any of them, which is how four permission strings that gate nothing and
one real gate that no client can see came to exist at the same time.

**Alternatives considered.**

*Keep `admin` and add permissions alongside it.* Rejected: the wildcard is
what makes the named permissions optional. As long as one role carries
everything, that is the role operators hand out.

*Copy TeamSpeak wholesale.* Rejected in two specific places. The numeric duel
(`i_client_kick_power` against `i_client_needed_kick_power`, a pair per
action) expresses with two numbers per action what Wavvon's single
`max_priority` per person already expresses — `require_can_moderate` stays as
it is. And per-client permissions, TeamSpeak's third axis, were dropped: see
below.

*A per-user permission axis, so hub / channel / user resolve by specificity.*
Considered and dropped. A role with one member already says "this one person,
here", so the axis buys convenience, not capability. The deciding argument was
not tidiness but visibility: an escalation that lands in a per-user row cannot
be seen by anyone reading the roles screen, because the roles screen is not
where it lives. Two axes, both role-scoped, means every grant on the hub is
reachable from the list of roles. The channel cascade already built is kept
unchanged.

**Granularity.** One permission per resource, split only where the acts differ
in reversibility or in blast radius — never because the verbs differ. Creating
and deleting an emoji have the same audience; banning for an hour and banning
forever do not. That rule licenses the kick / temporary-ban / permanent-ban
split, separating "import another hub's ban list" from the rest of ban-list
management, `certs.issue` from `certs.revoke`, and reading survey responses
from running the survey. It does not license splitting webhook CRUD into four.

**Not delegable at all**: approving an identity recovery, and ownership
transfer. Approving a recovery hands one person control of another person's
account; no delegation of that is worth the failure mode.

**Tradeoff accepted.** The catalogue goes from 15 usable strings to ~40, and
40 flat checkboxes is the TeamSpeak failure at smaller scale. Two things pay
for it: permission ids are dotted (`moderation.ban.permanent`) so the roles UI
groups by splitting the string rather than from a second hand-kept list, and
role templates become the normal way to configure a hub. A derivation endpoint
— "why can this member do X here" — is part of the work, not a nicety: two
axes are debuggable by reading and not by guessing.

**One entry has no predecessor**: `voice.join`. Voice is not a kind of
channel — every ordinary channel can be talked in — so "who may speak here"
has only ever been expressible as "who may read here". It is **independent**
of `messages.read`: neither implies the other, which is what makes both a
channel everyone reads where one role joins the call, and a lobby anyone talks
in with no readable text, sayable at all.

Requiring both was argued for first, on the grounds that a hub-wide default
grant of `voice.join` would open existing private calls on upgrade. That was
wrong on this design's own terms: the migration drops and reseeds the
overwrite table, so there are no surviving deny rows to open. The real cost of
independence is that "private channel" becomes two denials instead of one, and
that is the right price for two questions. Recorded because the question comes
back every time someone reads the catalogue and sees two gates on one door.

A move is the exception that consults nobody's `voice.join`: whoever holds
`voice.move_members` on the destination is the authorization, and asking the
target's own admission would defeat the feature — pulling in someone who does
not hold the role yet is the case it exists for. Speaking once present stays
with talk power, which already exists and is not the numeric duel rejected
above: one threshold for one thing, not a pair per action.

The consequence to build carefully is not the permission but the filter:
`channels_with_permission(READ_MESSAGES)` is one call with one meaning in two
places today, and they separate — the channel list becomes read **or**
voice-join, while WS auto-subscribe stays read **only**. Re-unifying them
later delivers a talk-only channel's messages over the socket.

**The precondition.** Deleting the wildcard makes `roles.manage` the most
dangerous permission on the hub, and nothing bounds what it hands out: the
channel-overwrite path refuses to grant a permission the caller does not hold,
while `create_role` bounds the new role’s priority and nothing else. The
escalation is a role *beneath* your priority carrying permissions above it,
assigned to yourself. The same subset guard is therefore required hub-wide
before the catalogue ships; without it the wildcard moves rather than goes.

**Outcome.** Designed, not built. Alpha, so the catalogue is rebuilt rather
than mapped: `role_permissions` and the overwrite table are dropped and
reseeded from the new ids.

## Alliance permissions: one hub permission plus a per-alliance grant list, not a third overwrite axis

**Status** (2026-09-15): the permission id is now `alliances.manage` under
the catalogue in [permissions.md](permissions.md) — this entry says
`manage_alliances` throughout. The substance below is unchanged, and the
per-alliance grant list stays off the catalogue.

**Decision** (2026-09-14, designed with the user; not yet built): alliance
management stops being `admin`-only and gains two things — a hub-wide
`manage_alliances` permission for the acts that belong to the hub, and a plain
`alliance_managers(alliance_id, role_id)` grant list for the acts that belong
to one relationship. **Not** a third allow/deny/inherit axis mirroring channel
overwrites.

**The problem.** All ten alliance endpoints require `admin`, so delegating "you
handle our federation with that other community" means handing over the whole
hub — roles, bans, settings, everything. That is the wrong price for a job
whose whole scope is one relationship. It also gets worse now that a channel's
own settings can share it (this file, "Where sharing is edited"): the surface
is in front of every operator and gated on the one permission nobody wants to
give out.

**Why not a third axis.** Channel overwrites are allow/deny/inherit per role,
cascading down an ancestor chain, because channels are many, nested, and
inherit by default. Alliances are a handful, flat, and each is a relationship
rather than a container — there is nothing for a cascade to cascade through,
and "deny" has no meaning against a baseline that grants nothing. Copying the
machinery would build a matrix to express a list.

**The split, by what the act is actually about.**

*Hub-scoped* — there is no alliance yet, or the act is the hub's own posture,
so a hub permission carries it (`manage_alliances`):

- create an alliance
- accept or decline a pending invite (entering a relationship at all)
- leave an alliance

*Alliance-scoped* — about one existing relationship, so the grant list carries
it:

- invite another hub into it, including the direct push
- share and unshare a channel
- the per-share policies (`forum_remote_write`, `voice_remote_join`)

`admin` and `manage_alliances` are implicitly in every alliance's list; the
list only ever adds. Granting the list itself stays `admin`.

**The trap, and the reason this is not just a rename.** Sharing a channel into
an alliance is *also a channel act*: it exposes that channel to people outside
this hub. If managing an alliance alone authorised sharing, the person trusted
with one federation link could expose a private staff channel they cannot even
read. So the share/unshare check is **both** — manage-this-alliance **and**
`manage_channels` on the channel being shared. The person who decides *who we
federate with* and the person who decides *what leaves this hub* are allowed to
be different people, and the permission model should let them be.

**These are local permissions, and that has to stay legible.** They govern what
*our* members may do with *our* alliance rows. A partner hub's roles mean
nothing here, and nothing about this crosses a hub boundary — there is no
federated permission, and no grant to a hub. The name "alliance permission"
invites exactly that misreading, so it is worth the sentence in the UI too.

**Alternatives considered.**

- **Only `manage_alliances`, hub-wide** — the cheap half, and it does answer
  the original complaint. Rejected as the whole answer because it collapses
  every alliance into one trust level: the person who handles the raiding pact
  can then rewrite the one with the neighbouring community. Worth shipping
  first, though (see below).
- **A full overwrite table per alliance** — rejected above.
- **Per-alliance roles**, i.e. an alliance having its own roster — rejected:
  roles are a hub's own vocabulary, and a second role system whose members are
  hubs rather than people is a different feature (and one the certifications
  design already declined for trust, "trust stays one hop").

**Rollout.** `manage_alliances` first: it is one constant, one check swapped in
ten handlers, and it makes the common case possible. The grant list follows,
with its own capability string (`alliance.permissions`) so a client does not
offer a delegation an older hub would answer 403 to. Until a hub advertises it,
clients keep asking for `admin`.

**Outcome**: **built** — `alliances.manage` with the catalogue, the grant list
on 2026-09-24. Two things the design left unnamed, settled in the build:
editing the list is **`roles.manage`** (what the catalogue uses for "hands out
authority"; `admin` was written before the wildcard went away) and it carries
the same escalation ceiling as direct role assignment, so a delegate can
neither widen their own delegation nor hand an alliance to a role above them.

## The Discord importer is dropped; migration would come back as a separate program

**Decision** (2026-09-14, user call): `crates/discord-import` is deleted,
along with its design doc and the `discordimport` stage in `e2e-topology`.
Supersedes "Discord import: two-stage CLI with a neutral, reviewable manifest"
below, which stays on file for the manifest shape.

**Why**: half the tool could never be exercised here. `export` needs a real
bot token and a real guild, so it sat in Known issues as untested from July
2026 to the day it was deleted, and nothing in this project can stand in for
either. Meanwhile the crate was a workspace member, a line in every audit and
release, and an e2e stage — carrying cost for a tool no switching community
had ever run end to end.

**Alternatives considered**:

- **Keep it and wait for a live run** — rejected: it had been waiting for two
  months with no one able to supply the credential.
- **Keep `apply` and drop `export`** — rejected: `apply` alone is a
  manifest replayer with no producer, and the hub's public API is already
  that, minus a binary.

**Outcome**: if migration comes back it comes back as a **separate bot**
against the public API, outside this workspace — it keeps its own token
handling, releases on its own clock, and cannot make the hub's release carry
an unexercised binary. The manifest design below is the part to reuse.

## Cert-chained signing covers group DMs and sender keys too

**Amendment** (2026-09-11) to "Paired-device DMs attribute to canonical via
cert-chained envelopes" below, which is unchanged in substance: the rule now
applies to **all three** payloads a device signs for a conversation — the 1:1
envelope, the group envelope, and the sender-key distribution — rather than to
the first alone.

It was never a decision to leave the other two out. They verified the
signature against the canonical pubkey with no cert tier, which a paired
device cannot produce: it holds its own subkey and the cert naming it, and
nothing else. So group DMs worked from exactly one device per identity — the
one that created it — and failed everywhere else, which on a platform whose
identity model is "a keypair and as many devices as you like" is most of them.

**The alternative was to give paired devices the canonical signing key**, and
it is the one the whole multi-device design exists to avoid: a device that
holds the canonical key *is* the identity, and pairing would stop being
revocable. The cert chain is what makes a device disownable.

The hub now runs one `verify_tiered_signature` for all three, because the same
rule implemented three times is the shape that produced this gap. No wire
format changed: the cert rides alongside the signature and has never been
under it.

**Outcome**: shipped 2026-09-11, with tests for the paired happy path, a cert
from another master, and the unchanged cert-less path.

## A targeted WS message goes to every session that pubkey has open

**Decision** (2026-09-10): `ws_key_senders` is keyed
`pubkey -> session_id -> sender`, and `AppState::send_to_user` delivers to
**all** of a pubkey's live sessions. It covers voice sender-key distribution
(`voice_key_request`, `voice_key_received`) and mini-app messages addressed
to a user.

It replaced one sender per pubkey, which was not a design so much as an
omission: connecting inserted under the pubkey, disconnecting removed the
pubkey, so a second socket for the same identity overwrote the first and then
the first socket's teardown deleted the entry the second had just written.
Whoever survived was registered nowhere. For voice that means no sender key
arrives, so every datagram is discarded at the key lookup — the room, the
roster and the relay all correct, and complete silence. Two tabs, a paired
device, or the overlap of an ordinary reconnect is enough. Found 2026-09-10
(shipped log).

**The alternative was to deliver to the session that is actually in voice**,
which is the appealing answer and is not available: the hub tracks voice
membership by *pubkey*, not by socket, so it cannot name the socket. It could
be made to — thread a session id through `voice_channels` and the bind map —
but that is a wider change for a narrower guarantee, and it would still leave
mini-app delivery guessing.

**The tradeoff is a few wasted frames.** A user with three tabs open gets the
key bundle on all three, and the two that are not in voice ignore it: the web
client no-ops when `voiceSessionRef` is null. The frames are small, the fan-out
is bounded by how many sockets one person has open, and the failure mode of
guessing wrong is that somebody hears nothing with nothing reporting it.
Sending to all of them is the reading that cannot be wrong.

**Outcome**: shipped 2026-09-10. Guarded by two tests in
`voice_encryption_flow` — one that a closed sibling session does not
unregister the survivor, one that a live sibling gets the bundle too — and, at
the product level, by `62-voice-datagram`, which fails with the readout
reading "—" if the key never arrives. `bot_sessions` and the screen-share
teardown already worked this way, each with a comment saying why; this brings
the third such map into line.

## The pairing code is the signed offer itself, not a pointer to it

**Decision** (2026-09-06): the string an existing device shows and a new device
pastes is the whole master-signed `PairingOffer` — `master_pubkey`,
`home_hubs`, `pairing_token`, `issued_at`, `expires_at`, `signature` — as
JSON, which is what [multi-device.md](multi-device.md) §"QR pairing protocol"
specified all along and what the desktop client already builds and parses.
The web client's shorter `base64({hub, token})` is the one that goes.

This was found as a bug rather than chosen as a design: the two clients emitted
different payloads, so **web and desktop could not pair in either direction**
and the paste was simply rejected as invalid (2026-09-06, desktop harness).
Something had to win; this is the reasoning for which.

**The offer carries the master pubkey out of band, and the pointer does not.**
With a pointer, everything the new device learns about *whose* identity it is
joining comes from the hub: it claims with a token, and accepts whatever
`SubkeyCert` comes back, verifying that cert against the master pubkey named
inside the cert. A hostile or compromised hub can therefore answer with a cert
under a master of its own choosing, and the new device pairs into the
attacker's identity while showing the user a successful pairing. With the offer
in the code, the master pubkey travelled over the same out-of-band channel the
user already trusts — their own screen — so the cert is checked against a
pubkey the hub never got to choose.

**The offer also carries the home hub list**, which is what lets the claiming
device try each hub in turn. The pointer names one hub, so a single unreachable
or hostile home hub blocks pairing — the property multi-device.md §"Security
properties" spends a line rejecting.

**Alternatives considered.**

*The pointer wins, and both clients shorten to it.* Rejected on the two points
above. It is genuinely shorter — ~60 characters against ~400 — but nothing in
either client asks a human to retype the code: it is copied, or it is a QR.

*Both clients accept both shapes.* Rejected. It is the smallest diff and it
leaves two wire shapes for one thing forever, with the weaker one still
reachable — a pairing that quietly loses the master binding depending on which
client generated the code.

*Keep base64 around the JSON so the code stays one opaque token.* Not taken:
the desktop client already emits raw JSON and reads raw JSON, so raw JSON costs
one client no change at all. The payload is single-line either way.

**Tradeoff.** The code is long, and it looks like machine output rather than
something a person could read aloud. That is the honest shape of it: a pairing
code that a person *could* retype would not be carrying a signature.

**Outcome.** Web builds the offer already (`buildPairingOffer` in
`packages/core`) — it just never showed it. The change is which string the
pairing UI displays, plus a `verifyPairingOffer` on the claiming side, plus
claiming against `home_hubs` in order instead of one hub. The desktop client
is unchanged.

## Leaving a hub clears the profile and the membership, and keeps the pubkey as an anchor

> **Partly superseded** (2026-12-03) by "Leaving a hub, by choice or not,
> leaves only the record behind": the display name now stays, and a kick or a
> ban clears the same things leaving does, and more.

**Decision** (2026-09-05, design; execution in next-up.md): a person can ask a
hub to remove them, and what that does is delete their **profile** and their
**roles**, keeping the `users` row as a bare pubkey. Not a row delete, and not
a scrub of what they wrote.

The shape is settled by two things that are already true rather than by taste.

**The row cannot go.** Twenty-two tables carry a foreign key to
`users(public_key)` — `messages`, `bans`, `mutes`, `message_reports`,
`conversation_members`, `user_roles`, reactions, RSVPs, `soundboard_clips`,
and more. A hard delete either fails on those constraints or cascades through
the community's record and its moderation history. A departure that erases the
ban on the person departing is not a feature.

**The rule from the same day says what to remove instead**: a hub holds a
*profile*, never an account ("A hub may hold what you sign or encrypt, never
what can reconstitute you"). So leaving removes exactly what the hub was
holding on the person's behalf — `display_name`, `avatar`, `bio`, `pronouns`,
`status_message`, `activities`, `accent_color`, `cover`, `favorite_hubs`,
`birthday`, `name_color` — plus every `user_roles` row, which is what
"member" means here. What stays is the pubkey and the record it anchors.

**Alternatives considered.**

*Delete the row and let the cascades run.* Rejected above: it takes the ban
list and the reports with it, and the messages are the community's record as
much as the author's words.

*Tombstone the author on each message instead (rewrite `sender`).* Rejected:
it rewrites history rather than annotating it, breaks reply chains and
reactions that key off the sender, and federated copies on allied hubs would
not be rewritten anyway — so the same message would show two different authors
depending on which hub you read it from.

*Let the leaver choose whether their messages go.* Rejected for the first
release. It is a real position, but it is a per-message deletion feature
wearing a departure's clothes, and it needs an answer for federated copies
before it can promise anything.

**Tradeoff.** Someone leaving is still visible in the history they wrote,
under a pubkey with no name. That is honest about what a shared record is, and
it is less than they might expect — so the confirmation has to say it, in the
same voice as the remove-from-device one.

**Outcome — the consequence to design against, not inherit.** Dropping the
roles silently re-arms the invite gate: it is `has_roles == 0`, and
`assign_initial_roles` grants `builtin-everyone` on a first auth, so today
anyone who ever joined can come back freely. After a real leave they cannot,
on an invite-only hub. That may well be right — leaving should mean something
— but it must be *chosen*, said in the confirmation, and not discovered later
by someone who assumed the door stayed open.

## A hub may hold what you sign or encrypt, never what can reconstitute you — the identity vault is rejected

*(2026-12-18: amended by "Identity control: a stable id, one master device,
recovery by guardians" at the top of this file. A hub may also hold **one of
your recovery factors, never a threshold of them** (a TOTP secret), and a
policy in which one hub alone could recover is refused. The vault rejection
stands.)*

**Decision** (2026-09-05, user call): the hub-hosted identity vault
([identity-vault.md](identity-vault.md)) is **not built**, and this is not a
deferral. It had been parked since 2026-07-19 pending the first external
pilot; that trigger is withdrawn, because no amount of evidence about how
people lose identities changes what the feature is.

The vault would store a passphrase-wrapped copy of the **master seed** on the
user's home hubs, so someone who kept neither the 24 words nor a
`.wavvon-backup` file could recover by remembering a passphrase. The design is
complete and would work. Its own doc is honest about the price: the hub holds
brute-forceable ciphertext of the seed, an operator or anyone with a database
dump can attack it offline forever, and no rate limiting applies because the
attacker never touches the endpoint. Same crypto as the file, far wider
exposure.

**The rule that decides it, stated once so it decides the next one too: a hub
may hold anything the user has signed or encrypted, and nothing that can
reconstitute the user.** A hub is not, in any sense, the owner of an account.
It holds *profiles* — how you appear in that community — plus records you
signed (the home hub list, device certs) and blobs you encrypted (prefs, DM
history). Every one of those is inert without you. A wrapped master seed is
the single exception: it is the identity, one passphrase away, and putting it
on someone else's machine makes that machine a place your identity can be
taken from. Losing both of your own copies is the user's loss to take.

**Alternatives considered.**

*Build it opt-in, behind Argon2id and strong-passphrase warnings.* This was the
recommendation on the table, and it does bound the damage rather than pretend
to remove it. Rejected because the mitigations are all quantitative — a better
KDF, a longer passphrase, a self-hosted slot — and the objection is not. The
exposure exists the moment the ciphertext leaves the device, whatever the work
factor.

*Keep parking it behind the pilot.* Rejected as its own small cost: an
undecided question gets re-argued every time someone reads the wiki, and this
one had already been reopened twice. A "no" with a reason ends it; a "later"
does not.

**Tradeoff, accepted deliberately.** Someone who keeps neither the phrase nor
a backup file loses their identity, permanently, with no recourse — no reset,
no support path, because there is no account to reset. That is the cost of the
project's central claim rather than a gap in it, and the honest thing is to
make the two recovery paths easy and say plainly that they are the only two.

*(2026-12-18: the own-DM limit discussed below was never the user's decision
and is gone. See "Every linked device reads and writes every DM" at the top
of this file. The vault rejection itself stands.)*

**Outcome.** It also closes one of the three ways out of the own-DM
`[decryption failed]` limit: syncing the sender's plaintext stash through the
prefs blob needs a paired device to derive the blob key, which needs the vault
(decisions.md, "Devices stay subkeys"). Two remain — re-encrypting each message
to the sender's own DH key, which is a cross-repo wire-format change for a
convenience, and the honest UI message, which shipped the same day. Matrix
answered this wall with 4S, server-side encrypted secret storage; that is the
same trade under a different name and the same answer applies.

## "Leave hub" does not leave, so it stops saying it does — and a confirmation names what stays behind

**Decision** (2026-09-05, design; execution in next-up.md): the sidebar's
**Leave hub** becomes **Remove from this device**, it asks first, and the
confirmation says what removing does *not* do. A real server-side leave is a
separate feature, filed in [future-features.md](future-features.md) rather than
folded into this.

Reading the code to design the confirmation turned up that the entry this was
drawn from rested on a wrong premise, and that the label has been lying:

- **`removeHub` is purely local** (Wavvon-clients:
  `apps/web/src/platform/commands/hubs.ts`). It closes the socket, drops the
  session, forgets the saved hub and the token. It does not call the hub.
- **There is no leave endpoint to call.** Wavvon-server's router has
  `/bots/{id}/voice/leave` and `/alliances/{id}/leave` and nothing for a person
  leaving a hub. Leaving a community is not a thing the hub knows how to be
  told, so the user stays in the roster, keeps their roles, and stays a
  deliverable DM recipient — permanently.
- **Rejoining is free**, contrary to the "rejoining an invite-only hub is not
  something the user can do alone" this was written on. The invite gate is
  `has_roles == 0`, and `assign_initial_roles` gives every member
  `builtin-everyone` on their first auth, so anyone who has ever joined skips
  the gate on the way back in.

So the risk is not the one the entry named. A mis-click is cheap and reversible.
What is expensive is invisible: **if the hub is a home hub, the signed
designation still names it.** Senders keep delivering DMs to a hub this client
no longer has a session for, the inbox goes quiet, and nothing says why — the
same invisible-DM failure the 2026-08-30 read-from-the-home-hub fix was for,
arrived at from the other side. The prefs blob and the device registry live
there too.

**Alternatives considered.**

*Keep the word "leave" and make the confirmation carry the nuance.* Rejected:
the dialog would spend its first sentence undoing its own button. A control
that says one thing and does another is a defect whatever the dialog adds, and
the fix is free.

*Have leaving re-sign the designation to drop the hub.* Tempting — it makes the
word honest — and rejected on two counts. It needs the master seed, so a paired
device could not do it, giving the same button two meanings depending on which
device you are at. And silently editing a signed identity record as a side
effect of a local UI action is the exact shape of the bug found earlier the
same day, where an automatic single-hub designation won on sequence and reset
someone's home hubs. Editing that list stays deliberate, in Settings.

*Refuse to remove the last home hub.* Rejected: it holds the user hostage in a
hub they have asked to be rid of. Allowed, with the warning naming what stops
working rather than a wall.

**Tradeoff.** The user still cannot actually leave a community they joined —
this decision makes that visible instead of fixing it, which is worse for
anyone who wanted out and better than the status quo, where they believed they
had left. The real leave has its own questions (what happens to their messages,
whether an operator can refuse, whether it is a tombstone or a delete) and
answering them inside a confirmation-dialog design would have buried them.

**Outcome.** Also settled, since the dialog needs them (the farewell part
superseded 2026-12-06: "The farewell message is removed, like the welcome
banner"): the hub may attach an operator-written farewell, on the `welcome_label` pattern — a `hub_settings`
key served on `/info`, plain text, length-capped, edited in hub admin. It is
rendered as **mediated**: attributed to the hub, visually secondary to the
app's own words, never styled as a warning the client is making, because the
moment someone is leaving is exactly when a hub has an incentive to mislead.
It stays in whatever language the operator wrote it in while the dialog around
it is translated; a mixed-language dialog is the honest outcome.

## Client state access: containers only. No context, and no store until a ref mirror actually breaks something

**Decision** (2026-09-05): shared components in `packages/ui` stay **prop-only**,
App.tsx keeps its per-app containers, and the store proposed as Phase 2 of
[state-access-design.md](state-access-design.md) is **not built**. React Context
is rejected outright. This closes a proposal that had been open since
2026-07-29 without a decision, which is its own cost — an undecided document
gets re-read and re-argued every time someone touches App.tsx.

What settled it is that the proposal named its own stopping condition — *"if
Phase 1 alone lands App.tsx somewhere the user is happy with, stop there and
skip Phase 2 — the ref mirroring is a papercut, not a fire"* — and that
condition is met. Measured 2026-09-05:

- **Phase 1 shipped and hit its estimate.** `ChannelSidebarContainer`,
  `SettingsPageContainer`, `HubAdminContainer` and `AppModals` all exist on
  web; App.tsx is 1,679 lines against the ~1,650 predicted.
- **Phase 2's justification grew rather than shrank**, and that turns out not
  to matter. The hand-mirrored refs in web App.tsx were ~13 when the proposal
  was written and are **19** now; `useWsHandlers` is still frozen (`useMemo`,
  deps `[]`).
- **The bug class the store was meant to remove has never occurred.** The
  proposal's tradeoff paragraph justifies the second state model as buying
  safety from "a frozen memo capturing first-render values". Searching all
  **4,107 lines** of [shipped-log.md](shipped-log.md) — which records every
  real defect this project has found — for stale refs, stale closures and
  frozen handlers returns **nothing**. Nineteen ref mirrors are plumbing we
  pay for in lines, not a source of defects.

The classes that *do* recur in that log are silent fallthroughs, cross-hub and
cross-client gaps, and name drift across process boundaries. A store addresses
none of them.

**Alternatives considered.**

*React Context slices.* Rejected on three counts, all still true: a context
re-renders every consumer on any value change, so voice state changing several
times a second would re-render the message list unless we hand-maintain the
memo discipline a selector gives free; it does nothing for the frozen WS
registry, which reads outside render and would keep every ref; and it turns
"an optional prop a client omits" into "a context field both clients must
supply", directly against the union rule that made the 2026-07-20
consolidation work.

*The ~30-line `useSyncExternalStore` store.* The strongest option on paper —
selectors plus readable/writable outside React, no new dependency — and still
declined, because it buys a second state model ("where does this live?" on
every new feature) against a cost that has produced no bugs. It is deferred,
not refused: see the trigger below.

*Convergence instead.* The tracker already names the better lever
for the same file: web/desktop hook pairs (`useDms`, `useScreenShare`,
`useWhisper`, …) differ mainly in platform access, so they can be hoisted into
`packages/ui` with an injected actions object and **both app copies deleted**.
That removes duplicated code; a store only moves plumbing inside one file.
Desktop is still at 2,055 lines, and it is duplication rather than prop
threading that keeps it there.

**Tradeoff.** App.tsx stays larger than a store would leave it, and every new
piece of WS-visible state still costs a hand-written ref mirror — a real,
recurring papercut we are choosing to keep paying. Accepted because the
alternative is a permanent second state model bought against a hypothetical.

**Outcome.** The trigger to reopen is named and narrow: **the first real defect
caused by a stale ref mirror or a frozen handler reading first-render values.**
When that lands, the store is a ~30-line `packages/core` module and the plan is
already written — Phase 2 of state-access-design.md, unchanged. Two secondary
triggers from the proposal also stand: render tests arriving in `packages/ui`
(providers would then have a harness cost they lack today), and the Android
rewrite becoming near-term (a third client raises the value of components that
self-serve state).

## Devices stay subkeys, and a device certifies itself at first auth

*(2026-12-18: superseded in part by "Identity control: a stable id, one master
device, recovery by guardians" at the top of this file. Devices stay subkeys,
but the master is no longer derived from the phrase and there is no subkey 0:
every device's cert is signed by the controller key of one master device, and
no home hub is designated automatically.)*

**Decision** (2026-09-05, implemented web + hub the same day): Wavvon keeps the
master-key → per-device-cert identity model, and issues a device its self-cert
the first time it **authenticates at a hub** — not the first time its owner
opens Settings → Devices and types a name.

The question that forced this was the reverse one: whether to drop subkeys
entirely, give every device the same master seed by importing an exported
profile, and stop replicating personal-axis state at all. That framing came
from a real frustration — the roster-pubkey/master-pubkey split is invisible
until something crosses it, and then it silently does nothing.

What settled it is that the split was never the bug. **The trigger was.** The
cert is the only thing linking a roster pubkey to the master a home hub list is
signed by and stored under, and `issueSelfCert` was reachable only from the
device *naming* flow. Almost nobody names a device, so almost no identity had a
link on any hub: no hub could find its designation, DM mirroring skipped it, and
a sender's hub declined to fan out — with no error anywhere. Binding an
identity-critical record to a cosmetic action is the defect; the record itself
is fine.

**Alternatives considered.**

*One key, N devices, carried as an exported file.* Delete pairing and subkeys
(≈210 references in the server, ≈200 in the clients), make multi-device an
import of the `.wavvon-backup`/`wavvon-archive` the clients already produce, and
shrink the home hub designation to a single hub. Genuinely smaller, and it
dissolves the roster/master split by construction rather than fixing it.
Rejected on evidence: Matrix converged independently on exactly Wavvon's shape —
cross-signing ([MSC1756](https://github.com/matrix-org/matrix-spec-proposals/pull/1756))
has a master key signing a self-signing key that signs each device, and a device
is registered at **login**, with its name purely cosmetic. Per-device keys buy
two things the single-key model cannot: revoking one device without burning the
identity, and a compromised device that does not hand over the whole identity.
The opposite path exists in the wild (Nostr: the key *is* the identity, carried
around by hand) and its lived failure mode is exactly private-key hygiene.

*Matrix's own answer to "where do I deliver?"* is worth recording because we
cannot copy it: their MXID is `@user:server`, so the server is inside the
identity and DNS resolves delivery — no designation, no signed list, no link to
maintain. They paid for it with a decade of no account portability
([MSC1228](https://github.com/matrix-org/matrix-spec-proposals/pull/1228), open
since 2018), and are now moving toward keys-as-user-IDs to get it back
([MSC4243](https://github.com/matrix-org/matrix-spec-proposals/pull/4243),
[MSC4080](https://github.com/matrix-org/matrix-spec-proposals/pull/4080),
[MSC4348](https://github.com/matrix-org/matrix-spec-proposals/pull/4348) — none
with a qualifying implementation yet). Wavvon already has key-as-identity, which
is why it meets this problem first and has nothing finished to copy.

**Tradeoff.** Keeping per-device keys keeps the machinery: certs, revocations,
pairing, and a device that holds no master seed. It also keeps a coupling worth
naming — a paired device has no local entropy to derive the prefs blob key, so
"sync the own-message stash through the prefs blob" is not available to it. That
is the same wall Matrix hit and answered with server-side encrypted secret
storage ([MSC1946](https://github.com/matrix-org/matrix-spec-proposals/pull/1946),
shipped as 4S and now the default in Element). Our equivalent,
[identity-vault.md](identity-vault.md), stayed parked — and was **rejected
later the same day** (see the entry at the top of this file). So the price
named here is one the project declines to pay: per-device keys stay, and the
user who keeps nothing loses their identity. What that costs concretely is the
own-message stash, which now has no cheap route at all.

**Outcome.** Two things had to change together, and the second was only visible
once the first was written. `!!subkey_cert` was standing in for "this is a
paired device" in four places, and once every device holds a cert that proxy
inverts — `ensureHomeHubDesignation` would have stopped publishing for
everyone, trading a silent bug for a worse one. The exact test is local: a
paired device's seed derives a *different* master than the cert it was handed
names, so `holdsMasterSeed()` (Wavvon-clients:
`apps/web/src/identity/store.ts`) is the predicate, and all four sites use it.
On the hub, the fan-out resolver
(Wavvon-server: `crates/hub/src/routes/dms/messages.rs`) read only
`users.master_pubkey` while the mirror path's `master_of` already fell back to
`subkey_certs` — so a member whose cert was registered without a re-auth was
mirrored to but never fanned out to. Both now call `master_of`.

## A paired device authenticates at the hub, never at the farm

**Decision** (2026-09-05, implemented web + farm the same day): a farm-managed
hub tells clients to send `/auth/*` to the farm — that is what
`/info.farm_url` means, and it is what gives a farm one token across all its
hubs. An identity holding a **subkey cert** is exempt: it authenticates at the
hub itself.

Resolving a subkey to the identity it speaks for is the hub's job and only the
hub can do it. `resolve_canonical_identity` reads either the cert the client
presents or the device row the pairing flow registered with *that hub*, and a
farm has neither. So a paired device sent to the farm got a farm token whose
subject was its own subkey — and the hub, which trusts a farm token's subject
completely, seated it as a brand-new user. The join succeeded. Nothing logged
anything. The device was simply somebody else, on every farm-hosted hub, and
the two accounts diverged from there: separate roles, separate DM ratchet,
separate everything.

The farm's own `/auth/verify` now also resolves a **presented** cert
(`subkey_cert` in the body, which every client already sends) to its master,
filling in the `master` field its token payload has always declared and the
`farm_users.master_pubkey` column that has always existed — the code said
"no cert resolution in Phase 1 — that lives on the hub still". That is worth
having on its own, but it does not cover this case: the web pairing flow does
not carry a cert into the join, it registers the device with the hub, so the
farm sees no cert to resolve.

**Alternatives considered.**

*Give the farm a device registry.* The farm would hold certs farm-wide and
resolve any of its hubs' paired devices. It is the shape that keeps SSO for
paired devices too, and it is a real feature: a second identity store, its own
revocation path, and a new answer to "which of these two registries is
authoritative when they disagree". Not for a case that today has no reported
user.

*Have the hub re-resolve the farm token's subject.* The hub would look up the
subject in its own device table and swap in the master. Cheap, and wrong in a
way that is hard to see: it makes a farm token mean something different
depending on which hub redeems it, and the hub cannot tell "this subkey belongs
to a master I know" from "this pubkey happens to be in my devices table for
another reason" without the cert the token never carried.

**Tradeoff.** A paired device loses farm SSO: it authenticates per hub, like
every device on a standalone hub does. In exchange it is the same user
everywhere, which is the whole point of pairing.

**Outcome.** `28-pairing` passes against a farm-hosted `/hub/<pubkey>` — it
had been failing there, and only there, since the shape existed. Found by
pointing the live suite at a farm-hosted hub through e2e-topology's
`farmbrowser` stage; no in-process suite could see it, because both halves
(client and farm) behaved exactly as written.

## An invite link does not stop at the recovery phrase

**Decision** (2026-09-03, implemented web the same day): a visitor who arrives
on `/join/<code>` and creates an identity is not shown the 24 words on the way
in. The identity is created, labelled with the suggested name, and taken
straight to the profile step; the welcome screen that names the hub does the
joining. The phrase moves to **after** the first message, and until the key has
actually left the browser the client says so continuously.

The old flow put the phrase screen between a clicked link and a first message,
with the copy "Anyone with this phrase can control your identity" and a button
reading "I saved my phrase — Continue". Nothing verified that claim, and at
that moment the visitor has nothing to lose, which is the worst possible time
to ask anyone to write anything down. It bought friction and no safety.

What replaces it has to be un-losable, because nothing else holds a copy: the
seed lives in one browser's IndexedDB, passkeys here are the hub's own session
credential rather than a seed wrapper, and the PRF-derived identity path that
would have changed that was pulled in July when the provider matrix came back
too thin (see "Passkey PRF output is the identity entropy" below, and clients
`9afe8b0`). So the unsaved state is **three fixed things, no toast**: a marker
on the settings gear, which is always on screen and never moves; a line in the
backup section saying the identity exists only in this browser; and one prompt
at the first message the user sends, whose "Not now" leaves the marker rather
than clearing it. Revealing the phrase or exporting a `.wavvon-backup` clears
all three.

Every other entry path still hands the key over on the way in and is recorded
as having done so: creating deliberately shows the words and asks, recovering
means the user typed them, and a paired device holds a subkey it could never
reveal a phrase for — asking it would be a lie. The flags are per account and
**device-local, never synced**: the prefs blob is decrypted with a key derived
from the very seed they are about, so a browser that has lost that seed could
not read them, and a second browser asking again is the correct answer.

**Alternatives considered.**

- **Keep the gate.** Rejected: it was already an unverified self-attestation.
  Trading a placebo for something that can actually work is not a safety loss.
- **Verify the phrase by asking for words back.** Rejected for the invite path
  — it makes the wall taller at the moment we are trying to lower it. It is the
  right shape for the deliberate create flow if that ever needs strengthening.
- **A toast after joining.** Rejected: a reminder that can be dismissed into
  nowhere is worse than the gate it replaced, because it also feels handled.
- **Auto-join without the welcome screen.** Rejected: the screen names the hub,
  shows who hosts it and its icon, and is the only confirmation between a link
  someone was handed and joining. One click on a screen that says where you are
  going is not the friction that was hurting.
- **Defer until the passkey path returns.** Rejected: that path has no date, it
  depends on WebAuthn PRF support this codebase does not control, and the
  invite flow is the one people actually arrive through today.

**Tradeoff accepted**: there is now a window in which an identity exists with
no copy anywhere. It closes the first time the user posts, and the marker
persists until they act — but a browser wiped before either still loses the
identity, silently. That is the price of not asking for 24 words at the door,
and it is why the state is a fixture rather than a notification.

## Passkeys belong to the hub, so the user build has none

> **Superseded 2026-11-21** by "Passkeys removed": there are no passkeys in
> either build any more.

**Decision** (2026-08-29): a passkey affordance is rendered only when the page
is served from the hub it would authenticate against. In the hub build that is
always true; in the user build, hosted on our own domain, it is never true. The
user build therefore has no passkeys at all, and signing in there is the
recovery phrase or the backup file.

This closes the open RP ID question from the two-build split, and the answer is
that the user build's RP ID has no bearing on hubs: it never gets to pick one.
A passkey's rp_id is the hub's own hostname (`webauthn_rp_id`, defaulting to
the host in `public_url`), and a browser only lets a page use an rp_id its own
origin is registrable under. A page on `app.wavvon.example` asking for
`chat.example` is refused by the browser, not by us. Nothing about that is a
policy we can set.

Before this, both builds rendered the passkey section and the add-hub modal's
"use a passkey" button, and the user build's version failed at the ceremony
with a SecurityError translated into "open the hub URL directly".

**Alternatives considered.**

- **Related Origin Requests** — a hub publishes `/.well-known/webauthn` listing
  the user client's origin, and a browser then allows that origin to use the
  hub's rp_id. This is the mechanism designed for exactly this shape. Rejected
  for now on two counts: browser support is recent and uneven, so it would work
  for some visitors and fail for others with no way to tell them apart in
  advance; and it asks every hub operator to publish a well-known file naming
  *our* domain, which makes a federated hub's passkeys depend on a host the
  operator does not run. Revisit if the user build ever becomes the primary
  entry point — the cost is one static file per hub and a capability string.
- **Ship the buttons and let the ceremony fail** — what we had. The failure is
  a system dialog followed by an error, at the moment someone is trying to sign
  in.
- **Gate on the build flag instead of the origin.** Simpler by one comparison,
  and wrong for anyone self-hosting either build: the constraint is where the
  page is served from, which a build flag does not know. The check is
  `passkeysUsableWith(hubUrl)` in the web client's platform layer.

**Tradeoff.** Someone who moves from a hub's page to the user client loses
passkey sign-in — the handover screen says so. They keep it whenever they open
the hub's own address, which is also the only place it ever worked.

**Outcome.** Hub build unchanged; user build has no passkey UI. A hub that
overrides `webauthn_rp_id` to a parent domain would in principle admit a
sibling origin, and the client says no there too: the rp_id is not on `/info`,
and finding out costs starting a ceremony.

## The directory is English only; the clients stay translated

**Decision** (2026-08-29): the discovery site ships one language. The clients
keep their four (en/it/es/de) and can gain more.

The directory was translated into six languages and reverted the same day. The
revert is the decision worth recording, because the translation looked
obviously right: the directory is the first Wavvon surface a stranger meets,
and it was the only one with no translation at all.

What that missed is that a directory is a frame around other people's writing.
Its content is the listings — a hub's name and bio, a bot's command
descriptions, a client's feature notes — and every word of that is written by
whoever published it, in whatever language they chose. The site cannot
translate it and should not try. So translating the site translated the
navigation, the filter labels and the empty states, and left a Portuguese
reader looking at Portuguese chrome wrapped around English listings.

**Alternatives considered.**

- **Keep the six and accept the mixed page.** A reader still gets their own
  language for the parts we wrote. Rejected because those parts are the small
  ones, and the price was permanent: `[locale]` routing, an Accept-Language
  middleware, a switcher, a coverage gate, six catalogues to hold in step, and
  168 prerendered documentation pages instead of 28 — all to be re-paid on
  every page added.
- **Machine-translate the listings on render.** Rejected: a hub's own
  description of itself is not ours to rewrite, and a wrong translation of an
  admission rule or a moderation policy is worse than one the reader has to
  paste into a translator knowingly.
- **Let publishers declare translations of their own listing text.** Not
  rejected — deferred. This is the version that would actually work, because
  it puts the words in the hands of whoever wrote them. It is a wire-format
  question, not a website question, and nothing today asks for it.

**Tradeoff.** A reader who does not read English meets an English directory.
That is a real cost and it is the one we chose: they were going to meet
English listings regardless, and the client they end up in — the thing they
will actually spend time in — is translated.

**Outcome.** 3,164 lines deleted from the discovery repo, no dictionary in the
browser bundle, and a note in that repo's `CLAUDE.md` saying not to bring it
back without solving the listings first.

## Every listing on the directory is signed, bots included

**Decision** (2026-08-28): a listing is published by proving possession of the
key it names, and removed the same way. No exceptions.

Hubs, clients and skins had done this from the start. Bots had not, and it was
an oversight that read like a design: `POST /api/bots` believed whatever
`pubkey` the body carried, `PUT` overwrote on the same terms, and `DELETE`
took no credential at all — a bare `curl -X DELETE` removed anybody's listing.
The submit page was a form that asked an author to *type* a public key.

**Alternatives considered.**

- **A moderation queue.** Approving listings would stop the takeover, and would
  make the directory a gatekeeper — the one thing it must never become. It also
  scales with our attention rather than with the network.
- **An API token per publisher.** A credential we issue is a credential we can
  revoke, which is the same gatekeeping wearing a different hat, and it means
  running an account system for a site that deliberately has no accounts.
- **Leave it; a bot listing is low value.** Rejected on the shape of the bug
  rather than its blast radius: an unauthenticated delete is not a small
  version of a problem, it is the problem.

**Tradeoff that decided it.** Signing costs a publisher one signature and costs
this site nothing to verify, because the primitive was already there for three
other listing types. The alternative that "costs less" costs a policy.

**Outcome.** `POST /api/bots` takes `{payload, sig}` and verifies through the
same `signed-listing.ts` as clients and skins; `DELETE` requires a signature
over the pubkey. `PUT` is gone — republishing updates, and one write path is
easier to reason about than two. `/bots/submit` is gone with it: a bot runs on
its author's machine and already speaks this API, exactly as a hub publishes
itself.

---

## The directory does not probe hubs

**Decision** (2026-08-28): uptime tracking is removed. Discovery makes no
scheduled outbound request of any kind, and a listing that has gone stale is
reported by whoever noticed.

It was built as designed in [discovery-v2.md](discovery-v2.md) — a ping every
fifteen minutes, a `hub_pings` table, a 7-day percentage on every card — and
then deleted.

**Alternatives considered.**

- **Keep it, cache the aggregate.** A denormalised column would fix the query
  cost. Rejected because it fixes the cheaper half of the problem and leaves a
  table growing at 2,880 rows per hub per month for a number nobody browses by.
- **Probe on demand, when somebody opens a hub's page.** Genuinely tempting:
  the cost becomes O(views) instead of O(hubs), and no table is needed.
  Rejected for now because it still makes the directory a thing that reaches
  out to hubs on a schedule set by strangers, and because the reported-listing
  path covers the same need at zero infrastructure. Worth revisiting if reports
  turn out not to arrive.

**Tradeoff that decided it.** The probing itself was never expensive — a
thousand hubs every fifteen minutes is about one request a second. What was
expensive was rendering: the browse page computed the 7-day aggregate per card,
per render. And a directory of communities is not a status page; the question a
reader asks is "is this for me", not "what was its availability last week".

**Outcome.** The `hub_pings` table, `lib/uptime.ts`,
`POST /api/internal/ping-hubs` and `CRON_SECRET` are gone. The hub detail page
says plainly that the directory does not probe, so a dead address stays listed
until somebody reports it, and offers the report link next to that sentence.

---

## A hub is self-hosted; no client creates one

**Decision** (2026-08-28): a hub comes into existence because somebody ran the
binary on their own server. There is no flow, in any client or on the
directory, that creates one for you.

A **farm** is the server-side aggregate of hubs an operator runs, and it is
**not a client concept**. The farm admin panel, its settings, quotas and
creation policy, and the eighteen Tauri commands behind them are removed from
web, desktop and the Tauri shell. An operator who chooses to run hubs for other
people is a **provider**, and the directory lists that offer at `/providers`.
That list is a curated file in the directory's own repository, not a registry
farms publish to: hubs, clients and bots describe themselves and are signed,
while a page about which companies sell hosting is editorial.

**Alternatives considered.**

- **Keep creation, restrict it to your own farm.** A farm operator would have
  kept a provisioning UI inside the client. Rejected because it leaves the farm
  noun in the client to serve one rare user, and the same operator already has
  a server in front of them — the place where provisioning belongs.
- **Keep the hosted wizard, drop only the in-client path.** Rejected: the wizard
  hands somebody a hub they did not install, which is the thing being ruled out.
  Halfway would have left the bootstrap-token handshake and the signed template
  catalogue alive with nothing to feed.
- **Delete farms from the directory entirely.** Rejected: renting out capacity
  is a real choice an operator can make, and somebody who cannot run a server
  still needs a road. What was wrong was the *noun*, not the listing.

**Tradeoff that decided it.** Creating a hub for somebody is the one operation
that makes the network depend on whoever performed it — a hub you did not
install sits on hardware you do not control, provisioned by a flow you did not
run. Every other part of Wavvon is arranged so that no such dependency exists.
Removing the flow costs the least technical user a click and gains the property
that owning a hub and running a hub are the same act.

**Outcome.** The `seed` crate — a cross-farm registry nothing ever read — is
deleted; discovery's provider list answers the same question and is the only
one with a reader. Discovery loses `/new`, `/api/wizard/generate`,
`/api/bootstrap/redeem`, the `bootstrap_tokens` table, the config-template
catalogue and `/submit`; `/farms` becomes `/providers`, a curated file rather than a table. The clients lose the
creation wizard, the farm admin surface and 103 translation keys per locale.
Two things keep the word "farm" deliberately: `farm_url` on the hub's `/info`
(renaming it is a wire-format change) and the path-prefix parsing a client needs
to join a hub that shares a host. [hub-creation-wizard.md](hub-creation-wizard.md)
is superseded; the hub's own first-run bootstrap is untouched.

## Two web clients: one per hub, one per user

> **Partly superseded 2026-12-18** by "A hub hosts the client its admin names,
> and an invite offers the clients they list": the hub build is no longer
> baked into the hub image; it is the archive an admin may choose to host, and
> an invite opens a page listing the clients the admin offers.

**Decision** (2026-08-25): the web client ships as **two builds from one
codebase**.

- The **hub build** is what a hub serves from its own origin
  (`WAVVON_WEB_CLIENT_DIR`, unchanged). It shows *that hub and its
  interconnections* — nothing else. No hub switcher, no add-hub, no directory,
  no create-hub, no home-hub list. It is version-matched to the hub that serves
  it, so an operator upgrades when they like and their users are never served a
  client newer than their hub.
- The **user build** is served from one origin we host, next to the directory,
  always at the current release. This is the only build that knows what a *list
  of hubs* is: identity, the hub list, home hubs, discovery, multi-hub
  switching.

This supersedes the "Distribution: hosted page vs. browser extension" row in
[browser-client.md](browser-client.md), which named hub-served as the primary
path for a single multi-hub client. Both halves of that stance survive, split by
job rather than ranked.

**What this buys, stated precisely.** Not less code — the hub build still needs
identity, backup, channels, voice, settings, and the shared surface is ~90%.
What it removes is a *concept*: in a hub's origin there is no such thing as a
list of hubs. Every edge case of the previous few days — an invite link landing
you where your identity does not exist, per-origin identities that diverge, a
hub list that must be taught to travel — needed that concept to exist in N
origins. Now it exists in one.

It also fixes version skew in the direction that was hurting: an old hub used to
serve an old *client*, so its users sat on a stale UI. Now the stale client only
ever talks to the hub it matches, and the user build (always current) degrades
per hub through the capability strings that already exist for exactly this.

**The invite link still points at the hub's own origin.** Deliberate: the
on-ramp must not depend on our domain being up, unblocked, or paid for, and the
hub operator keeps sovereignty over how people arrive. A newcomer sees one hub
and zero concepts, which is also the better onboarding. The user build is an
upgrade offered from there, not a requirement.

**Handing an identity from the hub build to the user build.** A button — put on
the **identity-creation screen**, not buried in settings — opens the user build
in a window and hands over `{hub_url, invite_code?, seed_hex?}` by
`postMessage`, targeted at the user build's origin (a build-time constant).
The receiving side shows the sending `event.origin` and the key fingerprint and
**asks**, offering two answers: join that hub with the identity you already
have (the seed is dropped, the invite code is used with the existing key), or
bring this identity in as another account. On acknowledgement the hub build
wipes its local key and records that it migrated, so a later visit to that
origin redirects instead of offering a fresh start — which is what stops one
person becoming two users on one hub.

Three constraints on that flow, none optional:

- **The seed never travels in a URL** — not in a query, not in a fragment. It
  would land in history, in the referrer, and in logs. `postMessage` to an
  explicit target origin exists precisely so it does not have to.
- **No silent import.** Without a confirmation naming the origin and the
  fingerprint, any page could open the user build and push in an identity, or a
  hostile hub into the list.
- A blocked or closed window falls back to the recovery phrase or
  `.wavvon-backup`, both already shipped.

**Passkeys do not migrate, and the button's placement is the fix.** A passkey's
private key lives in the authenticator bound to the RP ID, which is the origin;
no message can move it. Offered at identity creation, there is nothing to move.
Clicked months later, the seed moves, the old passkey is dead weight on the
hub's origin, and the user makes a new one where they land. Worth saying out
loud rather than discovering.

**The automatic home-hub designation stays in both builds.** It reads oddly in
the hub build — publishing a list to a client that has no UI for editing it —
but the hub already holds that identity's profile, so its personal-axis state is
on that box either way; designating it does not extend trust, it states what is
already true. The prefs blob and the DM inbox then have a home, and a user who
never leaves that hub never needs the concept. Changing the list is one of the
things you graduate to the user build for.

The one place it degrades is a **LAN hub as your only home hub**: personal state
on a box that is unreachable when you are off that network. Accepted — LAN is
its own track ([lan-mode.md](lan-mode.md)) and the hub build is already its only
web path.

**This kills the `web+wavvon:` protocol-handler idea** (removed from
future-features.md the same day). It existed to guess where a user's client
lived; with a user build at a known URL, the target is a build-time constant and
the handover is an explicit, user-initiated message. No Safari gap, no
undetectable registration.

**Tradeoff.** A build matrix: every new feature must answer "which build is this
in?", and the answer is not always obvious. The gate is cheap — `constants.ts`
already does exactly this for `DISCOVERY_URL` (a build-time `null` with every
entry point written as `DISCOVERY_URL ? … : undefined`) — but the discipline is
ongoing, and CI has to build both. And the strip must be defined as "no hub
list, no directory, no create-hub, no switcher", **not** as "one origin only":
alliance channels, messages and forum already reach the user through their own
hub as a proxy, but alliance *voice* deliberately dials the owning hub's relay
direct ([alliances.md](alliances.md)). A single-origin build breaks it.

## The first hub you sign in to becomes your home hub, and the hub list rides the prefs blob

> **Partly superseded 2026-08-25** by "Two web clients: one per hub, one per
> user" directly above: the `web+wavvon:` protocol-handler idea this entry
> calls promising is killed there and removed from future-features.md. The
> auto-designation and the hub list in the prefs blob stand.

**Decision** (2026-08-25): a web client that reaches a hub with no
`HomeHubList` published for that account publishes one naming that hub, slot 0,
sequence 1 — once, never overwriting an existing designation, including one the
user deliberately emptied. And `wavvon:saved_hubs` joins the synced-settings
map, so the hub list travels in the encrypted prefs blob alongside theme and
language.

The two halves are one decision. An account with no hub is not a thing that
exists, so there is no reason to make the user find
Settings → Manage accounts → Home hubs before their personal-axis state has
anywhere to live — and until a designation exists, `resolveTargets` in
`prefsSync.ts` falls back to whatever hubs the session happens to be connected
to, which is not a durable home. Once the designation is automatic, the hub list
has somewhere to be stored, and clearing browser data stops costing the user the
map of where their communities are: the phrase restores the key, the key
decrypts the blob, the blob names the hubs.

**Why not carry the hub list in `.wavvon-backup`.** It was the first answer, and
it is worse. The file's payload is one account's `{label, secret_key_hex}`,
mirrored byte-for-byte in `apps/desktop/src-tauri/src/backup.rs` against a fixed
test vector — a field added there is a wire-format change in two repos for data
that is neither identity nor secret. The prefs blob already exists, already
syncs, already encrypts under a phrase-derived key, and already has a
version counter. The backup file's job is the seed; the hub list is state.

**Why not try to share storage across hub origins.** Each hub serves its own
copy of the web client from its own origin, and browser storage is per-origin —
so the identity set up on hub A's page is invisible on hub B's page, which is
what makes an invite link feel like it loses your account. There is no fix
available to a web page: cookies are per-domain too, a shared third-party
origin in an iframe is dead under storage partitioning in every modern browser,
and a page cannot read a file without the user picking it. The two mechanisms
that would work are outside the page — a browser extension
(`chrome.storage.local` is per-extension, not per-origin; considered and
rejected in [browser-client.md](browser-client.md) for maintenance cost) and
`navigator.registerProtocolHandler("web+wavvon", …)`, which makes one page on
the device the handler for every Wavvon deep link. The latter is the promising
one and is written up as an idea, not built:
[future-features.md](future-features.md).

**Tradeoff.** The hub list syncs last-writer-wins like every other value in the
blob, so two browsers open at once, each adding a different hub, lose one
addition until it is re-added. A union merge trades that for zombie hubs — a
hub removed on one device coming back from the other — which is the worse
failure, so LWW stands until a tombstone is worth building. And a browser with
nothing saved has no hub to sync through at all: `startPrefsSync` returns null,
and the first hub added in that session syncs nothing until the next page load.
Both ceilings are marked in the source.

**Consequence worth knowing.** Federated DM delivery already prefers the
designation over the stored `hub_url` (`routes/dms/messages.rs`, step 3), so a
designation existing changes where inbound DMs land — and the web client reads
conversations from the *active* hub, not from the home hub list. For the usual
case those are the same hub. For a user who signs in to one hub, abandons it and
lives on another, a friend's DM now goes to the abandoned one and is only
visible after switching to it. That is the client not yet reading the canonical
inbox the design calls for ([home-hub.md](home-hub.md) "DM delivery"), not the
designation being wrong; making the auto-designation the default is what exposed
it to everyone rather than only to users who published a list by hand.

## Outbound packet loss rides on `pong`, and is absent rather than zero

**Decision** (2026-08-22): the relay counts gaps in each sender's cleartext
`ctr` and returns the percentage on the existing `pong`, as an optional field
gated by a `voice.loss` capability. When there is no answer the field is
**omitted**, never sent as `0.0`.

Outbound loss can only be measured at the relay. A sender cannot know which of
its own datagrams were dropped, which is why the connection panel shipped with
inbound loss and a sentence explaining the gap rather than a fabricated zero.
The relay can: every voice packet's `[key_id][ctr][ts]` header is cleartext, so
reading a counter decrypts nothing and the hub stays a header-only forwarder.

**Alternative — a periodic stat frame.** The obvious shape, and one more
heartbeat: the client already sends `ping` every two seconds for latency, and
the panel already had somewhere to put a number. A second timer on the same
interval to the same client, carrying one float, is a mechanism where a field
would do. `pong` also keeps the hub stateless in the sense that matters — there
is still no probe table; the reply reads a map the relay maintains anyway.

**Alternative — always send a number, zero when unknown.** Rejected, and this
is the load-bearing half of the decision. A client cannot distinguish "this hub
does not measure outbound loss" from "your loss is 0.0%" if the hub answers 0.0
to both, and there are three ways to have no answer: not in voice, fewer than
two packets sent, and an older hub. A reassuring zero in any of them is worse
than an em dash, and it is the exact failure the panel was built to avoid.

**Tradeoff.** Loss is cumulative per voice session, so a long call dilutes a bad
patch into its average. Deliberate: the inbound figure alongside it has the same
property, and two numbers in one panel computed on different windows would
mislead more than either window being wrong. Both move to a sliding window
together, or neither. Marked in the source as a shared ceiling.

**Also settled**: the figure is keyed by pubkey and answered only to the socket
it belongs to. One participant's uplink is not the channel's business, and
publishing it to the roster would turn diagnostics into gossip.

**Outcome**: `voice_loss.rs` (~80 lines, pure, unit-tested), three integration
tests over the WS reply, one capability string, and one optional field. The
arithmetic deliberately mirrors `connectionStats.ts` — expected from the counter
span rather than elapsed time, so a silent participant is not reported as 100%
lost, and reordering is not loss on a QUIC datagram path where it is routine.

## Alliance voice: the owning hub's relay is the room, and visitors dial it directly

**Decision** (2026-08-22): a member of hub B joining voice in an alliance
channel owned by hub A authenticates to **hub A** with a short-lived,
hub-B-signed grant, receives a session scoped to `alliance_voice`, and dials
hub A's WebTransport relay directly. One room, on one hub, one sender-id space,
one E2E key fan-out. Design: [alliances.md](alliances.md) "Voice in alliance
channels".

This also **retires a claim the wiki carried for a year** — that cross-hub voice
"needs a relay redesign". It needs none: `voice_wt.rs`, `voice_channels`,
`voice_sender_ids`, the datagram header and the sender-key construction are all
untouched, so there is no `wire-format.md` entry and no three-way identity-crate
mirror. The visitor proves its own identity to hub A by challenge-response; only
its display name is hub-vouched, rendered mediated exactly like federated forum
authorship.

**Alternatives considered**: (a) a relay-to-relay mesh, hub B forwarding its
participants' datagrams into hub A's room — rejected: `sender_id` is a
per-channel u16 allocated locally, so two hubs collide; it also needs a
virtual-participant lifecycle, hub-to-hub relaying of `voice_key_offer` bundles,
and a third failure domain (mid-hub down while both endpoints are up), and it
buys only "the client keeps one connection" on a client that is already
multi-hub. (b) Merging rooms across every member hub — rejected on the ground
forum federation already rejected replication: no authoritative copy means
roster reconciliation and split-brain, for a surface where one room on one
server is simply correct.

**Tradeoff**: availability for simplicity. Hub A offline means its shared voice
channel is unjoinable — exactly as its shared *text* channel already is. And a
visitor's IP reaches hub A, which the join confirmation discloses by naming the
host being dialed. The scope is enforced as an **allowlist** (`/info`, the WS
limited to six voice/key frames, the two `dh-key` routes) rather than a denylist,
because the `lobby` scope's history is that a denylist grows a hole every time a
route is added.

**Outcome**: capability string `voice.alliance`; one optional field on
`/auth/verify`; one new route on the origin hub; one additive visitor table; one
additive `voice_remote_join` policy column on `alliance_shared_channels`. No
`users` row is created for a visitor, so "no message read access" is structural
rather than a check someone can forget.

## Certification relay inside a farm: the receiving hub pulls the portfolio

**Decision** (2026-08-22): when a hub's `cert_mode` gate is not satisfied by the
certs presented in `/auth/verify`, the hub **fetches the candidate's portfolio
itself** from each configured trusted issuer (`GET
/identity/{master}/certs`), bounded at 8 concurrent issuers, 2 s each, cached
10 minutes, failure-is-a-miss. Design:
[hub-certifications.md](hub-certifications.md) §11.

The trust wiring already shipped and the payoff never arrived, for one reason:
**nothing presents a cert.** No client sends the `certifications` array
`/auth/verify` has accepted since Layer 2 landed, so a hub setting `cert_mode`
to anything but `none` today rejects *everyone* with `cert_required`. The
feature is a lockout, not a relay. Pull makes it work with zero client
releases — which matters more than usual while the web client the hub itself
serves is the only delivery target.

**Alternatives considered**: (a) client push as the sole mechanism, per the
original §4 design — rejected as the only path: it needs the client to poll
`/certs/me` on every known hub, deposit into a portfolio, read the target's
advertised `cert_requirement` and select a subset, i.e. client work before the
server feature does anything; the privacy argument for client-side selection
(don't leak your membership list) does not apply intra-farm, where one operator
runs both hubs anyway. Push stays as the fast path — it is already implemented
and needs no hop. (b) A farm-level reputation store — rejected: it makes the
farm a trust root for reputation, which `hub/src/farm_siblings.rs` was written
specifically to avoid and which `farm-model.md` excludes ("hosting + SSO +
inbox"). (c) Auto-granting good standing to siblings' members — rejected in
`farm_siblings.rs`'s own header and still rejected: one complacent hub becomes a
pass factory for the whole farm.

**Tradeoff**: up to 8 outbound calls on a first auth that would otherwise be
refused — paid only on the miss path, only by a hub whose admin opted in, and
cached after. Intra-farm those calls are loopback, so the case the relay exists
for is the cheapest one.

**Outcome**: no capability string (nothing a client branches on changes — that
is the test), no `openapi.yaml` change. It also uncovered a live bug that must
be fixed first: `farm_siblings` writes `cert_trusted_issuers` as bare pubkey
strings while `certs::load_trusted_issuers` parses `Vec<TrustedIssuer>` and
swallows the mismatch into `unwrap_or_default()`, so sibling trust currently
resolves to an **empty list** — and because `farm_siblings::read_set` reads the
same key as `Vec<String>`, its write also **overwrites an admin's configured
issuers**. Another `unwrap_or_default()` over a shape mismatch saying nothing.

## Trust roots are a personal preference in the prefs blob, and never clear an admin's bar

> **Partly superseded 2026-12-15** by "A profile says which hubs its badges
> come from, and you mark hubs trusted or distrusted": one trust list becomes
> two (trusted, distrusted) and badges no longer render verified/unverified.
> Storage in the prefs blob and the separation from admission stand.

**Decision** (2026-08-22): user-configurable trust roots — `{pubkey, label}`
entries that make a badge or cert from an otherwise-unknown issuer render as
trusted — live in the **encrypted prefs blob** as one allowlisted key in
`clients/apps/web/src/utils/syncedSettings.ts`. They affect **rendering only**
and never satisfy a hub's `cert_mode` gate. Design:
[server-tags.md](server-tags.md) Part 4.

**Alternatives considered**: (a) `localStorage` — rejected: precisely the gap
the prefs-blob work closed on 2026-08-21, and a trust list that vanishes in
another browser is worse than none, because the badge silently downgrades to
"(unknown issuer)" with no explanation. (b) A typed field on the blob like
`blocked_users` — rejected: a typed field is a wire-format change across the
identity crate, the TS mirror, the desktop mirror and the test vectors; the
generic `settings` map exists so a new preference costs one line. (c) Hub-side
trust roots — rejected: that is the *admin's* decision and already exists as
`cert_trusted_issuers`; viewer state on a community hub breaks the two-axis
rule.

**Tradeoff**: a root added on another device appears here on the next page load,
the propagation limit already recorded for every synced setting. Fine — a trust
root is not time-critical. The real discipline is the separation: letting a
viewer's preference clear an admin's admission bar would be the same pass-factory
failure the cert relay rejects, so the two lists stay strictly apart.

**Outcome**: set starts empty; no shipped defaults, because there is no
Wavvon-blessed authority. Added in context from the badge popover ("Trust this
issuer"); reviewed and removed in Settings → Privacy, one fixed home. Badge and
cert transitivity is promoted from "deferred" to **Won't do** in `ROADMAP.md` —
two documents had independently reached that verdict, so it was a decision
filed as a deferral.

## Farm↔node is TLS to an advertised host, and PostgreSQL is per node

**Decision** (2026-08-22): the two questions blocking the farm multi-node data
plane are answered. (1) The farm dials nodes over **plain TLS to a host the
agent advertises** in its WebSocket `hello`, validated either by CA or by a
pinned certificate digest (`WAVVON_NODE_TLS=ca|pin`) — not over an assumed
private network. (2) Each node runs its **own PostgreSQL**; the farm holds a
per-server connection *template* and never node credentials. Design:
[farm-model.md](farm-model.md) "Multi-node data plane".

**Alternatives considered**: (a) require WireGuard/VPC/SSH between farm and
nodes and keep dialing plaintext — rejected not as weaker security (it is
stronger) but because it moves a prerequisite the farm cannot verify into the
operator's lap, and a farm that silently proxies plaintext over the open
internet when the tunnel drops is the worse failure. Making the transport the
farm's own concern lets the farm *check* it; a private network remains an
operator choice that happens to make `ca`/`pin` trivial. (b) One central
PostgreSQL every node dials across the network — rejected: a single point of
failure for every hub on every node, every query on the wire, and it multiplies
the `WAVVON_DB_MAX_CONNECTIONS`-vs-`max_connections` arithmetic by the node
count.

**Tradeoff**: each node needs a certificate, and backup/restore becomes
per-node. The latter is nearly free — `backup`/`restore` are already per-hub
logical `pg_dump`, so the dump just runs where the data is — but the farm's
admin surface must name which node hosts a hub, or an operator looks for the
dump in the wrong place. The `pin` mode reuses the rotating-self-signed-cert
machinery voice already ships (`voice_cert_hash`), so there is an
implementation to copy rather than invent.

**Outcome**: additive `servers.host` / `tls_mode` / `cert_sha256` /
`db_url_template`, all defaulted so existing single-node rows stay loopback; the
five hardcoded `127.0.0.1` literals in `farm/src/proxy.rs` go on **both** paths
(the WebSocket socket-bridge is the one that will be forgotten). Sequenced
**after** "A PostgreSQL role per hub" — per-node Postgres without a role per hub
isolates between nodes and not within one, the exact gap
`farm/src/db/provision.rs` documents in its own header.

## Settings follow the identity, in the prefs blob, as raw storage strings

**Decision** (2026-08-21): the web client now pushes and pulls the encrypted
prefs blob, and carries the user's settings in it as a generic
`settings: Record<string, string>` map — storage key to the raw string that key
already holds. Which settings ride along is a single allowlist in
`clients/apps/web/src/utils/syncedSettings.ts`; adding one is a one-line change
with no wire-shape edit, and the rule for what qualifies is written there:
a choice about yourself travels, a fact about this machine does not.

The blob, its hub endpoints, its key derivation and its signed envelope all
already existed — the desktop client had a full push/pull round trip and the
hub has stored ciphertext under `/identity/{master}/prefs` since multi-device
landed. Web only ever *read* it, for the backup export. So a second browser on
the same identity, or an identity restored from a `.wavvon-backup`, started
from factory defaults: no theme, no language, no notification choices, no
ignored users. That was the gap `client-parity.md` had tracked as "future work
if a user actually complains", and a user did.

**Alternatives considered**: (a) typed fields per setting, the way
`blocked_users` / `voice_settings` / `hide_birthdays` are modelled — rejected:
every new setting would then be a wire-format change across the TS mirror, the
Rust mirror and the test vectors, which is exactly the tax that kept this
undone; a client only reads back keys it wrote, so the names need no
cross-client agreement. (b) Put the settings in the `.wavvon-backup` file —
rejected: that fixes restore and not a second live device, and it makes an
identity backup a settings backup, which is a different thing with a different
lifetime. (c) Sync through the hub's member state (`PATCH /me`) — rejected:
these are identity-level, not per-hub, and the hub would read them in plaintext.

**Tradeoff**: the blob is pulled once per page load and pushed on change, so a
change made on another device while this one is open lands only on its next
load. Live propagation needs a per-setting answer to "can this hot-apply?" —
language and theme are read at boot and cannot — and that is a bigger design.
A pull that did change something triggers exactly one reload, guarded by a
sessionStorage flag. Every client must round-trip the fields it does not
understand rather than drop them, or the two clients overwrite each other;
desktop's `LocalPrefs` carries `settings` as an opaque `serde_json::Value` for
that reason.

## One voice session per identity, latest join wins

**Decision** (2026-08-21): a pubkey occupies at most one voice channel per
hub. `voice_join` now evicts every prior membership for that pubkey through
the shared `leave_voice` teardown before registering the new one, so a second
device joining a different room takes the session over rather than adding to
it. The web client also sends `voice_leave` on teardown, which it never did —
only the desktop client had.

The hub always assumed the invariant without enforcing it: `voice_channels`,
`voice_sender_ids`, `voice_relay_active`, `voice_last_active`,
`whisper_target_defs` and the staging voice grants are all keyed by pubkey
alone. Two clients on the same identity therefore showed the user in two rooms
of the same hub simultaneously, and — because `leave_voice` is the sole
authority for roster removal while a closed WebTransport session only clears
the audio handle — a web client that left voice stayed in the roster until its
whole WS dropped.

**Alternatives considered**: (a) key the voice state by (pubkey, device) so
multi-device voice is genuinely supported — rejected for now: it touches every
voice side table, the wire roster, sender-id allocation and the encryption key
fan-out, to enable something nobody asked for; (b) reject the second join with
an error — rejected, the user who just double-clicked a channel on their laptop
wants to be there, and "your other device holds the voice session" is a dead
end they cannot act on from the device in front of them.

**Tradeoff**: joining voice from a second device silently kicks the first. That
is the rule most voice platforms apply, and it is recoverable in one click.

## The roadmap splits by commitment level, into three files

> **Partly superseded 2026-09-16** — the split by commitment level stands, but
> two of the three homes are no longer files: designed work and open bugs are
> issues, and the wishlist is Ideas discussions. See "Open work moves to GitHub
> issues; the wiki keeps the why" at the top of this file.

**Decision** (2026-08-21): `ROADMAP.md` becomes an index. The work moves into
`docs/next-up.md` (designed, in flight, plus Blocked and Known issues),
`docs/future-features.md` (intent settled, design pending) and
`docs/wishlist.md` (not committed to). An item moves right to left as it earns
it. `ROADMAP.md` keeps only the index and Won't do, and stays at the repo root
because `Wavvon-server/README.md` links it publicly.

The old file mixed four axes: commitment (Next up, Wishlist), status
(Blocked), kind (Known issues) and decision (Won't do). "Where does this go?"
had no single answer, and entries landed wherever — "Hosted web client"
self-described as *undesigned* while sitting in a wishlist whose sibling
`future-features.md` was defined as the undesigned bucket; "Passkey
registration from desktop" sat in the wishlist while a Blocked section existed
two paragraphs above; `future-features.md` still opened with "Farm layer —
**this is the major next change**, partially implemented" four months after
the farm shipped, and carried a section its own rule said to delete
(gaming, shipped 2026-07-19) plus one marked SUPERSEDED. The new split asks
one question — how committed are we — and the answer is monotonic, so an item
has exactly one home and the promotion path is visible.

**Alternatives considered**: (a) keep one file and enforce the sections
harder — rejected, that is what had been happening; the sections were
documented in `docs/CLAUDE.md` and still drifted, because the taxonomy itself
made two of them near-synonyms; (b) move only the misfiled entries and leave
the structure — considered and started, then rejected once the third
mis-sorted item turned up: the placements were symptoms; (c) a fourth file for
bugs — rejected, it would break the single axis. Known issues live in
next-up.md under a header stating they are open and not necessarily scheduled,
which is the honest reading and the one thing the commitment axis cannot say
about a bug on its own.

**Tradeoff**: the whole picture now takes three files instead of one, and 19
wiki documents plus a public README link to `ROADMAP.md`. Keeping the path and
making it an index preserves every one of those links; the deep ones that
named a section were already rotten — `README.md` pointed at a "Recently
shipped" section the roadmap never had, at a "Gaming Tier 3" wishlist item
neither the roadmap nor `gaming.md` contained, and at an E2E v2 wishlist entry
that shipped 2026-06-30.

**Outcome**: `docs/CLAUDE.md` updated in the same change, since it specified
the section list this replaces. No content was dropped without a destination:
shipped sections were deleted with the shipped log as their record, and
`docs/README.md`'s dangling `games-sdk.md` links went with the games removal
that had orphaned them.

## Every bot is an external bot — the self-service bot system is removed

> **Superseded 2026-09-26** by "A bot is a client like any other" at the top
> of this file: there is no bot model at all now, external or otherwise.

**Decision** (2026-08-21): the hub has one bot model. A bot is an Ed25519
keypair its operator owns, invited to a hub by pubkey by someone holding
`MANAGE_ROLES` or `ADMIN`, accepted by signing the invite token, and
authenticated from then on through the normal challenge-response flow with
`is_bot: true`. `POST /admin/bots` — which minted a synthetic `bot_<uuid>`
identity plus a bearer token and could be called by *any authenticated
member* with no permission check — is gone, along with the `bots`,
`bot_slash_commands` and `bot_tokens` tables and `authenticate_bot`.

A bot running on the same machine as the hub is still an external bot.
Co-location is a deployment detail; it was never an identity model.

The two systems were near-duplicates. `bot_profiles` (external) is a
superset of `bots` (self-service) except for `token_hash` and
`created_by`, and `bot_commands` duplicated `bot_slash_commands`. This is
the "duplicate endpoints get folded, not versioned side by side"
constraint, and it had already produced the failure that constraint
predicts: `routes/bots/voice.rs` carried a comment explaining that the
`can_speak_voice` grant gates external bots and *deliberately does not*
gate the self-service voice endpoints, because self-service bots never
populate `bot_profiles`. A capability gate that silently does not apply to
half the bots on the hub is the silent-fallthrough bug class this
codebase has been bitten by twice before.

Removing it also removes a special case from the capability resolver.
`effective_capabilities` read "no `bot_profiles` row → self-service bot →
a grant is effective on its own"; with one model the rule is just
requested ∩ granted, and an orphaned grant on a pubkey that never asked
for anything is no longer effective by itself.

The `/bot/send`, `/bot/poll` and `/bot/events` HTTP transport **stays** —
it is the only way to write a bot with no persistent WebSocket, which is a
real capability and not a property of the auth mechanism. It moves to
session-token auth like everything else. `PUT /bot/commands` does go, as a
straight duplicate of `PUT /bots/me/commands`.

**Alternatives considered**: (a) keep both and make the capability gate
cover self-service bots too — rejected: it fixes the symptom and leaves
two auth paths, two tables and two consent stories to keep in sync
forever, which is how the gap appeared in the first place; (b) keep
hub-generated identities for convenience, with the hub minting a real
Ed25519 keypair and handing the private key over once — considered
seriously and rejected by the same call that made this one: the ergonomic
win was for the "any member clicks a button" flow, and that flow is
exactly what should not exist. A bot is infrastructure an operator runs,
not something a member conjures; (c) drop the polling transport along
with the system that introduced it — rejected: it would remove a shipped
capability for reasons that have nothing to do with it.

**Tradeoff**: a trivial webhook bot now costs an Ed25519 keypair and a
challenge-response handshake instead of copy-pasting a bearer token. That
is a real DX step up, mitigated by `bot-kit` and by `ttt-bot` already
being written against this exact flow — the reference bot never used the
self-service path.

**Outcome**: accepted in beta with no compatibility shim and a schema
baseline reset rather than dead tables left behind, on the explicit call
that breaking things now is cheap: there is no bot deployed anywhere, and
the one pilot hub was wiped the same day.

## The shipped compose files have no default database password

**Decision** (2026-08-21): `docker-compose.yml` and
`docker-compose.farm.yml` interpolate `${WAVVON_DB_PASSWORD:?...}` — no
default. Compose refuses to start until the operator sets it, in a `.env`
next to the file or in the shell. The README quick start gained one line
(`openssl rand -hex 16` into `.env`) before `docker compose up -d`.

Both files previously carried `${WAVVON_DB_PASSWORD:-wavvon}`. A default
in a public repo is a password every reader knows, and the failure mode is
silent: the hub comes up, works, and stays on it. The Postgres sidecar
publishes no host port, so the blast radius needs a second mistake — but
"needs a second mistake" is not a security property worth keeping. The
`wavvon-hub setup` wizard already generated a random password and wrote
`${WAVVON_DB_PASSWORD}` with no default into the compose file it emits;
the hand-written files were the outlier.

*Alternatives considered*: (a) keep the default and document the override
above it — that is exactly what `docker-compose.yml` already did, and it
is what any operator taking the quick-start path skips; (b) generate a
password on first boot inside the container — needs somewhere durable to
put it, which means either the data volume (unreadable to the operator who
later needs `psql`) or a bind mount the compose file doesn't have;
(c) accept the risk because the port isn't published — rejected: a shared
box, a later `ports:` addition, or a compromised neighbouring container
all remove that single layer.

*Outcome*: `docker compose up -d` on a fresh clone now fails with
`required variable WAVVON_DB_PASSWORD is missing a value` until the
operator sets one. That break is the point. Also cleared the literal
placeholder passwords out of `hub.toml.example` and
`crates/farm/Dockerfile` comments, which were tripping secret scanners.

## Hub capabilities are advertised, not inferred from a version number

> **Partly superseded 2026-08-25** by "Two web clients: one per hub, one per
> user": the hosted client this entry's corollary leaves undecided is decided
> there, as the user build served from one origin we host, with the hub-served
> build kept alongside it, now showing only its own hub rather than being
> multi-hub. The capability mechanism stands.

**Decision** (2026-08-08): `GET /info` gains `capabilities: Vec<String>`, and
clients decide what to render by testing membership in that list — never by
comparing version strings. `version` stays in `/info`, but for display and for
a "this hub is very old" warning, not for deciding whether to draw a button.

Capabilities are **per-hub state**, held alongside name, icon and timezone in
the same record. This is not a new architecture: the client already keeps
channels, roles and permissions per hub, and `refreshHubInfo` already fetches
`/info` per hub — it currently discards the `version` it receives.

This matters more in Wavvon than in most federated products because of how the
web client is distributed. Each hub bakes a web client into its own Docker
image and serves it, and that client is **multi-hub**: the copy served by
hub A talks to hubs B and C as well. There is no "client and server update
together" — the client's version is decided by whichever hub the user happened
to open, and bears no relation to the hubs it then talks to. Matrix and
similar have one client per homeserver; Wavvon has one client across many.

`/info` is already a capability document without the name: `farm_url` means
"delegate `/auth/*` to the farm", and `challenge_mode`, `invite_only`,
`cert_mode`, `min_pow_level` and `birthdays_enabled` all drive client
branching today. The array formalises a pattern already in force.

*Alternatives considered*: (a) gate on the version number — rejected: it ties
the client to a release timeline, breaks on forks, backports and custom
builds, and requires the client to carry a "which version introduced what"
mapping nobody will maintain; (b) probe endpoints and treat 404 as absence —
rejected as the primary mechanism: it makes a missing feature and a broken
hub indistinguishable, and costs a failed round trip per feature. It stays as
the *safety net*: an unexpected 404 on a known endpoint degrades to "this hub
is older, feature unavailable" rather than a raw error.

*Tradeoff*: every new feature must remember to add its capability string, and
the list grows monotonically. Accepted — it is one line in the same commit
that adds the feature, and a forgotten capability fails visibly (the feature
never appears) rather than silently.

*Corollary — two web client channels, both permanent.* A hosted client
(`app.wavvon.io`) would decouple the client version from any hub and is the
right canonical entry point for public hubs. It **cannot replace** the
hub-served copy: a page served over HTTPS cannot call an `http://` hub, which
rules out LAN mode, self-signed hubs, and anyone trying Wavvon before buying a
domain. Keeping both is also the honest position for a self-hosted federated
product — a hub that stops working when our domain does would contradict the
premise. The hosted client itself is not decided here; the constraint that it
cannot be the only channel is.

## Wire changes are additive; removals wait for a major

**Decision** (2026-08-08): once 1.0 ships, the hub's HTTP and WebSocket
surface only ever grows. No endpoint is removed or repurposed, no response
field is deleted or has its meaning changed, no validation is tightened, no
enum value is retired. Removals accumulate for a major release.

This is what makes the benign direction of version skew actually benign. Of
the two directions, only one breaks:

| | Effect |
|---|---|
| New client → old hub | **Breaks.** Calls endpoints that do not exist |
| Old client → new hub | **Harmless**, *if and only if* the server is additive |

The additive rule buys the second row unconditionally. Capability advertising
handles the first. Neither alone is enough.

Serde already enforces much of this by construction: nearly every field on
`InfoResponse` carries `#[serde(default)]`, so an old client parsing a new
hub's `/info` ignores what it does not know and defaults what is absent. The
rule generalises that from an accident of the type definitions to a contract.

*Alternatives considered*: (a) version the API by path (`/v1/`, `/v2/`) —
rejected: it multiplies the surface to maintain and test, and self-hosted hubs
update on their own schedule so old versions can never be retired on a
timetable we control; (b) negotiate a protocol version at connect and branch
server-side — rejected: the branching lands in the hub for every skew
combination, which is the N×M matrix this avoids; (c) guarantee a supported
combination matrix — rejected outright: nobody can test it and it grows
quadratically.

*Tradeoff*: dead fields and superseded endpoints accumulate until a major.
Accepted; the alternative is breaking installations we do not control. **This
rule is not yet in force** — the project is in alpha with an explicit
no-backcompat policy and one external operator. It binds from 1.0.

*Precedent, learned the hard way*: desktop's WebSocket enum swallowed four hub
events for months behind a silent catch-all arm — a version-skew failure that
produced no symptom at all. See
[Unknown WebSocket events must be loud](#unknown-websocket-events-must-be-loud);
that logging arm is the first piece of skew handling in the codebase.

## One mechanism moves the data: logical dump/restore

**Decision** (2026-08-08): every operation that moves a hub's data uses the
same logical `pg_dump` → restore path. Three things that looked like separate
features are one piece of code:

- **Backup.** `wavvon-hub backup` today writes `hub_identity.json` and nothing
  else, while telling operators to run `pg_dump` separately — which they will
  not be able to do at all once PostgreSQL is bundled and the binaries live in
  our install directory. It dumps the database, using whichever binaries the
  hub is actually using.
- **Embedded ↔ external moves.** An operator adopting their own PostgreSQL, or
  giving one up, gets `wavvon-hub db move --to/--from <url>` rather than a
  documented `pg_dump` incantation.
- **Embedded major upgrades.** Dump with the retained old binaries, `initdb`
  the new major, restore. This replaces `pg_upgrade` in the bundling entry
  above.

**Direction is constrained by version, not by which side is "ours".** A dump
restores into an equal or newer major and *not* into an older one — a newer
server's dump may contain syntax an older one cannot parse. The rule is
therefore `target_major >= source_major`, checked before anything is written,
and this cuts against intuition once bundled PostgreSQL follows upstream: the
embedded instance will usually be the *newer* side, so "move my data to my own
PostgreSQL" is the direction likely to be refused, because distributions ship
older majors.

**Migration copies; it does not switch modes.** `db move` writes the data and
stops. The operator then sets or unsets `WAVVON_DATABASE_URL` and restarts.
The source is left intact, so a destination that misbehaves is undone by
changing one variable back.

*Alternatives considered*: (a) migrate automatically when
`WAVVON_DATABASE_URL` appears — rejected, and this was the original proposal:
setting that variable means "point at this database", not "copy my data into
it". An operator restoring from backup or aiming at a replica would have data
written over something they did not nominate, at startup, with no
confirmation. What is right about the idea is that the operator should not
need to know `pg_dump` — hence a one-line command that does everything, not an
implicit trigger; (b) `pg_upgrade` for the embedded major upgrade — rejected:
faster on large databases and the standard tool, but it is a third code path
with its own build-option sensitivities, for data volumes a community hub does
not reach. One well-tested path beats two. Revisit if someone arrives with a
database large enough to care; (c) physical file copy — rejected: only valid
between identical majors, which is the case that needs no help.

*Tradeoff*: dump/restore is O(data) where `pg_upgrade --link` is nearly O(1),
so a very large hub sees real downtime on a major upgrade. Accepted for now;
the guard rails matter more than the speed. Every path refuses rather than
half-writes: destination must be empty, version must be compatible, the dump
file is kept and its location printed, and row counts are compared afterwards.

## The hub bundles PostgreSQL, and never touches one it did not create

**Decision** (2026-08-08): the hub binary ships PostgreSQL inside it
(`postgresql_embedded`, `bundled` feature — the archive is embedded at
compile time, not fetched at runtime). Mode is chosen by the absence of
configuration:

- **`WAVVON_DATABASE_URL` unset** → the hub installs, initialises, starts and
  supervises its own PostgreSQL. Zero prerequisites: download a binary, run
  it, you have a hub.
- **`WAVVON_DATABASE_URL` set** → the hub is a plain client. It runs schema
  migrations and nothing else. It does not upgrade, tune, restart or in any
  way manage a database it did not create.

This restores the operator experience the founding "SQLite, not Postgres"
decision valued — and gave up on 2026-06-27 — without a second dialect, a
second migration set, or the type-decoding hazards that made dual-backend
dangerous ([PostgreSQL is the only storage backend](#postgresql-is-the-only-storage-backend)).

**Bundled PostgreSQL follows upstream; it is not pinned.** Major versions
carry security and performance work and standing still to avoid an upgrade
path is the wrong trade. What made pinning tempting is real but narrow: SQL
does not change between majors, the *on-disk data directory format* does, and
a newer server refuses to start on an older data directory by design.

The constraint that dictates the layout: reading an old data directory at all
requires that major's own binaries, so the install directory is version-scoped
and the previous version is not deleted:

```
<data_root>/pg/18.4.0/   binaries (kept — needed to read the old data)
<data_root>/pg/19.1.0/   binaries (new)
<data_root>/pgdata/      data, carrying its own PG_VERSION
```

On startup the hub compares `PG_VERSION` against what it bundles and either
starts, migrates, or **refuses with instructions** when it cannot do so
safely. It never half-migrates and never guesses.

> **Amended 2026-08-08**: the migration step was originally specified as
> `pg_upgrade`. It is now the logical dump/restore described in
> [One mechanism moves the data](#one-mechanism-moves-the-data-logical-dumprestore)
> — same retained-binaries requirement, but one code path shared with backup
> and with embedded↔external moves instead of a third bespoke one.

**External PostgreSQL gets a declared minimum, per Wavvon version.** Not a
pin, not a supported-combinations matrix: one floor, checked at startup with a
clear message, documented in a table in `hosting.md`. The floor starts at
**PostgreSQL 14** — the oldest release still receiving upstream security
patches as of 2026-08 — and rises only when a feature genuinely requires it,
never on a schedule. The code's actual floor today is PG 12, set by a single
`tsvector GENERATED ALWAYS AS (...) STORED` column in `migrations.rs`, and
nothing checks it: an operator on an older server currently gets a syntax
error from a half-applied migration instead of a sentence telling them why.

*Alternatives considered*: (a) pin the bundled major indefinitely — rejected:
trades away security updates to avoid work that is routine once the
both-binaries constraint is designed for; (b) auto dump/restore on every major
change without keeping old binaries — rejected: it cannot read the old data
directory at all, which is the whole problem; (c) require an external
PostgreSQL always (status quo) — rejected: it is the single largest adoption
tax on a self-hosted product competing with unzip-and-run incumbents; (d)
manage the operator's external database too — rejected: we have no title to
it, usually no permission, and on managed providers no filesystem access.

*Tradeoff*: ~25 MB added to each release binary, plus one superseded
PostgreSQL install left on disk after an upgrade. The SQL Wavvon writes is
also now bounded by the **oldest supported external** version, not by the
bundled one — bundling PG 19 does not license PG 19 syntax while PG 14 is
still supported. That is ongoing discipline, not a one-time decision.

*Not restored*: SQLite's "backup is one file". Operators still use `pg_dump`.

## PostgreSQL is the only storage backend

**Decision** (2026-08-08, ratifying what happened on 2026-06-27): Wavvon
targets PostgreSQL and nothing else. No SQLite, no second engine, no
runtime-selectable backend. Reopening this needs a new entry here, not a
comment somewhere.

This is written down because it never was. The archaeology: the founding
decision was the *opposite* — "SQLite, not Postgres", argued on zero-ops for
the operator, one-file backups, and single-tenant hubs, with an explicit
escape hatch ("if we later want multi-tenant hub farms, the storage layer can
change underneath"). The store-trait design that followed was about
*decoupling*, not about Postgres: its stated motivation is that every handler
ran raw SQL against `state.db` and errors were classified by sniffing
`"UNIQUE"` in a message string. That design listed `wavvon-store-postgres` as
a *"future community backend"*.

Then Postgres landed alongside SQLite on `AnyPool` (2026-06-07), and twenty
days later SQLite was deleted. The commit that did it is 24 lines of pure
mechanics with no rationale, and the only record in this file was a `Status:`
line appended to the store-trait entry. The won't-do entry added 2026-07-20
says why *it* was written: a stale note "kept resurfacing the idea", so the
door was closed — not because the merits were re-examined.

**The real reasons, reconstructed and now stated properly:**

- **Runtime-polymorphic dual backend was actively dangerous.** `AnyPool`'s
  bool decoding silently failed against SQLite's integer booleans, which made
  `COUNT(*) > 0` return false and **revocation and federated-ban checks pass
  unconditionally**. A security hole produced by the abstraction itself, found
  in `bfb1b93`. Two engines behind one pool means every type mismatch is a
  silent wrong answer rather than an error.
- **Full-text search had no shared query shape** — SQLite FTS5 vs Postgres
  `tsvector`; the design doc listed it as "Undecided". (This one has since
  dissolved on its own: Tantivy owns search now and the database is not
  involved.)
- **The farm is genuinely multi-tenant**, which is the exact case the founding
  decision named as grounds for changing storage.
- **109 test suites, CI service containers, and every migration** now assume
  Postgres. That is sunk, but it is real.

*Alternatives considered*: (a) keep SQLite for small self-hosters and Postgres
for farms — rejected: this is precisely the dual-backend that produced the
security bug, and the cost lands on every future query, not once; (b) an
ORM/abstraction layer (`sea-orm`, `diesel`, or a hand-rolled one) to hide the
difference — rejected: it does not remove the need for two sets of migrations,
which is the actual expense; (c) revert to SQLite-only — rejected: the farm
case stands and the migration cost is now paid.

*Tradeoff*: Wavvon loses SQLite's zero-ops install story, which the founding
decision valued and which is a genuine adoption cost for a self-hosted product
competing with unzip-and-run incumbents. **Bundling PostgreSQL into the hub
binary is the answer to that** — it restores the operator experience without
reintroducing a second dialect, a second migration set, or a second set of
type-decoding hazards. What it does not restore is "backup is one file";
operators still use `pg_dump`.

## Cross-process config keys live in a shared crate, not in string literals

**Decision** (2026-08-08): the name of any environment key that one Wavvon
process sets on another is a `pub const` in the tiny `wavvon-hub-env` crate,
which the hub, the farm and the agent all depend on. No process spells such a
name as a string literal.

The farm and the agent launch hub child processes and configure them purely
through `WAVVON_*` env vars. Both ends wrote those names as literals, and they
drifted: the launchers set `WAVVON_HUB_DB` and `WAVVON_HUB_HTTP_PORT`, names
the hub has never read. Nothing failed. A spawned hub ignored its carefully
allocated port and bound the default 3000, so the farm's reverse proxy routed
to a port nothing listened on and a second hub on the same box collided; and
with no database key reaching it, every farm-hosted hub fell back to the same
default database. The hub's `settings.rs` calls itself "single source of
truth for every `WAVVON_*` env var the hub reads" — accurately, which is
exactly why two other crates writing names it had never heard of went
unnoticed.

*Alternatives considered*: (a) have the farm and agent depend on
`wavvon-hub` for its constants — rejected: pulls axum, sqlx and tantivy into
a control-plane binary for a handful of strings, and inverts the dependency
so the spawner compiles the spawned; (b) put the names in `wavvon-identity`
— rejected, that crate is the wire-format authority and deliberately has no
I/O or process concerns; (c) leave the literals and add a test asserting they
match — rejected: it guards duplication rather than removing it, and the test
still needs the same shared dependency to compare against.

*Tradeoff*: a new crate for ~40 lines of constants. Worth it because the
alternative failure is silent — this class of bug produces a working-looking
system, not an error.

**A shared symbol is not enough on its own.** The first guard written here
asserted that every key in `SPAWNABLE` appears in the hub's `ENV_VAR_HELP`
table, and it passed even after the constant was changed back to
`WAVVON_HUB_HTTP_PORT` — both sides read the same symbol, so the assertion
was tautological. The guard that works is behavioural: set each key, call
`settings::load()`, assert the value arrives. That one fails with
"`WAVVON_HUB_HTTP_PORT` is not read".

## List pagination: one cursor dialect, array responses, no envelope

**Decision** (2026-08-08): every paginated hub list uses the shape
`GET /messages` already had — a bare JSON array plus `limit` and a
**keyset cursor** naming the last row the caller holds. No `{items,
total, page}` envelope, no offset paging, no second dialect for
"table-like" lists.

This supersedes the plan recorded in ROADMAP on 2026-08-07, which called
for two shapes: cursor for feeds, `page`/`limit`/`total` for admin
tables, the latter said to mirror `GET /farm/users`. Two facts killed it
on contact with the code. First, `GET /farm/users` is not `page`-based —
it is `cursor`/`limit` with a `total`, so "mirror the farm console"
already meant cursor. Second, the endpoint that motivated the split,
`GET /users`, is not table-like *or* feed-like: the member sidebar wants
the whole roster and the admin Users table wants a page, and both are
served fine by a large default (200) with a cursor for the rare hub that
exceeds it. Inventing a second dialect to serve one endpoint that did not
need it was the whole cost of the plan.

*Alternatives considered*: (a) the two-shape plan — rejected above;
(b) an envelope carrying `total`, so a client can render "342 members" —
rejected for now: nothing in either client displays a server-side total
today, `total` costs a second `COUNT(*)` per request, and adding it later
is additive whereas removing it is not; (c) offset paging — rejected, it
skips and repeats rows when the underlying list mutates mid-scroll, which
a member roster does constantly.

*Tradeoff*: the keyset on `/users` orders by `COALESCE(display_name,'')`
rather than raw `display_name`, so members with no display name sort
first instead of last. Row-value comparison against a NULL yields NULL,
which would drop those rows from every page — correctness of the walk
beats the cosmetic ordering of a rare case.

*Outcome*: `/users`, `/conversations/{id}/messages` and `/admin/reports`
converted; the remaining unbounded lists are inventoried in ROADMAP and
convert to the same shape when someone actually hits one.

**Corollary — a paginated endpoint needs a client that pages.** The first
cut of this raised `/users` from 50 rows to a 200 default and stopped
there, which would have left a hub of 250 members truncating its sidebar
silently: the identical bug, relocated. Anything whose consumer wants the
whole collection (member roster, channel list) walks pages to exhaustion
on the client; the cursor exists so that walk is correct, not so the cap
can be a bigger number. Both walks are bounded (40 pages) purely as a
backstop against a server that stops advancing the cursor.

## Duplicate endpoints are folded, not versioned side by side

**Decision** (2026-08-08): when two route families write the same table,
one wins and the other is deleted outright — no `_v2` suffix left
standing beside a `v1`, no deprecation window. Alpha rules
([project alpha state](../ROADMAP.md)) make this cheap; keeping both is
what is expensive.

The concrete case: `/moderation/channels/{id}/bans` and
`/channels/{id}/bans` both wrote `channel_bans`, but with different
permission gates (`MUTE_MEMBERS` vs `BAN_MEMBERS`), different field names
(`target_public_key` vs `pubkey`), and — the actual damage — the second
hardcoded `reason = NULL` on insert. Desktop used the first, web the
second. So a moderator's written ban reason survived exactly until
someone re-banned that user from the other client, at which point it was
silently erased. Two doors to one table is not redundancy, it is two
half-specified behaviours that disagree, and the disagreement is invisible
until it costs data.

*Alternatives considered*: (a) keep both, make v2 write `reason` too —
rejected: fixes this instance and leaves the shape that produced it,
including the permission-gate split, where a `MUTE_MEMBERS` holder can
place a channel ban a `BAN_MEMBERS` holder is required for; (b) keep both
and make v1 a thin forward to v2 — rejected: same surface area to
maintain, plus indirection, for a route no client would use.

*Outcome*: `/channels/{id}/bans` is the only channel-ban API, gates on
`BAN_MEMBERS`, and round-trips `reason` (pinned by a test). Desktop was
repointed. `GET /channels/{id}/members` — which ignored its `channel_id`
and returned the `/users` rows — went the same way.

## Unknown WebSocket events must be loud

**Decision** (2026-08-08): a client's catch-all arm for unmodelled server
events logs the event type. It is never a bare no-op.

Desktop's `WsServerMessage` enum ended in `#[serde(other)] Other`, matched
as `Other => {}`. That single empty block is why four separate features —
live hub branding, live channel list, live member profiles, and soundboard
attribution chips — were shipped on web and quietly absent on desktop.
Each was individually small; what made them a *class* of bug is that the
absence produced no symptom a developer would see. Desktop even POSTed the
soundboard `played` event, causing chips on everyone else's screen while
showing none of its own.

*Alternatives considered*: (a) removing the catch-all so unknown events
fail to deserialize — rejected: a hub newer than the client is a normal
federated state, and hard-failing the WS loop over an event the client
does not care about is worse than ignoring it; (b) a doc note listing
which events each client handles — rejected: that is a table that goes
stale exactly as silently as the code did.

*Outcome*: the fallthrough logs `unhandled hub event type "..."`. The four
backed-up handlers were added at the same time, but the log line is the
fix — it converts a silent divergence into something the next hub feature
surfaces on first run.

## Voice transport v2: one WebTransport (QUIC) transport with per-packet E2E AEAD

> **Transport superseded 2026-11-20** by "Voice transport v3: WebRTC data
> channels behind a transport port". The E2E layer below (sender keys,
> `voice_key_*`, packet format, vectors) is kept.

**Decision** (2026-08-06, user chose "final version directly, no two
versions"): voice moves to a single WebTransport (QUIC) transport with
per-packet E2E AEAD for both clients — spec in
[voice-transport-v2.md](voice-transport-v2.md). The raw-UDP relay
(desktop) and the WS Opus relay (web) are deleted, not kept as
fallbacks (alpha, no backcompat). Key choices: reuse the shipped
voice_join token as the WT CONNECT credential; reuse the never-wired
`voice_key_offer/received/request` signaling as the E2E key channel;
AES-256-GCM with `salt[4]||ctr[8]` nonces (the old `seq:u16` wrapped
in ~22 min); rotating self-signed ECDSA cert + `serverCertificateHashes`
so hubs need no CA cert for voice. Folds in two latent bugs: the
desktop `:3001` hardcode (ignores `voice_udp_addr`) and the farm spawn
never passing a per-hub voice port.

*Alternatives considered*: (a) AEAD over the existing raw UDP + keep
the WS relay (the original Phase 2 plan) — rejected: two transports to
encrypt and maintain, and web voice stays TCP-degraded; (b) WebRTC —
rejected: screen-share v2 carries it for P2P video, but voice is
hub-relayed by design and WebTransport needs no SDP/ICE machinery;
(c) farm-level voice proxying — rejected again: extra hop and
bandwidth funnel, voice stays direct-to-node.

## Member name colors: hub-chosen priority between role color and profile color, resolved server-side

**Decision** (2026-08-07, iterated with the user from "Discord role
colors vs. free profile colors" to "both, owner decides"): nicknames in
the message stream and member list are colored from two sources — the
role's existing `color` and a new per-hub profile field
`users.name_color` (nullable, beside `accent_color`, editable via the
existing PATCH `/me`) — with a hub-wide `hub_settings` key
`name_color_mode` choosing the policy: `user_over_role`,
`role_over_user` (default), `role_only`, `user_only`, `none`. All five
ship in alpha (values are additive/deletable strings). Resolution is a
null-cascade (`role_over_user` = roleColor ?? userColor ?? neutral,
etc.; roleColor = highest-priority colored role) computed **server-side
once**, delivered as a single resolved `name_color` field in the roster
and profile payloads — clients do no priority logic and the mode never
needs public exposure. Rendering reuses the `safeRoleColor` +
`color-mix`-toward-theme-text pipeline, so untrusted-hub colors stay
sanitized and readable in both themes.

*Alternatives considered*: (a) role colors only (Discord model) —
rejected: the owner setting moves the impersonation/legibility tradeoff
to the right decision-maker (the hub owner) instead of the platform;
(b) a separate per-role badge color vs. name color — rejected: one
color per role is the role's visual identity, and the existing
color-mix blends already differentiate badge vs. name rendering;
(c) client-side resolution — rejected: needs the mode + both raw colors
exposed publicly and the cascade duplicated per client.

## AFK channel rides the voice-move primitive; idle = server-observed silence

**Decision** (2026-08-04, user asked for Discord/TeamSpeak-style AFK
auto-move): the AFK sweep ([afk-channel.md](afk-channel.md)) is a thin
30s worker over machinery that already existed — it pushes the same
`voice_move` control message the events staging tool uses (events.md
§7.1, client obeys with leave-and-join; `auto: true` since an AFK user
can't answer a prompt), and defines idle as "no `voice_speaking`
message seen", stamped in a new in-memory `voice_last_active` map. Two
new `hub_settings` keys, zero new wire messages, zero client push
handling — clients only gained the admin UI.

*Alternatives considered*: (a) TeamSpeak-style client-reported OS idle
time — rejected: new wire messages on every client plus trusting the
client, for marginal accuracy; (b) a dedicated server-side yank
(forcibly rebinding the relay) — rejected: the voice-move contract is
deliberately client-driven everywhere else, and a second move mechanism
would fork that.

## App.tsx hook split + shared orchestration hooks in packages/ui

**Decision** (2026-07-28, user asked to shrink both App.tsx files and
reduce web/desktop duplication): both orchestrators were split into
hooks with mirrored names (web gained desktop's `useVoice`/`useVideo`/
`useWsHandlers` split plus `useAddHubFlow`/`useChannelCrud`; desktop
gained `useAddHubFlow`/`useChannelCrud`/`useFarmAdmin`). Logic that was
a verbatim copy in both apps moved to a new `packages/ui/src/hooks/`
home as prop-injected hooks (`useVoiceMoveUx`, `usePresenceStatus`,
`useHubSetupWizardGate`) — same injection discipline as the prop-only
component rule. Web App.tsx went 3485 → 2383 lines, desktop 2975 → 2730
(while gaining features, below). Clients commit `5db0f31`.

*Alternative considered*: also unifying the same-named per-app hooks
(`useDms`, `useScreenShare`, `useHubAdmin`, `useUnreadCounts`, …) —
rejected: they have genuinely platform-bound bodies (desktop persists
unread state to disk and drives the tray icon, native capture, local DM
ratchet store); one shared hook would need a mega-injection surface
that costs more than the duplication. Only verbatim-identical
orchestration was hoisted. `useTypingIndicators` is a borderline future
candidate (same logic, different dep plumbing).

**Pass 2** (2026-07-29, same session — user wanted the files smaller
still): web landed at 1868 lines (useChannelMessages, useHubLifecycle,
useAppKeybinds, static admin action objects hoisted to module scope,
HubAdminContainer), desktop at 2274 (same treatment + its own
useHubLifecycle; the ~400-line remaining difference is genuine desktop
platform surface: Tauri listeners, native windows, screen-share
overlay). Clients commit `1b567c8`. What remains in both files is prop
threading through prop-only shared components — the floor of this
architecture. Going lower means revisiting prop-only (context slices /
a store), which is a separate design decision, deliberately NOT taken
here.

**ChannelContextMenu union** (same session, follows the 2026-07-20
union rule): one shared prop-only `ChannelContextMenu` in packages/ui
replaced web's inline menu and desktop's local component. Entries
render iff their callback prop is wired; structural gating (category /
channel type) lives in the component, permission gating in the app.
Desktop gained copy-link, create event, create poll (shared composers
over its existing `create_event_hub`/`create_poll` commands), temp-room
owner rename, and root-level create channel/category; web gained
notify-mode entries on categories (modes inherit down the tree).
Desktop's plain "Rename" now opens the full shared ChannelSettingsModal
(superset), and desktop now clears the voice-move name hint on voice
leave (pre-existing quirk vs web, fixed while touching the same code).

## Whisper round 2: inbox, per-list keybinds, hub-enforced receive opt-out

**Decision** (2026-07-26, user request after trying whisper on web):
three additions, web-first ([whisper.md](whisper.md) has the details):

- **Whisper inbox** (*superseded 2026-12-10 by "Whispers: a short toast,
  the history in Activity"*) — inbound whispers land in a fixed overlay that
  persists until dismissed (live "is whispering" → "whispered you" +
  time). *Alternative considered*: transient toast — rejected, the whole
  point is catching a whisper you missed while alt-tabbed. Session-only
  state, no persistence.
- **Per-list keybinds with Hold/Toggle mode** — the dormant
  `WhisperList.keybind` field is now real; a `keybindMode` field picks
  PTT-style hold or toggle per list. In-app keys on web (same limitation
  as web PTT). *Alternative considered*: one global whisper key +
  separate mode setting — rejected, a raid commander wants different
  keys for different target lists, and per-list needed less UI surface.
- **Receive opt-out is enforced on the hub, not the client** — new
  `voice_whisper_optout { enabled }` WS message; opted-out pubkeys are
  excluded from all target resolution (incl. live re-resolution), so
  they get neither audio nor the started/stopped signals. *Alternative
  considered*: client-side ignore (drop 0x01 frames locally) — rejected:
  the hub would still waste bandwidth fanning out to them, the whisperer
  would see a lying "delivered" target count, and a bystander refusing
  whispers shouldn't even be observable as a target. Ephemeral hub
  state; the client persists the pref per account and re-sends on every
  reconnect (same posture as other per-session voice state).

Tradeoff: whisper UX now diverges from desktop (gaps recorded in
[client-parity.md](client-parity.md)); acceptable since web is the
delivery target.

## Hub setup wizard: client-side channel templates after ownership

> **Partly superseded 2026-08-28** by "A hub is self-hosted; no client creates
> one": the server-side template catalogue this entry kept as "the plan for
> farm/discovery-driven creation" was removed with the bootstrap-token
> plumbing. The client-side wizard itself is not affected by that entry.

**Decision** (2026-07-25, user feedback from first-run walkthrough): a
fresh hub owner gets a **"How do you want to use this hub?"** wizard the
first time they land in a hub they own that has **no channels** —
template cards (Gaming, Community, Clan, Reading, plus Blank) that
pre-create a channel structure (categories, text, voice, forum) through
the ordinary channel-creation API. Without it the first owner faces an
empty sidebar and members "never know where the channels are."

- **Client-side only.** Templates are hardcoded data in `packages/ui`;
  the wizard is just a loop of existing create-channel calls made with
  the owner's own session. *Alternative considered*: server-side
  bootstrap templates (the hub-creation-wizard.md §1 catalog, hub
  redeems a template at first boot). Rejected for now — that path
  needs the discovery catalog + bootstrap-token plumbing, while the
  client loop ships today and produces the identical end state. The
  server catalog remains the plan for farm/discovery-driven creation;
  this wizard can consume it later without UX change.
- **Trigger = owner + zero channels on entering the hub**, not "just
  redeemed an owner invite" — this also covers WAVVON_OWNER_PUBKEY
  bootstrap and hubs wiped after creation. Dismissing the wizard
  (Blank) marks it done locally; it never re-nags.
- Related same-round UX decision: **invite links are shared in the
  plain `http(s)://host/join/<code>` form everywhere** (client
  `buildInviteLink` + hub first-boot log). The
  `wavvon://host/i/<serial>/<code>` deep link stays parse-accepted but
  is no longer what users copy — it was "quite long and terrible to
  use". The serial-carrying form returns when farm-hosted hubs need
  serial routing in links.

## Hub timezone + birthday badge: plain profile field, viewer-local day, triple opt-in

**Decision** (2026-07-21, user idea + calls): two small, decoupled
social features.

1. **Hub timezone** is a `hub_settings` key (`hub_timezone`, IANA name)
   set by admins; clients render an ambient hub-local clock with
   `Intl.DateTimeFormat` (no deps, no server time math yet). It is
   **flavor and a reference point for hub-wide daily features only** —
   message and event timestamps stay rendered in the *viewer's* local
   time. *Alternative considered*: rendering timestamps in hub time —
   rejected, instants must read correctly for every viewer.
2. **Birthday** is a plain nullable `users.birthday` column (`MM-DD`,
   **never a year** — no age PII), riding the existing profile-field
   rails over HTTP. Explicitly NOT a signed envelope / wire-format
   change and NOT federated: shared per hub, deleted per hub.
3. **The badge shows on the viewer's local calendar day** (client-side
   MM-DD comparison). *Alternatives*: hub-timezone day (needs the hub
   setting, confusing when the viewer's calendar disagrees) and
   birthday-owner's timezone (requires sharing a timezone — more PII).
   A birthday is a floating calendar date, not an instant; viewer-local
   matches how humans treat it (and how Facebook renders it).
4. **Triple opt-in, each enforced at its own layer**: user shares
   (setting the field IS the consent; null by default), hub serves it
   (`birthdays_enabled` setting; off = field never leaves the server),
   viewer renders it (`hideBirthdays` in the synced prefs blob). Any
   single "no" wins without coordination.
5. **Badge first; announcement message deferred.** The worker-posted
   "happy birthday" message needs a channel picker, a daily worker,
   hub-midnight math, and chrono-tz — and cannot be un-delivered per
   grumpy viewer. Demand-gated tail.

**Outcome**: shipped same day — server `cb7e79c` (settings + `MM-DD`
field + gated payloads, 9 flow tests), clients `66deab5` (HubClock,
admin controls, profile selects, badge, viewer opt-out). One
integration catch: the badge reads the member *roster* payload, which
the first server pass didn't serve — caught in cross-half review, fixed
before merge. The `hideBirthdays` pref rides device-local storage for
now; the synced-prefs-blob push path doesn't exist yet on either client
(pre-existing gap, noted in client-parity.md).

## Recovery attestation: out-of-band id, K=2 default, 14-day expiry, new-key proof

*(2026-12-18: superseded by "Identity control: a stable id, one master device,
recovery by guardians" at the top of this file. The identity keeps its id when
its key is lost, so per-hub recovery contacts and key rotation are deleted.)*

**Decision** (2026-07-20, user calls; design in
[recovery-attestation.md](recovery-attestation.md)): the four open points
of the attestation design, all resolved to the architect's
recommendations. Contacts learn of a rotation request via an
**out-of-band request id** (the hub never pushes vouch requests — no spam
surface); threshold **defaults to K=2 with K=1 allowed** (admin review is
the backstop); pending requests **expire after 14 days**; and opening a
rotation request **requires a signature by the new key** (proves the
requester holds it). Context: the audit behind the design found the hub
was counting attestation signatures **without verifying them** — the
signed `recovery-attestation/v1` envelope + hub-side Ed25519 verification
is the substance of the fix.

**Outcome**: shipped same day — server `4240377` (envelope + verified
attest flow + expiry, 15/15 flow tests), clients `cf6b39d` (TS + desktop
Rust mirrors byte-identical to the vectors, unioned
RecoveryContactsSection with requester/contact UI). One deviation: the
new-key proof carries no nonce (the hub mints it after the request
opens); distinct wire tags keep proof and attestation
non-interchangeable.

## Settings IA unification: desktop adopts multi-account; one cross-platform backup file; one Notifications tab

**Decision** (2026-07-20, user calls; design in
[settings-ia.md](settings-ia.md)): three calls that unblock the last
Settings parity passes.

1. **Desktop adopts web's multi-account model** ("multi-account yes! We
   need that!"). `~/.wavvon/` restructures to per-account identity files +
   an accounts registry; switcher + guarded in-place remount mirror web's
   2026-07-11/12 multi-account decisions; account list stays device-local.
   *Alternative considered* (architect recommendation): stay
   single-identity with a degraded one-account rendering, since web is the
   current delivery target. Rejected — multi-account is wanted on every
   client, and adopting now avoids a permanent single-account conditional
   the web code never exercises.
2. **Backup: phrase-first UI + ONE cross-platform file format.** The user
   rejected per-platform files outright ("the backup should be usable on
   both web or desktop or any other kind of device"). The shared UI leads
   with the 24-word phrase as the canonical backup; the encrypted file is
   secondary but is **one format both clients read and write**: Argon2id
   KDF (web via `@noble/hashes`, desktop via the existing `argon2` crate),
   single JSON envelope, `.wavvon-backup` extension, **one account per
   file** (user call, same day: the user picks which account to export;
   import restores exactly that account — supersedes a multi-account-array
   plaintext considered first). Desktop's earlier format, with an
   incompatible envelope, is retired; alpha rules — no importer for old
   files.
3. **One Notifications tab on both clients** (mention ping + notify
   sound; desktop's notify-sound moves out of Voice). Per-hub notify
   *mode* stays in the sidebar. The signed-public-profile vs
   favorite-hubs fork stays **deferred** per the 2026-07-19 decision; the
   unified Profile tab renders the web surface and desktop's
   signed-publish control drops from Settings for now.

**Outcome**: shipped 2026-07-20 (clients `2cae216`) — desktop
multi-account storage + switcher, the cross-platform `.wavvon-backup`
format (shared test vector asserted byte-identical in TS and Rust), and
the shared `SettingsShell` (8 tabs / 3 groups on both clients).
Documented cuts in settings-ia.md §7.

## Cross-allied-hub favorite-hubs: defer; reuse the existing envelope, don't mint a new one

**Decision** (2026-07-19): **defer** cross-allied-hub visibility of a
member's favorite hubs. When it is picked up, it reuses the **already-shipped**
`wavvon/public-hub-profile/v1` envelope — no new wire format.

**The premise was stale.** The known issue and the 2026-07-12 Hubs-tab entry
below both say federation "needs a signed public-profile envelope that doesn't
exist yet." It exists: `PublicHubProfile` in `server/crates/identity/src/wire.rs`
(pubkey + `public_hubs[{hub_url, hub_name, joined_at}]` + issued_at, signed by
the identity master key), with a test-vector layout in
[wire-format.md](wire-format.md), stored/verified on the hub in
`public_hub_profiles` (`hub/src/routes/profile.rs`, `GET`/`PUT /profile/{pubkey}`),
and consumed end-to-end by the desktop context menu ("Their hubs",
`fetch_public_profile`). What never happened is reconciliation: the web-shipped
Hubs tab uses a *different, unsigned* per-hub `favorite_hubs` column
(`GET /users/:pubkey/profile`), and nothing fetches either one across an
alliance. So this is two parallel systems, not a missing primitive.

**Why defer anyway**: alpha, no users asking, and the current delivery target
is web-only ([project_delivery_target]) — while the one place the signed
envelope is already wired (desktop) is future. The remaining work is real
cross-repo plumbing (reconcile the two systems, alliance-fetch path, web
render) for a cosmetic feature. The wire-format cost that originally justified
deferring is already paid, but the integration cost isn't worth it now.

**Decided path for when it returns** (so nobody mints `wavvon/favorite-hubs/v1`):
publish the Hubs-tab `favorite_hubs` list *as* a `PublicHubProfile` on change,
only when `show_hubs` is true (publication is the privacy gate — a hidden list
is simply never signed/served, so the gate holds cross-hub with no server-side
enforcement on the reader). Staleness: re-sign on change, keyed by `issued_at`,
newest wins; **no TTL** (consistent with "TTL on the profile is wrong" below).
An allied hub renders a member's favorites by fetching the owning hub's
`GET /profile/{pubkey}` and calling `verify()` — same read-through-proxy shape
as forum federation ([forum.md §9](forum.md)), no new trust infrastructure.

**Alternatives**: mint a new `favorite_hubs` envelope (rejected — the existing
one already carries a signed hub list; ladder says reuse); embed favorites in
the per-hub profile and have allied hubs trust the serving hub's copy (rejected
— unsigned, and it would put personal-axis data on a community hub as
authoritative). Two soft spots to fix on pickup, noted in
[federation.md](federation.md): `display_name`/`avatar` are in the struct but
**not** in the signing bytes (unauthenticated today), and the envelope has no
`icon` field that the Hubs tab's `{url,name,icon}` shape carries.

## Game-bot distribution (gaming Phase 4): reuse invite + discovery, no bot index

> **Superseded 2026-09-26** by "A bot is a client like any other" near the top
> of this file: there is no game-bot, no per-hub bot directory and no
> capability grant to build on. A program joins with an ordinary invite and
> the launch surfaces are gated by `apps.register`.

**Decision** (2026-07-19): game-bot distribution needs **almost no new
machinery**. A game-bot is structurally just a bot, so *adding* one is the
shipped invite-by-pubkey flow ([apps.md §2](apps.md)) plus the Phase 1
`can_use_interactive_ui` grant — no game-specific step. *Discovering* one
reuses the two shipped opt-in surfaces unchanged: the per-hub bot directory
([apps.md §4](apps.md)) within a hub, and Wavvon-discovery's signed,
pubkey-keyed *hub* listings across hubs ([hub-discovery.md](hub-discovery.md)).
The directory indexes hubs, never bots, so no global bot index appears. Full
design: [apps.md §11](apps.md).

**Alternatives considered**:
- **A global/central game-bot directory** (a browseable index of bots you
  could invite). Rejected outright, not deferred — same ground the central
  hub registry was rejected on ([apps.md Tradeoffs](apps.md)): it needs a
  coordinator Wavvon refuses to be, and is a ROADMAP won't-do.
- **Cross-hub game-bot recommendation over alliances** (an ally surfacing
  its bot list as suggestions). Deferred, not rejected: it reuses federation
  and stays decentralized, so it *would* be design-appropriate — but it
  invents a hub-to-hub bot-list read path with its own trust/staleness cost
  for a benefit no operator has asked for. Revisit on demand.

**Tradeoff**: discovery is coarse — a user finds a *hub* that runs a
game-bot (via a `games` tag on its listing) and tries it there, rather than
browsing bots directly. Accepted: it keeps the federated-not-centralized
boundary clean and adds zero new indexed surface.

**Outcome**: designed 2026-07-19, not built. The only buildable-now slice is
a per-hub directory render tweak — a **Play** affordance on a bot's card
from the Phase 1 `game` descriptor — and it is gated on Phase 1 landing
first. Everything else is deferred-until-demand.

## Multiplayer lobby (gaming Phase 3): a bot-side convention, not hub surface

> **Partly superseded 2026-09-26** by "A bot is a client like any other" near
> the top of this file: the `bot-kit` and `ttt-bot` crates this entry built on
> are deleted. The `mini_app_message` relay stays as ordinary API surface, so
> "a convention, not hub surface" still describes how a lobby would be done.

**Decision** (2026-07-19): the multiplayer session/lobby helper is a
**message convention plus a reusable bot-side Rust module (`wavvon-bot-kit`)
layered over the shipped `mini_app_message` relay** — not new hub surface.
The hub gains no roster, lobby, matchmaking, game state, or game registry;
it stays a content-opaque relay (apps.md decision 4). Join
discovery, roster, and turn/tick sync live in the bot; the mini-app renders
`roster`/`state` and sends `hello`/`bye`/`ping`. Full design:
[apps.md §10](apps.md).

**Alternatives considered**:
- **A hub-side lobby/matchmaking service** (roster query, session registry,
  matchmaking API). Rejected: it is the removed games-platform spec
  (gaming.md history, descoped 2026-06-26) re-entering through a side door,
  and makes the hub the bottleneck for every new game — the exact thing the
  bot-relay bet exists to avoid.
- **A hub `mini_app_session_closed` lifecycle event now**, so the bot sees a
  player close the modal (the one thing the relay can't express today —
  `bot_app_dismiss` is bot→all, and the disconnect path at
  `connection.rs:619-627` never notifies the bot). Deferred, not rejected:
  it is generic session-lifecycle, not game-aware, so it *would* be
  hub-appropriate — but a `bye`-on-unload + `ping` heartbeat convention
  covers leave detection with zero hub work. Build the event only if the
  ~30s heartbeat lag proves too slow.

**Tradeoff**: leave detection is best-effort/heartbeat-latent (up to ~30s to
notice a silent drop) instead of instant, in exchange for shipping Phase 3
with no hub changes at all. Join discovery is already a convention because
`bot_sessions` tracks the bot's own sessions, not a player roster.

**Outcome**: designed 2026-07-19, not built. First buildable slice is
bot-side only (generalize `ttt-bot`'s session map into `wavvon-bot-kit`);
the sole potential hub change (`mini_app_session_closed`) is deferred behind
the heartbeat convention.

## Game icons in Activities: curated emoji row, no game catalog

**Decision** (2026-07-19): "attach game icons to Activities entries"
ships as a **curated game-emoji row** in the profile editor's activities
field — one click inserts the emoji at the start of the cursor's line.
Entries stay what they already are (lines of the free-text `activities`
field); emoji live in the text itself.

**Alternatives considered**:
- **Real per-game artwork** (icon picker backed by a game list). Rejected:
  requires a game catalog, which is either a central authority (won't-do)
  or the undesigned gaming/bot distribution layer (apps.md
  Phase 4). Revisit as part of that layer, with bot-declared games.
- **Token syntax** (`[icon:controller]` swapped to bundled SVGs at render).
  Rejected: invents a private markup for marginal visual gain; breaks
  copy-paste and every non-web surface until each implements the renderer.

**Tradeoff**: emoji are generic (a controller, not *the* game's logo), but
they need zero schema/server/renderer changes and degrade nowhere.

**Outcome**: web shipped 2026-07-19.

## Events calendar: month grid over the already-fetched upcoming window, no date library

**Decision** (2026-07-19): the events calendar view is a **Month / List
toggle inside `EventsPanel`** (Wavvon-clients, `apps/web`) that renders the
**same** hub-scoped, already-read-gated event set the list fetches, on a
native-`Date` 6×7 grid — no calendar library, no new dependency, and for v1
**no server change**. A new prop-only `EventCalendar` + a pure
`utils/calendar.ts` are hoistable to `packages/ui` as-is. Full design:
[events.md](events.md) §9.

**Alternatives considered**:
- **A calendar library (a full month/week/agenda component).** Rejected:
  the month-grid math is ~20 lines of `Date`, the components must stay
  prop-only and ~200 lines to hoist into `packages/ui`, and a new dependency
  contradicts the lazy/minimal rule for the lowest-priority events slice.
- **Add a `from`/`to` date-range query to `list_events` first**, so the grid
  can browse any month. Deferred, not rejected: it's the right eventual
  shape (additive `ListEventsParams` fields + a `starts_at BETWEEN` branch)
  but isn't needed to ship the common case (upcoming events on a month
  grid), and building server surface for browsing nobody has asked for yet
  is speculative.

**Tradeoff / outcome**: v1's grid is meaningful only within the loaded
upcoming window (now → the 100th future event); past-month and
beyond-window browsing render empty and wait on the deferred range query.
Accepted as the lazy first cut for the lowest-priority events feature —
community-axis (hub-scoped), client-only, reuses the one read-gated
`GET /events` call the list already makes.

## Hub-hosted identity vault: opt-in, passphrase-locked, handle-addressed

> **SUPERSEDED 2026-09-05** — the vault is rejected outright, and the pilot
> trigger below is withdrawn. See the entry at the top of this file, "A hub
> may hold what you sign or encrypt, never what can reconstitute you". Kept
> for what it weighed and how.

> **PARKED 2026-07-19 (user call, same day as the design)**: not built,
> not scheduled. Revisit **after the first external pilot** — real
> users will show how identities actually get lost, which is the
> evidence that decides whether hub-held encrypted seed material is
> worth its trade-off. The design below stays as the considered option.

**Decision** (2026-07-19): design an **opt-in** recovery tier that stores the
user's passphrase-encrypted master seed — the same `.wavvon-backup`
envelope family — on their **home hub(s)** as personal-axis state,
retrievable and decryptable on a fresh device that holds **no key
material**. The device fetches by a **handle-derived locator**
(`locator = HKDF(PBKDF2(passphrase, salt=f(handle)))`) computed entirely
client-side, so the hub learns neither the handle nor the passphrase; the
same single KDF pass also yields the AES key (domain-separated by HKDF
label). Design: [identity-vault.md](identity-vault.md).

**Trust model, stated honestly**: this is **strictly weaker** than the
recovery phrase or the local backup file, because the ciphertext lives on a
hub instead of in the user's sole custody. A hub operator (or a DB dump) can
mount an **offline dictionary attack against the passphrase forever** — the
KDF is the only wall, and server-side rate-limiting does nothing against the
party that already holds the DB. We accept this and bound it: memory-hard
KDF path (PBKDF2-100k now, Argon2id as vault-`v2`), a stronger passphrase
warning at creation than the file flow uses, a 256-bit locator plus a PoW
gate so the endpoint is never a *cheaper* passphrase oracle than local
cracking, and key-authorized `purge`. What it buys over **PRF**: recovery
that needs no passkey provider (Windows Hello / Bitwarden PRF proved
unreliable — see the entry below) and no synced credential — just reach a
hub. What it costs versus the **file**: the file is exposed only if the
user's own storage is breached; the vault is exposed to every home-hub
operator, always. Same crypto, wider exposure.

**Alternatives considered**:
- **Keep it deferred** (the prior [home-hub.md](home-hub.md) stance:
  "revisit only with a strong argument"). The strong argument is the
  opt-in + locator + KDF-hardness + purge package above; the concentration
  risk is disclosed, not eliminated. That deferral is now marked
  superseded.
- **Shamir-split across the home hub list** (k-of-n shares; no single hub
  holds a crackable blob). Genuinely reduces per-operator exposure, but
  needs ≥k hubs online to recover and breaks the "remember one hub URL"
  story. Deferred, not rejected.
- **Server-side secret store (SVR / enclave-attested hardware brute-force
  wall)** — the model that makes a weak PIN safe. Rejected for a
  self-hosted federation: it presumes trusted attested hardware every
  operator runs, contradicting "any operator can run a hub on anything." A
  hub is a dumb store, not an HSM.

**Tradeoff / outcome**: designed, not built. The residual concentration
risk is the explicit price; mitigated most by self-hosting a home-hub slot.
Buildable slices in [ROADMAP.md](../ROADMAP.md). Reads anonymous +
PoW-gated; writes/deletes/purge master-signed (reuse the `put_prefs`
pattern). Additive migration (`identity_vault_blobs`).

## Passkey identity: refuse creation unless restore is proven at birth

> **Superseded 2026-07-19**: the PRF identity path was removed from the web
> client (clients `9afe8b0`); see [webauthn-auth.md](webauthn-auth.md). This
> refuse-on-unverified invariant is kept as the rule for any reinstatement.

**Decision** (2026-07-18, user call): identity creation via passkey PRF
performs a **restore self-test** (a scoped PRF sign-in immediately after
creation) and **refuses to create the identity if it fails** — no
identity, an error telling the user the stranded vault entry is safe to
delete, and a route to the recovery-phrase flow. The self-test's output
is also the **canonical seed source** (restores go through sign-in, so a
create-time output that sign-in can't reproduce must never mint an
identity).

**Why**: live provider testing (owner, 2026-07-18) found real platforms
where PRF works at creation but never at sign-in — Windows Hello 25H2
fails every PRF-carrying `get()` — and providers that store the passkey
while returning no PRF at all (Bitwarden extension, all browsers). An
identity created there *looks* passkey-backed but the passkey can never
restore it: a decoy that fails exactly when the user needs it.

**Alternative considered — create with a warning** (shipped briefly the
same day): keep the identity, derive from the create-output, show a
"your phrase is the only recovery" banner with forced acknowledgment.
Rejected by the user as dishonest UX ("what's the purpose of the
passkey if we can't restore from it?") — the passkey button's contract
is restore-by-passkey, and warnings don't fix a broken mental model.

**Tradeoff accepted**: a genuinely-cancelled verification prompt is
indistinguishable from a broken platform (both `NotAllowedError`), so a
cancel also refuses creation — the message invites a retry. Healthy
providers pay one extra authenticator prompt at signup; that's the cost
of the invariant "every passkey identity has proven restore at birth."

**Outcome**: clients `a310f64` (supersedes the warn-and-acknowledge UI
from `a310f64`/`a310f64` the same day). Provider matrix + platform bugs
in [webauthn-auth.md](webauthn-auth.md).

## Voice-move: hub-requested leave-and-join with claim-based auto-consent and ephemeral voice-only presence

**Decision** (2026-07-18, user call): event staging
([events.md](events.md) §7) introduces moving a member between voice
channels. A move is **not** a server-side yank — voice join is always
client-initiated (desktop UDP after a `voice_join` handshake, web over a
`/voice/ws` relay), so the hub instead **pushes a `voice_move` control
message and the target's client runs its normal leave-and-join**. One
mechanism covers both transports. The push is delivered targeted-by-pubkey
using the shipped `WhisperSignal` pattern (a `ChatEvent` returning `""`
from `channel_id()`, filtered on the recipient pubkey in the WS dispatch
loop). A new channel-scoped `move_members` permission gates the mover.

**Consent** follows the existing consent-spine posture (opt-in is
established by a prior deliberate act, not a blanket grant):

- **Auto-accept** when the target has claimed a slot or RSVP'd "going" on
  the event driving the move — claiming a slot *is* opting into being
  organized. The client shows a toast with a "Rejoin previous channel?"
  escape hatch rather than a blocking modal, so bulk marshalling isn't
  gated behind N confirmations.
- **Prompt-or-decline** for a move with no event context (the generic
  Phase-1 right-click primitive) or when the target hasn't
  claimed/RSVP'd. Decline is a server no-op.

**Voice-only presence**: a member moved into a channel they can't read is
still moved, but gains **only** voice — roster presence, speak/hear, and
the channel *name* in the voice HUD — and **no** `READ_MESSAGES` (no text
history, no message stream, no sidebar entry). The organizer's consented
move is the authorization, a deliberately narrower reveal than the
404-hides-hidden-channels posture events read-gating uses. The grant is
**ephemeral in-memory `AppState`** keyed by (pubkey, channel), created
when the move targets an unreadable channel, consumed by the single
voice-join read-gate bypass, and dropped by `leave_voice`. It never
persists, never survives a restart, and **exactly one** enforcement point
bypasses read-gating — the voice-join gate; message history, subscribe,
channel list, and event read-gating all stay strict.

**Alternatives considered**:

- **Server-side forced move** (hub relocates the participant without the
  client) — impossible cleanly: voice join is client-initiated on both
  transports, so there is no server-authoritative "move" without inventing
  a second, transport-specific control path. Request-to-join reuses the
  join path both clients already run.
- **A persisted DB grant for voice-only presence** — rejected: it would
  need its own revocation and cleanup lifecycle and could outlive the
  voice session it authorizes. In-memory state consumed by the join gate
  and dropped on leave can't leak past the session and needs no migration.
- **Full `READ_MESSAGES` on the destination during the move** — rejected:
  it would leak the channel's text history and put it in the sidebar,
  far more than the organizer consented to. The narrowest grant that
  satisfies "be in this voice room" is voice-only.
- **A blocking accept modal for every move** — rejected for slot
  claimants: it defeats the point of marshalling dozens of raiders at
  once. The slot claim is the consent; the toast escape hatch covers
  misplacement.

**Tradeoff / outcome**: designed, not built. Phasing in
[ROADMAP.md](../ROADMAP.md): Phase 1 = `move_members` + `voice_move` +
right-click move (generic primitive, no events); Phase 2 = staging panel
+ queued `event_move_assignments` + voice-only presence; Phase 3 =
optional auto-spawned squad channels. Full design, SQL, WS/API shapes,
and flagged conflicts (list_events/get_event read-gating, reminder
worker, voice_ws auth, invisible-presence roster) in
[events.md](events.md) §7.

## Shared UI components: hoist from web into packages/ui; desktop adapts

**Decision** (2026-07-18, user call): stop maintaining per-app copies of UI
components. The **web client is the source of truth** — going forward,
components ship into `packages/ui` (prop-only, data access via callback
props) instead of `apps/web/src/components`, and existing duplicated
components are **hoisted from the web copy** whenever they're touched;
desktop adapts by passing its own (Tauri `invoke`-based) loaders as props.
Desktop-parity work changes meaning: instead of hand-porting a web feature
into desktop's diverged copy, move the web component into `packages/ui` and
point both apps at it — the last port that component ever needs.

- **Why now**: an audit (2026-07-18) found only ~14 components shared in
  `packages/ui` vs **61 duplicated by filename** across web/desktop, at an
  average **73% divergence** — the July web-only feature run made the copies
  race apart, and the parity backlog grows with every web feature.
- **Alternative considered**: keep the documented per-app-copies model
  (`client-parity.md`: "parity work usually means porting a change into each
  app's copy"). Rejected — porting cost is paid on *every* feature forever;
  hoisting pays it once. The plumbing (prop-only `packages/ui`,
  `packages/platform` interface contract) already existed and was simply
  under-used.
- **Direction is one-way**: web wins on divergence, but strict desktop-side
  improvements (i18n keys where web hardcoded English, `FocusTrap`) are
  folded into the hoisted version rather than discarded.
- **Not everything hoists**: state orchestrators (`App.tsx`,
  `SettingsPage`) and components whose divergence is *feature* divergence in
  both directions (e.g. `ChannelMessageList`, `DmView`) need a real parity
  reconciliation first — those hoist during their parity pass, not
  mechanically.

**Outcome**: first slice shipped 2026-07-18 — `BotAppLaunchCard`,
`ImagePicker`, `BotCard`, `EmojiPicker` hoisted; both app copies deleted.
`client-parity.md` stance updated. `CreateHubWizard` followed 2026-07-19.
**Mechanical phase completed 2026-07-20** (clients `8500c63`): 41 more
components hoisted in one pass; 12 remain app-local pending feature
reconciliation (skip table + missing-command ledger in
[client-parity.md](client-parity.md)). The "not everything hoists"
carve-out proved out: `ChannelSidebar`, `HubAdminPage`, and
`ChannelSettingsModal` all turned out to be bidirectional feature forks.

## Presence: Invisible + "clear after" TTL; custom-text status removed

**Decision** (2026-07-12, user call): the footer presence picker becomes
**Online / Away / Do Not Disturb / Invisible** plus an optional **"clear
after"** duration (Off / 30m / 1h / 3h). The free-text custom status is
removed.

- **Invisible** = connected but shown offline to everyone else. The hub
  keeps the user in `online_users` (delivery, voice, routing all work) but
  gates the roster (`reported_online()` → false) and the realtime presence
  broadcast (emits offline, never the literal "invisible") for other
  members. The user's own client tracks its invisible state locally (hollow
  dot) and sees itself offline in the roster — acceptable for v1; a
  self-distinct indicator is a later nicety. Known gap: an invisible user in
  a voice channel still shows in that channel's participant list.
- **TTL on presence, never on the profile**: earlier we explicitly rejected
  a TTL on the persistent profile "thought" (expiring profile data is
  wrong). Presence is the right home — it's ephemeral/online-only already.
  The timer is **client-side** (reverts to Online on fire); disconnecting
  resets presence anyway, so no hub-side scheduling.
- **Two "status" concepts reconciled**: the persistent per-hub profile
  status_message (the avatar thought bubble) is the lasting tagline; the
  ephemeral presence picker is the transient mood. Removing the redundant
  free-text presence custom keeps them from overlapping.

**Outcome**: hub + web shipped 2026-07-12 (`39c2208`/`844e74d`). The
`presence_custom` column stays (dormant; desktop/Android may still set it).
Desktop/Android presence-picker parity deferred (ROADMAP).

## Profile card is tabbed; interests become free-text status + activities

**Decision** (2026-07-12, user call, same day — supersedes the structured
interests block below): the structured "Now / Looking for" verb-form felt
impersonal ("like a survey"), so it's replaced. The profile card is now
**tabbed** — a fixed header (banner, avatar, name, pronouns, key) over two
tabs: **Bio** (about me + badges) and **Activities** (a short
`status_message` line, placeholder "What are you thinking?", ≤ 140, plus a
longer free-text `activities` field, ≤ 1000). Both are plain per-hub text
fields on the same `/me` + profile plumbing as bio; the old `interests`
JSON column is left dormant (additive-only migrations).

**Why the reversal so soon**: the fixed-verb form was built to enable hub
*grouping* ("who else is Looking for X"), but the user judged that
structure too rigid for a personal profile and preferred free expression.
Grouping/matchmaking-by-interest is not lost forever — if it returns it'll
be a deliberate *browse* feature (the deferred Slice 2), not a data shape
forced onto every profile.

**Still automatic-free**: this remains fully self-authored. Truly automatic
"playing X" detection stays out (OS scanning / connected accounts = the
declined tracking); auto game presence remains a future *gaming/bot-layer*
feature with explicit consent, not a profile field.

**A third tab, Hubs** — opt-in featured hubs, drag-ordered, hidden by
default. `favorite_hubs` (JSON array of {url,name,icon}) + `show_hubs`
(bool) are stored per-hub like the other profile fields (reusing the draft
model), even though a favorite-hubs list is conceptually one cross-hub
thing — uniformity won over a bespoke identity-wide store, and default +
follow propagates it. **Privacy**: the public profile endpoint gates
`favorite_hubs` to empty when `show_hubs` is false, *except* for the owner
(the web editor reads its own profile through that endpoint, so the owner
must always get their real list back). Drag via the app's existing
`@dnd-kit`. Federation of favorites deferred (same reason as the fields).

**Outcome**: hub + web shipped 2026-07-12 (`cde17a5`/`af062e2` for the
tabs; `1a68d2e`/`9400e22` for the Hubs tab).

## ~~Self-authored interests block~~ + profile cosmetics (accent, cover)

**SUPERSEDED same day** by the tabbed free-text redesign above — the
structured interests form was replaced by free-text `status_message` +
`activities`. The accent-color / cover-image cosmetics below still stand.

**Decision** (2026-07-12, user call): members get an opt-in **"Now /
Looking for"** block — an ordered list (≤ 6) of self-written entries, each a
fixed verb (`playing` / `want` / `lfg` / `into`) plus free text (≤ 80
chars). Stored per-hub on the hub next to bio/pronouns, seeded from the
default profile — the same two-axis shape. Plus two cosmetics: an **accent
color** and an uploaded **cover image**, both overriding the key-derived
banner gradient (precedence cover → accent → identity). All three ride the
existing `/me` PATCH/GET and `/users/{pubkey}/profile` — no wire-format or
federation work.

**This reverses the earlier "activity surfacing declined" stance for the
opt-in case only.** The line that still holds: no *automatic* activity
history (see the entry below). This block is the opposite — nothing is
observed or logged; you type "playing X" yourself and delete it yourself.
The four fixed verbs (rather than free tags) exist so a hub can group
members ("who else is Looking for X") without unmatchable-tag noise or a
moderation surface.

**Alternatives**: free-text-only interests (rejected — collapses into bio,
kills grouping); arbitrary user tags (rejected — unmatchable, moderation
surface); identity-wide-only placement (rejected — matchmaking needs *this
hub's* members to see it, which is community-axis); federation now
(deferred — needs a signed public-profile envelope that doesn't exist yet).

**Tradeoff**: interests JSON + two cosmetic columns and more `/me` surface,
in exchange for profiles that help people find common ground. Cover images
reuse the avatar data-URL approach (client-downscaled to a small JPEG,
length-capped server-side) so no new image-storage or moderation surface.
A "browse everyone Looking for X" filter is a tempting Slice 2 but wants
queryable storage (a child table), not the JSON column — deferred.

**Outcome**: hub + web shipped 2026-07-12. Desktop/Android parity pending
(ROADMAP).

## Profile cosmetics: bio + pronouns in; activity surfacing declined

**Decision** (2026-07-12, user call, inspired by Discord's profile
surface): member profiles gain **bio** (≤ 500 chars) and **pronouns**
(≤ 40 chars) — per-hub values stored on each hub next to
display_name/avatar, defaults carried in the account's default profile.
The editor is a **WYSIWYG card**: the profile card itself is the form
(inline inputs, click-to-edit avatar with hover pencil), with per-context
drafts and one "Save changes" persisting everything edited.

**Alternatives**: Discord-style extras were considered — profile widgets,
a wishlist tab, and "last activities". Widgets/wishlist are deferred (they
lean on a store/game ecosystem Wavvon doesn't have; banner + accent color
are the natural next cosmetics instead). **"Last activities" is declined
outright**: surfacing what a user recently did is activity tracking, and
Wavvon's no-telemetry ethos means it must not exist as a default-on
profile filler. If ever wanted, it needs its own explicitly opt-in design.

**Tradeoff**: two more nullable columns on `users` and two more fields on
the /me PATCH surface, in exchange for profiles that feel like a person.
The member_updated WS broadcast stays name/avatar-only — cards fetch live,
so bio edits don't need hub-wide push.

**Outcome**: hub + web shipped 2026-07-12. Desktop/Android parity pending
(ROADMAP).

## Profiles: one default per account; per-hub identity lives on the hub

**Decision** (2026-07-12, user call during the settings redesign): the
client-side named-profile preset pool and its per-hub assignment map are
deleted. Each account keeps exactly one **default profile** (display name +
avatar, local per-account storage) that prefills and auto-applies when the
account joins a hub. How you appear on a hub is edited in place and stored
by that hub itself (member state via `PATCH /me`) — the hub is the source
of truth; nothing per-hub is mirrored client-side.

**Alternatives**: (a) keep the preset pool (status quo) — presets you
"apply" to hubs, with a local hub→profile map; (b) make the pool
device-global so profiles can be reused across accounts, with a per-account
default pointer.

**Tradeoff**: we lose one-click re-application of a persona across many
hubs. In exchange the model aligns exactly with the two-axis rule: per-hub
profile is community-axis state on the community hub (it already was,
server-side — the pool just duplicated it), and the single default profile
is personal-axis state that can later ride the per-account prefs blob to
other devices. Option (b) was rejected because device-global state is owned
by no identity — no keypair to sign it, no home hub to sync it, stuck
per-device forever — and because cross-account profile sharing nudges users
into publicly linking identities that separate accounts exist to keep
apart. Alpha state: no migration; orphaned localStorage keys are ignored.

**Outcome**: shipped web 2026-07-12. Desktop/Android still on the old
model (tracked in ROADMAP known issues).

## Settings IA: "Accounts" macro group with four scoped tabs

**Decision** (2026-07-12, user call, three iterations): user settings nav
gains an **Accounts** group with four tabs — **Profile** (default profile,
per-hub profile, badges/certifications), **Manage accounts** (switcher
table, recovery phrase, identity backup, full archive, home hubs),
**Devices** (paired devices, passkeys, trusted devices — all "what can act
as this account, revoke it"), **Privacy** (blocked/ignored users — about
other people, not account access). The "Managing account" selector is
owned by SettingsPage and shared across tabs, so a selection survives tab
changes; the Profile tab participates too (a non-active account's default
profile is plain local scoped storage — editable without switching). The
language selector moved to Appearance (app-level, not account-level).

**Alternatives**: one mega Account tab (status quo — ~1,400 lines of
sections, and four active-only sections sat *below* the managing selector
while ignoring it); two tabs (accounts list vs. everything else — re-merges
unrelated concerns); splitting Devices further per section (three tabs of
one list each).

**Tradeoff**: more tabs to scan in the nav, but each answers one question,
and grouping certifications under Profile (identity presentation, not
security) and recovery/backup next to the switcher (getting identities
on/off the device) removes the old tab's mixed active-only/managing
semantics.

**Outcome**: shipped web 2026-07-12 with the profile-model change above.

## Account switching is an in-place key-remount, guarded, not a reload

**Decision** (2026-07-12, user call after live testing, supersedes the
"switch = reload" paragraph of the multi-account entry below): switching
accounts remounts the app tree in place — `AccountRoot` renders
`<App key={activeAccountId}>`, so React unmount runs every cleanup and
the new account mounts fresh from local data. No navigation, no
transition overlay (an interim overlay approach was built and rejected
same-day: account data is local, so a loading page was papering over an
unnecessary reload).

What preserved the reload's safety guarantee:

- **Teardown audit** — the one real leak found: the module-level hub
  sessions map (`platform/session.ts`) survives React remounts, so the
  outgoing account's WebSockets would have stayed open;
  `resetHubSessions()` now runs before the key flips. Voice/video/
  screen-share/webcam-processor refs gained a master unmount effect.
- **Voice guard** — switching is *blocked* while joined to a voice
  channel (disabled buttons + surfaced reason), not auto-left; the
  user's explicit call: prevention over interruption.
- **4s switch cooldown** — rapid consecutive switches race the
  remount + per-hub reconnect cycle; refused with a reason.

The e2e proves the contract: a `window` marker planted before the
switch survives it (a reload would wipe it), no overlay is ever
attached, and the cooldown engages. Managing *other* accounts without
switching at all is the companion feature (account selector, same-day).

## Invite role policies: privileged inviters pick, everyone else gets the hub default

**Decision** (2026-07-11, implemented hub + web same day): two-tier
role assignment through invites, replacing the "every newcomer is only
everyone until someone fixes it" default that pushes other platforms'
communities toward auto-role bots.

1. **Inviter with role power picks the role** — any member whose role
   grants `manage_channels` (the invite-creation permission) can mint
   an invite carrying `grant_role_id`, limited to roles strictly below
   their own max priority. Guarded at mint AND at redemption (an
   inviter demoted after minting confers nothing). This tier mostly
   shipped with role-granting invites; this decision extends the UI to
   non-admin members (QuickInviteModal) and pins the non-admin paths
   with tests.
2. **Hub default for everyone else** — a hub setting
   `default_invite_role_id` (admin-configured, on the standard
   hub-settings surface; `""` clears). Applied at redemption to any
   invite with no explicit grant, on both `/auth/verify` and
   `/join/:code`, through the same shared grant helper. Explicit
   grants always win. The default may never be a role carrying the
   `admin` permission — rejected at configuration and skipped at
   redemption if the role later gains admin or is deleted
   (defense-in-depth).

**Alternatives considered**:

- **Per-inviter-role policy matrix** ("invites from role X grant role
  Y") — deferred: a single hub default covers the observed need
  (newcomer trust tier) with one setting; the matrix adds admin UI
  complexity with no demonstrated demand. The redemption helper is the
  seam if it's ever wanted.
- **Applying the default only when the inviter lacks role power** —
  rejected: "no explicit grant → default" is simpler to reason about
  and makes admin-minted plain invites behave identically to member
  ones.
- **Allowing an admin-permission role as default** — rejected outright:
  a standing setting that silently hands out admin to anyone with an
  invite link is a takeover primitive, not a convenience.

**Outcome**: live-verified e2e — a plain-invite joiner received the
configured default role; explicit-grant, priority-guard, and
clear-the-default paths covered by 11 new hub tests.

## Paired-device DMs attribute to canonical via cert-chained envelopes; DH capability is a wrapped canonical scalar

> **Status (2026-12-18): DH half superseded** by "Every linked device reads and
> writes every DM" (top of decisions.md). Each device has its own DM key, and
> the wrapped canonical scalar is removed. Cert-chained attribution stays.

**Decision** (2026-07-11): fix the multi-device DM bug (paired devices
attributing DMs to their subkey and keying E2E against the wrong X25519
key) with two anchored-to-canonical mechanisms, neither of which puts a
signing seed on a paired device:

1. **DH capability** — the canonical DM DH keypair stays what ships
   today: the X25519 scalar derived from the *canonical* (subkey-0 /
   entropy) Ed25519 seed via the SHA-512+clamp recipe, published at
   `/identity/{canonical}/dh-key`. At pairing the enrolling device (which
   holds the entropy) wraps that **32-byte X25519 scalar** — not the
   Ed25519 seed — for the new subkey with the existing ECIES
   `wrapBlobKey`, delivered in `PairingComplete.wrapped_dh_seed_hex`
   next to `wrapped_blob_key_hex`. The paired device stores the scalar
   and uses it for every DM key agreement. It gains decrypt/agreement
   capability with **no** signing capability (the scalar is not
   reversible to either the master or the subkey-0 seed), preserving the
   "paired devices never hold the master seed" invariant. Only a device
   holding the entropy publishes the DH key; paired devices skip publish.

2. **Attribution** — the envelope keeps `sender_pubkey = canonical`
   (unchanged semantics). A paired device signs with its subkey and
   attaches its `SubkeyCert` in a new optional `signer_cert` field.
   Verifiers with an absent `signer_cert` behave exactly as today (verify
   against `sender_pubkey`); with a present one they verify (a) the cert
   (master→subkey), (b) the envelope signature against
   `signer_cert.subkey_pubkey`, and (c) that `sender_pubkey` is owned by
   `signer_cert.master_pubkey`. Binding (c) is tiered: the origin hub
   proves it from the authenticated session's resolved `(canonical,
   master)`; a federated hub or recipient client resolves master→canonical
   from its local `users` row, falling back to the sender's device
   registry (canonical's self-cert) when the user is unknown. The
   `FederatedDmRequest` carries `signer_cert` so downstream hubs verify
   without a session.

**Alternatives considered**:

- **Client signs the envelope as the canonical identity** — impossible
  by design: a paired device deliberately holds neither the master nor
  the subkey-0 (canonical) signing seed.
- **Hub rewrites `sender` subkey→canonical on the DM path** — works on
  the origin hub but breaks downstream: the envelope signature (by the
  subkey) no longer verifies against the rewritten canonical `sender` on
  a federated hub or a recipient client, and a rewrite carries no proof
  that resists a malicious peer hub spoofing `sender`. Cert-chaining
  keeps the proof self-contained across federation.
- **Attribute DMs to the master pubkey** (self-contained with one cert,
  `sender_pubkey = cert.master_pubkey`) — rejected: the DR receive path
  fetches the sender's static DH by `sender_pubkey`, and the DH key lives
  at the canonical pubkey, not the master; it would also make DM
  attribution a third identifier inconsistent with community actions and
  existing DM history (both keyed to the canonical/subkey-0 pubkey).
- **Per-subkey published DH keys with cert-chained binding** — rejected
  for v1: every recipient would re-key existing conversations against a
  new per-device DH key and track which device is current. Wrapping the
  one canonical scalar keeps every shipped conversation working with zero
  re-keying and one small pairing-payload field.
- **Defer to the full home-hub build-out** — rejected: the fix needs
  only a pairing-payload field, an optional envelope field, a publish
  guard, and verification tiering, all on machinery (subkey certs, ECIES
  wrap, device registry, `resolve_canonical_identity`) that already
  ships. It does not need the canonical DM inbox or designation
  replication.

**Tradeoff / outcome**: one refinement to the
[e2e-encryption.md](e2e-encryption.md) "Multi-device" open question —
the DH anchor is the **canonical (subkey-0/entropy) seed's** DH, not the
HKDF-master's, because that is what is already published and what
existing conversations key against; anchoring elsewhere would force a
re-key. Compatibility: historical rows are not rewritten. Because
paired-device E2E sends previously failed hub signature verification
(subkey signature checked against canonical), almost no cert-less
subkey-keyed encrypted rows exist; any orphaned ones from the pre-fix
window stay unreadable and are documented as a bounded loss (multi-device
pairing is recent and web-only). A cert-chained envelope reaching an
un-upgraded hub or client fails its signature check and does not
federate/decrypt until that peer upgrades — a strict improvement over
today (paired-device E2E did not work at all), and the un-upgraded
population shrinks as the single web delivery target updates. Full detail
and file list in [multi-device.md](multi-device.md#implementation--dm-attribution--dh-fix).

## Multi-account is device-local storage namespacing, not a synced concept

**Decision** (2026-07-11, implemented web same day): a device can hold
multiple identities ("accounts") and switch between them. An account is
purely **device-local client state** — the account list is never synced
to any hub, never enters the prefs blob or any personal-axis store, and
no hub knows or cares that two pubkeys share a browser. Each account's
local state (hub list, session tokens, drafts, profiles, notification
prefs, DM ratchet state) is isolated by a localStorage namespace
(`wavvon:acct:<pubkey>:<key>`, one helper module all per-user storage
routes through); the account registry is just the rows of the existing
IndexedDB identity store keyed by pubkey. ~~Switching swaps the
active-account pointer and reloads the app — guaranteed teardown of
sockets/voice, replaceable later by an in-place switch.~~ *(Superseded
2026-07-12: switching is now an in-place key-remount — see the entry
above.)* Removing an account requires typing its fingerprint and purges
its namespace (session tokens and ratchet state must not outlive the
identity on a shared device).

**Alternatives considered**:

- **Simultaneous multi-account sessions** — rejected for v1: parallel
  socket/voice/notification stacks per account for marginal benefit;
  two browser profiles already deliver it for free.
- **Syncing the account list across devices** — rejected: which
  identities live on which device is the user's per-device choice
  (identity A on devices 1+2, identity B only on device 2 is fine).
  Pairing already handles per-identity device enrollment; an
  account-list sync would create a new cross-identity linkage that
  contradicts identities being unrelated keypairs.
- **Cross-account safeguards** (wrong-account posting warnings) —
  rejected: each account has its own hub list; using two accounts on
  one hub is the user's responsibility, not the client's.
- **Backward-compatible migration of the single-account store** —
  deliberately skipped (pre-release): the IndexedDB upgrade drops the
  legacy singleton row; existing installs re-import via
  phrase/passkey/pairing.

## Passkey PRF output is the identity entropy, not a new key layer

> **Superseded 2026-07-19**: the PRF identity path was removed from the web
> client (clients `9afe8b0`; the last code went 2026-09-04); see
> [webauthn-auth.md](webauthn-auth.md), which keeps the derivation spec for a
> reinstatement.

**Decision** (2026-07-11, implemented web-only same day): the
"passkey = master key anchor" design from
[webauthn-auth.md](webauthn-auth.md) is implemented by using the
WebAuthn **PRF extension output (32 bytes) directly as the identity
entropy** — the exact slot BIP39 entropy occupies. The PRF eval salt is
the pinned protocol constant `wavvon-master/v1` (must be byte-identical on
every client, never changed — only versioned alongside). *Since 2026-09-04 that
constant is specified in [webauthn-auth.md](webauthn-auth.md) and nowhere in
code: `packages/core/src/identity/prf.ts` was deleted along with the last of
this path, having never reached a release.* Everything
downstream (HKDF master derivation, subkey 0, entropy ↔ 24-word
phrase) is untouched, so a passkey-created identity can still reveal
its 24 words, and the phrase remains the domain-independent backup —
offered, not forced, right after passkey creation.

The bootstrap credential is created **fully client-side** (self-signed
challenge, discoverable credential, rp = current origin) and is never
registered with a hub — it exists purely as a PRF oracle. The separate
hub-session passkey ceremony (`/auth/webauthn/*`) is unchanged.

**Alternatives considered**:

- **PRF output feeds a new derivation layer** (PRF → HKDF → entropy) —
  rejected: adds a second protocol constant and breaks the property
  that passkey identities and phrase identities are the same kind of
  identity with interchangeable backups.
- **Register the bootstrap credential with the hub during creation** —
  rejected: identity creation must not require a hub round-trip, and
  the hub gains nothing (PRF results never leave the client).
- **Raw-seed QR export for portability** — rejected: a QR of the seed
  is the plaintext secret in scannable form; screenshots sync to cloud
  photo libraries. The encrypted `.wavvon-backup` +
  recovery-kit idea ([identity-recovery.md](identity-recovery.md))
  is the QR-shaped answer.

**Tradeoff accepted**: the passkey is bound to the rp domain it was
created on (the hub domain serving the web app). If that domain dies,
the passkey can't be asserted elsewhere — the revealed 24-word phrase
is the deliberate escape hatch, and the onboarding copy says so.

## Presence is global across hubs; per-hub quiet is hub mute, not status

**Decision** (2026-07-10, same day as the DND-via-status decision below,
after review): a user's presence status (Online / Away / DND + custom
text) is **one global fact**, not a per-hub setting. Setting it per hub
would conflate two different concepts: *"I am not to be disturbed"*
(a property of the person, visible everywhere) versus *"this hub should
not disturb me"* (a property of the relationship with one hub). The
second concept already has its own tool — the per-hub/per-channel
**notify modes** (`all`/`mentions`/`silent`), where `silent` is hub
mute, already surfaced in the hub sidebar as a muted badge.

Implementation (web, 2026-07-10): the client is the source of truth for
presence — the status picker broadcasts `set_status` to **all** connected
hub sessions (previously only the active one), persists the choice on
the device, and re-applies it to each hub on (re)connect (only when an
explicit choice exists on the device, so a fresh device doesn't stomp a
status set elsewhere). The notification gate now checks **both** quiets
independently: mention pings/popups are suppressed when own presence is
`dnd` *or* when the message's hub/channel effective notify mode is
`silent` — the latter was previously cosmetic (the muted hub still
pinged).

**Alternatives considered**:

- **Per-hub presence** (the accidental status quo — `set_status` went
  only to the active hub) — rejected: nobody is "in a meeting" on one
  hub and free on another; the badge others see would depend on which
  hub happened to be active when you set it.
- **Hub-side fan-out** (a hub propagates your status to your other
  hubs) — rejected: hubs don't know each other's membership and must
  not (privacy); the client already holds every session, so client-side
  fan-out is one loop with no protocol change.

**Superseded**: nothing removed; refines the scope of the decision below.

## Do Not Disturb engages via presence status, not a dedicated toggle

**Decision** (2026-07-10): DND has no control of its own. The presence
status picker in the sidebar footer (Online / Away / Do Not Disturb,
shipped 2026-07-05) is the single surface — selecting **Do Not Disturb**
both broadcasts the badge to other members and arms the local
notification gate (mention pings and system notifications suppressed;
unread counters still accumulate). The gate is a read-time client
transform per [block-mute-ignore.md](block-mute-ignore.md) §3; no new
storage, since the status is already hub-synced and persisted. The
never-mounted `DndToggle` / `DndSettingsSection` components and the
`DndSettings` prefs shape from the earlier draft were deleted from
Wavvon-web.

**Alternatives considered**:

- **Sidebar-footer quick-toggle next to self-mute/deafen** (the original
  block-mute-ignore.md §3 design; a `DndToggle` component was even built
  but never wired) — rejected: it duplicates a state the status picker
  already owns, giving one fact two homes and two controls that can
  disagree visually. One fixed home per control.
- **DND enabled flag in the encrypted prefs blob** — rejected for the
  on/off state: presence is already synced and persisted hub-side;
  mirroring it into the prefs blob invites drift. The blob remains the
  right home for the *future* quiet-hours schedule, which is a private
  preference, not a broadcast state.

**Superseded**: the "quick-toggle" half of block-mute-ignore.md §3
(section revised in place, 2026-07-10). The one-step-downgrade transform
and the deferred schedule are unchanged.

## "Create a hub" from the `+` button is a two-exit router, not a spawner

> **Superseded 2026-08-28** by "A hub is self-hosted; no client creates one":
> no client has a Create path, the web wizard at `/new` is deleted, and farm
> provisioning is not a client concept.

**Decision** (2026-07-06): the hub-list `+` button gets a Join/Create
fork. "Create a hub" does not pretend the client can stand up a server —
it routes to one of two honest exits and re-absorbs the result as an
owned hub. **(a) Self-host**: hand off to the web wizard
(`discovery.wavvon.app/new`) or the offline `wavvon-hub setup` one-liner;
the operator runs the server, then pastes the shipped first-boot
owner-granting invite back into the client to land as owner. **(b)
Managed/farm**: pick a farm advertising public hosting; the farm
provisions a hub and returns its address plus a server-assigned owner
claim. The buildable **first slice is (a)** — UI-only over already-shipped
primitives (invite-first defaults, one-time owner invite, role-granting
invite redemption, `wavvon-hub setup`), needing **no new farm capability
and no new hub endpoint**. (b) is deferred behind farm lifecycle. Full
design: [hub-creation-wizard.md](hub-creation-wizard.md#4-client-entry--create-a-hub-from-the--button).

**Alternatives considered**:

- **One unified in-client create form** that asks template + name and
  then "picks" a host — rejected: it hides the fact the client can spawn
  nothing itself, and would dead-end for self-hosters who must leave the
  app to run a command. The explicit two-exit fork is honest and lets the
  self-host exit ship now.
- **Embed the whole template wizard in the client** — rejected for the
  same reason Section 3 keeps the wizard on the web: Docker/binary command
  generation and managed-farm signup already live there; duplicating
  template browsing in-client is maintenance for no gain.
- **Ship Create as farm-only** (skip self-host, wait for lifecycle) —
  rejected: it blocks the whole feature on farm lifecycle work when the
  self-host path is fully unblocked today.

**Tradeoff**: the self-host exit sends the user out of the app to run a
command and come back with an invite — more steps than a one-click
managed create. Accepted because it is the only honest thing a client can
offer without a provisioning backend, and it ships now instead of waiting
on farm lifecycle (`farm/src/hub_manager.rs` + the `agent` crate,
Wavvon-server).

**Outcome**: designed; self-host slice queued as the buildable next step
(ROADMAP #13). Client change is the `+` fork + self-host handoff panel +
owner-invite paste (delegating to the existing invite-redeem path), in
Wavvon-web first. Managed path deferred to Phase 3 §C
([farm-impl.md](farm-impl.md#c-user-facing-hub-creation-flow)) once
`POST /farm/hubs` provisioning + auto-spawn lifecycle land.

## Farm reverse-proxy routes by hub serial, not opaque hub_id

**Decision** (2026-07-05): the farm's shared-domain reverse proxy keys
on the **hub serial** (its Ed25519 pubkey) as the client-facing routing
segment — `https://farm.example.com/hub/<serial>/<path>` resolved via a
unique index on `hubs.hub_pubkey` to the hub's `process_port`. The
opaque 8-12 hex `hubs.id` PK stays, but only as the farm-internal
management handle (`/farm/hubs/{hub_id}`), not as the proxy key. Path
prefix, not subdomain or header. Full design:
[farm-impl.md](farm-impl.md#serial-routing--first-slice).

**Alternatives considered**:

- **Opaque `hub_id` as the routing key** (the original Phase 2 choice) —
  reversed. Shipped farm-ready invites already carry the serial
  (`wavvon://<host>/i/<serial>/<code>`), so routing on `hub_id` would
  force a serial→id resolution round-trip before any client could reach
  the hub. The serial is also the identifier federation and DM
  addressing already use.
- **Subdomain per hub** (`<serial>.farm.example.com`) — rejected: a
  64-hex serial exceeds the 63-char DNS label limit, and subdomains
  need a wildcard cert + wildcard DNS, defeating the one-cert
  self-hoster goal.
- **Header (`X-Hub-Serial`)** — rejected: invisible to links, breaks
  the shipped invite URL shape, can't be shared or bookmarked.

**Tradeoff**: 64-char path segments on every request (cosmetically ugly,
well within HTTP limits) and a second identifier space for the same hub
(serial for routing, `id` for management). Accepted because the serial
is the durable, federation-consistent, already-public identity, and the
"pubkey exposes routing details" objection behind the original opaque-id
choice no longer holds once the serial ships in every invite.

**Outcome**: designed; implementation slice queued (ROADMAP farm
wishlist). The concrete change is a `hub_pubkey` unique index, a
serial-keyed lookup in `farm/src/proxy.rs`, and a WS-upgrade socket
bridge — the existing proxy handles HTTP-by-`id` only. Supersedes the
Phase 2 routing text in [farm-impl.md](farm-impl.md), which now carries
a forward pointer.

## Schema baseline reset at v0.3.0 (pre-production)

> **Superseded 2026-10-27** by "The hub schema carries a version, and a step
> runs once": the rerun-everything baseline is frozen and every later change
> is a numbered step, the versioned framework this entry deferred. The
> wizard and template catalogue it names went with "A hub is self-hosted; no
> client creates one" (2026-08-28); the hub's own first-run bootstrap stays.

**Decision** (2026-07-05): collapse the hub's accumulated migration
history — every `ALTER TABLE ADD COLUMN` layered on since the first
schema — into a single clean baseline in `migrations.rs`. A fresh
install now creates the final schema in one pass; the wizard/template
first-run bootstrap ([hub-creation-wizard.md](hub-creation-wizard.md))
is the one and only first-setup path. The additive-only migration rule
resumes **from this baseline**: future changes are still
`CREATE TABLE IF NOT EXISTS` / `ADD COLUMN` only.

**Why**: no production deployments exist yet, and the upgrade-ALTER
ballast made the schema unreadable as a whole and slowed every fresh
test database. Resetting now is nearly free; resetting after GA never
is.

**Alternatives considered**:

- **Keep accumulating ALTERs** — rejected: pure cost with no
  beneficiary; no deployed hub needs the upgrade path yet.
- **Adopt a versioned migration framework** (numbered files, journal
  table) — deferred, not rejected: worth revisiting before the first
  supported production upgrade, but overkill while a baseline reset is
  still an option.

**Tradeoff**: hubs created before v0.3.0 (the first external pilot hub)
cannot upgrade in place — they must wipe the database and re-run first
setup (the wizard makes this cheap). Accepted explicitly as the last
moment this is acceptable.

## Alliance space-sharing v2: read-time recursive-CTE expansion

**Decision** (2026-07-05): recursive alliance sharing resolves the
effective shared set — explicit shares ∪ all descendants of any
`include_descendants` share — at **read time** via a recursive CTE
(depth-guarded at 32), not by materializing a row per shared descendant.
A single `include_descendants BOOLEAN` on `alliance_shared_channels`
records intent; `GET /alliances/:id/channels` and the message endpoints
expand it on each call. Full design: [alliances.md](alliances.md).

**Why**: the expansion is correct **by construction**. Sub-channels
created after a category is shared are shared automatically; unsharing a
root drops the whole subtree; moving a channel out of a shared category
un-shares it — all with no bookkeeping, because nothing derived is
stored to go stale.

**Alternatives considered**:

- **Materialized per-descendant rows** — rejected: every channel
  create / move / delete would have to fan out inserts and deletes into
  the shared set, needing triggers or a sync worker, and any missed hook
  leaves stale shares. Trades a cheap read for fragile write-time
  bookkeeping.
- **Path-prefix matching** (store a materialized path, match by prefix)
  — rejected: no foreign-key integrity, and re-parenting a subtree means
  rewriting every descendant's path anyway.

**Tradeoff**: a CTE walk per list/message call instead of a plain index
lookup. Accepted — alliance share sets are small (a hub shares a handful
of spaces), the depth guard bounds the walk, and correctness beats
micro-optimizing a low-frequency read.

## LAN mode: explicit flag + hard private-address guard

**Decision** (designed 2026-07-04, not yet implemented): a hub runs on
a LAN via mDNS/DNS-SD discovery (`_wavvon._tcp.local`) and one of three
trust tiers — CA cert (today), self-signed + out-of-band fingerprint
pinning, or gated plaintext. All non-CA paths are reachable **only**
under an explicit `WAVVON_LAN_MODE=1` flag, and under that flag the hub
**refuses to bind or advertise a non-private address** (loopback /
RFC 1918 / link-local only), exiting otherwise. Ships server-first;
native mDNS-discovery UX is deferred to the client era. Full design:
[lan-mode.md](lan-mode.md).

**Why**: "works at a LAN party with no internet" is a structural
differentiator over centralized platforms, and the Rust hub is already
self-contained. The dominant risk is a self-signed/plaintext hub
accidentally exposed to the internet — the explicit flag plus the
address guard make that structurally impossible rather than merely
discouraged.

**Alternatives considered**:

- **Local CA / ACME-on-LAN** — rejected: heavy PKI, and browsers still
  wouldn't trust the root without a manual import. Fingerprint-in-invite
  TOFU is simpler and needs no PKI.
- **Auto-detect LAN and relax TLS silently** — rejected outright: the
  whole point is that relaxed trust must be a loud, explicit,
  un-exposable opt-in, never inferred.
- **Block the feature until the browser can do it** — rejected: the
  browser can't do mDNS or self-signed trust and web is the delivery
  target, but the safe *server* half stands alone and is shippable now;
  coupling it to deferred client work would strand a useful capability.

**Tradeoff**: full LAN UX (in-app nearby-hubs list, fingerprint
pinning, QR scan) is native-client work that lands later; on web today,
LAN works only in the plaintext tier when the web bundle is also served
over http from the LAN. Accepted — the server capability is the
valuable, safety-critical part.

## Discord import: two-stage CLI with a neutral, reviewable manifest

**Superseded 2026-09-14** by "The Discord importer is dropped" above.

**Decision** (designed 2026-07-04, not yet implemented): the migration
tool is a standalone workspace CLI (`discord-import`, modeled on
`demo-seed`) with two stages: `export` reads a guild's structure via a
read-only **bot** the owner invites (channels, roles, permission
overwrites — no privileged intents) and writes a neutral, versioned,
human-editable `import-manifest.json`; `apply` replays that manifest
onto a **fresh** hub through existing public HTTP routes only.
Structure only in v1 — members, history, and emoji are reported as
skipped, never silently dropped.

**Why**: "do we have to rebuild everything?" is the first objection
every switching community raises, and structure is the cheap 90% of
the answer. The manifest between the stages gives the operator a
review/edit step, decouples the Discord-facing half from the
hub-facing half, and becomes an input format other sources (Matrix,
Slack, generators) can emit later.

**Alternatives considered**:

- **Single live Discord→hub pipe** — rejected: no review step, couples
  both APIs in one process, can't run the halves on different machines.
- **User-token scraping / data package** — rejected: user tokens
  violate Discord ToS; the personal data package doesn't contain
  server structure at all.
- **DiscordChatExporter output as primary input** — rejected:
  third-party, message-centric format; may become another manifest
  *producer* later.
- **Message history in v1** — rejected: imported messages have no
  author keypair (identity is a keypair, not an account), so history
  import is an attribution-design problem with 10× the surface.

**Tradeoff**: a fresh-hub-only, fail-forward apply means no
merge-into-existing and "wipe and re-run" as the recovery path.
Accepted for a v1 migration tool.

## Role categories are display-only; role color/icon ships with them

**Decision** (designed 2026-07-03, not yet implemented): roles gain
native grouping via a `role_categories` table plus a nullable
`roles.category_id`, and cosmetic identity (`color`, `icon` — emoji
only in v1) on both roles and categories. Categories carry **no
permissions** and render on exactly two surfaces: the hub-admin Roles
tab (grouped list) and the user profile card (badges sectioned under
category headers). The member sidebar is untouched — hoisting stays on
`display_separately`. Full design: [role-categories.md](role-categories.md).

**Why**: communities on centralized platforms fake this with
permissionless divider roles (`─── Staff ───`), polluting the
permission system, role pickers, and mention search. Native grouping
removes the hack without adding a second permission axis.

**Alternatives considered**:

- **Categories with permissions** (roles inherit from their category) —
  rejected: a second grouping axis competing with roles and the
  channel-overwrite cascade ([nested-channels-ux.md](nested-channels-ux.md) §3);
  the permission model keeps exactly one unit, the role.
- **Sectioning the member sidebar by category** — rejected for v1: the
  profile card is where flat role chips hurt most; re-sectioning every
  member list on day one of a cosmetic feature is disproportionate.
- **Icon image uploads** — rejected for v1 in favor of emoji: uploads
  need storage, quotas, and moderation for a decoration; the TEXT
  column upgrades to an asset-id scheme later if justified.

**Tradeoff**: display-only categories can't express "everyone in this
group of roles may…" — bulk permission tooling, if ever wanted, must
operate on roles, not categories. Accepted; that's the point.

## Web voice via a WebSocket Opus relay, not WebRTC

> **Superseded 2026-08-06** by "Voice transport v2: one WebTransport (QUIC)
> transport with per-packet E2E AEAD" (shipped 2026-08-07): the WS Opus relay
> and the desktop raw-UDP relay are both deleted.

**Decision** (shipped 2026-06-13): the browser client joins the same voice
channels as native clients by relaying Opus frames over a hub WebSocket
endpoint (`/voice/ws`), not over WebRTC. Native clients keep their UDP
path; the hub fan-out routes each relayed frame to both UDP (desktop,
Android) and WS (web) participants in one channel. The browser frames the
same Opus wire format as UDP, encoding/decoding with the `opusscript` WASM
codec. Hub handler is `hub/src/routes/ws/handlers/voice.rs` (Wavvon-server); the
client side is `VoiceWsSession` in `apps/web/src/platform/voice.ts`
(Wavvon-client). Full data flow in [voice.md](voice.md).

**Why**: the browser cannot open raw UDP sockets, so the existing transport
was a hard wall. The WS relay reuses what already exists — the hub's Opus
fan-out, the session-token auth, and the exact UDP wire format — adding
only a second sender registry (`voice_ws_senders`) and a socket handle to
`AppState`. It got browser voice working end-to-end against the live pipeline
with no new media stack on the hub.

**Alternatives considered**:

- **WebRTC (SFU on the hub)** — rejected for v1: it forces the hub to
  terminate ICE/DTLS-SRTP and run a real SFU, a large new subsystem, for
  no gain over relaying the Opus frames we already produce. WebRTC stays
  the right answer for a future P2P/lower-latency upgrade and is already
  the chosen path for screen-share v2 ([screen-share-webrtc.md](screen-share-webrtc.md)),
  but voice did not need it to ship.
- **Leave browser voice deferred (status quo)** — rejected: it was the
  largest remaining parity gap and produced the "join voice button + voice
  unavailable banner" contradiction the design review flagged.

**Tradeoff**: the WS relay carries audio through the hub's WebSocket layer
rather than a dedicated media transport, and the browser path has no
RNNoise/VAD denoise (the WASM codec and `ScriptProcessorNode` graph are the
v1 ceiling). Per-stream WS framing is heavier than UDP; acceptable because
the browser audience is smaller and latency-tolerant relative to native.

## Client apps consolidate into one monorepo; hub server stays separate

> **Status (2026-06-13): shipped.** The three client repos were merged into
> the Wavvon-client monorepo across five staged commits — `apps/desktop`,
> `apps/web`, `apps/android/android` plus shared `packages/core|ui|platform|i18n`.
> The decision below is preserved as written (future tense); the structure
> it describes is now live. See [architecture.md](architecture.md) for the
> current repository map.

**Decision**: the three client repos — Wavvon-desktop, Wavvon-web,
Wavvon-android — merge into a single client monorepo (`wavvon`) with
internal pnpm workspace packages (`packages/core`, `packages/ui`,
`packages/platform`, `packages/i18n`) for shared code and per-app
projects under `apps/*`. The Rust hub server (Wavvon-server) stays its
own repo. Full plan, staged migration, and CI/release/updater details in
[client-monorepo.md](client-monorepo.md).

**Why**: the clients already share code, but through three fragile edges.
A `file:` dep from desktop into Wavvon-web (`@wavvon/utils`,
`@wavvon/i18n`) pulled a **second copy of React** into the packaged
desktop build and crashed it, forcing a `dedupe` band-aid in the desktop
Vite config (desktop `7844c31`). The desktop release workflow checks out
**two repos** just to resolve i18n. The Android web fork reaches across
repos via a Vite alias (`@components` → `../wavvon-desktop/src/...`) that
only works with both repos checked out side by side. And the trigger:
invite-link parsing (`#invite=` / `?invite=`) would otherwise be written
2–3 times — the desktop has `parseHubInput()`, the web client has no URL
invite parser at all. A workspace makes the double-React class
structurally impossible (single hoisted React), collapses the dual
checkout to one, and lets a shared-code change plus all consuming clients
land in one commit. [browser-client.md](browser-client.md) already
flagged this refactor as deferred; this is it.

**Alternatives considered**:

- **Keep multi-repo + the cross-repo Vite alias / `file:` deps (status
  quo)** — rejected: it is the source of the double-React crash, the
  dual-checkout release, and the side-by-side-checkout requirement; every
  shared-code change is a multi-repo dance.
- **Standalone published `@wavvon/core` npm package (separate repo)** —
  rejected: the publish / version-bump / update-consumers cycle adds
  *more* friction than today, not less. An internal workspace package
  shares code with zero release machinery and lets a shared-code change
  and all its consumers ship in one commit.
- **Full monorepo including the Rust hub server** — rejected: the hub is
  a different deploy unit (server binary / Docker image with its own
  release cadence and its own CI), not an installed app. Co-locating it
  buys nothing and couples unrelated release pipelines.

**Tradeoff**: consolidating three public repos into one drops the org's
public repo count six → four, a minor negative against the stated
stars/visibility goal (mitigated by keeping the old repos archived but
visible, and by one well-documented clients repo being a stronger
newcomer entry point). The Wavvon-server Docker web-builder stage must
re-point its Wavvon-web checkout to the monorepo's `apps/web` — a
cross-repo coordination point called out in the migration. The TS
identity crypto stays byte-pinned to the hub's wire-format vectors; that
contract was already cross-repo and is unchanged (now one TS
implementation instead of three).

## Hubs may optionally self-serve the web client (operator sovereignty, not central hosting)

> **Refined 2026-08-25, not reversed** — see "Two web clients: one per hub, one
> per user" at the top. Hub-serving survives unchanged, including
> `WAVVON_WEB_CLIENT_DIR`, the version-matched Docker bake and the
> `window.__WAVVON_HOME_HUB__` default. What changes is *which build* it serves:
> the single-hub build, which has no hub list at all. The multi-hub client moves
> to one origin we host. The sovereignty argument below still holds — the invite
> link still points at the operator's own domain — but "keeping the multi-hub
> story consistent" turned out to cost the identity-per-origin problem, and that
> is what the split pays off.

**Decision**: a hub can serve the browser client from its own origin. Setting
`WAVVON_WEB_CLIENT_DIR` makes the hub serve a directory of built web-client
assets at `/` with SPA fallback; unset, the hub is API-only exactly as before.
The official Docker image bakes a version-matched web-client build in and sets
the var by default, so `docker compose up` yields a working client at the hub's
own URL. The served client defaults its first hub connection to its serving
origin (via an injected `window.__WAVVON_HOME_HUB__`) while keeping the
type-a-URL flow for adding other hubs.

**Why**: the highest-value growth lever for a small operator is "send a link, a
friend is in" — no app install, no typing a hub URL into a separate hosted page.
Serving the client from the hub's own origin delivers that and is also the most
federation-honest shape: each operator serves their own client from their own
domain. This is not a Wavvon-operated service — it reinforces operator
sovereignty rather than centralizing anything, and it does not phone home.
Requested by the first external hub operator (pilot, 2026-06-12).

**Alternatives considered**:

- **Compile-time embed (rust-embed) behind a toggle** — rejected: freezes a
  web-client build into every hub binary, bloats the binary for the
  proxy/hosted-client majority, and forces a hub recompile to ship a web-client
  fix.
- **Hosted client only (status quo) + documented nginx/Caddy sidecar** — kept as
  a documented option for advanced operators, but doesn't meet the zero-config
  bar the pilot operator asked for.
- **Runtime-dir only, no Docker baking** — leaves the dominant Docker path
  needing a manual mount; baking into the image is what makes it frictionless.

**Tradeoff**: the Docker image grows by the web-client bundle and the hub
release pipeline gains a cross-repo Wavvon-web checkout (same pattern the
desktop release uses for i18n). The served client is pinned to the web-client
release current at the hub release cut; the floor is that the served client
never requires API surface newer than the hub shipping it. API 404 semantics
are preserved by serving the SPA fallback only to `Accept: text/html`
navigations.

## Demo Hub removed — discovery is the entry point for new users

**Decision**: the "Try a demo hub" button and `DEMO_HUB_URL` constant are
removed from all clients. There is no Wavvon-operated demo hub. New users
find entry points through the discovery site; communities that want to be
newcomer-friendly can tag themselves accordingly there.

**Why**: a Wavvon-operated hub is a service relationship — the project
would run infrastructure, make uptime commitments, and own a community
space. That directly contradicts the "we publish software, not services"
posture. The code was always a single constant and one conditional button;
a dead code path with no operational backing is worse than no path at all.

**What we ruled out**:

- **A community-volunteer "official demo hub"** — possible, but gives one
  community a privileged label the project can't sustain or control. A
  "newcomer-friendly" tag in discovery is the right shape.
- **Keeping the constant as `null`** — the feature was already half-dead.
  Removing the code removes the implication that someone will fill it in.

---

## Missions, sparks, and cosmetic catalog removed — Wavvon operates no monetization infrastructure

**Decision**: the missions system (sponsor-funded spark rewards), spark
balance, cosmetic catalog, and entitlement blobs are removed entirely from
all clients and from Wavvon-discovery. `MISSIONS_ENABLED`,
`MISSIONS_SERVICE_URL`, `MissionsSection`, `CosmeticsSection`, and all
related discovery API routes are deleted. Wavvon ships software only; it
operates no monetization service. Sustainability is an open question
handled by donations and community support, without building a revenue
mechanism into the protocol.

**Why**: missions required the project to permanently run a central service
— handling sponsor relationships, anti-fraud, PoW on claims, entitlement
signing. That is infrastructure debt that grows with adoption and assumes
the project always operates it. More importantly, it puts a sponsor
relationship structurally inside the software, even when well-scoped. The
sovereignty pitch is cleaner and more honest without it: Wavvon publishes
software, anyone can run it, no part of the software phones home to a
project-operated service.

**What we ruled out**:

- **Keeping missions behind `MISSIONS_ENABLED = false`** — dead code with
  a constant implies future intent. If the intent is gone, so is the code.
- **Farm hosting as a Wavvon revenue line** — anyone can operate a farm;
  the project publishing farm software is not the same as the project
  running a farm for money. If someone at Wavvon wants to run a commercial
  farm later, that is an independent business decision, not something baked
  into the software design.
- **A "supporter flair" cosmetic tied to donations** — tying any cosmetic
  to money reintroduces missions complexity at a smaller scale. Donations
  remain a simple link with no in-software perks.

**What's still open**: how the project sustains itself long-term. Donations
are the current answer. Other approaches (grants, commercial support,
community funding) can be explored without adding any code to the protocol.

---

## Observability: operator-scoped infrastructure metrics only — no PII in spans or metrics

**Decision**: Wavvon ships two observability surfaces for hub operators:
a Prometheus-compatible `GET /metrics` endpoint (aggregate counters —
uptime, DB size, active connections, message throughput) and optional
OTLP trace export via `WAVVON_OTLP_ENDPOINT`. Both are **infrastructure
observability tools for the hub operator**, not user analytics. The
hard rule: **no personally-identifiable information may appear in any
span, metric label, or structured log field**. Permitted: HTTP
method/route, status code, query latency, error type, aggregate counts.
Forbidden: user IDs, pubkeys, display names, channel names, message
content, DM participants, social graph edges, or any value that
identifies a specific user, conversation, or relationship.

**Why**: the metrics endpoint and OTLP export are opt-in, operator-run
surfaces — the hub admin points them at their own Grafana, Jaeger, or
Prometheus instance. But "operator-only" is not a sufficient privacy
guarantee on its own, because operators differ in trust level depending
on the hub, and the data shape matters regardless of who receives it.
An attribute like `user_id=<pubkey>` or `channel=general` appearing in
a span means a leaked trace file or a compromised monitoring stack
becomes a surveillance artifact. Keeping spans strictly technical
eliminates that class of risk entirely, with no loss of operational
value — latency, error rates, and throughput do not require identity.

**What we ruled out**:

- **Per-user request tracing** (attaching `user_pubkey` to spans for
  debugging auth flows). Rejected: the debug value can be achieved in
  a dev environment with a local trace sink and a test account; shipping
  it in the production path permanently associates identity with traffic
  patterns in the operator's monitoring store.
- **Message-count metrics labelled by channel** (`wavvon_messages_total{channel="general"}`).
  Rejected: channel names are community content, not infrastructure. The
  existing aggregate `wavvon_messages_total` counter carries no label.
- **Opt-in "detailed mode"** that unlocks PII labels when the operator
  enables it. Rejected: any opt-in expands the surface and the rule
  becomes "PII is ok in some deployments," which is the wrong invariant
  to hold over time. The technical spans are sufficient; detailed mode
  offers no observability benefit that can't be met without identity.

**Tradeoff**: a stripped span for a failed auth request contains the
error type but not the pubkey that failed. Debugging an auth bug in
production requires correlating with server logs, not just the trace.
We accept that because structured logs are the right tool for
per-request debugging and traces are the right tool for latency
profiling — the two should stay separate. Nothing in this decision
prevents operators from adding a non-PII correlation ID (a random
request ID) to both.

---

## Hub admin panel removed — hub management moves to desktop client

> **Partly superseded.** The removal of the web panel stands. "Management
> belongs in the desktop client" does not: the shared UI lives in
> `packages/ui` with the web client as source of truth ("Shared UI
> components: hoist from web into packages/ui; desktop adapts"), so hub
> management is in every client. "Ownership is set at hub-creation time
> through the client wizard" ended 2026-08-28 with "A hub is self-hosted; no
> client creates one": no client wizard exists, and the hub's own first-run
> bootstrap seats the owner.

**Decision**: the web-based hub admin panel (`/admin/panel`) is removed
entirely. Hub management — banning users, managing roles, channels, and
reports — belongs in the desktop client, not a separate web UI. Hub ownership
is set at hub-creation time through the client wizard, so there is no
bootstrapping problem to solve.

**Why**: the hub panel duplicated what the desktop client already does or
should do. Adding a full Ed25519+TOTP web auth system to a panel that manages
things the client already handles is the wrong abstraction. One entry point for
hub management.

**What we ruled out**:

- **Web panel with static token auth** — already existed; removed for security.
- **Web panel with Ed25519+TOTP auth** — designed and built, then reverted
  because the underlying use case was wrong. Supersedes the entry below
  ("Admin panel auth: desktop-app signing + TOTP"); see
  [`admin-panel-auth.md`](admin-panel-auth.md) (now archived).

---

## Architecture: Farm → Server → Hub; standalone hub binary deprecated

> **Superseded 2026-08-08** by "The hub bundles PostgreSQL, and never touches
> one it did not create" (download one binary, run it, you have a hub) and
> 2026-08-28 by "A hub is self-hosted; no client creates one": the standalone
> hub binary is the primary deployment, and a farm is an optional server-side
> aggregate, not the canonical unit.

**Decision**: the canonical deployment unit is Farm (control plane, manages
multiple servers) → Server (compute node, runs hub processes) → Hub (community
space, the product users experience). A hub is never run directly — it is
always started and managed by a server agent connected to a farm. Standalone
`wavvon-hub` binary usage is deprecated.

**Why**: the original "hub = server" assumption no longer holds. The farm needs
to manage geographically distributed servers. A standalone hub creates a
separate bootstrapping and management problem that complicates both the client
wizard and the farm's control surface.

**What we ruled out**:

- **Standalone hub with web-panel bootstrap** — the original approach; removed.
- **Hub binary as a first-class deployment target** — superseded by the
  server-agent-managed model.

---

## OAuth account linking — rejected as an auth mechanism; deferred as a social badge

> **Partly superseded 2026-09-05** by "A hub may hold what you sign or
> encrypt, never what can reconstitute you": the "better path" below lists
> *their hub* as a place to keep the passphrase-encrypted recovery phrase.
> That is the identity vault, and it is rejected. The file and the user's own
> storage remain; the rejection of OAuth as auth stands.

**Decision**: OAuth login (Google, Steam, GitHub, etc.) will not be used as an
identity mechanism or recovery path in Wavvon.

**Why rejected for auth/recovery**: linking a Wavvon identity to a centralized
provider account means that if the provider bans the user, suspends the app, or
changes its API, the user loses Wavvon access too. This directly conflicts with
the "your hub can't take your identity" sovereignty pillar that justifies the
Ed25519 keypair model.

**Better path for the same UX problem** (the "I forgot my 24-word phrase" case):
encrypted-passphrase identity backup — the user picks a passphrase, the recovery
phrase is encrypted with it, and the result is stored wherever the user chooses
(their hub, a password manager, cloud storage). Gives the "login with passphrase"
feel without any third-party dependency. Design in
[`identity-recovery.md`](identity-recovery.md) — Part 1 (Backup / export).

**OAuth may still ship as**: a "verified badge" feature — "this Wavvon identity is
linked to my GitHub / Steam profile". That is metadata for social proof, not auth.
Tracked in [`future-features.md`](future-features.md).

**Alternative considered**: use OAuth only for first-time onboarding to smooth
key creation. Rejected: the keys the OAuth flow would create would still be tied
to the provider — losing the provider account loses the key. The recovery phrase
is a better first-time safety net and doesn't require any external account.

---

## Admin panel auth: desktop-app signing + TOTP, not a shared bearer token

> **Superseded** by "Hub admin panel removed — hub management moves to desktop
> client" directly above: the panel this auth protected was removed, and the
> built Ed25519+TOTP login was reverted.

**Decision**: the web admin surfaces (hub web panel, farm console) drop the
shared `web_admin_token` for a two-factor login tied to real identity. Factor
one is an Ed25519 challenge signed by the user's **desktop app** — the browser
shows a challenge, a `wavvon://sign-admin` deep link hands it to the Tauri app,
which confirms with a dialog and signs with the user's existing key
(`auth_creds.rs`), then POSTs the signature to the server's own
`/admin/auth/signed` endpoint (desktop→server, so no browser localhost listener
and no CORS). Factor two is RFC 6238 TOTP, secret stored server-side keyed by
canonical pubkey, with a QR enrollment on first login. A successful login mints
a short-lived, server-side, opaque cookie session (12h, instantly revocable) —
not a signed blob. The panel is **role-aware**: farm admin (`farms.admin_pubkey`)
gets the farm console, a hub admin (role with `admin` on that hub) gets that
hub's panel, multi-hub admins get a desktop-side picker. A signed, 8-hour
`admin_panel: true` farm token is the remote/headless fallback (still requires
TOTP). TOTP applies to the web panels only, never the desktop client. Full design
in [`admin-panel-auth.md`](admin-panel-auth.md).

**Alternatives considered**:

- **Keep the shared bearer `web_admin_token`** ([`hub-admin-panel.md`](hub-admin-panel.md)
  Feature 1). Rejected: a single secret with no identity behind it, no second
  factor, and no link to the role system; a leak grants full admin with nothing
  to revoke per-person. This entry supersedes that flow.
- **Sign in the browser** (import the key into the page / WebCrypto). Rejected:
  the private key must never enter the browser. Keeping the desktop app as the
  signer matches the rest of Wavvon's auth and behaves like a hardware key.
- **A browser localhost callback server** for the signature. Rejected: it
  reintroduces the CORS/preflight problem and an open local port. Routing the
  signature desktop→server over HTTPS avoids both — the browser only ever talks
  same-origin and polls for completion.
- **A farm-level `hub_admin_grants` table** to centralize who admins which hub.
  Rejected: hub-admin authority is community-axis and already lives in each hub's
  `user_roles`. A farm-side grant store would put a community decision on the
  hosting layer, violating the two-axis rule ([`home-hub.md`](home-hub.md)). Hub
  admin is managed per-hub; the multi-hub picker is client-side convenience.

**Tradeoff**: the flow needs the desktop app installed and adds a browser
poll-for-callback round trip, which is more moving parts than pasting a token.
We accept that because it buys real identity (the same key the user already
holds), a true second factor, instant per-person revocation, and reuse of the
existing role and `admin_pubkey` authorization — and the remote-token fallback
covers the headless case for operators without the desktop app on the box.

---

## Custom themes: CSS design tokens, not CSS injection; personal-axis, file-portable

**Decision**: user-created skins expose a curated set of CSS custom properties
(surfaces, text, accent, status, borders, effects, shadows, one radius scale knob)
as a JSON `.wavvonskin` file with a `base` fallback theme and a `tokens` override
map. The active skin is applied via `element.style.setProperty()` on
`document.documentElement`; a `[data-theme="custom"]` block in `styles.css` holds
the base fallback. The skin is stored in `~/.wavvon/appearance.json` (desktop/android)
or `localStorage` (web) using the same `#[serde(default)]` pattern as `voice.json`.
The existing four-theme picker gains a fifth "Custom" card that shows the skin name
and three swatches when a skin is active. Full design in
[`custom-themes.md`](custom-themes.md).

**Alternatives considered**:

- **Arbitrary CSS injection** (a raw textarea the user types CSS into). Rejected:
  a shared `.wavvonskin` file becomes an attack vector (`url()` for external
  fetches, `;`/`}` to break out of declarations, `expression()` in older engines).
  Even locally, an accidental layout breakage is unrecoverable without a "reset all."
  A validated token allowlist is the correct blast radius.
- **Full CSS custom property surface** (every `--r-*`, `--space-*`, `--text-*` token
  exposed). Rejected: spacing and type-scale tokens are load-bearing for layout and
  are not theme-specific — the built-in themes don't touch them. Exposing them means
  a skin can overflow text, collapse panels, or break grid math. Only the tokens the
  built-in themes actually override are skinnable.
- **Theme stored entirely in the profile file** (alongside the theme selection today).
  Rejected: the profile is the identity/hub-membership document, not a settings bag.
  The `voice.json` sidecar pattern is the established precedent for audio settings;
  `appearance.json` follows the same shape and will migrate cleanly into the personal
  prefs blob when home hubs land.
- **Hub-level themes as the first skin feature.** Rejected for v1: community-axis
  operator branding is a separate design problem — it requires hub DB storage,
  federation of the token blob, operator permissions, and a "user opt-out" story.
  Personal skins have none of those dependencies and deliver user value sooner.

**Tradeoff**: the `base` + sparse overrides model means a skin file is tiny and
forward-compatible (new tokens just inherit from `base`), but it means a skin and its
base theme are coupled — if the base theme's values change in a future release, the
skin's unset tokens change with them. We accept that because the alternative
(snapshotting all token values into every skin file) makes files verbose, breaks when
token names change, and loses the benefit of upstream theme improvements. The skin
author sets only what they want to differ; the theme maintainer owns the rest.

---

## Database abstraction: trait-based store crate split, not inline raw SQLx

> **Superseded 2026-10-04**: the `store` crate was deleted (Wavvon-server#88) because nothing had ever called it; the hub holds a `PgPool` directly. See [store-trait-design.md](store-trait-design.md).

**Decision**: the hub's data layer will move from a bare `sqlx::SqlitePool` embedded directly in `AppState` and raw `sqlx::query*` calls scattered across every route handler, to a set of domain-split traits (`AuthStore`, `UserStore`, `ChannelStore`, `MessageStore`, `RoleStore`, `InviteStore`, `ModerationStore`, `SettingsStore`, and more) collected into a `HubStore` super-trait, implemented by `wavvon-store-sqlite` (the current code, moved) and eventually `wavvon-store-postgres` (community contribution). `AppState.db: SqlitePool` becomes `AppState.store: Arc<dyn HubStore>`. A `StoreError` enum (`NotFound`, `Conflict`, `PermissionDenied`, `Internal`) replaces per-route ad-hoc `.map_err()` and `"UNIQUE"` string-sniffing. `#[async_trait]` is the dispatch mechanism. Transaction scope is managed by a `with_transaction<F, T>` closure. Migration contract: each backend owns its schema via a `Migrate` trait; the hub calls `store.run_migrations()` on startup. Full design in [`store-trait-design.md`](store-trait-design.md).

**Alternatives considered**:

- **Keep the current raw-SQLx approach indefinitely.** Rejected: it makes every handler a database-backend coupling point. Swapping the database means touching every route file, and error normalization requires ad-hoc per-handler decisions. The current design accidentally bakes SQLite's FTS5 and UNIQUE-conflict message text into the application layer.
- **One God trait `HubStore` with all methods.** Rejected: a single 100-method trait is unimplementable in pieces — the compiler demands all methods at once, so a backend author can't work domain by domain. Domain-split traits with a blanket super-trait impl give a seam per domain.
- **An explicit `Transaction<'conn>` object** (begin/commit/rollback). Rejected: the lifetime of a SQLite transaction handle (`&mut Connection`) differs from Postgres's pooled `Transaction<'c>`, so abstracting it leaks backend types. The closure form (`with_transaction<F, T>`) keeps the transaction type private to each backend.
- **Feature-flag the backend at compile time** (one `Cargo.toml` feature, conditional impls). Rejected: forces recompilation to switch backends and cannot support runtime selection (an operator editing `hub.toml` without recompiling). `Arc<dyn HubStore>` supports runtime selection by `database_url` prefix.
- **Move to `sea-orm` or `diesel` with their own abstraction layers.** Rejected: both introduce significant LoC overhead and ORM conventions that fight the existing `sqlx` query patterns. The trait layer is thinner and lets each backend stay idiomatic to its own engine.

**Tradeoff**: `Arc<dyn HubStore>` with `#[async_trait]` adds one heap allocation (a boxed `Pin<Box<dyn Future>>`) per database call — negligible against any real IO round-trip. The `with_transaction` closure pattern is awkward when callers need to branch on intermediate results inside a transaction; those flows must be written as linear closures. Both costs are accepted: allocation is noise; transaction shape discipline is necessary regardless of the abstraction.

**Status**: shipped (2026-06-27). The `store` crate implements all `HubStore` sub-traits with a PostgreSQL backend. The `wavvon-store-sqlite` intermediate step was skipped; PostgreSQL landed directly as the canonical backend. SQLite was removed from the workspace entirely.

---

Older entries (everything from "Discovery v2" back to the founding
"No proof-of-work yet" entry) are relocated verbatim to
[decisions-archive.md](decisions-archive.md).
