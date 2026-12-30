# Identity recovery: the flow, what hubs store, friends

> **Status (2026-12-21): decided, the user's direction (decisions.md, "Identity
> control: a stable id, one master device, recovery by guardians"); built in
> the hub, the clients' last pieces landing.** Companion to [identity-recovery-guardians.md](identity-recovery-guardians.md),
> which holds the rules, the five guardian kinds, the policy and the
> single-hub refusal. The model is in [identity-control.md](identity-control.md).

## 1. Recovering

A recovery runs at **one home hub, the one the user goes to** (the "running
hub"). Any home hub in the policy can be it, and its single vouch suffices. The
other home hubs are kept informed so that the user's devices hear of it wherever
they are connected and a cancel sent anywhere stops it.

1. **Find the identity.** On a new device (or on a surviving slave), "Recover
   an identity". The home hub address comes from the user's memory or from the
   backup file; any of the user's home hubs will do. The identity is found by
   the backup file, the phrase (the hub looks the policy up by phrase public
   key), a discoverable passkey, or a recovery link a friend sends. The
   passkey is found on the hub's own page, like its registration: the device
   starts a lookup with no session (`POST /recovery/passkey/lookups`), the page
   runs a ceremony with no credential list, and the hub answers the identities
   that registered that credential there, each only if the assertion verifies
   under the key it registered. A wrong passkey leaves the lookup open for
   another try; starting one is rate-limited like a sign-in. Found this way,
   the passkey is used twice: once to find the identity, once as the proof
   (step 4), because the request it proves can only be written once the
   identity is known. A user who knows their identity id can type it instead:
   the lookup is skipped and the passkey is used once, as the proof. Both ways
   are offered. The home hubs are the ones the user chose in
   the setup; nothing designates one automatically.
2. **Open the request.** The device generates a controller key C', a subkey and
   a device DM key, and signs `RecoveryRequest {identity_id, request_id,
   running_hub, based_on_seq, policy_hash, home_hubs_hash, new_controller,
   new_subkey, device_label, opened_at}` (tag `wavvon/recovery-request/v2\0`)
   with C', and posts it to the running hub.
3. **Announce before anything else.** The running hub forwards the request to
   every other home hub in the policy (`POST /federation/recovery/{id}/request`)
   **before** it starts its clock, and retries until each has it or is
   unreachable. Every home hub that holds the request sends
   `identity_recovery_requested` to every session of the identity and a push to
   every device with a push subscription. The master shows **Cancel**; a slave
   shows the request and who can cancel it.
4. **Proofs**, all at the running hub. The phrase is typed on the recovering
   device and signs there; it never leaves it. The TOTP code goes to the running
   hub, which holds the secret like every home hub, signed by the new controller
   key, so nobody else can use up its five tries. The passkey ceremony runs on
   the running hub's page, with the credential registered there. Friends are
   asked (§3). An admin factor is decided at its own hub, which signs the
   attestation and sends it to the running hub. The running hub forwards every
   proof it accepts to the other home hubs, so they all know how far it got.
5. **The wait.** The running hub starts its clock when it has forwarded the
   request. When K factors are proven (all of them when the head or the policy
   changed since, §4), the wait has elapsed and no cancel has reached it, it signs
   `RecoveryVouch {request_hash, factor_ids, opened_at, vouched_at}` with its hub
   key.
6. **Completion.** With that vouch, the recovering device signs the recovery
   `ControlRecord` ([identity-control.md](identity-control.md) §4) with the
   request, proofs and vouch as evidence, and posts it to every home hub. Each
   checks it, makes it the head, forwards it, voids every other open request
   for the identity, and ends every old session.
7. **Afterwards** the new master shows the yellow "you just recovered" warning
   ([identity-control-ux.md](identity-control-ux.md) §4). Nothing is changed
   for the user.

**Cancel, from any home hub.** The master signs `RecoveryCancel {identity_id,
request_hash, cancelled_at}` (tag `wavvon/recovery-cancel/v1\0`) and posts it
to every home hub it reaches; each forwards it to the others, the running hub
included. A running hub that holds a cancel never vouches for that request.
A new control record or policy does not stop a request: it goes on, and then
needs every guardian (§4). The master is
shown which factors had been proven, so the user can replace them; nothing is
replaced automatically.

**When every guardian is proven, nobody can cancel** (answered 2026-12-18:
the escape from a stolen, unlocked master), as long as the policy has **two or
more guardians and no single home hub could prove them all** (2026-12-29).
Otherwise the master can cancel for the whole wait: with one guardian every
recovery would lock, and whoever runs the hub could take the identity with
nobody able to stop it. As soon as the running hub holds
valid proofs for **every** factor in the policy, the request is **locked**: it
refuses a `RecoveryCancel` for it, and the forwarded proofs lock it on every
other home hub too, which then refuse any cancel, new policy, new home hub list
or transfer for the identity until the request completes or expires. A chain
presented at sign-in is held to the same rule as one posted to the control
route. The wait still runs and every device is still told;
the master's banner says "This recovery used all your guardians and cannot be
cancelled." A cancel that reached the running hub before the last proof wins.

**Two requests at different hubs.** Each runs on its own. **The first to
complete wins**: its recovery record becomes the head, and the other request,
whose `based_on_seq` is now stale, is voided everywhere. If two records extend
the same record (both completed before either heard of the other), every hub and
peer keeps the one with the **lower record hash** and drops the other, so the
choice is the same everywhere and no fork is shown; the losing device is told
to start again. Between a recovery and a transfer the recovery wins, whatever
their hashes and however long the transfer's branch grew.

**Starting over on the same device.** A recovering device that starts again,
with the guardians from before a change for example, signs the new request with
the same controller key. Every hub then keeps only the newest open request of
that key and voids the older ones, so one device never shows as several
recoveries. A request that already proved every guardian stays.

**Limits.** At most 3 open requests per policy and starting record that have
passed at least one proof, so requests under another policy never take the
place of these; requests from before a change (§4) are not counted at all: a request with no proof yet holds no place, so a stranger cannot
fill the cap, and its first proof is refused (409, a definitive answer, not
429) while 3 proven ones are open (decided 2026-12-21). Opening a request
costs what a sign-in costs (the per-IP limiter), and so does posting one to
a home hub's federation route, which anyone can do by naming another home
hub as the running hub. A request with no proof still notifies the owner:
someone is trying to take the identity (the user, 2026-12-21). A request expires 14 days after its wait has ended
(answered 2026-12-18).

## 2. What the hub stores

`recovery_policies` (the signed policy), `recovery_friend_guardians
(identity_id, factor_id, friend_id, salt)` (readable only by the identity's own
sessions and used to notify friends), `recovery_totp (identity_id, factor_id,
secret, last_step)`, `recovery_passkeys` (this hub's credential of each passkey
factor), `recovery_requests` (with `running_hub`, `locked`), `recovery_proofs`,
`recovery_vouches`, `recovery_cancels`. Every home hub holds all of it. The
master writes the policy and the friend table to every home hub, as for every
personal record ([home-hub.md](home-hub.md)); the TOTP secret is copied hub to
hub ([identity-recovery-guardians.md](identity-recovery-guardians.md) §2);
requests, proofs, cancels and locks are
forwarded hub to hub as above. A proof or cancel a home hub could not hand over
waits in `recovery_outbox`, one row per target hub, and is sent again by the
recovery worker, waiting twice as long each time up to six hours, until that
hub takes it, refuses it for good, or the request could no longer be open: a
hub that was down when the master cancelled still learns of it.

**A hub dropped from the home hubs forgets, after the way back (§4) ends.** A
home hub list that no longer names a hub, received by that hub, makes it stop
serving the identity's policy at once; from then on the old policy, which names
it, is refused there. For 30 days it keeps what a recovery from the earlier
policy needs, then deletes everything it holds for the identity's recovery:
policy, friend table, TOTP secret, passkeys, phrase keys, requests with their
proofs and vouches, and what it still owed others. Leaving the hub, a kick and
a ban follow the same rule. Every hub still
listed hands the new list to each hub it drops through the same outbox, so a
hub that was down when the master removed it forgets when it answers again;
duplicates are refused as stale (`409`) and dropped.

**The rule, extended.** "A hub may hold what you sign or encrypt, never what can
reconstitute you" (decisions.md) gains a clause: **a hub may hold one of your
factors, never a threshold of them unless you chose it.** Every home hub holds the TOTP secret, so
every admin of a home hub knows that factor. The user may choose a policy in
which one home hub reaches K by itself; that is the exception, it is their
decision, and they are warned with the hub's name
([identity-recovery-guardians.md](identity-recovery-guardians.md) §4). No key that signs for the identity is ever on a hub:
recovery makes a new controller key on the user's device; it does not restore
an old one, which is why this is not the rejected vault
([identity-vault.md](identity-vault.md)).

## 3. How a friend's approval travels

1. The running hub looks the friend's home hubs up (their `HomeHubList`) and
   sends `POST /federation/recovery-approval-request` with the request id and
   where to fetch it.
2. The friend's home hub sends `recovery_approval_requested` and a push to the
   friend's devices. Any of the friend's devices can answer, slaves included.
   It keeps the request (the newest 20 per member, for as long as one can stay
   open) and sends it again on every connection, so a friend whose app was
   closed still hears of it. The running hub tries again a home hub that does
   not answer while the request is open.
3. The friend's app fetches the request from the running hub and shows who,
   which new device, which hub, and when, with the advice to check with the
   person by another channel first.
4. On approve it signs `GuardianApproval {identity_id, request_hash, factor_id,
   salt, approved_at}` (tag `wavvon/guardian-approval/v1\0`) with a device
   subkey, attaches its cert and control head, and posts it to the running hub,
   which forwards it like every proof. Decline is a plain message; it counts for
   nothing.

## 4. The way back after a change

A transfer, a new policy and a new home hub list do not close the door on the
person who holds the guardians. A home hub keeps what a recovery needed **before** the
change for **30 days**: the policy, the home hub list, the friend table and the
factors it holds. The same happens when the membership ends (leave, kick, ban).

- `GET /identity/{id}/recovery/earlier` lists the policies a recovery can still
  start from, with the control sequence each extends and when it ends. The
  phrase lookup finds them too.
- A recovery from there must prove **every** guardian of that policy, not K, and
  the controller key made since cannot cancel it, before or after the last proof.
  A policy that does not lock (§1) is the exception here too: with one guardian,
  or guardians one hub could all prove, the current master can cancel.
  The master's devices are told of it all the same.
- A request opened before the change goes on under the same terms, and keeps
  them even if the earlier settings are saved again. One opened
  within the 30 days runs to its own end even if they pass meanwhile.
- When it completes, its record extends the earlier one and wins over what came
  after ([identity-control.md](identity-control.md) §6). The hub puts back the
  policy, the friends and the home hub list the recovery carries, and ends the
  sessions of the branch that lost. A hub where the membership has ended takes
  the chain only: it does not become a home hub again.
- A recovery closes the way back at the record it extended: a second one from
  the same record would only race it by hash.

A recovery that proves every guardian of a policy that locks is also taken by a
home hub that had already recorded a cancel for it: the last proof and the cancel may have reached
different hubs first, and the outcome must be the same on all of them.

The way back starts at a record that carries the guardians. A controller key
lost **before** any guardians were saved has no recovery to fall back on: two
transfers from one record stay an identity conflict.

Someone who still has the master device and changed the guardians on purpose
loses nothing: whoever holds every one of the old guardians could already
recover the day before. If one of the old guardians opens a request, it stays
visible until it ends and cannot be cancelled, but it goes nowhere without all
the others, and the master can go on making changes meanwhile.
