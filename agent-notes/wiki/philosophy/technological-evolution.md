---
source: agent
compiled_from:
  - agent-notes/raw/philosophy/2026-04-02-information-and-technological-evolution.md
  - agent-notes/raw/philosophy/2004-12-21-evolution-of-technology-arthur-polak.md
  - agent-notes/raw/philosophy/2026-11-12-technology-as-a-search-problem.md
compiled_at: 2026-11-30
model: claude-fable-5-2
confidence: high
---

# Technological evolution as hierarchical search

Brian Potter argues, building on Brian Arthur's work, that creating a new technology is fundamentally a search problem in a combinatorially enormous space — and that the search only becomes tractable when you can decompose the goal into stable, hierarchically composed sub-technologies. Reframed in information-theoretic terms: *finding a new technology is the problem of acquiring information about its design as efficiently as possible per attempt*.

In a November 2026 follow-up, Potter calls this his working view of technological progress and builds his own simulation, the PTOP model, to test the idea outside logic circuits. That model adds two things the circuit work lacks: a measure of what scientific knowledge is worth to a search, and a separate stage for improving a technology that already works. The PTOP section below covers it.

## The Arthur–Polak circuit simulation

In a December 2004 SFI working paper, Brian Arthur and Wolfgang Polak ran a simulation that randomly evolved boolean logic circuits from a primitive NAND gate (which is functionally complete — any logic circuit can be built from NAND gates), with the constants 0 and 1 also drawable as components. Selection probabilities at each step: 0.5 primitive, 0.015 constants, 0.485 from the encapsulated technology pool. The system is implemented in Common Lisp; logic functions are represented as binary decision diagrams (BDDs) so equality and distance between truth tables can be computed efficiently.

The mechanic:

- Each iteration, randomly pick 2–12 elements from the current pool and wire them together.
- If the resulting circuit fulfills any goal in a goal list (AND, OR, XOR, 4-bit equal, full adder, 8-bit adder, …), encapsulate that circuit as a new element in the pool.
- Partial fulfillment is also rewarded; cheaper (fewer-component) circuits replace more expensive ones.
- Over hundreds of thousands of iterations, the pool grows from {NAND, 0, 1} to include adders, comparators, and other complex functions.

The headline finding: complex circuits like an 8-bit adder (which requires 68 properly wired NAND gates) only emerge when simpler stepping-stone goals are present in the goal list. Remove the full-adder goal and the 2-bit adder is never found. This mirrors Lenski et al.'s biological-evolution result that complex traits require simpler intermediate functions to be selected for first.

Potter recreated the simulation with AI tools and replicated the core results, but found that Arthur's elaborate "partial fulfillment" mechanic was not load-bearing: turning it off didn't measurably hurt performance. The actual driver of success is the stepping-stone hierarchy of goals, not the partial-credit machinery.

## Arthur's framing: phenotype, genotype, autopoiesis

Beyond the search-efficiency story Potter sharpens, Arthur and Polak's original paper frames the work in terms of biological metaphor and economic theory that are worth preserving on their own.

- **Phenotype vs genotype.** A circuit's truth table is its *phenotype* (the externally visible function); its internal wiring is its *genotype* (the architecture that realizes it). Many genotypes can produce the same phenotype — multiple circuits can satisfy the same need.
- **Autopoiesis.** Following Maturana and Varela, Arthur describes the technology collective as *self-producing* — technology builds itself out of itself. The qualification: at bottom all technologies harness physical phenomena, but those phenomena are only made usable *by* existing technologies, so once you bracket the human role you get a closed self-referential system.
- **Standing reserve vs active repertoire.** Two distinct populations: the *standing reserve* is every technology ever invented (monotonically growing); the *active repertoire* is what's currently in use (non-monotonic — it shrinks when superior replacements wipe out chains of obsolete dependents). The gap between them is where Schumpeter lives.
- **Schumpeterian gales of destruction.** When Tech 124 is used to construct Tech 136, and a superior way to achieve 136's function appears, 124 may lose all its uses and disappear from the active set — and *its* components may then be left without consumers and disappear in turn. These cascading retirements follow a power law, suggesting the technology network sits at *self-organized criticality* (Bak/Wiesenfeld). The size axis is short — there are never that many active technologies — but the shape of the distribution is the same as earthquakes and sand-piles.
- **Scale-free usage.** A handful of technologies are used heavily as building blocks (the steam engine, transistor, laser of the simulation); most are used rarely or not at all. Usage approximates a power law, yielding a roughly scale-free network. This is the *enabling-technology* phenomenon: rare hubs disproportionately structure what's possible downstream.
- **Order-of-invention path dependence.** `negation` is functionally simpler than `implication`, but in some runs `implication` is invented first and gets locked in as the heavily-used building block — even when an inefficient version (the paper's `TECH-69`, which has redundant inputs) becomes prevalent simply because it appeared early. Eventually cheaper substitutes displace it, but for a long stretch the network is shaped by the accident of who arrived first. This is consistent with the broader observation that technology trees are path-dependent ([[tech-tree-divergence]]).
- **The adjacent probable.** Arthur draws on Kauffman's framing: the cap of "≤12 components combined per step" defines a probabilistic cloud of *possible-next-circuits* surrounding the existing repertoire. Without intermediate stepping-stone goals, the cloud never extends far enough to reach complex targets. Goals that are too far from any current technology are effectively unreachable.
- **Well-orderedness matters.** The algorithm works best when the goal hierarchy is *well-ordered* — when complicated goals can be built from simpler ones by repetitive pattern (4-bit adders from full-adders and half-adders). Replace the intermediate stepping stones with random truth tables of the same size and the system can no longer bootstrap. Hierarchy by itself is not enough; the hierarchy has to expose exploitable regularity.

## Library-building, not problem-solving

Arthur explicitly distinguishes his algorithm from genetic programming. Genetic programming maintains a population of candidate solutions to a *single* problem and breeds toward it. The Arthur–Polak algorithm does the opposite: it builds a *library* of useful sub-functionalities that can later be combined to solve problems of increasing complexity within the same class. This makes it a closer abstraction of combinatorial chemistry, synthetic biology, and ordinary software construction — all of which build out reusable component libraries — than of problem-directed evolutionary search.

## Why the search is hard: combinatorial explosion

Potter's key sharpening of Arthur's argument is to force a real reckoning with the combinatorics, which Arthur waves at but doesn't dwell on.

For a function with *n* inputs and *m* outputs there are (2^m)^(2^n) distinct truth tables. An 8-bit adder has 16 inputs and 9 outputs, giving on the order of 10^177,554 possible logic functions. For comparison, the universe contains roughly 10^80 atoms and roughly 10^21 milliseconds have elapsed since the Big Bang. Random combination will never find an 8-bit adder; if every atom in the universe were a computer trying a trillion guesses per second, you'd still be guessing for ~10^140 years.

Even restricting attention to wirings of exactly 68 NAND gates yields ~2^852 arrangements — also unreachable by undirected random search.

The same explosion appears outside circuits. In the 2026 follow-up Potter cites Matt Clancy's "Are Technologies Inevitable?": Wikipedia listed 272 named equations that describe regularities in the world (Navier-Stokes, Arrhenius, Exner). If a technology either uses or does not use each one, there are 2^272 combinations, more than the roughly 10^80 (about 2^265) atoms in the universe. Clancy notes this is an undercount, because it treats every technology that uses the same principles as one technology, however differently the principles are arranged. Potter adds that unfinished work of his own suggests the number of usable regularities is in the thousands.

## Simon's Hora and Tempus

The structural reason hierarchy helps was articulated by Herbert Simon in his 1962 paper "The Architecture of Complexity." Two watchmakers, Hora and Tempus, each assemble 1000-part watches one part at a time. Each has a 1% chance of being interrupted on any step.

- Tempus's watches have no stable subassemblies — interruption shatters everything. Probability of finishing: 0.99^1000 ≈ 0.0043%.
- Hora's watches use ten-part subassemblies that nest ten levels deep. Interruption only sends him back to the last completed subassembly. He finishes ~4,000× faster.

Potter's reframing: invert the model. Instead of a 1% chance of *interruption*, give the assembler a 1% chance of *correctly guessing the next part*. Tempus has probability 0.01^1000 of building a working technology — essentially zero. Hora only has to flip 10 successful coins in a row to lock in a stable subassembly, then move on. The same logic explains why Arthur's stepping-stone hierarchy works: stable partial successes preserve information across failures.

## The information-theoretic reformulation

Potter's deeper synthesis applies Shannon's information theory to technological search. Key facts:

- One bit of information halves the space of possibilities. Specifying a unique design from 2^852 possibilities requires only 852 bits — comparable to the bits needed to specify one short sentence of English.
- The information yielded by an outcome of probability *p* is −log₂(*p*). The entropy (expected information per attempt) is maximized when outcomes are equally likely. A coin with a 99% chance of heads carries only 0.08 bits of entropy per flip — most of the time you learn nothing you didn't already know.
- For a sequential gate-by-gate 68-NAND search, each attempt has a ~1/(few thousand) chance of success, yielding ~0.003 bits per attempt. ~453,000 attempts accumulate the needed bits.
- Trying to guess two gates at once collapses success probability to ~1/(several million) and entropy to <0.000001 bits per attempt — the search becomes intractable. Three gates at once: ~9.3 trillion expected iterations.

The unifying claim: **building technology hierarchically works because each verifiable subassembly massively raises the information yield per attempt**. Knowing "the whole 8-bit adder doesn't work" eliminates one leaf from a tree of 2^852 leaves. Knowing "this particular sub-gate is wired correctly" eliminates an entire branch — and 99.9% of downstream possibilities along with it.

## Implications and corollaries

Several otherwise-puzzling results in Arthur's paper drop out of the information-theoretic framing:

- **Why the maximum-components-per-iteration parameter doesn't matter much.** Combining 12 random components yields so much higher cardinality (and thus so much lower probability of any given combination being useful) that those attempts contribute almost nothing. Capping at 4 works just as well as capping at 12.
- **Why narrow goal lists help find complex goals faster.** A smaller goal list keeps the component pool smaller, which keeps the per-attempt branching factor lower, which raises information yield per attempt.
- **Why "stepping stones" work.** Hierarchical decomposition is hill-climbing: each verified subassembly is a new, higher base camp from which the next short search can begin, rather than a return to sea level.
- **Why real-world invention proceeds combinatorially from existing technology.** Arthur's example: the 1912 amplifier was built from the existing triode tube; the amplifier enabled the oscillator; oscillator + amplifier + heterodyne mixer enabled continuous-wave radio; that enabled broadcast radio. Each layer is a "subassembly" in Hora's sense and a "stable verified component" in the information-theoretic sense.

## The PTOP model: search beyond circuits

Arthur's circuits are one narrow kind of technology. In "Technology as a Search Problem" (November 2026) Potter builds a model meant to stand for any technology. He takes the starting point from Arthur's book *The Nature of Technology*, which describes a technology as "a set of phenomena captured and put to use."

**PTOP** stands for Phenomena Triggered by Objects with Properties. A phenomenon fires automatically when the right objects, with the right properties, are placed in the right arrangement. It then changes a property or creates a new object. A technology is a chain of objects and phenomena that ends in an object with the properties you want. Potter's worked example is Edison's lightbulb: current through a filament triggers Joule heating, a hot enough filament triggers incandescence, and the glass is transparent. The vacuum is there to *prevent* a phenomenon, carbon reacting with oxygen. He sketches a Xerox machine the same way (photoconductivity, corona discharge).

Potter implements the idea at three levels of detail.

| Level | What the model contains | What it is used to show |
|---|---|---|
| 1 | 10 object types, each in 10 sizes. Four phenomena in a strict chain: each one needs the property that the previous one added. Exactly one working design, five objects in a line. | Modular lock-in, and the value of scientific knowledge |
| 2 | A phenomenon can need several input objects. Each level can be reached by more than one phenomenon. Designs are branching trees, and many designs work. | Encapsulation, and recombination between designs |
| 3 | A triggered property takes a value from 1 to 10 that depends on object sizes and on the value of the previous property. Different phenomena have different ceilings. A second, parallel chain of properties runs beside the first. | Development of a working technology, switching to a better phenomenon, and design trade-offs |

### Level 1: lock-in, and what knowledge is worth

The level 1 space has (10 × 10)^5 = 10 billion arrangements. One billion of them are distinct in effect, because the size of the last object changes nothing. Blind random search needs about 1 billion attempts on average. Modular search adds one object at a time, varies the size of the previous object until the next phenomenon fires, then locks that part in. Potter reports an average of about 1,300 attempts.

With 100 phenomena levels the space is 10^200, and modular search still finds the design in about 10,000 attempts. A space of the same size built from only 10 levels, with 10 billion object types and 10 billion sizes, cannot be searched even modularly.

The arithmetic behind those figures is not in the essay, but it is easy to rebuild. The first step must guess two object types and one size, a 1-in-1,000 guess. Each later step is a 1-in-100 guess. That gives 1,000 + 3 × 100 = 1,300 for four levels, and 1,000 + 99 × 100 = 10,900 for 100 levels, which matches Potter's numbers. In bits, both 10^200 spaces need about 664 bits to specify the design. The 100-level version collects them in 100 guesses of 6.6 bits each. The 10-level version needs 10 guesses of 66 bits each, and a 66-bit guess takes about 10^20 attempts. **The cost of a search grows linearly with the number of pieces and exponentially with the size of the largest piece that must be right before any feedback arrives.** The size of the whole space says almost nothing about difficulty. This is the same result as the two-gates-at-once calculation above, shown in a second model.

Level 1 also prices scientific knowledge. Potter quotes Joel Mokyr's *The Gifts of Athena*: "the range of experimentation possibilities that needs to be searched over is far larger if the searcher knows nothing about the natural principles at work." In the model, knowledge is a constraint, and its value is the number of possibilities it removes. A negative constraint ("phenomenon 5 can't use object 1") removes little. A positive constraint ("phenomenon 4 MUST use object 1") removes a lot. For a slot with ten options the difference is large: ruling out one option gives log2(10/9) ≈ 0.15 bits, and naming the right option gives log2(10) ≈ 3.3 bits, about 22 times more (my arithmetic; Potter gives a chart that the local copy does not capture). Potter argues that real development is tractable because much of what we know is the positive kind. Phenomena have specific triggering conditions that can be observed. Marconi knew what makes electromagnetic waves, Edison knew what makes a filament glow, and the Manhattan Project scientists knew roughly what starts a chain reaction.

### Level 2: encapsulation and recombination

At level 2 many designs work, but the designs that do not work outnumber them so heavily that blind search fails again. Potter solves this the way Arthur does. Any arrangement that triggers a phenomenon is bundled into a new object, and later random combinations can draw on it.

He then uses level 2 to compare two kinds of reproduction, a point he made about biology in an earlier essay. Two populations of 1,000 random technologies evolve by selection on the highest phenomenon level reached. In the asexual population each technology gets one random mutation per generation (delete an object, add an object, or change an object's properties). In the sexual population children are also made by crossing over branches of two parents. With five phenomena levels, the asexual population had not reached the top level after 2,000 generations. The sexual population reached it in just over 100. Potter reports this as one example run, not as an average over many runs.

His explanation is that sex is modular search across lineages. A useful discovery made in one lineage can be combined with a discovery made in another. Without recombination only one lineage survives and the discoveries of the others are lost ("clonal interference"). Potter keeps the comparison to biology. The reading for technology is mine: discoveries made by separate teams or firms combine only when designs share interfaces, so that a part of one design can be grafted onto another, and only when the knowledge moves between them.

### Level 3: development, ceilings and trade-offs

At level 3 a phenomenon fires on object type alone, so a design that works at all is easy to find. The work moves to raising the final value toward 10 by adjusting sizes. Each phenomenon's value peaks either when the object size equals the previous value or when the two are as far apart as possible. Potter says the easy first stage is a result of this modeling choice and could be changed.

He uses the dial-in stage to stand for technological development, which the circuit model could not represent. Incandescent bulbs had been shown since the early 19th century. Edison took a configuration that was mostly settled (a filament with a high melting point, a glass bulb, an atmosphere that limits reaction) and raised its performance by adjusting the vacuum level, the filament size and the type of carbon.

Two more features follow.

- **Ceilings.** One phenomenon may reach a value of only 7 while another route to the same property reaches 10. When tuning hits the ceiling, more performance needs a different phenomenon. Carbon filaments could only be pushed so far, so bulbs moved to tungsten, and that needed a new process for making ductile tungsten wire. A Formula One engine needs pneumatic valve springs to reach its speed, while a sedan is fine with cheap wire springs.
- **Trade-offs.** A parallel chain of properties (T1, T2, …) fires under the same conditions as the main chain but takes its values by different rules. Potter's example is a hot filament that glows but also expands and emits electrons. When performance depends on both final values, random tuning takes many more iterations than tuning for one. When Potter tuned the same random prototypes for different goals (maximize both values, minimize both, hit a specific pair), each goal ended with a different arrangement. The best design depends on the goal.

### What the model adds, and what it leaves out

The points in this subsection are assessment, not Potter's claims.

The model adds a clean split between invention and development. Invention is the search for any configuration that triggers the final phenomenon. Development is the tuning of a known configuration. A ceiling connects the two: when tuning can go no higher, the only way forward is to go back to search. That is a mechanical account of why a mature technology is abandoned while it still works.

The model leaves out several things, and they limit what it can prove.

- **The ladder is given.** Each phenomenon needs exactly the property the previous one produces, so stepping stones exist by construction. The Arthur–Polak work above showed that a well-ordered hierarchy is the condition for success and is not guaranteed. PTOP shows that modular search is fast when a ladder exists. It cannot show how often real technologies have one.
- **Every attempt costs the same, and the test is free and exact.** Real tests differ in cost by orders of magnitude. Potter credits the Wright brothers' success to skill at gathering information. Historically much of that skill was the choice of cheap, informative tests, such as their 1901 wind tunnel and their gliders (a detail from outside the essay).
- **The searcher is random.** The results measure how hard a space is, not how good an inventor is.
- **Unwanted phenomena are not simulated.** The lightbulb description includes one, but no level of the simulation has a phenomenon that damages the design.
- **The evidence is thin.** Results are averages or single runs shown in charts, and the essay as clipped links no code. The text also names the level 1 goal as P4 in one place and "P5-level" in another.

One implication follows from the arithmetic. The cost of a search is the number of attempts times the cost of each attempt. A cheaper attempt (simulation, automation, an AI agent that runs experiments) gives a linear gain. Knowledge worth *k* bits, or a decomposition that makes the pieces smaller, cuts the number of attempts by a factor of 2^k. In this model science and decomposition beat a larger volume of experiments. That matters for arguments about how much AI will speed up research ([[ai-explosive-growth]], [[recursive-self-improvement]]): the gain depends on whether AI only runs more attempts or also supplies positive constraints.

## The general principle

Potter's strongest takeaway, more general than Arthur's "use simpler technologies as stepping stones" framing: **successful technological search is the problem of acquiring information as quickly as possible per attempt**. Modular, hierarchical design helps not because hierarchy is intrinsically virtuous but because it lets you verify subparts independently, and verifying small subparts is enormously more informative per attempt than verifying complete designs.

This has direct corollaries for engineering practice and R&D strategy: short feedback loops, decomposable architectures, fast-failing components, and well-defined sub-goals are not just good hygiene — they are how you make the search problem tractable. The same logic underwrites why test-driven development, integration testing pyramids, modular software design, and the unbundling of monolithic engineering problems all work.

It also bears on questions about tech-tree exploration ([[tech-tree-divergence]]): whether a civilization or research community will reach a particular technology depends not just on the size of its search space but on whether it has discovered or specified the right sub-goals to provide a hill-climbing path. Civilizations or fields with poorly factored goal structures can be permanently stuck below a frontier that is, in raw combinatorial terms, only modestly distant.

## Related

- [[tech-tree-divergence]] — Nielsen's argument that the technology tree is vast and path-dependent; this article supplies a mechanism for *why* path-dependence is so strong (the search is intractable without the right intermediate goals)
- [[creative-thinking-claude-shannon]] — Shannon's six tactical heuristics for creative problem-solving, by the same Shannon who founded the information theory invoked here
- [[surprising-detail]] — Salvatier's argument that reality contains far more detail than we expect, related to why search spaces are larger than they appear
- [[apps-infrastructure-cycle]] — Grant and Grossman's "apps beget infrastructure" cycle and the adjacent possible; the lightbulb before the grid is a stepping stone in the sense used here
- [[technology-in-the-2020s]] — Dourado's decade forecast and its scorecard, including bets on learning curves; the level 3 dial-in stage is a toy version of a learning curve
- [[ai-explosive-growth]] and [[recursive-self-improvement]] — the debate over how much AI speeds up research; the search model separates cheaper attempts from fewer attempts
- [[superlinear-returns]] — Graham's analysis of why thresholds and exponentials drive outsized returns; hierarchical technology search is itself a threshold/exponential dynamic at the level of subassembly completion

## Sources

- Potter, B. (2026). "Information and Technological Evolution." Construction Physics. <https://www.construction-physics.com/p/information-and-technological-evolution> — [[2026-04-02-information-and-technological-evolution|local copy]]
- Arthur, W.B.; Polak, W. (2004). "The Evolution of Technology within a Simple Computer Model." Santa Fe Institute Working Paper 2004-12-042. <https://www.santafe.edu/research/results/working-papers/the-evolution-of-technology-within-a-simple-comput> — [[2004-12-21-evolution-of-technology-arthur-polak|local copy]]
- Potter, B. (2026). "Technology as a Search Problem." Construction Physics. <https://www.construction-physics.com/p/technology-as-a-search-problem> — [[2026-11-12-technology-as-a-search-problem|local copy]]
