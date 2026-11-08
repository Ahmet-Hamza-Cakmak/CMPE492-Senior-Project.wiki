# Diagrams

These diagrams come from the project report. Each entry identifies whether it describes current implementation, conceptual design, or intended scope. Target diagrams include capabilities that are not implemented yet; see [Requirements](Requirements).

Rendered images are embedded below. Each diagram also has a downloadable PlantUML source for local editing and rendering.

## Index

- [Generation use cases](#01-use-cases-generation) — Target scope
- [Execution use cases](#02-use-cases-execution) — Target scope
- [Analysis use cases](#03-use-cases-analysis) — Target scope
- [Logical information model](#04-information-structure) — Conceptual design
- [Generation and campaign activity](#05-generation-and-campaign-activity) — Target workflow
- [Simulation and monitoring sequence](#06-runtime-monitoring-sequence) — Proposed integration
- [System components](#07-system-components) — Target architecture
- [Extension interfaces](#08-extension-interfaces) — Conceptual contracts
- [Implemented architecture](#09-current-architecture) — Current implementation
- [Managed execution lifecycle](#10-current-execution) — Current implementation
- [Environment-generation pipeline](#11-environment-generation-pipeline) — Mixed current/target workflow
- [Maze-generation workflow](#12-maze-generation) — Current implementation

<a id="01-use-cases-generation"></a>

## Generation use cases

**Status:** Target scope. Configure, generate, validate, preview, and save scenarios.

![Generation use cases](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/01-use-cases-generation.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/01-use-cases-generation.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/01-use-cases-generation.png)

<a id="02-use-cases-execution"></a>

## Execution use cases

**Status:** Target scope. Execute campaigns with controllers, monitoring, and recording.

![Execution use cases](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/02-use-cases-execution.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/02-use-cases-execution.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/02-use-cases-execution.png)

<a id="03-use-cases-analysis"></a>

## Analysis use cases

**Status:** Target scope. Inspect results, replay failures, and compare controllers.

![Analysis use cases](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/03-use-cases-analysis.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/03-use-cases-analysis.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/03-use-cases-analysis.png)

<a id="04-information-structure"></a>

## Logical information model

**Status:** Conceptual design. Relationships between specifications, cases, runs, properties, and artifacts; this does not require a database.

![Logical information model](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/04-information-structure.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/04-information-structure.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/04-information-structure.png)

<a id="05-generation-and-campaign-activity"></a>

## Generation and campaign activity

**Status:** Target workflow. Generation through execution, including proposed dynamic agents and campaigns.

![Generation and campaign activity](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/05-generation-and-campaign-activity.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/05-generation-and-campaign-activity.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/05-generation-and-campaign-activity.png)

<a id="06-runtime-monitoring-sequence"></a>

## Simulation and monitoring sequence

**Status:** Proposed integration. Controller/physics updates, monitor observations, and retained results.

![Simulation and monitoring sequence](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/06-runtime-monitoring-sequence.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/06-runtime-monitoring-sequence.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/06-runtime-monitoring-sequence.png)

<a id="07-system-components"></a>

## System components

**Status:** Target architecture. Interfaces, application services, generation, execution, monitoring, and storage.

![System components](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/07-system-components.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/07-system-components.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/07-system-components.png)

<a id="08-extension-interfaces"></a>

## Extension interfaces

**Status:** Conceptual contracts. Possible generator and monitor interfaces; these are not an exact transcription of current Python signatures.

![Extension interfaces](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/08-extension-interfaces.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/08-extension-interfaces.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/08-extension-interfaces.png)

<a id="09-current-architecture"></a>

## Implemented architecture

**Status:** Current implementation. Existing CLI, GUI, generation, navigation, import, and simulation modules.

![Implemented architecture](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/09-current-architecture.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/09-current-architecture.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/09-current-architecture.png)

<a id="10-current-execution"></a>

## Managed execution lifecycle

**Status:** Current implementation. Initialization, controller steps, physics, viewer timing, and cleanup for managed controllers; standalone packages own their execution loops.

![Managed execution lifecycle](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/10-current-execution.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/10-current-execution.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/10-current-execution.png)

<a id="11-environment-generation-pipeline"></a>

## Environment-generation pipeline

**Status:** Mixed current/target workflow. Static generation is implemented; dynamic population and runtime monitoring shown in the wider workflow are planned.

![Environment-generation pipeline](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/11-environment-generation-pipeline.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/11-environment-generation-pipeline.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/11-environment-generation-pipeline.png)

<a id="12-maze-generation"></a>

## Maze-generation workflow

**Status:** Current implementation. DFS, frontier-edge Prim, Growing Tree, optional extra connections, and geometry conversion.

![Maze-generation workflow](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/12-maze-generation.png)

[PlantUML source](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/12-maze-generation.puml) · [Full-size image](https://raw.githubusercontent.com/wiki/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project/diagrams/12-maze-generation.png)
