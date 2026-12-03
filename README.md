# PSU DE Font

Unofficial TrueType (`.ttf`) / WebFont (`.woff`) conversion of the in-game
bitmap font from **Phantasy Star Universe**.

> **Disclaimer:** This is a fan project. It is not affiliated with, endorsed
> by, or sponsored by SEGA. Phantasy Star is a trademark of SEGA.
> The original glyph artwork is © SEGA. No rights to that artwork are granted
> by this repository.

## What this is

The game stores its text font as 16×16 anti-aliased glyph images. This
project turns those glyphs into a normal installable font.

- 8,304 source glyphs (Latin, Greek, Cyrillic, Hiragana, Katakana,
  symbols, ~6,700 kanji)
- Proportional widths taken from the game's own metrics
- **Exact 4-shade mode (default):** keeps the original alpha levels
  `0 / 85 / 170 / 255` using OpenType `COLR` v1 + `CPAL`, so text looks like
  it does in-game
- Monochrome fallback outlines for apps without COLRv1 support
- Regular weight (400), no synthetic boldness

## Build it from your own game files

This repo does **not** include any SEGA game data.

## Install

- **Windows:** right-click the `.ttf` → *Install*
- **macOS:** open the `.ttf` → *Install Font*
- **Linux:** copy to `~/.local/share/fonts/` and run `fc-cache -fv`

Apps that don't support COLRv1 (many older desktop apps) will show the
solid single-shade outlines instead of the 4-shade look.

## Credits

- Original glyph artwork: © SEGA
- TrueType conversion and tooling: KurayamiAkari (暗闇灯)

## Legal / takedown

This is an unofficial fan conversion for personal, non-commercial use.
If you are a rights holder and want something removed, please open an issue
or contact me and I will respond promptly.
