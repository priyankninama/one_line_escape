# One Line Escape

[Play One Line Escape](https://priyankninama.github.io/one_line_escape/)

Draw one continuous path from the green dot to the orange flag. Cover every light tile exactly once. Striped tiles are walls, and diagonal moves are off limits.

Play all 24 puzzles in order or use **Levels** to jump to any board. The grids grow from 5×5 to 8×8. Green buttons mark completed levels and yellow marks the current one.

## Controls

| Action | Mouse or touch | Keyboard |
| --- | --- | --- |
| Move | Drag from the green dot or tap a neighboring tile | Arrow keys |
| Undo | Retrace the line or select Undo | Z |
| Start the puzzle over | Reset | R |
| See a hint | Hint | H |

Hints follow one known solution. If your path diverges, the outline shows where to backtrack. Other solutions count too.

## Run and publish

Open `index.html` in a browser. The game runs offline without dependencies. Progress, the current route and the sound setting are stored locally when browser storage is available. Switching levels starts a fresh route on the selected board.

To publish on GitHub Pages, put both files at the root of a repository. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/ (root)**, and save.

The graphics use inline SVG. The Web Audio API generates short sound effects. No external media or tracking scripts are loaded.

## Music

Tap the board or use an arrow key to start the music. Use the musical note button or M to toggle it independently of the speaker button for effects. Both settings are saved locally.

The soft keyboard loop adapts bars 1–4 of J. S. Bach’s Prelude in C major, BWV 846, alternating octaves. It uses the public-domain [Franz Kroll edition, Breitkopf & Härtel, 1866](https://imslp.org/wiki/Prelude_and_Fugue_in_C_major,_BWV_846_(Bach,_Johann_Sebastian)). Web Audio synthesizes the notes directly without samples or third-party recordings.
