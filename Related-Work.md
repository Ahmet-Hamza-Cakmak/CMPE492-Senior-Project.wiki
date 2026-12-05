# Related Work

 Randomized testing of mobile robots draws on several research areas: automated experiment generation, probabilistic scenario modelling, procedural environment construction, and runtime verification. These areas address different parts of the same problem. A generator determines which situations are explored, a simulator executes the robot in those situations, and an evaluation method establishes what can be concluded from the observations. This chapter reviews both the methods selected for the project and related approaches that motivate its objectives or provide useful comparisons.

## Simulation-Based Testing of Robotic Systems
Simulation allows robot behaviour to be examined under controlled conditions
that can be repeated and varied. However, the usefulness of an experiment depends
on the situations represented and the criteria used to evaluate them. Araujo,
Mousavi, and Varshosaz survey testing, validation, and verification techniques
for robotic and autonomous systems [araujo2023testing](https://doi.org/10.1145/3542945). Their review places
simulation, formal methods, and runtime monitoring within a broader collection
of assurance techniques. It provides context for treating generation and
monitoring as complementary parts of an evaluation process rather than
independent demonstrations.

MazraehKhatiri's dissertation combines simulation-based testing with runtime safety monitoring [mazraehkhatiri2025thesis](https://sonar.ch/global/documents/335781). It presents Surrealist for search-based scenario generation informed by operational data, Aerialist for test orchestration, and Superialist for anomaly-based monitoring. Its applications include UAVs and quadrupedal robots. This work is closely related to the motivation of the present project: varied pre-deployment experiments and execution observations can reveal weaknesses that fixed demonstrations miss. The approaches differ in how they assess behaviour. The dissertation investigates anomaly-based warnings, whereas this project measures collision events, goal arrival and simulation arrival time. These are complementary objectives, but an anomaly and a specification violation do not necessarily mean the same thing.

## Randomized and Specification-Guided Test Generation
Dreossi et al. introduce VerifAI as a toolkit connecting simulation with formal
models and specifications [dreossi2019verifai](https://arxiv.org/abs/1902.04245). Its capabilities include
model-based fuzz testing, temporal-logic falsification, and counterexample
analysis. VerifAI illustrates how environmental variation can be connected to
requirements and the investigation of failing executions. This is relevant to
the overall testing workflow even though the project does not integrate the
VerifAI toolkit.

Innes and Ramamoorthy study automated testing of robotic controllers using temporal logic specifications and adaptive experiment design [innes2022adaptive](https://arxiv.org/abs/2109.08071). They use information from earlier experiments to guide the selection of subsequent tests. Their approach highlights a distinction between generating varied cases and allocating a testing budget towards informative cases. The present project's seeded randomized generation provides a baseline; adaptive selection is a related strategy rather than an implemented capability.

Together, these works motivate preserving test inputs and execution outcomes so that failures can be investigated and experiments compared. In NavProbe, users manage any experimental archives themselves; manual exports and in-memory result comparison do not imply automatic test-case archiving. These works also show why the number of generated cases alone is an insufficient measure of testing quality. The sampling policy and the requirements being evaluated determine which behaviours the experiments are likely to expose.

## Probabilistic Scenario Specification
Probabilistic programming provides a way to describe models containing random
choices and to condition those choices on observations or constraints.
Van de Meent et al. explain these foundations and the role of inference in
probabilistic programs [vandemeent2021ppl](https://arxiv.org/abs/1809.10756). This background helps distinguish
a probabilistic scenario description from a list of independently randomised
parameters: the relationships and conditions imposed on those parameters are
part of the model.

Scenic specialises probabilistic programming for physical environments. Fremont et al. introduce spatial constructs for expressing relationships between objects and sampling scenes subject to constraints [fremont2019scenic](https://people.eecs.berkeley.edu/ sseshia/pubdir/pldi19-scenic.pdf). The expanded journal treatment develops the language for scenario specification and data generation, including descriptions of agent behaviours [fremont2023scenic](https://link.springer.com/article/10.1007/s10994-021-06120-5). A Scenic program therefore describes a family of admissible scenarios rather than a single fixed arrangement.

These spatial constructs motivate the selection of Scenic for constrained population. Its role within the project's procedural-generation workflow is defined in [Design: Environment-generation pipeline](Design#environment-generation-pipeline); using Scenic for population rather than topology is a project choice, not a limitation of the language.

## Procedural Environment Generation
Procedural layouts provide spatial variation before objects are added. Putra,
Tarigan, and Zamzami investigate two-dimensional dungeon generation using Binary
Space Partitioning (BSP) and L-systems [putra2023dungeon](https://doi.org/10.1109/IC3INA60834.2023.10285811). Their combination
of room organisation and corridor construction is relevant to generating
connected indoor environments. The present project uses BSP partitions and
axis-aligned passages, without implementing the paper's L-system method. This
comparison concerns the published method description; detailed reproduction of
its algorithm is not claimed.

Vieira et al. also investigate mansion and dungeon generation through BSP segmentation, room connections, and structural post-processing [vieira2026dungeons](https://arxiv.org/abs/2606.03857). Their work supports considering layout construction and connectivity assessment as separate stages. Although these publications concern game environments, connected rooms and passages provide useful structures for navigation experiments. Applying such structures to robotics requires additional geometric checks: a connected room graph does not establish that a robot with a nonzero footprint can traverse every passage. Obstacle placement can further change the available free space, making validation after population necessary.

### Maze Generation for Controlled Layout Variation
Maze generators provide a complementary approach to connected-room layouts.
Buck describes recursive backtracking, randomized Prim, and Growing Tree among
other generators [buck2011mazes](https://weblog.jamisbuck.org/2011/2/7/maze-generation-algorithm-recap.html). Recursive backtracking tends to produce
extended winding passages, while randomized Prim gives a contrasting branching
structure. Growing Tree exposes the choice of active cell as a parameter, which
can reproduce backtracking or produce Prim-like behaviour. These tendencies
motivate testing different structural distributions rather than treating one
random maze generator as representative of all mazes.

Li discusses recursive backtracking and other maze-generation approaches in *Maze Generation Algorithms: A Comparative Research with a Focus on Recursive Backtracking in OCaml* [li2025mazes](https://www.scitepress.org/Papers/2025/143608/143608.pdf). Čarapina et al. compare maze generators and solution characteristics in an educational mobile application [carapina2024mazes](https://www.mdpi.com/1999-4893/17/9/404). These works support considering generation policy, route structure, and computational cost as distinct aspects of maze construction. Their educational and algorithmic evaluations do not establish a ranking of difficulty for physical robot controllers.

Melbinger's master's thesis, *A Learning Environment for Teaching Maze Algorithms*, explicitly discusses Growing Tree and its configurable selection policy [melbinger2015mazes](https://repositum.tuwien.at/handle/20.500.12708/4138). This supports using a tunable policy alongside DFS and Prim in the present project. The original perfect-maze topology is a spanning tree; adding extra connections introduces alternative routes. Passage width, controller knowledge of the map, and obstacle placement must also be considered when interpreting a navigation experiment. In particular, dead-end counts alone do not predict difficulty for a controller with a complete map.

## Runtime Verification for Robot Navigation
Runtime verification assesses an observed execution against a specification.
Ulus and Belta demonstrate its application to mobile-robot navigation using a
layered architecture with monitors embedded in the navigation
stack [ulus2019reactive](https://arxiv.org/abs/1902.04024). They describe safety requirements with temporal
logic and mission specifications with regular expressions. Their case study
shows how formal requirements can be related to navigation observations. An
important distinction is that their monitors participate in reactive control;
the present project's emphasis is on evaluating the controller under test and
recording its violations, rather than preventing every violation.

Demir and Ulus propose an online framework for multi-property temporal-logic monitoring [demir2026multiproperty](https://arxiv.org/abs/2605.13668). Their method represents past-time LTL and MTL properties in a shared graph, allowing common subformula results to be reused while retaining separate outputs for individual properties. This is related research on richer runtime verification. NavProbe does not integrate LoomRV or temporal-logic evaluation; its agreed monitoring scope is per-run collision, goal and timing measurements.

For integration with a robot simulator, the observed signals, timestamp conventions, and property meanings must be defined explicitly. Monitoring geometric contact, for example, requires a mapping from simulator contacts to the events relevant to a collision requirement. Goal completion and termination also require task-level interpretation. Selecting a monitoring engine supplies an evaluation mechanism; it does not remove the need to define the experimental requirements and the observations on which they depend.

## Navigation Evaluation and Benchmarking
Karwowski and Szynkiewicz present quantitative metrics for benchmarking
human-aware robot navigation [karwowski2023metrics](https://doi.org/10.1109/ACCESS.2023.3299178). Their measures include
general navigation performance as well as social aspects. Goal-reaching time,
path length, and obstacle proximity are relevant even when a test contains no
human agents. These measures can inform the project's evaluation criteria,
while human-specific measures become relevant if the corresponding interactions
are modelled. A numerical performance metric and an online requirement verdict
serve different purposes; translating one into the other requires explicit
thresholds and temporal interpretation.

Biswas et al. introduce SocNavBench as a simulation testing framework for social navigation [biswas2022socnavbench](https://doi.org/10.1145/3476413). Its repeatable scenarios and suite of metrics address the difficulty of comparing navigation methods under consistent conditions. The emphasis on evaluation is relevant beyond social navigation, although human-interaction assumptions should not be transferred to generic moving obstacles without justification. For this project, the work provides a comparison for scenario reuse and systematic evaluation, rather than a framework claimed to be incorporated into the implementation.

## Chapter Summary

The reviewed work motivates varied test conditions and explicit evaluation. Probabilistic specification and procedural generation support varied environments; implemented runtime evaluation measures collisions, arrival and simulation time. Temporal monitoring remains literature context, not a selected integration. Adaptive testing, anomaly detection, and social-navigation benchmarking offer comparisons and possible future directions; their inclusion in this review does not imply integration into the implementation. [Design](Design) develops the selected approach.
