# Settings redesign (A2)

**Status: designed 2026-12-05, building.** The user settings and the hub
settings, redrawn screen by screen and agreed with the user. The images below
are the requirement: a pull request that builds a screen ships every element
the image shows, with the same labels, in the same order, and lists them as a
checklist. A deviation is asked first, never taken. Why the redesign, and the
choices behind it: [decisions.md](decisions.md), "Settings A2: every setting
open on its page, one menu, one Save".

The copy in the images is Italian, the language the design was agreed in. It
is the Italian locale's text; the other locales translate it.

## Rules every screen follows

- **One menu per side**, grouped, always visible on the left. The label in the
  menu and the page title are the same words. Search sits at the top of the
  menu.
- **Every setting is open on its page.** No row whose only job is an "Open"
  button. A second level exists only for one item of a list (a role, a sticker
  pack, an alliance, a theme being edited, a new sound) or for an expert corner
  (advanced audio), and it carries a back link to its list.
- **One save model.** Changing anything shows one notice anchored at the
  bottom of the content, with Cancel and Save; leaving the page or closing
  asks first. Before the first change there is no notice. Immediate, without
  the notice: Raid lock, and actions on a person (mute, kick, ban, approve).
  See [H-Salvataggio](../assets/settings-redesign/H-Salvataggio.png).
- **The menu stays put and the content scrolls.** The images show each page at
  its full height only so that nothing is hidden.
- **A screen shows only what ships.** Explanations of the model live in this
  document, never in a box on the screen.
- **Each page shows only to whoever holds its permission**; a page with
  nothing the viewer may change is not in their menu.

## User settings

Menu: **IO** Profilo · **QUESTO DISPOSITIVO** Voce e video, Aspetto, Notifiche
· **ACCOUNT** Account e backup, Recupero, Dispositivi, Hub di casa, Privacy e
blocchi · Aiuto e informazioni at the bottom.

| Screen | What is new |
|---|---|
| [Profilo](../assets/settings-redesign/U-Profilo.png) | The profile is one card drawn exactly as others see it, edited in place: cover, avatar, status, name and its colour, crest choice (the ▾ on the crest), pronouns, birthday, about, activity, badges and hubs, each with an eye to hide it, hubs reordered by dragging. "Scheda per" switches between the card for every hub and a hub's own. "Anteprima pulita" hides the editing marks. The old Stemma e badge page is gone: its parts are on the card. |
| [Voce e video](../assets/settings-redesign/U-Voce.png) | Mic activation is two cards: "Quando parlo" with the draggable sensitivity line, or "Solo mentre tengo premuto un tasto" with the key, "Cambia tasto", and the browser vs desktop note. |
| [Audio avanzato](../assets/settings-redesign/U-AudioAvanzato.png) | Second level of Voce e video. |
| [Aspetto](../assets/settings-redesign/U-Aspetto.png), [Modifica tema](../assets/settings-redesign/U-Tema.png) | Language and language packs, themes as tiles, "Usa il tema di ogni hub". |
| [Notifiche](../assets/settings-redesign/U-Notifiche.png) | |
| [Account e backup](../assets/settings-redesign/U-Account.png), [Recupero](../assets/settings-redesign/U-Recupero.png), [Dispositivi](../assets/settings-redesign/U-Dispositivi.png), [Hub di casa](../assets/settings-redesign/U-HubCasa.png) | |
| [Privacy e blocchi](../assets/settings-redesign/U-Privacy.png) | "Badge di hub di cui non fai parte" replaces the trusted-issuers page and says what trusting a hub means; trust is added from an unverified badge, removed here. |
| [Aiuto e informazioni](../assets/settings-redesign/U-Aiuto.png) | |

## Hub settings

Menu: **HUB** Scheda dell'hub, Comportamento, Tema e lingue, Visibilità ·
**INGRESSO** Chi può entrare, Inviti, Questionario, Richieste · **PERSONE**
Membri, Ruoli, Badge e stemma, Certificati · **MODERAZIONE** Segnalazioni, Ban,
Blocco raid, Registro attività · **CONTENUTI** Emoji, Sticker, Soundboard,
Allegati · **COLLEGAMENTI** Alleanze, Altri hub, Programmi, Integrazioni.

| Screen | What is new |
|---|---|
| [Scheda dell'hub](../assets/settings-redesign/H-Scheda.png) | The hub card edited in place, as the invite landing shows it, including the outgoing-webhook disclosure line. |
| [Comportamento](../assets/settings-redesign/H-Comportamento.png) | Gained the farewell message, then lost it: removed on 2026-12-06 with the welcome banner's reasoning (decisions.md). |
| [Tema e lingue](../assets/settings-redesign/H-TemaLingue.png), [Visibilità](../assets/settings-redesign/H-Visibilita.png) | Visibilità holds the directory switch, which invite link the directory uses, the share link, and the widget. It has no tags or language of its own: the listing takes its tags, description and spoken languages from the hub card, and saving the card while the hub is listed submits the listing again, so the directory never shows stale card data (decided with the user 2026-12-06; Wavvon-server#554, Wavvon-discovery#40). |
| [Chi può entrare](../assets/settings-redesign/H-Ingresso.png) | The waiting-room text sits under the "Sala d'attesa" switch: plain text (the lobby shows it verbatim), a fixed-height field, and beside it a live preview of the waiting room (added 2026-12-06 with the user). |
| [Inviti](../assets/settings-redesign/H-Inviti.png), [Questionario](../assets/settings-redesign/H-Questionario.png), [Richieste](../assets/settings-redesign/H-Richieste.png) | "Link d'invito" everywhere; the welcome banner is gone (Wavvon-server#506, Wavvon-clients#576). Questionario redrawn 2026-12-06 with the user as two boxes, keeping "One form engine, two forms" (decisions.md): *Prima di entrare* is the application (read by a moderator in Richieste, turns approval on, gives no role) and *Dopo l'ingresso* the survey (each choice may give a role). |
| [Membri](../assets/settings-redesign/H-Membri.png), [Ruoli](../assets/settings-redesign/H-Ruoli.png), [un ruolo](../assets/settings-redesign/H-Ruolo.png) | Changed 2026-12-29 with the user, so the pictures are behind. A role is on three tabs, *Permessi*, *Aspetto* and *Membri*, under one Save; the list keeps its own page. Permissions are always in sections, closed at first, each with one switch for all of it; there is no short list of main ones any more. What the viewer does not hold is disabled with the reason. A role is dragged from group to group, `@everyone` is always under "Senza gruppo", and a group can also be made from a role's page. A new role starts with an empty name and is made by Save (Wavvon-clients#1225 to #1229, #1231). |
| [Badge e stemma](../assets/settings-redesign/H-Badge.png) | The crest is a section of this page and its levels are edited inline, replacing the third tab and level dialog of [hub-crest.md](hub-crest.md). |
| [Certificati](../assets/settings-redesign/H-Certificati.png), [Segnalazioni](../assets/settings-redesign/H-Segnalazioni.png), [Ban](../assets/settings-redesign/H-Ban.png), [Blocco raid](../assets/settings-redesign/H-Raid.png), [Registro attività](../assets/settings-redesign/H-Registro.png) | |
| [Emoji](../assets/settings-redesign/H-Emoji.png) | Its own page and its own permission (Wavvon-server#511). Each emoji shows its image and `:name:`; "Aggiungi" takes several files and names each from its file. |
| [Sticker](../assets/settings-redesign/H-Sticker.png), [un pacchetto](../assets/settings-redesign/H-Pacchetto.png) | "+ Nuovo pacchetto" opens the pack page: name, a drop area for many images at once, a grid with name and ×, an uploading tile and a refused tile with its reason, delete at the bottom. |
| [Soundboard](../assets/settings-redesign/H-Soundboard.png), [nuovo suono](../assets/settings-redesign/H-Suono.png) | Each sound shows its icon. A new sound is cut from any audio file on a waveform with start and end handles; the client converts it and uploads only the piece (Wavvon-clients#579). The maximum duration is a hub setting (Wavvon-server#510). |
| [Allegati](../assets/settings-redesign/H-Allegati.png) | |
| [Alleanze](../assets/settings-redesign/H-Alleanze.png) | One list: invitations received on top with Accept and Decline, then the alliances the hub is in. One "+ Aggiungi alleanza" button opens Create or Join with a code. |
| [un'alleanza](../assets/settings-redesign/H-Alleanza.png) | Hubs with their initials; alliance roles; shared channels as an add/remove list; settings; leave. See "Alliance roles" below. |
| [Altri hub](../assets/settings-redesign/H-AltriHub.png) | |
| [Programmi](../assets/settings-redesign/H-Programmi.png) | New. Each program with what it says about itself, its commands, its own role, and "Ha bisogno di:" with ✓ or Concedi per permission (Wavvon-server#507). Adding one: its public key, then its bound invite. |
| [Integrazioni](../assets/settings-redesign/H-Integrazioni.png) | Incoming and outgoing webhooks. The auto-moderation webhook is gone (Wavvon-server#508). |

## Alliance roles

Visitors from allied hubs stop borrowing `@everyone`'s permissions. Each
alliance carries a shared list of **alliance roles**:

- **The names belong to the alliance.** Anyone holding `alliances.manage` on
  any member hub adds, renames and removes them; every hub sees one list.
- **Who holds one is decided by the holder's home hub**, which vouches for it
  in what it signs for that member.
- **What a role may do is decided by the hub that owns the channel**, in that
  channel's permissions, next to its own roles. Any channel-scoped permission
  may be granted, moderation included. Hub-scoped permissions (ban, hub kick,
  roles, invites, settings) never are.
- **"Alleati"** is the base alliance role every visitor holds.

The per-share policies `voice_remote_join` and `forum_remote_write` become
ordinary channel permissions of these roles. A shared channel is only added or
removed. Rationale: [decisions.md](decisions.md), "Alliance roles". The server side
is built (Wavvon-server#512, capability `alliance.roles`).
