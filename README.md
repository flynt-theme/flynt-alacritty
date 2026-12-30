# Flynt for Alacritty

Warm tones. Zero visual noise. - [Flynt](https://flynt-theme.github.io/flynt) for [Alacritty](https://alacritty.org).


![Flynt dark and light](assets/screenshot.png)
## Install

Requires Alacritty v0.13 or later (TOML configuration format).

### 1. Copy theme files

Copy both theme files into `~/.config/alacritty/themes/`:

```sh
mkdir -p ~/.config/alacritty/themes
cp themes/flynt-dark.toml ~/.config/alacritty/themes/
cp themes/flynt-light.toml ~/.config/alacritty/themes/
```

### 2. Import the theme

Open `~/.config/alacritty/alacritty.toml` and import either variant under `[general]`:

```toml
[general]
import = [
  "~/.config/alacritty/themes/flynt-dark.toml"
]
```

To use the light variant instead, replace `flynt-dark.toml` with `flynt-light.toml`.

## Building from source

Themes are generated from [`theme.toml.tmpl`](theme.toml.tmpl) using [strike](https://github.com/flynt-theme/strike).

```sh
brew tap flynt-theme/tap && brew install strike
strike build theme.toml.tmpl --out themes/
```

## License

MIT - [Flynt Theme](https://github.com/flynt-theme)
