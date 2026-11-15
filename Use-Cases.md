# Use Cases

Adapted from Chapter 5. These describe the intended framework, including planned monitoring and campaign services. The test engineer/researcher and controller developer may be the same person; automation is an additional actor. CLI and GUI are interfaces, while Scenic and MuJoCo are integration dependencies.

## UC-01: Generate a Navigation Test Case

The researcher selects terrain and layout settings, mission starting/goal policy, optional population rules, and independent generation seeds. The system constructs the layout, samples requested objects, checks selected validity conditions, and makes an accepted configuration available for preview or execution. Saving/export happens only on request.

Invalid parameters are rejected. Sampling retries are bounded; exhaustion is a generation failure, not a robot failure. Intentional blockage belongs only to a testing policy that explicitly labels it; that policy is a target requirement, not current support.

Maze generation specializes this use case: choose DFS, frontier-edge Prim, or Growing Tree; configure grid size, passage width, cell spacing, seed, optional extra connections, and static population.

[Generation use-case diagram](Diagrams#01-use-cases-generation)

## UC-02: Execute a Test Campaign

The researcher or automation selects compatible test inputs, robot/controller versions, monitored properties, limits, and failure-handling rules. Each managed run initializes physics, the controller, and monitors, then advances execution and evaluates timestamped observations. Completion, timeout, errors, or cancellation finalize the outcome; the campaign presents per-test and aggregate results, with optional result export.

Supported experiment sources are:

1. A generated/saved scenario with a bundled robot/controller.
2. A supplied robot/controller in a generated environment.
3. **Full ZIP testing:** an environment, robot, controller, and assets supplied together.

Standalone Full ZIP scripts may manage their own simulation loops. They need a compatible observation interface for framework-managed monitoring; simply launching a script does not make it a monitored run. Monitoring and campaign coordination remain planned.

Generation failures, execution errors, cancellations, and robot property violations are distinct outcomes. Execution does not automatically archive scenarios or create replay entries.

[Execution use-case diagram](Diagrams#02-use-cases-execution) · [Target activity flow](Diagrams#05-generation-and-campaign-activity)

## UC-03: Inspect a Navigation Violation

The researcher or controller developer inspects a violation, its simulation timestamp, the affected property, and available supporting observations. The system distinguishes it from generation/execution errors. Results may be exported on request. Automatically saving the scenario or restoring a historical execution is outside this use case.

[Results and violation-inspection diagram](Diagrams#03-use-cases-analysis)
