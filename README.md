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

Pick your server and your button set:

| Buttons | Clementine | Astrum |
| --- | --- | --- |
| Keyboard | [Improved-UI-Keyboard-Clem.zip](downloads/Improved-UI-Keyboard-Clem.zip) | [Improved-UI-Keyboard-Astrum.zip](downloads/Improved-UI-Keyboard-Astrum.zip) |
| Xbox | [Improved-UI-Xbox-Clem.zip](downloads/Improved-UI-Xbox-Clem.zip) | [Improved-UI-Xbox-Astrum.zip](downloads/Improved-UI-Xbox-Astrum.zip) |
| PlayStation | [Improved-UI-PlayStation-Clem.zip](downloads/Improved-UI-PlayStation-Clem.zip) | [Improved-UI-PlayStation-Astrum.zip](downloads/Improved-UI-PlayStation-Astrum.zip) |

## Install

### Clementine

1. Close the game.
2. Open the `Addon` folder in your Clementine game folder.
3. Make a new folder inside it, such as `Improved UI`.
4. Put the file from the zip, `866846b780cb87bcd54430c245e1f5e2`, in that new folder. Don't rename the file.

This doesn't overwrite any game files. To uninstall, delete the folder you made.

### Astrum

> **Temporary method.** This is only for Astrum, and only until Astrum releases its mod support. It replaces game files, so make a backup first.

1. Close the game.
2. In the game's `DATA` folder, copy these files somewhere safe as a backup:
   `ga_window.nbl`, `ga_window_w.nbl`, `ga_title_w_AE.nbl`, `ga_window_cm_w.nbl`
3. Copy the four files from the zip into `DATA` and replace the originals.

To uninstall, put your backup files back.

## What changes

| Where it shows | Clementine | Astrum |
| --- | --- | --- |
| In game | Yes | Yes (`ga_window.nbl`, `ga_window_w.nbl`) |
| Title screen | No | Yes, English widescreen only (`ga_title_w_AE.nbl`) |
| Character creation | No | Yes, English widescreen only (`ga_window_cm_w.nbl`) |

No texture is larger than 1024×1024. Some files are bigger than the originals because the textures are saved uncompressed.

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
| Ctrl + arrows (title and character screens) | Right stick | Right stick |
| Shift + arrows (title and character screens) | Left stick | Left stick |

## Textures

The finished images are in [`textures/`](textures), named after the game textures they replace. `charamake01` and `charamake03` come in two versions, one for the title screen and one for character creation.

## Credits

- **SEGA** made Phantasy Star Universe and owns its game files and original artwork.
- **Weapon icons, menu icons, HUD lettering and emblem:** Eleriaqueen.
- **Base texture sheets, direction and in-game testing:** the project owner.
- **New buttons, cleanup and documentation:** made with Claude, Anthropic's AI model.
- **Fonts used for button lettering:** Exo 2, Michroma and Saira (SIL Open Font License 1.1).
- **Archive tools:** [gasetools](https://github.com/essen/gasetools).

## License

There is no open-source license on this repository, because it includes modified game files that belong to SEGA. This is a free, unofficial fan project, not affiliated with or endorsed by SEGA, Microsoft or Sony. See [NOTICE.md](NOTICE.md) for details.
