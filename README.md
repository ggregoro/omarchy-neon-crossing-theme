# Neon Crossing — an Omarchy theme

An [Omarchy](https://omarchy.org/) theme built around three night cities in
neon: **Shibuya crossing** in Tokyo, the **Bund** in Shanghai and the
**Shanghai skyline** across the river. It has a deep navy base, cool white text
and an **electric cyan accent** taken from the Shibuya signs.

![Neon Crossing — fastfetch and LazyVim over the Shibuya crossing wallpaper](screenshot.webp)

## The idea

All three photographs share a dark navy-to-indigo sky and street, lit by
signs in blue, violet, pink and amber. The theme is built from those
shared colours, so it looks at home on all three:

- **Base:** navy (`#0B0C1C`), the near-black of the Shibuya street.
- **Text:** cool white (`#DCDCF0`), from the brightest signs.
- **Accent:** electric cyan (`#32A9E5`), used for window borders, the bar
  and highlights.

## A terminal palette from the neon

The ANSI colours come from the signs in the photos, so `ls`, `git`,
syntax highlighting and TUIs match the wallpapers:

| Colour  | From                          | Normal / bright        |
|---------|-------------------------------|------------------------|
| red     | Shibuya and Bund pink-red     | `#E8506E` / `#FF6F8A`  |
| magenta | Bund and Shibuya magenta      | `#C86BD8` / `#DD8EEA`  |
| blue    | Bund tower lights             | `#6B8CF5` / `#8EA8FF`  |
| cyan    | Shibuya signs                 | `#32A9E5` / `#6CC6F2`  |
| yellow  | Shibuya amber                 | `#E5A44B` / `#F5BF6E`  |
| orange  | Shibuya shop fronts           | `#FF8A4C`              |
| green   | none in the photos: a mint    | `#7FD6A6` / `#9EE8BD`  |
| brown   | warm mid-tone                 | `#B08A6A`              |

None of the photos has any green, so green is a soft mint. That keeps added
lines in diffs and `git status` easy to tell apart from the rest.

Folder icons: `Yaru-blue`.

## Backgrounds

1. [`1-shibuya-crossing.jpg`](backgrounds/1-shibuya-crossing.jpg): the Shibuya scramble from above (the default)
2. [`2-shanghai-bund.jpg`](backgrounds/2-shanghai-bund.jpg): the Bund and Lujiazui at night
3. [`3-shanghai-skyline.jpg`](backgrounds/3-shanghai-skyline.jpg): the Shanghai skyline in mist

Cycle them with `Super+Ctrl+Space` or `omarchy theme bg next`.

## Install

```bash
omarchy theme install https://github.com/ggregoro/omarchy-neon-crossing-theme
omarchy theme set "Neon Crossing"
```

## Tweaking

Edit `colors.toml` (or `icons.theme`), then run
`omarchy theme set "Neon Crossing"` again. Everything else, including Hyprland
borders, the bar, btop, Neovim and the terminals, is generated from
`colors.toml`. For a pinker desktop, change `accent` to the magenta
`#C86BD8`.

## How this was made

This project is AI-assisted. The idea, the testing and the decisions are
mine; the code and most of the documentation were written by Claude,
Anthropic's AI assistant, using Claude Code. I tested it on my own
machines before publishing, but I'm not a professional software
developer, so please read any script before you run it, and open an
issue if something is wrong.

My own work here is under the license in `LICENSE`. Third-party material
(wallpapers, fonts, code from other projects) keeps its own license and
is credited in this README where the source is known. If something isn't
credited correctly, open an issue and I'll fix or remove it.

## Backgrounds & licensing

The three photographs are from [Unsplash](https://unsplash.com/) and are
used under the [Unsplash License](https://unsplash.com/license). They
were resized to 3840 px wide for this theme:

- [`1-shibuya-crossing.jpg`](backgrounds/1-shibuya-crossing.jpg): photo by [Nicolas Caetano on Unsplash](https://unsplash.com/photos/YBtULi9OAWs)
- [`2-shanghai-bund.jpg`](backgrounds/2-shanghai-bund.jpg): photo by [François Hoang on Unsplash](https://unsplash.com/photos/high-angle-photography-of-city-during-nighttime-MFYlCoSm-0o)
- [`3-shanghai-skyline.jpg`](backgrounds/3-shanghai-skyline.jpg): photo by [Hyunwon Jang on Unsplash](https://unsplash.com/photos/bIkRZwv7CZg)

The theme files (`colors.toml`, `icons.theme` and this README) are MIT-licensed;
see `LICENSE`. The photographs are not covered by that license.
