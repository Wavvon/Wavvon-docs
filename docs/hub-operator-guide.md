# Hub Operator Guide

Practical reference for **operating** a Wavvon hub that's already running:
configuration, ownership, backup/restore, upgrades, hardening, and
observability. For how to **deploy** one in the first place (Docker
Compose + Caddy, Docker behind an existing proxy, bare binary + systemd,
build from source — with TLS, firewall, and web-client serving per
method), see [hosting.md](hosting.md). For architecture background, see
[architecture.md](architecture.md) and [threat-model.md](threat-model.md).

---

## Upgrade notices

Upgrades that need something from you beyond replacing the binary or the
image. Newest first; the release notes have the full detail.

| Version | What to do |
|---|---|
| **0.13.0** | **Back up before upgrading: the upgrade is one-way.** Everyone's identity is new: an identity made before this release no longer signs in, so members create one and join again; messages, files and polls stay, under their old authors. The owner is one of them: join with your new identity, then run `wavvon-hub admin users set-owner <pubkey>`, or set `WAVVON_OWNER_PUBKEY` to the new key (it is now applied once per value, not at every start). The image no longer carries a web client: `WAVVON_WEB_CLIENT_DIR` and `WAVVON_WEB_CLIENT_URL` become `WAVVON_WEB_CLIENT` (the same path or address; `WAVVON_WEB_CLIENT_SHA256` is gone), and without it the hub answers 404 on `/` ([hosting.md](hosting.md#serving-the-web-client)). Apps older than this release are told they are too old. An unknown `wavvon-hub` command now fails with exit code 2. **Alliances**: every hub of an alliance has to be on 0.13.0, since shared channels travel over a new link between the hubs and an older hub does not speak it. A proxy in front of the hub must pass WebSocket upgrades on `/federation/link` as it does on `/ws`. Wherever an alliance role may join a shared voice room, it may now also share a screen and a camera there; take that away in the channel's permissions if you do not want it. Forums already shared keep who may post as you set it. |
| **0.8.0** (one-time steps) | **Back up before upgrading: the upgrade is one-way.** The database now records a schema version and runs steps 1 to 10 once each (Wavvon-server: `crates/hub/src/db/migrations.rs`); rolling back means restoring that backup, and a v0.7.0 binary, which does not check the version, must never be started on the upgraded database. Step 10 grants @everyone the new `voice.screen_share` and `voice.camera` permissions, so streaming keeps working until you restrict it. Step 7 nulls the cleartext attachments older clients stored beside encrypted DMs. Step 9 moves channel attachments to disk ([attachments.md](attachments.md)): every existing message and forum attachment shows as expired, channel banners must be uploaded again, and the old `<uuid>.<ext>` files in the uploads directory can be deleted (keep `attachments/` and the `sticker_*`, `soundboard_*` and `remote-*` files). Both are irreversible. After upgrading, switch each voice room to the `voice` channel type in its settings: voice now joins only voice channels, and only temporary rooms and the AFK channel convert themselves ([#188](https://github.com/Wavvon/Wavvon-server/issues/188)). If anything scrapes `/metrics`, set `WAVVON_METRICS=true`: it now answers 404 by default. Clients older than 0.7.0 can no longer sign in. |
| **0.8.0** (settings and behaviour) | New hub settings, all with working defaults: `max_preview_image_bytes` (4 MB); `max_attachments_per_message`, `attachments_cap_bytes` (10 GB; when full the oldest attachments expire, no upload is refused), `attachments_warn_percent` and `attachments_retention_days` (0 keeps them forever); seven `stickers_*` settings plus `sticker_packs_per_hub` ([sticker-storage.md](sticker-storage.md)). `max_attachment_bytes` now limits DMs only. The @everyone defaults are seeded only on a fresh database, so a revoked permission stays revoked across restarts, and @everyone's permissions can now be edited; step 8 grants it `stickers.external` once. Every response carries `X-Content-Type-Options: nosniff`, the web client a Content-Security-Policy, everything else `default-src 'none'; sandbox`; a custom emoji whose bytes do not match its type is now downloaded instead of shown, so re-upload it. The web client's voice uses the browser's WebCodecs Opus: a browser without `AudioEncoder`/`AudioDecoder` cannot join voice there. `wavvon-hub rotate-key` takes no arguments (since 0.9.0, optionally `--endorse-from`). Behind a reverse proxy, the new ban-evasion flag sees real addresses only with `WAVVON_TRUSTED_PROXY=true`. `wavvon-identity` goes from 0.1.0 to 0.3.0, a breaking API change for code that links it. Screen shares and cameras can be capped with `stream_limits` (`max_width`, `max_height`, `max_fps`, `max_kbps` via `PATCH /hub`; unset means no cap), worth setting on a small VPS since the hub relays every live to everyone who opens it. The HTTP listener now binds `::` and answers IPv6 and IPv4; `WAVVON_BIND_ADDR=0.0.0.0` restores IPv4 only. |
| **v0.7.0** | The image runs as the unprivileged `wavvon` user (uid 10001). Before starting it, give it the data volume: `docker compose run --rm --no-deps --user root --entrypoint chown hub -R 10001:10001 /data` (a bind-mounted host directory: `sudo chown -R 10001:10001 <dir>`). Also: the bundled PostgreSQL needs glibc 2.36; `WAVVON_DATABASE_READ_URL` is gone. See the [v0.7.0 release](https://github.com/Wavvon/Wavvon-server/releases/tag/v0.7.0). |

## Security advisories

Fixed security defects, so you can tell whether the version you run is
affected. Report a new one as described in the organisation's security policy,
not in a public issue.

| Published | Affected | Fixed in | Advisory |
|---|---|---|---|
| 2026-10-02 | hub ≤ 0.6.0 | hub 0.7.0 | A device cert was accepted without proof of the device key, letting a third party redirect a member's DMs ([#75](https://github.com/Wavvon/Wavvon-server/issues/75)). |
| 2026-10-02 | farm ≤ 0.6.0 | 0.7.0 | Farm admin two-factor check skipped for a paired device ([#76](https://github.com/Wavvon/Wavvon-server/issues/76)). |
| 2026-10-02 | clients ≤ 0.6.0 | clients 0.7.0 | Unsanitized hub-supplied SVG and emoji markup in the clients ([#66](https://github.com/Wavvon/Wavvon-clients/issues/66), [#67](https://github.com/Wavvon/Wavvon-clients/issues/67), [#68](https://github.com/Wavvon/Wavvon-clients/issues/68)). |

Release checklist: a release whose notes carry an operator step adds a row to
*Upgrade notices*; a release that fixes a security defect adds one here.

---

## Configuration

The hub reads configuration from three sources, in priority order (highest last):

1. **Built-in defaults** — sensible values that work out of the box.
2. **`hub.toml`** — a TOML file in the working directory. `hub.toml.example` in the Wavvon-server repo is a starting point. The file is optional; missing it is fine.
3. **`WAVVON_*` environment variables** — override anything in the file. Useful for Docker / Kubernetes where env injection is the norm.

### hub.toml quick reference

```toml
http_port       = 3000           # HTTP / WebSocket port
voice_udp_port  = 3001           # Voice (WebRTC) UDP port
public_url      = "https://hub.example.com"  # needed for voice and invites

# tls_cert = "/etc/wavvon/hub.crt"   # enable HTTPS (both must be set)
# tls_key  = "/etc/wavvon/hub.key"

# owner_pubkey  = "<64-hex>"     # optional: seeded as owner at boot, see "Hub ownership"
# farm_url      = "https://farm.example.com"

# template_url  = "https://example.com/template.json"

log_format      = "text"         # "text" or "json"
# otlp_endpoint = "http://localhost:4317"
```

Every option also has a `WAVVON_<OPTION_NAME>` env var equivalent (e.g. `WAVVON_HTTP_PORT`, `WAVVON_TLS_CERT`). `wavvon-hub --help` prints the full table generated directly from the binary — treat it as authoritative.

The hub binds to `0.0.0.0` on both ports. `hub_identity.json` is written to the process working directory; set `WorkingDirectory=` in your service unit to control where it lands. The database is PostgreSQL — set `WAVVON_DATABASE_URL` to use your own, or leave it unset and the hub runs a bundled one in the working directory (see below).

### Database connection pool

`WAVVON_DB_MAX_CONNECTIONS` (default `5`, also `db_max_connections` in
`hub.toml`) sizes the PostgreSQL connection pool.

It caps **concurrent database work, not concurrent users**. A connection is
borrowed for the length of a single query and returned immediately —
WebSockets, voice sessions and idle members hold none — so a small pool
serves far more members than the number suggests. Raise it when requests
start queueing: the symptom is `PoolTimedOut` in the hub log after ~30s,
under load rather than at startup.

The ceiling is PostgreSQL's own `max_connections` (default `100`). Count
every client of that server — each hub, the farm, plus a few for `psql` and
backups — and keep the total underneath it, or connections get refused
outright. Several hubs on one PostgreSQL server is the case to watch: five
hubs at the default already reach 25.

### The bundled PostgreSQL needs glibc

Leaving `WAVVON_DATABASE_URL` unset makes the hub start and manage its own
PostgreSQL, and that works on Windows and on any glibc Linux — including the
`ghcr.io/wavvon/hub` image, which is Debian. It does **not** work on a
musl-only system such as Alpine: the PostgreSQL binaries for that target are
not self-contained, they need `libicuuc.so.74` and krb5, and no current Alpine
ships ICU at that version. The static `wavvon-hub-linux-x86_64` and
`wavvon-hub-linux-aarch64` binaries from a release are musl builds, so on those
point `WAVVON_DATABASE_URL` at a PostgreSQL you provide. A database you built
is never touched by bundled mode, which is the whole rule that path follows.

It also needs a recent enough glibc. The PostgreSQL archives were rebuilt
upstream on 2026-10-18 with a **glibc 2.36** floor, so a hub released after
v0.6.0 runs bundled mode on Debian 12 or Ubuntu 24.04 and later, but not on
Ubuntu 22.04 (glibc 2.35). The hub itself still runs there; it says so when
`initdb` fails to load, and an external `WAVVON_DATABASE_URL` is the way out.

You are told this before it costs you anything. A musl build **refuses bundled
mode up front** — it does not download an archive, create a data directory or
reach `initdb` — and `wavvon-hub --doctor` reports it as a FAIL with the same
sentence, so a pre-flight check catches it rather than a first boot. If you
want the bundled database on x86_64 Linux, take
**`wavvon-hub-linux-x86_64-glibc`** from the same release instead.

### CORS

The REST API ships with CORS fully open (`*`) by default. This is safe: every protected endpoint requires a bearer token and there is no cookie-based credential, so there is no CSRF surface. Any origin can read public data or authenticate with its own keypair.

To restrict origins (tightly-controlled deployments only):

```
WAVVON_CORS_ORIGINS=https://app.example.com,https://dashboard.example.com
```

If you restrict origins, add the serving origin of any browser client (including a hub that self-serves the web client) to the list. WebSocket connections (`/ws`) are not subject to CORS.

**A farm has the same setting, and it is not optional to think about.** A farm-hosted hub is reached through the farm proxy, and its `/info.farm_url` tells clients to send `/auth/*` to the farm itself — so a browser talks to both. `WAVVON_CORS_ORIGINS` on the farm covers the farm own routes (the proxy passes the hub headers through, and a second set would be a duplicate a browser rejects). It defaults to `*` there too; a farm that restricts origins and forgets the client origin refuses every join, and the client shows only "could not reach".

### Choosing the web client

A hub hosts no client unless `WAVVON_WEB_CLIENT` names one: an `https://` or
`http://` address (downloaded once, the copy kept), or a path to a directory
or `.tar.gz`. Invites then offer that client and the ones you list in the hub
settings. Written up, with the Content-Security-Policy a third-party client
must live under, in [hosting.md](hosting.md#serving-the-web-client).

---

## Hub ownership

A fresh hub has **no owner** and is **invite-only**, so nobody can join until ownership is settled. Three ways, any one is enough:

**First-boot owner invite (default):** while nobody holds the owner role, the hub logs a one-time invite at startup — `First-boot owner invite: https://your-hub/join/<code>` — and `wavvon-hub --doctor` prints the same link. Open it in a client and you join as owner. It stops being minted once the hub has a user.

**Configured key:** set `WAVVON_OWNER_PUBKEY` (or `owner_pubkey` in `hub.toml`) to your identity's 64-hex public key. At boot the hub makes that key the owner, replacing any other. It does so once per value: an owner you set afterwards with `set-owner` stays across restarts. The key is seeded again when you change it, or when nobody owns the hub.

**CLI, no restart:**
```bash
wavvon-hub admin users set-owner <pubkey>
```

There is no web admin panel; once you are owner, hub settings live in the client. Your public key is shown in the client's identity settings.

---

## First-run bootstrap

On an empty database, the hub runs all migrations automatically.

To pre-configure a hub for unattended deployment, point it at a bootstrap
document: `template_url` in `hub.toml` (or `WAVVON_TEMPLATE_URL`) for a plain
HTTP(S) fetch, `template_file` (or `WAVVON_TEMPLATE_FILE`) for a local file, or
`template` (or `WAVVON_TEMPLATE`) for a built-in preset — `gaming`,
`community` or `minimal`. The hub applies the first one that resolves on its
first run and creates channels, roles and settings from it. All three are
documents you supply; there is no catalogue to authenticate against.
[hub-creation-wizard.md](hub-creation-wizard.md) is superseded but still
carries the template schema.

---

## Backup and restore

A hub is three things, and `wavvon-hub backup` puts all three in one file:

| What | Contents | In the archive as |
|------|----------|-------------------|
| PostgreSQL database | All community data (messages, roles, certs, sessions, …) | `database.dump` |
| `hub_identity.json` | Hub Ed25519 key pair | `hub_identity.json` |
| Uploads directory | Attachments (`WAVVON_UPLOADS_DIR`, default `./uploads/`) | `uploads/` |

The Tantivy search index is deliberately **not** included — it is derived
from the messages table. Rebuild it after a restore with `POST
/admin/search/reindex` (or leave it; the hub builds it as it goes).

> `hub_identity.json` is the one thing no amount of data recovers. Whoever
> holds it can impersonate your hub to federation peers, and losing it means
> the hub comes back as a *different* hub. Keep a copy off-box.

**Backup** — safe while the hub is running:

```bash
wavvon-hub backup /backup/hub-$(date +%F).tar.gz
```

**Restore** — into an **empty** database:

```bash
# 1. Stop the hub.
# 2. Point WAVVON_DATABASE_URL at an empty database (or drop and recreate it).
wavvon-hub restore /backup/hub-2026-08-09.tar.gz
# 3. Start the hub. Migrations run on startup as usual.
```

Restore refuses rather than half-writing:

- **Destination not empty** → refuses. Restoring over an existing hub would
  merge two communities into one. `--force` overrides, if that is genuinely
  what you meant.
- **Destination PostgreSQL older than the source's major** → refuses, and
  says both versions. A dump restores into an equal or newer major only.
  This one is not overridable: past it `pg_restore` cannot parse the archive.
- **Row counts do not match afterwards** → reports which tables are short and
  tells you not to start the hub against that database.

**Requirement**: `backup` and `restore` shell out to `pg_dump` /
`pg_restore`. Running the hub's **built-in** PostgreSQL (no
`WAVVON_DATABASE_URL`)? Then there is nothing to install — the hub points them
at the copies it carries. Otherwise they come from the official Docker image,
or from `apt install postgresql-client` (or equivalent) on a bare-binary
install, or from wherever `WAVVON_PG_BIN_DIR` points.

---

## Reinstalling or moving a hub

A hub **is** its key. Clients file every hub they know under the public key
in `hub_identity.json`, so the key decides whether members see the same hub
after a reinstall, not the address and not the database.

- **Same key, same hub.** Restore `hub_identity.json` into the working
  directory before the first start (`wavvon-hub restore` does it from a
  backup). Clients notice nothing; with the database restored too, nobody
  has to do anything at all.
- **A planned key change** goes through `wavvon-hub rotate-key`: the old key
  signs the new one, `/info` serves that endorsement, and clients move the
  hub across on their own.
- **A new key with no endorsement is a different hub.** That is what happens
  when the file is lost, or when a reinstall starts without it and the hub
  generates a fresh one. Clients refuse to treat it as the hub they knew:
  anyone who controls an address (an expired domain bought back, a hijacked
  DNS record) could otherwise inherit its members. Every member has to join
  again, with an invite if the hub is invite-only. See
  [decisions.md](decisions.md), "A hub that changes key without its old
  key's signature is a new hub".

Two things soften the last case. The hub logs a loud warning whenever it
generates a new identity, naming the file to back up. And if the old file
survived but the hub was already restarted under a new key,
`wavvon-hub rotate-key --endorse-from <old hub_identity.json>` has the old
key endorse the current one (it writes `hub_rotation.json` and leaves the
live identity alone); after a restart, clients that knew the old key follow
it. That keeps the hub in members' lists as the same hub; it does not bring
back memberships a lost database took with it. With no old key at all, the
clients say the hub was reinstalled and offer to join it as a new hub.

---

## Moving the database

`db move` copies a hub's database from one PostgreSQL to another. It is the
command for adopting your own server, or for giving one up and letting the hub
run its built-in one.

```bash
# From this hub's current database into your own PostgreSQL:
wavvon-hub db move --to postgres://wavvon:secret@db.internal:5432/wavvon

# The other direction — pull an existing database into this hub's:
wavvon-hub db move --from postgres://wavvon:secret@db.internal:5432/wavvon
```

The URL is always the **other** database; this hub's own comes from
`WAVVON_DATABASE_URL`, or from its built-in server when that is unset.

**It copies and stops.** Nothing switches over: when the move reports success,
set (or unset) `WAVVON_DATABASE_URL` and restart the hub. The source is left
exactly as it was, so a destination that misbehaves is undone by putting the
variable back.

It refuses for the same reasons `restore` does — a destination that already
has tables (`--force` if you meant it), a destination on an older PostgreSQL
major, and row counts that do not match afterwards. The version rule is worth
reading twice here: a dump restores into an equal or **newer** major only, and
the built-in PostgreSQL follows upstream, so it is usually the newer side.
Moving *to* the PostgreSQL your distribution ships is the direction most likely
to be refused.

Database only. `hub_identity.json` and the uploads directory are files on the
machine and do not travel with a database — `backup` is the command that takes
all three.

---

## Upgrade path

1. **Take a backup** — `wavvon-hub backup /backup/pre-upgrade.tar.gz`. This
   is the supported way back; see Rollback below.
2. Stop the current hub process.
3. Replace the binary with the new version.
4. Start the hub. New migrations run automatically on startup.

The database records its schema version, and each migration step runs once,
in its own transaction: if one fails (e.g., disk full), the hub exits and
that step is rolled back. Until 1.0 a release may carry a destructive step
(a dropped or reshaped table); from 1.0 steps only add.

### When the upgrade also carries a PostgreSQL major

Only applies to the **built-in** PostgreSQL. The bundled server follows
upstream rather than being pinned, so a hub release may carry a newer major
than the one that wrote your data directory — and PostgreSQL refuses to read
an older data directory by design.

The hub refuses too, at startup, before touching anything, and prints the two
commands. They are the same ones above:

```bash
# With the PREVIOUS hub binary — it has the PostgreSQL that can read the data:
wavvon-hub backup /backup/pre-pg-upgrade.tar.gz

# Then with the new binary, after moving the old data directory aside:
mv pgdata pgdata.old
wavvon-hub restore /backup/pre-pg-upgrade.tar.gz
```

Keep `pgdata.old` until the hub has been running on the new one for a while.
The previous major's binaries are still in `pg/<version>/` — the hub never
deletes them, because they are the only thing that can read that directory.

An **older** hub binary against a **newer** data directory is refused with a
different message, and it means the binary is the wrong one, not the database.

### Rollback

**Restore the backup you took before the upgrade, then run the old binary
against it.** That is the only rollback, and it is why step 1 above is step 1.

Starting the old binary against the upgraded database is refused at startup:
the database's schema version is newer than the one the binary knows, and the
hub stops before running anything. That refusal is deliberate. Before 1.0 a
step may drop or reshape a table the old binary still expects, and even an
additive step can leave data the old binary has no code for — a channel of a
type it does not recognise, an envelope version it cannot verify. Nothing
would check that, so nothing is allowed to try. (Hubs older than 0.8.0 predate
the check and do not refuse; the backup is still the way back.)

> **One-time exception — upgrading to v0.3.0**: the schema baseline was
> reset pre-production ([decisions.md](decisions.md)). Databases created
> by hubs **older than 0.3.0** cannot upgrade in place: drop the
> database, start the new binary, and re-run first setup (`wavvon-hub
> setup`). `pg_dump` archives
> from pre-0.3.0 hubs restore only onto pre-0.3.0 binaries. From 0.3.0
> onward the additive in-place upgrade path above applies again.

---

## Basic hardening checklist

- [ ] **TLS**: terminate TLS at the hub (via `WAVVON_TLS_CERT` / `WAVVON_TLS_KEY`)
  or at a reverse proxy (nginx/Caddy). Never expose HTTP to the public internet.
- [ ] **Firewall**: allow only ports 443 (HTTPS) and `WAVVON_VOICE_UDP_PORT`
  (UDP, WebRTC voice). No SSH from the internet.
- [ ] **Service user**: run the hub as a dedicated non-root user.
  `hub_identity.json` must be readable only by that user (`chmod 600`).
- [ ] **Backups**: schedule daily `wavvon-hub backup FILE` + an off-site copy of
  `hub_identity.json`. (This line used to name a `sqlite3` command; SQLite has
  never been a backend of this hub — see `decisions.md`, 2026-08-08 — and
  `backup` goes through PostgreSQL's own `pg_dump`, bundled or not.)
- [ ] **Auth rate limiting**: automatic, per IP, and a **token bucket** rather
  than a fixed window: `WAVVON_AUTH_RATE_BURST` tokens (default 10) refilling
  `WAVVON_AUTH_RATE_PER_SEC` per second (default 1). One login spends **two**
  tokens — `/auth/challenge` then `/auth/verify` — so the default admits a
  crowd of five arriving at once and one login every two seconds after that.
  **Raise both if your members share an address** (an office, a school, a
  campus, CGNAT): the limiter cannot tell them apart, and to someone who is
  rate-limited the hub looks like one that will not have them. For additional
  protection rate-limit at nginx. **Not** behind an HTTP proxy such as
  Cloudflare's orange cloud: it drops the UDP that voice runs on, see
  [hosting.md, Firewall and UDP](hosting.md#firewall-and-udp).
  If the site has to stay proxied, give voice its own DNS-only name and set
  `WAVVON_VOICE_PUBLIC_HOST` to it: clients then dial voice there while
  everything else keeps using the proxied host. The voice certificate is
  pinned by hash from `/info`, so that name needs no certificate of its own.
  `wavvon-hub --doctor` warns when the public host resolves into
  Cloudflare's proxy and this is unset.
- [ ] **Webhook targets**: outgoing webhooks and an app's `webhook_url` must
  be `https://` to a public host; the hub refuses `localhost`, loopback and
  private ranges, so a member who can register an app cannot aim the hub at
  your internal network. `WAVVON_ALLOW_PRIVATE_WEBHOOKS=true` lifts that for
  a LAN-only hub or a local test harness — it switches the guard off, so
  leave it unset on anything reachable from the internet.
- [ ] **Approval gate**: consider enabling *require approval* in Hub Settings
  so new members are vetted before joining a community hub.
- [ ] **PoW level**: set a minimum proof-of-work level (Hub Settings → Auth)
  for open hubs to deter spam registrations.
- [ ] **Monitoring**: `GET /health` returns `{"status":"ok","version":"...","uptime_seconds":...,"db_status":"ok"}`.
  Point your uptime checker at it.

---

## Health check

```
GET /health
```

Returns:

```json
{
  "status": "ok",
  "version": "0.2.0",
  "uptime_seconds": 86400,
  "db_status": "ok"
}
```

`db_status` is `"ok"` when a `SELECT 1` probe against the pool succeeds,
`"error"` otherwise.

---

## Hub admin CLI

Talks to the database directly; `wavvon-hub admin` with no argument prints
the usage line, which is authoritative.

```bash
wavvon-hub admin stats                      # counts, as JSON
wavvon-hub admin users list
wavvon-hub admin users ban <pubkey>
wavvon-hub admin users unban <pubkey>
wavvon-hub admin users set-owner <pubkey>   # replaces any existing owner
wavvon-hub admin channels list
wavvon-hub admin tokens                     # 20 newest sessions, token prefix only
wavvon-hub admin backup [FILE]              # same as `wavvon-hub backup`
wavvon-hub admin restore FILE [--force]     # same as `wavvon-hub restore`

# Key rotation: writes a new hub_identity.json plus a signed
# hub_rotation.json (old -> new), which /info then serves.
wavvon-hub rotate-key
```

Invites, roles and sessions are managed from the client, not the CLI.

---

## Observability

Prometheus-compatible metrics are served at `GET /metrics` (text format)
when you set `WAVVON_METRICS=true`; otherwise the route answers 404. It has
no authentication, so keep it behind a firewall or a reverse proxy that only
your scraper reaches. Metrics:

| Metric | What it measures |
|--------|-----------------|
| `wavvon_online_users` | Connected users right now |
| `wavvon_voice_participants` | Users in voice channels right now |
| `wavvon_active_video_channels` | Channels with video on right now |
| `wavvon_messages_total` | Messages stored (a row count) |
| `wavvon_attachments_bytes` | Bytes of stored upload blobs |
| `wavvon_attachments_cap_bytes` | Configured upload disk budget |
| `wavvon_attachments_evictions_total` | Blobs evicted for space since start |
| `wavvon_uptime_seconds` | Hub process uptime |

Logs go to stdout as human-readable text by default; set
`WAVVON_LOG_FORMAT=json` for structured JSON (Loki or any JSON aggregator).
`RUST_LOG` sets the level (default `info`).
