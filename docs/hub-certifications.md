# Hub Certifications

**Status**: SHIPPED (`cert_issuances`, the issuance sweep
in `crates/hub/src/cert_worker.rs`, `GET /identity/{pubkey}/certs`, the
`cert_mode` admission gate, achievement badges). The `GET /certs/revocations`
poll target, its poller and the `user_certs` portfolio were removed on
2026-12-03 (Wavvon-server#485): nothing wrote `user_certs`, and the live pull
from the issuer already drops revoked certs. §11 — relay
across the hubs of one farm — is built too (2026-08-29). §9 below is the
plan; where the code differs, the code is right (notes inline, 2026-11-02).
Anti-spam **Layer 2** — the
reputation layer that sits on top of the proof-of-work layer
([future-features.md](future-features.md) "Anti-spam"). Layer 1 (PoW)
has primitives in `identity/src/pow.rs` (Wavvon-server) and is enforced
through the lobby ([lobby-survey.md](lobby-survey.md)).

A **certification** is a signed statement by a hub about a user:
*"this user has been a member in good standing since date Y."* Anyone
can verify it against the issuing hub's published pubkey. Users collect
certs from the hubs they belong to — a **reputation portfolio** — and
present them to new hubs, which can require a cert from a trusted hub
before letting a fresh key in. This is the cross-hub answer to "you're
new everywhere even though you're trusted somewhere."

## Certifications vs. badges — one primitive, two subjects

Wavvon has exactly one portable-attestation primitive: an Ed25519
signature over a canonical JSON payload, verified locally against a
published pubkey. It already has two subjects:

| | **Badge** ([server-tags.md](server-tags.md)) | **Certification** (this doc) |
|---|---|---|
| Issuer | A hub | A hub |
| Subject | **Another hub** | **A user** |
| Claim | "I vouch for that hub" | "this user is a member in good standing since Y" |
| Signer key | Hub identity key (`hub_identity.json`) | Same hub identity key |
| `subject_kind` | `"hub"` | `"user"` |
| Carried by | Subject hub, served on its `/info` | The user, in their identity portfolio |
| Verified by | Anyone, against issuer `/info` pubkey | Anyone, against issuer `/info` pubkey |

server-tags.md established the shared signer for the hub-subject case
and explicitly deferred the user-subject case to "the
future-features.md anti-spam Layer 2." This doc is that case. The two
must not be conflated: a badge says "hub A trusts hub B"; a cert says
"hub A has hosted user U well." They share the hub identity key and
nothing else.

> Planned as a shared signer in `hub/src/federation/` with a
> `subject_kind: "hub" | "user"` discriminant. As built, `subject_kind`
> exists only on the cert payload in `crates/hub/src/routes/certs.rs`
> (always `"user"`); badges sign through their own code.

## 1 — Certification shape

The issuing hub signs, with its **hub identity key** (the same key that
signs directory listings, federation payloads, and badges):

```
CertPayload {
  subject_kind:   "user",                // discriminates from badges
  issuer_pubkey:  Ed25519PublicKey,      // hex, the hub's identity key
  issuer_url:     String,                // the hub's URL (convenience)
  subject_pubkey: Ed25519PublicKey,      // hex, the user's MASTER pubkey
  member_since:   u64,                   // unix seconds, first-joined date
  standing:       "good" | "revoked",    // statement of standing
  pow_level:      Option<u8>,            // highest PoW level the hub verified
  issued_at:      u64,                   // unix seconds
  expires_at:     u64,                   // unix seconds (never null — see §7)
  capabilities:   Vec<String>,           // optional hints, e.g. ["voice","verified-human"]
}

Certification {
  payload:   CertPayload,
  signature: Ed25519Signature,           // issuer hub sig over canonical(payload)
}
```

Key points:

- **`subject_pubkey` is the user's master pubkey, not a device
  subkey.** A cert is about the *identity*, so it must survive device
  rotation. This is the master+subkey model
  ([multi-device.md](multi-device.md)): subkeys come and go, the master
  is the durable identity. Legacy single-key identities use their one
  key as `subject_pubkey` — it is their "subkey 0" and also their
  master, so the cert is valid before and after migration with no
  re-issue.
- **`member_since` is the standing claim's anchor.** The hub is
  asserting continuous membership in good standing since that date.
  Account age alone is weak ([future-features.md](future-features.md)),
  but age *attested by a hub that observed the behaviour* is meaningful.
- **`pow_level` is the portable-PoW vehicle** (§8). It records the
  highest level this hub verified for the user, so a new hub can trust
  that level without recomputation.
- **`capabilities` are advisory hints**, never authority. A receiving
  hub MAY read them (e.g. "this user passed a human-challenge here") but
  must never treat them as a grant. Same posture as a game manifest's
  requested capabilities ([decisions.md](decisions.md) gaming) — request
  vs. grant.
- The signature is over the **canonical (deterministic) serialisation**
  of the payload — the same convention as the directory listing
  signature, the badge signature, and farm session tokens. One signing
  shape across the whole protocol.

## 2 — Issuance — when a hub issues a cert

**Default: automatic on a standing threshold, admin-tunable.** A hub
issues (and renews) a cert for a member when **all** hold:

1. The member has existed for at least `cert_standing_days` (hub
   setting, default 30; the settings API also spells it
   `cert_min_age_days`).
2. The member is not banned, not muted, `approval_status = 'approved'`,
   and `standing = 'good'`.
3. The member has logged in at least once since issuance window opened
   (avoids certifying abandoned keys).

Issuance is a periodic sweep (a cheap job alongside the existing
DM-worker pattern) plus an on-demand mint when a member asks via the
client. An admin can also **manually issue** a cert to any member
ahead of the age threshold (e.g. a known person), and can set the
hub's auto-issue policy off entirely for invite-only communities that
prefer to vouch by hand.

Why auto-with-threshold rather than the alternatives:

- **Manual-only** is too much admin toil for the common case and means
  most legitimate members never get a cert, so the portfolio stays
  empty and the feature does nothing.
- **PoW-level-triggered only** conflates two different signals — PoW
  proves CPU was burned, a cert proves a *hub observed behaviour over
  time*. We carry PoW level *inside* the cert (§8) rather than gating
  issuance on it. A hub can still set `cert_min_pow_level` if it wants
  to refuse certifying low-PoW members, but that is opt-in.
- **Auto on N days of good standing** is the right default: it is the
  exact claim the cert makes, it needs zero admin attention, and a hub
  that wants tighter control turns auto-issue off and issues by hand.

The hub-side trigger reuses the same standing data moderation already
maintains (bans, mutes, approval status) — no new behaviour tracking is
invented.

## 3 — Storage

Two sides, mirroring the badge model's "issuer records, subject
carries."

**On the user side — the home hub list** (not client-only
`identity.json`). Certs are personal-axis identity-bearing state, the
same category as subkey certs and revocations
([home-hub.md](home-hub.md) device registry). They live in the home hub
list so that:

- every paired device sees the same portfolio (multi-device);
- the portfolio survives a device wipe (it is not trapped in one
  device's `identity.json`);
- it is served with the same write-to-all / read-from-any replication
  the home hub list already provides.

Unlike subkey certs, a hub certification is signed by the **issuing
hub's** key, not the user's master. The home hub stores it as an opaque
verifiable blob; it cannot forge one (it lacks the issuer's key) and a
consumer verifies against the issuer, not the home hub. The client also
keeps a local cache in `identity.json` for offline presentation and
fast auth, but the home hub list is canonical.

**On the issuing hub side — a `cert_issuances` row.** The hub records
what it issued so it can renew, expire, and revoke: `(subject_pubkey,
issued_at, expires_at, standing, signature)`. This is community-axis
state about that hub's own members — it stays on the community hub,
never on the user's home hub list. (Two-axis rule: the *issuance record*
is about the hub-member relationship; the *cert blob* the user holds is
about the user. The blob goes to the home hub list; the issuance ledger
stays on the issuer.)

## 4 — Presentation

**Both push-at-auth and pull-by-pubkey**, so a receiving hub can use
whichever fits:

- **In the auth payload.** When a hub advertises a cert requirement
  (via `/info`, §6), the client includes the relevant certs in the
  `/auth/verify` body as a `certifications: Certification[]` array. This
  is the low-latency path — the hub already has what it needs to admit
  the user in one round-trip, no callback.
- **Pull by pubkey.** A receiving hub (or anyone) can fetch a user's
  portfolio from any hub in the user's home hub list at
  `GET /identity/:master_pubkey/certs`. This is how a hub that wants to
  *re-check* a cert, or that received a thin auth payload, gets the full
  set.

The client decides *which* certs to present: it sends the ones that
satisfy the target hub's advertised requirement, not the whole
portfolio, to avoid leaking the user's full membership list to every
hub they join. (Presenting a cert reveals "I am a good-standing member
of hub X" — a privacy cost the user opts into per-join by virtue of what
the target requires.)

## 5 — Verification

A receiving hub verifies a presented cert by:

1. **Signature** — verify `signature` over `canonical(payload)` against
   `payload.issuer_pubkey`. This proves the cert is authentic without
   contacting the issuer.
2. **Issuer identity** — confirm `issuer_pubkey` actually belongs to a
   hub at `issuer_url` by checking it against the issuer's `GET /info`
   `hub_pubkey` field. **Cached, not live per-auth**: the hub keeps a
   short-TTL cache (e.g. 6 h) of `issuer_url → hub_pubkey` so a flood of
   joins doesn't hammer the issuer. A cache miss does one live `/info`
   fetch. The signature is the real authority; the `/info` check only
   binds pubkey↔URL for display and trust-list matching (§6).
3. **Subject binding** — confirm `subject_pubkey` equals the master
   pubkey the user is authenticating as (from the subkey cert in the
   auth handshake, [multi-device.md](multi-device.md)). A cert cannot be
   lifted onto another identity.
4. **Expiry** — reject if `now > expires_at`. Certs always expire (§7).
5. **Standing** — reject if `payload.standing != "good"`.
6. **Trust** — confirm the issuer is on the hub's configured trust list
   or satisfies a property rule (§6). A valid cert from a hub the
   receiver doesn't trust is informational, not admitting.

The client ships with **no built-in trust roots** — there is no
Wavvon-blessed certifier, same stance as badges. Trust is entirely the
receiving hub admin's configuration.

## 6 — Hub requirements — how an admin configures "require a cert"

A new hub-admission gate, expressed in `hub_settings` and advertised on
`/info` so the client knows what to present before authenticating. Two
rule shapes, combinable:

- **Trusted-issuer list** — `cert_trusted_issuers`: a JSON array of
  issuer pubkey strings. "Admit if the user presents a valid cert from
  any of these hubs." This is the explicit, sovereign choice — the admin
  names hubs they trust. It read `{ pubkey, url, label }` here until
  2026-08-22, which was true of one reader and of no writer; see §11.
- **Property rule** — `cert_require`: a small predicate such as
  `{ min_pow_level: 15 }` or `{ min_member_since_days: 90 }`. "Admit if
  the user presents *any* valid cert (from any issuer) whose `pow_level
  ≥ 15`" or whose `member_since` is at least 90 days ago. This lets a
  hub accept reputation it can't enumerate by name.

The two combine with an admin-chosen mode (`cert_mode`): `none` (the
default), `any` (satisfy either rule), or `trusted` (must satisfy the
trusted-issuer list). (Planned as `off`/`any`/`all`.) The gate composes with the existing
`min_security_level` lobby: a hub can require *both* a cert *and* a PoW
level, or accept a cert's carried `pow_level` in lieu of local
computation (§8).

There is deliberately **no global "PoW level ≥ 15 from any trusted hub
network-wide" property** — that is web-of-trust, which we reject (§10).
A property rule is satisfied by *any* validly-signed cert; the admin who
wants issuer restriction uses the trusted-issuer list. Composing
"property rule" + "trusted-issuer list" gives "PoW ≥ 15 from a hub I
named" without any global trust graph.

`/info` advertises the requirement as
`cert_requirement: { mode, trusted_issuers: [{pubkey,url,label}],
require: {...} } | null` so the client can pre-select which certs to
present and can show the user "this hub needs a cert from X" before they
try to join.

## 7 — Revocation

Certs **always carry an expiry** (`expires_at`, never null), default 90
days, renewed automatically by the issuing hub's sweep while the member
stays in good standing. Expiry is the primary revocation tool — the same
posture as badges and farm tokens: a signed blob can't be un-signed, so
short-lived-and-renewed beats a global revocation registry.

For *early* retraction (a member who turned bad before their cert
expires), two paths, both honoured, neither requiring global
coordination:

1. **Re-issue with `standing: "revoked"`.** The hub mints a new cert
   for the same `subject_pubkey` with `standing = "revoked"` and a fresh
   `issued_at`. A careful verifier that pulls the user's portfolio sees
   the newer revoked cert (higher `issued_at` for the same issuer wins)
   and rejects. This works on the *pull* path.
2. **Issuer revoke-check endpoint** — `GET /certs/revocations` on the
   issuing hub, listing revoked `(subject_pubkey, issued_at)` pairs a
   careful receiving hub MAY poll, with a short TTL cache. Same opt-in
   shape as the badge `/federation/badge-revocations` endpoint. This
   closes the *push-at-auth* gap, where the user simply wouldn't present
   a revoked cert.

v1 planned to rely on **expiry + re-issue-as-revoked on pull** and defer
the poll. Both shipped anyway, and the poll was removed again on
2026-12-03 (Wavvon-server#485): it synced stored copies in `user_certs`,
which nothing ever wrote. What closes the push-at-auth gap is the live pull
(#477): a presented cert admits only after the issuer's
`GET /identity/{pubkey}/certs` still serves it, and a revoked issuance
(a `revoked_at` column on `cert_issuances`) is no longer served.

## 8 — Cross-hub portable PoW credit

This is the concrete payoff that
[lobby-survey.md](lobby-survey.md) and
[decisions.md](decisions.md) ("Hub-issued partial-PoW credit
transferable across hubs" — rejected for the lobby, folded into here)
deferred to this design.

PoW is expensive by design — level 23 is ~30 min of CPU. Re-computing it
for every hub a user joins is hostile to legitimate users while barely
slowing a bot farm (which automates joins anyway). A certification
carries the issuer's *verified* `pow_level`, letting a new hub trust
that work without re-running it:

1. User computes PoW once and reaches, say, level 20 on hub A. Hub A
   verifies the proof (one hash check) and records `pow_level: 20` in
   the cert it issues.
2. User joins hub B, which has `cert_require: { min_pow_level: 15 }` and
   trusts hub A (or accepts the property rule). The client presents hub
   A's cert.
3. Hub B verifies the cert (signature + issuer + subject + expiry),
   reads `pow_level: 20 ≥ 15`, and admits the user **without** issuing
   any PoW work or sending them to the lobby.

This is *credit*, not *transfer* — hub B trusts hub A's assertion
because hub B's admin chose to (trusted-issuer list) or chose to accept
any signed assertion of that level (property rule). A hub that doesn't
trust anyone simply leaves `cert_require` unset and computes PoW locally
as before. No global PoW ledger, no coordination — the trust decision is
local to hub B, exactly as the sovereignty pillar demands.

Note the asymmetry the cert makes safe: a bot *could* burn PoW once and
get a level-20 cert, but to get a *good-standing* cert it must also
survive `cert_standing_days` of not-being-banned on a real hub — the
behavioural cost PoW alone can't impose. The two layers compose: PoW
gates the cheap-key flood, the standing claim gates the patient-bot
case.

## 9 — Data model & route changes (all Wavvon-server unless noted)

> **As built (2026-11-02)** — routes in `crates/hub/src/server.rs`:
> `GET /admin/certs`, `POST`/`DELETE /admin/certs/{pubkey}` (issue /
> revoke), `POST /admin/certs/{pubkey}/badge`,
> `GET`/`PATCH /admin/settings/certs`, `GET /identity/{pubkey}/certs`.
> There is no `GET /certs/me`, no `PUT /identity/{pubkey}/certs`, no
> `user_certs` portfolio and no `cert_revocations` table (see §7). Paths below read `crates/hub/src/…`
> for `hub/src/…`. The plan follows.

**Shared signer** (`hub/src/federation/`):
- Extend the badge signer with the `subject_kind: "user"` arm and the
  `CertPayload` shape. One canonical-serialisation + sign + verify path
  for both subjects.

**Issuing hub DB** (`hub/src/db/migrations.rs`):
- New `cert_issuances` table: `subject_pubkey`, `issued_at`,
  `expires_at`, `standing`, `pow_level`, `signature`. Indexed on
  `subject_pubkey`. The issuer's ledger of what it signed.
- New `cert_revocations` table (for the deferred revoke-check):
  `subject_pubkey`, `issued_at`, `revoked_at`.
- New `hub_settings` rows: `cert_auto_issue` (bool, default `1`),
  `cert_min_age_days` (default `30`), `cert_validity_days`
  (default `90`), `cert_min_pow_level` (nullable), and the admission
  side `cert_mode` (built as `none`/`any`/`trusted`, default `none`),
  `cert_trusted_issuers` (JSON), `cert_require` (JSON).

**Home hub DB** (`hub/src/routes/identity.rs`, the home-hub identity
store from [home-hub.md](home-hub.md)):
- New `user_certs` table: the portfolio. `master_pubkey`,
  `issuer_pubkey`, `issuer_url`, `payload_json`, `signature`,
  `expires_at`. Replicated write-to-all / read-from-any like the device
  registry. The home hub never forges these — it stores opaque
  issuer-signed blobs.

**Issuing-hub routes**:
- `GET /certs/me` (auth required) — the user's cert from *this* hub,
  minting on demand if eligible and not yet issued.
- `POST /admin/certs/issue` (admin) — manual issue / pre-threshold
  vouch for a named member.
- `POST /admin/certs/revoke` (admin) — re-issue as `standing:"revoked"`
  and append to `cert_revocations`.
- `GET /certs/revocations` — deferred (§10), the opt-in poll target.
- Issuance sweep: a periodic job (DM-worker-pattern) that mints/renews
  certs for eligible members.

**Home-hub routes**:
- `GET /identity/:master_pubkey/certs` — the public pull endpoint
  returning the portfolio (array of `{ payload, signature }`).
- `PUT /identity/:master_pubkey/certs` (auth: subkey + cert) — the
  client deposits a freshly-minted cert into the portfolio,
  write-to-all across the home hub list.

**Receiving-hub auth** (`hub/src/auth/handlers.rs`,
`hub/src/auth/middleware.rs`):
- `/auth/verify` accepts an optional `certifications: Certification[]`.
- When `cert_mode != off`, the handler verifies presented certs (§5)
  and, on success, may skip lobby placement / accept the carried
  `pow_level`. On failure with a hard requirement, returns the same
  lobby/refusal path the PoW gate uses.
- `GET /info` (`routes/health.rs`) gains `cert_requirement` (§6) so the
  client knows what to present pre-auth.

**Client** (plan; the clients are now one Wavvon-clients workspace, and Android was removed 2026-07-12):
- Built: each account keeps a local copy of its portfolio, one list per
  hub it was read from, refreshed in the background from every hub the
  account connects to. Signing in presents from that copy and asks no other
  hub, so a hub that is down cannot hold up sign-in. A stale or revoked copy
  is harmless, because the receiving hub asks the issuer itself (§11).
  Wavvon-clients: web `platform/commands/certifications.ts`, desktop
  `src-tauri/src/certs.rs`.
- Tauri commands: `fetch_my_cert(hub_url)`, `list_my_certs()`,
  `present_certs_for(hub_url)` (selects the subset satisfying that
  hub's advertised `cert_requirement`).
- UI: a "Reputation" section in Settings showing the portfolio (issuer,
  member-since, PoW level, expiry); the Add-Hub flow shows "this hub
  needs a cert from X / a cert with PoW ≥ N" and auto-attaches matching
  certs; admin Hub Settings → "Certifications" tab (auto-issue toggle,
  thresholds, trusted-issuer list editor, property-rule editor).

## 10 — What's deferred

- **Web of trust / transitivity** ("trust whoever hub A trusts"). Out,
  same verdict as badge transitivity. Trust stays one hop, receiving-
  admin-decided. A property rule satisfied by any signed cert plus an
  explicit trusted-issuer list covers the real needs without a global
  trust graph.
- ~~**Issuer revoke-check polling**~~ — built after all (§7).
- **Cross-*farm* relay** (farm A's certs recognised on farm B, or a farm
  issuing certs itself) — reintroduces multi-authority coordination and
  waits until farms are stable. The **intra-farm** case is designed in
  §11 below.
- **Negative reputation / shared ban lists.** A cert asserts *good*
  standing; a network-wide "this user is bad" list is a different, more
  dangerous primitive (censorship-prone, no due process) and is
  explicitly out of this design.
- **Certs as a discovery / ranking signal** on `Wavvon-discovery`.
  Ranking hubs by how many users they've certified invites gaming — the
  same unsolved anti-gaming problem flagged for the gaming catalog and
  monetization paid-placement. Out until ranking is designed.
- **Capability certs as grants.** `capabilities` stay advisory hints in
  v1. Treating a carried capability as an actual permission grant on the
  receiving hub is a larger trust design and is deferred.
- **Per-device cert presentation policy.** All a user's devices present
  the same portfolio in v1; a "this device only presents cert X" policy
  layers onto the subkey cert later, same as the deferred per-device
  permissions in [multi-device.md](multi-device.md).

## 11 — Certification relay across the hubs of one farm

**Status**: **shipped 2026-08-29**. Supersedes the "Cross-farm cert
relay" deferral in §10 for the intra-farm case.

Two things turned out differently from the plan below, both recorded in place:

- **It was not zero client work.** The pull dereferences an issuer URL, and no
  admin surface could enter one — so the trusted-issuer row gained a URL field.
  That is the whole client change.
- **The address is a separate setting**, `cert_issuer_urls` (`{pubkey: url}`),
  not a field on `cert_trusted_issuers`. That list decides admission, it is read
  on every gated auth, and it spent months silently empty because one reader
  expected objects while every writer wrote strings. Trust stays a flat array of
  pubkeys; an address is a separate, optional fact about an issuer.

And one thing was found while building it: **the cert settings screen had never
been able to save.** It PATCHes back the object it rendered — `cert_auto_issue`
as a boolean, the day counts as numbers — and the route demanded strings, so
every save returned 422 for the whole request. Which is also why nobody had hit
the lockout: nobody could turn `cert_mode` on from the UI. The route now accepts
strings, booleans and numbers alike, and `cert_min_age_days` — the name `GET`
uses — is accepted as an alias for `cert_standing_days`, which had silently
never saved either.

### What already exists

Most of this shipped without the payoff arriving. The farm heartbeat
reports a hub's siblings (`farm/src/routes/heartbeat.rs`, `siblings`
array), and `hub/src/farm_siblings.rs` reconciles each newly-offered
sibling once: subscribing to its ban list in `soft-flag`, and adding it
to `cert_trusted_issuers`. Its own header states the constraint
correctly — trusting an issuer means its certs *can be read*, never that
they clear a bar the owner set. `cert_issuances`, the
issuance sweep (`hub/src/cert_worker.rs`), `GET /identity/:pubkey/certs`
and the `cert_mode` admission gate in `hub/src/auth/handlers.rs` are all
live.

The payoff is missing for one reason: **nothing presents a cert.** No
client sends the `certifications` array `/auth/verify` accepts. So a
hub that sets `cert_mode` to anything but `none` today rejects
*everyone* with `cert_required` — the feature is a lockout, not a relay.

### Decision — the receiving hub pulls; the client is not on the path

When `cert_mode != none` and the presented `certifications` array does
not satisfy the policy, the receiving hub **fetches the candidate's
portfolio itself** from each configured trusted issuer:

```
GET {issuer.url}/identity/{master_pubkey}/certs
```

and re-runs the §5 predicate over the result. Bounded: at most N issuer
fetches (N = `cert_trusted_issuers.len()`, capped at 8), 2 s timeout
each, run concurrently, and the per-`(issuer, master_pubkey)` answer
cached for 10 minutes in a new `AppState` map — the same short-TTL cache
shape §5 already specifies for `issuer_url → hub_pubkey`. A fetch
failure is a miss, not an error: the gate falls through to the pushed
certs and then to `cert_required`, so a downed sibling never becomes a
hub outage.

Within a farm every issuer URL is a sibling on the same box, so the
fetch is a loopback call — the case the relay exists for is also the
cheapest one.

The pushed path **stays** as the fast path (it is already implemented
and it needs no network hop). Pull is the fallback that makes the
feature work at all.

*Superseded 2026-11-28 ([decisions.md](decisions.md), "A presented
certificate admits only after its issuer confirms it"):* a presented cert
stays signed and unexpired after its issuer revokes it, so it now only
names the issuer to ask first, and the pull decides.

### Alternatives considered

- **Client push only** (the §4 "push-at-auth" path as the sole
  mechanism). Rejected as the only path: it needs the client to poll
  `GET /certs/me` on every hub it knows, deposit each cert into a
  portfolio, read the target's advertised `cert_requirement`, and select
  a subset — three client repos' worth of work before the server feature
  does anything, on a delivery target (web only) where the *hub* ships
  the client. The privacy argument for client-side selection (§4: don't
  leak the full membership list) does not apply intra-farm, where the
  farm operator already runs both hubs.
- **A farm-level reputation store** — the farm holds standing and hubs
  query it. Rejected: it makes the farm a trust root for reputation,
  which `farm_siblings.rs` was written specifically to avoid, and
  `farm-model.md` limits the farm to "hosting + SSO + inbox."
- **Auto-granting good standing to siblings' members** — rejected in
  `farm_siblings.rs`'s own header, and still rejected: one complacent
  hub becomes a pass factory for the whole farm.

### Tradeoff

The receiving hub does up to 8 outbound HTTP calls on a *first* auth
that would otherwise be refused — a cost paid only on the miss path, by
a hub whose admin opted into `cert_mode`, and cached afterwards. In
exchange the trust relationship the farm already wires becomes
functional with no client release, and it works for hand-configured
issuers outside a farm too, which the push path never would have.

### The shape bug this design was going to trip over (fixed 2026-08-22)

`cert_trusted_issuers` had two readers that disagreed with every writer.
`certs::load_trusted_issuers` — the only reader whose answer matters, since
it is what the auth gate consults under `cert_mode = "trusted"` —
deserialised `Vec<TrustedIssuer>` (`{pubkey, url, label}`), while
`farm_siblings::reconcile` and the admin UI both wrote a flat array of
pubkey strings. The mismatch fell into `unwrap_or_default()`, so the hub
trusted **nobody**: farm sibling trust had never once taken effect. Worse,
`farm_siblings`'s own `read_set` read the same setting as `Vec<String>`,
so its `extend` + write **overwrote** whatever an admin had configured.

Exactly the silent-fallthrough class the server CLAUDE.md flags: a
`serde_json::from_str(..).unwrap_or_default()` over a shape mismatch says
nothing at all.

Fixed by collapsing to one shape — a flat array of pubkey strings — rather
than by teaching the writers to emit objects. `url` and `label` were read
by nothing anywhere in the workspace (the trust check compares pubkeys and
only pubkeys), the admin UI cannot produce them, and `GET
/admin/settings/certs` already returned strings, so the string form is the
one every end of the system agreed on. `TrustedIssuer` is gone.
`farm_siblings_flow` now has a test that goes *through*
`load_trusted_issuers` — every existing test read the setting back with its
own `Vec<String>` parse, which is why all six agreed with the writer and
none of them agreed with the hub.

**What that costs this design, and it is not nothing.** The pull path above
dereferences `{issuer.url}`, and there is now no per-issuer URL stored
anywhere. Implementing §11 therefore has to add one — and the honest
version of that is not just re-adding a struct field, because the admin
surface has no way to enter a URL either: `CertificationsSection.tsx`
offers a single pubkey text box. So §11 owns:

- an issuer **URL** field on the admin surface, in the shared component and
  in both `types.ts` copies;
- the setting shape that carries it, with `GET`, `PATCH` and `openapi.yaml`
  agreeing for once;
- farm siblings filling it from `Sibling.hub_url`, which they already have.

A hand-configured issuer with no URL is then simply not pullable — the
pushed-cert path still works for it — which is a better failure than a
field the UI cannot fill. (Since 2026-11-28 such an issuer is asked at the
`issuer_url` its presented cert signs instead.)

### What it landed as

- `hub/src/farm_siblings.rs` — records each wired sibling's `hub_url` in
  `cert_issuer_urls`, additively: an address the owner corrected by hand
  survives the next heartbeat, the same promise the trust list makes.
- `packages/ui/src/components/admin/CertificationsSection.tsx` + both
  `types.ts` copies — a URL box on each trusted-issuer row.
- `hub/src/routes/certs.rs` — `pull_portfolios` + `fetch_portfolio` and the
  TTL cache; `load_issuer_urls` reads the new setting. Evaluation reuses
  `verify_certification` unchanged.
- `hub/src/auth/handlers.rs` — pushed certs first, then the pull, then
  `cert_required`. Its inline copy of the admission predicate is gone: it now
  calls `verify_certification`, so there is one rule rather than two kept in
  step by hand.
- `hub/src/state.rs` — `cert_portfolio_cache`, keyed by
  `(issuer_pubkey, master_pubkey)`.
- `hub/src/capabilities.rs` — **no new string.** Nothing a client branches on
  changes; that is the test for whether a capability is needed.
- `openapi.yaml` — no new endpoint, but the cert settings schema does change:
  `cert_issuer_urls` on both `GET` and `PATCH`, and `PATCH` documented as
  accepting the scalar types the admin screen actually sends.

### Deferred

Cross-*farm* relay (§10). Farm-issued certs (`subject_kind` stays
hub/user; a farm is not an issuer). Revocation freshness beyond the
10-minute cache —
a sibling that revokes is honoured within one cache TTL, which is the
right answer for a same-box call.

## Achievement badges (SHIPPED 2026-07-05)

The cert primitive now doubles as **named achievement badges** — the
federated answer to the "OAuth verification badge" idea in
[decisions.md](decisions.md) ("OAuth account linking — rejected as an auth
mechanism; deferred as a social badge"), done without any central
authority (the issuer is a hub with a verifiable pubkey).

- `CertPayload` gained optional `label` / `description` / `icon`
  (appended with `skip_serializing_if`, so a plain standing-cert still
  serialises byte-for-byte and its signature stays valid across hub
  versions). A cert **with a `label`** is a badge ("Raid Leader",
  "Awesome in Community A").
- **Grant**: `POST /admin/certs/:pubkey/badge` `{label, description?, icon?}`
  (admin-only) issues the badge cert. UI: a "Grant a badge" form in the
  hub-admin Certifications tab.
- **Carry + present**: badges land in the user's portfolio
  (`GET /identity/:pubkey/certs`, aggregated across the user's hubs) and
  render in Settings → Account → "Badges & certifications", each linking
  back to the issuing community (`issuer_url`, or the fetched-from hub
  when the issuer hasn't set `hub_url`).
- **Curate**: the user hides/shows individual badges (client-side, in
  `wavvon.hiddenBadges`). Cross-device curation (a personal-axis
  visible-set on the home hub) is a follow-up.
- Trust/verification is unchanged from certs: signed by the issuer hub,
  verified against its `/info` pubkey, revocable, viewer-decides-trust.
