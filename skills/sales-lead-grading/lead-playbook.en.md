# Lead-Grading Playbook · English Edition

> **Scope.** This playbook is the customer-asset discipline of the sales office: what happens *after* the customer walks out the door. It covers the whole chain — ABC grading on four dimensions → registration discipline → graded follow-up cadence → lost-lead determination and three-layer recovery → re-grading and ownership arbitration — plus the weekly quality self-check. It deliberately does **not** cover what sits before or after:
>
> - First reception and needs profiling → `sales-reception-sop` (the profile that reception produces is this playbook's input; grading without a profile is guesswork)
> - Value wording → `sales-talk-library`; objection branches → `sales-objection-handling` (a concern raised mid-follow-up is handled there, then you return here)
> - Pricing sheets and closing → `sales-closing-sop` (a follow-up touch that opens a closing window hands the customer over to that playbook)
> - Loan eligibility and credit questions → `sales-mortgage-sop`
> - How channel customers are registered and attributed → `channel-collaboration-sop` — that skill **sets** the rules; this playbook only **consumes** them when arbitrating ownership
> - Post-subscription ledger and payment-collection tracking → back-office/finance function, out of this repo's scope

> **A note for English readers.** The mechanics below come from the Chinese new-home sales office and have no clean Western equivalent; they are kept and explained inline. **Lead grading** (判客) is the office's per-visit ABC classification, done by the consultant with verbatim evidence and audited by the supervisor — unlike automated Western lead scoring, it feeds both follow-up resource allocation *and* commission-relevant ownership disputes, which is why the evidence standard is strict. The **lead ledger** (台账) is the shared follow-up register every consultant and the supervisor can read; its operating rule is "no record = didn't happen" — an unlogged touch is worthless in a review. **WeChat** is the backbone channel: Chinese home buyers do not answer sales email; price sheets, floor plans, and event invitations move over WeChat, and the consultant's WeChat Moments feed (朋友圈， a social feed roughly analogous to a personal broadcast channel) doubles as a low-pressure way to stay visible to C-class customers. **Visit sources carry commission weight**: a walk-in (自然到访) belongs to the office; a channel-agent accompanied visit (渠道带访) belongs to the commissioned distributor who filed a **pre-registration number** (报备单号) before the visit — that number, not the visit itself, decides whose commission it is; the resident-referral program (全民营销) lets any member of the public register a referral for commission; a customer referral (转介绍) credits the original customer. The **sales-control board** (销控) is the live board of genuinely available units; any "only {{X}} left" claim in a follow-up message must match it, because customers verify. The **second-visit economy** (二访) means many deals close on a later visit, so a visit that ends without a deal is a follow-up asset, not a failure — which is exactly why follow-up discipline here is a revenue skill, not admin. **School catchment** (学区): Chinese homes carry school-place rights tied to catchment boundaries that are re-announced periodically; when a catchment policy lands (学区政策落地), a C-class customer can flip to A-class overnight. Personal data handling is governed by China's Personal Information Protection Law (PIPL，个人信息保护法) and office CRM discipline: customer data lives in the authorized system, not in personal phone notes or private spreadsheets. Placeholders in `{{}}` are injected by the project's `brand.yaml` via `render.py`. Where the Chinese original refers to internal line codes (L1-1 … L4-3), this edition points to the actual skill names instead.

> **The red lines, up front.** Everything below is written inside these four constraints; check each move against them *before* you make it:
> 1. **Customer personal data lives only in the office's authorized system.** No private archives beyond what the office system already holds, no exporting to personal devices or group chats. Sensitive details (income, credit history) never enter the shared ledger at all — record only the budget range relevant to unit matching.
> 2. **Follow-up records are real.** A touch that did not happen is never entered retroactively; fabricated follow-up records are a disciplinary matter, because the whole grading system runs on ledger honesty.
> 3. **Grading is not discrimination.** Clothing, transport, accent, or any other appearance factor must never downgrade a customer — appearance has no correlation with purchasing power, and appearance-based grading is both bad business and a red line.
> 4. **Ownership is never rewritten privately.** Channel-customer attribution follows the channel rules and pre-registration records; a consultant who silently reattributes a customer creates a money dispute that poisons the whole team.

---

## Part 1 — The ABC grading standard

> Grading is not labeling the customer — it is deciding where the follow-up resource goes. A-class customers deserve a touch every 2–3 days; C-class customers get one message a month and nobody thinks that's neglect. Grade wrong, and the office spends its hours on the wrong people.

### 1.1 The four dimensions (each with facts written into the register)

| Dimension | Question to answer | Evidence that goes into the register |
|-----------|--------------------|--------------------------------------|
| **Demand reality** | Is this a real purchase, or passing the time? | Whether family / purpose / functional needs are stated clearly — recorded as the customer's verbatim words |
| **Time window** | How soon must they decide? | The customer's stated timeline + a trigger event (lease ending, child's school enrollment, wedding date) |
| **Decision chain** | Who decides, and who is missing? | Whether the decision-maker was present; whether the absent decision-maker's concerns are known |
| **Payment capacity** | Do down payment + monthly payment land on matchable inventory? | The customer's stated budget range + payment method — never probe income details |

### 1.2 The three grades

- **A-class (work it within 7 days)**: clear demand + time window ≤ 1 month + decision-maker or decision chain clear + budget matches on-sale inventory. Typical: a second visit bringing the family, asking for the numbers unprompted, saying outright "this month".
- **B-class (nurture within 30 days)**: clear demand but the window is not ripe, or the decision chain is incomplete, or the budget-to-inventory gap needs waiting — for new releases or for policy.
- **C-class (long-cycle keep-warm)**: vague demand, pure comparison shopping, a window of 3 months or more, or severely incomplete information.

### 1.3 Grading action rules

1. **Grade on the spot**, at the end of the visit, and write the evidence into the register — at minimum one line of the customer's verbatim words.
2. **Grade down, not up.** Unsure between A and B → grade B; upgrades come from re-grading (Part 5), not from optimism. An inflated A-grade burns the supervisor's audit time and misallocates the scarcest resource: the consultant's own hours.
3. **The consultant proposes; the supervisor audits.** The supervisor spot-checks A-class evidence. If the A-share of the ledger runs abnormally high (say, over 30%), the grading standard itself has drifted — the supervisor's review rules, and the ledger gets re-graded.

**Failure warnings:**

- ❌ Downgrading by clothing, transport, or accent — appearance and purchasing power are unrelated (this is red line 3, not merely bad practice).
- ❌ Auto-grading every channel-referred customer as A — **source is not intent**; channel customers get graded on the same four dimensions as everyone else.
- ❌ Hearing "just looking around" and filing C without asking further — the seven-dimension questioning tree in `sales-reception-sop` must be finished before any grade is concluded.

### 1.4 The four-question field mnemonic

> Is the need clear? Is the clock tight? Is the decision-maker present? Does the money match the product? — four answers in, the grade falls out.

All four questions already exist in the seven-dimension questioning tree (`sales-reception-sop`); grading *extracts* the answers from the visit record. Do not re-interrogate the customer — nobody enjoys being interviewed twice.

---

## Part 2 — Registration discipline

> The register is not paperwork for its own sake — it exists so that **another person can pick the customer up mid-stream**. Vacations, days off, resignations, and shift rotations are routine; a register only its author can read means every handover loses the customer.

### 2.1 Mandatory fields (all of them, no exceptions)

| Field | Requirement |
|-------|-------------|
| **Basics** | How to address the customer + at least one reachable channel (phone or WeChat) |
| **Source** | Walk-in / channel accompanied visit (attach the pre-registration number) / resident referral (attach the referrer) / customer referral (attach the original customer) |
| **Needs profile** | Import the five-layer profile from reception: confirmed facts / customer verbatim quotes / hard constraints / flexible items / unconfirmed items |
| **Intended units** | Units already seen + the customer's exact reaction (never just "liked it") |
| **Grade & evidence** | A / B / C + one verbatim line as evidence |
| **Next step** | Who does what, when, through which channel |

### 2.2 Verbatim-recording rules

- Key sentences are recorded **as spoken**. "I'll buy once I've looked around a bit more" and "I'll discuss it at home first" are two different signals — the first hints at a price comparison in progress, the second at a decision chain you haven't met yet. Neither may be flattened into "has intent".
- Information you are not sure of is logged as **"to verify"** — never silently inferred into a fact.
- The ledger is updated **within 24 hours** of every touch; same-day facts, same-day entry. A backlog of unlogged touches is how "no record = didn't happen" starts hurting you.

**Failure warnings:**

- ❌ The ledger entry that says only "customer followed up" — the next consultant inherits literally nothing.
- ❌ Letting the customer leave with no reachable channel — a WeChat added, a phone number taken, or a return visit booked: at least one, every time.
- ❌ Income details or credit history written into the shared ledger — record only the budget range relevant to unit matching (red line 1).

---

## Part 3 — The graded follow-up cadence

> The cadence table is the contract between effort and outcome. Follow it and B-class customers ripen on schedule; ignore it and A-class customers go cold while you're polishing yesterday's ledger.

### 3.1 Frequency baseline

| Grade | Frequency | Channel | Content focus |
|-------|-----------|---------|---------------|
| **A-class** | Every 2–3 days, until deal or downgrade | Phone / WeChat / visit invitation, alternating | Intended-unit dynamics, price and incentive nodes, closing windows (hand off to `sales-closing-sop` when the window opens) |
| **B-class** | Once a week | WeChat-first | Unit and policy changes, materials that dissolve decision-chain concerns, event invitations |
| **C-class** | Every 2–4 weeks | WeChat / Moments feed / project-update broadcast | Major nodes only (preview opening, launch, price change) — visibility without harassment |

### 3.2 Content templates (placeholders preserved)

**A-class (advance):**

> "{{customer_name}}, the {{unit}} you saw last time — only {{remaining_units}} left on that floor now, and this week there's {{milestone}}. I'm keeping an eye on it for you. How did the family discussion go? Any concern at all, say it straight — solving it is my job."

**B-class (nurture):**

> "{{customer_name}}, you mentioned {{customer_concern}} last time. Today there's news on {{topic}} that affects you directly, so I wanted you to hear it from me first."

**C-class (keep-warm):**

> "{{customer_name}}, the project has {{event}} this weekend — drop by if you're passing. Even if you're not buying, come for a cup of tea."

### 3.3 Follow-up discipline

1. **Every touch carries one declared purpose** — advance, resolve, or invite. A bare greeting blast is not an effective touch, and does not count toward the cadence.
2. **"Stop contacting me" is honored immediately**: no more individual touches; only office-wide node notices remain; the ledger is annotated so nobody else crosses the line either.
3. **Three unanswered touches in a row** → drop one frequency tier and switch the channel (phone → WeChat, WeChat → event invitation). Same channel, same message, fourth time = training the customer to ignore you.
4. **Talking points come from the libraries**: value narratives → `sales-talk-library`, objection branches → `sales-objection-handling`. Never improvise numbers mid-call — an invented statistic follows you into the next visit and the one after that.

---

## Part 4 — Lost-lead determination and recovery

> Declaring a customer lost is a serious act, because it changes what the team does next. Most "lost" customers were not lost by the customer — they were lost by a follow-up chain that quietly went stale.

### 4.1 The lost-lead definition (any one condition suffices)

- An **A-class** customer with **14 consecutive days** of no effective touch and no response.
- The customer states they have **bought elsewhere** or abandoned the purchase.
- **Two declined invitations** with no counter-offer — the customer never proposes "so when should I come back".

### 4.2 Before ruling it lost — three self-checks (any one missing = not lost; it's follow-up negligence)

1. Was the **latest status of the intended unit** actually communicated to them (price change, stock change)?
2. Was the customer's **main concern answered head-on** — not dodged, not deferred?
3. Was a **concrete visit reason** ever given (a node, an event, a new release)?

Failing a check means the ruling is premature: do the missing action first, then judge.

### 4.3 The three recovery layers

| Layer | Trigger | Action |
|-------|---------|--------|
| **1 · Hook recovery** | Lost-lead definition triggered | Open with a *change*: a new release, a price adjustment, a policy change — tied directly to the customer's hard constraint |
| **2 · Supervisor callback** | No response 7 days after layer 1 | The supervisor calls as a **service review** — asks the real concern, sells nothing |
| **3 · Node reactivation** | A major office node (preview opening / launch / final sell-off) | Unified invitation to the whole lost list; if the customer shows up, rebuild the file and re-grade from scratch |

**Layer 1 script:**

> "{{customer_name}}, the {{unit}} you looked at sold last week — the {{replacement_unit}} with the same layout is still available, and the price is now {{price_change}}. You said {{hard_constraint}} was the thing; I checked, this one fits it, so I wanted you to hear it first."

**Layer 2 script (supervisor):**

> "{{customer_name}}, this is {{supervisor_name}}, sales supervisor at {{project_name}}. This is not a sales call — it's a service review. Was there anything we didn't do well while you were looking? Say it straight and we'll fix it."

**Failure warnings:**

- ❌ Inventing a price drop or a unit that doesn't exist — one exposure and the customer is permanently lost, and the invented discount is false advertising into the bargain.
- ❌ Consultants taking turns bombing the same customer — the customer blocks the *project*, not the person.
- ❌ High-frequency touches after the customer bought elsewhere — stop entirely, re-file as C-class keep-warm.

---

## Part 5 — Re-grading and ownership arbitration

> A grade is a snapshot with a 7-day shelf life, not a verdict. Customers' windows sharpen, decision-makers show up, budgets move — the ledger has to move with them, in both directions.

### 5.1 Re-grading triggers (any one fires a review)

- The **customer reaches out first** — upgrade signal; re-grade the same day.
- A **second or later visit** — trace the visit-source attribution rules first (`sales-reception-sop`).
- The customer **brings family or friends** — the decision chain has changed.
- A **market or policy change lands on the customer's hard constraint** — a mortgage-rate cut, a school-catchment policy announced.
- The **intended unit's status changes** — stock down to the last units, or a price adjustment.

### 5.2 Up / down rules

- **Upgrade**: the time window clarifies / the decision-maker comes on site / the budget rises / the customer proactively asks about price and incentives → up one tier, and **rewrite the next step** to match.
- **Downgrade**: unanswered for beyond one times the frequency baseline / the window explicitly deferred → down one tier. **Never delete, never abandon** — a downgraded customer is still a customer, just a cooler one.
- After any re-grade, **three elements update together**: the grade, the evidence, the next step. Missing any one means the re-grade isn't done.

### 5.3 Ownership disputes

1. The same customer followed by multiple consultants → **first valid registration wins**, judged on registration time + information completeness.
2. Channel-customer ownership is verified against the pre-registration rules (`channel-collaboration-sop`); no consultant rewrites attribution at the desk.
3. The supervisor arbitrates on three principles — **first valid registration + pre-registration rules + the customer's own wish** — and the ruling is published to the whole team, so the same dispute cannot be relitigated next week.

**Failure warnings:**

- ❌ Poaching follow-up — pitching the same customer again with a new angle the moment a colleague finishes. The project-image loss outweighs any single deal gained.
- ❌ Up-only re-grading — every customer drifts toward A, the ledger fattens, and follow-up resources end up misallocated across the board.

---

## Weekly quality self-check (once a week)

| Check | Standard |
|-------|----------|
| A-class touch rate | 100% (every 2–3 days) |
| Ledger updated within 24 h | 100% |
| Verbatim records | At least 2 key verbatim lines per intent customer |
| Lost-lead pre-checks | 100% of the three checks completed before any lost-lead ruling |
| B→A upgrades | Reviewed weekly — *why* did each upgrade happen (validates that the nurture actions work) |

**Failure warning:** customers failing this check are not "being followed" — they are "hanging". In the weekly review they are counted as suspended accounts and the supervisor goes through them one by one.
