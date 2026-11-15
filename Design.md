# Design

Based on Chapters 4 and 6. Current implementation and proposed extensions are distinguished below.

## Environment-generation pipeline

Python first derives layout geometry. Ground and wall construction use this geometry; optional Scenic population uses the fixed layout's placement regions. Accepted samples become ordinary Python records used by validation, previews, and MuJoCo scene generation.

The implemented scene-building stages are **ground → walls → static objects → lighting**, using a shared generation context. This scene-building sequence differs from the logical generation workflow, in which layout information is derived beforehand. Dynamic-agent population and runtime monitoring are planned additions.

- Corridors and circle/figure-eight loops support their documented terrain options.
- BSP dungeons support rectangular or circular rooms and connecting passages.
- Mazes use randomized DFS, frontier-edge Prim, or configurable Growing Tree. Optional extra connections add cycles to the base spanning tree. A farthest cell from the origin supplies the goal and a shortest cell-graph reference route.
- Dungeons and mazes currently require flat ground.
- Scenic population is shared across all generated layouts. Using Python for topology is a project choice, not a Scenic language limitation.

[Pipeline diagram](Diagrams#11-environment-generation-pipeline) · [Maze workflow](Diagrams#12-maze-generation)

## Static placement and validation

Scenic samples box positions, dimensions, and orientations. Concrete records include position, dimensions, and yaw (rotation around the vertical axis, in radians). These records do not depend on Scenic object classes, so saved placements can be validated and loaded without resampling.

The `navigation` placement policy permits detours while checking that mission anchors remain connected after accounting for the configured circular footprint. Closed loops use four quarter-lap anchors. The `clear-route` policy protects a band around the reference route and dungeon connecting passages instead of invoking that connectivity callback. Scenes without static population do not universally undergo this footprint-based connectivity check.

The **default assumed robot radius is 0.3 m**, configurable by the user; dimensions are not automatically derived from the robot model. Users must adjust passage widths, footprint radius, and navigation clearance. Planar connectivity does not certify turning feasibility, uneven-terrain traversability, or successful control.

Seeds for layout generation, static-object sampling, the standalone Scenic corridor scenario, and random terrain are independent. Holding a layout seed fixed while changing an object seed allows clutter variation within the same layout.

## Scenario exchange and execution

Scenario JSON stores editable settings and concrete object placements; maze settings use schema version 4. MuJoCo XML stores simulator geometry and physical settings, with referenced assets supplied or resolved as needed. An exported environment alone is not an autonomous navigation experiment.

Manual save/load and export are independent utilities. Ordinary generated runs transfer configuration to the worker without automatically creating a test-case archive. Users manage any experimental archives themselves.

Managed experiment ZIPs use `experiment.json`; supported standalone Full ZIP scripts retain their own entry points and execution loops. A separate XML-import option opens an existing scene without automatically attaching a Python navigation controller.

The GUI runs simulation in a separate process. Managed execution initializes the controller, applies commands, advances physics, and cleans up on termination. Playback acceleration changes waiting time, not the physics timestep. Imported Python execution requires explicit trust; validation and a worker process do not constitute a security sandbox.

[Implemented architecture](Diagrams#09-current-architecture) · [Managed execution lifecycle](Diagrams#10-current-execution)

## Planned monitoring and campaigns

The monitor adapter will receive observations after physics advancement and evaluate properties using simulation time. LoomRV supplies past-time property evaluations; task-level deadline and termination handling will produce pending or inconclusive task statuses where appropriate. Monitoring evaluates the controller under test rather than replacing it or preventing every violation.

A campaign coordinator will schedule supplied inputs, apply limits and continuation policies, and aggregate outcomes. Standalone scripts need an explicit observation interface for monitoring integration. No automatic archival store or historical replay service is planned.

[Activity flow](Diagrams#05-generation-and-campaign-activity) · [Conceptual extension interfaces](Diagrams#08-extension-interfaces)

## Python API and controller information

NavProbe supports CLI and GUI access and exposes some existing operations through the public `navprobe` API. Broader API coverage, consistent service-level configuration, and a general map interface remain planned. Importing the library does not start a prompt, GUI, or simulation.

Current geometry access includes floor polygons, reference routes, mission anchors, and static-object records. The proposed general map interface will document bounds, navigable areas, obstacles, units, and coordinate frames; mission start/goal or route information will be supplied separately.

Known-map testing will supply the static map and current dynamic-object observations. Simulated sensor support is a **longer-term extension beyond the December milestone**. It would supply measurements to user-provided controllers and monitor their resulting behaviour. Interpreting sensor readings, mapping, planning, and control remain the supplied controller's responsibility; implementing SLAM or exploration algorithms is outside NavProbe's development scope.

Future observation adapters will restrict controller inputs to permitted state snapshots or sensor measurements, withholding dynamic-agent controllers, private decisions, goals, and future trajectories. This boundary is planned; current managed controllers receive MuJoCo model/data access.
