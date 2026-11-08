# Requirements

These requirements are adapted from Chapter 5 of the project report and describe the **intended complete framework**, rather than a list of completed features. Dynamic agents, runtime monitoring, automated campaigns, full experiment replay with provenance, and comparative analysis remain target capabilities. Scenario saving/loading and rerunning are already supported; full experiment replay is broader than scenario reuse. Generation has validation and bounded sampling, but structured per-sample rejection reporting remains planned.

The primary user is a researcher or test engineer. A controller developer supplies models and controllers; automation may invoke non-interactive workflows. CLI and GUI are interfaces, not separate user roles.

IDs use the report's hierarchy: `1` = functional, `2` = non-functional; the next component distinguishes user (`1`) and system (`2`) requirements. Remaining components identify a topic and its individual requirement. User and system requirements give complementary perspectives on the same workflow.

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

#### 1.1.3 Results, Replay, and Comparison

- **1.1.3.1** The user shall be able to inspect run outcomes and specification violations with their simulation timestamps and supporting observations.
- **1.1.3.2** The user shall be able to request a new execution of a saved concrete test case and inspect any replay incompatibilities.
- **1.1.3.3** The user shall be able to compare controller versions on the same concrete cases and evaluation settings and export per-run and aggregate results.

### 1.2 System Requirements

#### 1.2.1 Generation Pipeline and Validation

- **1.2.1.1** The system shall generate environments in stages: ground, layout/walls, static population, and dynamic population, passing spatial context between stages and permitting optional population stages to be disabled.
- **1.2.1.2** The system shall expose corridor, loop, room/dungeon, and maze generators through a common layout interface.
- **1.2.1.3** The system shall provide randomized DFS, randomized frontier-edge Prim, and Growing Tree maze generation, with optional extra connections, independently of object population.
- **1.2.1.4** The system shall support independent generation seeds for randomized stages and retain sampled concrete values and placements rather than relying on seeds alone.
- **1.2.1.5** The system shall check parameter ranges, geometry bounds, initial-state compatibility, and the selected clearance/reachability policy before accepting a case.
- **1.2.1.6** The system shall record sample-rejection reasons, enforce a configured generation-attempt limit, and report exhaustion as generation failure.
- **1.2.1.7** The system shall label intentionally blocked cases according to the selected testing policy instead of interpreting every blocked path as a generator error.

#### 1.2.2 Scenario Storage and Export

- **1.2.2.1** The system shall save and reload editable scenario specifications and concrete test cases with schema-version information.
- **1.2.2.2** The system shall export MuJoCo environment XML and include or resolve the referenced assets needed to load it independently of the source checkout.
- **1.2.2.3** The system shall validate input format and required artifacts before launching an imported experiment.

#### 1.2.3 Simulation and Runtime Monitoring

- **1.2.3.1** The system shall execute compatible robot models and controllers in MuJoCo through defined initialization, control-step, and shutdown interfaces.
- **1.2.3.2** The system shall initialize selected dynamic-agent states and execute their configured behavior during simulation.
- **1.2.3.3** The system shall send timestamped observations to the selected runtime monitors and evaluate multiple specifications using simulation time.
- **1.2.3.4** The system shall record verdict updates according to the selected specification semantics, including pending or inconclusive outcomes where applicable.
- **1.2.3.5** The system shall record each violation with its run and test-case identifiers, specification version, simulation timestamp, and relevant observations.

#### 1.2.4 Campaigns and Shared Interfaces

- **1.2.4.1** The system shall create a distinct record for every attempted run and enforce configured completion, timeout, cancellation, and campaign-continuation policies.
- **1.2.4.2** The system shall distinguish generation failure, execution error, cancellation, and specification violation in recorded outcomes.
- **1.2.4.3** The system shall create a new run for replay, preserve the original record, and report missing or incompatible artifacts.
- **1.2.4.4** The system shall aggregate campaign results and associate exported summaries with their constituent runs and evaluation settings.
- **1.2.4.5** The system shall provide shared generation, execution, replay, and analysis services to the CLI and GUI, and allow automation to invoke non-interactive commands.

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
- **2.1.2.3** Reports shall distinguish controller behavior under test from infrastructure failures and disclose monitoring assumptions, incomplete observations, and known reproducibility limits.

### 2.2 System Requirements

#### 2.2.1 Reproducibility and Data Integrity

- **2.2.1.1** A run record shall identify concrete inputs, generation seeds, controller/model versions or digests, specification versions, and relevant simulator settings.
- **2.2.1.2** Replay shall preserve the selected concrete inputs and disclose version differences; bitwise-identical trajectories across platforms are not required.
- **2.2.1.3** A finalized run record shall remain unchanged when a case is replayed or evaluated with another controller.

#### 2.2.2 Modularity and Maintainability

- **2.2.2.1** New layout generators, population providers, and monitor types shall integrate through defined extension interfaces without duplicating generation or evaluation logic in CLI and GUI handlers.
- **2.2.2.2** Optional GUI dependencies shall not be required for non-graphical generation and validation; loading saved concrete placements shall not require resampling through Scenic.

#### 2.2.3 Robustness and Safe Artifact Handling

- **2.2.3.1** A failed or cancelled worker shall release its execution resources and leave the application able to accept another run.
- **2.2.3.2** Invalid or incomplete inputs shall produce a diagnostic and shall not be recorded as successful executions.
- **2.2.3.3** Experiment-archive extraction shall reject paths that escape its designated extraction directory.
- **2.2.3.4** Validation of imported configurations shall not execute controller code; launching user-supplied controllers shall require an explicit execution action and shall not be described as sandboxed unless isolation is provided.

#### 2.2.4 Observability and Performance Evaluation

- **2.2.4.1** Every reported violation shall be traceable to its run, specification, simulation time, and available supporting data.
- **2.2.4.2** Performance evaluation shall report simulation throughput and monitoring overhead under a documented workload, including hardware, step size, active properties, and recording settings.
- **2.2.4.3** Monitor deadlines and verdicts shall use simulation time independently of viewer playback speed or wall-clock rendering delays.

A numerical performance budget will be established during evaluation. Hard real-time execution and bitwise-identical trajectories across platforms are not claimed.

## Proposed Monitored Navigation Properties

These properties concern the **robot under test**; the framework's responsibility is to evaluate and record them, not to guarantee that a controller satisfies them.

- **Collision avoidance:** no forbidden contact; allowed contacts must be defined explicitly.
- **Obstacle clearance:** the robot footprint maintains a configured distance from designated obstacles.
- **Goal deadline:** the robot enters the goal region before a simulation-time deadline.
- **Speed bounds:** selected linear/angular limits hold over a defined interval or after a trigger.
- **Progress:** progress does not remain below a threshold for longer than the allowed interval, except after completion.
- **Response:** a hazardous condition is followed by a specified response within a time bound.

Verdicts depend on specification semantics and the observations available. Pending and inconclusive outcomes must be retained where applicable. Discretely sampled observations do not establish continuous-time guarantees on their own.

## Verification Approach

These are acceptance plans, not claims that all checks are complete.

| Requirement group | Verification evidence |
| --- | --- |
| Generation and persistence: 1.1.1, 1.2.1–1.2.2 | Configuration round trips, geometry/connectivity checks, seeded generation, attempt-limit failures, independent XML loading |
| Execution and monitoring: 1.1.2, 1.2.3–1.2.4 | Controlled errors, contacts, deadlines, cancellation, continuation policies, boundary timestamps, incomplete traces |
| Analysis and provenance: 1.1.3, 2.2.1, 2.2.4.1 | Replay/comparison cases, input identity, original-record preservation, violation evidence, incompatibility diagnostics |
| Usability and deployment: 2.1 | CLI/GUI acceptance checks, invalid-input feedback, clean installation, platform checks |
| Architecture and robustness: 2.2.2–2.2.3 | Extension interfaces, optional dependencies, worker recovery, archive paths, validation without controller execution |
| Performance: 2.2.4.2–2.2.4.3 | Documented workload measurements and playback-independent simulation-time semantics |

See [Diagrams](Diagrams) for the related use-case and design views.
