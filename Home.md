# NavProbe

NavProbe is an installable Python package for randomized test-case generation and simulation-based testing of mobile robot navigation. Python generates environment layouts, Scenic samples constrained static-object placements, and MuJoCo runs supplied or bundled robots and controllers. CLI and GUI provide access to existing operations; a public Python API exposes some operations, with broader library coverage planned.

Current support includes corridors, circular/figure-eight loops, BSP dungeons with rectangular or circular rooms, DFS/Prim/Growing Tree mazes, static boxes, previews, manual scenario JSON saving/loading, environment XML export, and built-in or imported experiments. Dynamic obstacles, LoomRV runtime monitoring, campaigns, and comparative reporting remain planned. Simulated sensors are a longer-term extension beyond the December milestone.

The objective is to **test robot behaviour, including failures**, rather than develop navigation algorithms or guarantee collision-free control. Automatic test-case archiving, provenance management, and historical replay are outside scope; manual exports remain available.

- [Requirements](Requirements) — target capabilities and scope.
- [Use Cases](Use-Cases) — generation, execution, and violation inspection.
- [Design](Design) — pipeline, interfaces, assumptions, and planned extensions.
- [Diagrams](Diagrams) — current and conceptual views, with editable PlantUML sources.
- [Related Work](Related-Work) — literature reviewed in Chapter 3.
- [Source code](https://github.com/Ahmet-Hamza-Cakmak/CMPE492-Senior-Project) · [PyPI](https://pypi.org/project/navprobe/)

This wiki follows the current report draft. Implementation descriptions refer to that draft's development state; an older published PyPI release may expose fewer capabilities.
