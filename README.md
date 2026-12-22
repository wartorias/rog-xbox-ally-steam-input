# ROG Xbox Ally · Steam Input

**See your Xbox Ally in Steam’s layout editor and keep PlayStation button prompts when you pick up a DualSense.** This CSS Loader theme also replaces Steam’s four rear-button slots with the two buttons on the handheld.

[Download v1.1 for CSS Loader](https://github.com/wartorias/rog-xbox-ally-steam-input/raw/refs/heads/main/downloads/ROG-Xbox-Ally-Steam-Input-v1.1.zip) · [Installation](#install) · [Report a problem](https://github.com/wartorias/rog-xbox-ally-steam-input/issues)

**Do I need Handheld Controller Glyphs?** No. You need **Decky Loader** and **CSS Loader**. The ZIP includes the artwork and icons. If you already have Handheld Controller Glyphs, leave it disabled. You can keep it installed.

<p align="center">
  <img src="https://raw.githubusercontent.com/wartorias/rog-xbox-ally-steam-input/main/ally-rc73ya-steam/assets/asus/rog-xbox-ally/controller.svg" width="460" alt="Xbox Ally illustration used in Steam's controller layout editor">
</p>

## What you’ll see in Steam

| Where to look | What happened on our Ally | With this theme |
| --- | --- | --- |
| A game’s **View Layout** screen | Steam listed the ASUS ROG Ally but drew a generic Steam Controller. | The diagram shows the Xbox Ally, including its screen and physical button positions. |
| **Quick Settings → Back Grip Buttons** | Steam offered L4, R4, L5 and R5 for two physical buttons. | **M2** appears on the left and **M1** on the right. L5 and R5 are hidden. |
| Navigation prompts after switching to a DualSense | The original theme kept showing Xbox icons. | Steam can show PlayStation symbols again, including × and ○. |

Try this with both controllers connected. Open the Ally layout, then use the DualSense to navigate. The footer should switch to PlayStation symbols while the diagram still shows the Ally. **The footer follows your hands. The diagram follows the controller you chose to edit.** Select the DualSense tab to see its layout.

## Where did this come from?

The owner wanted the controller experience they remembered from Bazzite 43. We developed this adaptation on **Bazzite 45**. **No files were copied from Bazzite 43 or Handheld Daemon (HHD).** We could not establish which part of the older setup produced that appearance.

- **Already on the handheld:** [Handheld Controller Glyphs v2.1](https://github.com/victor-borges/handheld-controller-glyphs) by Victor Borges, a theme for CSS Loader. We reused its Xbox Ally drawing, button artwork and relevant CSS under the MIT license.
- **Changed here:** The original theme applied replacements across controller types. We scoped the layout artwork and icons to Steam’s `.controller_rog_ally` view so the DualSense can use Steam’s own prompts. Version 1.1 adds a separate rule for the rear-button grid in Quick Settings.
- **Separate device setup:** On our unit, OpenGamepadUI had been emulating a DualSense Edge. Switching the InputPlumber target to `deck-uhid` made Steam identify the integrated controller as a ROG Xbox Ally. The theme only changes what Steam draws. It does not configure emulation, remap M1/M2, restore HHD, change the physical menu shortcuts or modify in-game prompts.

**AI disclosure:** This adaptation was made **100% with AI (OpenAI Codex)**. Codex wrote the changes, documentation and packaging. The owner tested the result on physical hardware. The original artwork and base theme are credited to Victor Borges.

## Before installing

Check the name of the built-in controller in Steam. If it appears as a DualSense or generic Xbox controller, resolve device identification first. Installing CSS alone cannot change that name.

The Quick Settings rule matches a four-button grid with Steam Deck-style icons. If you edit another device with that same grid and need all four paddles, disable the theme temporarily. Trackpad settings and saved bindings are unchanged.

## Install

1. Install Decky Loader and CSS Loader with support for theme manifest version 9.
2. Disable the original **Handheld Controller Glyphs** theme and any overlapping glyph replacements.
3. In Desktop Mode, download the **installable ZIP** above. Extract it into `~/homebrew/themes/`. Keep the folder name exactly as supplied. If you already have a copy, move it outside the themes directory first.
4. Check that `~/homebrew/themes/ally-rc73ya-steam/theme.json` exists. Restart the device, open Decky → CSS Loader and enable **ROG Xbox Ally · Steam Input**. Save your preset if you use one.
5. Open a game's controller layout. Check the Ally diagram, then navigate with a Bluetooth DualSense and check the footer icons.

GitHub’s **Code → Download ZIP** includes the entire repository. If you downloaded that archive, copy only the `ally-rc73ya-steam` folder into your themes directory.

## Tested setup

| Component | Tested configuration |
| --- | --- |
| Handheld | ASUS ROG Xbox Ally RC73YA |
| OS | Bazzite Deck 45.20261221 |
| Input stack | InputPlumber 0.86.1 and OpenGamepadUI 0.46.1 |
| Virtual target | `deck-uhid`, identified by Steam as ROG Xbox Ally Controller |
| External controller | Sony DualSense over Bluetooth |

Other Ally models and Steam builds remain unverified. The drawing matches the Xbox Ally specifically. The packaged CSS also corrects four right-stick asset extensions to match the supplied SVG files.

## Troubleshooting

- **Generic diagram:** Confirm Steam recognizes the handheld as a ROG Ally. A virtual DualSense or generic Xbox device will not match this theme. Steam updates can also change CSS class names.
- **PlayStation icons still look like Xbox icons:** Check whether a CSS Loader preset re-enabled a global glyph replacement.
- **Physical buttons or in-game prompts:** This is a visual theme for Steam. It does not change InputPlumber profiles, button mappings, power management or artwork supplied by games.

To uninstall, disable the theme, move `ally-rc73ya-steam` out of `~/homebrew/themes/` and restart. Re-enable your previous theme if desired.

## Credits and license

Based on Handheld Controller Glyphs v2.1. Copyright © 2024 victor-borges. Distributed under the [MIT License](LICENSE). Independent community project.
