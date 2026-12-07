# Pricing & Incentive Release Playbook · English Edition

> **Scope.** This playbook turns price and discount from a desk-side bargaining contest into an operating tool that is approved before it is promised, released against written conditions, recorded in a ledger, and reconciled after the fact. Every number a customer hears is sourced, versioned, and inside someone's approval authority — and every incentive that goes out is a deliberate operating decision with a cost, a condition, and an expiry, never a consultant improvising under pressure. The loop it runs is fixed: **operating objective → unit & customer segmentation → price-fact verification → strategy options → approval lock → ladder release → sales-desk execution → ledger reconciliation → change sync → review.** It deliberately does **not** cover:
>
> - The arithmetic for one customer — cost sheets, monthly payments, affordability screening, deposit rules → `sales-closing-sop` + `calc-toolkit`
> - Scripts once the customer actually pushes back on price ("too expensive", "will it get cheaper") → `sales-objection-handling`
> - Commission percentages, channel policy tiers, and jump-point maths → `channel-management-advisor` + `calc-toolkit/commission.py`
> - Launch-day price control and selection-order execution → `sales-opening-sop`
> - Collecting competitor prices and incentives in the first place → `competitive-intel-sop`
> - Price-bearing materials and their pre-release compliance gate → `marketing-materials-sop`
> - Whole-project diagnosis and absorption prescriptions → `developer-sales-advisor`
> - The filed-price band and clear-price-tagging rules themselves → local price-filing and price-display regulations, checked per city and per period; this playbook supplies the operating discipline *inside* that band, never the compliance verdict

> **A note for English readers.** The mechanics below come from the Chinese new-home sales office and are kept and explained inline. The **sales office** (案场) is the project's on-site sales center, and the **property consultant** (置业顾问) is its salesperson — the person every pricing rule in this playbook is written to protect from improvisation. **Sales control** (销控) is the project's unit-status system — the back-office record of which units are sellable, locked, or sold — and the **sales-control board** (销控板) is its public face at the desk; when this playbook says a unit's state governs what may be said about it, that board is the reference. **Unit-by-unit filed pricing** (一房一价) means each unit's price is recorded (备案, "filed") with the local housing authority before sale and displayed under the clear-price-tagging rules (明码标价); the transacted price must stay within the filed range, so every discount below operates *inside* that band and the filed price is the ceiling the approval chain manages against. **Registration** (认筹) with its refundable **registration deposit** (认筹金), **subscription** (认购) — a unit reserved pending contract — and **online contract filing** (网签) — the government-platform contract record — are the three money-or-commitment moments every incentive and every price change must be mapped against. **Resident referral** (老带新), **group purchase** (团购), and **channel distributors** (渠道) each carry their own approved benefit schemes — the first place to look when someone asks "where did that extra discount come from?". The **price committee** (价格委员会) is the project's discount approval authority, and **special approval** (特批) is its highest and slowest rung. **Special-price units** (特价房) are specific units released at an approved below-list price — a unit-level tool, never a blanket markdown. The **ledger** (台账) is the deal-level record that makes "who got what, under which approval" answerable after the fact; the **messaging line** (口径) is the single approved way the whole project speaks about price. Placeholders in `{{}}` are injected by the project's `brand.yaml` via `render.py`; every price, date, percentage, and count below is a placeholder on purpose — no rule or number is hard-coded in this playbook.

> **The red lines, up front.** Everything below runs inside these seven constraints; where a nice paragraph conflicts with a red line, cut the paragraph — the red line wins (the full one-vote-veto table is Part 7):
> 1. **No fabrication.** No invented original prices, discounts, inventory levels, customer rushes, deadlines, or benefit quota counts.
> 2. **No pending dressed as certain.** Approval-pending prices, planned benefits, verbal promises, and possibly-obtainable discounts are never written or spoken as confirmed fact.
> 3. **No substitutes for a real price.** No cash-back, buy-back, capital-protection, appreciation, or investment-return promises in place of an honest price explanation.
> 4. **No unauthorized money.** No collecting registration deposits, group-buy fees, or service fees without authorization, and no disguised charging under other names.
> 5. **No punishment pricing.** No rule-changing, discriminatory quoting, or off-contract obstruction because a customer declined or failed a condition.
> 6. **No privacy leakage.** No disclosing customer budgets, contact details, or transaction prices beyond the minimum necessary.
> 7. **Stop and escalate on mismatch.** When the price table, sales control, contract, and public promotion disagree, spreading pauses and the escalation happens first — nobody "rounds off the messaging" alone.

---

## Part 1 — Price strategy inputs: nothing is discussed that cannot be sourced

**Rule.** Strategy talk starts only after the stage, the inventory, the costs, and the approval line are confirmed — and every figure that enters the discussion carries a source, a date, and a version. An incentive designed on remembered numbers is not a strategy; it is a promise the project may not be able to keep.

### 1.1 The eight-item collection checklist

| # | Item | Why it exists | What happens without it |
|---|---|---|---|
| 1 | **Project stage**: {{project_stage}} — registration / subscription / launch / sustained sales / tail inventory | The same incentive means different things at different stages; the stage picks the objective | Launch-stage cash incentives burn the sustained-sales ammunition |
| 2 | **Sellable unit list with sales-control status** | Incentives hang on specific unit tiers, not on the project in general | A blanket markdown spends money on units that were selling anyway |
| 3 | **Approved price table and its effective time** | The only price baseline the desk may quote | Two consultants quoting two baselines is "same unit, two prices" in the making |
| 4 | **Payment terms and loan policy, in writing** | Payment-plan incentives are the cheapest lever and the easiest to get wrong | A payment term the bank never agreed to collapses at mortgage approval |
| 5 | **Current campaigns: group purchase, resident referral, channel benefits** | These stack with (or exclude) any new incentive | Double-counting benefits the approval never covered |
| 6 | **Competitor prices, products, and incentives from valid sources** | The reference every incentive strength is judged against | Incentives designed blind are money given away |
| 7 | **This stage's primary objective**: absorption / cash flow / mix optimization / customer filtering / brand stability | Decides which units get the incentive and which form it takes | Five departments pull the ladder in five directions |
| 8 | **Approval chain, authority table, and current version number** | Defines who may release what, and which version is live | Consultants promise what nobody can approve |

**Action.** Collect all eight before any ladder is drafted. Items 3, 4, and 8 must exist as documents, not as memory; item 6 comes from the competitor-intel channel with its collection date attached.

### 1.2 The price fact card

One card per unit under discussion; the card is the desk's single quoting source:

| Item | Entry | Source / date |
|---|---|---|
| Unit | {{building / floor / layout / area}} | {{}} |
| Filed / approved unit price | {{}} | {{}} |
| Total price | {{}} | {{}} |
| Payment terms | {{}} | {{}} |
| Usable incentives | {{}} | {{}} |
| Effective / valid until | {{}} | {{}} |
| Approval document | {{}} | {{}} |

**Standard.** A number with no source, no date, or no approval number enters "**to be confirmed**" and does not reach the customer in any form. Price data older than 30 days is re-sourced before any strategy discussion uses it — a stale fact card quietly re-prices the whole conversation.

**Failure warnings:**

- ❌ The consultant quotes from last quarter's screenshot because "the number hasn't changed"; the filed price was revised in between, and the customer's contract now mismatches the display board by an amount someone must explain in writing.
- ❌ A "limit {{3}} units today" line runs with no sales-control record behind it; the customer books three, the board shows one, and the project owns a fabricated-scarcity complaint it cannot defend.

### 1.3 The seven questions before any ladder is designed

| Question | Why it is asked |
|---|---|
| Unit tiers and current sales-control state (on sale / locked / sold) | Incentives must hang on specific tiers; a whole-project discount is a decision nobody can afford |
| The customer's price-sensitive point, in their own words | Decides the *form* — discount / payment plan / gift — not just the size |
| Competitor prices and incentive strength, including how fast they settle commissions | An incentive with no competitor reference only matches money the customer was ready to pay anyway |
| The company's price floor and approval authority (who can approve down to what) | An over-authority promise is a delivery dispute with a date already on it |
| The incentive-form list: discounts / special-price units / payment plans / group purchase / gifts / property-fee waivers | Perceived value and real cost differ wildly across forms; the form is the strategy |
| Release rhythm and triggers (released when, to whom) | Released all at once, the ladder has no ammunition left for the next stage |
| The change-approval chain and its effective moment | Policy-switch periods are exactly where "same unit, two prices" complaints are born |

---

## Part 2 — Unit and customer segmentation

**Rule.** Segmentation is what converts "should we discount?" into "which units, for which customers, released how". The two tables below are the entire justification logic: an incentive that cannot name its unit tier and its customer state does not get designed.

### 2.1 Unit tiers

| Tier | Typical traits | Strategy focus |
|---|---|---|
| Flagship units | Location, layout, or total price fits the stage objective | Hold the price steady; strengthen the value evidence instead of cutting |
| Slow-moving units | Absorption below the stage target, or an objective shortcoming | Improve the *decision* first — payment terms, product pairing, compliant benefits — before touching the headline price |
| Scarce units | Genuinely low inventory with sales-control records behind it | State the real availability and stop; scarcity is reported, never inflated |
| Risk units | Information, title, delivery, or quality line not fully verified | Pause all external release; complete the file before anything is promised |

### 2.2 Customer states and the boundary of each conversation

| Customer state | What may be discussed | Boundary that must not be crossed |
|---|---|---|
| Exploring | Price structure, payment trials, product differences | Never bait contact capture with "the lowest price" |
| Comparing | Like-for-like units, real incentive conditions, the cost of deciding | No competitor bashing, no invented countdowns |
| Clear intent | Unit fit and conditions inside the approved scope | Never promise first and chase the approval after |
| On the fence | The last approvable package and its real processing deadline | Never "decide today or it's gone forever" pressure |

**Standard.** Before an incentive enters the conversation, the customer's payment ability, purchase conditions, and decision timing have been heard — an incentive offered before that is not persuasion, it is a discount the customer was going to pay full price for. And an incentive is never a substitute for the needs judgment: the reception and grading skills establish *whether* this customer fits; the ladder only shapes *on what terms*.

---

## Part 3 — Incentive design and the release ladder

**Rule.** Every incentive is a card with ten fields and an owner; releases run a four-rung ladder one rung at a time. The card makes the incentive auditable; the ladder makes it deliberate.

### 3.1 The incentive card

| Field | Entry |
|---|---|
| Incentive name | {{}} |
| Eligible units | {{}} |
| Eligible customers / conditions | {{}} |
| Form | {{payment / discount / gift / service benefit}} |
| Value or rule | {{}} |
| Start time | {{}} |
| End time | {{}} |
| Approver / document number | {{}} |
| Stackable? With what? | {{}} |
| Fulfilling department | {{}} |

**Standard.** One line per field, no interpretive room: tax-inclusive or not, with or without parking, stackable with which schemes and excluded from which — stated, never implied. If a field cannot be filled, the incentive is not approved yet, whatever the verbal lore around it says.

### 3.2 The four-rung release ladder

| Rung | Released content | Release condition | Authority | Record |
|---|---|---|---|---|
| 0 | Standard price and public policy | Customer's first inquiry | Consultant, per the approved line | Price fact card |
| 1 | Public payment / campaign benefits | Customer clearly matches the published conditions | Consultant | Customer record |
| 2 | Project-approved special benefits | Unit, customer, and stage conditions all satisfied | Supervisor | Approval form + ledger entry |
| 3 | Special approval package | Major operating objective + full chain approval | Director / price committee | Special-approval number |

### 3.3 Release discipline

- **One rung at a time.** The next rung requires all three: the previous rung's condition met, the customer's commitment recorded, and the approval status recorded. Skip none, in that order.
- **No approval, no incentive — said plainly.** When the approval is absent, the desk states: "There is no higher incentive I can confirm for you right now." A verbal hint ("come back Saturday and we'll see") never substitutes for an approval — it books a promise the project has not made.

**Failure warnings:**

- ❌ The consultant burns rung 2 on a first visit to hit a weekly target; when the customer returns genuinely ready, the only remaining answer is rung 3 paperwork — the slowest, most visible kind — for a deal that needed nothing special.
- ❌ A group-buy benefit and a channel benefit stack because both desks said yes separately; the combined discount breaks the filed-price floor, and the correction lands on customers who already subscribed.

---

## Part 4 — Sales-desk execution

**Rule.** The desk follows a fixed expression order: price is stated as sourced facts first, incentives enter only after the customer's own conditions are on the table. This order is the difference between a consultant who quotes and a consultant who bargains away the ladder.

### 4.1 The expression order

```text
unit facts → price structure → payment-capacity trial → product value & objective differences
→ approved benefits → the customer's decision conditions → record & next step
```

### 4.2 The approved framing

> "Let me first work out this unit's facts, unit price, total price, and payment terms exactly as approved. Once you confirm the budget and the unit both fit, I'll check which public benefits currently apply to it. Anything beyond the public benefits needs approval — I can't promise it for you in advance, but I can tell you honestly what exists and what conditions release it."

The frame does three things in one breath: it anchors the conversation to the approved version, it moves incentives behind the customer's own confirmation, and it makes the approval boundary a matter of professionalism rather than stinginess.

### 4.3 The consultant's seven checks

- [ ] The **current-version** price table is in use — no personal old screenshots
- [ ] Unit price, total price, payment terms, and incentives recorded in **separate columns**
- [ ] Every incentive explained with its conditions, validity, and stackability
- [ ] Unapproved items marked "**to be confirmed**", never spoken as redeemable
- [ ] The incentive discussion opens only after the customer raises the price question
- [ ] Customer commitment, approval result, and the final package all written into the ledger
- [ ] The same unit carries the **same line** on every channel — desk, phone, WeChat, distributors

**Standard.** A colleague picking up the customer mid-deal can reconstruct the whole price conversation from the record alone — versions, conditions, approvals — without asking the customer to repeat anything.

---

## Part 5 — Changes and exceptions

**Rule.** Prices change through a seven-step flow, never through a hallway announcement; and every known failure mode has a first action written down in advance, so the response on the day is execution rather than improvisation.

### 5.1 The change flow

```text
raise the change → state reason & impact scope → approval → version number up
→ recall the old version → sync desk / channel / customer service / finance → spot-check execution
```

The two steps projects skip are the two that generate complaints: **recalling the old version** (the printed sheet, the pinned WeChat post, the distributor's poster) and **spot-checking execution** (does the desk actually quote the new version?). A change is live when the old version is physically gone and spot checks pass — not when the email went out.

### 5.2 The five exceptions and their immediate actions

| Exception | Immediate action |
|---|---|
| A consultant quoted an old price | Stop the spread first; check what the affected customers already heard; the supervisor corrects with one unified line — not each consultant patching their own |
| Benefits stacked wrongly | Freeze the pre-contract line; recompute against the approval documents before another unit is quoted |
| A customer holds an unapproved promise | Keep the original record untouched — no private honoring, no private denial; escalate to the director |
| A channel published a different price | Take the wrong version down / isolate it immediately; complete channel recall and a written sync to the customer |
| Unit status contradicts the sales line | Sales control and the approved line govern; pause promotion of that unit until they agree |

---

## Part 6 — The ledger and the review

**Rule.** The ledger is what makes the ladder defensible: every discount a customer received traces to a rung, a condition, and an approval. The review reads the ledger for discipline first and for generosity second — in that order, deliberately.

### 6.1 Minimum ledger fields

| Field | Requirement |
|---|---|
| Customer reference | Minimum necessary information only |
| Unit ID | Consistent with the sales-control system |
| Price version | Table version and its effective time |
| Ladder rung | 0 / 1 / 2 / 3 and the specific benefit |
| Conditions & commitment | The customer's real, confirmed conditions |
| Approval information | Approver, time, document number |
| Final result | Not closed / subscribed / filed / follow-up |
| Exception note | Messaging deviations, cancellations, complaints |

### 6.2 Five review metrics

| Metric | How it is computed |
|---|---|
| Benefit utilization rate | Deals using the benefit ÷ customers who qualified for it |
| Rung conversion rate | Subscriptions or filings after entering a rung ÷ customers entering that rung |
| Per-unit incentive cost | Total incentive value actually granted ÷ corresponding deals |
| Price deviation rate | Ledger transacted terms vs approved price difference ÷ approved price |
| Messaging-error count | Discovered wrong prices, expired policies, or over-authority promises |

### 6.3 Reading the numbers

The review looks at **deal quality, cash flow, and price discipline** before it looks at "how much did we give". Two traps are worth naming because they read as success:

- **A high benefit-utilization rate is not a working strategy** — it may only mean the qualification threshold was set too low, or the price base was inflated to begin with. Check who qualified and what they would have paid anyway.
- **A near-zero price-deviation rate with falling absorption is not discipline winning** — it may mean the ladder never actually released, and the competition is eating the stage target while the ledger stays clean.

**Standard.** Each review produces at most {{3}} owned adjustments — a rung condition, a form, a threshold — each with an owner and a date; "give more discount" without a unit tier, a customer state, and a trigger is not an adjustment, it is the blanket markdown Part 2 exists to prevent.

---

## Part 7 — The one-vote-veto red lines

| # | Red line | Typical trigger | Required response |
|---|---|---|---|
| 1 | No fabricated original prices, discounts, inventory, rushes, deadlines, or quotas | "Was {{price}} now {{price}}!" with no basis; "only {{3}} left" off the board | Pull the claim everywhere it ran; re-source every figure against the fact card and the board |
| 2 | No pending dressed as certain | Approval-in-progress benefits quoted as live; verbal promises spoken as policy | Correct with the customer proactively, in writing if money is involved; re-run the desk checks |
| 3 | No cash-back / buy-back / capital-protection / appreciation promises | "We'll buy it back if it drops"; "guaranteed to rise" | Remove the sentence; the underlying concern routes to honest price explanation and the objection skill |
| 4 | No unauthorized registration deposits, group-buy fees, or disguised charges | Collecting 认筹金 before the permit authorizes it; "service fees" nobody approved | Stop collection immediately; refund per the rules; escalate the same day |
| 5 | No punishment pricing after a decline | A declined customer quoted worse terms elsewhere in the project | Restore standard terms; audit whether the pattern is individual or systemic |
| 6 | No leaking budgets, contacts, or transaction prices | Deal-level numbers circulating in group chats or between consultants | Trace the leak, contain it, and re-run the ledger-access discipline |
| 7 | No solo "messaging repair" on a mismatch | Consultant reconciles a table/board/contract conflict with a smooth sentence | Stop spreading first, escalate second — the mismatch is fixed at the source, by the owner |

---

## Appendix A — Price quick answers: what the desk may and may not say

Each answer states the sourced fact, the real condition, and the honest boundary. The "never" column is not style advice — those sentences are the raw material of later disputes.

| # | Customer says | Say | Never say |
|---|---|---|---|
| 1 | "What's your best price?" | The approved price structure plus the public benefits this unit currently qualifies for — and that anything beyond them goes through approval | An invented "best price"; the next rung offered as bait to keep the conversation alive |
| 2 | "Can you go any lower?" | What actually exists now, what conditions release more, and that you cannot confirm what has no approval | "Let me ask my manager" performed as theater when no approval path exists at all |
| 3 | "My friend bought here cheaper last month" | Ask for the unit and the month, check the ledger and the price version, explain version differences if real — show the record | Calling the customer a liar; matching a number you cannot source just to end the exchange |
| 4 | "Will it be cheaper if I wait?" | The current approved policy and its validity window — and no statement about future prices in either direction | "Prices are going up" or "this is the lowest it will ever be" — both are fabrications with a date attached |
| 5 | "The channel agent promised me an extra discount" | Benefits follow the approved channel policy; the registration and the specific benefit get verified before anything is confirmed | Honoring a verbal extra the channel had no authority to give; criticizing the channel in front of the customer |
| 6 | "Hold this price for me until Friday" | What can genuinely be held: the unit-lock rules per sales control and the approved offer's real validity | Pretending to hold a price no approval covers — the Friday surprise is worse than the honest answer today |
| 7 | "I saw a different price online" | Treat it as the channel-sync exception: verify which version the customer saw, fix it at the source, confirm the correction back | Quoting the wrong version to make the moment pass; blaming "the internet" without checking the recall list |
| 8 | "Just throw in something extra" | The benefits already approved and stackable for this unit, and their conditions | An off-ledger gift funded by someone's commission; anything "free" whose cost quietly lands on a promise |

## Appendix B — The price-change notice, one page

A change is not live until this notice exists and the old version is recalled. A change without an effective moment and a subscribed-customer rule is a "same unit, two prices" complaint with a release date on it.

| Field | Entry |
|---|---|
| Change number / new version | {{}} |
| What changed (old → new) | {{}} |
| Effective moment (date **and time**) | {{}} |
| Subscribed-not-yet-filed customers: treatment | {{}} |
| Already-filed customers: treatment | {{}} |
| Old-version recall list (printed / pinned / distributor materials) | {{}} |
| Sync owners & dates (desk / channel / customer service / finance) | {{}} |
| Approver / document number | {{}} |
| Spot-check result & date | {{}} |

**Version discipline.** One version number covers all channels of the project — the desk sheet, the WeChat pinned post, the distributor brief, the finance spreadsheet. The written style rule for the notice itself: old-policy expiry moment, subscribed-customer treatment, and responsibility ownership, each on its own line, with no sentence that could be read two ways. The change is complete when the spot check in the last row is signed — until then it is "announced", not "live".
