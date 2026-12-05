# Use Cases

The researcher/test engineer configures experiments; a controller developer supplies or investigates controllers. One person can have both roles. CLI, GUI and Python API are interfaces to the same framework.

## UC-01: Generate a navigation test case

Configure layout, supported terrain, dimensions, seeds and optional static/dynamic populations. Generate geometry, sample populations and apply the selected validation policy. Preview, save scenario JSON or export environment XML on request. Invalid configuration and exhausted sampling are generation failures, not robot failures. Intentional-blockage policies remain a target concept rather than a general implemented mode.

## UC-02: Execute a navigation experiment

The supported input arrangements are:

1. Generated/saved environment with a built-in robot/controller.
2. User-supplied robot/controller in a generated environment.
3. Full ZIP testing: user-supplied environment, robot, controller and assets.

Managed execution initializes physics, current obstacle state, the controller and runtime measurements; it advances the simulation and updates observations/results. GUI execution supports stop and restart. A library session can execute headlessly. Imported Python requires explicit trust and is not sandboxed.

Standalone Full ZIP scripts own their loops; launching one does not automatically integrate framework monitoring. Campaign scheduling, aggregate results and comparison exports remain future work. There is no application timeout or automatic case archive.

## UC-03: Inspect execution outcomes

Inspect live/final collision occurrence and counts, goal arrival and simulation arrival time, along with position, yaw, speed and acceleration. A collision counts regardless of which participant moved into the other. Sustained contact is one episode rather than a new event every step. Missing goals or unsupported robot identification produce unavailable measurements rather than invented values.

Goal arrival may coexist with collisions. Interrupted/closed execution and infrastructure errors are distinct from observed robot behaviour. Tests cover these distinctions; no temporal-logic engine is required.

[Diagrams](Diagrams) · [Testing and acceptance limits](Testing)
