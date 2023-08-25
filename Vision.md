atomCAD is a CAD/CAM environment for atomistic part design and assembly specification for larger components and systems developed by Machine Phase Systems and a team of open-source collaborators. As a molecular nanotechnology company, our strategy is to (1) develop a first generation of manufacturing capability, and (2) develop the community of nano-mechanical engineers and products or components designed by those engineers. We feel strongly that the for a molecular nanotechnology industry to exist, there must be such a society of engineers that transcends any single company, and a public body of knowledge capturing best practices for nano-mechanical engineering design. Competing companies in this space are hiring engineers and training them on in-house tools where they create designs never to be seen by the outside world. We believe strongly that needs to change, and atomCAD is the forefront of that change.

To develop an external community of nano-engineers there needs to be:

1. A current and actively maintained **engineering body of knowledge**. This starts with, but is more than the content of Nanosystems. From Nanosystems and related work it would codify the generally accepted design rules of nano-scale machine parts, and elucidate the tradeoffs involved when deciding between alternate options. It would also include, much like mechanical engineering handbooks, an encyclopedia of components serving a wide range of functions, and instructions for instantiating these components within an assembly. 

2. A **series of tutorials** and reference material for getting someone with relevant background in the physical sciences up to speed with scaling laws and the unique features of the nano world, like van der Waals forces and superlubricity, and training in the tools that we develop so that they can participate in engineering design of atomically precise machinery. 

3. **Social networks** through which to share and exchange ideas, and to build a community of people who feel connected to each other and to the project as a whole.  **Conferences and workshops** would provide a nexus for collaboration and learning, as well help drive the metronome of progress moving forward. 

4. **Financial incentives** enabling these budding engineers to earn income from their design work, and thereby work in this field professionally rather than as just a part-time hobby.  The most enthusiastic and best engineers would do this work anyway, but we need more than the small handful of people that represents. 

5. **Open-source tools** for nano-mechanical engineering design, ranging in scope from individual parts and components to entire industrial factories at the atomic scale.

atomCAD is the last item on this list, but we envision this open-source CAD/CAM software as a part of a cohesive whole strategy for building and growing a self-sustaining community of atomistic design engineers beyond the confines of any one company or project, and thereby create the technical base upon which this new molecular machine design industry can rely.

As of August 2023, the atomCAD code base is not much more than the rendering pipeline, which has been heavily optimized to handle, at performant speeds, >100M atoms onscreen at the same time on a typical laptop or desktop workstations, and a few branches in which we are prototyping various UI elements for editing molecules.

### Cross-platform support

atomCAD currently compiles for macOS, Linux, Windows, Android, and the web. iOS support is in the works.  All of these platforms are, and will continue to be maintained with first-class levels of support. atomCAD should run anywhere, including from within all commonly used browsers, no matter the device.

Browser support is currently achieved with web assembly + webgpu for both display graphics and GPU compute. The engine will be transitioned to use webgl as a fallback when webgpu is not available, with at least the core functionality supported. In this way someone may use atomCAD for the first time just by clicking a link, and find themselves within a full-interactive tutorial.

Some essential parts of atomistic machine design, such as molecular dynamics and ab-initio quantum mechanics simulations, are extremely computationally heavy. GPU-accelerated implementations of a curated set of these algorithms will be available on all devices capable of supporting them, but for other users and for larger models there will be opt-in cloud compute capabilities.

### Intuitive user interface

We should draw inspiration where it makes sense from existing molecular modeling tools such as NanoEngineer-1 and SAMSON Connect. But it is envisioned that atomCAD will adopt the clean user interface of more modern parametric design software like Shapr3D, which has an extremely intuitive feel, especially when interacting using multitouch and stylus interfaces, and go beyond to incorporate new ideas and new visual mediums like VR.

Molecular design is intrinsically related to geometry and geometric intuition is critical. Being able to express geometric relationships on-screen more clearly, and to interact with models in physical ways (touch, stylus, or 6DOF input) is critical to making a CAD/CAM environment that is intuitive and easy to pick up.

### Hardware description language

A core part of this project, as envisioned, is to define the internal representation of parts and assemblies in such a way that there is a 1:1 mapping between the internal model and a textual/code-like hardware definition language, and to specify the semantics of editing operations which interact on this model, in order to provide not just your typical undo/redo history tree, but also capabilities currently unheard of in traditional CAD/CAM software. This includes:

1. Distributed **version control** which allows concurrent changes to the same model or assembly, perhaps by different engineers at the same time or by long-lived experimental branches trying out different features, and merging changes automatically and without need for conflict resolution unless the exact same area is changed (more reliable than git’s 3-way merge). 

2. Storing complete **edit history** of a file in compact form, while being able to **revert** historical edits and have the changes propagate down the edit history to the model, allowing the history to be cleaned up for viewing or review. 

3. Interfacing templated part definitions with the **user interface**, such that merely importing a template file automatically extends the user interface to enable creating new parts from that template, instantiated with parameters taken from inferred UI elements. 

4. **Programmatically create** components or whole assemblies, using the functional and macro capabilities of the hardware definition language. For example, a Verilog or Chisel-like DSL could be used to specify logic, which compiles down to rod, gear, and spring systems of the sort described in Nanosystems. These code-like project files could be edited either in textual form or by flowcharts in the GUI. 

5. Use **generative AI**, trained on the nano-mechanical engineering body of knowledge, to increase productivity by suggesting various ghost-rendered alternative designs while you edit a part or assembly, with “tab-complete” semantics, or to translate natural language descriptions into full working parts.

Existing parametric modeling CAD environments such as OpenSCAD and libfive show how parts of this vision can be achieved in the domain of non-atomistic engineering design.  We will have to take these approaches, adapt them to the constraints of atomic modeling, and expand greatly upon them.

In the long run, power users and systems engineers will probably interact primarily with the the hardware description language directly, only interacting with the user interface for defining the base level of parts, or visualizing the assembled design. However the primary point of interface and first contact with the application will be the 3D view, as this is the most intuitive interaction mode newly onboarded nano-mechanical engineers.