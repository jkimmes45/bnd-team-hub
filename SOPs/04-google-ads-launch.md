# SOP 04 — Google Ads Campaign Launch

**Last Updated:** March 2026
**Owner:** Paid Search Strategist
**Applies To:** All Google Ads Search campaign builds for new and existing clients

---

## Overview

BND builds Google Ads campaigns using the **Granular Theme Ad Group methodology**: one tightly focused keyword theme per ad group, with Exact + Phrase match pairing. This approach maximizes Quality Score, minimizes wasted spend, and gives granular control over bidding and messaging.

---

## Phase 1: Pre-Launch Requirements

- [ ] Google Ads account access granted (Standard or Admin)
- [ ] GA4 linked to Google Ads account
- [ ] WhatConverts account set up with tracking numbers
- [ ] Conversion actions defined and approved by client
- [ ] Landing pages live on the website
- [ ] Budget confirmed (monthly cap, not daily — Google Ads runs on daily budget)
- [ ] Geographic targeting confirmed (cities, radius, or state)
- [ ] Business category and primary services confirmed

---

## Phase 2: Keyword Research

### Tools
- Google Keyword Planner (volume, CPC estimates)
- Google Search (autocomplete and "People also ask")
- Competitor ads (use Google's Ads Transparency Center)
- `~/Claude/_tools/google-ads/` — BND's account builder / audit tool

### Process

1. **Seed keyword list** — Start with core service terms:
   - `{service} {city}` e.g. "AC repair Minneapolis"
   - `{service} near me`
   - `{service} company`
   - `emergency {service}`
   - `{service} cost/price/quote`
   - `best {service} {city}`

2. **Expand with Keyword Planner**
   - Enter seed keywords
   - Filter: Avg monthly searches > 10 (eliminate ultra-low volume)
   - Export to CSV: `~/Claude/_clients/{client-name}/google-ads/keyword-research-{date}.csv`

3. **Group keywords into themes** — Each theme becomes one ad group
   - Theme example: `AC Repair` vs `AC Installation` vs `AC Maintenance` — these are three separate ad groups, NOT one
   - A theme is a group of keywords that all share the same user intent and can use the same ad copy

4. **Identify negative keywords** — Flag terms that are irrelevant:
   - DIY terms: "how to fix AC yourself," "AC repair guide"
   - Job seekers: "AC repair jobs," "HVAC technician salary"
   - Competitors: (add as negatives only if serving their brand name is not strategy)
   - Adjacent services you don't offer

### Keyword Research Output

Deliver as a Google Sheet or CSV with columns:

| Keyword | Monthly Volume | Avg CPC | Competition | Theme | Match Type | Include/Exclude |
|---|---|---|---|---|---|---|
| AC repair Minneapolis | 480 | $18.50 | High | AC Repair | Exact | Include |
| AC repair near me | 1,200 | $22.00 | High | AC Repair | Phrase | Include |
| how to fix air conditioner | 2,400 | $1.20 | Low | — | — | Exclude |

---

## Phase 3: Granular Theme Ad Group Methodology

### Core Principle

**One theme = one ad group.** The theme should be narrow enough that every keyword in the ad group can use nearly identical ad copy and point to the same landing page.

### Campaign Structure

```
Campaign: {Service Category} — Search
  └── Ad Group: {Specific Theme}
        ├── Keywords (Exact + Phrase)
        └── RSA (Responsive Search Ad)

Example:
Campaign: HVAC Services — Search
  ├── Ad Group: AC Repair
  │     ├── [ac repair minneapolis]      (Exact)
  │     ├── "ac repair near me"          (Phrase)
  │     ├── [air conditioner repair]     (Exact)
  │     └── "air conditioning repair"   (Phrase)
  ├── Ad Group: AC Installation
  │     ├── [ac installation minneapolis] (Exact)
  │     ├── "new ac unit installation"    (Phrase)
  │     └── "central air installation"   (Phrase)
  └── Ad Group: AC Maintenance
        ├── [ac tune up]                 (Exact)
        ├── "ac maintenance"             (Phrase)
        └── "air conditioner service"    (Phrase)
```

### Exact + Phrase Match Pairing Rules

- Every core keyword gets **both** an Exact match version `[keyword]` and a Phrase match version `"keyword"`
- Never use Broad match on a new campaign — add only after 90+ days of data and only for proven performers
- Add Phrase match to capture natural language variations
- Add Exact match to control spend on high-intent terms

### How Many Keywords Per Ad Group?

- Minimum: 3 keywords (Exact + Phrase of core term + 1 additional phrase)
- Maximum: 15–20 keywords
- If you have more than 20 keywords that truly fit one theme, split into sub-themes

---

## Phase 4: Ad Copy Formula — Responsive Search Ads

Each ad group gets one RSA (Responsive Search Ad). RSAs have 15 headline slots (3 show at once) and 4 description slots (2 show at once).

### Headline Formula (write all 15)

Use this distribution:

| Headlines | Count | Formula |
|---|---|---|
| Keyword-insertion headlines | 3 | Include exact or close variant of the target keyword |
| Benefit headlines | 4 | Primary benefit of the service (speed, price, guarantee) |
| CTA headlines | 3 | Action-oriented: "Call Now," "Get a Free Quote," "Same-Day Service" |
| Trust headlines | 3 | Social proof: "500+ 5-Star Reviews," "Licensed & Insured," "Family-Owned Since 2005" |
| Location headlines | 2 | "{City} HVAC Experts," "Serving {City} Since 2005" |

### Description Formula (write all 4)

| Description | Focus |
|---|---|
| D1 | Lead benefit + CTA: "Fast, affordable AC repair with same-day appointments. Call now for a free estimate." |
| D2 | Trust + urgency: "Licensed HVAC technicians with 500+ 5-star reviews. 24/7 emergency service available." |
| D3 | Feature list: "All makes and models. Upfront pricing. No hidden fees. Satisfaction guaranteed." |
| D4 | Location + service range: "Serving Minneapolis, St. Paul, and surrounding suburbs. Residential and commercial." |

### Pinning Rules

- Pin **Headline 1** to position 1: use the primary keyword headline (forces keyword appearance in every ad)
- Do NOT pin Headline 2 or 3 — let Google optimize
- Do NOT pin descriptions unless compliance requires it

### Ad Copy Character Limits

| Element | Limit |
|---|---|
| Headline | 30 characters |
| Description | 90 characters |
| Final URL path fields | 15 characters each (2 fields) |

---

## Phase 5: Conversion Tracking Setup

### WhatConverts Integration

WhatConverts is the primary call tracking and lead attribution tool for BND clients.

1. **Log in to WhatConverts** at whatconverts.com
2. Create a new Profile for the client
3. Set up **Dynamic Number Insertion (DNI)**:
   - Install the WhatConverts tracking script on the website (add to `<head>` section)
   - WhatConverts will dynamically swap the displayed phone number based on traffic source
4. Set up tracking numbers:
   - 1 local tracking number (matches client's area code)
   - 1 toll-free number (optional)
5. Configure source attribution: Google Ads, Organic, Direct, Referral

### Google Ads Offline Conversion Import

1. In Google Ads: Tools > Conversions > New Conversion Action > Import from CRM/data file
2. In WhatConverts: Integrations > Google Ads > Connect
3. Map WhatConverts lead types to Google Ads conversion actions:
   - Phone call → "Phone Call Lead"
   - Form submission → "Form Submission Lead"
4. Verify conversion data appears in Google Ads within 48 hours of first call

### Google Ads Conversion Tags (for form submissions)

If WhatConverts does not capture form submissions, set up a Google Ads conversion tag:

1. In Google Ads: Tools > Conversions > New Conversion Action > Website
2. Name: `{ClientName} - Form Submission`
3. Category: Lead
4. Count: One (not every)
5. Copy the global site tag and event snippet
6. Install on the website via Google Tag Manager (preferred) or direct script injection

### Conversion Action Checklist

- [ ] Phone call conversion tracking active (via WhatConverts)
- [ ] Form submission conversion tracking active
- [ ] Conversion window set to 30 days
- [ ] Conversions confirmed in Google Ads reports (test with a live call and form submit)
- [ ] Google Ads linked to GA4
- [ ] GA4 goals imported as Google Ads conversions

---

## Phase 6: Campaign Settings Checklist

For every new campaign, verify these settings before launch:

### Network
- [ ] Search Network: **ON**
- [ ] Display Network: **OFF** (do not enable — keep campaigns clean)
- [ ] Search partners: **ON** (test, then evaluate after 30 days)

### Bidding
- [ ] New campaign bidding strategy: **Maximize Clicks** (for new accounts with no conversion data)
- [ ] After 30+ conversions: switch to **Target CPA** or **Maximize Conversions**
- [ ] Set bid adjustments: +20% for mobile (home services — most calls come from mobile)

### Budget
- [ ] Daily budget set correctly: `Monthly Budget ÷ 30.4 = Daily Budget`
- [ ] Budget type: Standard delivery (not accelerated)

### Location Targeting
- [ ] Target: specific cities, radius, or DMA — confirmed with client
- [ ] Location option: **Presence** (people in the targeted location) — NOT "presence or interest"
- [ ] Exclude locations where client cannot serve

### Schedule
- [ ] Ad schedule matches business hours (do not pay for overnight clicks if no one answers)
- [ ] Enable call extensions with phone number
- [ ] Enable location extensions (link to Google Business Profile)

### Ad Extensions (Assets)
- [ ] **Sitelink extensions:** 4 minimum — link to key service pages
  - Format: `{Service Name}` linking to `{landing-page-url}`
- [ ] **Callout extensions:** 4 minimum — short benefit phrases
  - Examples: "24/7 Emergency Service," "Free Estimates," "Licensed & Insured," "Same-Day Appointments"
- [ ] **Call extension:** client's primary phone number
- [ ] **Location extension:** linked to Google Business Profile
- [ ] **Price extension:** (optional) service pricing if competitive

---

## Phase 7: First 30 Days Optimization Cadence

### Day 1–3 (Post-Launch Check)
- [ ] Confirm ads are serving (check status: Eligible, Learning)
- [ ] Confirm impressions > 0 within 24 hours
- [ ] Confirm conversion tracking is recording (check Conversions column)
- [ ] Check for any policy disapprovals

### Day 7 Check
- [ ] Search Terms report: identify irrelevant queries, add as negatives
- [ ] Check average CPC vs estimated CPC — flag if more than 30% above estimate
- [ ] Check ad delivery by device: review mobile vs desktop performance
- [ ] Check Quality Score per keyword (aim for 6+)

### Day 14 Check
- [ ] Review top converting ad groups — increase budget allocation
- [ ] Review underperforming ad groups — pause lowest CTR keywords
- [ ] Expand negative keyword list from Search Terms report
- [ ] Review RSA ad strength: aim for "Good" or "Excellent"

### Day 30 Review (Client Report)
- [ ] Pull full performance: Impressions, Clicks, CTR, Avg CPC, Cost, Conversions, CPA
- [ ] Compare actual CPA vs client's target CPA
- [ ] Present optimization decisions and rationale to client
- [ ] Recommend bidding strategy change if 30+ conversions recorded (switch to Target CPA)
- [ ] Plan Month 2 focus: expand winning themes, test new ad copy, explore remarketing

---

## Phase 8: Reporting Setup

### Weekly Internal Check (5 minutes)
Pull from Google Ads dashboard:
- Spend vs budget pacing
- Conversion count
- Any disapprovals or policy issues

### Monthly Client Report (see SOP 07 for full reporting SOP)

Key metrics for Google Ads section:
- Impressions
- Clicks
- CTR (benchmark: 5–8% for branded, 3–5% for non-branded)
- Avg CPC
- Total spend
- Conversions (calls + forms)
- Conversion rate
- Cost per conversion (CPA)
- Top performing campaigns and ad groups
- Changes made this month + rationale

### Google Ads Report Access for Client

1. In Google Ads: Reports > Saved Reports
2. Create a saved report: Campaign Performance — last 30 days
3. Share report link with client (they can view without editing)
4. Optional: set up automated email report (Google Ads > Reports > Schedule)
