# Seasons

Four light themes for [Orca](https://github.com/stablyai/orca), one for each season, with matching terminal palettes.

![Seasons cover: the name seasons and five color swatches per theme above one Orca window cut into four diagonal bands, one band per theme](images/cover.jpg)

Each theme colors the whole app: sidebar, editor, chat, diffs and syntax. Its terminal palette has the same name.

Seasons has no dark themes yet. Dark versions of all four are planned for a later release.

| Theme | Background | Text | Highlight |
|---|---|---|---|
| **Spring Meadow** | pale sky `#f3f9fb` | deep teal `#1b3940` | fresh grass green `#318c06` |
| **Summer Evening** | warm dusk beige `#f5f1ec` | forest green `#1f3315` | evening sky blue `#4984d0` |
| **Autumn Field** | dry grass parchment `#f5f3ea` | earth brown `#3d3222` | maple orange `#a64209` |
| **Winter Snowfield** | snow white `#eef3fb` | deep navy `#1a2a52` | red coat `#8b262e` |

The highlight is the color of the active tab line and of the terminal cursor.

## Install

Seasons requires Orca 1.4.246 or later. It contains theme files only and runs no code.

In Orca, open **Settings → Plugins**, search for **Seasons** and choose **Install**. Orca then applies Spring Meadow to the app and the terminal. If Orca was in dark mode, it also switches to light mode. To undo this, choose **Switch back** in the notification.

If Seasons is not in the list yet, run this in a terminal inside Orca:

```sh
orca plugin install sjlee42/seasons
```

Then choose a theme as described below.

## Choose a theme

1. Open **Settings → Appearance**.
2. Set **Theme** to **Light**. **System** also works while your computer is in light mode.
3. Set **Light theme** to a Seasons theme.
4. Under **Terminal themes**, set **Theme mode** to **Light**, then set **Light theme** to the palette of the same name. If **Match dark mode** is on, turn it off first.

Orca does not change the terminal palette when you change the app theme. Your dark theme and dark terminal theme stay as they are.

## Previews

The four screenshots show the same file and the same terminal output.

| Spring Meadow | Summer Evening |
|:--|:--|
| ![Spring Meadow in Orca, pale sky background with green highlights: a TypeScript file in the editor above a terminal with test results and git output](images/spring.jpg) | ![Summer Evening in Orca, warm beige background with blue highlights: a TypeScript file in the editor above a terminal with test results and git output](images/summer.jpg) |
| **Autumn Field** | **Winter Snowfield** |
| ![Autumn Field in Orca, parchment background with orange highlights: a TypeScript file in the editor above a terminal with test results and git output](images/autumn.jpg) | ![Winter Snowfield in Orca, snow white background with dark red highlights: a TypeScript file in the editor above a terminal with test results and git output](images/winter.jpg) |

## Terminal palettes

Each palette sets the 16 ANSI colors, the background, the foreground and the cursor.

![The 16 terminal colors of each Seasons theme, normal above bright, on that theme's background with a sample prompt line](images/palette.jpg)

## Develop

Run these in a terminal inside Orca, from the repository folder:

```sh
orca plugin validate .
orca plugin dev load .
```

`validate` checks the manifest and theme files. `dev load` adds this folder to Orca, and Orca reloads the themes when a file changes. `orca plugin dev unload .` removes it.

## Changelog

### 0.1.3

- Shorter description in the plugin list.

### 0.1.2

- New cover, screenshots and palette sheet at 2560×1600 (previously 1600×1000).
- Labels on accent-colored fills are white, so they are readable in every theme.
- The editor selection is translucent, so find matches show through it.

### 0.1.1

- Renamed from Seasons Light to Seasons.
- Cover and labels set in Klee One.

### 0.1.0

- First release: four light themes with terminal palettes.

## Credits

The lettering in the images is [Klee One](https://fonts.google.com/specimen/Klee+One), used under the SIL Open Font License.

## License

MIT. See [LICENSE](LICENSE).
