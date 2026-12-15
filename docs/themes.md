# Themes: one package for the look of the official client

**Status: designed, not built** (2026-11-14). Rationale in
[decisions.md](decisions.md), "Themes are packages for the official client;
the directory lists them in two sections". Replaces skins entirely: the skin,
the `.wavvonskin` format and its import are removed, not kept alongside
([custom-themes.md](custom-themes.md) is the record of what they were).

A theme changes how the official Wavvon client looks and sounds: colours,
icons, background, layout, font and sounds, installed and switched in one
click, shared as a file, and offered by a hub owner as that hub's default. It
contains **no code and no free CSS**: it describes choices from closed sets,
and the client applies them. That is what makes a stranger's theme safe to
install.

## 1. The package

A `.wavvontheme` file is a zip with `theme.json` at its root plus the files
it names.

```json
{
  "format": "wavvon.theme",
  "version": 1,
  "name": "Sakura Night",
  "author_pubkey": "ed25519:…",
  "description": "…",
  "colors": {
    "dark":  { "--accent": "#ff8fb1", "--bg": "#14101a" },
    "light": { "--accent": "#c2185b", "--bg": "#fff5f8" }
  },
  "icons":      { "mic": "icons/mic.svg", "settings": "icons/gear.png" },
  "background": { "image": "bg.webp", "fit": "cover", "dim": 0.45,
                  "panel_opacity": 0.82, "blur": 8 },
  "layout":     { "member_list": "left", "channel_list": "compact",
                  "tabs": "side", "density": "compact", "avatar_shape": "square" },
  "font":       "system",
  "sounds":     { "mention": "sounds/mention.ogg", "voice_join": "sounds/in.ogg" }
}
```

Every block is optional except `format`, `version`, `name` and `colors`.

- **`colors`**: one or both of `dark` and `light`, each a map of colour tokens
  over the built-in theme of the same name, with the value rules carried over
  from the retired skins ([custom-themes.md](custom-themes.md) §1, §7). With
  both, the client follows the system's light or dark setting unless the user
  pins one; with one, that one is used.
- **`icons`**: a closed set of icon names, each mapped to an SVG or a raster
  image in the zip. An unknown name is ignored. Icons are always rendered as
  images (`<img>` or a CSS mask), never inlined: inline SVG can run script.
  State styling (muted, deafened, live) stays the client's, so a replaced
  glyph never hides a state. The set as built (`iconRegistry.ts` in the
  clients repo) is 39 interface icons: `phone-off`, `mic`, `mic-off`,
  `deafen`, `screen-share`, `camera`, `camera-off`, `pin`, `search`,
  `members`, `link`, `flag`, `reply`, `edit`, `trash`, `settings`, `plus`,
  `close`, `chevron`, `expand`, `fullscreen`, `reset`, `forum`, `bell`,
  `bell-off`, `lock`,
  `paperclip`, `speaker`, `clock`, `whisper`, `cake`, `calendar`, `wave`,
  `reaction-add`, `messages`, `discover`, `mention`, `bookmark`, `menu`, `more`, `send`; the four channel types
  `channel-text`, `channel-voice`, `channel-forum`, `channel-spawner`; and 27
  channel glyphs, each `channel-` plus one of `chat`, `mic`, `headphones`,
  `speaker`, `video`, `music`, `game`, `film`, `book`, `star`, `heart`,
  `shield`, `crown`, `lock`, `key`, `bolt`, `home`, `globe`, `info`,
  `warning`, `person`, `group`, `trophy`, `rocket`, `tools`, `megaphone`,
  `news`.
- **`background`**: one image; `fit` is `cover`, `contain`, `tile` or
  `center`; `dim` (0 to 0.9) is a dark veil over it, `panel_opacity` (0.6 to
  1) lets it show through the panels, `blur` (0 to 20 px) is the frosted
  effect. The blur is applied to the image layer itself, not to the panels
  in front of it. An out-of-range number is pulled into range and an unknown
  `fit` falls back to `cover`.
- **`layout`**: each key takes one value from a closed list the client
  defines. An unknown key or value falls back to the default, so a theme made
  for a newer client still loads on an older one. New layout options are added
  over time, and every theme can use them. The user's own layout choices stay
  theirs: a theme sets defaults. The keys as built, default first:
  `member_list` (`right`, `left`, `hidden`), `channel_list` (`tree`,
  `compact`), `tabs` (`top`, `side`), `density` (`cozy`, `compact`),
  `avatar_shape` (`square`, `circle`).
- **`font`**: one of the fonts the client ships. Custom font files: later.
- **`sounds`**: a closed set of eight sound names, `message`, `mention`,
  `voice_join`, `voice_leave`, `mute`, `unmute`, `deafen`, `undeafen`, each
  mapped to an audio file in the zip. The user's sound volume and on/off
  settings still apply.
- **`preview`**: the path of an image in the zip, captured by the editor's
  "make preview" button. The gallery and a hub's directory listing show it.

The loader, the install and switch flow, the hub default and the directory
download are written once for both themes and [language packs](language-packs.md),
which use the same mechanism with a different package.

## 2. Limits

Zip at most 8 MB; background at most 2 MB; each icon at most 64 KB; each
sound at most 256 KB and 5 seconds. Images are PNG, WebP, JPEG or SVG; sounds
are Ogg, MP3 or WAV. Paths inside the zip are relative, with no `..`, no
absolute path and no links. Anything outside these rules rejects the whole
package with a message saying which rule. Files load from the package itself,
never from a URL: a remote file in a shared theme would tell a stranger's
server who uses it.

## 3. Accessibility

- **Contrast.** The editor measures text against its surfaces (and against
  the dimmed background, when there is one) and warns below WCAG AA. A
  warning, not a block; the gallery shows which themes pass.
- **System preferences win.** With "reduce transparency" the client ignores
  `panel_opacity` and `blur`; with "reduce motion" it drops animations. A user
  setting also turns blur or the background off on a slow device.

### Status colours and colour vision

Designed 2026-12-15 (Wavvon-clients#796; decisions.md, "Status colours are
a layer over any theme"). Status is told apart mostly by hue, and red against
green is the pair the commonest deficiencies merge.

- **The status tokens** are `--success`, `--warning`, `--danger`, the
  presence colours `--status-online`, `--status-away`, `--status-dnd`, and
  the hub marks `--trusted` and `--distrusted`. The last five default to the
  first three, so a theme that sets only those still works; they are their
  own tokens so that recolouring a badge never recolours every destructive
  button. Washes and hovers (`--danger-bg`, `--danger-hover`,
  `--distrusted-bg`) are derived with `color-mix`, never set apart.
- **A layer, not a theme variant.** Appearance gets a *Colour vision* choice
  beside the theme: *Theme colours* (default), *Red–green* (protanopia,
  deuteranopia: blue against orange) and *Blue–yellow* (tritanopia: teal
  against red), values from the Okabe–Ito set, one per mode. It applies over
  whichever theme is on, so no theme needs a variant per deficiency.
- **Custom colours.** Under the choice, *Customize* lists each status token
  with a colour picker for the mode on screen, starting from the palette's
  values; *Reset* drops one. Order of precedence: built-in, then the theme,
  then the palette, then the user's own colours. Stored in the prefs blob's
  `settings` map as `wavvon.statusColours` = `{palette, custom: {dark,
  light}}`, so it follows the identity to every device.
- **Themes may set the status tokens** like any other colour, which is how a
  colour-blind theme in the gallery ships right; a palette or a custom colour
  the user chose still wins.
- **Distinguishability.** The theme editor and the Customize panel simulate
  protanopia, deuteranopia and tritanopia (Machado 2009) on the pairs that
  must stay apart (success/danger, trusted/distrusted, online/dnd,
  online/away) and warn when a simulated pair falls below ΔE₀₀ 15. A
  warning, not a block, like the contrast check.
- **Colour is still never the only signal**: the shapes and words that carry
  each state stay (trusted outline against distrusted fill, the status words
  in menus).

## 4. Where a theme comes from

- **The user** imports a file, installs one from the directory, or builds one
  in the editor (the skin editor becomes the theme editor, with tabs for
  icons, background, layout and sounds). Export writes a `.wavvontheme`, and a
  "make preview" button captures the client with the theme applied, for the
  gallery. Installed themes live on the device and in the full backup;
  syncing them through the home hub comes later. Skins saved today are not
  migrated (alpha: no client data migrations).
- **The hub owner** keeps a collection of themes in the admin panel and marks
  one **in use** (see the decision "A hub keeps several themes, and wears one"
  in [decisions.md](decisions.md)). The hub validates each with the same
  rules and stores it. The one in use is served publicly at a URL that
  carries its hash, so browsers cache it for good and a change arrives at
  once; deleting it leaves the hub with none in use, and members see the
  default. The
  client served by that hub applies it before first paint; the user build
  applies it while that hub is open if the user turns that on. **The user's
  own choice always wins** over the hub's default. A hub that publishes
  itself to the directory can include its theme's preview in its listing.

## 5. The directory: two sections

- **Themes for the Wavvon client.** Signed `wavvon.theme` listings: the
  `theme.json` metadata, a preview image, and a download URL with its SHA-256.
  The official client shows this section in its theme picker, downloads the
  package, checks the hash, validates it and previews it before installing.
  A listing republished with the same author key and name is an **update**:
  the client offers it to whoever installed the earlier one.
- **Themes for other clients.** A signed listing with a name, the client it is
  for (free text) and a description written by the author, plus a link. The
  directory does not look inside it, and the official client does not show it.

The directory never hosts the packages: it lists them, the way it lists
clients.

The client reads the first section from
`GET {directory}/api/themes?q=&page=`:

```json
{
  "themes": [{
    "id": "…", "author_pubkey": "…", "name": "Sakura Night",
    "description": "…", "metadata": { "colors": { "dark": {}, "light": {} } },
    "preview_url": "https://…", "download_url": "https://…",
    "sha256": "…", "listed_at": 1763337600
  }],
  "total": 1
}
```

`description` and `preview_url` may be absent; `q` searches name and
description; `page` starts at 1, with 20 listings a page. A hub listing may also carry a signed
`theme_preview_url`, the preview of that hub's default theme, shown on its
card.
