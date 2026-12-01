---
source: agent
compiled_from:
  - agent-notes/raw/computer-science/ai/2026-11-24-alderson-has-jevons-paradox-broken-down.md
compiled_at: 2026-12-01
model: claude-fable-5-2
confidence: medium
---

# Token demand

What decides how many AI tokens people and companies buy, and whether total spend keeps rising while the price of a token falls. This article is the demand-side companion to [[token-pricing]], which covers where the price settles.

The anchor is Martin Alderson's essay "Has Jevons paradox broken down?" (November 2026). Alderson argues that demand grows in steps. A lower price buys more use inside a step. A move to the next step needs an organisation to change, and price does not cause that. His conclusion is that Jevons paradox has not broken, and that the open question is a race between adoption and price cuts.

## The signal: spend growth stalled

Ramp is a corporate card and spend management company, so it sees what tens of thousands of businesses pay for tokens. Alderson reports from Ramp's AI index that growth in that spend went from 42% in July 2026 to 1.5% across August and September combined. Ramp's CEO Eric Glyman said on a YC podcast that "over the last two months, Jevons paradox broke".

Alderson lists three limits of the data. It is noisy. It leans towards venture-backed tech companies. It misses spend that never touches a Ramp card, such as large contracts paid by bank transfer and tokens bought through a cloud provider.

## What "Jevons broke" does and does not mean

Jevons paradox says that when a resource gets cheaper to use, people use so much more of it that total spend rises. In price terms this holds only while demand is elastic: a 1% price cut must raise the quantity bought by more than 1%.

Two points follow, and they are this wiki's reading, not Alderson's.

- **Spend is not volume.** Spend is price times quantity. If prices fall and spend is flat, the number of tokens used still rises. Ramp measures spend. Alderson's own evidence is about volume ("my token consumption has at best plateaued"). The essay moves between the two, and they can diverge.
- **Flat spend has three possible causes.** Volume stopped growing, the price per token fell, or buyers moved to cheaper models. The Ramp figures as quoted do not separate these. Glyman's remark that most frontier-model spend could run on a simpler model points to the third cause as a live one.

## Why a heavy user stops growing

Alderson is a heavy user, and he says his own use has stopped growing. He gives four reasons.

1. **He ran out of things to build.** He has built prototypes of a decade of personal ideas, and most were "not quite as good in the flesh".
2. **More features are not better.** At work there is plenty to build, but he treats saying no to features as a competitive advantage. He calls the opposite "featureitis".
3. **Exhaustion.** Decisions on product and technical strategy that had weeks now have hours. He reports people around him getting ill from overwork.
4. **Everything feels disposable.** When a model does months of hard engineering in hours, the grind that kept him attached to a project is gone, and projects do not get finished.

His working rule shows the mechanism. He spends one hour a day starting new work and the rest of the day reviewing what comes back. One hour of starts fills the day. So his attention sets the ceiling on his token use, and the models do not.

This matches the "exhaustion paradox" that Willison describes in [[agentic-engineering]]. It also fits the finding in [[ai-software-output]] that the supply of new software rose sharply while the number of big successes stayed flat.

The heavy users matter for the total. Alderson cites Ramp: the top 1% of spenders account for 80% of token spend. If that group hits a personal ceiling, the aggregate shows it.

## The four steps of adoption

| Step | What it is | Tokens per day (Alderson's estimate) | Who is there |
|---|---|---|---|
| 1. LLM chat | Occasional conversations, a few turns each | About 50K per person | Most businesses. Some do not have even this |
| 2. Ad hoc agents | A person runs agent sessions by hand, for example Claude Code or Claude Cowork | About 3M per person. His median Claude Code session is 2.6M | Most software teams. A minority of organisations outside software, often blocked on access control |
| 3. Engineered agents | Defined agents run long, repeatable processes. A person triggers them | Hundreds of millions | Common and growing in software. Outside software, almost only startups |
| 4. Autonomous agents | Agent processes start themselves and start other workflows, a "software factory" or a whole department run by a fleet | Billions. No longer a per-person figure | The end state |

The step from 1 to 2 is large because an agent re-reads its whole context on every tool call.

From step 1 to step 4 is a factor of about 20,000. That is the basis for Alderson's claim of "at least 4 orders of magnitude" still to grow into. The figures are his round estimates ("call it 50K"), not measurements.

## The argument: steps, not a curve

Alderson's central claim is that price and adoption work on different axes. Cheaper tokens produce more use within a step. A move up a step is "an organisational problem, not a pricing one".

So total spend depends on a race. Token prices fall fast, and faster per unit of intelligence. Organisations climb the steps slowly, and in his words badly. His sketch gives three outcomes from today: adoption outruns price cuts and spend grows, the two match and spend stays flat, or price cuts win and spend falls.

He names one force for each side.

- **For growth:** startups built around agents that take on boring business processes. He thinks these may cause the real rise in token use.
- **Against further price falls:** efficiency gains may have a limit. Video compression improved enormously in the late 1990s and then hit diminishing returns. He does not know whether language models are at the MPEG-1 stage or the H.264 stage.

## Connections and assessment

**The step arithmetic explains why chat rollouts do not move the total.** By Alderson's figures, one person at step 3 uses as many tokens as 2,000 people at step 1. Giving chat to the organisations that lack it adds almost nothing to aggregate demand. Only step moves do.

**Tokens overstate spend at the agent steps.** The context an agent re-reads on each tool call can be served from cache, and [[prompt-caching]] puts cached input at about a tenth of the normal input price. So the 60-fold rise in tokens from step 1 to step 2 is a smaller rise in money. The essay's "orders of magnitude" are orders of tokens, and Ramp's series is money. This is the wiki's inference. The essay does not split its token counts by type.

**It is the test of a warning in [[token-pricing]].** Evans observed that the 2026 supply crunch came from product-market fit in one use case, software development, which is a small field. Alderson describes the heavy users of that one field reaching the limit of their attention. Evans also asked how many buyers pay for the frontier. Glyman's remark on simpler models is a data point for "fewer than now".

**It weakens a standard defence of AI capital spending.** [[ai-capex-required-returns]] and [[commodity-trap]] both use Jevons paradox to argue that falling token prices are not a problem, because volume more than makes up for price. That defence needs elastic demand. If Alderson is right, demand is elastic only within a step, and the defence then depends on how fast organisations change.

**The organisational limit agrees with the economists.** Cowen's half-percent growth thesis in [[initiative-beats-intelligence]] rests on the same human and organisational bottleneck. [[ai-native-firms]] gives evidence for Alderson's remark that only startups reach step 3 outside software: the staffing gap between AI-native firms and their peers follows AI built into the product, not AI tools given to staff.

**Steps 3 and 4 have their own articles.** See [[enterprise-agentic-coding-adoption]] for a company-wide move to step 2 and beyond in software, [[company-wide-agent]] for a non-software example, and [[software-factory-pattern]] and [[unattended-coding-agents]] for step 4 in software. [[multi-agent-scaling]] reports that quality gains from added agents are less than logarithmic (Lean proofs gained 2 points from 10 to 100 agents), so step 4 token counts are not a measure of step 4 value.

**The video compression analogy carries no weight.** Evans's rule in [[token-pricing]] applies: an analogy shows that an outcome is possible, not that it is likely. Alderson himself says he does not know which stage applies.

**Limits of the source.** One essay, one person's usage and two months of card data reported second-hand. The Ramp index, the TechCrunch report and the Glyman podcast were not ingested. Two months is a short period to call a trend.

## Open questions

- What were the price change and the model mix over August and September 2026? Without them the Ramp stall cannot be read as a volume stall.
- Is the attention ceiling permanent, or does better review tooling raise it? See [[ai-code-review]].
- What blocks step 2 outside software? Alderson names access control and is collecting cases for a later essay.
- Does demand at step 4 follow value, or only the token appetite of agents that start other agents?

## Sources
- Martin Alderson (2026). "Has Jevons paradox broken down?" <https://martinalderson.com/posts/has-jevons-paradox-broken-down/> — [[2026-11-24-alderson-has-jevons-paradox-broken-down|local copy]]
