# Launch-Day Execution Playbook · English Edition

> **Scope.** This playbook is the execution discipline for a new-home launch day (开盘): it turns the single highest-stakes day of a project into a repeatable process. It covers the whole execution chain: pre-launch preparation (customer triage, intention pre-registration, the intention map, price control, venue checklist) → converting registration-deposit holders into subscribers → the seven-step selection flow on the day itself → published rules and one-voice talking points → floor roles and contingency plans → post-launch conversion of customers who did not select a unit, plus the review meeting. It deliberately does **not** cover what sits before or after:
>
> - Pre-launch customer building and milestone marketing → `presale-marketing-sop`
> - Pricing strategy, the discount architecture, and release cadence (the strategy layer) → `pricing-incentive-release-sop`; this playbook only runs the day (the execution layer)
> - Grading customers and running the follow-up ledger that feeds launch triage → `sales-lead-grading`
> - Pricing arithmetic at the selection table, concession ladders, and closing scripts → `sales-closing-sop`
> - Objection handling when a customer hesitates → `sales-objection-handling`
> - Loan-material pre-collection and loan problem paths at the subscription desk → `sales-mortgage-sop`
> - Channel-brought customers' registration checks and settlement → `channel-collaboration-sop`
> - Show-area and materials inspection outside launch day → `marketing-materials-sop`

> **A note for English readers.** The mechanics below come from the Chinese new-home sales office and have no clean Western equivalent; they are kept and explained inline. **Registration** (认筹, *chōu*) is the pre-launch step where customers pay a small refundable registration deposit (认筹金) weeks before launch to receive a queue number and selection priority — think of it as a paid priority pass; the number of registered holders is the project's demand barometer. **Subscription** (认购) is the pre-contract step: the customer signs a subscription form (认购单) and pays subscription money (认购金) to lock the unit, before the formal contract is filed online with the housing authority (网签) days later. The **sales-control board** (销控板) is a physical or digital board tracking every unit's real-time status — available / option-in-progress / subscribed — and it is the *single source of truth* for what can be sold; "sales control" (销控) names both the board and the discipline of keeping it accurate. **Number calling** (叫号) releases customers into the selection zone strictly in the published order. In hot markets the order may be set by a **notarized lottery draw** (公证摇号) rather than registration order — either way the rule must be published before the day. **Unit-by-unit filed pricing** (一房一价) means every unit's price is filed with the housing authority before launch and the filed price table must be displayed on site; consultants quote from it, they do not improvise. The **pre-sale permit** (预售证) must likewise be displayed. **Forfeiture** (弃选) is what happens when a called number does not show or a customer lets the selection window lapse. The **property consultant** (置业顾问) is the salesperson who owns each customer relationship end to end. Placeholders in `{{}}` are injected by the project's `brand.yaml` via `render.py`; every unit count, price, discount, and time limit in this playbook is a placeholder on purpose — the filed numbers for that project on that day are the only ones that may be spoken aloud.

> **The red lines, up front.** Everything below is written inside these five constraints; check each move against them *before* you make it:
> 1. **One source of truth.** The unit list, the selection rules, and the pricing language are locked before launch day; any change afterwards goes through a formal change process and is re-published. No individual may change a rule live on the floor.
> 2. **Published order is sacred.** The selection order is executed exactly as published (queue order or notarized draw). Queue-jumping for connected customers is a one-vote veto — the fastest way to turn a launch into a group complaint.
> 3. **No manufactured heat.** No inventing "only {{X}} units left", no staged bidding wars, no fake urgency. Scarcity claims must match the sales-control board in real time; invented scarcity is false advertising.
> 4. **Money follows the published rules.** Registration deposits and subscription money are collected, carried over, and refunded strictly per the published terms and the finance process — explained to the customer *before* it is taken, never after.
> 5. **The board over the mouth.** Nobody — including the floor director in a casual remark — may announce a unit status that contradicts the sales-control board. A consultant caught inventing scarcity loses the whole floor's trust, not just one sale.

---

## Part 1 — Pre-launch execution preparation (start {{2-4}} weeks before)

### 1.1 Customer triage into four tiers (built on the `sales-lead-grading` ledger)

The grading ledger from `sales-lead-grading` is the base; launch prep sorts it into four action tiers:

| Tier | Who | Pre-launch action |
|------|-----|-------------------|
| **Must-arrive** | Registration-deposit holders + A-grade customers | One-to-one notification of launch time, venue, and rules; pre-register {{2-3}} intended units each |
| **Sprint** | B-grade customers | Concentrated push in the final week: value recap + launch-policy briefing and invitation |
| **Keep-warm** | C-grade customers | Launch policy via unified SMS/WeChat touch; attendance gift at check-in |
| **Channel** | Customers brought by distribution channels | Verify registration and settlement paperwork per `channel-collaboration-sop` rules, completed before launch day |

**Pre-registration discipline:**

- Pre-registered intent is an *organizing tool*, not a selection promise. Every script must carry "first-come-first-served on launch day" (以开盘当天选房为准).
- Pre-registration data is locked into a snapshot {{3}} days before launch; it feeds the calling order and the unit-heat estimate. Late changes are recorded but do not alter the snapshot.

### 1.2 Inventory and rules lock ({{7}} days before)

1. **Unit list locked**: sellable unit counts and the floor-by-floor price-difference table, per the company's published figures, signed off by the floor manager.
2. **Selection rules published draft finalized**: order rule, time allowed per number, forfeiture rules, subscription-money amount and refund terms (template in Part 4).
3. **Pricing and discount language locked**: exact wording for the launch discount and payment-method discount; all-staff training with sign-off.
4. **After lock, any adjustment goes through the formal change process and is re-published** — never communicated verbally.

### 1.3 The intention map (落位表) — the key pre-launch move

The map is a matrix of registered customers × intended unit numbers: every customer records a first and second intended unit, at the *unit-number* level — not "a three-bedroom" but an actual unit.

| The map's four uses | What it gives you |
|---------------------|-------------------|
| **Heat estimate** | One unit chased by many customers, one unit nobody asks about — visible before the day, not during it |
| **Mobilization target** | Customers whose targets collide get extra care and an alternative plan in advance |
| **On-floor guidance** | When a customer's number is called, the recommendation path follows the map — no improvising |
| **Leading sell-through indicator** | Mapping rate × conversion rate ≈ early visibility of launch-day sell-through |

**Execution discipline:**

1. Rolling update during the registration period; snapshot locked {{3}} days before launch; the conflict-unit list is walked once at the launch-day morning briefing.
2. The map is an *internal* tool — never promise a unit number to a customer. The unified line: "I'll note your intent; it's first-come-first-served on the day."
3. For units with multiple claimants, have the alternative-unit pricing plan ready per `sales-closing-sop` beforehand, so a customer who loses the race converts on the spot instead of walking.

### 1.4 Price control and dispatch preparation

**Locked before the day**: pricing language, launch discount, and payment-method discount are locked {{7}} days out (see 1.2) with all-staff training and sign-off.

**The discount approval chain** (same structure as `sales-closing-sop`, but assigned to named people for launch day):

| Level | Authority |
|-------|-----------|
| Property consultant | **No pricing authority** — quotes the published language only; may not promise any extra discount |
| Sales supervisor | Approves discounts within {{the delegated limit}}; anything above escalates |
| Floor manager / director | Final approver for large discounts and special-price units |

**On-floor dispatch rules:**

1. Any mid-launch adjustment to discounts or special prices is announced only by the floor director, under written company authorization — one voice, one language, everyone executes the same.
2. The special-price / clear-out unit list and its approver are fixed before the day; requests follow the set path, not hallway deals.
3. Any "private promise" is not honored by the company — after close, the supervisor reconciles every discount-approval slip against every subscription form.

**Failure warnings:**

- ❌ Two customers walking out with two different prices — trust collapses and a complaint is guaranteed. Price discipline is the lifeline of launch day.
- ❌ A consultant privately promising a discount to force a close — the company won't honor it, the consultant faces the customer alone, and the whole price system is damaged.

### 1.5 Materials and venue checklist (full pass {{1}} day before)

| Category | Check items |
|----------|-------------|
| **Permits on display** | Pre-sale permit and the unit-by-unit filed price table displayed in place |
| **Zone signage** | Check-in / waiting / selection / subscription / contract / finance zones marked and physically separated |
| **Number-calling system** | Calling screen, microphone, spare PA tested; manual-calling fallback plan rehearsed for system failure |
| **Subscription materials** | Subscription forms, POS machines, subscription-payment QR codes, blank paper backups |
| **Staffing** | Role card in hand for every position (see Part 5 role table) |

**Failure warnings:**

- ❌ Telling a customer "we'll hold {{that unit}} for you" during registration — a hold promise that can't be honored on launch day is a dispute factory.
- ❌ Rules announced only in a WeChat group — publication means posted + signed for, not messaged.
- ❌ Discovering the night before that a POS machine was never tested — the checklist exists to be run a full day early, not skimmed at midnight.

---

## Part 2 — Registration-to-subscription conversion

### 2.1 The three-step cadence

| Step | Timing | Action |
|------|--------|--------|
| **Intention confirmation** | {{7-10}} days before | Call or meet every registered customer: attending? have intended units changed? |
| **Mobilization** | {{3}} days before | Launch-policy briefing (group or one-to-one): rules, units, discount language — one unified telling |
| **Arrival confirmation** | {{1}} day before | SMS + phone double-confirm arrival time; unconfirmed customers get one more round on launch morning |

### 2.2 The no-promise intention script

> "{{Salutation}}, on launch day what you'd most want is {{intended unit direction}}, right? Let me note it now so we can arrange your selection promptly when your number is called. On the day it's first-come-first-served, as posted — arriving early gives you the better chance. I'll be waiting for you at {{time}} in the check-in area."

**Failure warnings:**

- ❌ "If you don't convert now you'll never get a unit" style threats — the false-urgency red line.
- ❌ Taking subscription money before the conversion and refund terms are explained — the seed of every deposit dispute; the published terms are stated first, money second.

---

## Part 3 — The launch-day selection flow (seven steps)

```
Check-in → Waiting zone (rules briefing) → Number calling → Selection zone ({{3}}-minute window)
  → Verification (released by sales control) → Subscription zone (form + money)
  → Contract zone (finance / loan documents) → Exit (gift + next milestones)
```

### 3.1 Sales control — the heart of the day

**What sales control is**: real-time management of every unit's selling status — available, option-in-progress, subscribed — maintained by a dedicated keeper on the sales-control board. It is the single source of truth for unit status on the floor.

**The three sales-control roles:**

| Role | Duty |
|------|------|
| **Sales-control keeper** (dedicated — never also the number caller) | Updates the board in real time: available / option-in-progress / subscribed; every change is cross-checked against the subscription paperwork |
| **Verifier** | At selection confirmation, checks the unit's board status to prevent double-selling; a change takes effect only with keeper + verifier both signing |
| **Announcer** | Broadcasts unit dynamics on schedule in the unified language (Part 4), using numbers from the board only |

**Sales-control discipline:**

1. **The board is the single source of truth**: no one — including the floor director — may announce a unit status that contradicts it. Any consultant's "sold out" or "still available" defers to the board.
2. **Status before paperwork**: customer selects → keeper marks "option-in-progress" → verifier signs → customer proceeds to the subscription zone. Signing paperwork on an unmarked unit is the origin of double-selling incidents.
3. **Announce facts only**: "{{Tower}} currently has {{X}} units available" is broadcast at the board's actual count — never inflated, never understated (inflating remaining inventory is a red line).
4. Back up the board hourly (photo + sheet) so a system failure never orphans the day's accounts.
5. After close: three-way reconciliation of the board, the day's subscription forms, and finance receipts — every discrepancy chased and closed the same day.

**Failure warnings:**

- ❌ The board lagging actual selections — two customers holding confirmation slips for the same unit is *the* launch-day disaster.
- ❌ Several people instructing the keeper, each changing things their own way — board status changes only on subscription paperwork, never on a spoken instruction.
- ❌ A consultant inventing "someone just took that unit" to force a close — the board is standing right there; getting caught on the spot loses the entire floor's credibility.

### 3.2 The seven steps, one line each

| Step | Execution essentials |
|------|----------------------|
| **Check-in** | Identity checked against the registration receipt; channel customers complete their verification per `channel-collaboration-sop`; queue-number badge issued |
| **Waiting zone** | Rules briefing every {{20-30}} minutes: selection order, time limit, forfeiture rules, unit-dynamics broadcast language |
| **Number calling** | Strictly in the published order; three calls without response = forfeiture (enforceable only because the rule was published) |
| **Selection zone** | {{3}} minutes per number (or the published limit); on selection, the slip goes at once to the keeper for "option-in-progress" (the 3.1 flow); the selection-confirmation slip is signed |
| **Verification** | The verifier re-checks board status to prevent double-selling; any mismatch corrected on the spot |
| **Subscription zone** | Subscription form completed to standard, subscription money collected, loan documents pre-collected (checklist per `sales-mortgage-sop`) |
| **Contract & exit** | Finance issues receipts; next contract/loan milestones explained; attendance gift handed over; customer guided out, not left to linger |

### 3.3 The consultant's three moves inside the flow

1. **Before the number**: *connect* your customer — agree the meeting point in advance and take over the moment they check in.
2. **During selection**: accompany, and do exactly two things — help the customer finish the comparison decision inside the time limit (using the `sales-closing-sop` pricing language), and keep them aware of the rule clock. You guide; you never grab a unit *for* the customer.
3. **After selection**: walk them straight to the subscription zone for signature and payment — no detours, no "let me show you one more thing", nothing that invites a second thought.

**Failure warnings:**

- ❌ A consultant physically rushing a unit for their customer and triggering a conflict — guiding is the job; grabbing is the incident.
- ❌ Selection-zone crowding left unmanaged — only the called numbers enter, in controlled batches.
- ❌ Letting a customer who has confirmed a selection go back out "to look around" — handle strictly by the published confirmation/forfeiture rules, one language for everyone, no exceptions opened for anyone.

---

## Part 4 — Selection rules and one voice

### 4.1 The five published elements (posted before launch, re-briefed in the waiting zone all day)

1. **Order rule**: registration order / notarized lottery draw / another published priority — executed per local regulatory requirements and the company's published rule.
2. **Selection time limit**: {{3}} minutes per number; overtime means re-queued at the current round's end *or* forfeiture — whichever the published rule says, that one runs.
3. **Forfeiture rule**: three unanswered calls / no confirmation within the limit / giving up after confirmation — what happens to the unit and how (or whether) the customer may re-enter.
4. **Subscription money**: amount, payment methods, refund conditions and timeline (per the published terms and regulatory requirements).
5. **Unit dynamics**: the sales-control board governs; the only broadcast language is "unit status per the sales-control board" (房源状态以销控板为准).

### 4.2 The one-voice table (on launch day, these and only these)

| Scenario | The unified line |
|----------|------------------|
| "Are there units left?" | "The sales-control board is real-time — keep an ear on your number; when it's called you'll see the selection zone yourself." |
| "Can you hold one for me?" | "The rule is first-come-first-served as posted — that's fair to everyone. I'll stay with you and watch for your number." |
| "Can you go cheaper?" | "Today's discount language was published before the day. There's one version of it — same for whoever asks." |
| "My number is too far back, it's hopeless" | "Selections ahead of you will shift things — what they pass over may suit you. When your number comes you choose from what's actually there; the chance is real." |
| A rules dispute | "The rules were published before the day and run as published. I'll note your concern and pass it to the floor director, who handles it centrally." |

**Failure warnings:**

- ❌ Inventing "only {{X}} left, decide now" — the false-advertising red line; speak the board's numbers, nothing else.
- ❌ Consultants contradicting each other (one says there's a discount, one says there isn't) — prevented by the pre-day all-staff language training with sign-off, not repaired on the day.
- ❌ Letting a connected customer cut the queue live — one-vote veto; of every possible launch-day mistake this is the one most likely to end in a group incident.

---

## Part 5 — Floor roles and contingency plans

### 5.1 The role table (one card per role, every person holds theirs)

| Role | Duty | Reports to |
|------|------|------------|
| **Floor director** (现场总指挥) | Rule interpretation, incident decisions, unit-language announcements | Floor manager |
| **Number caller** | Calls numbers in order, registers forfeitures | Floor director |
| **Selection-zone controller** | Batch admission, time-limit reminders, board updates | Floor director |
| **Verifier** | Unit-status verification, double-selling prevention | Floor director |
| **Subscription & contract desk** | Subscription forms, payment collection, loan-document pre-collection | Finance / supervisor |
| **Customer guide** | Flow guidance, waiting-zone order, briefings | Supervisor |
| **Security** | Outdoor queueing, entrances/exits, first response to conflict | Floor director |
| **Floater** | Fills any vacancy on the floor | Floor director |

### 5.2 The five contingencies

| Incident | Handling flow | The line |
|----------|---------------|----------|
| **Order/forfeiture dispute** | Guide to the dispute-handling area, talk one-to-one → floor director answers per the published rules → log the concern and commit to a reply | "The published rules run as posted. Your concern is logged — you'll have an answer within {{the committed time}}." |
| **Crowding and disorder** | Security throttles the flow → number calling pauses → PA reassures → batches readmitted | "Everyone, please bear with us — to keep the process fair for every customer we're admitting in batches now." |
| **Calling/system failure** | Switch to manual calling (spare PA + paper log) → two-person verification against errors | "The system is recovering. We're calling numbers manually in the registered order — the order hasn't changed." |
| **Upset customer / conflict** | Security separates → supervisor takes the person aside, off the floor → never argue at the selection zone | "It's crowded here — let's sit down just over there and talk; I'll have a dedicated person take care of you." |
| **Severe time overrun** | Floor director announces the day's cut-off → a next-day continuation plan for uncalled numbers, published on the spot | "We've reached {{number}} today; the rest continue tomorrow at {{time}} — rules unchanged, please watch for the notice." |

**Contingency master rule**: control the floor first, answer questions second, handle the individual case third. Decision authority sits with the floor director alone; nobody else answers rule questions on their own authority.

---

## Part 6 — Post-launch conversion and review

### 6.1 Tiering the customers who didn't select (first follow-up round within {{48}} hours)

| Customer | Reason tier | Follow-up action |
|----------|-------------|------------------|
| **Didn't arrive** | Schedule clash / weak intent | Gauge intent; the still-interested get a one-to-one office visit with *real* remaining inventory |
| **Arrived, didn't select** | Units / price / funds mismatched | Route by the true reason to the matching path in `sales-talk-library`, `sales-closing-sop`, or `sales-mortgage-sop`; second touch within {{3}} days |
| **Forfeited** | Late in the order / last-minute hesitation | Real remaining-inventory report + continued mobilization; remaining stock never inflated |
| **Subscribed, not contracted** | Documents in progress / hesitating | Follow documents per the `sales-mortgage-sop` checklist; reminder {{3}} days before the contract deadline |

### 6.2 Working the remaining inventory

1. Count the actual remaining units → update the sales-control language → sync all staff once.
2. Targeted invitations: match remaining units to the needs profile of forfeited/non-selected customers, and tell each customer *why* this unit matches — one-to-one, not a blast.
3. Channel customers who didn't convert are handed back per `channel-collaboration-sop` so the channel keeps working them.

### 6.3 The review meeting (within {{3}} days — template)

| Review item | The question |
|-------------|--------------|
| **Sell-through** | How many subscribed / contracted / forfeited? Where did it diverge from the intention-map heat, and why? |
| **Customer-loss points** | No-shows / waiting-zone walkouts / selection forfeitures / subscribed-but-not-contracted — which step lost the most? |
| **Language discipline** | Any contradicting stories, private rule changes, uncorrected overtime claims? Where from, and how was it corrected? |
| **Flow bottlenecks** | Where did calling / selection / subscription jam? The duration data |
| **Contingency check** | Which of the five plans fired? Was the handling per flow? |
| **Improvements** | Up to {{3}} executable improvements for the next launch or release |

**Failure warnings:**

- ❌ A review meeting that turns into a celebration — if the numbers aren't on the table, nothing improves.
- ❌ Forfeiture reasons not recorded — the same hole gets stepped in at the next launch.

---

## Appendix — Launch-day timeline template

| Time | Action |
|------|--------|
| {{T-90min}} | All staff on the floor; role cards checked; board / system / materials final pass |
| {{T-60min}} | Customer check-in opens; first waiting-zone briefing |
| {{T-30min}} | Pre-checks confirmed complete; floor director runs the flow briefing |
| {{T}} | Selection officially opens; numbers called in order |
| Every {{60min}} | One unit-dynamics broadcast round (unified language) |
| {{30min before cut-off}} | Floor director evaluates the day's cut-off and continuation plan |
| **Close** | Uncalled customers notified of continuation; the day's data sealed and reconciled; next-day follow-up tasks assigned |
