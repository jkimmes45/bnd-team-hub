# SOP 07 — Monthly Client Reporting

**Last Updated:** March 2026
**Owner:** Account Lead / Strategist
**Applies To:** All active retainer clients across all service types

---

## Overview

Monthly reports go out by the 7th of each month, covering the previous full calendar month. Every report leads with wins, surfaces opportunities, and shows the client that their investment is working. Reporting is also our best retention tool — clients who understand their results stay longer.

---

## Phase 1: Data Pull Cadence

Data pulls happen on the 3rd of each month (or the following Monday if the 3rd falls on a weekend).

### Data Sources by Service

| Service | Data Source | Pull Method |
|---|---|---|
| Organic traffic | Google Analytics 4 | GA4 Reporting dashboard → export CSV |
| Keyword rankings | Google Search Console | GSC Performance → filter by date → export |
| Conversion tracking | WhatConverts | WhatConverts dashboard → Leads report |
| Paid search | Google Ads | Google Ads Reports → export |
| Paid search calls | WhatConverts | Filter by source: Paid Search |
| Page-level data | GA4 | Pages and screens report |

### Monthly Data Pull Checklist

Run by the 3rd of each month:

- [ ] **GA4 — Organic Traffic**
  - Date range: previous full month (e.g., Feb 1–28)
  - Metrics: Sessions, Users, Engaged sessions, Avg engagement time, Events
  - Dimension: Session default channel grouping (filter to Organic Search)
  - Save to: `~/Claude/_clients/{client-name}/reporting/{YYYY-MM}-ga4-organic.csv`

- [ ] **GA4 — Conversions**
  - Date range: previous full month
  - Metrics: Event count by event name (focus on: form_submit, phone_call, page_view on thank-you pages)
  - Save to: `~/Claude/_clients/{client-name}/reporting/{YYYY-MM}-ga4-conversions.csv`

- [ ] **Google Search Console — Rankings**
  - Date range: previous full month
  - Tab: Queries
  - Metrics: Impressions, Clicks, CTR, Position
  - Filter: Country = United States (or client's market)
  - Export full query list
  - Save to: `~/Claude/_clients/{client-name}/reporting/{YYYY-MM}-gsc-queries.csv`

- [ ] **Google Search Console — Pages**
  - Same date range, Tab: Pages
  - Save to: `~/Claude/_clients/{client-name}/reporting/{YYYY-MM}-gsc-pages.csv`

- [ ] **WhatConverts — Leads**
  - Date range: previous full month
  - Lead types: Calls + Forms
  - Filter by source: All sources (then break down by source in report)
  - Save to: `~/Claude/_clients/{client-name}/reporting/{YYYY-MM}-whatconverts-leads.csv`

- [ ] **Google Ads Performance** (if running ads)
  - Date range: previous full month
  - Report: Campaign performance
  - Columns: Impressions, Clicks, CTR, Avg CPC, Cost, Conversions, Conv. rate, Cost/conv.
  - Save to: `~/Claude/_clients/{client-name}/reporting/{YYYY-MM}-google-ads.csv`

---

## Phase 2: Report Template Structure

The report is delivered as a PDF. Source document can be Google Slides, PowerPoint, or Canva — use the BND monthly report template.

Template location: `~/Claude/_internal/` — or shared on Google Drive in the BND Templates folder.

### Report Sections

#### Page 1: Cover
- Client name
- Month / Year (e.g., "February 2026 Performance Report")
- Prepared by: Bear North Digital
- Client logo + BND logo

#### Page 2: Executive Summary
- 3–5 bullet points maximum
- Lead with the #1 win
- Flag the most important opportunity or risk
- End with: "This month we focused on [X]. Next month we will [Y]."

**Format:**
```
Wins This Month
• [Win 1 — quantified if possible]
• [Win 2 — quantified if possible]

Opportunities
• [Opportunity 1 — what we're doing about it]

Focus Next Month
• [Primary focus area and expected outcome]
```

#### Page 3: Organic Traffic (GA4)

Show a month-over-month comparison table:

| Metric | This Month | Last Month | Change |
|---|---|---|---|
| Organic sessions | X | X | +/- % |
| Organic users | X | X | +/- % |
| Engaged sessions | X | X | +/- % |
| Avg engagement time | X | X | +/- sec |
| Organic conversions | X | X | +/- % |

Include a simple bar or line chart if the tool supports it (Slides/Canva).

**Commentary guide:** Note the biggest driver of any change. If traffic dropped: was it a Google update, seasonal, or a technical issue? If it grew: what drove it — new content, rankings gains, link acquisition?

#### Page 4: Rankings (Google Search Console)

| Metric | This Month | Last Month | Change |
|---|---|---|---|
| Total impressions | X | X | +/- % |
| Total clicks | X | X | +/- % |
| Avg CTR | X% | X% | +/- pp |
| Avg position | X | X | +/- |

**Top 10 keywords this month** (table: Keyword / Position / Impressions / Clicks / CTR)

**New keywords entering top 10** (highlight wins — keywords that jumped into page 1)

**Keywords that fell** (keywords that dropped significantly — flag if actionable)

#### Page 5: Leads and Conversions (WhatConverts)

| Source | Calls | Forms | Total Leads |
|---|---|---|---|
| Organic Search | X | X | X |
| Paid Search | X | X | X |
| Direct | X | X | X |
| Other | X | X | X |
| **Total** | **X** | **X** | **X** |

Month-over-month lead count comparison.

**Lead quality note:** If WhatConverts call recordings or lead scoring are enabled, flag any patterns — e.g., "3 of the 12 organic calls this month were from the new service page we launched in January."

#### Page 6: Google Ads Performance (if applicable)

| Metric | This Month | Last Month | Change |
|---|---|---|---|
| Impressions | X | X | +/- % |
| Clicks | X | X | +/- % |
| CTR | X% | X% | +/- pp |
| Avg CPC | $X | $X | +/- % |
| Total spend | $X | $X | +/- % |
| Conversions | X | X | +/- % |
| Cost per conversion | $X | $X | +/- % |

**Top performing campaigns this month**
**Optimizations made this month** (brief bullet list — changes made and why)
**Budget pacing:** Was the budget fully utilized? Over/under by how much?

#### Page 7: Action Items

Two columns:

**BND action items for next month:**
- [ ] [Action] — [Owner] — [Due date]
- [ ] [Action] — [Owner] — [Due date]

**Client action items (if any):**
- [ ] [Action client needs to take] — [Due date]

---

## Phase 3: Commentary Guidelines

These guidelines apply to every section of every report.

### Lead with Wins

Never open a section with a problem. Always lead with what worked. Even in a down month, there is something positive to name.

Bad: "Organic traffic dropped 12% this month."
Good: "Despite a site-wide Google algorithm update in February that impacted many home service sites, our top service pages held their rankings and delivered 23 qualified leads."

### Be Specific

Vague commentary erodes trust. Specific commentary builds it.

Bad: "Rankings improved this month."
Good: "'AC repair Minneapolis' moved from position 8 to position 4, which nearly doubled clicks to that page."

### Connect Data to Business Outcomes

The client doesn't care about CTR. They care about phone calls and revenue. Connect every metric to what it means for their business.

Bad: "We saw a 15% increase in organic sessions."
Good: "15% more potential customers found the site through Google in February — that's the equivalent of [X] additional people walking past the storefront."

### Name the Opportunity Clearly

Don't bury opportunities in vague language. Name them plainly and explain what you're doing about it.

Bad: "There may be some room to improve our Core Web Vitals."
Good: "The homepage LCP score is 4.2 seconds — above Google's 'needs improvement' threshold. We're addressing this in March by converting hero images to WebP and deferring one non-critical script."

---

## Phase 4: Delivery Format and Email Template

### Report Format

- Export the final report as PDF
- File name: `{ClientName}-Report-{Month}-{Year}.pdf`
  - Example: `CasterCentral-Report-February-2026.pdf`
- Upload to the client's shared Google Drive folder (or email directly for smaller clients)

### Delivery Email Template

**Subject:** `{Client Name} — {Month} {Year} Performance Report`

```
Hi {First Name},

Your {Month} performance report is ready.

Quick highlights:
• {Win 1 — 1 sentence with a number}
• {Win 2 — 1 sentence with a number}
• {One forward-looking note — what we're working on next month}

The full report is attached. Let me know if you'd like to schedule a call to walk through the numbers — I'm happy to do a 20-minute review.

Best,
{BND Rep Name}
Bear North Digital
{phone}
```

### Delivery Timing

| Step | Timing |
|---|---|
| Data pulled | By 3rd of month |
| Report drafted | By 5th of month |
| Internal review | By 6th of month |
| Sent to client | By 7th of month |

If the 7th falls on a weekend, deliver the Friday before.

---

## Phase 5: Reporting Archive

Save a copy of every report:

```
~/Claude/_clients/{client-name}/reporting/
  {YYYY-MM}-ga4-organic.csv
  {YYYY-MM}-gsc-queries.csv
  {YYYY-MM}-gsc-pages.csv
  {YYYY-MM}-whatconverts-leads.csv
  {YYYY-MM}-google-ads.csv
  {YYYY-MM}-report.pdf
```

Keep at least 12 months of historical data per client. This enables year-over-year comparisons, which are often the most compelling data for retention conversations.
