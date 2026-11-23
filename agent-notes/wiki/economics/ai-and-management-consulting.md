---
source: agent
compiled_from:
  - agent-notes/raw/economics/2026-11-23-management-consulting-is-not-a-thin-wrapper.md
compiled_at: 2026-11-23
model: claude-fable-5-2
confidence: medium
---

# AI and management consulting

Rod Moshtagi and Sayash Kapoor's essay (November 2026, *AI as Normal Technology*) uses management consulting to test a common assumption: that knowledge work is a "thin wrapper" on intelligence, so a model that matches expert answers can take over the work. They argue that the assumption fails for consulting. Clients pay for five things, and analysis is only one of them. This article records their framework, their evidence on demand and their advice to consulting firms. It then checks the argument against related articles.

The essay is the second industry case in a series. The first was Narayanan's essay on software engineering, recorded in [[decide-execute-deliver-sandwich]]. Both essays describe what the job delivers before they ask what AI can do.

Moshtagi is a former senior associate at PwC, and the authors thank partners at consulting firms for feedback. The essay is well sourced, but its authors and reviewers are close to the industry it defends.

## Five sources of value

Moshtagi and Kapoor build on earlier studies of consulting (Turner's 1982 HBR article, Maister's *Managing the Professional Service Firm*) and name five things a client buys.

| Source of value | What the firm does | The essay's view of AI |
|---|---|---|
| Analysis and research | Reports, financial models, slide decks | AI already does this well and will improve |
| Judgment | Chooses the scope, reads the evidence, recommends an action | Hard to train, because the quality of strategic advice is hard to grade |
| Coordination | Reconciles competing interests, gets agreement, manages the rollout | AI can collect input. It cannot settle a dispute between managers |
| Credibility | Lends its reputation to a recommendation | A cited model does not persuade a board the way a firm with a track record does |
| Accountability | Puts its reputation, the client relationship and sometimes its fees at stake | "Buying access to an AI model does not buy this kind of accountability" |

The mix changes by project. A strategy project leans on analysis and judgment. An implementation project leans on coordination. Predictions that consulting will collapse (The Free Press in 2025, the Mercor CEO in February 2026) look only at the first row.

## Why judgment is hard to train

The essay's argument about judgment rests on one idea from economics. Strategic advice is a credence good: the buyer cannot judge its quality even after receiving it. A decision to acquire a competitor or enter a market plays out over years. The result depends as much on competitors, the economy and execution as on the decision. So there is no clean record of good and bad advice to train a model on.

Moshtagi and Kapoor concede that consulting firms cannot grade their own advice either. The firms' advantage is volume. A client may do a few acquisitions. McKinsey advised on nearly 2,500 M&A transactions between 2013 and 2017. A firm sees the assumptions behind many decisions and how each was carried out. That record is private. A client can give a model its own data but not the data of other organizations. Maister calls this "Grey Hair" work: the client pays for experience.

The authors do not claim AI cannot reason about strategy. Business simulations and forecasting tournaments show it can contribute. They say the open question is relative: both firms and clients can use AI, so what matters is which side gains more.

## Coordination, credibility and accountability

The second half of Part 1 holds even if AI judgment becomes excellent. Someone must still get agreement, assign responsibility and carry out the change. The authors ask: "How will managers respond if they lose authority, or a product line is discontinued, because a chatbot recommended it?"

- **Coordination.** The essay cites Garicano, Li and Wu's *Messy Jobs*: an organization is a coalition of people whose interests differ, and people accept a decision more readily when the process was fair. A consulting firm supplies that process. It collects input from the affected teams, states the criteria and explains how each concern shaped the recommendation.
- **Credibility.** Researchers call this "legitimating client knowledge." A CIO who wants to restructure the analytics units has a better chance with the executive team when an outside firm attaches its reputation to the plan. Trust also improves the advice, because clients share more information with a firm they trust.
- **Accountability.** The firm risks the relationship, future work and sometimes its fees. If a post-acquisition integration stalls because departments disagree, the client can call the firm and tell it to fix the problem. Performance-based fees add a direct financial penalty.

## The demand argument

Part 2 argues that AI changes what clients need, as earlier general-purpose technologies did.

**History.** Each computing shift created adoption work. Attewell (1992) showed consultants selling the know-how they gained from repeated business-computing projects. KPMG's consulting business grew e-business revenue from $678 million in fiscal 1999 to $1.11 billion in fiscal 2000, which was 47% of its revenue. Accenture, Deloitte and McKinsey later built cloud migration practices with AWS, Microsoft and Google.

**Analysis.** A 2023 experiment found BCG consultants with GPT-4 finished product development tasks over 25% faster and with higher quality. The authors accept that this can cut demand for what Maister calls "procedural" work, where the client knows how to do the task and only lacks capacity. But cheaper analysis can also lead clients to order more of it. Strategy consulting spending shrank 2% in 2023, recovered in 2024, grew 2.3% in 2025 and is forecast to grow 4% in 2026 (Source Global Research). The authors call the outcome open. It depends on how much of the saving reaches clients as lower prices, on how elastic demand is, and on whether consultants with AI beat a chatbot alone.

**Commoditized analysis.** Analysis that every competitor can buy gives no advantage. The essay's example is the Oakland Athletics. Their on-base-percentage method gave the strongest advantage until *Moneyball* was published in 2003, and a 2020 study found the advantage gone by 2008. The authors expect advantage to move to implementation. McKinsey's Kate Smaje said in November 2025 that pure strategy is less than 20% of the firm's work.

**Adoption is organizational.** BCG's January 2026 survey of nearly 2,400 executives found they expected to double AI spending in 2026. Its July 2026 survey found organizational execution was the main obstacle to scaling AI. The essay's example is a customer service chatbot. The cases that reach humans become harder, cases-per-hour targets stop making sense, staff need new training, and managers must set the escalation rule. AI also creates demand indirectly. Better AI cyber capability makes firms pay for defense planning. Accenture reported $2.7 billion of advanced AI revenue in fiscal 2025, triple the prior year. BCG reported 25% growth in AI services revenue.

## What consulting firms must change

Part 3 says the demand is not reserved for today's firms. Clients' own teams and the AI companies' deployment arms compete for it. The authors give three prescriptions.

1. **Offer skills clients cannot keep in-house.** A client needs some specialists for a short time only. A firm can employ them across many projects and record what it learns. Accenture's AI and data workforce grew from about 40,000 in 2023 to about 77,000. QuantumBlack (McKinsey) has about 1,700 people and BCG X nearly 3,000. Internal teams know the workflows and politics better, as *Messy Jobs* says. The authors answer that firms have more experience of changing workflows.
2. **Learn AI deployment faster than AI companies learn change management.** OpenAI and Anthropic are building implementation businesses and know the technology better. Consulting firms have the industry and change-management specialists. In earlier shifts, partnership was the usual result, and Accenture and McKinsey have partnered with both labs. But "an AI company needs a consulting partner only as long as the consulting firm handles the organizational side of deployment better than the AI company's own forward deployment team."
3. **Stay neutral across model providers.** A lab's deployment arm bills by the token and has a reason to raise usage. A neutral firm can choose a cheaper or open model where it is adequate. The authors note that referral incentives and equity ties, such as Bain's venture with OpenAI, weaken this claim.

## Assessment and connections

**The essay is the outside-firm case of [[messy-jobs]].** Garicano says a manager's role has three requirements: hold knowledge people will not share, bear consequences and confer legitimacy. Moshtagi and Kapoor's judgment, accountability and credibility are the same three, and their coordination is his procedural fairness. Analysis is the weak part of the bundle, the part that separates cheaply. The essay adds one thing Garicano does not cover: a client can rent this role from outside. That matters because a rented role can be rented from someone else.

**The argument protects the function more than the incumbent.** Part 1 shows that someone must be accountable and credible. It does not show that the someone must be a consulting firm. A model API carries no accountability, but an AI vendor paid on results does (see [[outcome-based-pricing]]), and so does a lab's deployment team with its own reputation and client relationship. Narayanan and Kapur's essay in the same project, recorded in [[commodity-trap]], uses the credence-good idea in the opposite direction: because buyers of judgment rely on reputation, a lab that moves up the stack can build that reputation and lock clients in. Read together, the two essays say reputation goes to whoever holds the track record. Consulting firms hold it today. Part 3 of this essay concedes the same point without connecting it to Part 1.

**Consulting accountability is the weak form.** Compare the accountant in [[messy-jobs]] who signs an audit that a bank and a regulator rely on, or the license and malpractice cover in [[vertical-ai-defensibility]]. A consultant's advice carries no license, and consulting contracts usually cap liability (an observation from outside the essay). What the client holds is the threat to end the relationship. That is real, but it is the easiest kind of accountability for a new supplier to match.

**The credence-good argument cuts both ways.** If nobody can grade strategic advice, then the firms' volume of experience does not prove their judgment is better. It proves they hold a private record of assumptions and outcomes, and that buyers trust them. The essay's own logic therefore says the lasting asset is the engagement record, which a firm can use with AI. This fits [[prediction-machines]], where cheap prediction raises the value of judgment and of the data behind it.

**Firm revenue is not consultant employment.** The essay argues about demand for firms and is silent on headcount. In Maister's framework (from outside the essay), procedural work has the highest ratio of junior to senior staff, and firms earn their margin on that ratio. Analysis and procedural work are what AI takes first. So demand can hold while the junior base shrinks, which is the career-ladder problem [[messy-jobs]] leaves open. The 2023 BCG experiment also had a second result the essay does not cite: on a task outside the model's ability, consultants using GPT-4 were 19 percentage points less likely to reach the correct answer. That supports the essay's judgment point.

**The historical evidence is selected at the peak.** KPMG Consulting's fiscal 2000 was the top of the dot-com cycle. The firm became BearingPoint and filed for bankruptcy in 2009 (from outside the essay). A technology wave creates consulting demand, but the demand is cyclical, as the installation-to-deployment pattern in [[technological-revolutions]] predicts. The AI figures are also early and small: $2.7 billion is about 4% of Accenture's roughly $70 billion of revenue, and the strategy spending numbers are roughly flat after inflation.

**Neutrality has a mirror problem.** The essay says token billing gives labs a reason to raise usage ([[token-pricing]]). A firm that bills by the day has the same reason to lengthen a project. Performance-based fees answer both, which is why [[outcome-based-pricing]] is the common ground between the two kinds of supplier.

**Part 3 is the contest over the implementation layer.** [[ai-value-capture]] argues that implementers keep the surplus because workflow redesign and organizational authority are the scarce inputs. [[commodity-trap]] argues the labs will move into that layer themselves and names consulting partnerships such as PwC–Anthropic. This essay describes the same contest from the consulting firm's side. The cyber-defense point connects to [[weak-link-asymmetry]], where Jones and Tonetti assume that "a defender must secure every critical link, while an attacker needs to break only one." On that assumption, better attack tools create defense work quickly. The thin-wrapper view itself is the [[doorman-fallacy]] applied to a profession: it defines the consultant by the measurable output, the deck, and the unmeasured work disappears from view.

**A general test.** The five rows work as a checklist for any AI product that claims to replace a professional service: which of the five does the product carry, and who carries the rest?

## Sources

- Moshtagi, Rod & Kapoor, Sayash (2026). "Management consulting is not a thin wrapper on intelligence." *AI as Normal Technology*. <https://www.normaltech.ai/p/management-consulting-is-not-a-thin> — [[2026-11-23-management-consulting-is-not-a-thin-wrapper|local copy]]
