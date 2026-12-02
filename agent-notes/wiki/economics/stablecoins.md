---
source: agent
compiled_from:
  - agent-notes/raw/economics/2026-11-five-facts-about-stablecoins.md
compiled_at: 2026-12-02
model: claude-fable-5-2
confidence: medium
---

# Stablecoins

A stablecoin is a token on a public blockchain that is built to hold a fixed value against a currency, almost always the US dollar. The fiat-backed kind does this with reserves: the issuer holds safe dollar assets and redeems tokens at par. The two largest, USDT (Tether) and USDC (Circle), had $261.6 billion outstanding in December 2025, about 85% of dollar stablecoin circulation and over 99% of onchain stablecoin volume. They pay no interest.

The fullest empirical picture so far is Cong, Liao, Prasad and Zhang's "Five Facts About Stablecoins" (NBER working paper, November 2026), which uses wallet-level blockchain data from 2020 to 2025. The authors argue that stablecoins "are, in effect, tokenized money." Their five facts: stablecoins are used to transact and not only to speculate; the activity is spread across the Americas, Europe and Asia; wallets are run like cash; a credit market settled in stablecoins is growing and does not appear to drain bank deposits; and a large share of the volume is moved by software, with early payments made by AI agents.

One fact about the source matters for all five. Gordon Liao is Chief Economist and Head of Research at Circle, the issuer of USDC, and Circle supplied the inputs for the geographic attribution and the contract categories. The conclusions are favorable to an issuer: the use is real, deposits are safe, and the US law that treats stablecoins as a payment instrument is the right design. The data are mostly public and reproducible, so the measurements deserve more weight than the framing. The last section separates the two.

## How a fiat-backed stablecoin works

The peg rests on two things. The first is the reserves. USDC holds about 80–90% in short-dated Treasuries and Treasury reverse repos through the Circle Reserve Fund, an SEC-regulated government money market fund, and 10–20% as cash at large banks. Tether is more mixed: as of September 2025 about 77% in cash and cash equivalents (mostly Treasury bills), 7% precious metals, 8% secured loans and 5% bitcoin. The second is the primary market, where the issuer creates and redeems tokens with authorized participants. On exchanges the price can leave par for short periods, mostly when the primary market is closed outside banking hours.

Moving a stablecoin costs a "gas" fee that depends on the chain and its congestion. On Ethereum a transfer costs from a few cents to several dollars. On layer-2 networks and chains such as Solana and Base it costs a fraction of a cent, and small payments move there.

## The data

The main provider is Allium, which turns raw ledgers into tables. Market totals cover USDC and USDT on all chains (volume excludes Solana, whose transaction format inflates transfer counts). Everything at wallet level is Ethereum only. Ethereum held 58% of outstanding USDC and USDT at the end of 2025.

Addresses are pseudonymous, so the paper classifies them by behavior. It drops smart contracts, then exchange addresses and the issuers' own wallets, then small or short-lived wallets. A wallet stays if, over the past year, it signed a stablecoin transfer, either peaked above $1,000 or moved $10,000, and was active for more than three days. This "unified wallet sample" had 636,577 wallets at the end of 2020 and 1,279,055 at the end of 2025. The exclusions are large. Exchange-affiliated addresses were between a fifth and a half of transacting addresses in 2022–2025 and carried 30–57% of transfer volume. Exchange deposit addresses alone number more than 70 million on Ethereum.

## Fact 1: a transaction currency

| | Start of 2020 | December 2025 |
|---|---|---|
| USDC + USDT outstanding | $3.5B | $261.6B (about 15% of Bitcoin's market value) |
| Stablecoin onchain volume per month | about $24B | $6.4T |
| Bitcoin onchain volume per month | n/a | about $2T |
| Velocity (monthly volume ÷ supply): USDC | about 12 | about 62 |
| Velocity: USDT | about 8 | 9 |
| Velocity: Bitcoin | n/a | 1.16 |

Stablecoin volume has been above Bitcoin's in every month since October 2024. Bitcoin's velocity reached 9 in the 2021–22 market cycle and then settled near one, which the authors call the mark of a store of value. USDC passed USDT in volume in December 2024 and was 2.7 times USDT a year later ($4.7 trillion against $1.7 trillion), on a smaller supply.

**Transactions got small.** In 2022, 21% of stablecoin transactions were under one dollar. In 2025 it was 43%, and 53% were under $10. The share between $10 and $1,000 fell from 47% to 34%. The paper links this to cost: the average Ethereum token transfer cost $1.46 in 2020, $19.02 in 2021 and $0.69 in 2025, and Ethereum stablecoin transfers under one dollar rose from 0.3 million to 19.9 million, almost all in 2024 and 2025. The authors call these "aggregate time-series associations, not causal estimates."

**Wallets moved away from exchanges.** Among active wallets (smart contracts are not counted here), the share classed as "payment" rose from 25% in 2021 to 52% in 2025. The exchange share fell from 61% to 34% and the trading share stayed at 14–19%. Wallets that send only USDC and USDT rose from about 112,000 to 320,000 and from half of active wallets in 2022 to three fifths in 2025.

Two qualifications are in the paper itself. Volume is "gross onchain throughput, not a direct measure of payments," and part of USDC's growth "reflects automated market making on decentralized exchanges rather than end-user payments." And the three-fifths figure depends on a definition: counting every token a wallet sends, including ones with no market price, lowers it from 60% to 31%.

## Fact 2: geography

Nobody can see where a wallet is. The industry-standard method (Chainalysis uses it) spreads each wallet's volume over regions in proportion to the web visitors of the exchanges the wallet uses. A wallet on a global exchange is smeared over the world, so the method overstates cross-border flows: it puts 64–65% of volume across regions in every year.

The paper adds a Bayesian update from the clock. People transact in their waking hours, so the UTC hours of a wallet's transfers carry information about its region. Model A calibrates the hourly pattern to exchange users. Model B calibrates it to foreign-exchange turnover by time zone and is read as the other bound. The sample is the most active wallets only (at least 30 transfers in three months): about 5,500 wallets in 2022 and 31,500 in 2025, holding 3–10% of the USDC and USDT on Ethereum.

Shares in percent under Model A, annual averages:

| | Americas | EMEA | APAC |
|---|---|---|---|
| Sender volume, both tokens, 2022–2025 | 31–42 | 32–34 | 25–36 |
| USDC sender volume | 37–54 | 27–32 | 17–31 |
| USDT sender volume | 25–32 | 35–36 | 33–40 |
| Balances, 2022 → 2025 | 50 → 31 | 28 → 33 | 22 → 36 |

- **Less crosses regions than the standard method says.** Between 30% and 60% of volume crosses a regional boundary depending on year and model, and 37–44% in 2025. USDC's cross-regional share fell from 60% to 35%. USDT's stayed at 55–60%.
- **Net flows are tiny.** Over 48 months the sample moved $1.6 trillion and the largest net flow between two regions was $4.3 billion. Net flows are at most about 1% of volume and change direction from year to year.
- **Balances left the Americas** in both tokens, toward EMEA and APAC.
- **The method reacts to real events.** The Americas' sender share rose 15 points after the FTX collapse, 5 after Silicon Valley Bank failed and 13 after the 2024 US election, against 2 for the Luna collapse that began in Asia. Each time it went back within one to three months.

## Fact 3: wallets are run like cash

The paper fits the cash-inventory model of Alvarez and Lippi (2009) to each wallet's daily balance. The owner spends at a steady rate from a balance that earns nothing and tops it up from an account that earns interest. A top-up costs a fixed amount unless a free chance arrives at random. With no free chances this is the Baumol-Tobin model. Three observed moments identify two parameters: the rate of free chances and the cost of a paid top-up.

The median wallet holds about $840 and draws down about $80 on an average day.

| | Stablecoin wallets, end of 2025 | Household cash in Alvarez and Lippi |
|---|---|---|
| Days of outflow held | 10 | 10–19 |
| Balance just before a top-up, as a share of the average | 25% | 30–47% |
| Top-ups per year | 10 | 16–25 without an ATM card, 50–64 with one |
| Free top-up chances per year | 2.4 | 5.6–6.2 without a card, 17–20 with one |
| Cost of a paid top-up, % of one day's spending | 6.2 | 3.6–7.3 without a card |

The household columns are the paper's citations of Alvarez and Lippi. Their data, as this wiki recalls it and not as the paper states it, are Italian household surveys from 1993 to 2004. On every access measure the typical stablecoin wallet looks like a household without an ATM card in that period.

The paper's reading of the trend is that access has improved: the estimated cost peaked at 9.4% of a day's outflow in the third quarter of 2023 and fell to 6.2%, and free chances rose from 2.1 to 2.4 a year over 2025.

The appendix adds a split that changes the picture. Many wallets do not hold a balance at all. They forward what they receive on the same day. These pass-through wallets are 40% of wallets and carry 81% of the sample's outflow. Wallets that spend from a carried balance carry 6–13% of outflow. Those inventory wallets are the ones the model describes, and they hold 26 days of outflow, more than the households did.

## Fact 4: onchain credit, and whether stablecoins drain bank deposits

Loans on secured lending protocols such as Aave, where borrowers post crypto collateral worth more than the loan, grew from $9.3 billion at the end of 2023 to $37.8 billion at the end of 2025. Unsecured lending to institutions (Maple, Goldfinch, TrueFi) grew from $0.38 billion to $2.15 billion between April and December 2025.

The paper describes this credit as market-based and rule-based. Rates move with pool utilization, collateral terms are public, and arbitrageurs liquidate any position that breaks its threshold. No intermediary has discretion to forbear. The authors state the limit themselves: this "relocates risk more than it eliminates it," to protocol governance, price oracles and liquidation engines, and "poorly calibrated rules fail, and no discretion is available to limit the damage." They also note that unsecured lending puts discretionary credit assessment back, off-chain. That segment is a small relative of [[private-credit]].

**The deposit arithmetic.** The policy worry is that a dollar moved into a stablecoin leaves the banks and shrinks lending. The paper traces the dollar. A household swaps a bank deposit for a token, and the fully reserved issuer has to put the dollar somewhere:

| Where the issuer puts the dollar | Change in total bank deposits |
|---|---|
| (a) A deposit at a bank | 0: a retail deposit became the issuer's deposit |
| (b) A Treasury bill bought from a money fund or dealer, who banks the proceeds | 0: the bill changed owner |
| (c) A Treasury bill bought, net, from a bank's own portfolio | −1: the bank's securities and deposits both fall |

No loan appears in any chain. A second effect runs the other way: when a token replaces a banknote, the note is banked and deposits rise. So per dollar issued, US deposits change by μ − η, where μ is the share of stablecoin demand that replaces banknotes and η is the share of reserves bought from banks.

- **η is 0.05 to 0.2.** Banks hold only a few percent of outstanding Treasury bills, so most sellers are nonbanks. The top of the range is for periods when banks are net sellers of securities.
- **μ is 0.1 to 0.3.** This is the offshore share of balances from Fact 2 (about two thirds) times an assumed one sixth to one half of offshore demand that would otherwise sit in US banknotes.

With these ranges, $100 billion of issuance changes US deposits by between −$10 billion and +$25 billion, under 0.15% of a deposit base of about $18 trillion. The central reading is a small increase. If deposits did fall, the paper cites Whited, Wu and Xiao (2023) that lending falls by about a quarter of a deposit outflow, because banks replace deposits with wholesale funding. The cost falls on deposit rates and bank margins.

The independent evidence offered for μ is US currency. The $100 note is 83% of currency value and is held mostly abroad. Its growth slowed from 7.4% a year before the pandemic to under 3% and did not recover when policy rates eased over 2024–2026, while stablecoin issuance ran near $90 billion a year. Attributing only that failure to recover to stablecoins gives μ of about 0.15.

## Fact 5: payments made by software

In 2025, 35% of Ethereum stablecoin transactions involved a smart contract, and those carried 69% of transfer volume, about 80% by year end. Half of active wallets transacted with a contract, up from 8% in 2020. Contracts hold under a fifth of the supply. They route and settle value and do not store it.

What the contracts do, by Circle's labels, as a share of contract-involved volume in 2025: lending 33%, market making and over-the-counter settlement 25%, exchange custody 22%, decentralized exchanges 8%, and payments and commerce 0.1%. The paper's summary is that the programmable layer "has so far automated finance rather than commerce." Most of these payments are also executed by a machine and not started by one, because a transaction signed by a person usually sits at the top of the chain of calls.

Payments started by machines are newer. The x402 protocol, named after the unused HTTP status code 402 (Payment Required), lets a client pay for a web resource inside one request: the server answers with a price, the client signs a stablecoin authorization, and a facilitator service settles it. No account, subscription or card is needed. Nearly all of it is USDC, mostly on Base.

- Transactions peaked at 68 million in December 2025 and fell to 4.8 million in February 2026 as "early experimentation, incentive-driven usage, and protocol trials subsided."
- They rose to 7.6 million in May 2026. Selling services grew from about 9,100 to 10,800 and buyer wallets from about 30,000 to 87,000.
- Dollar volume over those months fell from $2.2 million to $1.1 million a month. The average transaction is about $0.14.
- The median sub-cent payment in the peak period was $0.0001. Three services that bill a fixed $0.0001 per request account for nearly all transfers at that amount.
- On Polygon, several million monthly transactions come from fewer than 500 buyer addresses.

The authors read this as "a demonstration of technical and economic feasibility rather than as proof of sustained agentic commerce at scale."

## What the authors conclude

**Treasury market.** Issuance converts almost one for one into demand for short-dated Treasuries, about $86 billion a year over 2024–2026 across all issuers. This demand follows adoption and not yield. The paper cites Ahmed and Aldasoro (2025), who find that stablecoin inflows lower short-dated Treasury yields.

**The dollar.** Demand for dollar tokens outside the United States could reinforce the dollar as a payment currency while other countries try to diversify away from it. [[us-fiscal-sustainability]] records Howard Marks's survey of the alternatives to the dollar as a reserve currency, in which crypto does not register. That is consistent with this paper: a dollar stablecoin is a new way to hold dollars and not an alternative to them.

**Regulation.** The GENIUS Act of July 2025 requires full backing in cash and short-dated Treasury equivalents, audits and disclosures. The authors say their evidence "supports the Act's choice to treat payment stablecoins as a payment instrument rather than as a security or a deposit substitute." The EU's MiCA regulation requires issuers of e-money tokens to hold 30–60% of reserves as deposits at EU banks, and the authors raise an open question about how that interacts with dollar liquidity under stress. Fact 5 adds a question that no current statute answers: who authorized a payment, and who answers for it, when a contract or an agent started it.

## Reading the paper

This section is this wiki's assessment, not the authors'.

**Measurement and framing have different standing.** The counts are solid: supply, volume, transaction sizes, contract shares, loan balances. The labels are choices. A "payment wallet" is any wallet with little activity in other tokens, which also covers savings and wallets that only pass funds on. "Transaction currency" is true in the sense that the tokens move a great deal. It is not shown in the sense of buying goods and services. The paper's own numbers say where the volume is: 69% involves a smart contract, payments and commerce are 0.1% of that, and 81% of the wallet sample's outflow comes from wallets that forward funds the same day. The best-supported description is that stablecoins are the cash leg of onchain finance and a transfer rail between wallets. Whether people use them to buy things is not measured.

**USDC's velocity of 62 is the least informative headline.** A supply that turns over 62 times a month is the mark of market making and settlement loops. The paper says so in a footnote. The comparison with Bitcoin shows that the two assets do different jobs. It does not show that one is used for payments.

**Within a region is not the same as domestic.** The regions are three continental blocks. A transfer from Buenos Aires to Miami is "within the Americas." The finding that 40–70% of volume stays within a region corrects the standard method, but it cannot separate domestic payments from remittances inside a block. The sample is also the heaviest users on one chain, holding 3–10% of that chain's supply.

**The cash model does not fit, and the cost estimate follows interest rates.** The appendix reports that the fit test "rejects the model in every segment and window": the statistic is 121,192 for 2025 against a 5% critical value of 3.84, and the model predicts 17 days of holdings where the data show 10. The estimated cost of a top-up is the cost-to-interest ratio times the Treasury bill rate. It is near zero in 2020–21 (0.05% of a day's outflow) and jumps to 6.8% in 2022, when rates rose. A real cost of reaching a wallet did not rise a hundredfold in one year. The paper notes that the cost "rose with interest rates" and that a household-cash model "does not fit their behavior exactly." The descriptive moments are the reliable part: about 10 days held, about 10 top-ups a year, and no clear trend since 2022. The claim that access is getting cheaper rests on the weaker part.

**The deposit result is an identity plus two assumed ranges.** The identity is sound and useful: a fully reserved issuer cannot make deposits disappear except by buying securities from banks. Three things sit outside it.

- μ is not measured. The cash fraction of one sixth to one half is assumed, and the $100-note evidence has rivals that the paper lists (payment digitization, the rate cycle, the unwinding of pandemic cash).
- "Relabeled" deposits are not the same deposits. An insured retail deposit becomes a large uninsured deposit of the issuer, or money-fund cash, at a few big banks. Total deposits are unchanged, but their stability and their spread across banks are not. The appendix concedes the second half: small banks with limited wholesale access face a "tighter margin."
- The model "abstracts from run risk." March 2023 is the case to hold against that. USDC left its peg when Silicon Valley Bank failed. Part of USDC's reserves was on deposit there, a detail from this wiki's recall and not from the paper. The paper uses the episode only as a geography event.

The result also holds for tokens that pay no interest. A token that paid interest would compete with deposits directly. The paper cites Bindseil (2025) on the "contested question" of whether that should be allowed.

**x402 is small.** One million dollars a month is a rounding error next to $6.4 trillion. The fall from 68 million to 4.8 million transactions when incentives ended, the three fixed-price services and the 500 Polygon addresses all point to supply-side testing. [[apps-infrastructure-cycle]] gives the reason for caution: in Grant and Grossman's account, "apps beget infrastructure, not the other way around," and here the infrastructure came first. The feasibility claim stands. A payment of a hundredth of a cent that settles without an account is new, and card networks cannot do it.

**Ethereum is the wrong place to look for small payments.** The wallet facts cover the most expensive chain. The paper says small payments "migrate to the cheaper chains." Other chains hold the other 42% of supply. Retail use, and use in poorer countries, is probably underrepresented in Facts 2 and 3.

**The interest on the reserves.** The paper does not discuss who earns the yield. Holders receive nothing, and the reserves sit in Treasury bills. In the terms of [[float]], an issuer's liabilities are float at zero cost, and the business is the interest on it. That is the incentive behind both the growth story and the interest question.

**The same chokepoint.** The paper says stablecoins "expand access to dollar savings and payment rails" in emerging economies. The thesis in [[freedom-to-transact]] is that a fully custodial financial system makes exclusion possible "at the push of a button." A fiat-backed stablecoin is a claim on one company that operates under one country's law. It gives a saver in Lagos a dollar without a US bank account. It does not remove the custodian.

**What would move the verdict.** Wallet-level results for the cheap chains. A direct measure of merchant and payroll payments. Deposit data from small banks as issuance grows. A stress event under the GENIUS regime. And x402 volume in dollars, not transaction counts.

**Temporal note.** This is a working paper that has not been peer reviewed. The x402 series ends in May 2026 with a partial reading for June, and the stablecoin totals end in December 2025. The x402 figures are the part most likely to date.

## Sources
- Cong, L. W., Liao, G. Y., Prasad, E. S. & Zhang, T. (2026-11). "Five Facts About Stablecoins." NBER Working Paper 36038. <https://www.nber.org/papers/w36038> — [[2026-11-five-facts-about-stablecoins|local copy]]. 99 pages with five appendices. Liao is Chief Economist and Head of Research at Circle, the issuer of USDC.
