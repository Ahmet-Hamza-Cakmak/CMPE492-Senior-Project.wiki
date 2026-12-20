# NavProbe

NavProbe is a Python package for randomized environment generation and simulation-based testing of mobile robot navigation. Its library API, CLI and optional GUI use shared services. Python creates layout geometry, Scenic samples constrained populations, and MuJoCo executes robot controllers and obstacle motion.

## Current development capabilities

- Corridors, circle/figure-eight loops, BSP dungeons with rectangular/circular rooms, and DFS/Prim/Growing Tree mazes.
- Static boxes and dynamic cylinders: bouncing, uncertain go/stop phases, or independently sampled mixed motion types.
- Robot footprint inference with a configurable margin or manual override; planar placement/reachability validation.
- TOML configuration as the documented CLI/library default; optional TOML import in the GUI.
- Headless Python simulation sessions, CLI execution, GUI editing, and MuJoCo viewing.
- Built-in simple, Google and TIAGo robots. The additional `tiago_predictive_robot` uses sensor-based obstacle tracking and predictive DWA; the original `tiago_robot` remains available.
- Per-run collision occurrence/counts, goal arrival and simulation arrival time, plus live position, yaw, speed and acceleration telemetry.
- User-requested scenario saving/loading and environment XML export without launching simulation.

The purpose is to **test robot behaviour, including collisions and failure to arrive**. Successful navigation is not guaranteed. Monitoring measures outcomes; advanced temporal-logic monitoring and LoomRV integration are outside the agreed implementation scope. Runs have no application-enforced time limit.

## Start here

- [Getting Started](Getting-Started): installation, configurable TOML examples, CLI/library/GUI use.
- [Requirements](Requirements): numbered report requirements with current scope notes.
- [Use Cases](Use-Cases): generation, execution and outcome inspection.
- [Design](Design): shared services, pipeline, obstacle observations and monitoring conventions.
- [Diagrams](Diagrams): current views and explicitly marked future concepts, with PlantUML sources.
- [Testing](Testing): test levels, measured coverage, remaining acceptance work and CI/CD.
- [Related Work](Related-Work): literature context; reviewing a method does not imply implementation.

[Source code](https://github.com/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project) · [PyPI](https://pypi.org/project/navprobe/)

This wiki describes the implementation on GitHub `main`, including the predictive TIAGo example. PyPI releases contain the code from their release tags and may lag behind `main`; use the source-installation instructions in [Getting Started](Getting-Started) for the latest features. Automatic test-case archives, provenance stores and historical replay are outside scope. NavProbe can serve as the core of a larger testing application, with its own automation or analysis built around the public API.
