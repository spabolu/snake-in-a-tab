```text
──────────────────────────────────  snake-in-a-tab  ──────────────────────────────────

   _____  _   __ ___     __ __  ______    ____ _   __    ___     ______ ___     ____
  / ___/ / | / //   |   / //_/ / ____/   /  _// | / /   /   |   /_  __//   |   / __ )
  \__ \ /  |/ // /| |  / ,<   / __/      / / /  |/ /   / /| |    / /  / /| |  / __  |
 ___/ // /|  // ___ | / /| | / /___    _/ / / /|  /   / ___ |   / /  / ___ | / /_/ /
/____//_/ |_//_/  |_|/_/ |_|/_____/   /___//_/ |_/   /_/  |_|  /_/  /_/  |_|/_____/

─  16×16 favicon · 2×4 braille title  ────────────────────────────────────  no page  ─
```

# Snake in a tab

**Look past the page. The game runs in the browser tab.**

The page contains no game canvas. Snake in a Tab renders the game in two places in the browser tab bar: the 16×16 favicon in `<link rel="icon">` and the text in `document.title`.

The entire game lives in [index.html](index.html) with no dependencies and no build step.

## Before you start

- **Look at the tab bar.** Nothing renders on the page by default.
- **Use the arrow keys.** Press `Up`, `Down`, `Left`, `Right`, or `W`, `A`, `S`, and `D` to start moving in any direction. Arrow keys never scroll the page.
- **Pick a tab width.** Pinned tabs show only the 16×16 favicon. Wide tabs also show the Unicode Braille display in the tab title.

Press **Space** to pause, resume, or start a new run. Press **R** to reset.

## Run the game

Open `index.html` in any browser, or run this command on macOS:

```sh
open index.html
```

To clone the repository and open the game in one command, run:

```sh
git clone https://github.com/spabolu/snake-in-a-tab && open snake-in-a-tab/index.html
```

## Controls and URL parameters

Use these keys while the page has focus:

| Key | Action |
| --- | --- |
| `Up`, `Down`, `Left`, `Right`, or `W`, `A`, `S`, `D` | Steer the snake with a 2-move input queue |
| `Space` | Pause, resume, or start a new run |
| `R` | Reset the current run |
| `1` | Show the 16×16 favicon and a 16×4 Braille radar in the tab title |
| `2` | Show only the 16×16 favicon, with the score in the tab title |
| `3` | Show a full 24×4 Braille board in the tab title |
| `X` | Switch between solid walls and wrap-around borders |
| `T` | Switch between the paper theme and the dark theme |
| `P` | Show or hide the on-page peek mirror |

You can set the initial options through URL query parameters:

| Parameter | Effect |
| --- | --- |
| `?dark` | Start in the dark theme |
| `?mode=both` | Start with the 16×16 favicon and Braille radar |
| `?mode=favicon` | Start in favicon mode |
| `?mode=title` | Start in 24×4 Braille tab-title mode |
| `?wrap` | Start with wrap-around borders |
| `?peek` | Start with the on-page peek mirror visible |

Combine query parameters in one URL, such as `index.html?mode=both&wrap=1&dark=1`.

## Browser support

| Browser | `<link rel="icon">` PNG updates | `document.title` Braille glyphs | Recommended mode |
| --- | --- | --- | --- |
| Chrome, Arc, and Brave | Live updates at 2× pixel density | Full `U+2800` to `U+28FF` support | Mode `1`, or mode `2` when pinned |
| Firefox | Live updates at 2× pixel density | Full `U+2800` to `U+28FF` support | Mode `1`, or mode `2` when pinned |
| Safari | Cached in some tab layouts | Full `U+2800` to `U+28FF` support | Mode `3` |

Pinned tabs hide the tab title and show only the 16×16 favicon, so mode `2` fits pinned tabs. Wide tabs have room for the Braille radar beside the favicon in mode `1`, or the full 24×4 Braille board in mode `3`. Compact tab bars that truncate tab titles work best in mode `2`.

## How it works

```text
keys ──▶ 2-turn queue ──▶ board step ──▶ 32×32 PNG       ──▶ <link rel="icon">
         Arrow or WASD     7 to 13 Hz    U+2800..U+28FF  ──▶ document.title
```

**Favicon pixel buffer.** Standard 16×16 favicons blur when browsers scale them onto 2× Retina tab bars. Instead, the renderer draws each board cell as a 2×2 pixel block onto an offscreen 32×32 canvas with `imageSmoothingEnabled` set to `false`. On each tick, the renderer hashes the visible board state. If the state matches the last frame, the renderer skips `toDataURL('image/png')`.

**Braille tab title.** Each Unicode Braille character encodes a 2-column by 4-row grid of dots as an 8-bit mask added to `0x2800`:

```text
┌─────────┬─────────┐
│ 1  0x01 │ 4  0x08 │   glyph = String.fromCharCode(0x2800 | mask)
│ 2  0x02 │ 5  0x10 │
│ 3  0x04 │ 6  0x20 │   U+2800 (⠀) is a fixed-width blank cell.
│ 7  0x40 │ 8  0x80 │   Browsers never collapse it like ASCII spaces.
└─────────┴─────────┘
```

Browsers treat `U+2800` as a visible glyph instead of collapsible whitespace, so the tab title keeps a steady width. In monochrome Braille, a single dot looks identical whether it represents the snake or the food. Blinking the food dot at about 4 Hz lets you distinguish the two.

## Limitations

- **Background tab throttling.** Browsers clamp timers in hidden tabs to about 1 Hz or suspend them. The game pauses on `blur` and `visibilitychange` so the snake never crashes while the tab lacks focus.
- **Safari favicon caching.** Safari caches `<link rel="icon">` in some tab layouts and may skip favicon updates at 7 to 13 Hz. Press `3` or open `index.html?mode=title` to play the 24×4 board in `document.title`, which updates in every browser.

```text
───────────────────────────  look up to play  ───────────────────────────
```

Released under the [MIT license](LICENSE).
