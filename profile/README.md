# Gravewright

**Your world. Your players. Your next great session.**

[English](https://github.com/Gravewright/.github/blob/main/profile/README.md) · [Português (Brasil)](https://github.com/Gravewright/.github/blob/main/profile/README.pt-BR.md)

Gravewright is a universal virtual tabletop for RPG campaigns: free, open source
and hosted by you. Prepare maps, gather your group in the browser and keep tokens,
character sheets, dice and campaign notes together in a world you control.

**[Explore Gravewright](https://gravewright.com)** · [Download](https://github.com/Gravewright/gravewright/releases/latest) · [Getting started](https://github.com/Gravewright/gravewright/blob/main/docs/en/getting-started.md)

### A place for your campaign

- **Set the atmosphere.** Build maps and scenes with lighting, fog, walls, audio and visual effects. Add Smart Objects that respond to interaction or movement.
- **Bring your characters.** Use PDF sheets or an independent game system, with characters connected to tokens on the board.
- **Keep the session moving.** Roll dice, share notes, draw cards and follow combat without leaving the table.
- **Carry the story forward.** Prepare sessions outside the table with journals, quests, clocks, clues and mind maps. Keep journal history and campaign notes together.
- **Make the table yours.** Host your own installation and extend it with systems and modules from the Marketplace.

Gravewright **0.6.2 Alpha** lets you draw openings and stairs between map floors,
keep hidden things in place, link players to their sheets and manage every
account of your installation.

### Start your first table

Choose your platform ZIP from the [0.6.2 release](https://github.com/Gravewright/gravewright/releases/tag/v0.6.2),
verify its SHA-256 and extract the complete folder. Open the launcher and click
**Prepare and start**, then create your administrator account in the browser.

| Platform | Launcher |
| --- | --- |
| Windows x64 | `Gravewright.exe` |
| Linux x64 | `Gravewright.AppImage` |
| macOS Intel / Apple Silicon | `Gravewright.app`, from the package for your architecture |

The launcher shows progress, starts and stops the VTT and offers logs,
verification, repair, language, port and access to updates. Missing dependencies
need internet on first preparation. Configuration, campaigns and managed tools
stay inside the extracted installation. Keep the executable beside the project.

AppImage requires glibc 2.35+ and FUSE. macOS requires 13.5 or newer; Intel
preparation also needs Apple's Command Line Tools. Packages are unsigned and
macOS packages are not notarized. The complete Linux ZIP includes the AppImage
and its required application files; Linux ARM64 has no graphical package yet. See the
[launcher guide](https://github.com/Gravewright/gravewright/blob/v0.6.2/docs/en/launcher.md) and platform requirements.

To invite players over your network or the internet, review network settings
and follow the [hosting guide](https://github.com/Gravewright/gravewright/blob/v0.6.2/docs/en/deployment.md).

### Available now: Gravewright 0.6.2 Alpha

- **Build a connected location.** Floors use the existing Scenes directory, with their own maps, grids, content and access. Add an existing map, an empty map, an upload, a Map Builder map or a Universal VTT import.
- **Draw the openings.** Drag a rectangle or click a polygon where the hole is. A token that enters falls to the floor below, and players see through it only what walls, fog, range and permissions allow.
- **Draw the stairs.** Mark where they leave and where they arrive. They work in both directions and take the player along.
- **Hide things in place.** Hidden tokens, images and drawings stay in the game at 30% opacity for the GM and are never sent to the players.
- **Play as the character.** Link each player to a sheet from the participants list, and the chat shows the character's name. Expel a player from the same list.
- **Control the accounts.** Settings → Users creates, edits, blocks and deletes the accounts of your installation.
- **Keep the encounter.** Related floors share combat without replacing tokens, rounds or turns. Players receive only the combatants they may see.
- **Preserve existing campaigns.** Legacy levels remain accessible and convert only after an explicit confirmation. Removing a floor relationship keeps the map and its contents.

The project is in feature freeze while preparing its first stable release. The
API is not frozen. This patch remains **Alpha**; the freeze is not a stability
announcement. See the [floor guide](https://gravewright.com/wiki/en/floors.html).

Map Builder remains available with room drawing, object spray, twelve procedural
map types and an optional library of 985 top-down images from 18 credited sources.

Included artwork retains its authors, original files and licenses: most is CC0;
Warlock's Gauntlet uses CC BY 3.0 and Omnihunter uses CC BY-SA 3.0. See the
[complete credits and notices](https://github.com/Gravewright/gravewright/blob/v0.6.2/THIRD_PARTY_NOTICES.md).
2-Minute Tabletop is not included while permission is pending.

[Explore the editor](https://gravewright.com/#map-builder) ·
[Map Builder guide](https://github.com/Gravewright/gravewright/blob/v0.6.2/docs/en/map-builder.md) ·
[MCP and ComfyUI](https://github.com/Gravewright/gravewright/blob/v0.6.2/docs/en/mcp.md)

Stop the VTT and back up `.env`, `data/` and local extensions together before
upgrading. From 0.4.2, use the native application or compatible updates in
**Administration → Updates**. Installations on 0.4.0 or earlier still require the
complete native platform package. The update applies its database migrations by
itself. Reload browser tabs afterwards.
The updater uses an internal payload ZIP; replacing the graphical executable
requires the platform package with the application closed. The browser module API is `1.0.1`. Packages for the previous API must be
ported; stored data is retained. See the [module migration guide](https://github.com/Gravewright/gravewright/blob/v0.6.2/docs/en/module-upgrade.md).

**[Download 0.6.2 and checksums](https://github.com/Gravewright/gravewright/releases/tag/v0.6.2)** ·
[Changes and migration](https://github.com/Gravewright/gravewright/blob/v0.6.2/docs/releases/0.6.2.md#english) ·
[Upgrade and recovery](https://github.com/Gravewright/gravewright/blob/v0.6.2/docs/en/upgrading.md) ·
[User guide](https://github.com/Gravewright/gravewright/blob/v0.6.2/docs/en/user-guide.md)

### Choose how you play

Use maps, tokens, dice, journals and cards to run your campaign. With the included
**PDF System**, bring a familiar sheet, map its fields and connect the character
to a token. Dedicated sheets and rules automation come from independent systems;
their coverage depends on the system you install.

Choose systems and modules through the signed
[Marketplace](https://github.com/Gravewright/marketplace), or use the documented
APIs to create tools for your group.

**[Translator 0.2.2](https://github.com/Gravewright/translator/releases/tag/v0.2.2)**
provides English, Brazilian Portuguese and Spanish interface catalogs, including
the floor, opening and stair controls. English is the default. Authored campaign
text is not translated automatically.

### Find your tools

| Project | What it brings to your table |
| --- | --- |
| [Gravewright VTT](https://github.com/Gravewright/gravewright) | The tabletop, installation guides and browser module API. |
| [Marketplace](https://github.com/Gravewright/marketplace) | Signed packages and their declared host compatibility. |
| [3D Dice](https://github.com/Gravewright/Gravewright-3D-Dice) | Optional animated dice. |
| [Translator](https://github.com/Gravewright/translator) | Official interface localization and extension translation API. |
| [DnD 5e SRD](https://github.com/Gravewright/dnd-srd-5e) | One independent system package with its own sheets, licensed compendiums and rules automation. |
| [Savage Worlds Compatibility Package for Gravewright](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright) | One independent compatibility package with sheets and automation; no rulebook text or compendiums. |

Check each package's current release and declared host/API compatibility before
installing it. Modules export `setup(api)` and run in the browser; Python/Django
packages are no longer an extension interface. New RPG systems ship their sheets,
items, rules, translations and assets together in one package.

### Help shape the next session

Share feedback from your table, [report a problem](https://github.com/Gravewright/gravewright/issues)
or help improve translations, accessibility and documentation. Developers can
[build integrations](https://github.com/Gravewright/gravewright/blob/main/docs/en/api.md)
and [create modules](https://github.com/Gravewright/gravewright/blob/main/docs/en/modules.md).
See the [contribution guide](https://github.com/Gravewright/gravewright/blob/main/CONTRIBUTING.md)
and [security policy](https://github.com/Gravewright/gravewright/blob/main/SECURITY.md).

The core uses **GPL-3.0-only** with an
[Independent Module Permission](https://github.com/Gravewright/gravewright/blob/main/LICENSE-EXCEPTION).
Independently written modules may use any license, including proprietary licenses.
Copies and modifications of core implementation code remain subject to its license.
See the [licensing policy](https://github.com/Gravewright/gravewright/blob/main/LICENSING.md)
and [third-party notices](https://github.com/Gravewright/gravewright/blob/main/THIRD_PARTY_NOTICES.md).
