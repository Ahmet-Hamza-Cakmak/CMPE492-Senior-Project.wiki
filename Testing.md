# Testing and Delivery

## Test levels

- **Unit tests:** parameter validation, motion settings, telemetry calculations, contact/goal logic and snapshot isolation.
- **Integration tests:** real MuJoCo state, scripted contacts/arrival, controller lifecycle, TOML/Scenic population, observation privacy and reset.
- **End-to-end tests:** CLI subprocesses, environment exports and separate Python consumers across the three supported experiment input arrangements.
- **GUI tests:** Qt keyboard/mouse interactions, validation recovery, optional TOML loading, real worker message transport and launch/restart/stop/error behaviour.

The GUI suite uses PySide6 QTest. Automated offscreen checks do not establish native viewer/window usability. Some OS dialogs are substituted and test workers use fixed robot/controller settings. Optional `NAVPROBE_GUI_TEST_DELAY_MS=700` makes visible GUI workflow tests easier to watch without slowing ordinary CI.

## Recorded verification

The full run recorded for Chapter 7 on **5 December 2026** passed **191 test methods** with no failures/errors. coverage.py measured **4033/4375 executable statements (92.18%)** and **1227/1454 branches (84.39%)**. This is a dated baseline, not a current CI badge or a claim about every later change. Four predictive TIAGo tests were subsequently added; the focused suite containing the original and predictive TIAGo tests passed all **9** methods. The entire expanded suite has not been rerun since that addition.

A test method can contain several parameterised subcases, so method count is not the number of scenes or experiments. Python coverage excludes native MuJoCo, Scenic source and independently launched child-process execution unless separately collected. Coverage is evidence of code execution, not proof of requirement satisfaction or robot safety.

Recorded environment: Linux x86-64, Python 3.14.4, MuJoCo 3.15.0, PySide6 6.11.2, Scenic 3.1.1, NumPy 2.5.3, Shapely 2.2.0 and coverage.py 7.18.0.

## Remaining acceptance work

A documented matrix across selected layouts, seeds, sizes, populations and robots, plus manual viewer/GUI checks, remains necessary. Include stop/restart, monitoring readability, playback and clean shutdown. Windows is not currently CI-verified. Failed robot navigation is a valid experimental outcome; framework errors must be distinguished from it.

## CI/CD and packaging

Configured CI runs tests for pull requests targeting main and pushes to main, using Ubuntu and Python 3.10/3.14. A package check builds wheel/source distributions and checks metadata, resources and installed usage. Optional GUI/Scenic dependencies are selectable; coverage is a development dependency, not a runtime requirement.

PyPI publishing is triggered by a published GitHub release through the configured Trusted Publishing workflow with version/tag validation and verification. Merging to main alone does not publish. These are workflow descriptions, not a claim that a particular remote run succeeded. The new predictive robot was also smoke-tested from a built wheel, including shared TIAGo mesh/texture resolution.

See `docs/testing.md`, `docs/development.md` and `.github/workflows/` in a checkout containing the current changes.

## Milestone status

The November foundation (layouts, static population, export/reload, supported execution workflows and CLI/GUI) is implemented. The December dynamic-obstacle and basic per-run measurement features are also implemented and covered by selected automated cases. Final documented evaluation across a representative scenario matrix and manual viewer acceptance remain. Outdated report targets, including timeout/campaign clauses, are identified on [Requirements](Requirements); they do not expand the completed implementation scope.
