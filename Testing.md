# Testing and Delivery

## Test Levels

- **Unit tests:** parameter validation, motion settings, telemetry calculations, contact/goal logic, and snapshot isolation.
- **Integration tests:** real MuJoCo state, controlled contacts/arrival, controller lifecycle, TOML/Scenic population, observation privacy, and reset.
- **End-to-end tests:** CLI subprocesses, environment exports, and separate Python consumers across the three supported experiment input arrangements.
- **GUI tests:** Qt keyboard/mouse events, validation recovery, optional TOML loading, worker message transport, and launch/restart/stop/error behaviour.

The GUI suite uses PySide6 QTest with offscreen rendering in CI. Some dialogs are substituted and test workers use fixed robot/controller settings. Optional `NAVPROBE_GUI_TEST_DELAY_MS=700` makes the GUI workflow tests easier to watch on a desktop. These tests do not automate the separate native MuJoCo window.

## Recorded Verification

The latest complete local run passed **196 test methods**, with **no failures, errors, or skips**, in **185.119 seconds**. Statement (line) coverage was **4418/4999 (88.38%)**, and branch coverage was **1325/1676 (79.06%)**. Coverage.py's combined statement-and-branch score was 86.04%; it is not the line-only percentage. These are recorded results for the tested checkout, not a live CI badge or a guarantee for future changes.

A test method can contain multiple parameterised subcases, so method count is not the number of scenes or experiments. Python coverage excludes native MuJoCo, Scenic specifications, and independently launched child processes unless separately collected. Optional predictive TIAGo paths account for a substantial part of the unexecuted code. Coverage demonstrates execution, not proof of every requirement or successful navigation in every scene.

Recorded environment: Linux x86-64, Python 3.14.4, MuJoCo 3.15.0, PySide6 6.11.2, Scenic 3.1.1, NumPy 2.5.3, Shapely 2.2.0, and coverage.py 7.18.0.

## Supplementary Desktop Checks

A native Wayland check used the actual Qt editor and unmodified production MuJoCo workers. TOML import, live robot/obstacle measurements, playback edits, replacement-worker restart, stop, retained measurements, and editor closure passed. Captured editor images showed readable monitoring text. These checks used scripted Qt events, not physical mouse or operating-system title-bar interaction.

A separate actual passive-viewer run completed physics updates, measurement reset, and monitoring updates, but the process then exited with a segmentation fault during shutdown. Three minimal MuJoCo-only controls reproduced the same failure without importing NavProbe. This establishes an independent reproduction in the installed desktop stack, not the exact cause. Clean native-viewer shutdown remains unresolved and is separate from the passing automated suite and editor workflow.

## Remaining Acceptance Work

A documented matrix across layouts, seeds, sizes, populations, and robots would support broader robustness claims. Further manual viewer checks and other-platform validation remain necessary. Windows and macOS do not have equivalent project-level acceptance evidence. Robot collisions or failure to arrive can be valid experimental outcomes; framework errors must be reported separately.

Test-harness wait limits detect stalled tests. They do not introduce an application simulation-time limit.

## CI/CD and Packaging

Configured CI discovers the complete test suite for pull requests targeting `main` and pushes to `main`, using Ubuntu and Python 3.10/3.14. A package job builds the wheel/source distribution, checks metadata and resources, and exercises the installed wheel outside the checkout. Optional GUI/Scenic dependencies are selectable; coverage is a development dependency rather than a runtime requirement.

PyPI publishing requires a published GitHub release through the configured Trusted Publishing workflow, with version/tag validation and verification. Merging to `main` alone does not publish a package. These statements describe the workflows, not the outcome of a particular remote run.

See [versioned testing documentation](https://github.com/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/blob/main/docs/testing.md), [development guidance](https://github.com/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/blob/main/docs/development.md), and [workflows](https://github.com/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/tree/main/.github/workflows).

## Milestone Scope

The November foundation and December dynamic-obstacle/basic-monitoring features are implemented and covered by selected automated cases. Future campaign, comparison, general map/sensor, and configurable-monitoring clauses are explicitly distinguished in [Requirements](Requirements). They do not expand the completed implementation scope. Broader validation and the native shutdown issue remain separate limitations.
