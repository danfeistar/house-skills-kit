# Mortgage Playbook · English Edition

> **Scope.** This playbook is the sales office's discipline for loan questions: the customer has toured, sat down, and now asks the question that quietly decides whether the deal survives — *"can I actually borrow, and how much?"* It covers the whole chain: one consistent loan story for the whole office → informal pre-qualification triage during reception → the six high-frequency problem paths (insufficient bank statements, credit-report blemishes, the down-payment gap, the source-of-funds question, non-standard income, the provident fund) → the hand-off to the mortgage specialist and progress follow-up → the compliance red-line table. It deliberately does **not** cover what sits before or after:
>
> - First reception and needs discovery → `sales-reception-sop` (the four financing basics are gathered *there*, naturally, not interrogated here)
> - Grading the customer and long-cycle follow-up → `sales-lead-grading` (a triaged loan problem is a follow-up asset, not a dead lead)
> - Monthly-payment arithmetic at the pricing table and the deposit → `sales-closing-sop`
> - How discounts are designed and released → `pricing-incentive-release-sop`
> - The formal approval itself → the mortgage officer and the cooperating bank's resident desk. **The consultant identifies, reassures, routes, and follows up. The bank approves.**

> **A note for English readers.** The mechanics below come from the Chinese new-home sales office and have no clean Western equivalent; they are kept and explained inline. The **Housing Provident Fund** (公积金) is China's mandatory employer-matched housing savings scheme: employees and employers each contribute a percentage of salary into an individual account, and the account balance plus contribution history earns the right to a mortgage priced well below commercial rates — but with quota caps, contribution-history requirements, and slower processing, which is exactly why Part 3.6 treats "use it, combine it, or draw it" as three separate paths. The **credit report** (征信报告) is the file every mortgage underwriter pulls from the PBOC Credit Reference Center; **"连三累六"** (three consecutive or six cumulative overdue entries) is the industry shorthand for serious damage, and informal "credit repair" offers are scams or fraud — Part 3.2 gives the only two legitimate routes. The **mortgage officer** (按揭专员) is the developer's in-house loan specialist, usually working beside the cooperating banks' **resident desk** (银行驻场) in the sales office; together they run a **free pre-qualification** (预审) — an informal check of the customer's profile against the bank's current standards *before* formal application. A **combination loan** (组合贷) splits the principal between a provident-fund portion (cheap, capped) and a commercial portion (pricier, uncapped). **Face-to-face signing** (面签) is the bank interview where documents are verified and the source of the down payment is asked about. Down-payment funding through **down-payment loans, consumer loans, or business-operation loans** (首付贷/消费贷/经营贷) is a regulatory red line — banks specifically screen for it, and a hit means outright rejection plus debt the customer cannot legally carry. The **subscription form** (认购单) is the pre-contract sheet signed before the formal contract is filed online with the housing authority (网签). Placeholders in `{{}}` are injected by the project's `brand.yaml` via `render.py`; every policy number a consultant quotes must be replaced with the live, verifiable figure for that city on that day — this playbook deliberately contains **no** fixed policy numbers.

> **The red lines, up front.** Everything below is written inside these five constraints; check each move against them *before* you make it:
> 1. **No promises.** Not "you'll definitely be approved", not "the rate is definitely {{X}}%", not "it'll definitely fund by {{date}}". The approval decision, the rate, and the timeline belong to the bank; the consultant's job ends at direction, path, and routing.
> 2. **No fabrication, ever.** Fake bank statements, sham divorces, fake employment letters, "attach yourself to a friend's company payroll", teaching the customer rehearsed answers for the bank — all banned. One fabrication discovered is a rejection, a complaint, and possibly legal exposure for the whole office.
> 3. **No banned funding.** Down-payment loans, consumer loans, business-operation loans, credit-card cash-out, consultant or project advances — none of these may ever be suggested as down-payment money.
> 4. **No quoted-from-memory numbers.** Down-payment ratios, rates, provident quotas: always "per the policy in force in your city on the day you apply". A memorized number is wrong within months and the customer comes back to collect.
> 5. **No concealment.** Advising the customer to hide overdue entries, debts, or the true source of funds from the bank — concealment converts a fixable profile into a fraud case.

---

## Part 1 — One loan story: keeping the office's answer consistent

> The fastest way to lose a loan customer is two consultants giving two different loan stories. The customer tells one "the down payment can be 15%", the other "it's 25%", and now *both* are suspects. The story is standardized so it can be trusted.

### 1.1 Three loan channels — what to say precisely, what never to say

| Channel | What the consultant states precisely | What the consultant never says |
|---------|--------------------------------------|-------------------------------|
| **Commercial loan** | Down-payment ratio and rate range are "per the policy in force locally on the day you apply"; the document list comes from the mortgage officer | Promised rates, promised discounts, promised funding dates |
| **Provident-fund loan** | Contribution status, quota, and procedure are per the local provident-fund center's own published rules | A quota from experience — "you can definitely get {{X}}" |
| **Combination loan** | Whether it's available and workable here is confirmed with the mortgage officer; the cycle is honestly stated as longer than pure commercial | "You can do a combination loan any time" |

### 1.2 The three-sentence opener

Whenever a loan question opens, the consultant's first move is always the same three sentences:

1. "Tell me a bit about your situation first, and I'll help you see the general direction."
2. "For the exact answer — approval, rate, amount — our mortgage officer and the bank's resident desk run a free pre-qualification for you, and their conclusion is the one that counts."
3. "Policy has been moving lately too — treat what I say as orientation; the rules in force when you actually apply are what governs."

**Failure warnings:**

- ❌ Quoting hard numbers: "right now it's 20% down and {{X}}% interest" — the day policy moves, the customer comes back to collect from you
- ❌ Promising approval: "with your conditions you're fine" — the approval authority is the bank's; the consultant cannot carry it
- ❌ Talking the provident fund down: "don't bother with provident, it's slow" — the customer's interest comes first; the longer cycle is stated honestly, never as a nudge to give up a cheaper loan

---

## Part 2 — Pre-qualification triage during reception

> The consultant is not underwriting. The consultant is *triaging*: four basics gathered naturally during reception and the pricing conversation decide which of three routes the customer takes — and none of them involve announcing a verdict.

### 2.1 The four basics (the financing dimension of needs discovery)

| Item | Natural phrasing | What gets recorded |
|------|------------------|--------------------|
| **Down-payment readiness** | "How far along are you on the down payment — mostly your own funds?" | A range + source type (own savings / selling current home / family support); no probing into details |
| **Income shape** | "Your income comes through payroll, yes?" | Salaried / self-employed / freelance / commission-based |
| **Credit standing** | "Credit cards and any online loans — all being repaid normally? Any overdue spells?" | The customer's own words, recorded verbatim, flagged "pending verification" |
| **Provident-fund status** | "Are you contributing to the provident fund? For how long?" | Contribution status + approximate years |

### 2.2 Triage discipline

1. The four basics surface naturally during reception and pricing — never as a four-question interrogation across the desk.
2. The consultant routes, and only routes: **Route A** (no visible issues) → proceed normally; **Route B** (self-reported blemishes) → bring the mortgage officer's free pre-qualification forward, before the customer worries; **Route C** (a visible gap) → prepare the fallback plan early, never after the subscription form is signed.
3. When the customer's credit answer is vague, do not press. Say: "At pre-qualification the officer will go through the whole picture — if something shows up there's still a way; better to know early and arrange early."
4. Everything learned here goes into the customer registration form (the grading evidence in `sales-lead-grading`) — it is never gossip, never discussed loudly at a table of the customer's relatives, and never shared outside the team.

**Failure warnings:**

- ❌ The customer mentions one credit hiccup and the consultant starts backing them out of the deal — overdue entries differ wildly in severity; ask what/when/how many first (Part 3.2), then route
- ❌ Discussing income or credit across a table full of the customer's family — sensitive figures get a one-on-one conversation

---

## Part 3 — The six high-frequency problems: path first, script second

> Every problem follows the same shape: **reassure** (bring the anxiety down) → **give the path** (direction and the next concrete step) → **hand off** (the mortgage officer turns it into a plan). "Pre-qualification" throughout means the mortgage officer's / resident bank desk's free pre-check; every plan is subject to the bank's final approval.

### 3.1 Insufficient bank statements

**The path:**

1. First separate "genuinely short" from "documents not arranged well": how payroll credits, bonuses and commission, year-end pay, rent income, and wealth-product returns are *presented* is the mortgage officer's craft.
2. Compliant improvement directions (executed only after the mortgage officer confirms): add a co-borrower (spouse/parents) to merge income streams; supplement with tax records and social-insurance/provident contributions as income evidence; extend the term or reduce the loan share to lower the payment hurdle.
3. Self-employed / freelance: how business-account flows and tax records are presented is customized by the mortgage officer.

Before reassuring, run the bank's own dual-line arithmetic so the conversation starts from the real number, not from panic. Verified command (Kunming city tier — replace with your tier):

```bash
# Family income 8,000 + 4,000/month, existing debt payments 2,000/month, 400,000 cash for down payment:
python3 skills/calc-toolkit/capacity.py --income 8000,4000 --cash 400000 --debts 2000 --city 昆明
```

The tool prints the bank's two screening lines and names the binding one — in this exact case: the payment line allows a 4,000/month payment (income × 0.5 − existing debts) supporting a 936,732 loan, the down-payment line would allow a 2,666,667 price, so the **buyable price ceiling is ≈ 1,336,732 and the bottleneck is the debt-to-income line, not the cash** — monthly payment 4,000 = 33.3% of income alone but exactly 50.0% once the existing 2,000 of debt counts. The bottleneck diagnosis also prints the two honest levers: roughly +28,102 of loan per −0.3pp of rate, and roughly +234,183 of loan per 1,000/month of existing debt paid off. This is the statement story in one page: it's not "how much cash you have", it's "what your verified income can carry".

**The script:**

> "A short bank statement is not a you-problem — plenty of customers in every group hit this. Don't conclude anything yourself yet: our mortgage officer will pre-qualify you free of charge and tell you whether it's an arrangement problem or a real shortfall, by exactly how much, and how to close it. Adding a co-borrower, for instance, is something a lot of our customers have done."

**Failure warnings:**

- ❌ Coaching the customer to "route a few transfers through the account to fake a statement" — fabrication red line, one-vote veto
- ❌ Guessing "your statement is definitely fine / definitely not enough" — only the bank issues the conclusion

### 3.2 Credit-report blemishes

**The path:**

1. Ask three things *before* anything else: what kind of overdue (small credit-card / mortgage / online loan), how many times, how long ago. Severity varies enormously — unasked questions manufacture anxiety.
2. Mild cases (few, non-malicious, already settled): in most cases the file proceeds normally — the pre-qualification confirms it, and the bank is told honestly rather than managed around.
3. Refuse every "paid credit repair" offer outright. There are exactly two legitimate routes: a formal dispute filed by the customer themselves with the Credit Reference Center when the record is genuinely wrong (free of charge), and the natural repair that time performs when it isn't. Everything else sold as "repair" is a scam or fraud.
4. Not yet settled: settle first, then talk; the mortgage officer advises on timing.
5. Severe cases (the 连三累六 pattern — three consecutive or six cumulative overdues — current open overdues, or third-party guarantees in default): tell the customer the difficulty honestly while opening parallel paths — natural repair over a longer window, whether a guarantor or co-borrower helps (the bank decides), and an honest assessment of the all-cash route.

**The script:**

> "With an overdue entry, three facts decide everything: what kind, how many, how long ago. Tell me yours and the pre-qualification will show its weight in one look. Small settled credit-card overdues often don't block approval at all; and if there is a real problem, knowing early means arranging early — the worst case is silence, discovering it at the bank's step."

**The red-line script (worth more than the script above):**

> "If anyone tells you they can pay to scrub your credit record — that's a scammer; don't. If a record is genuinely wrong, you dispute it yourself with the Credit Reference Center, for free; if it's correct, time is the only repair. I will never have you sign anything fake — that's a one-vote-veto matter."

**Failure warnings:**

- ❌ Advising the customer to hide the overdue "the bank won't check" — the bank always pulls the report; concealment = rejection + lost trust
- ❌ Referring the customer to a "credit repair" agency — scam + fabrication red line
- ❌ Reading one self-reported overdue as a death sentence — severity was never asked and no path was ever offered

### 3.3 The down-payment gap

**The path:**

1. Size the gap first: intended unit's down payment − funds prepared = the gap. Lay the arithmetic out with the pricing action in `sales-closing-sop` before proposing anything.
2. Walk the compliant fillers one by one (feasibility confirmed by the mortgage officer):
   - **Family support**: parents'/children's funds — banks accept it; the source is declared honestly
   - **Selling the current home**: when the timelines collide, negotiate the unit-hold deadline with the sales office before letting the customer walk
   - **Provident-fund withdrawal**: where local rules allow, the account balance can be drawn toward the down payment
   - **Restructuring**: a lower total-price unit, or adjusted payment terms — this goes to the sales supervisor's judgment, not the consultant's improvisation
3. **Never** suggest: down-payment loans, consumer loans, business-operation loans, credit-card cash-out. One hit at the bank's source check means outright rejection — and the customer is left carrying debt that legally cannot sit there.

**The script:**

> "The gap is {{X}} — let's walk the fillers one at a time. Can family put in part? Is the old home selling or not? How much would drawing the provident balance cover? Each one that works shrinks the gap. The one road you must not touch is a consumer or business loan dressed up as down payment — the bank's source check catches it, the loan is refused, and the money's wasted."

**Failure warnings:**

- ❌ "Short on the down payment? I can lend you some till payday" — neither the consultant nor the project may ever advance purchase funds
- ❌ Pointing the customer at consumer/business-loan products — banned-funding red line

### 3.4 "Where did the down payment come from?"

**The background:** banks are required to review the source of down-payment funds, and customers tense up the moment the question appears at face-to-face signing — which is why the consultant inoculates *before* signing day.

**The path:**

1. Inoculate in advance: at face-to-face signing the bank will ask where the down payment came from; answering honestly is all that's needed — own savings, proceeds from selling a home, and parental support are all legitimate sources.
2. Document directions (the mortgage officer issues the list): bank statements evidencing own savings; the transfer/title record for a home sale; a brief written note accompanying parental transfers. Prepared in advance, never improvised at the desk.
3. Any large recent movements get discussed with the mortgage officer beforehand — a burst of big transfers right before signing is exactly what source checks flag.

**The script:**

> "At signing, the bank's officer will ask one question about the down payment's source — just answer it straight: your own savings, money from selling a place, support from your parents; all legitimate, whoever's money it is, say whose it is. Nothing to be nervous about. We'll prepare the matching papers in advance; the mortgage officer will give you the list."

**Failure warnings:**

- ❌ "Learn these answers by heart for the bank" — coaching a customer to mislead a bank is a red line
- ❌ Suggesting a last-minute shuffle of funds to "make the statement look clean" — fabrication red line

### 3.5 Non-standard income (self-employed / freelance / commission-based)

**The path:**

1. Route by type (confirmed by the mortgage officer):
   - **Self-employed**: business license + business-account flows + tax records
   - **Freelance**: sustained, stable income flows + social-insurance/tax evidence
   - **Commission-based** (sales, brokerage): salaried base + commission credits on statements + tax-paid certificates
2. Interrupted income: average over the last {{6-12}} months; the mortgage officer decides how it's presented.
3. If the purchase contract's subject is a company (corporate purchase), flag that tax treatment and purchase-eligibility rules differ; hand it to the mortgage officer and sales-office admin to confirm.

**The script:**

> "We see your income shape all the time — it's not that you can't borrow, it's that the documents get arranged by type. Self-employed means business flows and tax records; commission-based means base pay plus the commission credits on your statements. The mortgage officer will list exactly what to prepare at pre-qualification — work the list and you're done."

**Failure warnings:**

- ❌ "Freelancers can't get loans" — turning a document-arrangement question into an eligibility verdict, and showing the customer the door
- ❌ "Get a friend's company to run your salary through payroll" — fabrication red line

### 3.6 The provident fund: use it, combine it, or draw it

**The path:**

1. Three questions first: contributing now? for how long? drawn or borrowed against before? — these map to eligibility and quota, per the local provident-fund center's own rules.
2. Quota short of the need → the **combination loan**: provident portion up to quota, commercial portion for the remainder. Workability is confirmed by the mortgage officer; the longer cycle is disclosed *before* the customer chooses, not after.
3. Contributing in another city → per the local cross-city lending policy, verified with the mortgage officer / provident center.
4. Always present **both** roads — borrowing against the fund and withdrawing from it: a small balance sometimes serves the purchase better as a withdrawal toward the down payment than as a loan base. Give the path, not the conclusion; the customer and the mortgage officer do that arithmetic.

Size the quota honestly before promising anything. Verified command (Kunming tier — replace with yours):

```bash
# Couple both contributing, balance 35,000, 36 months contributed, price 1,000,000, first home, 30 years:
python3 skills/calc-toolkit/fund.py --city 昆明 --balances 35000 --months 36 --price 1000000 --first 1 --years 30
```

The tool computes the quota as the **minimum of the four limits** — in this exact case: the program cap 1,000,000, the price-share line 800,000, and the balance-multiple line 840,000 (20 × balance × 1.2 time coefficient), so **the quota is ≈ 800,000 and the binding limit is the price-share line**, with a reference payment of ≈ 3,161/month over 30 years. The provenance lines cite the rules version — quote the quota as "per the center's calculation", never as your own guarantee.

Then show what the combination looks like as a payment. Verified command (Kunming tier):

```bash
# 600,000 principal split as 300,000 provident + 300,000 commercial, 30 years:
python3 skills/calc-toolkit/mortgage.py --loan 600000 --years 30 --combo 300000 --city 昆明
```

The tool prints both repayment structures for the split — in this exact case: provident 300,000 @ 2.50% + commercial 300,000 @ 3.10%, **annuity payment 2,466/month** (total interest 287,908), equal-principal 3,067 in month one declining about 4/month to roughly 1,671 (total interest 252,700); the two structures differ by ≈ 35,208 in interest, with equal-principal cheaper overall but heavier early. This split — and the honest sentence that the combination cycle runs longer — is the whole combination-loan story.

**The script:**

> "You've been contributing {{X}} years and you're contributing now — the exact quota is the provident center's call, and I'll have the mortgage officer verify it for you. If it comes up short, there's the combination route: part provident, part commercial — it just runs a bit longer than pure commercial, and I'd rather tell you that now than surprise you later."

**Failure warnings:**

- ❌ "You'll definitely get {{X}} out of it" — the quota is assessed by the provident center, not predicted by the consultant
- ❌ Talking the customer out of the provident fund to speed up signing — the customer's interest comes first; the cycle is stated honestly and the choice stays with the customer

---

## Part 4 — Working with the mortgage team, and following up

### 4.1 The handoff checklist (consultant → mortgage officer)

| Handoff item | Content |
|--------------|---------|
| **Customer basics** | Intended unit, total price, expected down payment, loan-type leaning |
| **Self-reported profile** | The Part 2 four basics + the customer's own words (unverified items flagged) |
| **Timeline constraints** | Expected signing / online-filing nodes; any hard deadlines |
| **Already promised** | Everything the consultant has already told the customer — so the two stories never collide |

### 4.2 Progress-node cadence

| Node | Consultant action |
|------|-------------------|
| 24h after pre-qualification | Get the conclusion from the mortgage officer, sync the customer: clean → book the signing; blemished → open the Part 3 path |
| After documents submitted | Tell the customer: "it's in the pipeline — typically {{local_cycle}} for a result here; you'll hear from me the moment there's news" |
| Approval pending | Proactive sync every {{3-5}} days — even a "still in motion, I'm watching it" beats silence; a customer left alone starts imagining the worst |
| Approved | Same-day call; book face-to-face signing and the funding nodes |
| Declined | Same-day reassurance + same-day demand for the *reason* + alternative paths within 48h (Part 4.3) |

**The progress-sync script:**

> "{{name}}, a quick sync: the bank has your loan file; their usual rhythm here is about {{X}} working days to a result. The moment anything moves I'll call you — these next days, just go about your business and don't worry at it."

### 4.3 When the loan is declined: the fallback ladder

1. **Get the rejection reason first**: income shortfall / credit / document problems / policy window — each reason maps to a different remedy.
2. **The ladder, in order**: re-file with a different cooperating bank → adjust the loan structure (term / share / co-borrower) → adjust the unit or payment terms (to the sales supervisor) → the customer considers deferring.
3. The declined customer moves into the `sales-lead-grading` ledger with the rejection reason and a re-trigger condition recorded — a decline today with a repair path is a follow-up asset, not a loss.

**Failure warnings:**

- ❌ Going silent during the approval wait — an anxious customer tours other projects, and the deal that was done walks out the door
- ❌ After a decline, only "let's wait" with no reason and no path — without the rejection reason there is no route, and the customer reads the whole office as having lied

---

## Part 5 — The red-line table (each row a one-vote veto)

| Category | Banned conduct | The correct move |
|----------|----------------|------------------|
| **Promises** | Promising approval, a rate, a funding date; "it's definitely fine" | The three-sentence opener (Part 1.2) + "the pre-qualification conclusion is the bank's to give" |
| **Fabrication** | Fake statements, sham divorce, fake employment letters, payroll attachment, rehearsed answers for the bank's review | Compliant presentation of the real profile + the document list from the mortgage officer |
| **Funding** | Down-payment loans; consumer/business loans routed into the purchase; consultant or project advances; credit-card cash-out | The compliant fillers: family support / home-sale proceeds / provident withdrawal (Part 3.3) |
| **Quoted numbers** | Down-payment ratios, rates, provident quotas recited from memory; internal policy rumors stated as fact | Always "per the policy in force locally on the day you apply" |
| **Concealment** | Advising the customer to hide overdues, debts, or fund sources from the bank | Honest disclosure + early pre-qualification is the road that actually works |

**Supervisor checkpoint:** sample-listen weekly to the loan stories consultants give customers; any promise-category or fabrication-category phrasing is corrected on the spot and reported to the whole team; any banned-funding instance goes up to the sales-office principal immediately.

---

## Appendix — Customer FAQ quick answers

| The customer asks | The direction of the answer |
|-------------------|-----------------------------|
| "How many years can I borrow?" | Term depends on age, the property's age, and policy — the officer computes it for your case at pre-qualification |
| "What's the rate right now?" | Rates move; the figure in force when you apply governs — I'll pull the current one for you |
| "Does my past divorce matter?" | Marital status is declared as it is; the officer checks it against the current local rules |
| "Is early repayment worth it?" | Depends on repayment structure and your cash plans — have the officer price both sides |
| "Which bank should I pick?" | We work with several; their rate terms differ — the officer lays them side by side |

The first question is the one most often answered from memory, and the one with a calculator. Verified command (Kunming tier — replace with yours):

```bash
# Property 12 years old, borrower 38, commercial loan — how many years remain borrowable:
python3 skills/calc-toolkit/loanterm.py --house-age 12 --age 38 --city 昆明
```

The tool takes the **shortest of three lines** — in this exact case: the cap line 30 years, the house-age line 40 − 12 = 28, the borrower-age line 65 − 38 = 27, so **27 years, bottlenecked by age** — and prints the decay table showing what the same borrower can borrow as the property ages (23 at house-age 17, 18 at 22, 13 at 27). On older resale stock this one number decides the monthly payment, which is why the answer is never "thirty years" recited from memory.
