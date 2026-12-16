# One Line Escape

Can you reach the orange flag without leaving a single tile behind? Draw one continuous path through 24 puzzles, from compact 5×5 grids to winding 8×8 mazes.

**[Play One Line Escape](https://priyankninama.github.io/one_line_escape/)** · [Controls](#controls) · [Play offline](#play-offline)

[![First steps, level 1. The green path covers 12 of 21 tiles, with the orange flag still waiting in the bottom right.](docs/gameplay.png)](https://priyankninama.github.io/one_line_escape/)

## How to play

1. Start at the **green dot**. Move up, down, left or right. Striped tiles are walls.
2. Visit every light tile exactly once. If you get stuck, retrace your line to undo moves.
3. Reach the **orange flag** on your last move. The tile counter includes both the start and the flag.

**Try this on the board above.** The flag has only one open neighbor. Save that tile for your second-to-last move. You can use the same trick to plan backward on later levels.

## Controls

| Action | Mouse or touch | Keyboard |
| --- | --- | --- |
| Extend the line | Drag from the green dot or tap an adjacent tile | Arrow keys |
| Undo a move | Retrace the line or select **Undo** | **Z** |
| Restart the puzzle | **Reset** | **R** |
| Get a hint | **Hint** | **H** |
| Toggle music | Musical note button | **M** |

Use the speaker button to switch sound effects on or off independently. Music starts when you interact with the board.

### What does the yellow outline mean?

If the outline marks an empty tile, move there next. If it marks a tile on your line, undo back to that tile and ask for another hint. Hints follow one known route. Any path that satisfies the rules counts.

### Where is my progress saved?

Open **Levels** to jump to any puzzle. Green marks completed levels and yellow marks the current one. Switching levels clears your unfinished line.

When browser storage is available, the game saves your current line, completed levels, hint count and audio preferences on this device. Progress stays in that browser and does not sync between the hosted and offline versions.

## Play offline

Download [index.html](https://github.com/priyankninama/one_line_escape/raw/refs/heads/main/index.html) and open it in a modern browser. That single file contains all 24 puzzles, graphics and audio. No installation or internet connection is needed after download.

## Development

Clone the repository and open `index.html` directly, or run a local server with Python 3.

```sh
git clone https://github.com/priyankninama/one_line_escape.git
cd one_line_escape
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/). There are no packages to install or build steps to run.

- **Board** — Inline SVG draws the tiles, walls, exit and path. JavaScript handles pointer and keyboard input.
- **Puzzles** — Each entry in `routes` pairs a grid width with a solution path. Tile numbers start at zero in the upper left and increase across each row. Tiles outside the path become walls.
- **Hosting** — GitHub Pages serves the root of `main`. The image in `docs/` is only used by this README.

## Music credit

The keyboard loop adapts bars 1–4 of J. S. Bach’s *Prelude in C major*, BWV 846, alternating between two octaves. It uses the public-domain [1866 edition edited by Franz Kroll](https://imslp.org/wiki/Prelude_and_Fugue_in_C_major,_BWV_846_(Bach,_Johann_Sebastian)). The Web Audio API synthesizes the music and effects in the browser without recorded samples.
