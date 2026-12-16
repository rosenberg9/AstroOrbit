# AstroOrbit
orbital simulator application

## Running

```
git clone https://github.com/rosenberg9/AstroOrbit.git
cd astroorbit
python -m pip install -e ".[dev]"   # once, inside your environment
astroorbit                          # or: python -m astroorbit
pytest                              # run the tests
```

Users are invited to read ```AstroOrbit_report.pdf```, in particular section 8 for a detailed user guide. This section provides details for the user to use the software and may be useful for those who wish to test it.

## Structure

```
AstroOrbit/
├── README.md
├── pyproject.toml            # package dependencies
├── docs/                     # design diagram
├── src/astroorbit/
│   ├── __main__.py           # Launch main window
│   ├── simulation.py         # changing the state, moving each body, updating its status, saving its data
│   ├── modes.py              # planet / comet / chaos modes, each with built in presets
│   ├── physics/              
│   │   ├── body.py           # Body dataclass, endowed with position, mass, velocity, colour, name, display size
│   │   ├── system.py         # State of bodies (adding, removing, updating)
│   │   ├── forces.py         # Newtonian N-body gravity
│   │   ├── integrators.py    # Euler, RK4, leapfrog
│   │   └── units.py          # SI units, N-body unit (G = M = L = 1, with M = 1 Msun and L = 1 AU), astro (Msun, AU, AU/yr)
│   ├── analysis/
│   │   ├── elements.py       # semi-major axis, eccentricity, period
│   │   ├── conservation.py   # kinetic, potential, total energy
│   │   └── stability.py      # close encounters of bodies, ejection of bodies
│   ├── presets/              # one JSON file per preset
│   └── gui/                  
│       ├── main_window.py    # combines all the components to be visualized
│       ├── canvas.py         # simulation window
│       ├── plots.py          # matplotlib plots
│       ├── help.py           # tooltip help boxes
│       └── panels/           # controls.py, bodies.py, dropdowns.py
└── tests/                   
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
