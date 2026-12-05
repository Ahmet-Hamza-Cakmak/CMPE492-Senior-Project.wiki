# Requirements

These numbered user/system requirements follow Chapter 5 of the current report. They are target requirements, **not a claim that every item is implemented**. User requirements describe capabilities people need from the software; system requirements describe supporting services/rules.

## Current scope and implementation status

Implemented: shared library services, CLI/GUI, TOML, generated layouts, static/dynamic populations, robot footprint inference, per-run collision/goal/timing measurements, telemetry and automated tests. Advanced temporal-logic monitoring and LoomRV integration are outside the agreed scope.

Some report targets still exceed the implementation: finite campaigns and aggregate comparisons/exports, configurable contact/goal policies, intentionally blocked-case policies, general map/sensor adapters and timeout references. **Runs currently have no application time limit**, following the decision to remove it. Target text below preserves report IDs for traceability; timeout clauses are not active capabilities. These outstanding targets are retained for report traceability and are not counted as completed milestone features.

Automatic archival, provenance management and historical replay are outside scope. Saving/exporting scenarios is explicit. Broader sensor interfaces remain future work; implementing navigation/SLAM is not the framework's responsibility.

## Numbered requirements

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Scenario Configuration and Generation

- **1.1.1.1** The user shall be able to select corridor, loop, room/dungeon, or maze environments and configure their dimensions.

- **1.1.1.2** The user shall be able to configure ground bounds, surface shape, and roughness within the selected layout's supported options.

- **1.1.1.3** The user shall be able to select a maze algorithm and configure grid dimensions, passage width, cell spacing, generation seed, and algorithm-specific options.

- **1.1.1.4** The user shall be able to configure optional static obstacles and dynamic agents, including population size, placement constraints, and supported behavior parameters.

- **1.1.1.5** The user shall be able to select compatible robot starting states, goal regions, and a policy for required reachability or intentional route blockage.

- **1.1.1.6** The user shall be able to preview, save, reload, and export a generated environment without starting a robot controller or simulation viewer.

#### 1.1.2 Experiment Configuration and Execution

- **1.1.2.1** The user shall be able to run a supplied environment, robot, and controller; run a supplied robot and controller in a generated environment; or run a built-in scenario with a compatible bundled robot/controller.

- **1.1.2.2** The user shall be able to configure which robot contacts count as collisions, the target region, and the simulation-time limit for reaching it.

- **1.1.2.3** The user shall be able to configure a finite campaign, including selected cases, controller versions, execution limits, and failure-handling policy.

- **1.1.2.4** The user shall be able to start and cancel executions and inspect their status through the CLI and GUI.

#### 1.1.3 Results and Comparison

- **1.1.3.1** The user shall be able to inspect collision occurrence and event counts, goal arrival, arrival time when available, and the reason each run ended.

- **1.1.3.2** The user shall be able to compare controller versions on the same concrete cases and evaluation settings and export per-run and aggregate results.

#### 1.1.4 Programmatic Use

- **1.1.4.1** The user shall be able to configure, generate, validate, save, load, and export scenarios through Python calls without opening the CLI or GUI.

- **1.1.4.2** The user shall be able to select a robot/controller and configure and start simulation through the public Python API.

- **1.1.4.3** The user shall be able to obtain documented map information and mission inputs for compatible external planners and controllers.

### 1.2 System Requirements

#### 1.2.1 Generation Pipeline and Validation

- **1.2.1.1** The system shall generate environments in stages: ground, layout/walls, static population, and dynamic population, passing spatial context between stages and permitting optional population stages to be disabled.

- **1.2.1.2** The system shall expose corridor, loop, room/dungeon, and maze generators through a common layout interface.

- **1.2.1.3** The system shall provide randomized DFS, randomized frontier-edge Prim, and Growing Tree maze generation, with optional extra connections, independently of object population.

- **1.2.1.4** The system shall support independent seeds for randomized generation stages and use concrete sampled values during execution; explicit scenario exports shall include their applicable settings and placements.

- **1.2.1.5** The system shall check parameter ranges, geometry bounds, initial-state compatibility, and the selected clearance/reachability policy before accepting a case.

- **1.2.1.6** The system shall record sample-rejection reasons, enforce a configured generation-attempt limit, and report exhaustion as generation failure.

- **1.2.1.7** The system shall label intentionally blocked cases according to the selected testing policy instead of interpreting every blocked path as a generator error.

#### 1.2.2 Scenario Storage and Export

- **1.2.2.1** The system shall save and reload editable scenario specifications and concrete placements with schema-version information when explicitly requested by the user, independently of test execution.

- **1.2.2.2** The system shall export MuJoCo environment XML and include or resolve the referenced assets needed to load it independently of the source checkout.

- **1.2.2.3** The system shall validate input format and required artifacts before launching an imported experiment.

#### 1.2.3 Simulation and Runtime Monitoring

- **1.2.3.1** For managed experiments, the system shall run compatible robot models and controllers in MuJoCo, using defined calls to start the controller, request its commands at each control step, and close it when the run ends. Standalone Full ZIP scripts may manage their own simulation loops.

- **1.2.3.2** The system shall place moving objects in their configured starting states and run their selected behaviours during simulation.

- **1.2.3.3** The system shall detect relevant robot contacts and report whether any collision occurred and the number of collision events. Sustained contact shall not count as a new event at every physics step. Allowed contacts, such as normal robot-ground contact, shall be excluded according to the evaluation settings.

- **1.2.3.4** The system shall detect the first entry of the selected robot position into the configured target region and report the elapsed simulation time from the start of the run. If the target is not reached, arrival time shall be unavailable and the result shall distinguish timeout, cancellation, and execution error.

- **1.2.3.5** The system shall report collision occurrence, collision count, goal-arrival status, arrival time when available, and termination reason for each evaluated run. Runtime evaluation of a standalone Full ZIP script shall require an interface supplying the necessary contact, position, and simulation-time observations; launching the script alone shall not imply that these measurements are available.

- **1.2.3.6** The system shall give the robot controller information according to the selected mode. Known-map mode shall provide the static map and current moving-object states. A future sensor-based mode shall provide simulated sensor readings with timestamps, leaving their interpretation and navigation decisions to the supplied controller. Neither mode shall reveal moving objects' controllers, internal decision-making state, goals, or future paths.

- **1.2.3.7** For the future sensor extension, the system shall allow a simulated distance sensor to be added through a defined interface. Its documentation shall explain how far and in which directions it can detect objects, how often readings are produced, and how objects block its view. The simulator shall retain the complete environment for physics and evaluation even when the robot controller receives only sensor readings.

#### 1.2.4 Campaigns and Shared Interfaces

- **1.2.4.1** For each test run, the system shall apply the configured execution limits, allow cancellation, and follow the selected rule for stopping or continuing the remaining tests after a failure.

- **1.2.4.2** The system shall distinguish generation failure, software or simulation error, cancellation, timeout, goal arrival, and observed collisions. A run may reach its goal and also have collisions; these outcomes shall be reported separately.

- **1.2.4.3** The system shall combine the results of a group of tests into a summary and allow users to export that summary and its evaluation settings. This shall not automatically save copies of the tested scenarios or controllers.

- **1.2.4.4** The CLI and GUI shall use the same underlying code to generate scenarios, run tests, and report results. Other programs shall be able to run CLI commands without answering interactive prompts.

- **1.2.4.5** Operations available through the CLI shall also be available as documented Python function calls. These calls, the CLI, and the GUI shall use shared underlying services.

- **1.2.4.6** The system shall make generated map information available through a documented Python interface, including map boundaries, navigable areas, static obstacles, and the meaning of coordinates. Starting points, goals, or a reference route shall be supplied separately as information about the robot's task.

- **1.2.4.7** Library functions shall return documented Python values. When an operation fails, they shall raise exceptions that the calling program can catch, without requiring it to read terminal messages or causing its Python process to exit.

## 2. Non-Functional Requirements

### 2.1 User Requirements

#### 2.1.1 Usability and Consistency

- **2.1.1.1** The CLI help and GUI parameter descriptions shall identify units, supported ranges, and layout-specific restrictions for configurable generation parameters.

- **2.1.1.2** Invalid input shall produce an actionable explanation identifying the affected setting or missing artifact.

- **2.1.1.3** Equivalent configurations entered through the CLI and GUI shall produce equivalent validated test inputs under the same software versions and seeds.

- **2.1.1.4** The GUI shall remain available for status inspection and cancellation while an execution worker is running.

#### 2.1.2 Installation and Scientific Interpretation

- **2.1.2.1** The package shall be installable with pip on its documented Python versions, with GUI and Scenic dependencies selectable as optional extras.

- **2.1.2.2** Installation documentation shall state operating-system and graphics prerequisites and identify tested configurations.

- **2.1.2.3** Reports shall distinguish controller behavior under test from infrastructure failures and disclose collision-counting rules, goal definitions, unavailable measurements, and evaluation limits.

### 2.2 System Requirements

#### 2.2.1 Configuration Integrity

- **2.2.1.1** User-requested scenario saving and export shall preserve the selected configuration and concrete placements according to the documented format.

- **2.2.1.2** Generation seeds and relevant simulation settings shall be configurable and documented; identical trajectories across arbitrary platforms and dependency versions are not guaranteed.

#### 2.2.2 Modularity and Maintainability

- **2.2.2.1** Layout generation, population, and collision/goal evaluation shall use shared modules without duplicating their logic in CLI and GUI handlers.

- **2.2.2.2** Optional GUI dependencies shall not be required for non-graphical generation and validation; loading saved concrete placements shall not require resampling through Scenic.

- **2.2.2.3** The public API shall document parameter and result types, units, coordinate frames, lifecycle behavior, and exceptions, with runnable examples and documented compatibility changes between releases.

- **2.2.2.4** Importing the core library shall not start an interactive prompt, a graphical application, or a simulation; these activities shall require explicit calls.

#### 2.2.3 Robustness and Safe Artifact Handling

- **2.2.3.1** A failed or cancelled worker shall release its execution resources and leave the application able to accept another run.

- **2.2.3.2** Invalid or incomplete inputs shall produce a diagnostic and shall not be reported as successful executions.

- **2.2.3.3** Experiment-archive extraction shall reject paths that escape its designated extraction directory.

- **2.2.3.4** Validation of imported configurations shall not execute controller code; launching user-supplied controllers shall require an explicit execution action and shall not be described as sandboxed unless isolation is provided.

#### 2.2.4 Observability and Performance Evaluation

- **2.2.4.1** Evaluation results shall use consistent field names, count definitions, and units for simulation time across CLI, GUI, and Python access. The result contents are specified in requirement 1.2.3.5.

- **2.2.4.2** Performance evaluation shall report simulation throughput and the overhead of collecting collision, goal, and timing measurements under a documented workload, including hardware, scene configuration, physics step size, and rendering settings.

- **2.2.4.3** For the same sequence of simulator observations, changing viewer playback pacing shall not change collision counts, goal-arrival status, or arrival time. Arrival time and timeout limits shall use simulation time rather than wall-clock time.

## Implemented measurement examples

- Collision occurrence and separate contact-event count.
- Goal arrival and simulation arrival time; unavailable arrival time when not reached.
- Elapsed simulation time and execution status.
- Robot position, yaw, planar speed and acceleration telemetry.

These examples evaluate behaviour; they do not prevent collisions or guarantee eventual arrival. Current contact exclusions, fixed target convention and unavailable-data cases are documented in [Design](Design). Verification is covered in report Chapter 7 and [Testing](Testing).
