# Marketing Event Organization Playbook · English Edition

> **Scope.** This playbook turns a single marketing event from "throwing a party" into a controlled production line: one definable objective → an event type chosen for the audience → an approved brief and budget → disciplined invitations → on-site execution → lead hand-off within 24 hours → a 72-hour review that feeds the next event. It deliberately does **not** cover:
>
> - The overall pre-launch cadence these events hang on — back-scheduling, stage gates, the weekly meeting → `presale-marketing-sop`
> - Scripting the event's content or filming it for social media → `property-media-creator`
> - Show-area and marketing-material design → `marketing-materials-sop`
> - Launch-day execution — selection order, number calling, the sales-control board → `sales-opening-sop`
> - Competitor scouting and market intelligence → `competitive-intel-sop`
> - Paid-media budgets and channel attribution → the `media-lead-growth` module

> **A note for English readers.** The mechanics below come from the Chinese new-home sales office and are kept and explained inline. The **sales office** (案场) is the on-site sales center; the **show area** (示范区) is the landscaped demonstration zone with furnished model rooms; the **sand table** (沙盘) is the scale model of the project that anchors the standard tour. **Customer building** (蓄客) is the pre-launch accumulation of prospective buyers — most events in this playbook exist to feed that pipeline. **Lead capture** (留电) means collecting a customer's phone number with explicit consent; it is the conversion currency of a pre-launch event, and "a full house but no captured leads" is the textbook failed event. **Circle marketing** (圈层) is invite-only eventing aimed at one specific professional or social circle — owners' committees, the parent groups of a school catchment, chambers of commerce — rather than the general public. A **corporate group-buy pitch** (单位团购推介) is a presentation staged for a single employer or institution whose employees are offered negotiated terms. **Registration** (认筹) is the refundable-deposit stage that precedes subscription; it is lawful only after the **pre-sale permit** (预售证) — the government license without which no sales money may be collected — which is why the money red line below is absolute. **Lead grading** (判客) is the A/B/C classification of prospects; this playbook hands leads to `sales-lead-grading` instead of re-inventing it. **Resident referral** (老带新) is existing customers referring new buyers for a published reward. The **property consultant** (置业顾问) is the on-site salesperson. Every registration entry point carries a unique **source code** (来源码) so each lead can be attributed to its channel. Placeholders in `{{}}` are injected by the project's `brand.yaml` via `render.py`; every headcount, fee, and hour below is a placeholder on purpose.

> **The red lines, up front.** Everything below runs inside these five constraints; where an event tactic conflicts with a red line, redesign or cancel the event — the red line wins (the full one-vote-veto table is Part 8):
> 1. **No money before the permit.** Until the pre-sale permit is issued, no event may collect registration deposits, subscription deposits, earnest money, membership fees, or entry fees — all of which count as disguised lock-in payments. A free event and a booking are not a fee.
> 2. **Advertising law over everything.** No superlatives; no promises of appreciation, school places, or investment returns; no prices or discounts that have not been filed and published. Posters, slides, stage announcements, and self-media posts are covered equally.
> 3. **Personal-data discipline.** Lists are collected only with the customer's consent, used only inside the project's authorized system, and never bought, swapped, or leaked. Sign-in phone numbers serve this event's follow-up only.
> 4. **No borrowed identities.** Never stage an event in the name of a government body, school, bank, or media outlet; guests and partners are labeled truthfully.
> 5. **Equal treatment.** Every participant gets the same information and the same opportunities; privately disclosing unpublished policies or prices to selected individuals is itself the violation.

---

## Part 1 — Defining the event objective

### 1.1 One primary goal per event

Every event carries **exactly one primary goal**, plus at most two auxiliary goals. An event without a named goal does not enter the schedule.

| Project stage | Best-matching primary goal |
|---|---|
| Warm-up / image launch | Reach |
| Acquisition / circle breakthrough | Lead capture / visits |
| Registration pre-heat / show-area opening | Visits / registrations |
| Resident referral / appreciation | Referrals / visits |
| Brand linkage / cross-industry | Reach / lead capture |

**Failure warnings:**

- ❌ "Throwing a lively event" — a full house with no captured leads and no bookings equals zero conversion.
- ❌ A primary goal as vague as "raise brand awareness" — it cannot be read back, assessed, or optimized.

### 1.2 The success criterion

After the event, success is judged on one question only: did the primary metric reach its threshold? Auxiliary metrics are diagnostic, not decisive.

```
Success formula:
Primary metric actual ≥ target × 80%  → pass; the format is replicable
Primary metric actual ≥ target × 100% → excellent; worth more resources next round
Primary metric actual < target × 50%  → deviation too large; run a deep review, not a bigger budget
```

The primary metric must be readable from real records — registrations, sign-ins, captured leads, visits, or the follow-up ledger. A goal that cannot be read back gets rewritten. (The full goal table — each goal with its primary metric, auxiliary metrics, and the metric that must never stand alone, such as sign-in counts standing in for captured leads or gift counts standing in for conversion — lives in this skill's `SKILL.md`.)

---

## Part 2 — Choosing the event type

### 2.1 The selection decision tree

```
Who is the audience?
├── New customers (never visited the sales office) → targeted invitation or open registration
│   ├── Limited budget → small salon / cross-industry co-event (≤30 people)
│   └── Ample budget → show-area opening / large theme event (50-200 people)
├── Existing customers (visited / registered / bought) → targeted invitation
│   ├── Bought but never referred anyone → resident-referral benefits event
│   └── Still deciding → product experience + policy briefing
└── Not sure → filter A/B-grade customers from the `sales-lead-grading` ledger first
```

### 2.2 The type matrix

| Type | Scale | Budget | Primary goal | Best stage |
|---|---|---|---|---|
| Small circle salon | {{15-30}} people | {{low}} | Lead capture / visits | Mid-to-late acquisition |
| Corporate group-buy pitch | {{20-50}} people | {{medium}} | Visits / registrations | Acquisition sprint |
| Cross-industry pop-up | {{variable}} | {{low to medium}} | Reach / lead capture | Any stage |
| Show-area opening | {{50-200}} | {{medium-high}} | Reach / visits | When the display surface opens |
| Owner appreciation | {{30-80}} | {{medium}} | Referrals / visits | After delivery or registration |
| Holiday warm-up | {{variable}} | {{low}} | Lead capture / visits | Early display phase |

**Selection discipline:**

1. Choose the audience before the format — never dream up an event first and then hunt for people to fill it.
2. No more than two event types combined per period.
3. At least {{7-14}} days between events of the same type — leave room for first touch and follow-up to work.

---

## Part 3 — The event brief and the plan

### 3.1 One-page brief, mandatory fields

Every event starts with a brief filled in by the planner and locked once the marketing lead approves it:

```text
Event name: [one line]
Project / batch: [project name]
Primary goal: [reach / lead capture / visits / registrations / referrals / brand experience]
Target value: [a number]
Target audience: [source / profile]
Registration cap: [N]
Time: [month/day, time window]
Venue: [location]
Budget cap: [amount, contingency included]
Core theme / slogan: [one sentence]
Registration entry + consented copy: [link/form, compliance terms noted]
Promotion channels: [source code for every entry]
Lead owner: [name + role]
On-site reception capacity: [max concurrent attendees]
Vendors (if any): [company + contact]
Risk-plan summary: [top three]
Success criterion: [quantified]
```

### 3.2 Six mandatory plan sections

| # | Section | Deliverable |
|---|---|---|
| 1 | Background & goal | Why this event; what outcome counts as success |
| 2 | Run sheet | Hour-by-hour (or half-hour) schedule |
| 3 | Staffing | Who does what; the escalation chain |
| 4 | Flow & hand-off design | Sign-in → experience → consultation → lead-capture path |
| 5 | Budget | Line items + contingency + approval chain |
| 6 | Risk table | At minimum: weather / safety / complaints / over-capacity |

**Failure warnings:**

- ❌ A run sheet with no hand-off design — the event happened, the leads never got caught.
- ❌ A budget with no risk table — you will be arguing about whether to stop *while* it is going wrong.

---

## Part 4 — Invitations and registration

### 4.1 Invitation tiers

| Tier | Channel | Audience | Notes |
|---|---|---|---|
| A — targeted | Phone / in person | A-grade customers (high intent) | Notify {{3}} days ahead; describe the event, never promise sales terms |
| B — targeted | SMS / private WeChat message | B-grade customers (medium intent) | One unified template; registration link + source code attached |
| C — open | Online poster / self-media | The general audience | Lead with consent and privacy; no unapproved price information |

### 4.2 Registration form fields

| Field | Required | Notes |
|---|---|---|
| Name | Yes | Minimum necessary information |
| Phone | Yes | Must carry the consent statement |
| Source channel | Auto | Parsed from the source code |
| Party size | No | Family members attending |
| Interest focus | No | Buying needs the customer volunteers |
| OK to call | Yes | For the follow-up contact |

**Information discipline:** collect nothing beyond the form; no "while I have you" probing. Needs questioning has its own home — the seven-dimension tree of `sales-reception-sop` and the grading interview of `sales-lead-grading`.

---

## Part 5 — Run of show and on-site control

### 5.1 Standard flow ({{90}}-minute salon version)

| Window | Segment | Owner | Notes |
|---|---|---|---|
| {{0-10}} | Sign-in + QR lead capture | Sign-in desk | Watch seating capacity in real time |
| {{10-15}} | Welcome + introductions | Host / consultant | Unified wording; no sales terms |
| {{15-40}} | Theme talk (value / planning / product) | Guest / planner | Slides pass advertising-law review |
| {{40-65}} | Experience & interaction (sand table / model rooms / tea break) | All consultants | Natural conversation; record needs |
| {{65-80}} | Q&A corner + bookings / materials | Consultation area | High-intent guests led aside individually |
| {{80-90}} | Farewell + thanks | Host | Preview the next step; confirm first-touch time |

### 5.2 Adjusting for scale

- **Over 50 people:** split into sessions (morning / afternoon), each capped at reception capacity.
- **Corporate group-buy:** lengthen the one-on-one time with decision-makers; shorten the collective pitch.
- **Appreciation / referral events:** less formal pitching; more relationship maintenance, with the referral rules published openly.

### 5.3 On-site control points

1. **Capacity warning:** when sign-ins pass {{90%}} of the planned number, start deflection measures — split the room, stagger the tours.
2. **Wording freeze:** on event day, nobody adds, alters, or verbally promises any price, discount, or benefit that is not in the approved version.
3. **Issue cards:** consultants log recurring objections on the spot; the cards feed the script library after the event.
4. **Photos & filming:** any shot that includes a customer's face needs on-the-spot consent for its stated use.

---

## Part 6 — Lead hand-off and first touch

### 6.1 The golden timeline, event floor to phone

| When | Requirement |
|---|---|
| During the event | Note real needs for high-intent customers (without eating their whole visit) |
| {{24h}} | First call; reference the event content and the actual interaction |
| {{48h}} | First grading pass (per `sales-lead-grading`) |
| {{72h}} | Into the weekly report and the funnel data |
| {{1 week}} | Next action decided by grade |

### 6.2 First-touch script structure

```
Sentence 1: Thank you for joining {{event name}} — this is {{name}} from {{project}}.
Sentence 2: At {{segment}} you mentioned / asked about {{the customer's concern}}...
Sentence 3: I have put together {{related material}} and will send it via {{channel}} shortly.
Sentence 4: If convenient, come see the actual {{product}} at the sales office {{time window}} this week.
```

**Script discipline:**

- The first touch must cite a real interaction from the event — that is the proof it is not a mass blast.
- Do not push into price arithmetic or closing pressure; that is a later scene (`sales-closing-sop`).
- If the customer says "not now," mark the lead "paused" and stop calling.

### 6.3 Event leads carry their own tag

Every lead from the event enters the ledger tagged `event-{{event-abbr}}`, sitting alongside the telemarketing, street-outreach, and resident-referral sources. The weekly report carries an event funnel row of its own.

---

## Part 7 — Review and the second iteration

### 7.1 Review cadence

| When | Content |
|---|---|
| Within {{48h}} | Basic numbers: attendance rate, lead-capture rate, booking rate, cost |
| Within {{72h}} | Lead quality: grade distribution, first-touch completion, validity sampling |
| Within {{1 week}} | Full process: goal setting, type selection, run of show, hand-off, competitor reaction |

### 7.2 Five questions every review must answer

1. Did the primary metric hit? By how much did it miss?
2. Which link leaked? (registration → attendance / attendance → captured leads / captured leads → bookings)
3. Which action earned the most? Which earned nothing?
4. Did a competitor counter-program the same window?
5. Next time, what do we keep, stop, and change — at most three things?

### 7.3 Precipitating the lesson

Every valid review deposits at least one reusable experience:

| Category | Example |
|---|---|
| A good topic | "A macro view of asset allocation" captured leads at {{X}}% above "floor-plan walkthrough" |
| A bad link | The sign-in queue overran and people left — split sign-in into two waves next time |
| Script improvement | First touches that cited the customer's own question converted better |
| Vendor rating | Build quality, responsiveness, quote reasonableness |
| Competitor move | Did they run something in the same window we did? |

---

## Part 8 — Compliance red lines (one-vote veto)

| Category | Red line | Notes |
|---|---|---|
| Money | Before the pre-sale permit is issued, no event may collect registration deposits, subscription deposits, earnest money, membership fees, or entry fees — disguised lock-in payments of any kind | A free event and a booking are not a fee |
| Advertising law | No superlatives; no promises of appreciation, school places, or investment returns; no unfiled, unpublished prices or discounts | Posters, slides, stage scripts, and self-media are all covered |
| Personal data | Lists collected only with consent; used only inside the project's authorized system; never bought, swapped, or leaked | Phone numbers from the sign-in sheet serve this event's follow-up only |
| Identity | No events staged in the name of government bodies, schools, banks, or media; guests and partners labeled truthfully | A borrowed identity is a compliance incident waiting to happen |
| Fairness | All participants receive equal information and opportunity; no private disclosure of unpublished policies or prices to individuals | The verbal side-deal is itself the violation |

---

## Appendix: The event execution checklist

```text
[ ] Brief filled and approved
[ ] Goal and success criterion can be read back
[ ] Registration entry, source codes, and consent copy ready
[ ] Budget approved (contingency included)
[ ] Staffing sheet and contingency plan issued to every person
[ ] Flow and hand-off zones confirmed
[ ] All promotional material passed advertising-law review
[ ] Vendor contracts / confirmations archived
[ ] On-site forms / equipment / fallback plan in place
[ ] All-staff wording briefing done (if sales policy is involved)
[ ] Same-day data reconciliation executed
[ ] First touch started within 24 hours
[ ] Review sheet submitted within 72 hours
```
