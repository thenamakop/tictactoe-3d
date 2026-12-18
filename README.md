# tictactoe-3d

Tic-tac-toe in Python, from a first two-player Tkinter board to a 3D game in Ursina with a computer opponent and a Manim victory animation.

## What's here

| File | What it is |
|---|---|
| `main.py` | The 3D game. A menu offers Player vs Player or Player vs AI; against the AI you pick Normal (random moves) or Hard (minimax). The board is nine clickable cubes, the camera moves freely, and a win plays `celebration.py`. |
| `celebration.py` | A short Manim animation, "X Wins!" or "O Wins!", that `main.py` starts when someone wins. |
| `game.py` | An earlier version of the 3D game, without the celebration. |
| `tictactoe.py`, `OG.py` | The first version: a two-player Tkinter board with a reset button. |
| `OG_rebase.py` | Tkinter, with a welcome screen, a choice of X or O, and a computer that picks random moves. |
| `OG_Enhanced.py` | Tkinter, with an Easy (random) or Hard (minimax) computer and a beep on each move (Windows only, via `winsound`). |

## Run it

Python 3.10 or later.

```sh
pip install ursina manim
python main.py          # the 3D game
python OG_Enhanced.py   # the Tkinter game against the computer (Windows)
python tictactoe.py     # the first two-player version
```

Manim also needs FFmpeg (and LaTeX for some text) for the victory animation; see the Manim installation guide. The Tkinter versions need nothing beyond Python.
