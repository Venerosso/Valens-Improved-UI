# Valen's Improved UI

Clean button icons and menu textures for the Windows version of **Phantasy Star Universe: Ambition of the Illuminus**, in three sets: **keyboard**, **Xbox** and **PlayStation**.

> **Made with AI.** The new buttons, partial cleanup work and documentation were made with Claude, Anthropic's AI model. The project owner directed the work, made the base texture sheets, cleaned up AI textures, remade textures from scratch and tested it in the game.

## Screenshots

These show the Xbox set in game.

| HUD | Menu icons |
| --- | --- |
| ![HUD with level and HP](docs/hud.png) | ![Menu icons](docs/menu-icons.png) |

| Weapon list | Item details |
| --- | --- |
| ![Weapon list with rank and weapon icons](docs/weapon-list.png) | ![Item details with LB and RB prompts](docs/item-details.png) |

**Action palette**

![Action palette with A, Y, X and RB prompts](docs/action-palette.png)

**Weapon ranks**

![Weapon icons and rank icons for a class](docs/weapon-ranks.png)

The sharp text for names, items and stats comes from a separate mod, [PSU HD Font Upscaler](https://github.com/Venerosso/PSU-HD-Font-Upscaler). It isn't included here.

## Download

Pick your button set. These files are for **Clementine**.

| Buttons | Download |
| --- | --- |
| Keyboard | [Improved-UI-Keyboard-Clem.zip](downloads/Improved-UI-Keyboard-Clem.zip) |
| Xbox | [Improved-UI-Xbox-Clem.zip](downloads/Improved-UI-Xbox-Clem.zip) |
| PlayStation | [Improved-UI-PlayStation-Clem.zip](downloads/Improved-UI-PlayStation-Clem.zip) |

## Install

### Clementine

1. Close the game.
2. Open the `Addon` folder in your Clementine game folder.
3. Make a new folder inside it, such as `Improved UI`.
4. Put the file from the zip, `866846b780cb87bcd54430c245e1f5e2`, in that new folder. Don't rename the file.

This doesn't overwrite any game files. To uninstall, delete the folder you made.

### Astrum

Astrum isn't supported right now. Its armor palette only works with the original `ga_window.nbl` and `ga_window_w.nbl`, so any version of this mod that replaces them turns it off.

**Already installed an older version on Astrum?** Close the game and put your original files back in `DATA` from your backup: `ga_window.nbl`, `ga_window_w.nbl`, `ga_title_w_AE.nbl` and `ga_window_cm_w.nbl`.

## What changes

The in-game menus, HUD and action palette. The title screen and character creation stay as they are.

No texture is larger than 1024×1024. The mod file is bigger than the original because the textures are saved uncompressed.

## Button layout

These files only change the pictures, not the controls. The icons assume this layout:

| Key | Xbox | PlayStation |
| --- | --- | --- |
| Enter | A | Cross |
| Backspace | B | Circle |
| Down arrow (action) | X | Square |
| Right arrow (action) | Y | Triangle |
| Z | LT | L2 |
| F12 | RT | R2 |
| Ctrl (in game) | LB / RB | L1 / R1 |
| Shift (in game) | LT / RT | L2 / R2 |

## Textures

The finished images are in [`textures/`](textures), named after the game textures they replace.

## Credits

- **SEGA** made Phantasy Star Universe and owns its game files and original artwork.
- **Weapon icons, menu icons, HUD lettering and emblem:** Eleriaqueen.
- **Base texture sheets, direction and in-game testing:** the project owner.
- **New buttons, cleanup and documentation:** made with Claude, Anthropic's AI model.
- **Fonts used for button lettering:** Exo 2, Michroma and Saira (SIL Open Font License 1.1).
- **Archive tools:** [gasetools](https://github.com/essen/gasetools).

## License

There is no open-source license on this repository, because it includes modified game files that belong to SEGA. This is a free, unofficial fan project, not affiliated with or endorsed by SEGA, Microsoft or Sony. See [NOTICE.md](NOTICE.md) for details.
