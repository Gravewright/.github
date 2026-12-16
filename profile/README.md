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

Gravewright **0.4.2** brings two ways to arrange the same table: floating windows
in Gravewright Mode or a fixed sidebar in Classic Mode. Compact dice results,
scene rolls and direct controls for light and sound ranges keep play on the map.

### Start your first table

Choose your platform ZIP from the [0.4.2 release](https://github.com/Gravewright/gravewright/releases/tag/v0.4.2),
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
[launcher guide](https://github.com/Gravewright/gravewright/blob/v0.4.2/docs/en/launcher.md) and platform requirements.

To invite players over your network or the internet, review network settings
and follow the [hosting guide](https://github.com/Gravewright/gravewright/blob/v0.4.2/docs/en/deployment.md).

### Available now: Gravewright 0.4.2 Alpha

- **Choose your layout.** Gravewright Mode and Classic Mode share the same tools, journals, clues and mind maps. Entry settings preview the layout immediately and offer condition styles and rendering quality.
- **Roll for the right audience.** `/roll` shares with the campaign; `/rs` shares with viewers of the current scene. Compact cards show the formula, matching die icon, result and expandable details.
- **Draw on the table.** Write text directly on the map, choose its font and color, and use drawing and measurement controls inside the shared tool windows.
- **Control what players see.** Door icons follow current vision; players need a nearby controlled token to operate them. Lights and light-emitting shaders can optionally reveal vision, respecting walls and fog.
- **Adjust the atmosphere in place.** Drag a selected light or scene sound's range on the map. Sound sources can grow louder as controlled tokens approach, or keep a constant volume inside their range.

Map Builder remains available with room drawing, object spray, twelve procedural
map types and an optional library of 985 top-down images from 18 credited sources.

Included artwork retains its authors, original files and licenses: most is CC0;
Warlock's Gauntlet uses CC BY 3.0 and Omnihunter uses CC BY-SA 3.0. See the
[complete credits and notices](https://github.com/Gravewright/gravewright/blob/v0.4.2/THIRD_PARTY_NOTICES.md).
2-Minute Tabletop is not included while permission is pending.

[Explore the editor](https://gravewright.com/#experience) ·
[Map Builder 0.4.2 guide](https://github.com/Gravewright/gravewright/blob/v0.4.2/docs/en/map-builder.md) ·
[MCP and ComfyUI](https://github.com/Gravewright/gravewright/blob/v0.4.2/docs/en/mcp.md)

Stop the VTT and back up `.env`, `data/` and local extensions together before
upgrading. From 0.4.1, use the native application or compatible updates in
**Administration → Updates**. Installations on 0.4.0 or earlier still require the
complete native platform package. The new entry-settings preference preserves
campaign content and previous interface choices. Reload browser tabs afterwards.
The updater uses an internal payload ZIP; replacing the graphical executable
requires the platform package with the application closed. The SDK remains `1.0.0`.

**[Download 0.4.2 and checksums](https://github.com/Gravewright/gravewright/releases/tag/v0.4.2)** ·
[Changes and migration](https://github.com/Gravewright/gravewright/blob/v0.4.2/docs/releases/0.4.2.md#english) ·
[Upgrade and recovery](https://github.com/Gravewright/gravewright/blob/v0.4.2/docs/en/upgrading.md) ·
[User guide](https://github.com/Gravewright/gravewright/blob/v0.4.2/docs/en/user-guide.md)

### Choose how you play

Use maps, tokens, dice, journals and cards to run your campaign. With the included
**PDF System**, bring a familiar sheet, map its fields and connect the character
to a token. Dedicated sheets and rules automation come from independent systems;
their coverage depends on the system you install.

Choose systems and modules through the signed
[Marketplace](https://github.com/Gravewright/marketplace), or use the documented
APIs to create tools for your group.

**[Translator 0.1.5](https://github.com/Gravewright/marketplace/releases/tag/gravewright.translator-v0.1.5)**
lets each player choose English, Brazilian Portuguese or Spanish for the
supported interface. English is the default. Independent modules can use the
same official translation API; names and stories written by your group remain yours.
This release includes translations for the new table and MapBuilder controls.

### Find your tools

| Project | What it brings to your table |
| --- | --- |
| [Gravewright VTT](https://github.com/Gravewright/gravewright) | The tabletop, installation guides and integration APIs. |
| [Marketplace](https://github.com/Gravewright/marketplace) | Signed releases of modules and systems. |
| [3D Dice](https://github.com/Gravewright/Gravewright-3D-Dice) | 3D dice for your rolls. |
| [Translator](https://github.com/Gravewright/translator) | Official interface localization and a shared translation API for independent modules. |
| [DnD 5e SRD](https://github.com/Gravewright/dnd-srd-5e) | One system package: [0.2.2](https://github.com/Gravewright/dnd-srd-5e/releases/tag/v0.2.2), with 2014/SRD 5.1 and 2024/SRD 5.2.1 rules, sheets, compendiums and combat automation. |
| [Savage Worlds Compatibility Package for Gravewright](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright) | One system package with editable character and NPC sheets, 13 empty item templates and SWADE automation: [0.1.4](https://github.com/Gravewright/marketplace/releases/tag/gravewright.savage-worlds-v0.1.4). |

DnD 5e SRD **0.2.2** includes 317 SRD 5.1 and 330 SRD 5.2.1 monsters, plus
2,535 item entries in partial, licensed collections. On VTT **0.3.8**, its
22 compendium packs appear in one folder with a subfolder per edition, and
initiative uses native batches. This version corrects supported automation for
AC, Constitution-based HP, protection items and other declared SRD features.

Install the signed [0.2.2 package from the Marketplace](https://github.com/Gravewright/marketplace/releases/tag/gravewright.5e-srd-v0.2.2),
or use the system release ZIP with the local system installer. Select **0.2.2**
in the table's **Settings → Extensions** and reload open tables. VTT **0.2.3**
and **0.3.7** remain supported, with a flat compendium list and the older
initiative path. Compendium content stays English; players can copy readable
items into editable sheets, while library imports remain GM-only. Existing
copies of corrected items may need to be added again from the compendium; see the
[release notes](https://github.com/Gravewright/dnd-srd-5e/blob/v0.2.2/docs/releases/0.2.2.md)
and [installation guide and automation limits](https://github.com/Gravewright/dnd-srd-5e#readme).

The free Savage Worlds package includes no compendiums or rulebook text. Its
**0.1.4** guide documents installation on **VTT 0.2.3** through **Systems** and the
signed Marketplace. Select the complete system package for your table. Sheets,
item templates, assets and automation stay inside that system; the GM advances
combat from the table. Choose or create a native Action Deck in
**Extensions → Savage Worlds → Customize**, with three original deck styles
available. Its interface supports English, Brazilian
Portuguese and Spanish through the official Translator.
See the [SWADE installation guide](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright#readme).

The system guides document their supported host versions; check them before upgrading a system or the VTT.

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
