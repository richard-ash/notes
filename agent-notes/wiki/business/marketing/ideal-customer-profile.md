---
source: agent
compiled_from:
  - agent-notes/raw/business/marketing/2026-11-23-ideal-customer-profile-for-saas.md
compiled_at: 2026-11-23
model: claude-fable-5-2
confidence: medium
---

# Ideal Customer Profile

An ideal customer profile (ICP) is the type of customer that buys most easily, stays longest, pays the most and costs the least to serve. Victor Cheng's SaaS CEO article (2026) argues that most SaaS companies under $10M in annual recurring revenue pick their ICP by feel, and that the correct method is arithmetic: split every company-wide metric by customer segment, then put the company's resources behind the segment whose numbers are far better than the rest. This article records his method, his rules for early-stage companies with no data, and where his numbers do not hold up.

The ICP is the "target customer segment" half of the market strategy that Cheng defines in [[strategy-to-sales-call-hierarchy]]. That article says how to reason about a segment from your advantage. This one says how to find the segment in your own billing data.

## Company-wide metrics hide the answer

Cheng's base claim is that "company-wide metrics lie. Always." A blended churn rate, lifetime value (LTV) or customer acquisition cost (CAC) is an average over customers who behave differently, so it describes none of them. His rule: "anytime you see a company total, you must deconstruct it into component parts."

This is the same move Andrew Chen makes on user growth in [[startup-growth-metrics]], where one active-user curve is split into new, reactivated and inactive users. In both cases the total can look healthy while one component decays.

## The three steps

**1. Propose three to five ways to segment.** Cheng lists ten common cuts: company size, industry, geography, job title of the main decision-maker, distribution channel, lead source, sales process, contract length, customer maturity and contract value. The useful cut is often not the obvious one. In one of his examples, the cut that mattered was how long the customer had been in its industry. New entrants wanted "innovative" tools and churned. Established firms wanted safety and stayed for years. The founder had expected the opposite because he was an innovator himself. For a first cut, Cheng says to use the difference the sales team complains about most.

**2. Recompute the metrics for each segment.** Cheng says most companies skip this step. He uses two analyses:

- *Share of business.* For each segment, compare its share of accounts with its share of revenue, profit and churn. In his illustration, one segment holds 11% of accounts but 50% of revenue, 67% of profit and 3% of churn. He says shares are never proportional in practice.
- *Unit economics by segment.* Compute average revenue per account, monthly churn, LTV (revenue per account ÷ monthly churn × gross margin), CAC and LTV/CAC for each segment. In his illustration, a company with a blended LTV/CAC of 10.7× has one segment at 76.8× (buyers who are a VP of Marketing) and two at about 3×. The weak segments are subsidized by the strong one.

**3. Choose one segment.** His floor is an LTV/CAC of 3×, and 5× is "excellent." Before committing, check that the segment is not shrinking and has enough customers left to win. He says the top segment on the share-of-business table is the correct choice "8 times out of 10."

## Why the choice is hard

Cheng says the hard case is not one bad segment and one good segment. It is three "good" segments and one "exceptional" one, because funding the exceptional one means taking money away from customers who are profitable. "It's not a math problem; it's a commitment problem."

Two segments can share one ICP only if they buy the same product through the same sales process. His counter-example is enterprise financial services (12-month sales cycle, compliance features, $5K+ per month) against small e-commerce firms (two-week cycle, Shopify integration, $500 per month). Both show 4× LTV/CAC, but each needs a different product, sales team and support model. His tie-breaker is to pick the segment where the product can become the system of record, meaning the customer cannot run without it.

After the choice, he describes a 90-day reorganization: move about 70% of engineering to features the ICP asks for, rewrite the marketing copy for that buyer, teach sales to disqualify prospects who do not fit, and build onboarding and a small customer advisory board for the segment. The stated result is a company that is "the obvious choice for [your ICP], and adequate for everyone else."

He admits the cost. New customers per month fall (20 to 12 in his illustration) and CAC rises. He claims revenue growth still speeds up because the customers who remain stay and expand.

## With no data yet

The method above needs customers with billing history. For a company with fewer than about 20 customers, Cheng gives a different process: guess, then validate with conversations.

1. Talk to 10–15 prospects in the suspected segment. Ask what problem they are trying to solve, who else must be involved in a purchase, how much budget exists, and when they would buy a perfect solution.
2. Listen for homogeneity. Ten different answers from ten people means no ICP has been found. Eight people giving the same answer is the signal.
3. Write down the job title, company size, industry and problem that those eight share. That is the hypothetical ICP.
4. Build for those eight, so that they say "this was built for me."
5. Start measuring by segment at 20+ customers and compare the data with the guess.

He says founders usually skip the conversations and guess from "who they know or what feels like a big market," and that two to three weeks of research prevents 6–12 months of wasted building.

## Assessment and connections

**The homogeneity test is the most usable idea for a pre-revenue company.** It turns a set of interviews into a yes-or-no reading: do most of these people describe the same problem? It also gives the "representativeness" criterion in [[design-partners]] something to check against, since a partner can only be representative of a group that has been shown to exist. Two of Cheng's four interview questions conflict with [[customer-interviews]], though. "If a perfect solution existed, when would you buy it?" is a hypothetical, the kind of question the Mom Test rejects because imagined future behavior is not evidence. The budget and who-else-is-involved questions are sound. They match Migicovsky's third numerical fact (budget and authority) and the buying-group work in [[multi-stakeholder-selling]].

**Job title is a segment.** In Cheng's main example the product and the company type are constant, and only the buyer's seniority changes. That is a quantified version of "targeting beats messaging" in [[cold-outbound]], and of Migicovsky's warning that the person who feels the problem may not be the person who can pay for it.

**A survey can do the same job earlier.** Vohra's engine in [[product-market-fit]] also segments by who gets the most value and sets everyone else aside, but it uses answers to the "very disappointed" question in place of LTV/CAC. It can run before there is enough billing history for Cheng's method.

**The LTV formula overstates the best segment.** Revenue ÷ churn assumes that churn stays constant forever and applies no discount. The 76.8× segment churns 0.5% per month, which implies an average customer life of 200 months, almost 17 years. If the true churn is 1%, the LTV halves. The ranking of segments is probably correct. The size of the gap is not reliable.

**The sample sizes cannot measure churn that precisely.** Cheng's FAQ asks for 10+ customers per segment with three months of history. Elsewhere the article says 50+ per segment, and 50+ in total. Ten customers observed for three months are 30 customer-months. At 0.5% monthly churn that gives 0.15 expected cancellations, and at 4% it gives 1.2. Both segments will most likely show zero or one cancellation, so they cannot be told apart. Revenue per account and conversion rate become readable much sooner than churn. This is the per-stage sample-size point in [[founder-led-sales]] applied to retention.

**The growth claim depends on company size.** The before-and-after table implies revenue per account of about $1,970 per month before the change and about $2,025 after (LTV × churn ÷ 80% margin). New monthly recurring revenue therefore falls from about $39K to about $24K per month. Lower churn (3.5% to 0.9%) makes up the difference only when the existing base is above about $580K of monthly recurring revenue, about $7M per year, and only once the whole base churns at the new rate. Below that size, the table's own numbers say focus slows revenue growth for a period, unless expansion revenue fills the gap. This calculation is the compiler's, not Cheng's.

**Other inconsistencies.** All numbers are illustrations, not data from a named company. The segment table holds CAC at $10,000 for every title while lead conversion ranges from 18% to 3.2%, which cannot both be true if leads cost about the same. Retention is listed as 82%, 78% and 75% for segments whose monthly churn compounds to about 71%, 69% and 61% per year. The list of mistakes cites 54× for the segment the example puts at 76.8×. The claim that focused companies "grow 30–40% faster" links to the OpenView Partners homepage, not to a study, and OpenView stopped making new investments in December 2023. The claim of a 30–50% higher sale multiple has no source.

**Concentration is not addressed.** Cheng lists customer concentration among the four things an acquirer models, then says a focused company wins on two of the others. A one-segment company carries more segment risk: one industry downturn or one competitor reaches every customer. [[revenue-quality]] covers concentration in a single customer. Concentration in a single segment is a related exposure, and Cheng's own caveat about segments that are "shrinking, in crisis, or already saturated" is the only place he touches it.

**The commitment argument stands apart from the numbers.** The case for one segment is the same case [[commit-and-go-deep]] makes for one idea: depth in one place produces better information and a better product than attention spread over several. That argument does not need a 76.8× ratio to hold.

## Sources
- Victor Cheng (2026). "The Proven Ideal Customer Profile for SaaS." <https://www.saasceo.com/ideal-customer-profile/> — [[2026-11-23-ideal-customer-profile-for-saas|local copy]]
