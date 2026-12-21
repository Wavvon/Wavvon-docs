# Writing a Wavvon client: taking an invite

A hub's invite is offered to any client, not only ours (decisions.md, "A hub
hosts the client its admin names, and an invite offers the clients they
list"). This page is the contract a third-party client follows to be one of
them. Everything else a client does is the hub API
([openapi.yaml](../openapi.yaml)) and, for keys and signatures, the SDKs
([sdk.md](sdk.md)).

## The invite link

A hub's invite link is `https://<hub>[/hub/<slug>]/join/<code>`. It carries
the hub address (with the `/hub/<slug>` prefix when one host serves several
hubs) and the code, so it is all a client needs. Opened in a browser it shows
the hub's "Open with..." page ([hosting.md](hosting.md), "Open with...").

## Being opened from "Open with..."

The hub admin lists clients in the hub settings; `GET /invite-clients` (no
session, capability `invite.clients`) returns the list. Each entry is one of:

- **`web`**: the page opens `<client address>?invite=<the full invite link>`,
  the link URL-encoded. A web client reads the `invite` query parameter on
  load and treats its value as an invite link: parse it as an `http(s)` URL,
  take the hub address and the code from it, and join that hub with that
  code. A value that is not an `http(s)` URL, or that carries no code, is
  refused with a message, never ignored.
- **`app`**: the page opens the `wavvon://<hub>/<code>` form of the same link,
  which an installed client registers as a protocol handler.

The hosted client (the hub's own `WAVVON_WEB_CLIENT`, if any) is not in the
list: it is the hub's own address, and `/join/<code>` opened there lands in it
directly.

## What a client should accept

Anywhere a user can paste a hub, accept the invite link as well as a bare
address: `https://<hub>/join/<code>`, the `/hub/<slug>` prefix, and
`wavvon://`. The reference parser is `parseHubInput` and `inviteFromSearch` in
Wavvon-clients `packages/core/src/parseHubInput.ts`.

## What joining means

Joining is signing in with the identity's key and the code: the challenge
from `POST /auth/challenge`, the signed answer with `invite_code` to
`POST /auth/verify` ([wire-format.md](wire-format.md), "Auth challenge
answer"). The SDKs do this (`WavvonClient` with an invite code). A client
never sends a key or a seed to the hub.
