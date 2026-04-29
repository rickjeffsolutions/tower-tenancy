# TowerTenancy — Lease Clause Taxonomy
**v2.3** (last updated: 2026-04-17, probably needs another pass — Renata flagged some stuff in #lease-parsing slack)

---

## Overview

This document is the canonical reference for all clause types, escalation trigger patterns, and option window structures that the TowerTenancy parser recognizes. If you're adding a new clause classifier, start here. If a clause doesn't fit cleanly into these buckets, add it to the Unclassified section at the bottom and ping me or Dmitri before you wire it into the extraction pipeline.

**Do not** rename the `clause_id` slugs — they're referenced in the DB schema and in at least three places in the API that I haven't bothered to map yet.

---

## 1. Rent & Escalation Clauses

### 1.1 Fixed Annual Escalation (`FAE`)

The simplest kind. Rent goes up by a fixed percentage every year (or every N years, check the period field).

**Common phrasing patterns:**
- "shall increase by X percent per annum"
- "annual rent escalation of X%"
- "rent shall escalate at a rate of X% annually"

**Parser notes:** Watch for "per annum" vs "annually" — some older leases from the 2000s use weird phrasing. There's a known edge case where the percentage is written as a fraction ("one and one-half percent") that the current regex does NOT catch. See JIRA-8827. It's been open since January. I know.

**Fields extracted:**
- `escalation_rate` (float)
- `escalation_period_years` (int, default 1)
- `escalation_base` (prior_year | lease_inception | cpi_linked)

---

### 1.2 CPI-Linked Escalation (`CPI`)

Rent tied to Consumer Price Index. More annoying than it sounds because there are like six different CPI indices and landlords pick whichever one sounds best in their area. We currently support:

- U.S. All Urban Consumers (CPI-U) — most common
- U.S. Urban Wage Earners (CPI-W)
- Regional variants (Midwest, West, South, Northeast) — partially supported, see TODO below
- Canadian CPI — works but I haven't tested it since March 14, I think it's still fine

**TODO:** ask Fatima about the regional CPI parsing — she said she had a fix but I never saw a PR

**Cap/floor patterns:** Many CPI clauses have a floor (e.g. "not less than 2%") and a ceiling (e.g. "not to exceed 5%"). Both must be extracted. The parser handles these but there's a subtle bug when the floor and ceiling are equal (yes this happens, yes someone signed that lease).

**Fields extracted:**
- `cpi_index` (string)
- `cpi_floor_pct` (float | null)
- `cpi_cap_pct` (float | null)
- `measurement_month` (string, e.g. "October")
- `lag_months` (int, typically 2 or 3)

---

### 1.3 Stepped Rent Schedule (`SRS`)

Rent is defined as a schedule — Year 1: $X, Year 2: $Y, etc. Usually seen in shorter-term leases or early TowerCo deals from the late 90s.

**Fields extracted:**
- `rent_schedule` (array of {year, amount})
- `schedule_currency` (ISO 4217)

**Note:** Some schedules are expressed as relative increases ("Year 2: prior year + $500") rather than absolute values. The extractor handles both but outputs everything as absolute. Verify this is what you want before using `rent_schedule` downstream.

---

### 1.4 Market Rate Reset (`MRR`)

Rent resets to "fair market value" at some interval or option exercise. 这种条款很烦 — "fair market value" is never actually defined well enough to autoparse. We extract the trigger and the arbitration/appraisal mechanism but we do NOT compute the rate.

**Arbitration mechanism sub-types:**
- Single appraiser (landlord or tenant selects)
- Dual appraiser (each party selects one)
- Baseball arbitration (each party submits number, appraiser picks one)
- Three-appraiser panel

**Fields extracted:**
- `reset_trigger` (option_exercise | periodic | renegotiation_request)
- `arbitration_type` (single | dual | baseball | panel)
- `appraisal_window_days` (int)
- `binding` (bool)

---

## 2. Option Clauses

Options are the crown jewel of tower lease analysis. Get these wrong and someone's going to miss a window and lose a lot of money. No pressure.

### 2.1 Renewal Option (`OPT_RENEW`)

Tenant has the right (not obligation) to renew for additional term(s).

**Critical fields:**
- `option_count` (int) — how many renewal periods
- `option_term_years` (int) — length of each option period
- `notice_required_days` (int) — advance notice required to exercise
- `notice_deadline_anchor` (expiration | prior_option_expiration) — what date the notice window is measured from
- `rent_at_exercise` (fixed | cpi | market_rate | schedule)
- `auto_renew` (bool) — some leases auto-renew unless tenant opts out; this trips people up constantly

**Common gotcha:** The notice window is sometimes expressed as a range ("not less than 180 days and not more than 365 days before expiration"). We store both bounds. If only one bound is given, the other defaults to null. Do not assume 0 for the missing bound — this burned us in Q3 last year, see CR-2291.

---

### 2.2 Termination Option (`OPT_TERM`)

Either party has the right to terminate early under specified conditions.

**Sub-types:**
- `for_cause` — conditioned on breach, non-use, structural issues, etc.
- `for_convenience` — unconditional, usually with a buyout/penalty
- `tower_decommission` — tenant can terminate if tower is taken out of service
- `condemnation` — triggered by eminent domain

**Fields extracted:**
- `termination_right_holder` (landlord | tenant | either)
- `termination_sub_type` (see above)
- `penalty_formula` (string description — we don't compute this yet, #441)
- `notice_required_days` (int)
- `cure_period_days` (int | null) — applicable to for_cause only

---

### 2.3 Purchase Option (`OPT_PURCHASE`)

Tenant has right to purchase the underlying land or easement. These are rare but critically important when they exist. Renata's working on a dedicated extraction flow for these (last I heard).

**Fields extracted:**
- `purchase_price_formula` (string)
- `exercise_window_start` (date or event description)
- `exercise_window_end` (date or event description)
- `right_of_first_refusal` (bool) — different from a true purchase option; see §2.4
- `assignable` (bool)

---

### 2.4 Right of First Refusal (`ROFR`)

If the landlord receives a bona fide offer, tenant has the right to match it. Unterschied ist wichtig — this is NOT a purchase option. Don't conflate them in the UI.

**Fields extracted:**
- `rofr_scope` (sale | lease | both)
- `match_window_days` (int)
- `offer_disclosure_required` (bool)
- `applies_to_partial_sale` (bool)

---

## 3. Access & Use Clauses

### 3.1 Easement Definition (`EASE_DEF`)

Defines the physical area the tenant has rights to. Should always be present. If the parser doesn't find one, flag the lease for manual review — the legal team gets upset when this is missing.

**Fields extracted:**
- `easement_type` (exclusive | non_exclusive)
- `area_sqft` (float | null)
- `legal_description_present` (bool)
- `ingress_egress_defined` (bool)

---

### 3.2 Permitted Use (`USE_PERMIT`)

What the tenant is actually allowed to do on the site. This matters for zoning and for amendment negotiations.

**Common patterns:**
- "wireless communications facilities"
- "telecommunications equipment"
- "antennas, equipment cabinets, and related appurtenances"

**Fields extracted:**
- `use_description` (string)
- `use_restricted_to_telecom` (bool) — if False, the lease may be more flexible/valuable
- `sublease_permitted` (bool)
- `colocation_permitted` (bool) — huge for tower valuation

---

### 3.3 Hazardous Materials (`HAZ_MAT`)

Rarely triggered but always present in modern leases. Flags whether there's an indemnification clause around environmental stuff.

**Fields extracted:**
- `haz_mat_indemnification` (landlord_to_tenant | tenant_to_landlord | mutual | none)
- `preexisting_conditions_excluded` (bool)

---

## 4. Assignment & Transfer Clauses

### 4.1 Assignment Rights (`ASSIGN`)

Can the tenant assign the lease? To whom? This is huge for TowerCo acquisitions and sale-leasebacks.

**Fields extracted:**
- `assignment_permitted` (bool)
- `landlord_consent_required` (bool)
- `consent_standard` (sole_discretion | reasonable | not_to_be_unreasonably_withheld | silent)
- `permitted_transferees_defined` (bool) — if True, lease lists specific entities/affiliates that don't require consent
- `assignment_fee` (float | null)

**Note:** "not to be unreasonably withheld" and "reasonable consent" are legally different in some jurisdictions. We're treating them the same right now because the distinction isn't worth the parsing complexity. Может быть, в будущем разберёмся.

---

### 4.2 Change of Control (`COC`)

Triggered by merger, acquisition, or ownership change of the tenant entity. Sometimes this is treated as a deemed assignment, sometimes it's a separate clause.

**Fields extracted:**
- `coc_triggers_assignment_provision` (bool)
- `coc_notice_required` (bool)
- `coc_consent_required` (bool)

---

## 5. Structural & Interference Clauses

### 5.1 Structural Modification (`STRUCT_MOD`)

Can the tenant modify the tower or the ground lease area? What approvals are needed?

**Fields extracted:**
- `modification_permitted` (bool)
- `approval_required_from` (landlord | engineer | both | none)
- `restoration_required_at_expiration` (bool)
- `restoration_standard` (original | reasonable_wear | silent)

---

### 5.2 Interference Protection (`INTERF`)

Non-interference covenants — usually tenant-to-tenant via the TowerCo intermediary, but sometimes landlord covenants are in the ground lease too.

**Fields extracted:**
- `interference_covenant_present` (bool)
- `rf_interference_covered` (bool)
- `visual_interference_covered` (bool) — rare but it's there sometimes for agricultural or scenic easement properties
- `remedy` (termination | damages | cure_period | silent)

---

## 6. Escalation Trigger Patterns (Cross-Clause)

These are patterns that can appear across multiple clause types. The parser extracts these independently and then associates them to their parent clause.

| Trigger ID | Description | Example phrasing |
|---|---|---|
| `TRIG_DATE` | Calendar date | "on January 1 of each year" |
| `TRIG_ANNIVERSARY` | Anniversary of effective date | "on each anniversary of the Commencement Date" |
| `TRIG_OPTION_EX` | Option exercise event | "upon exercise of each Renewal Option" |
| `TRIG_NOTICE` | Receipt of written notice | "within 30 days of written notice" |
| `TRIG_INDEX_PUB` | CPI/index publication | "upon publication of the applicable index" |
| `TRIG_SALE` | Sale of underlying property | "in the event of a sale of the Property" |
| `TRIG_DECOM` | Tower decommissioning | "if the Communications Facility is permanently decommissioned" |
| `TRIG_CONDEMNATION` | Eminent domain | "upon taking by condemnation or eminent domain" |

---

## 7. Option Window Structures

How option notice windows are expressed in the wild. These drive the notification engine so get them right.

### 7.1 Fixed Lookback Window

"Tenant must give notice not less than [N] days prior to expiration."

- Single bound (most common)
- `window_type: fixed_lookback`
- `days_before_expiration: N`

### 7.2 Bounded Window

"Tenant must give notice not less than [N] and not more than [M] days prior to expiration."

- Both bounds present
- `window_type: bounded`
- `min_days_before: N`
- `max_days_before: M`

If min == max (yes this exists, someone drafts these), we store both and flag it for the legal team. Do not collapse to a single value.

### 7.3 Rolling Notice

"Tenant may exercise at any time during the final [N] months of the Term."

- `window_type: rolling`
- `exercise_period_months: N`
- No fixed deadline anchor

### 7.4 Event-Triggered Window

Notice window opens on occurrence of some event (sale, change of control, etc.) rather than being tied to lease expiration.

- `window_type: event_triggered`
- `trigger_event` (references Trigger ID from §6)
- `days_from_trigger: N`

---

## 8. Unclassified / Parking Lot

Stuff we've encountered that doesn't fit cleanly yet. Do not build extraction logic against these without talking to me first.

- **Liquidated damages for holdover** — seen in 3 leases so far, probably worth a clause type eventually
- **Force majeure carve-outs for rent obligations** — came up post-2020, still figuring out how to model this
- **"Most Favored Nation" rent clauses** — landlord gets best rate offered to any tenant on the tower. Incredibly rare but Dmitri saw one last month and we have no idea what to do with it
- **Ground lease subordination / SNDA** — Subordination, Non-Disturbance, Attornment agreements. These aren't lease clauses exactly but they affect enforceability. Blocking since March, nobody wants to own this.

---

## Appendix A: Clause Confidence Scores

The extraction pipeline attaches a `confidence` float (0.0–1.0) to each extracted clause. Rough calibration:

- **≥ 0.85** — high confidence, auto-accept in review queue
- **0.65–0.84** — medium, flag for human review
- **< 0.65** — low, always route to manual review

These thresholds were calibrated against a set of 847 manually-reviewed leases (TransUnion SLA dataset, 2023-Q3). Do not adjust without re-running calibration. Do not ask me how I ran the original calibration, I barely remember and it was 2am and the methodology notes are in a Google Doc that might be in Renata's Drive, not mine.

---

## Appendix B: Known Parsing Failures

Leases we know we fail on. Keeping this here so we don't forget.

1. **Handwritten amendment pages** — obviously, but someone asked so it's documented now
2. **Leases with rent expressed in non-USD currency without explicit ISO code** — the "dollars" assumption bites us on Canadian properties
3. **Leases that define terms in an exhibit rather than inline** — cross-document reference resolution is not implemented (JIRA-9104)
4. **Leases with fractional percentage escalations written in words** — see §1.1 note, JIRA-8827, still open
5. **Dual-column PDF layouts** — the PDF extraction reads left-to-right across both columns and produces garbage

---

*если что-то не так — пинги в #lease-parsing, не пишите мне в личку пожалуйста*