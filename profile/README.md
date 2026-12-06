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

Gravewright **0.4.0** brings a portable graphical launcher, procedural maps,
MCP assistant editing and optional ComfyUI image generation.

### Start your first table

Choose your platform ZIP from the [0.4.0 release](https://github.com/Gravewright/gravewright/releases/tag/v0.4.0),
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
macOS packages are not notarized. The source ZIP includes terminal installers,
also supporting Linux ARM64. See the
[launcher guide](https://github.com/Gravewright/gravewright/blob/v0.4.0/docs/en/launcher.md) and platform requirements.

To invite players over your network or the internet, review network settings
and follow the [hosting guide](https://github.com/Gravewright/gravewright/blob/v0.4.0/docs/en/deployment.md).

### Available now: Gravewright 0.4.0 Alpha

- **Generate and edit maps.** Twelve map types, seeds, variants and per-type assets. Everything beyond the base ground is optional; closed maps can have an entrance and water terrain accepts a coverage percentage.
- **Prepare with the assistant.** Campaign-scoped MCP tools edit maps, swap assets, place lights and effects, configure Smart Objects using presets or nodes and update the linked scene.
- **Use your images.** Import images and optionally connect ComfyUI to generate assets with approved workflows. Models, ComfyUI and AI subscriptions are configured separately.
- **Configure through the interface.** Installation preferences live in the VTT and `data/configuration.json`. Recognized legacy `.env` settings migrate with a private recovery copy.

[Watch the new 0.4.0 demonstration](https://gravewright.com/#experience) ·
[Map Builder](https://github.com/Gravewright/gravewright/blob/v0.4.0/docs/en/map-builder.md) ·
[MCP and ComfyUI](https://github.com/Gravewright/gravewright/blob/v0.4.0/docs/en/mcp.md)

This release adds five assistant migrations and one that activates language
packages in existing tables while preserving explicit selections. Stop the VTT,
back up `.env`, `data/` and local extensions together and upgrade through the
installer or **Administration → Updates**. Reload browser tabs afterwards.
The updater uses the source ZIP; replacing the graphical executable requires
the platform package with the application closed. The SDK remains `1.0.0`.

**[Download 0.4.0 and checksums](https://github.com/Gravewright/gravewright/releases/tag/v0.4.0)** ·
[Changes and migration](https://github.com/Gravewright/gravewright/blob/v0.4.0/docs/releases/0.4.0.md) ·
[User guide](https://github.com/Gravewright/gravewright/blob/v0.4.0/docs/en/user-guide.md)

### Choose how you play

Use maps, tokens, dice, journals and cards to run your campaign. With the included
**PDF System**, bring a familiar sheet, map its fields and connect the character
to a token. Dedicated sheets and rules automation come from independent systems;
their coverage depends on the system you install.

Choose systems and modules through the signed
[Marketplace](https://github.com/Gravewright/marketplace), or use the documented
APIs to create tools for your group.

**[Translator 0.1.4](https://github.com/Gravewright/marketplace/releases/tag/gravewright.translator-v0.1.4)**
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
