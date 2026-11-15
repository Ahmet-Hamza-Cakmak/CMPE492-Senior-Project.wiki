# Diagrams

These sources follow the current report. File prefixes are stable identifiers, **not report figure numbers**. Supporting views 04, 06, and 07 are not currently embedded as figures in the report. Target diagrams do not imply completed implementation.

See [Requirements](Requirements), [Use Cases](Use-Cases), and [Design](Design) for scope and interpretation.

## Index

- [Generation use cases](#01-use-cases-generation)
- [Execution use cases](#02-use-cases-execution)
- [Results and violation inspection](#03-use-cases-analysis)
- [Logical information model](#04-information-structure)
- [Generation and campaign activity](#05-generation-and-campaign-activity)
- [Simulation and monitoring sequence](#06-runtime-monitoring-sequence)
- [System components](#07-system-components)
- [Extension interfaces](#08-extension-interfaces)
- [Implemented architecture](#09-current-architecture)
- [Managed execution lifecycle](#10-current-execution)
- [Environment-generation pipeline](#11-environment-generation-pipeline)
- [Maze-generation workflow](#12-maze-generation)

<a id="01-use-cases-generation"></a>

## Generation use cases

Target scope; configure, generate, validate, preview, and optionally save/export.

![Generation use cases — 01-use-cases-generation](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/01-use-cases-generation.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/01-use-cases-generation.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/01-use-cases-generation.puml)

<a id="02-use-cases-execution"></a>

## Execution use cases

Target scope; campaigns, monitored execution, and status/verdict reporting.

![Execution use cases — 02-use-cases-execution](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/02-use-cases-execution.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/02-use-cases-execution.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/02-use-cases-execution.puml)

<a id="03-use-cases-analysis"></a>

## Results and violation inspection

Target scope; summaries, violation inspection, comparisons, and optional result export. No historical replay.

![Results and violation inspection — 03-use-cases-analysis](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/03-use-cases-analysis.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/03-use-cases-analysis.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/03-use-cases-analysis.puml)

<a id="04-information-structure"></a>

## Logical information model

Supporting conceptual view; runtime information and user-requested exports, not an archival schema.

![Logical information model — 04-information-structure](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/04-information-structure.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/04-information-structure.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/04-information-structure.puml)

<a id="05-generation-and-campaign-activity"></a>

## Generation and campaign activity

Target workflow; two panels used together as Figure 6.4 in the report. Dynamic agents, monitors, and campaign coordination remain planned.

![Generation and campaign activity — 05-generation-activity](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/05-generation-activity.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/05-generation-activity.png)

![Generation and campaign activity — 05-campaign-activity](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/05-campaign-activity.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/05-campaign-activity.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/05-generation-and-campaign-activity.puml)

<a id="06-runtime-monitoring-sequence"></a>

## Simulation and monitoring sequence

Supporting proposed integration; LoomRV property outputs plus task-status handling. Standalone scripts require an observation interface.

![Simulation and monitoring sequence — 06-runtime-monitoring-sequence](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/06-runtime-monitoring-sequence.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/06-runtime-monitoring-sequence.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/06-runtime-monitoring-sequence.puml)

<a id="07-system-components"></a>

## System components

Supporting target architecture; monitoring, dynamic execution, and campaign services remain planned.

![System components — 07-system-components](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/07-system-components.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/07-system-components.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/07-system-components.puml)

<a id="08-extension-interfaces"></a>

## Extension interfaces

Conceptual contracts, not exact current Python classes or signatures.

![Extension interfaces — 08-extension-interfaces](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/08-extension-interfaces.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/08-extension-interfaces.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/08-extension-interfaces.puml)

<a id="09-current-architecture"></a>

## Implemented architecture

Current development implementation; shared CLI/GUI modules under navprobe.

![Implemented architecture — 09-current-architecture](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/09-current-architecture.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/09-current-architecture.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/09-current-architecture.puml)

<a id="10-current-execution"></a>

## Managed execution lifecycle

Current managed controller/physics lifecycle. Standalone Full ZIP entry points own their loops.

![Managed execution lifecycle — 10-current-execution](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/10-current-execution.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/10-current-execution.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/10-current-execution.puml)

<a id="11-environment-generation-pipeline"></a>

## Environment-generation pipeline

Mixed current/planned workflow; static population is implemented, dynamic agents and monitoring remain planned.

![Environment-generation pipeline — 11-environment-generation-pipeline](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/11-environment-generation-pipeline.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/11-environment-generation-pipeline.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/11-environment-generation-pipeline.puml)

<a id="12-maze-generation"></a>

## Maze-generation workflow

Current implementation; DFS, frontier-edge Prim, Growing Tree, extra connections, and geometry conversion.

![Maze-generation workflow — 12-maze-generation](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/12-maze-generation.png)

[Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/12-maze-generation.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/12-maze-generation.puml)
