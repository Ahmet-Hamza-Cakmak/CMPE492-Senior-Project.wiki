# Requirements

These requirements follow Chapter 5 of the report and describe the **intended complete framework**, not a list of completed features. Dynamic agents, LoomRV runtime monitoring, automated campaigns, and comparative analysis remain planned. Existing operations are partly available through the public `navprobe` Python API; complete API coverage and a general map interface remain planned.

**Scope:** NavProbe tests supplied controllers. Automatic archiving of tested scenarios, provenance management, and historical replay are outside scope. Users may explicitly save or export scenario JSON/XML independently of execution. Users manage any experimental archives themselves.

**Longer-term scope:** Simulated sensor support is beyond the December milestone. NavProbe would supply readings to user-provided controllers; interpretation, mapping, navigation planning, and control remain those controllers' responsibilities.

Researchers/test engineers configure tests; controller developers supply models and controllers; automation can invoke unattended workflows. CLI and GUI are interfaces, not actors. See [Use Cases](Use-Cases).

IDs match the report: `1` = functional, `2` = non-functional; the next number distinguishes user (`1`) and system (`2`) requirements. User requirements describe needs from the software; system requirements describe the functions and rules that meet them.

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
- **1.1.2.2** The user shall be able to select monitored navigation specifications and configure their thresholds, units, and time bounds.
- **1.1.2.3** The user shall be able to configure a finite campaign, including selected cases, controller versions, execution limits, and failure-handling policy.
- **1.1.2.4** The user shall be able to start and cancel executions and inspect their status through the CLI and GUI.

#### 1.1.3 Results and Comparison

- **1.1.3.1** The user shall be able to inspect run outcomes and specification violations with their simulation timestamps and supporting observations.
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
- **1.2.3.3** The system shall send observations and their simulation timestamps to the selected runtime monitors, allowing several properties to be checked during the same run. These checks shall use simulation time. Monitoring a standalone Full ZIP script shall require a compatible interface that supplies the necessary observations; launching the script alone shall not be treated as a monitored run.
- **1.2.3.4** The system shall update the reported result of each monitored property as observations arrive. Depending on the property's rules, a result may indicate satisfaction, violation, or that there is not yet enough information to decide. If the run ends without enough information, the result shall remain inconclusive where those rules require it.
- **1.2.3.5** For each violation, the system shall report which property was violated, when it happened in simulation time, and any available observations that help explain it.
- **1.2.3.6** The system shall give the robot controller information according to the selected mode. Known-map mode shall provide the static map and current moving-object states. A future sensor-based mode shall provide simulated sensor readings with timestamps, leaving their interpretation and navigation decisions to the supplied controller. Neither mode shall reveal moving objects' controllers, internal decision-making state, goals, or future paths.
- **1.2.3.7** For the future sensor extension, the system shall allow a simulated distance sensor to be added through a defined interface. Its documentation shall explain how far and in which directions it can detect objects, how often readings are produced, and how objects block its view. The simulator shall retain the complete environment for physics and evaluation even when the robot controller receives only sensor readings.

#### 1.2.4 Campaigns and Shared Interfaces

- **1.2.4.1** For each test run, the system shall apply the configured execution limits, allow cancellation, and follow the selected rule for stopping or continuing the remaining tests after a failure.
- **1.2.4.2** The system shall report separately whether a scenario could not be generated, a run failed because of a software or simulation error, a run was cancelled, or the robot violated a monitored property.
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
- **2.1.2.3** Reports shall distinguish controller behavior under test from infrastructure failures and disclose monitoring assumptions, incomplete observations, and evaluation limits.

### 2.2 System Requirements

#### 2.2.1 Configuration Integrity

- **2.2.1.1** User-requested scenario saving and export shall preserve the selected configuration and concrete placements according to the documented format.
- **2.2.1.2** Generation seeds and relevant simulation settings shall be configurable and documented; identical trajectories across arbitrary platforms and dependency versions are not guaranteed.

#### 2.2.2 Modularity and Maintainability

- **2.2.2.1** New layout generators, population providers, and monitor types shall integrate through defined extension interfaces without duplicating generation or evaluation logic in CLI and GUI handlers.
- **2.2.2.2** Optional GUI dependencies shall not be required for non-graphical generation and validation; loading saved concrete placements shall not require resampling through Scenic.
- **2.2.2.3** The public API shall document parameter and result types, units, coordinate frames, lifecycle behavior, and exceptions, with runnable examples and documented compatibility changes between releases.
- **2.2.2.4** Importing the core library shall not start an interactive prompt, a graphical application, or a simulation; these activities shall require explicit calls.

#### 2.2.3 Robustness and Safe Artifact Handling

- **2.2.3.1** A failed or cancelled worker shall release its execution resources and leave the application able to accept another run.
- **2.2.3.2** Invalid or incomplete inputs shall produce a diagnostic and shall not be reported as successful executions.
- **2.2.3.3** Experiment-archive extraction shall reject paths that escape its designated extraction directory.
- **2.2.3.4** Validation of imported configurations shall not execute controller code; launching user-supplied controllers shall require an explicit execution action and shall not be described as sandboxed unless isolation is provided.

#### 2.2.4 Observability and Performance Evaluation

- **2.2.4.1** Violation reports shall use consistent property identifiers, simulation-time units, and observation formats across CLI, GUI, and Python access. The report contents are specified in requirement 1.2.3.5.
- **2.2.4.2** Performance evaluation shall report simulation throughput and monitoring overhead under a documented workload, including hardware, step size, active properties, and recording settings.
- **2.2.4.3** Changing viewer playback speed or introducing rendering delays shall not change monitoring results for the same timestamped observation trace. Simulation-time evaluation is specified in requirement 1.2.3.3.

A numerical performance budget will be established during evaluation. Hard real-time execution and identical trajectories across arbitrary platforms and dependency versions are not guaranteed.

## Example Monitored Navigation Properties

These are **some proposed examples, not a complete list**. They need not all apply to every test and are not all implemented. They describe robot behaviour under test; NavProbe evaluates them without guaranteeing controller success.

- **Collision avoidance:** no forbidden contact; ground contact and other permitted contacts must be defined.
- **Obstacle clearance:** the robot footprint stays at least the configured distance from selected obstacles.
- **Goal deadline:** the robot reaches a goal region before a simulation-time deadline.
- **Speed bounds:** configured linear/angular speed limits apply over a selected interval or after a trigger.
- **Progress:** progress does not remain below a threshold for longer than allowed, except after goal completion.
- **Response:** a defined hazardous condition is followed by a specified response within a time bound.

A goal-deadline test can remain pending until the goal is reached or the deadline expires. Early cancellation may leave the result inconclusive. Task-level handling supplies these statuses around LoomRV property outputs. Discrete observations alone do not establish continuous-time guarantees.

Verification will be described in **Chapter 7, Implementation and Testing**, of the report; it is not a separate requirements section.
