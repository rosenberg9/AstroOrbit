# AstroOrbit
orbital simulator application

## Running

```
python -m pip install -e ".[dev]"   # once, inside your environment
astroorbit                          # or: python -m astroorbit
pytest                              # run the tests
```

Without installing: `cd src && python -m astroorbit`. Needs a Python with Tk
(e.g. Anaconda's; Homebrew Python needs `brew install python-tk`).

## Structure

```
AstroOrbit/
├── README.md
├── pyproject.toml            # dependencies, `astroorbit` command, pytest config
├── docs/                     # design diagrams (draw.io)
├── src/astroorbit/
│   ├── __main__.py           # `python -m astroorbit`
│   ├── simulation.py         # engine: clock, run state, history, ejection check
│   ├── modes.py              # planet / comet / chaos modes + load_presets()
│   ├── physics/              # pure physics, never imports the GUI
│   │   ├── body.py           # Body dataclass (name, mass, x, y, vx, vy)
│   │   ├── system.py         # System: flat numpy arrays + add/edit/remove bodies
│   │   ├── forces.py         # Newtonian N-body accelerations
│   │   ├── integrators.py    # Euler, RK4, leapfrog + INTEGRATORS dict
│   │   └── units.py          # AU/yr/Msun, SI, G=1 unit systems
│   ├── analysis/
│   │   ├── elements.py       # a, e, period from state vectors
│   │   ├── conservation.py   # kinetic, potential, total energy
│   │   └── stability.py      # close encounters, ejections, period ratios
│   ├── presets/              # one JSON file per preset, tagged with its mode
│   ├── gui/                  # desktop front-end (tkinter)
│   │   ├── main_window.py    # wires everything together
│   │   ├── canvas.py         # drawing, zoom, pan, trails
│   │   ├── plots.py          # live matplotlib plots
│   │   ├── help.py           # tooltip texts
│   │   └── panels/           # controls.py, bodies.py, dropdowns.py
│   └── web/                  # browser version (planned, empty)
└── tests/                    # pytest, mirrors src/: test_physics/, test_analysis/
```

## Status

Plumbing works (modes, presets, body editing, start/pause/resume/stop/reset).
Still to implement, each raising `NotImplementedError`:

- `integrators/euler.py`, `rk4.py`, `leapfrog.py` → `step()`
- `analysis/elements.py`, `conservation.py`, `stability.py`
- `presets/loader.py` → `save_preset()`
- GUI: trails (`canvas.py`), plots (`plots.py`), browser version (`web/`)

`tests/test_integrators.py` skips each integrator until its `step()` exists.

## Adding things

- **Preset:** drop a JSON file in `presets/data/` with `"mode": "planet" | "comet" | "chaos"`.
- **Integrator:** subclass `Integrator`, decorate with `@register`, import it in `integrators/__init__.py`.
- **Mode:** add an entry to `MODES` in `modes.py`; the GUI picks it up.
