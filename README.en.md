# house-skills-kit 🏠

**Agent Skills for the Chinese real-estate industry — organized by role, usable one skill at a time.**

English | [中文](README.md)

This repository packages the day-to-day knowledge of Chinese real-estate practitioners into installable AI Skills: standardized `SKILL.md` instruction sets plus dependency-free Python tooling for the calculations that practitioners actually run (mortgage, property tax, provident-fund limits, floor-area efficiency, commission, rental yield, and more).

> 🇨🇳 The content is Chinese-first by design — it encodes how business is actually done in the Chinese market (35-city policy rule library, `认房不认贷` first-home determination, `公积金` loans, `维修基金`, etc.). The skill format is plain `SKILL.md`, so it drops into Claude Code, Hermes, Codex, OpenClaw, or any agent that reads Markdown-based skills.

> **First time here? Read [docs/QUICKSTART.md](docs/QUICKSTART.md)** (Chinese) — 5-minute setup for three runtimes (Claude Code project/user level, Codex via `AGENTS.md` routing, or paste-in-a-chat), three real walk-throughs (a resale agent matching a buyer, a planner building a competitor report, a first-home buyer deciding), plus the usage discipline and the five most common mistakes.

## Why this exists

Searching GitHub, ClawHub, and the major AI app marketplaces for AI skills built for Chinese real estate turns up essentially nothing — despite the industry transacting on the order of ten trillion RMB a year. So this is an attempt at the first, and hopefully most practical, Chinese real-estate AI skill library: business knowledge from the field, turned into skills an agent can actually execute.

**The difference between this and a prompt dump:** every module here (lead grading rules, commission policy, sales scripts, handover inspection checklists, city tax brackets) comes from first-line practice and corporate-standardized workflows, not from an engineer imagining what the domain looks like. Engineers know AI; practitioners know real estate.

## What's inside

### 🧮 calc-toolkit — shared calculation toolset (all roles)

Command-line tools covering the core calculation scenarios of a property transaction. **Pure Python standard library — no installation, no dependencies, Python 3.8+.**

| # | Tool | Command | What it does |
|---|---|---|---|
| 7-1 | Mortgage payment | `mortgage.py` | Commercial / provident-fund / combined loans × equal-installment or equal-principal; rates resolved per city |
| 7-2 | Resale total cost | `tax.py` | Deed tax, VAT, income tax + agent/appraisal/guarantee fees; buyer and seller split |
| 7-3 | Early repayment | `prepay.py` | Shorten-term vs reduce-payment comparison, penalty and minimum-amount warnings |
| 7-5 | Affordability | `capacity.py` | Income and debt → max loan → max price, dual bank-style ratios, bottleneck diagnosis |
| 7-6 | New-home cost | `newhome.py` | Deed tax, maintenance fund (by city × property type), first-year property fee, registration |
| 6 | First/second-home status | `status.py` | Three independent tests (commercial loan / provident fund / deed tax), sell-one-buy-one chaining |
| 7-15 | Floor premium check | `floor.py` | Floor correction × stacked discounts — detects "raise-then-discount" |
| 7-16 | Provident-fund limit | `fund.py` | Minimum of four caps: ceiling / price ratio / repayment ability / balance × deposit-months; multi-child and green-building uplifts |
| 7-17 | Commission calculator | `commission.py` | Resale commission split, channel tiered dual-algorithm reconciliation, rebates, team splits |
| 7-18 | Efficiency ratio | `efficiency.py` | Gross ↔ net ↔ shared ↔ usable area chain; unit-price conversion both ways |
| 7-19 | Rental yield | `rent.py` | Price-to-rent, gross/net yield, payback years, five reference bands, target back-solving |

**35-city rule library** (tier-1 + strong tier-2 + provincial capitals incl. Kunming) with a **four-layer rule engine**:

```
national default → city (e.g. Kunming high-rise maintenance fund 90 CNY/㎡) → district → my-own template
```

- Every number is traceable: output carries its parameter source; rule layers cite the document/number (e.g. "2024 deed-tax announcement No.16: 140㎡ threshold")
- Policy data is separated from code: policy changes mean editing `rules/cities.yaml`, not the tools
- Any parameter can be overridden inline: `--set dti=0.55`

### 🏠 Buyer-side skill (individual home buyers)

| Skill | Content | For |
|---|---|---|
| [buyer-first-home-advisor](skills/buyer-first-home-advisor/) | Seven-question needs clarification → three-line budget (comfort / ceiling / extreme) → eligibility self-check → district five-factor screen + weighted 100-point project scorecard → new-home "five checks" + 15-point resale inspection → negotiation leverage + ten contract clauses → loan options and early repayment → handover and taxes → eight common traps → three-sentence decision summary | First-time buyers, families advising them, agents running buyer-side advisory |

> The buyer-side skill ships a full English playbook ([playbook.en.md](skills/buyer-first-home-advisor/playbook.en.md)) alongside the Chinese `playbook.md` — same ten Parts and the same verified commands, rewritten for English readers rather than translated line-by-line.

### 🏗 Developer advisory line (decision layer for developers)

| Skill | What it covers |
|---|---|
| [developer-sales-advisor](skills/developer-sales-advisor/) | 12 must-have data points and a five-dimension health check (volume / price / demand / competition / team) on one page, three verdicts (take it / fix then take it / walk away), price-and-incentive architecture with a three-layer discount structure (public discount anchors the price, private discount converts, in-kind swaps protect the price list), channel mix and cost-per-lead analysis with four fraud controls, five symptom-based prescriptions for stalled absorption (each with thresholds, review window and stop-loss), 5-3-2 budget allocation, and developer-facing weekly reports with three-tier recommendations and red lines |
| [project-feasibility-advisor](skills/project-feasibility-advisor/) | Pre-acquisition feasibility for developers: three go/no-go metrics (net margin, dual-scope IRR, land-to-revenue ratio), three positioning questions with mix constraints, six cost blocks and the nine items most often omitted, three-source price anchoring with absorption-year back-solving, sensitivity table plus a decision-threshold matrix, the eight-chapter feasibility report structure with six inflation techniques to watch for, and four city-entry indicators (`feasibility.py` gives breakeven price and sensitivity) |

> The advisory line handles judgment and trade-offs only; floor execution lives in the sales-floor line below, and every calculation runs through [calc-toolkit](skills/calc-toolkit/).

### 🔑 Resale brokerage line (brokerages and second-hand stores)

| Skill | Content |
|---|---|
| [broker-listing-sop](skills/broker-listing-sop/) | Six sourcing channels and a three-filter test for half-hearted listings, seller-motivation questions, four-step price-expectation calibration (market / cost / time / cost of overpricing), three-tier price recommendation, three mandate types with seven mandatory clauses (exclusivity always comes with consideration), a 12-item on-site verification checklist plus photo standards and the listing record, four-tier maintenance with 30/60/90-day triggers, and broker-jumping signals with the four-piece evidence chain |
| [broker-client-deal-sop](skills/broker-client-deal-sop/) | Seven-question needs clarification with four commonly missed down-payment items, eligibility and loan pre-assessment (assess, never promise), three-dimension matching score (hard constraints / soft preferences / risk deductions — every recommendation states its trade-off), three-property showing structure with either-or closing questions, two-sided negotiation (buyer motives vs seller reasons to hold price) with a concession ladder, seven-step transaction flow through to the five handover items, a nine-category risk checklist, and commission scope with broker-jumping responses |
| [broker-lease-sop](skills/broker-lease-sop/) | Leasing operations end to end for agencies: six-item mandate verification with three mandate types and seven mandate clauses, three-source rent pricing with listing-to-closing spread and vacancy arithmetic, the lawful limits of tenant screening plus the 3x income rule and four fraud patterns, ten mandatory lease clauses with deposit and move-in cash structure (commission via `commission.py --scene lease`), five-item handover pack, three-tier repair response, four-step move-out, and four-step arrears handling with four high-risk scenarios |

> This line is written from the practitioner's side (two-sided negotiation, title verification, truthful-listing compliance); buyer-side decision flow lives in [buyer-first-home-advisor](skills/buyer-first-home-advisor/).

### 🏠 Owner-side skills (property holders)

| Skill | What it covers |
|---|---|
| [owner-sell-home-advisor](skills/owner-sell-home-advisor/) | Seller-side decisions end to end: whether and when to sell plus the replacement-sequencing trade-off, four-step pricing (three-source anchors, **net-proceeds back-calculation**, the real cost of overpricing, a de-escalation rhythm), viewability work, six-dimension agent comparison with seven mandate clauses to verify, five questions before accepting an offer with deposit-penalty maths, the full transaction flow with five recurring dispute types and their prevention, and special cases (inheritance, co-ownership, divorce division, mortgage, seizure, school-place occupancy, tenanted sale) |
| [owner-rental-advisor](skills/owner-rental-advisor/) | Landlord-side decisions end to end: rent / sell / hold comparison with gross and net yield plus the break-even appreciation line, rent pricing with vacancy arithmetic, property preparation and compliance red lines (no partition subletting, no change of use), the lawful limits of tenant screening with ten mandatory lease clauses, performance management (repair liability, four-step move-out inspection, four-step arrears handling, entry rights), self-managing vs agency management, and special cases (shared rentals, short stays, school places, subletting) |
| [commercial-property-advisor](skills/commercial-property-advisor/) | Commercial property (shop / office / apartment) investment: the six ways commercial differs from residential, shop location grading with five hardware must-haves and a three-visit footfall check, office three-checks and apartment four-traps, income-approach valuation (NOI / cap rate) with implied-cap reverse lookup for negotiation, ten lease clauses plus four tenant-quality questions, buy thresholds and exit variables, and seven high-risk traps (guaranteed-return schemes, partitioned-title shops, high-cap bait, anchor-tenant dependency, planning hype, commercial-to-residential packaging, transfer taxes). Comes with `commercial.py` (NOI / valuation / implied cap / holding IRR) |

### 🤝 Transaction & handover line (after the deal is signed)

| Skill | What it covers |
|---|---|
| [resale-transaction-sop](skills/resale-transaction-sop/) | Resale transaction end to end as 12 nodes with a responsibility matrix (seller / buyer / agency / bank / registry): six-point title check (ownership, mortgage, seizure and restrictions, co-owners, tenancy, resale restrictions), the three kinds of "money down" and deposit penalty maths, twelve mandatory contract clauses including the three-way branch when the loan is not approved, online filing and escrow, the five reasons loans fail, buyer/seller tax split reported separately, mortgage release and the three redemption routes, six handover steps with a retained-final-payment clause, and seven failure scenes (seizure, missing co-owner signature, sitting tenant, un-migrated household registration, area error, seller walk-away, loan rejection). Uses `tax.py` `deposit.py` `loanterm.py` `status.py` `area_error.py` |
| [handover-inspection-advisor](skills/handover-inspection-advisor/) | Handover inspection: three ground rules (inspect before signing, written record, tracked rectification), pre-visit documents and a sub-200-CNY tool list, six common-area checks first, eight in-unit systems measured (water and drainage, electrical, waterproofing with a 24-48h ponding test, window and door airtightness, hollow plaster, ceiling height and room widths, flues and ventilation, fittings), the 3% area-error line and how gifted space differs, a seven-column defect-list template with a three-level escalation ladder, and 90-day warranty claim mechanics (time, written record, attribution). Uses `area_error.py` `efficiency.py` `newhome.py` |

### 🏢 Sales-floor line (new-home sales teams)

| Skill | Content |
|---|---|
| [sales-talk-library](skills/sales-talk-library/) | 24 script blocks across location / amenities / floor plan / competitors / brand, each with standard wording, segment variants, and failure warnings |
| [sales-objection-handling](skills/sales-objection-handling/) | Four high-frequency objections ("too expensive / let me look around / fear of unfinished project / will it get cheaper") with branching responses and banned phrases |
| [sales-closing-sop](skills/sales-closing-sop/) | Price calculation → concession ladder → buying-signal reading → five-level closing → contract hand-off |
| [sales-reception-sop](skills/sales-reception-sop/) | First-visit walkthrough + seven-dimension needs questioning tree + customer-profile playback |
| [sales-lead-grading](skills/sales-lead-grading/) | ABC lead grading on four dimensions, registration discipline, graded follow-up cadence, lost-lead recovery, re-grading and ownership arbitration |
| [sales-mortgage-sop](skills/sales-mortgage-sop/) | Loan-policy consistency, pre-qualification triage, six high-frequency problem paths (bank statements / credit / down-payment gap / source of funds / income type / provident fund) |
| [sales-opening-sop](skills/sales-opening-sop/) | Pre-launch customer triage, deposit-to-subscription conversion, seven-step launch-day flow, five contingency plans |
| [presale-marketing-sop](skills/presale-marketing-sop/) | Four-stage pre-sale rhythm, warm-up / customer-acquisition / circle-marketing action library, funnel and cost-efficiency review |
| [competitive-intel-sop](skills/competitive-intel-sop/) | Competitor A/B/C grading, six-module on-site collection checklist, 100-point scoring, weekly supply/absorption/price monitoring |
| [activity-organization-sop](skills/activity-organization-sop/) | Single-event objective setting, event-type matrix, one-page brief, budget approval, execution checklist, 72-hour review |
| [marketing-materials-sop](skills/marketing-materials-sop/) | Material task classification, design brief, compliance review, four-layer show-area inspection, version management |
| [engineering-progress-broadcast-sop](skills/engineering-progress-broadcast-sop/) | Construction-data collection, milestone mapping, quality/craft messaging, delay communication, escalation |
| [pricing-incentive-release-sop](skills/pricing-incentive-release-sop/) | Price-fact verification, inventory/customer segmentation, discount ladder, approval and change control, ledger review |
| [channel-collaboration-sop](skills/channel-collaboration-sop/) | Channel onboarding tiers, policy training, registration and duplicate checks, visit hand-off, lead arbitration, commission reconciliation |
| [channel-management-advisor](skills/channel-management-advisor/) | Decision layer for channel/distribution management: visit-structure back-solving for channel mix, dependency red lines, four-step commission pricing with **dual-algorithm tier maths** (whole-amount jump vs progressive brackets, both computed by the tool), fast-commission and cash-bonus toolbox with cost-efficiency ceilings, A/B/C tiering with eight mandatory contract clauses, three-stage attribution and dispute arbitration, six-metric channel diagnostics with four health profiles, broker-jumping signals and penalty ladder, and monthly channel reviews plus annual framework negotiation |
| [property-media-creator](skills/property-media-creator/) | End-to-end content engine for real-estate creators: three-circle positioning with five persona types, four-source topic bank (client questions / search suggestions / comments / site visits) with topic cards, eight hooks for the first three seconds plus format-specific scripts (10s news flash, 15s deep dive, walkthrough, policy), camera and subtitle standards (zero typos, keywords in the upper third, banned-word list), cover design with A/B, five platform red lines with shadow-ban diagnosis, comment and DM conversion in six sentences, four-metric review with stop-loss rules, and four monetisation paths with disclosure duties |
| [customer-advocacy-referral-sop](skills/customer-advocacy-referral-sop/) | Service-feedback tiers, testimonial authorization, referral triggers, lead registration, benefit fulfillment, complaint isolation |
| [launch-integrated-campaign-sop](skills/launch-integrated-campaign-sop/) | Launch-campaign brief, nine-cell coordination, milestone back-planning, asset package, full-staff rehearsal, post-launch review |

> `sales-reception-sop` ships a full English playbook ([reception-playbook.en.md](skills/sales-reception-sop/reception-playbook.en.md)) alongside the Chinese `reception-playbook.md` — same six Parts and the same mechanics, rewritten for English readers rather than translated line-by-line; China-specific sales-office mechanics (rotation, visit-source attribution, the sales-control board, the sand-table) are explained inline, and internal line codes are replaced by actual skill names.

> `sales-talk-library` ships a full English playbook ([domains.en.md](skills/sales-talk-library/domains.en.md)) alongside the Chinese `domains.md` — same five domains and 24 script blocks (location / amenities / floor plan / competitors / brand), each with its standard script, segment variants, and failure warnings; the six compliance red lines (school places, planning citations, data honesty, no competitor bashing, no threat-based closing, no guarantees) are moved up front, and China-specific mechanics (the sand table, annual school-catchment announcements, gift area vs shared area, the existing/under-construction/planned three-state discipline) are explained inline. Verified `calc-toolkit` commands (`efficiency.py` usable-area chain and dual-project comparison, `spacing.py` winter-solstice shading check) are included with real outputs.

> `sales-objection-handling` ships a full English playbook ([objections.en.md](skills/sales-objection-handling/objections.en.md)) alongside the Chinese `objections.md` — the same four primary objections ("too expensive" / "let me think about it" / delivery-risk fear / "will prices drop") each with its worry-branch table, response scripts, banned-wording list, and segment variants, plus the six-row second-layer objection index and an AI-sparring practice mode; the five red lines (no threat-based pressure, no false guarantees, verifiable data, no competitor bashing, no debt-minimising framing) are moved up front, and China-specific mechanics (the presale escrow supervision account, unit-by-unit filed pricing with approval-controlled discounts, the subscription form, the sales-control board, the second-visit economy) are explained inline. Verified `calc-toolkit` commands (`mortgage.py` payment-health arithmetic, `rent.py` gross/net yield against benchmark lines, `holding.py` full annual holding cost) are included with real outputs.

> `sales-closing-sop` ships a full English playbook ([closing-playbook.en.md](skills/sales-closing-sop/closing-playbook.en.md)) alongside the Chinese `closing-playbook.md` — the same six Parts (pricing-sheet action chain / concession ladder with the approval chain / eight buying signals / five levels of closing scripts / completion actions and regret prevention / team-assisted closing with the red-face–white-face pairing and the manager endgame), each Part keeping the mechanic → script → failure-warning structure; the five red lines (every discount genuinely approvable, scarcity backed by the sales-control board, no threats or family wedge, no debt softening, deposit terms stated honestly) are moved up front, and China-specific mechanics (unit-by-unit filed pricing with approval-controlled discounts, the sales-control board, the subscription form, the Civil Code deposit penalty and the 定金/订金 distinction, the anti-price-shopping sheet discipline, the second-visit economy) are explained inline. Verified `calc-toolkit` commands (`newhome.py` full first-purchase cost sheet with city tiers, `mortgage.py` dual repayment structures, `deposit.py` deposit-penalty arithmetic) are included with real outputs.

> `sales-lead-grading` ships a full English playbook ([lead-playbook.en.md](skills/sales-lead-grading/lead-playbook.en.md)) alongside the Chinese `lead-playbook.md` — the same five Parts plus the weekly quality self-check (ABC grading on four dimensions / mandatory registration fields and verbatim-recording rules / graded follow-up cadence with three content templates / lost-lead determination with three recovery layers / re-grading rules and ownership arbitration), each Part keeping the rule → action → example → failure-warning structure; the four red lines (customer data in the authorized system only, follow-up records must be real, no appearance-based grading, ownership never rewritten privately) are moved up front, and China-specific mechanics (lead grading itself, the "no record = didn't happen" ledger, WeChat and Moments as the follow-up backbone, channel pre-registration numbers and the resident-referral / customer-referral sources, the sales-control board, the second-visit economy, school-catchment policy flips, PIPL data discipline) are explained inline.

> `sales-mortgage-sop` ships a full English playbook ([mortgage-playbook.en.md](skills/sales-mortgage-sop/mortgage-playbook.en.md)) alongside the Chinese `mortgage-playbook.md` — the same five Parts plus the customer-FAQ appendix (one loan story: three channels and the three-sentence opener / pre-qualification triage with the four basics / the six high-frequency problem paths: insufficient bank statements, credit-report blemishes, the down-payment gap, the source-of-funds question, non-standard income, and the provident fund / mortgage-team handoff and progress-node cadence with the rejection fallback ladder / the five-category red-line table), each Part keeping the path → script → failure-warning structure; the five red lines (no promises, no fabrication, no banned funding, no quoted-from-memory numbers, no concealment) are moved up front, and China-specific mechanics (the Housing Provident Fund, the PBOC credit report and the 连三累六 severity shorthand, the mortgage officer and the cooperating banks' resident desk with their free pre-qualification, the combination loan, face-to-face signing, the banned down-payment funding channels, the credit-repair scam landscape) are explained inline. Verified `calc-toolkit` commands (`capacity.py` the bank's dual-line affordability screening, `fund.py` the provident quota as the minimum of four limits, `mortgage.py` combination-loan dual repayment structures, `loanterm.py` the three-line term computation) are included with real outputs.

> `sales-opening-sop` ships a full English playbook ([opening-playbook.en.md](skills/sales-opening-sop/opening-playbook.en.md)) alongside the Chinese `opening-playbook.md` — the same six Parts plus the launch-day timeline appendix (pre-launch preparation: four-tier customer triage, the intention map with its four uses, the discount approval chain and on-floor dispatch rules, the venue checklist / registration-to-subscription conversion in three steps / the seven-step launch-day selection flow with sales control at its heart: three roles, status-before-paperwork, hourly board backups / the five published rule elements and the one-voice table / eight floor roles and the five contingencies / post-launch tiered follow-up, remaining-inventory work, and the review meeting), each Part keeping the rule → action → script → failure-warning structure; the five red lines (one source of truth, published order is sacred with queue-jumping a one-vote veto, no manufactured heat, money follows the published terms, the board over the mouth) are moved up front, and China-specific mechanics (registration 认筹 and the refundable registration deposit, subscription 认购 and online contract filing 网签, the sales-control board 销控板, number calling 叫号, the notarized lottery draw 公证摇号, unit-by-unit filed pricing 一房一价 and the displayed pre-sale permit, forfeiture 弃选, the property consultant 置业顾问) are explained inline. A pure process piece: like the Chinese edition it carries no `calc-toolkit` commands — pricing arithmetic routes to `sales-closing-sop`, loan triage to `sales-mortgage-sop`, channel verification to `channel-collaboration-sop`.

> `presale-marketing-sop` ships a full English playbook ([presale-playbook.en.md](skills/presale-marketing-sop/presale-playbook.en.md)) alongside the Chinese `presale-playbook.md` — the same eight Parts plus the master-schedule appendix (back-scheduling from launch day with stage gates and the weekly meeting / warm-up: display-area opening and image launch / acquisition: the telemarketing–outreach–flyering–alliance–referral action library with same-day data entry, 24-hour first touch, and 3-day grading / circle marketing: the circle map, event selection, and one archive per event / registration pre-heat: permit-first preconditions, the pre-heat action list, and the {{7}}-day frozen-snapshot handoff to launch execution / self-media strategy: persona, topic pool, first-month calendar, and the lead-handling loop / the four-tier funnel with the cost-efficiency table and the 30-minute weekly review / the four-category red-line table), each Part keeping the rule → action → standard → failure-warning structure; the four red lines (no money before the permit, advertising law over everything, personal-data discipline, one pricing voice) are moved up front, and China-specific mechanics (customer building 蓄客, lead capture 留电, the pre-sale permit 预售证, registration 认筹, telemarketing 电开, flyering 派单, field outreach 外拓, cross-industry alliances 异业联盟, resident referral 老带新, circle marketing 圈层, project self-media accounts 项目号) are explained inline. A pure process piece: like the Chinese edition it carries no `calc-toolkit` commands — pricing and closing route to `sales-closing-sop`, launch-day execution to `sales-opening-sop`, paid-media budgets to the `media-lead-growth` module.

> `competitive-intel-sop` ships a full English playbook ([competitive-playbook.en.md](skills/competitive-intel-sop/competitive-playbook.en.md)) alongside the Chinese `competitive-playbook.md` — the same eight Parts plus the quick-answer appendix (the nature and cadence of scouting with its three working beliefs / pre-visit preparation with the A/B/C roster and the two-person kit / the six-module on-site collection checklist: location & value proposition, display surface, sales strength, price & discounts, sales control & absorption, service & detail, with the 30-minute write-up rule / the 100-point scorecard with weights, scoring discipline, and the fixed "if I were their project director" prediction row / the weekly four-indicator market watch with the three-source cross and the monthly land-policy-customer additions / the six-section monthly report template / intelligence routing to the owning skill and the five-surface counter-scouting discipline / the six one-vote-veto red lines), each Part keeping the rule → action → standard → failure-warning structure; the six red lines (no impersonation, no trade-secret theft, no competitor defamation, no data fabrication, personal-data compliance, report confidentiality) are moved up front, and China-specific mechanics (competitor scouting 踩盘 itself, the sales office 案场, the show area 示范区, the sand table 沙盘, the sales-control board 销控板, online contract filing 网签, work-offset units 工抵房, unit-by-unit filed pricing 一房一价, resident referral 老带新, the property consultant 置业顾问, floor price per buildable square meter 楼面价) are explained inline. A pure process piece: like the Chinese edition it carries no `calc-toolkit` commands — comparison scripts route to the competitor domain of `sales-talk-library`, pricing decisions to `pricing-incentive-release-sop`.

> `activity-organization-sop` ships a full English playbook ([activity-playbook.en.md](skills/activity-organization-sop/activity-playbook.en.md)) alongside the Chinese `activity-playbook.md` — the same eight Parts plus the execution checklist appendix (objective definition: one primary goal per event with the 80% / 100% / 50% success formula / type selection: the audience-first decision tree and the six-type matrix / the one-page brief with its mandatory fields and the six mandatory plan sections / A-B-C invitation tiers with the minimum-necessary registration form / the 90-minute run of show with scale adjustments and four on-site control points / the 24-48-72 hour golden lead timeline with the first-touch script / the review cadence with its five questions and the lesson-precipitation table / the five-category one-vote-veto red-line table), each Part keeping the rule → action → standard → failure-warning structure; the five red lines (no money before the permit, advertising law over everything, personal-data discipline, no borrowed identities, equal treatment) are moved up front, and China-specific mechanics (the sales office 案场, the show area 示范区, the sand table 沙盘, customer building 蓄客, lead capture 留电, circle marketing 圈层, the corporate group-buy pitch 单位团购推介, registration 认筹 and the pre-sale permit 预售证, lead grading 判客, resident referral 老带新, the property consultant 置业顾问, per-entry source codes 来源码) are explained inline, and internal line codes (L1-4 / L1-5) are replaced by the actual skill names. A pure process piece: like the Chinese edition it carries no `calc-toolkit` commands — content production routes to `property-media-creator`, launch-day execution to `sales-opening-sop`, closing pressure to `sales-closing-sop`, and the lead ledger to `sales-lead-grading`.

> `marketing-materials-sop` ships a full English playbook ([materials-playbook.en.md](skills/marketing-materials-sop/materials-playbook.en.md)) as its playbook layer — the Chinese edition keeps its checklists inside `SKILL.md`, and the English edition reorganizes the same content into eight Parts plus two appendices (Part 1 the six customer-task classes — awareness / understanding / comparison / verification / decision / capture — with one primary task per material and budgets following the tour rather than the portfolio / Part 2 the twelve-field one-page design brief with the three "before" principles: customer question before structure, source before copy, follow-up action before the QR code / Part 3 the three pre-release gates — information accuracy, compliant expression, effective use — with the sign-off discipline / Part 4 the four-layer show-area walk — reachable, viewable, askable, capturable — with the ten-point on-site checklist / Part 5 the five-rung competitor-input priority ladder and the eight-column improvement ledger / Part 6 version and release discipline / Part 7 the 72-hour review with six metrics and at most {{3}} owned next actions / Part 8 the one-vote-veto red-line table, plus the fifteen-minute weekly spot check and the material version register), each Part keeping the rule → action → standard → failure-warning structure; the six red lines (no misleading display, no planned item dressed as delivered, no superlatives or guarantees, nothing unpublished, nothing borrowed, pull first and report second) are moved up front, and China-specific mechanics (the sales office 案场, the show area 示范区, the sand table 沙盘, model rooms 样板间, hoarding wraps 围挡, lead capture 留电, registration 认筹, the pre-sale permit 预售证, unit-by-unit filed pricing 一房一价, the property consultant 置业顾问) are explained inline. A pure process piece: like the rest of the line it carries no `calc-toolkit` commands — content topics route to `property-media-creator`, single-event organization to `activity-organization-sop`, competitor collection to `competitive-intel-sop`, and final compliance verdicts to legal counsel.

> `engineering-progress-broadcast-sop` ships a full English playbook ([broadcast-playbook.en.md](skills/engineering-progress-broadcast-sop/broadcast-playbook.en.md)) as its playbook layer — the Chinese edition keeps its checklists inside `SKILL.md`, and the English edition reorganizes the same content into seven Parts plus two appendices (Part 1 the evidence pack: the seven-item collection list with why each item exists, the eight-field source register that makes every figure traceable to a supplier, a date, and a reviewer, and the photo discipline of logged shoot dates, fixed vantage points across issues, and renderings never passing as site photos / Part 2 the five-section broadcast anatomy: the one-sentence verified change, the five-sub-item node comparison table where no row may say only "proceeding smoothly", the craftsmanship block with its mandatory "what must NOT be extended from it" field, plan sentences with hedge prefixes plus confirmed factors plus the official-notice closing formula, and closing handoffs limited to approved channels / Part 3 the six-rung wording ladder — completed, under construction, planned, unconfirmed, delay-or-change, quality follow-ups — each with its allowed and forbidden vocabulary, enforced at review by reading the state verbs first / Part 4 owner Q&A: the four-step ordinary path and the sensitive-topic protocol — delay, structural quality, major complaints, litigation, regulatory involvement, delivery liability, compensation trigger stop-route-log — plus customer service deriving its own script instead of forwarding the original / Part 5 the ten-point pre-release gate signed against the register, with one version number across all channels and the old version actively retired / Part 6 the {{72}}-hour review with six rows converting into at most {{3}} owned actions, and the archive record / Part 7 the one-vote-veto red-line table, plus Appendix A quick answers to eight frequent owner questions and Appendix B the broadcast version register), each Part keeping the rule → action → standard → failure-warning structure; the six red lines (no fabricated or manipulated evidence, no plan dressed as done, no guarantees, no concealment, no owner privacy leakage, stop first and report second) are moved up front, and China-specific mechanics (the engineering department 工程部, the supervising engineer 监理, main structure 主体结构, capping 封顶, facade 外立面, landscaping 园林景观, common areas and fit-out 公区/精装, MEP 机电, the site open day 工地开放日, the construction-method display 工法展示, the owners' group chat 业主群, handover 交付·交房, the sales line versus the engineering line 销售口径 vs 工程口径, the property consultant 置业顾问) are explained inline. A pure process piece: like the rest of the line it carries no `calc-toolkit` commands — single site open days route to `activity-organization-sop`, materials and the show area to `marketing-materials-sop`, quality-doubt scripts to `sales-talk-library` / `sales-objection-handling`, complaint isolation to `customer-advocacy-referral-sop`, and delay liability answers to legal counsel.

> `pricing-incentive-release-sop` ships a full English playbook ([pricing-playbook.en.md](skills/pricing-incentive-release-sop/pricing-playbook.en.md)) as its playbook layer — the Chinese edition keeps its checklists inside `SKILL.md`, and the English edition reorganizes the same content into seven Parts plus two appendices (Part 1 the eight-item collection checklist, the seven-row price fact card with its "to be confirmed" rule and the 30-day re-source discipline, and the seven questions a ladder must answer before it is designed / Part 2 the four unit tiers — flagship, slow-moving, scarce, risk — and the four customer states each with its discussion boundary, so no incentive is designed without naming its unit tier and customer state / Part 3 the ten-field incentive card and the four-rung release ladder with one-rung-at-a-time discipline and the plain-spoken "no approval, no incentive" line / Part 4 the fixed desk expression order, the approved framing paragraph, and the seven consultant checks / Part 5 the seven-step change flow — old-version recall and post-change spot checks included — and the five exceptions with their immediate actions / Part 6 the eight-field minimum ledger, the five review metrics, and the two reading traps: high utilization meaning a too-low threshold, and zero deviation with falling absorption meaning a ladder that never released / Part 7 the seven one-vote-veto red lines, plus Appendix A eight price quick answers in a say / never-say table and Appendix B the one-page price-change notice), each Part keeping the rule → action → standard → failure-warning structure; the seven red lines (no fabrication, no pending dressed as certain, no substitutes for a real price, no unauthorized money, no punishment pricing, no privacy leakage, stop and escalate on mismatch) are moved up front, and China-specific mechanics (the sales office 案场, the property consultant 置业顾问, sales control 销控 and the sales-control board 销控板, unit-by-unit filed pricing 一房一价 with the filed price 备案 and clear price tagging 明码标价, registration 认筹 and the registration deposit 认筹金, subscription 认购 and online contract filing 网签, resident referral 老带新, group purchase 团购, channel distributors 渠道, the price committee 价格委员会, special approval 特批, special-price units 特价房, the ledger 台账, the messaging line 口径) are explained inline. A pure process piece: like the Chinese edition it carries no `calc-toolkit` commands — single-customer arithmetic routes to `sales-closing-sop`, objection scripts to `sales-objection-handling`, commission and channel maths to `channel-management-advisor` with `commission.py`, competitor collection to `competitive-intel-sop`, launch-day price control to `sales-opening-sop`, and the filed-price band verdict to local regulations.

Plus template modules `marketing-review` (monthly marketing review and business dashboard) and `media-lead-growth` (paid media, budget stop-loss, creative testing, lead attribution).

## Quick start

```bash
git clone https://github.com/danfeistar/house-skills-kit.git
cd house-skills-kit

# 1) Run a calculation — no install, stdlib only
python3 skills/calc-toolkit/mortgage.py --price 1500000 --downpay 30 --years 30 --city 昆明
python3 skills/calc-toolkit/capacity.py --income 12000,8000 --cash 400000 --debts 1500 --city 昆明
python3 skills/calc-toolkit/tax.py --price 1500000 --area 89 --city 昆明 --first 1 --held 6 --unique 1

# 2) Use a skill — each directory is a self-contained SKILL.md
cat skills/buyer-first-home-advisor/SKILL.md

# 3) Generate a white-labeled advisory skill from a brand config
python3 render.py --config examples/kunming/kunming.buy.yaml --out output/my-brand/
```

## Repository structure

```
skills/            # 18 self-contained skills, each with SKILL.md (+ README.md, playbook, optional tools)
  calc-toolkit/    #   shared calculators + 35-city rule library (rules/cities.yaml)
  buyer-*/         #   buyer-side (C-end) skills
  sales-*/         #   sales-floor skills
template/
  archetypes/      # 4 role archetypes (buyer / developer sales / brokerage agent / channel distributor)
  modules/         # 31 business modules to compose an archetype
examples/          # runnable brand configs (Kunming end-to-end example, developer example)
adapters/mock/     # mock data adapter — swap in your own listing source
render.py          # renders a branded skill from a config + template
tools/             # repo maintenance scripts (skill validator, see CONTRIBUTING)
```

## Two production lines

1. **`skills/` — directly publishable skills**: each subdirectory is an independent `SKILL.md`, publishable to ClawHub as its own skill and installable on its own.
2. **`template/` — branded generation skeleton**: 4 role archetypes × 31 business modules; one brand config yields a bespoke advisor skill (`render.py`).

## Distribution

| Platform | Link |
|---|---|
| GitHub (primary) | [github.com/danfeistar/house-skills-kit](https://github.com/danfeistar/house-skills-kit) |
| Gitee (China mirror) | [gitee.com/danfeistar/house-skills-kit](https://gitee.com/danfeistar/house-skills-kit) |
| AtomGit (China mirror) | [atomgit.com/danfeistar/house-skills-kit](https://atomgit.com/danfeistar/house-skills-kit) |
| ClawHub skill marketplace | [clawhub.ai/skills/house-skills-kit](https://clawhub.ai/skills/house-skills-kit) |

## Roadmap

| Role | Skill | Status |
|---|---|---|
| All roles | `calc-toolkit` shared calculators | ✅ released (19 tools) |
| Sales floor | `sales-*` five-skill line | ✅ released |
| Home buyers | `buyer-first-home-advisor` | ✅ released |
| Developer sales | project sales advisor | planned |
| Sales agent | agent follow-up assistant | planned |
| Resale broker | broker workflow assistant | planned |
| Channel distribution | channel management assistant | planned |
| Real-estate content creator | content creation assistant | planned |

## Contributing

Issues and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Please open an issue before a large PR so we can agree on scope. Response target: within a few days.

## Author

**老何 (He)** — 17 years in Chinese real estate, former marketing head for multiple developers in Yunnan, long-time Kunming market practitioner and early AI adopter. Currently building a real-estate AI platform (developer side, brokerage side, sales-agent side, home-buyer side).

**Business cooperation:** need AI tooling or AI workflows for your development company, brokerage, or sales team? Reach the author via his [GitHub profile](https://github.com/danfeistar).

## License

Apache-2.0
