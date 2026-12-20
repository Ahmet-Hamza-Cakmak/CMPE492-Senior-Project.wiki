# Getting Started

## Installation and version

Use Python 3.10+ and a virtual environment. The currently published package can be installed with:

```bash
python -m pip install --pre navprobe
# Add GUI and Scenic support:
python -m pip install --pre "navprobe[all]"
```

The base package supports headless library execution. `gui` and `scenic` are independently selectable extras. This wiki follows GitHub `main`; PyPI releases follow their release tags. To use all the features described here, install the current source checkout:

```bash
python -m pip install -e ".[all]"
```

An older release may not expose the same API/options. Linux is the tested platform; Windows headless operation is expected but has not been verified by this project's CI.

## Parameters are configurable

**Copy an example TOML file and edit it for your experiment.** Example dimensions, robot selections, obstacle counts and seeds are starting values, not fixed parameters. You can edit one file repeatedly or keep separate files such as `maze.toml` and `dungeon.toml`; a separate file per run is not required.

The CLI requires `--config` for generation, scenario export, preview and simulation. Library option/keyword calls remain supported alongside TOML. GUI widgets do not require a file; optional **Load TOML** fills their settings.

```toml
version = 1

[scenario]
maze = true
maze_algorithm = "prim"
maze_rows = 3
maze_columns = 3
cell_size = 3.0
width = 2.0
layout_seed = 7
static_objects = 0

[run]
robot = "tiago_robot"
navigation = "dwa"
simulation_speed = 1.0
```

Lengths are metres. `width` is passage width; `cell_size` is maze-cell spacing. A fixed seed repeats the corresponding sampling choices; it does not make dimensions uneditable. Keep robot size and the planner's clearance in mind when choosing widths.

```bash
navprobe validate experiment.toml
navprobe run --config experiment.toml
navprobe generate --config experiment.toml --output scene.xml
navprobe run --help
```

`generate` exports environment geometry without launching a controller. Output destinations must be new files. Rendering requires a display; a headless library session does not.

```python
from navprobe import open_simulation

with open_simulation("experiment.toml") as simulation:
    simulation.step(1000)
    print(simulation.data.time)
```

Open the editor with `navprobe --gui` or `python -m navprobe --gui`. Editing settings does not change an already running world; restart the simulation to apply them.

## Examples and detailed reference

The current source checkout includes:

- `examples/experiment.toml`: general starting configuration.
- `examples/tiago.toml`: original sensor-equipped TIAGo.
- `examples/tiago-predictive.toml`: additional predictive TIAGo controller.
- `examples/static-and-dynamic.toml`: combined static/dynamic population.

Consult the checkout's `docs/configuration.md` for the TOML schema and overrides, `docs/scenarios.md` for layout parameters, `docs/api.md` for library access, `docs/monitoring.md` for measurements, and `docs/tiago-predictive.md` for prediction assumptions. These guides are versioned with the implementation on `main`. `navprobe` alone opens an interactive prompt; use `help run` there.

Playback requests such as 2× or 5× are targets. Achieved speed depends on hardware, physics, sensor/controller work and rendering. Playback pacing does not change the physics timestep.
