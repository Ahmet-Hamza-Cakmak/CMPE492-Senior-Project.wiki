# Design

## Shared library services

The public `navprobe` API exposes configuration, generation, explicit persistence, preparation and execution. CLI and GUI delegate to shared services rather than maintaining separate generation implementations. Importing the core library starts no prompt, window or simulation. TOML is the documented CLI/library default; programmatic options remain supported and GUI import is optional.

## Pipelined environment generation

Layout geometry is derived first. Scene construction then applies **ground → walls → static population → dynamic population → lighting**. Concrete population records support validation, preview and MuJoCo construction independently of Scenic's internal object classes.

Corridors and loops support their documented terrain modes. BSP dungeons and DFS/Prim/Growing Tree mazes use flat terrain. Scenic samples populations within generated geometry; Python owns topology and runtime execution. Layout, population and terrain seeds have distinct roles.

Robot footprint inference estimates a conservative planar radius from collision geometry, with a configurable margin and manual override. It is not a complete analysis of articulation or dynamics. Static placement reachability uses its configured radius; a planner can request more clearance and consequently reject a generated scene. Users may need wider passages or different clutter settings. Connectivity is not a guarantee of successful navigation.

## Static and dynamic populations

Static boxes use constrained placement with the documented navigation or clear-route policy. Dynamic cylinders support bouncing and go/stop motion. Go and stop durations are sampled at runtime within configured bounds. Mixed mode independently assigns types with equal probability: total count is controlled, exact red/green counts are not guaranteed. Bouncing agents are red; go/stop agents are green.

Dynamic movement is kinematic and bounces at geometry or actual robot contact. Small configured angle/speed variation changes reflected movement. Inflated protective robot bounces are not used to hide collisions. Kinematic interaction is not a full momentum/restitution model.

Current-state world observations expose agent positions/orientations and velocities without obstacle policies, internal decisions or future trajectories. Managed controllers also receive MuJoCo model/data access, so this API is not a security isolation boundary. A general external map contract and broader sensor adapter remain extensions.

## Robot/controller examples

- `simple_robot`: line following or obstacle-aware A* on supported flat layouts.
- `google_robot`: mobile adaptation with its bundled line follower.
- `tiago_robot`: laser/sonar DWA with known-map global A*; local hits are treated as stationary between updates.
- `tiago_predictive_robot`: additional author-supplied term-project tracker/DWA adapted to NavProbe geometry, retaining global A*. Tracks estimate motion from range hits, not privileged obstacle velocities. Constant-velocity forecasts cannot anticipate uncertain stops or bounces. The original controller is retained.

The predictive adapter does not import the course simulator or its tile-based PRM. See the development checkout's `docs/tiago-predictive.md` for fitting priors and computational limitations. Automatic TIAGo driving requires flat terrain and auto/dwa mode.

## Execution and measurements

Headless library sessions advance physics explicitly and expose results. The GUI starts a separate worker and reads live measurement messages; imported standalone scripts retain their own loops and require compatible observation integration to produce framework measurements. Imported Python requires an explicit trust/execution decision and is not sandboxed.

Runtime evaluation records collision occurrence and separate contact episodes, goal arrival, simulation arrival time, elapsed simulation time, and robot telemetry. Collision counting is independent of fault: an obstacle striking the robot counts. Sustained contact is not counted once per physics step. Default ground contacts are excluded. A supported robot is identified by its unique articulated root; ambiguous imported models can have unavailable measurements.

Generated open missions use the implemented 0.25 m target-distance convention. Closed layouts and imports without a defined goal have unavailable goal measurements. Arrival time remains unavailable until arrival; collision and arrival outcomes are independent. Reset clears measurements. Session results remain readable after closure.

Runs have **no application-enforced time limit**. Status distinguishes running, closed, interrupted and execution error. The system does not automatically stop solely because the goal is reached. Advanced temporal-logic monitoring is outside scope.

## Limits and future work

Campaign orchestration, aggregate comparisons/exports, configurable contact/goal policies, a general external map contract and broader sensor adapters are not claimed as completed. Explicit scenario JSON/XML exports remain available; execution does not automatically create an archive or replay record. Navigation, SLAM and controller success remain the tested controller's responsibility.

[Diagrams](Diagrams) · [Testing](Testing) · [Requirements](Requirements)
