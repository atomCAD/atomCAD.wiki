Thank you for your interest in atomCAD! The atomCAD software is meant to support the exploratory engineering of approaches to performing directed chemical reactions by mechanical means, for the purpose of bootstrapping mature atomically precise manufacturing processes (APM). In order to design both desirable end products and the machines which produce them, we are building a best-of-class open-source CAD/CAM environment for atomistic part design, product assembly specification, and the simulation tools necessary to validate designs prior to building.

Nano-mechanical engineering is a blend of organic and inorganic chemistry, mechanical engineering, materials & geologic science (as we work with gems/minerals), physical laboratory techniques, special-purpose numerical simulation software, and an ability to view existing fields from a new perspective.

### The big picture
If this is your first exposure to the concept of nanotechnology, or if you need a refresher, the work of K. Eric Drexler is what you need to read. Drexler invented the field of atomically precise manufacturing, and has made multiple attempts at producing publicly accessible explanations of APM technologies and their ramifications.

**Radical Abundance** (2013)
https://www.amazon.com/Radical-Abundance-K-Eric-Drexler-audiobook/dp/B00C3141B8/
Drexler's most recent book is the most refined introduction. Adhering to the philosophy that “less is more,” the book does not go into as much technical detail as his earlier works, but it does present a much more thorough and intuitive explanation of the scaling laws which are critical to all nano-mechanical engineering, and a realistic description of what a mature, atomically precise manufacturing system would look like. It also provides a thorough history of the development of nanotechnology, and the public & political missteps which have derailed prior efforts to achieve funding for APM.

There is an Oxford lecture given by Drexler and available online which covers the highlights and core message of the book, and serves as a great starting point while you wait for the book to arrive:

https://www.youtube.com/watch?v=1bw6Zi17DBI

Note: Drexler exhibits a clear bias towards protein-based self-assembling systems as an early engineering target, which is the starting point for his preferred path towards mature atomically precise manufacturing capabilities. The developers of atomCAD by contrast are looking into producing gemstone-based parts directly, skipping any need for protein engineering other than as required for biomedical applications. Therefore atomCAD has a strong bias towards modeling strong, covalently-bonded "crystolecule" structures instead of proteins or DNA.

**Engines of Creation** (1986)
https://www.amazon.com/Engines-Creation-Nanotechnology-Library-Science/dp/0385199732/
The book that started it all. Slightly dated, although there is an updated ebook available online. The world-transforming capabilities described in the book are all possible, and fruit for the imagination of what mature APM systems can achieve for us. The book unwisely emphasizes very remote and implausible dangers such as the infamous ‘gray goo.’ See Radical Abundance for a an updated, more conservative view on APM dangers.

**Unbounding the Future** (1993)
https://www.amazon.com/Unbounding-Future-Nanotechnology-Eric-Drexler/dp/0688125735
Authored by Drexler with the help of Christine Peterson and Gayle Pergamit, this less well-known book uses scenario-based modeling to present a number of outcomes made possible by mature APM capabilities. Basically a another book full of nanotechnology applications, but presented with a bit less hyperbole. It doesn't quite capture the magic of *Engines* or the conservative respectability of *Radical Abundance*, but it is good further reading if you have already finished the first two.

### Technical pre-requisites
APM is an interdisciplinary field requiring knowledge from many different domains. College-level general chemistry, organic chemistry, and mechanical engineering design are probably the most relevant, and any textbook or self-study resource will do.

**Nanotechnology: Understanding Small Systems, 3rd Ed.**
https://www.amazon.com/Nanotechnology-Understanding-Mechanical-Aerospace-Engineering/dp/1138072680/
This is a good introduction to scaling laws and implications for design of things which approach atomic dimensions, where various atomistic and/or quantum effects dominate. You will need some understanding of chemistry and physics in order understand this book, but it is written with 1st- and 2nd-year college students in mind.

**Nanosystems**
https://www.amazon.com/Nanosystems-P-K-Eric-Drexler/dp/0471575186/
A book-length reprinting of Drexler's PhD thesis, is the ultimate reference for APM nano-mechanical engineering. It is an extremely dense book and hard to work through, however, and I recommend treating it more like an encyclopedia. When you encounter a topic or problem, it is usually worth the time to first see what Drexler wrote in *Nanosystems*, if it covers the topic. But you don't need to read it cover-to-cover.

**The Minimal Toolset paper**
http://www.molecularassembler.com/Papers/MinToolset.pdf
This 100-page paper by Ralph Merkle and Robert Freitas covers a specific set of tools that can be used to synthesize diamond, graphene, and other “diamondoid” structures using only 3 tooltips, and six auxiliary recharge tools, all of which are within reach of chemical synthesis, and could be held and moved with atomic precision using an AFM probe tip.

Our own ideas for direct mechanosynthesis using AFM probe tips diverges from the minimal toolset paper and Merkle and Freitas' efforts, but the paper still serves as an excellent example of the general approach to creating diamond and diamondoid systems using chemically reactive tooltips moving by directed, programmable motions in ultra-high vacuum conditions.

### Replicating systems
Any kind of scale up to mature APM will require some degree of part closure and industrial replication. This is not the life-mimicking ‘gray goo’ scenario that has been hyped by media and then debunked, but the more mundane problem of creating an industrial system that sufficiently capable as to be able to make the parts it is made out of itself, and to assemble copies in closed, cleanroom, ultra-high vacuum environments using provided feedstocks.

**Kinematic Self-Replicating Machines**
http://www.molecularassembler.com/KSRM.htm
The technical/mathematical underpinning of how an industrial process could achieve part closure and replicate itself are covered by Robert Freitas in this book, which is available online. It does not contain or reference precise designs for self-replicating systems, other than already existing examples like biology, but it does cover abstract, exploratory engineering designs of various architectures.

### Convergent assembly
Once horizontal replication of atomically precise print heads is achieved, a vertical system must be engineered to positionally place parts into larger and larger assemblies, building first micro-scale components and finally usable products. There is not any technical book, as far as I know, that covers this topic. But Machine Phase System's Lukas Süss has put together a youtube video explaining the basic ideas behind convergent assembly:

https://www.youtube.com/watch?v=kJ_K2aYaNCM

There is also this (simplistic, nonphysical) animation of how a desktop-scale nanofactory could produce a laptop using APM and convergent assembly:

https://www.youtube.com/watch?v=zqyZ9bFl_qg

### Other projects
There are a few related open-source projects started by collaborators, and other preexisting work that we think might be relevant:

**Molecular Renderer**
https://github.com/philipturner/molecular-renderer
Written by Phillip Turner, one of our external collaborators, what started as an alternative method for rendering large molecular models (real-time raytracing with ambient occlusion) now supports MM4 molecular dynamics simulations, and some limited editing operations.

**GFN-FF force field**
https://github.com/grimme-lab/xtb
One of the few “universal” force fields able to handle any molecular configuration, rather than being specialized to particular subdomain, and with accuracy that approaches the gold standard of ab initio quantum simulations, but at much higher speed.

**ReaxFF force field**
https://www.nature.com/articles/npjcompumats201511
Occupying the space between molecular dynamics and ab initio quantum simulations, the ReaxFF force field is ~100x slower than a static field like GFN-FF, but it is able to simulate chemical reactions and other restructuring of electron configurations.
