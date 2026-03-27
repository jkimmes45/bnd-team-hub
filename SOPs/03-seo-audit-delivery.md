# SOP 03 — SEO Audit Delivery

**Last Updated:** March 2026
**Owner:** SEO Strategist
**Applies To:** All standalone SEO audit engagements and new client site assessments

---

## Overview

BND's SEO audit uses a custom JavaScript crawler located at `~/Claude/_tools/site-audit/`. Audits are scored across 8 categories on a 0–100 scale. The final deliverable is a scored report with a prioritized remediation matrix and a retainer pitch.

---

## Phase 1: Pre-Audit Setup

### Requirements
- [ ] Client has granted Google Search Console access (Full permission)
- [ ] Client has granted Google Analytics 4 access (Editor)
- [ ] Target domain confirmed (www vs non-www, HTTPS confirmed)
- [ ] Crawl scope defined: full domain or specific subfolder/subdomain

### Baseline Data Pull

Before running the crawler, pull these manually:

1. **GSC Performance Report** — Last 90 days
   - Export: Queries, Pages, Countries, Devices
   - Save to: `~/Claude/_clients/{client-name}/seo/gsc-export-{date}.csv`

2. **GSC Coverage Report** — Current snapshot
   - Note: Valid, Excluded, Error, Warning counts

3. **GA4 Acquisition Report** — Last 90 days
   - Organic search sessions, bounce rate, avg engagement time

4. **Current ranking position** — spot-check 10 target keywords in Google (incognito)

---

## Phase 2: Crawler Tool Usage

The site audit tool lives at: `~/Claude/_tools/site-audit/`

### Running the Crawl

```bash
cd ~/Claude/_tools/site-audit/

# Install dependencies (first run only)
npm install

# Run full site audit
node audit.js --url https://{client-domain}.com --output reports/{client-name}-{date}.json

# Generate HTML report from JSON output
node report.js --input reports/{client-name}-{date}.json --output reports/{client-name}-{date}-report.html
```

### Crawl Parameters

| Flag | Description | Default |
|---|---|---|
| `--url` | Target domain (required) | — |
| `--depth` | Max crawl depth | 5 |
| `--limit` | Max pages to crawl | 500 |
| `--ignore` | URL patterns to skip (comma-separated) | `wp-admin,wp-login` |
| `--output` | Output file path | `reports/output.json` |

### What the Crawler Checks

The crawler evaluates every crawled URL against all 8 audit categories (see Phase 3). Raw output is a JSON array of page-level findings plus site-level aggregates.

---

## Phase 3: 8 Audit Categories and Scoring Methodology

Each category is scored 0–100. The overall site score is a weighted average.

### Category Weights

| # | Category | Weight |
|---|---|---|
| 1 | Crawlability | 15% |
| 2 | Indexability | 15% |
| 3 | Security | 10% |
| 4 | URL Structure | 10% |
| 5 | Mobile-Friendliness | 15% |
| 6 | Core Web Vitals | 15% |
| 7 | Structured Data | 10% |
| 8 | JS Rendering | 10% |

---

### 1. Crawlability (0–100)

Evaluates whether search engines can access and navigate the site.

**Checks:**
- `robots.txt` present and valid — no `Disallow: /` blocking all crawlers
- XML sitemap present at `/sitemap.xml` or `/sitemap_index.xml`
- Sitemap submitted to Google Search Console
- Internal links are crawlable (not JS-only)
- No crawl traps (infinite pagination, session ID URLs)
- Response time < 2s for homepage
- No 5xx server errors
- Crawl depth: key pages reachable within 3 clicks from homepage

**Scoring deductions:**
- `Disallow: /` in robots.txt → -60 points
- No sitemap → -20 points
- Key page not crawlable → -10 points each (max -30)
- Crawl depth > 5 for service pages → -10 points

---

### 2. Indexability (0–100)

Evaluates whether crawled pages will be included in the search index.

**Checks:**
- No `noindex` on pages that should be indexed
- Canonical tags present and pointing to the correct URL
- No duplicate content (same content at multiple URLs)
- Proper handling of paginated content
- Homepage accessible at single canonical URL (not www + non-www both resolving)
- GSC Coverage: Error and Warning counts

**Scoring deductions:**
- `noindex` on key pages → -20 points each (max -40)
- Missing canonicals site-wide → -15 points
- Duplicate homepage (www/non-www) → -10 points
- High GSC error count (> 50 errors) → -10 points

---

### 3. Security (0–100)

Evaluates HTTPS implementation and basic security headers.

**Checks:**
- HTTPS active (valid SSL certificate)
- HTTP → HTTPS redirect (301) working
- HTTP security headers present:
  - `Strict-Transport-Security`
  - `X-Content-Type-Options`
  - `X-Frame-Options`
  - `Referrer-Policy`
- No mixed content (HTTP assets on HTTPS pages)
- WordPress login page not publicly indexed
- WordPress version not exposed in HTML source

**Scoring deductions:**
- No HTTPS → -50 points
- No HTTP→HTTPS redirect → -20 points
- Missing all security headers → -20 points
- Mixed content on key pages → -10 points

---

### 4. URL Structure (0–100)

Evaluates URL quality for both SEO and user experience.

**Checks:**
- URLs are lowercase
- No underscores (use hyphens)
- No dynamic parameters on indexable pages (e.g., `?page_id=123`)
- URLs are descriptive and contain target keywords
- No excessively long URLs (> 100 characters)
- Consistent trailing slash behavior (either always or never)
- No `/category/` prefix on blog posts (unless intentional taxonomy)

**Scoring deductions:**
- Underscores in URLs → -10 points
- Dynamic parameter URLs indexed → -15 points
- Non-descriptive URLs site-wide → -10 points
- Inconsistent trailing slash → -5 points

---

### 5. Mobile-Friendliness (0–100)

Evaluates the mobile user experience.

**Checks:**
- Viewport meta tag present on all pages
- No horizontal scroll at 375px width
- Tap targets minimum 44px × 44px
- Font size ≥ 16px for body text
- Google Mobile-Friendly Test passing (manual spot check — 5 pages)
- Core content not hidden behind mobile-only toggles that are JS-dependent

**Scoring deductions:**
- No viewport meta tag → -30 points
- Horizontal scroll on homepage → -20 points
- Tap targets too small → -10 points
- Font size < 12px → -15 points

---

### 6. Core Web Vitals (0–100)

Evaluates page experience signals using Google's CWV metrics.

**Data source:** Google Search Console > Core Web Vitals report (field data) + PageSpeed Insights API (lab data)

**Metrics:**
- **LCP (Largest Contentful Paint):** Good = < 2.5s
- **CLS (Cumulative Layout Shift):** Good = < 0.1
- **INP (Interaction to Next Paint):** Good = < 200ms

**Scoring guide:**

| Metric | Good | Needs Improvement | Poor |
|---|---|---|---|
| LCP | 100 pts | 60 pts | 20 pts |
| CLS | 100 pts | 60 pts | 20 pts |
| INP | 100 pts | 60 pts | 20 pts |

Category score = average of three metric scores.

---

### 7. Structured Data (0–100)

Evaluates schema markup implementation.

**Checks:**
- LocalBusiness schema on homepage (or site-wide)
- Service schema on service pages
- FAQPage schema on FAQ sections
- Article schema on blog posts
- BreadcrumbList schema on interior pages
- No schema validation errors (test via Google Rich Results Test)
- Schema markup uses JSON-LD (not microdata)

**Scoring:**
- LocalBusiness present and valid → +30 points
- Service schema on service pages → +20 points
- FAQPage schema where applicable → +15 points
- Article schema on posts → +15 points
- BreadcrumbList present → +10 points
- Schema validation errors → -10 points each (max -30)

---

### 8. JS Rendering (0–100)

Evaluates whether critical content relies on JavaScript to render.

**Checks:**
- Key page content visible in HTML source (View Source — not just DevTools)
- Navigation links crawlable without JS execution
- No important text rendered only after JS framework loads
- Internal links are `<a href>` tags, not JS event handlers
- Google can render the page (use Google Search Console > URL Inspection > View Tested Page)

**Scoring deductions:**
- Homepage content not in raw HTML → -40 points
- Nav links JS-only → -20 points
- Service page content not in raw HTML → -20 points

---

## Phase 4: Report Generation Steps

### 1. Compile Raw Findings

After the crawl, organize findings in the report template:

```
~/Claude/_tools/site-audit/templates/report-template.html
```

For each category:
- Overall category score
- List of specific issues found (with URLs, counts, and severity)
- Screenshot or code snippet for critical issues

### 2. Calculate Scores

Use the scoring guide above. Apply each deduction and calculate:
- Per-category score (0–100)
- Weighted overall score

Document in the audit spreadsheet:

```
~/Claude/_clients/{client-name}/seo/audit-scores-{date}.csv
```

Columns: `category`, `score`, `weight`, `weighted_score`, `notes`

### 3. Write Executive Summary

3–5 sentences. Include:
- Overall score
- Biggest win (if site has something going right)
- Top 2–3 critical issues
- Overall opportunity framing

Example:
> "The site scored 62/100 overall, with the strongest performance in mobile-friendliness (85) and URL structure (80). The most critical issues are the absence of HTTPS redirects (Security: 30) and missing LocalBusiness schema (Structured Data: 40). Resolving these two issues alone could meaningfully improve click-through rates and local search visibility within 60–90 days."

---

## Phase 5: Findings → Remediation Priority Matrix

After scoring, classify each finding:

| Priority | Criteria | Timeline |
|---|---|---|
| P1 — Critical | Blocks indexing, breaks HTTPS, no sitemap | Fix within 1 week |
| P2 — High | Missing schema, slow CWV, duplicate content | Fix within 30 days |
| P3 — Medium | Missing meta descriptions, image alt text gaps, URL issues | Fix within 60 days |
| P4 — Low | Minor security headers, trailing slash consistency | Fix within 90 days |

**Priority Matrix Table (include in every report):**

| Issue | Category | Priority | Effort | Impact | Owner |
|---|---|---|---|---|---|
| No HTTPS redirect | Security | P1 | Low | High | Developer |
| Missing XML sitemap | Crawlability | P1 | Low | High | Developer |
| No LocalBusiness schema | Structured Data | P2 | Medium | High | Developer |
| 47 pages missing meta descriptions | Indexability | P2 | Medium | Medium | Copywriter |
| LCP > 4s on homepage | CWV | P2 | High | High | Developer |
| Image alt text missing (120 images) | Mobile / SEO | P3 | Low | Medium | Content Team |

---

## Phase 6: Client-Facing Report Format

The report deliverable is an HTML file (generated from the template) plus a PDF export.

### Report Sections

1. **Cover page** — Client name, domain, audit date, prepared by: Bear North Digital
2. **Executive Summary** — Overall score, key wins, critical issues (1 page)
3. **Score Dashboard** — Visual scorecard: 8 category scores displayed as gauges or progress bars
4. **Category Deep-Dives** — One section per category (findings, examples, recommendations)
5. **Remediation Priority Matrix** — Full P1–P4 table
6. **Next Steps** — BND's recommended engagement for fixes (leads into retainer pitch)
7. **Appendix** — Full crawl data, raw URL list with issues

### Formatting Standards

- Use client logo in header
- Brand colors from BND palette (or client palette if available)
- All URLs in the report are hyperlinked
- Screenshots included for all critical visual issues
- Code examples in monospaced font with syntax highlighting

---

## Phase 7: Delivery Email Template

**Subject:** `{Client Name} — SEO Audit Report + Priority Recommendations`

```
Hi {First Name},

Your SEO audit for {domain} is ready.

Overall Score: {X}/100

Quick summary of what we found:
- {Top win — 1 sentence}
- {Critical issue #1 — 1 sentence}
- {Critical issue #2 — 1 sentence}
- {Critical issue #3 — 1 sentence}

The full report is attached. It includes a scored breakdown across 8 areas, plus a prioritized list of every fix we'd recommend — ordered by impact.

I'd love to schedule 30 minutes to walk through the findings together. I can show you exactly what we're seeing and answer any questions.

Does {Day, Date at Time} work for a quick call? Or reply with a time that works better.

Best,
{BND Rep Name}
Bear North Digital
{phone}
```

---

## Phase 8: Follow-Up Retainer Pitch

Time the retainer pitch conversation for the audit delivery call — not before.

### Pitch Structure

1. **Lead with the P1 and P2 issues** — "These are the items that need to be addressed in the next 30 days."
2. **Quantify the opportunity** — Use GSC data to show current organic traffic and estimate what fixing CWV/schema/indexing issues could recover.
3. **Present two options:**
   - **One-time fix engagement:** We fix the P1 and P2 issues, deliverable-based, flat fee
   - **Monthly SEO retainer:** We fix everything, then move into ongoing optimization, link building, and content — monthly retainer

### Retainer Pitch Talking Points

- "SEO is not a one-time project — the audit shows where you are today, but rankings change every month."
- "Our retainer clients see an average of X% organic traffic growth in the first 6 months." *(update with real client data)*
- "For a business like yours, even a 20% increase in organic leads could mean {estimated revenue impact based on average lead value}."

### Retainer Tier Options

| Tier | Monthly Investment | Includes |
|---|---|---|
| Core | $X/mo | Technical fix implementation, monthly reporting |
| Growth | $X/mo | Core + 2 blog posts/month, link outreach |
| Full Service | $X/mo | Growth + Google Ads management, full content calendar |

*(Fill in pricing per current BND rate card)*
