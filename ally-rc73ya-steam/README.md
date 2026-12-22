# ROG Xbox Ally · Steam Input

A CSS Loader theme for Bazzite that shows the ROG Xbox Ally in Steam’s controller layout editor while preserving PlayStation prompts when you switch to a DualSense.

**AI disclosure — This adaptation was made 100% with AI (OpenAI Codex).** Codex produced the changes, documentation and package. The device owner tested the result on real hardware. The original artwork and base theme come from [Handheld Controller Glyphs](https://github.com/victor-borges/handheld-controller-glyphs) by Victor Borges.

[Download the installable ZIP (v1.1)](https://github.com/wartorias/rog-xbox-ally-steam-input/raw/refs/heads/main/downloads/ROG-Xbox-Ally-Steam-Input-v1.1.zip) · [Report a problem](https://github.com/wartorias/rog-xbox-ally-steam-input/issues)

## New in v1.1

Steam’s **Quick Settings** now shows **M2** on the left (L4) and **M1** on the right (R4). The unused L5 and R5 rows are hidden. Trackpad settings and game bindings stay unchanged.

This screen uses a separate four-button grid. The rule matches Steam Deck-style paddle icons, so it can also affect other devices using that same grid. Disable the theme when editing a device that needs all four paddles.

## What changes

Steam can identify the built-in controller as a ROG Xbox Ally and still show a generic controller drawing. This theme uses the Ally artwork within Steam’s `.controller_rog_ally` layout. It leaves navigation prompts under Steam’s control.

The diagram follows the controller **selected for editing**. The footer follows the controller **used to navigate**. You can see PlayStation prompts while editing your Ally layout. Select the DualSense in Steam to edit its layout.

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
