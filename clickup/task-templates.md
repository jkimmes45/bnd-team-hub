# Bear North Digital — ClickUp Task Templates

> Copy-paste task lists for standard BND project types. Create these as ClickUp templates or paste directly when starting a new project.
> Last updated: 2026-03-26

---

## Template 1: New Website Build Project

**Use for:** WordPress (Bricks Builder + ACSS) and Shopify new builds.
**Create in:** Client Space → Website Build Folder

---

### Phase 1: Discovery & Strategy

- [ ] Complete client intake questionnaire
- [ ] Review competitor websites (3–5 competitors)
- [ ] Define sitemap and page list
- [ ] Define conversion goals and primary CTAs
- [ ] Gather brand assets: logo, colors, fonts, photos
- [ ] Review existing analytics / Search Console data (if site exists)
- [ ] Kickoff call with client — record via Fireflies
- [ ] Document meeting action items in ClickUp (auto via n8n Fireflies workflow)

### Phase 2: Design

- [ ] Create wireframes for: Home, Service(s), About, Contact
- [ ] Build Figma mockup — desktop version
- [ ] Build Figma mockup — mobile version
- [ ] Internal design review (at least one other team member)
- [ ] Send design to client for review
- [ ] Incorporate client feedback (Round 1)
- [ ] Client design approval — get written sign-off

### Phase 3: Development

- [ ] Set up Local by Flywheel environment
- [ ] Install WordPress core, Bricks Builder, ACSS, required plugins
- [ ] Build global styles: color palette, typography, spacing
- [ ] Build header (desktop + mobile)
- [ ] Build footer (desktop + mobile)
- [ ] Build Home page
- [ ] Build primary Service page(s)
- [ ] Build About page
- [ ] Build Contact page (Gravity Forms integration)
- [ ] Build Blog template (single post + archive)
- [ ] Add schema markup (LocalBusiness, Service, FAQ as applicable)
- [ ] Configure Rank Math SEO: title templates, sitemap, breadcrumbs
- [ ] Set up Google Analytics 4 (tag via Google Tag Manager)
- [ ] Set up Google Tag Manager container
- [ ] Set up WhatConverts call tracking
- [ ] Install and configure WP Rocket (caching + performance)
- [ ] Optimize images: compress, WebP conversion, alt text

### Phase 4: Content

- [ ] Write Home page copy
- [ ] Write Service page copy (one task per service)
- [ ] Write About page copy
- [ ] Write meta titles and descriptions for all pages
- [ ] Source and license photography (or client-provided)
- [ ] Load all content into WordPress
- [ ] Internal copy proofread

### Phase 5: QA

- [ ] Desktop QA: Chrome, Firefox, Safari
- [ ] Mobile QA: iOS Safari, Android Chrome
- [ ] Tablet QA
- [ ] Form submissions tested (all Gravity Forms)
- [ ] Phone number click-to-call tested
- [ ] All internal links verified (no 404s)
- [ ] PageSpeed Insights — Mobile score target: 70+
- [ ] Core Web Vitals: LCP, CLS, INP checked
- [ ] Check robots.txt and confirm sitemap URL
- [ ] Verify Google Analytics is receiving data
- [ ] Verify WhatConverts is tracking calls
- [ ] Accessibility: run WAVE or axe check
- [ ] Cross-browser screenshot review
- [ ] Client staging review — collect final feedback
- [ ] Apply final client revisions

### Phase 6: Launch

- [ ] Push site to staging (Flywheel) for final test
- [ ] Flywheel production site created / Shopify connected
- [ ] Update DNS records (A record, CNAME)
- [ ] Verify SSL certificate issued
- [ ] Remove staging password protection
- [ ] Submit sitemap to Google Search Console
- [ ] Request indexing on key pages in Search Console
- [ ] Set up 301 redirects from old URLs (if applicable)
- [ ] Confirm WP Rocket caching active on production
- [ ] Post-launch smoke test: forms, tracking, page load
- [ ] Send launch confirmation to client
- [ ] 30-day post-launch check scheduled in ClickUp
- [ ] Update Google Sheet — client status to "Active"

---

## Template 2: Google Ads Launch

**Use for:** New Google Ads account setup or new campaign launch for existing client.
**Create in:** Client Space → Google Ads Folder → Setup List

---

### Phase 1: Pre-Launch Setup

- [ ] Confirm Google Ads account exists or create new
- [ ] Set billing and payment method
- [ ] Link to Google Analytics 4 (import GA4 conversions)
- [ ] Set up conversion tracking: calls, form submissions, thank-you page
- [ ] Verify all conversion actions are firing in Tag Assistant
- [ ] Link Google Ads to Google Merchant Center (if ecomm)
- [ ] Add team as admin (josh@bearnorthdigital.com)
- [ ] Enable auto-tagging

### Phase 2: Keyword Research

- [ ] Define target services and geographic area
- [ ] Build keyword list using Google Keyword Planner
- [ ] Apply Granular Theme methodology: one theme per ad group
- [ ] Pair Exact + Phrase match for each theme
- [ ] Build negative keyword list (20+ negatives before launch)
- [ ] Document keyword themes in Google Sheet

### Phase 3: Campaign Build

- [ ] Create Search campaign(s) with correct settings
  - [ ] Bid strategy: Manual CPC or Target CPA (note which and why)
  - [ ] Ad rotation: Optimize
  - [ ] Location targeting confirmed
  - [ ] Language: English
  - [ ] Search partners: off (unless client approves)
  - [ ] Display network: off
- [ ] Build ad groups — one theme per ad group (Granular Theme)
- [ ] Write 3 RSA ads per ad group (15 headlines, 4 descriptions per RSA)
  - [ ] Headline 1: primary keyword
  - [ ] Headline 2: differentiator
  - [ ] Headline 3: CTA
  - [ ] Descriptions: benefits + urgency
- [ ] Add ad extensions / assets:
  - [ ] Callout assets (3–5)
  - [ ] Sitelink assets (4+)
  - [ ] Call asset (phone number)
  - [ ] Structured snippet assets
  - [ ] Location asset (link Google Business Profile)
- [ ] Set final URLs for each ad group
- [ ] Apply negative keywords at campaign and ad group level
- [ ] Set campaign budget (confirm with client)
- [ ] Set bid strategy
- [ ] Internal QA: peer review campaign structure

### Phase 4: Pre-Launch Review

- [ ] Peer review ad copy for brand voice and compliance
- [ ] Confirm landing pages are live and load correctly
- [ ] Confirm phone tracking is working (WhatConverts test call)
- [ ] Review campaign settings one more time
- [ ] Enable campaign
- [ ] Monitor first 48 hours for disapprovals or issues

### Phase 5: Ongoing Optimization (Monthly Tasks)

- [ ] Review search terms report — add negatives weekly
- [ ] Review ad performance — pause low-CTR/low-conversion ads
- [ ] Review bid adjustments: device, location, time-of-day
- [ ] Check Quality Scores
- [ ] A/B test ad copy rotation
- [ ] Review keyword bids vs. target position
- [ ] Check conversion data — optimize toward converting themes
- [ ] Review budget pacing
- [ ] Prepare monthly performance report

---

## Template 3: Monthly SEO Audit

**Use for:** Monthly audit for any active SEO client.
**Auto-created by:** n8n site-audit-scheduler workflow on the 1st of each month.
**Create in:** Client Space → SEO Folder → Audit List

---

### Data Collection

- [ ] Run site crawl (tool: `~/Claude/_tools/site-audit/`)
  - [ ] Check for crawl errors (4xx, 5xx)
  - [ ] Check for redirect chains and loops
  - [ ] Check for duplicate content / duplicate titles
  - [ ] Check for missing meta descriptions
  - [ ] Check for thin content pages (<300 words)
  - [ ] Check for broken internal links
- [ ] Pull Google Search Console data (last 30 days)
  - [ ] Total impressions, clicks, CTR, average position
  - [ ] Pages gaining/losing clicks
  - [ ] Manual actions (check — should be none)
  - [ ] Coverage report: index issues, excluded pages
  - [ ] Core Web Vitals report status
- [ ] Pull GA4 data (last 30 days vs. prior period)
  - [ ] Organic sessions
  - [ ] Organic conversions (calls, forms)
  - [ ] Landing page performance
  - [ ] Bounce rate / engagement rate
- [ ] Check keyword rankings
  - [ ] Pull ranking data from SEO tool
  - [ ] Flag top 5 movers (up and down)
  - [ ] Note new page 1 rankings
  - [ ] Note keywords dropped off page 1
- [ ] Pull WhatConverts lead data
  - [ ] Calls from organic traffic (last 30 days)
  - [ ] Form fills from organic traffic
  - [ ] Compare to prior month

### Analysis

- [ ] Identify top 3 wins this month
- [ ] Identify top 3 issues / opportunities
- [ ] Check for Google algorithm updates this period (Search Engine Journal, SEL)
- [ ] Note any unusual traffic patterns or ranking drops

### Recommendations

- [ ] Write 2–3 priority action items for next month
- [ ] Flag any technical issues requiring developer involvement
- [ ] Suggest new content topics based on ranking opportunities

### Delivery

- [ ] Update monthly metrics in Google Sheet (Client Metrics tab)
- [ ] Compile audit findings into report (Google Slides or PDF)
- [ ] Internal review of report
- [ ] Send report to client (or flag for Josh to send if Tier 1)
- [ ] Log delivery date in Google Sheet

---

## Template 4: Monthly Client Report

**Use for:** End-of-month performance report for any retainer client.
**Auto-created by:** n8n weekly-reporting-trigger workflow (Mondays near EOM).
**Create in:** Client Space → Monthly Reporting Folder → [Month Year] List

---

### Data Collection

- [ ] Confirm report period (1st–last day of month)
- [ ] Pull Google Ads data (if applicable)
  - [ ] Impressions, clicks, CTR, avg CPC, spend
  - [ ] Conversions (calls, form fills, purchases)
  - [ ] ROAS or CPA
  - [ ] Top-performing campaigns and ad groups
  - [ ] Notable changes vs. prior period
- [ ] Pull SEO/organic data (if applicable)
  - [ ] Organic sessions (GA4)
  - [ ] Organic conversions
  - [ ] Average ranking position (Search Console)
  - [ ] Top ranking keywords
- [ ] Pull WhatConverts lead summary
  - [ ] Total calls this month (by source)
  - [ ] Total form fills this month (by source)
  - [ ] Lead quality notes (if available)
- [ ] Pull Shopify data (if applicable)
  - [ ] Revenue, orders, AOV
  - [ ] Sessions, conversion rate
  - [ ] Top traffic sources
- [ ] Check site uptime / performance (any incidents?)

### Report Writing

- [ ] Write executive summary (3–5 sentences: what happened, key wins, what's next)
- [ ] Populate metrics into report template (Google Slides)
- [ ] Add month-over-month and year-over-year comparisons where available
- [ ] Add screenshot of Google Ads dashboard
- [ ] Add screenshot of GA4 organic overview
- [ ] Add screenshot of Search Console performance
- [ ] Add WhatConverts call log summary
- [ ] Write "Next Month Focus" section (2–3 planned actions)

### Review & Delivery

- [ ] Internal review — check numbers match source data
- [ ] Spell check and proof report
- [ ] Export as PDF (if required)
- [ ] Email report to client (from josh@bearnorthdigital.com)
  - Subject: `[Client Name] — [Month] Performance Report`
- [ ] Log send date in Google Sheet
- [ ] Mark ClickUp task "Sent"
- [ ] Archive after 30 days
