# egatari-themes

Personal themes for [Egatari Studio](https://github.com/egatari/egatari-studio) decks, with institutional colors and logos:

| Theme | For | Logo |
|---|---|---|
| `tml` | Theory of Machine Learning Lab (Kumoi Lab), Nagaoka University of Technology | NUT and TML logos |
| `tcue` | Takasaki City University of Economics | TCUE logo |
| `wsd` | Waseda University | Waseda logo |
| `ohte` | Nagaoka Ohte High School | school emblem |

Each theme is a folder with `tokens.css` (base and emphasis colors), `theme.json` (`"extends": "default"` and the cover logo) and `logos/`. They were ported from the `academic-*.css` themes of marp-theme-academic and used to be bundled with Egatari Studio up to 0.4.0.

## License: the logos are not open-licensed

**The logos in `themes/*/logos/` belong to their respective institutions. They are not under any open license, and this repository grants no rights to them.** They are published here only so that the author's own decks build on any machine. Do not reuse them outside what each institution permits. The rest (the small `tokens.css` and `theme.json` files) may be reused freely, but there is little in them.

## Use with Egatari Studio

Egatari Studio looks for a theme in this order: the deck folder, the deck's `themes/`, your theme folders, then its bundled `themes/`. Your theme folders are the folders in `EGATARI_THEMES` (separated by `:`, or `;` on Windows), then `~/.egatari/themes` if it exists.

```bash
git clone https://github.com/moiku/egatari-themes ~/Projects/egatari-themes
mkdir -p ~/.egatari
ln -s ~/Projects/egatari-themes/themes ~/.egatari/themes      # a symbolic link is fine
# or, for one shell: export EGATARI_THEMES=~/Projects/egatari-themes/themes
```

Then a deck with `<html data-theme="tml">` (or `node kit/build.mjs deck.html --theme tml`) builds with that theme, in `kit/build.mjs`, `kit/check.mjs`, the dev server and the portable export.

- `"extends": "default"` resolves to Studio's bundled `default` theme (as long as your theme folders have no `default` of their own), so these themes follow Studio's default when it changes.
- A portable file (`--portable`) carries the theme inside it (as the deck's `themes/<name>/`), so it plays and rebuilds with the same theme anywhere.
- The editor app (editor.egatari.org) cannot read your theme folders. For a deck folder opened there, copy the theme into the deck's `themes/<name>/`; otherwise it builds with `default` and warns `theme not found: "<name>"`.

## 日本語

Egatari Studio 用の個人のテーマ（`tml` `tcue` `wsd` `ohte`）。0.4.0 まで Studio に同梱していたものを、機関のロゴを含むためこちらに移した。

- **`themes/*/logos/` のロゴは各機関のもので、オープンなライセンスの対象ではない。** このリポジトリはロゴについて何の権利も与えない。作者自身のデッキをどの機械でも組めるように置いているだけである。
- 使い方：`~/.egatari/themes` をこのリポジトリの `themes/` へのシンボリックリンクにするか、`EGATARI_THEMES` にそのパスを書く。Studio は 原稿のフォルダ → その `themes/` → 自分のテーマのフォルダ → 同梱の `themes/` の順に探す。
- `"extends": "default"` は Studio 同梱の `default` を指す。持ち運べる 1 ファイルはテーマを中に持つ。編集アプリは自分のテーマのフォルダを読めないので、使うならテーマを原稿の `themes/<名前>/` に写す。
