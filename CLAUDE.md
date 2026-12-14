# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Ckau-Book is a theme for the Batocera / RetroBat / EmuELEC build of EmulationStation (ES). The repo is declarative theme XML (`formatVersion` 7) plus binary assets: PNG/SVG art and logos, MP4 clips, WAV sounds, TTF fonts. There is no application code.

Upstream is `CkauNui/ckau-book`. The README sends users to the `master` zip (or ES's built-in theme updater), and there are no tags or version file. License is CC BY-NC-SA 4.0.

## Commands

There is no build, lint or test tooling. The only real test is ES loading the theme from its folder under `themes/`. On Batocera, see "Running on Batocera" below for the paths, the ES log and how to restart ES.

The one automated check available is XML well-formedness. It runs as-is in PowerShell and Git Bash. Keep it inline, because `*.py` is gitignored:

```
python -c "import glob,xml.etree.ElementTree as E
for f in glob.glob('**/*.xml',recursive=True):
    try: E.parse(f)
    except Exception as e: print(f,e)"
```

The expected baseline is exactly four failures: `_inc/elements/system.xml`, `_inc/views/grid.xml`, `_inc/views/GridDetails.xml` and `_inc/views/GridFanart.xml`. Each has a raw `&&` inside an `if=` attribute, which ES accepts. Any other failure is a real break. New expressions should use `&amp;&amp;`, as `gamesplash.xml` does.

## Architecture

### `theme.xml` is the only entry point, and include order matters

ES evaluates `theme.xml` per system. Everything else arrives through `<include>`, in order. Elements are keyed by view + tag + `name`, and a later definition merges over an earlier one property by property. That is why most files set only two or three properties on an element that is fully declared elsewhere.

The order in `theme.xml`:

1. Variables (fonts, `wideScreen`), then `translations.xml`, `syscolors.xml`, `synonyms.xml`.
2. The `colorset` subset, which supplies `${baseColor}` and the other menu accent variables.
3. Base elements: `_inc/elements/menu.xml`, `screen.xml`, `system.xml`.
4. `_inc/layouts/${system.theme}.xml`, then `_inc/layouts/${synonym}.xml`.
5. System-view subsets: `systemview` (carousel style), `systembackground` (animation mode), `sysbgcolor` (colour mode).
6. Gamelist views, `common.xml` first.
7. `_inc/presets/${system.theme}.xml`.
8. Option subsets placed after views and presets so they can override them (`gamelistbgcolor`, `scrollSpeed`, `boxsource`, `videoloop` and others).
9. `ScrollSound.xml` and the `tinyScreen` override.

### Per-system content is looked up by name

`${system.theme}` (the system's short name, such as `snes`) selects everything system-specific. `_inc/elements/synonyms.xml` sets `${synonym}` for names that differ between Batocera and RetroBat, and most lookups try it as a fallback.

| What | Where | Synonym fallback |
| :-- | :-- | :-- |
| Texts and video-box placement | `_inc/layouts/<name>.xml` | yes |
| Background colour | a `<sysColor if=…>` line in `_inc/elements/syscolors.xml` | no; aliases are listed in the `if` with `\|\|` |
| Art | `_inc/arts/<name>.png`, plus `us/` and `jp/` | yes |
| Logo | `_inc/logos/<name>.png` or `.svg`, plus `-w`, `-<lang>`, `us/`, `jp/`, `collections/` | yes |
| Video | `_inc/videos/<name>.mp4` | yes |
| Preset | `_inc/presets/<name>.xml` | no |

Where an element has several `<path>` lines, they are fallback candidates. The ordering (bundled art, then addon 4K art, then `-<lang>` variants) implies that the last one whose file exists wins; this is inferred from the files, not confirmed against ES.

About 40 layouts, including the oddly named `_inc/layouts/.xml`, contain only an empty `<theme>`. Fifteen are keys in `synonyms.xml` (such as `astrocde`), so the real content loads through the synonym include; the rest are not referenced there. Leave them all in place.

### System view

- `_inc/elements/system.xml` declares the shared elements (`sysart`, `videobox`, `sysbg-*`, `TextDate`, `TextManufacturer`, `TextName`, `TextVariant`, `TextDesc`) with geometry and fonts but no content.
- Each layout fills in the text and positions `videobox` and `sysbg-video` to match the screen area in that system's art, which is drawn above the video. Text is English by default with `<text lang="…">` siblings for ru, pl, it, fr, es, pt and de. Regional variants use `region="us|jp|eu"`.
- `_inc/systemviews/` holds the carousel styles (the `*_anim` files include their static counterpart) and the background behaviours (`animate`, `noanimate`, `noanimatenovideo`, `animatetransparent`, `textlist`).
- `_inc/systemcolors/` holds the colour modes. `colorful.xml` is the base and also carries the system-view logo `<path>` list and the help-bar and clock colours. `blackful`, `greyful` and `lightful` include it, and `darkful` includes `blackful`.

### Gamelist views

`basic`, `detailed`, `grid` and `gamecarousel` are ES's built-in views. `_inc/views/common.xml` is the shared base for all four: background, fanart, logo candidates, and hiding the stock `md_*` elements.

Every other view is a `<customView name="X" inherits="…" displayName="${…}">` in `_inc/views/X.xml`. Inheritance runs several levels deep, for example `WallpapersHeroesFullListHor` → `WallpapersHeroesListHor` → `detailed`, so check the parents before deciding an element is missing. The default view is `WallpapersHeroes`, set by `<theme defaultView>` in `theme.xml`.

Presets are per-system tweaks loaded after all views. They change `defaultView` (`library.xml` switches to `Icons`), adjust a customView for one system (cartridge and CD animations, grid sizes), or declare a system-only option (`ps3.xml` and `psn.xml` add `ps3overlay`).

### User options (subsets)

Each `<subset>` becomes a theme option in ES's settings. They are wired in two ways:

- The chosen `<include>` pulls in a file (`colorset`, `systemview`, `sysbgcolor`, `helpsystem`).
- The includes are empty and elements elsewhere are gated with `ifSubset="name:value"` (`addons`, `hotkey-help`, `cheevos-avatar`). `scrollSpeed` does both.

Subsets are also declared outside `theme.xml`: `contentBack` in `_inc/views/Content.xml` and `ps3overlay` in the two presets.

Four `appliesTo="…"` lists enumerate gamelist view names by hand: `scrollSpeed` and `boxsource` in `theme.xml`, and `ps3overlay` in `_inc/presets/ps3.xml` and `psn.xml`. Adding, renaming or removing a view means revisiting all four.

### Strings

`_inc/elements/translations.xml` has nine `<variables>` blocks: the default (English) and `lang="ru|it|pl|fr|de|es|pt|ko"`. Every `displayName="${…}"` resolves here. The blocks are not equally complete, and `ko` is the shortest. `${lang}` also selects localized assets such as `<logo>-ru.png` and `hotkey-help/gamesplash-ru.png`.

### Addons

The optional packs (4K art, videos) are separate repos installed in a sibling folder, `themes/ckau-book-addons/`, so theme updates don't wipe them. Paths climb out of the theme (`./../../../ckau-book-addons/_inc/…` from `_inc/elements/`) and are always gated with `ifSubset="addons:yes"`.

### Splash screens

- `splash.xml` is the loading splash. It is standalone: it does not include `theme.xml`, redeclares `colorset` and hard-codes font paths.
- `gamesplash.xml` is the game-launch screen. It includes `${themePath}/theme.xml`, so theme variables and subsets are available.
- `splash_old.xml` and `gamesplash_old.xml` are legacy.

## Recipes

### Add a system

The pattern comes from commit `3d0e747e`.

1. Create `_inc/layouts/<name>.xml`, copied from a system with similar hardware. Set the texts and the video-box geometry, including the `16/10`, `4/3` and `21/9` overrides.
2. Add one `<sysColor if="${system.theme} == '<name>'">` line to `_inc/elements/syscolors.xml`.
3. Add the assets: `_inc/arts/<name>.png`, `_inc/logos/<name>.png` (plus `<name>-w.png`, which gamelist views pick up when present) and optionally `_inc/videos/<name>.mp4`.
4. If the name is an alias of an existing system, add a `<synonym>` line in `synonyms.xml` instead of duplicating files, and OR the alias into the existing `sysColor` `if`, because colours have no synonym fallback. Presets are not inherited through synonyms either.
5. Optionally add `_inc/presets/<name>.xml`.

Art, logos and videos are binary assets that can't be generated here. Write the XML and list the assets that are still missing.

### Add a gamelist view

1. Create `_inc/views/<Name>.xml` with a `<customView name="<Name>" inherits="…" displayName="${…}">`.
2. Add the `<include>` to the "Game views" block in `theme.xml`, above the presets include.
3. Add the `displayName` variable to the default block and each language block in `translations.xml`.
4. Add `<Name>` to each `appliesTo` list whose option should apply to it. The lists differ on purpose: `scrollSpeed` omits `basic` and `grid`, and `boxsource` omits `basic`.
5. Check `_inc/systemcolors/dynamic.xml` and `_inc/elements/videoLoop.xml`, which also list customViews by name.

## Running on Batocera

Themes live in `/userdata/themes/<folder>`, and the folder name is the theme's name in Main menu → User interface settings → Theme set. Nothing in the XML hard-codes the folder name, and the addons path (`../ckau-book-addons`) works from any folder in `/userdata/themes/`. Keep this fork in its own folder, such as `ckau-book-switch2`, because Batocera's theme downloader manages `/userdata/themes/ckau-book` and can overwrite local changes there.

To install or refresh the fork's `switch2` branch, which unpacks to `ckau-book-switch2`:

```
curl -L https://github.com/KarlGorgoglione/ckau-book/archive/refs/heads/switch2.tar.gz | tar -xz -C /userdata/themes
```

- **Log:** ES writes `/userdata/system/configs/emulationstation/es_log.txt`, and the previous run's log is `es_log.0.txt`. Theme load errors such as bad XML or a missing include show up there.
- **Restart ES from a shell:** `batocera-es-swissknife --restart` kills ES, and Batocera starts it again.
- **Theme choice:** selecting the theme folder under Theme set is done in the ES menu, so ask the user to do it.

### The `switch2` system

Batocera defines no `switch2` system. As of December 2026 it ships no Switch or Switch 2 emulator either, so the theme's `switch2` entry only appears once a system is declared by hand. It then displays, but games do not launch.

1. Write `/userdata/system/configs/emulationstation/es_systems_switch2.cfg`:

   ```xml
   <?xml version="1.0"?>
   <systemList>
     <system>
       <fullname>Nintendo Switch 2</fullname>
       <name>switch2</name>
       <manufacturer>Nintendo</manufacturer>
       <release>2025</release>
       <hardware>console</hardware>
       <path>/userdata/roms/switch2</path>
       <extension>.xci .nsp</extension>
       <command>batocera-launch %CONTROLLERSCONFIG% -system %SYSTEM% -rom %ROM% -gameinfoxml %GAMEINFOXML% -systemname %SYSTEMNAME%</command>
       <platform>switch</platform>
       <theme>switch2</theme>
     </system>
   </systemList>
   ```

   Match `<command>` to the installed release by copying it from an existing system: `grep -m1 '<command>' /usr/share/emulationstation/es_systems.cfg`. Current releases use `batocera-launch …` as above, and older ones use `emulatorlauncher …`. `<theme>switch2</theme>` is what selects `_inc/layouts/switch2.xml` and the other `switch2` assets. `<platform>` is only used for scraping, and ES has no Switch 2 platform, so it is `switch`.
2. Run `mkdir -p /userdata/roms/switch2` and put at least one `.xci` or `.nsp` file in it. ES hides systems with no games.
3. Restart ES, and have the user select the theme folder under Theme set if it is not already selected.
4. Check that Nintendo Switch 2 appears in the system view with the red background, the TV-and-dock art and the video playing in the TV, and that `es_log.txt` has no errors mentioning `switch2`.

Do not add a `switch2` → `switch` synonym. The synonym layout loads after the system's own, so it would overwrite the Switch 2 texts and add Switch 1's `sysbg-fix` mask.

## Conventions and gotchas

- **Formatting:** tabs, UTF-8 without BOM, and `<formatVersion>7</formatVersion>` in nearly every file. The index is LF (`* text=auto`); a checkout with `core.autocrlf=true` has CRLF in the working tree. Comments are bilingual Russian and English; keep both.
- **Geometry:** positions and sizes are 0–1 fractions of the screen. Aspect-ratio variants are per-property (`if="${screen.ratio} == '4/3'"`, also `16/10` and `21/9`), and 320×240 screens use `tinyScreen="true"` and `_inc/systemviews/tinyscreen.xml`. New geometry needs the same overrides as its neighbours.
- **Three interpolation forms:** `${name}` is used for theme variables and built-ins (`${system.theme}`, `${screen.ratio}`, `${lang}`, `${themePath}`) in paths, `<include>` and `if=`. `{game:…}` and `{system:…}` (with a colon) are runtime bindings in `<text>`, `<path>` and `<visible>`, with functions such as `firstfile()`, `exists()`, `empty()` and `contains()`. Dotted braces (`{system.theme}`, `{system.collection}`, `{global.cheevos}`) appear in some `if=` attributes, sometimes mixed with `${…}` in one expression. Copy the nearest existing example instead of assuming one rule.
- **Paths:** both file-relative (`./../images/space.png` from `_inc/elements/`) and root-style (`./_inc/images/…` in `_inc/elements/screen.xml`) paths exist. Use `${themePath}/_inc/…` for new ones.
- **A file existing does not mean it is live.** Many views and system views are commented out in `theme.xml` (`ModernGrid`, `Wallpapers`, `WallpapersCarousel`, `Vertically50*`, `Test`, `art_169`, `cinematic*`). `*_old.xml`, `_inc/presets/cd_old/` and duplicates such as `players OLD.ttf` or `… — копия.jpg` are leftovers. Check `theme.xml` before editing a view, and don't tidy leftovers unasked.
- **`_inc/layouts` is about 560 files and 4 MB, mostly prose.** Grep it instead of reading it. Element names are uniform across layouts.
- **Collections:** `collections.info` lists the custom collection names the theme supports. Their logos live in `_inc/logos/collections/<Name>.png`, and names contain spaces. Auto collections are ordinary systems named `auto-*`.
- **Git:** `.gitignore` excludes `*.py` and `*.backup`, so helper scripts are never tracked.
