# MarkEdit-theme-nord

[Nord](https://www.nordtheme.com/) for [MarkEdit](https://github.com/MarkEdit-app/MarkEdit), an arctic, north-bluish dark theme.

- [CSS theme](dist/markedit-theme-nord.css) for **MarkEdit v1.38.0+**, selectable alongside built-in themes and preserving font family, size, and spacing settings.
- [Legacy JavaScript theme](dist/markedit-theme-nord.js), retained for compatibility with older builds and using [MarkEdit-theming](https://github.com/MarkEdit-app/MarkEdit-theming).

<img width="344" title="Nord" src="https://github.com/user-attachments/assets/838ca6f1-27d9-4e63-a601-46453bdb23e6" /><br>

For CSS customization, see MarkEdit's [Theming guide](https://github.com/MarkEdit-app/MarkEdit/wiki/Theming). Keep personal overrides in `editor.css` instead of modifying the installed theme.

## Installation

Install from the [MarkEdit Extension Registry](https://markedit-app.github.io/extensions/#markedit-theme-nord).

Fresh CSS installations select Nord as your Dark Theme without restarting. When updating an enabled JavaScript installation to CSS, relaunch once to select its replacement automatically. Legacy theme-specific customizations are not transferred.

## Settings

The CSS theme works like a built-in theme: choose it in **Settings**. Nord provides one dark palette, which you can select for either appearance. Switching CSS themes does not require restarting.

The legacy JavaScript build applies only in dark mode. For its color overrides, see the [MarkEdit-theming customization guide](https://github.com/MarkEdit-app/MarkEdit-theming/wiki#customization); those settings do not apply to CSS.

## Development

The [CSS stylesheet](dist/markedit-theme-nord.css) is authored directly and needs no build step.

`yarn install && yarn build` rebuilds the **legacy JavaScript** locally in `dist`, preserving the CSS file. It does not install or copy either build into MarkEdit.

## Credits

The palette and syntax colors are adapted from [cm6-themes](https://github.com/craftzdog/cm6-themes), using `cm6-theme-nord` v0.2.0 and the original [Nord palette](https://www.nordtheme.com/). The CSS retains this port's translucent active-line tint; editor controls use Nord colors adapted to MarkEdit. Attribution and the MIT license are included in the stylesheet.
