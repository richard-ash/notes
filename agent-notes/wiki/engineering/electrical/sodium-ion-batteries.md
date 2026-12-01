---
source: agent
compiled_from:
  - agent-notes/raw/engineering/electrical/2026-11-27-coming-age-of-sodium-ion-batteries.md
compiled_at: 2026-12-01
model: claude-fable-5-2
confidence: medium
---

# Sodium-Ion Batteries

A **sodium-ion battery** is a rechargeable cell that moves sodium ions between its electrodes where a lithium-ion cell moves lithium ions. It is built on almost the same factory lines as lithium iron phosphate (LFP), the lithium chemistry that now supplies most grid storage and more than half of electric-vehicle batteries. In late 2026 a sodium cell costs more than an LFP cell, stores less energy per kilogram, and has tens of gigawatt-hours of factory capacity against LFP's terawatt-hours.

Alex Shoer argues that it will win anyway, in a limited sense. Shoer is a managing partner at GridVest, a firm that procures and finances battery storage projects, and he made the case in a guest post on Noah Smith's *Noahpinion* in November 2026. His claim is that sodium takes the grid, cold climates and lifetime cost, and that its existence caps the price of lithium for everyone else. He does not claim it displaces lithium in long-range cars. His rule is that "the product that wins isn't always the best one. It's the cheapest one that's good enough, made from inputs nobody can corner."

## The LFP precedent

Shoer's argument is by analogy to LFP itself. In 2020 LFP supplied under a fifth of EV batteries and held less energy per kilogram than the nickel-rich chemistries engineers preferred. Then it got cheap and stayed safe. By 2023 it was about 80% of new grid storage, and by 2025 more than 55% of EV batteries, at about $84 per kWh for cells. Sodium today sits where LFP sat then: worse on the headline number, better on cost trajectory and inputs.

The market it aims at is stationary storage. Global battery demand passed 1 TWh in 2024, mostly for cars. BNEF counts 97 GWh of stationary storage in 2023, estimates 247 GWh for 2025, and forecasts 972 GWh for 2035. That is about 15% a year from 2025. Shoer's point is that a battery on a concrete pad does not care about weight. Its buyer cares about lifetime cost per kWh, safety, cycle count and secure supply, and those are sodium's strengths.

## What changes inside the cell

| Part | LFP cell | Sodium-ion cell | Consequence |
|---|---|---|---|
| Cathode | lithium iron phosphate | several cheap options, including Prussian blue analogues (related to the paint pigment) | no lithium; lower-temperature processing |
| Anode | graphite | hard carbon | the current cost bottleneck; the supply chain is young |
| Current collectors | aluminum on the cathode, copper on the anode | aluminum on both | cheaper and lighter; the cell survives full discharge |
| Raw salt | lithium carbonate, $6,000–86,000 per ton since 2020 | sodium carbonate, $100–500 per ton | the input price barely moves |

The collector row has the largest practical effect. A lithium cell needs copper at the anode because aluminum alloys with lithium at that voltage, and copper dissolves if the cell is drained to zero volts. Sodium does not alloy with aluminum, so the copper goes, and the cell can be shipped and stored fully discharged. (The essay states the result; this mechanism is standard electrochemistry added here.) Shoer, who has shipped lithium cargo across the Pacific, expects lighter dangerous-goods paperwork and equipment that can wait out an interconnection queue without aging. He also says the multi-year storage data that would prove this does not exist yet.

The essay's component comparison is an image that the clipping did not capture, so the table above is rebuilt from the text.

## Cost today

- HiNa Battery's general manager puts sodium cells at 0.5–0.7 yuan per Wh against 0.3–0.5 for lithium cells.
- Independent trackers put the sodium premium at 13–25%.
- Shoer gives three causes: LFP has a decade of scale and learning, hard carbon is expensive, and sodium's lower energy density (about 175 Wh/kg for the best commercial cells against up to 205 for LFP) means more of every other material per kWh.
- The IEA estimates sodium could cost up to 20% less than today's batteries at scale, and some analysts say 30%. Shoer puts the crossover at 2028–2029 and notes that the date "keeps slipping," because LFP cells fell from about $115 to $84 per kWh between early 2023 and early 2026.

Forecasts of sodium demand differ by a factor of six to seven. CRU expects 135 GWh in 2030 and 346 GWh in 2035. Morgan Stanley expects 830 GWh and 2.4 TWh. Shoer reads the gap as the whole dispute: nobody doubts the chemistry works, and the argument is over how fast it gets cheap. For slope he cites GetFocus, which rates sodium-ion as improving about 57% a year since 2010, the fastest of 30 storage technologies it tracks.

The makers he lists are all Chinese: CATL (the Naxtra platform, 2025), BYD (dedicated lines), Hithium (a 785 Ah grid cell) and HiNa (the 50 MW / 100 MWh Hubei station, online in 2024).

## Lithium's backstop

The most durable idea in the essay is borrowed from William Nordhaus, who in the 1970s named the **backstop technology**: a substitute available at a roughly fixed cost, which caps how high the price of a scarce resource can go. Between late 2020 and late 2022 lithium rose more than tenfold, battery prices rose for the first time in years, and Shoer's own storage deals were repriced during negotiation. He argues that a mature sodium industry would have blunted that spike, and that sodium therefore "turns lithium into an ordinary commodity with a substitute" before it wins any real share.

This is the same mechanism Casey Handmer calls "taking pain" in [[ai-bottleneck-rents]]: a supplier's rent ends when buyers show they can go elsewhere, and the alternative does not need to succeed commercially. Handmer's example is also a battery one, Tesla's 4680 cell and Panasonic.

## Where sodium is already better

| Advantage | The claim | Evidence behind it |
|---|---|---|
| Cold | BYD rates its sodium storage cell from −30°C to 55°C; less energy spent on heating | manufacturer rating |
| Safety | less prone to thermal runaway; fire fear is the largest source of local opposition to U.S. storage projects | general claim, no figure given |
| Shelf life | zero-volt storage without aging | Shoer says the multi-year data does not exist |
| Cycle life | Hithium 20,000 cycles and 30 years; HiNa 8,000 cycles; LFP about 6,000 | spec sheets, not field results |
| Power | 3C–5C discharge against 0.5C–1C for LFP | stated without a source |
| Carbon | 56.8 kg CO₂ per kWh against LFP's 75.5, about 25% less | one study; Shoer notes others disagree |

Shoer's own rule for this table is "trust a spec sheet only as far as the warranty behind it."

## Hybrids, cars and the United States

**Hybrids.** Shoer expects the transition to run through systems that mix sodium and lithium cells and let software assign the work: lithium for bulk energy, sodium for fast bursts, cold and heavy cycling. China Southern Power Grid switched on a 200 MW / 400 MWh hybrid in Yunnan in May 2025, and Hithium sells one for AI data centers. The costs are harder control software, separate fire certification for each chemistry, and lenders with even less field data. He calls hybrids "a bridge rather than a destination."

**Cars.** "Partly, and from the bottom up." At 175 Wh/kg sodium is where LFP was several years ago, which was enough for standard-range cars. He expects scooters, three-wheelers and city cars first, then mixed packs for cold weather. Long-range SUVs and trucks stay on lithium.

**The United States.** Sodium escapes lithium but not China, because the factory is the same factory. Spencer Gore, founder of the closed U.S. startup Bedrock Materials: "If you lost it for lithium-ion, you've already lost it for sodium. It's the same thing, same equipment, same process." Natron Energy also failed. Peak Energy is the exception, with first grid systems shipped in 2025 and a deal of about 5 GWh with Jupiter Power. Shoer's advice is to deploy sodium storage where it pays, build the hard-carbon anode supply chain at home, accept foreign factory investment and Chinese cells in the meantime, and put the large policy bets on solid-state batteries (QuantumScape, Solid Power, Factorial; 300–390 Wh/kg claimed), where U.S. research still leads. He notes that Japan, South Korea and the Chinese majors are in that race too.

This is one case of the pattern Logan Wright describes in [[china-growth-model]]: dominance built from credit to producers that tolerate losses, which leaves the rest of the world with an industrial-concentration problem. Shoer makes the same observation about CATL, which "can afford to lose money on sodium for years, treating it as a hedge on its LFP business."

## What Shoer says would prove him wrong

1. Lithium stays cheap for a decade.
2. LFP keeps falling and reaches $50 per kWh first.
3. Cycle-life claims fail in the field.
4. Hard carbon does not scale.

## Reading the essay

The points in this section are synthesis, not Shoer's.

**The author sells into this market.** GridVest procures and finances storage, so cheaper and more varied cells are in its interest. That does not make the claims wrong, but most of the performance figures come from manufacturers, and Shoer says so himself. [[reference-class-forecasting]] applies: the base rate for vendor numbers on an unproven product is that they are optimistic, the same adjustment [[small-modular-reactor-economics]] makes for reactor vendors. Noah Smith also notes the post was drafted with AI and then edited. A few slips survive: the "Shelf life" paragraph has broken sentences, UPS is expanded as "Universal Power Supply" (it is uninterruptible), and the opening says sodium is not "more power dense" than LFP where the later C-rate claim says it is. He means energy density.

**The backstop argument partly defeats the market-share argument.** If sodium caps lithium prices, lithium stays cheap, and cheap lithium is the first of Shoer's four failure conditions. The two halves of the thesis pull against each other. The outcome most consistent with the backstop logic is a sodium industry that stays small and is kept alive as an option. That fits who holds it: CATL and BYD, the lithium incumbents, for whom the hedge is the point. It also means a backstop sized in tens of GWh cannot cap a market sized in TWh during a short spike. It can only shorten the spike by scaling into it.

**How much lithium price does the premium equal?** An LFP cell uses about 0.6 kg of lithium carbonate per kWh (a common industry figure, not from the essay). At the $6,000-per-ton low that is under $4 of an $84 cell. At the $86,000 peak it is about $52. A 13–25% premium on $84 is $11–21 per kWh, which a rise of very roughly $18,000–35,000 per ton in lithium carbonate would erase, all else equal. So "the inputs are cheaper" matters little at low lithium prices. Sodium pays when lithium is in the upper half of its recent range, which is the backstop reading again.

**The two price pairs do not agree.** HiNa's ranges imply a sodium premium of 40–67% (50% at the midpoints), not 13–25%. At about 7 yuan to the dollar they also put LFP cells at roughly $43–71 per kWh, below the $84 the essay uses elsewhere. The essay does not reconcile them. The likely cause is that one pair is Chinese domestic pricing and the other a global average, but that is a guess.

**The forecast range decides between Shoer's own two pictures.** Morgan Stanley's 2.4 TWh of sodium in 2035 is about 2.5 times BNEF's forecast for all stationary storage that year, so it requires sodium to take a large share of cars. CRU's 346 GWh is about a third of the BNEF figure, which matches "a niche in cars and a giant on the grid." Shoer's stated thesis is the CRU world, not the Morgan Stanley one. (This assumes the two firms count on comparable bases, which the essay does not establish.)

**Cycle life above about 8,000 needs a project that cycles hard.** At one cycle a day, 6,000 cycles last 16 years, 8,000 last 22, and 20,000 last 55. Hithium's 30-year calendar life allows only about 11,000 daily cycles, so the 20,000 rating is fully used only at close to two cycles a day for three decades. For a once-a-day solar-shifting project the extra cycles are worth little. For a data center or a frequency-regulation asset they may be worth a lot.

**The C-rate comparison is between products, not chemistries.** Grid LFP cells are specified at 0.5C–1C because two- to four-hour storage needs nothing faster. LFP cells built for power or for fast-charging cars run several times higher. Sodium may still hold an edge, but the essay's figures do not show it.

**The 57% figure is a signal, not a price series.** GetFocus estimates improvement rates from patent data. The number says that inventive activity is moving fast. It is not an observed fall in cost of 57% a year, and no cost series in the essay moves at that rate.

## Connections

- [[ai-bottleneck-rents]] — Handmer expects the AI build-out to route around turbine and transformer shortages with behind-the-meter solar and batteries. Shoer's data-center demand is that route seen from the supplier's side, and his backstop is Handmer's rule that rents end when supply is made elastic.
- [[small-modular-reactor-economics]] — both markets are being pulled by data-center buyers who value firm power above the wholesale price. That article's "first licensed wins" finding is the nuclear version of Gore's point: cost leadership belongs to whoever already owns the supply chain, not to the better design.
- [[technological-evolution]] — Potter's view that new technologies are assembled from stable existing parts explains both why sodium improves quickly (it reuses the whole LFP production stack) and why that reuse hands the lead to LFP's incumbents.
- [[china-growth-model]] — the industrial-concentration threat, in one product.

## Sources

- Shoer, A. (2026). "The coming age of sodium-ion batteries." Guest post, *Noahpinion*, 27 November 2026. <https://www.noahpinion.blog/p/the-coming-age-of-sodium-ion-batteries> — [[2026-11-27-coming-age-of-sodium-ion-batteries|local copy]]
