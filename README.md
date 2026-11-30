# AI Agent for Battle City

A Python re-creation of the classic Battle City tank game in Jupyter notebooks, plus an AI agent that plays it.

## Files

| Path | What it is |
| --- | --- |
| `tanks.py` | The game. Start it with `python tanks.py` |
| `ai.py` | The AI agent. `tanks.py` imports it |
| `tanks.ipynb`, `ai.ipynb` | The same code as notebooks |
| `levels/` | The 35 levels, plus two extra level files (`2-1`, `2-2`) |
| `images/`, `sounds/`, `fonts/` | Sprites, level tiles, sound effects and the game font |
| `AI_ Project Proposal Guiding Template (Not video replacment).docx` | Project proposal |

## Run it

Requires Python 3.10 or later, pygame 2.x, a screen and a sound device.

```bash
pip install pygame
python tanks.py
```

Press Enter at the menu to start. Up and Down choose one or two players, Q quits. The game loads all images, sounds, the font and the AI module at startup.

## What changed

The code loads files from `images/`, `sounds/`, `fonts/` and `levels/` and does `import ai`, but the repository had every file in one folder and the AI only as a notebook, so the game could not start. The files are now in the folders the code expects, and `tanks.py` and `ai.py` are added (exported from the notebooks).

## License

Unlicense. See `LICENSE`.
