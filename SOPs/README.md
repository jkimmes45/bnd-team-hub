# Bear North Digital — Standard Operating Procedures

**Team Hub:** `/Users/joshuakimmes/Claude/_ops/team-hub/`
**Last Updated:** March 2026

---

## SOP Index

| # | File | Title | Owner | Applies To |
|---|---|---|---|---|
| 01 | `01-new-client-onboarding.md` | New Client Onboarding | Account Lead | All new clients |
| 02 | `02-wordpress-site-build.md` | WordPress / Bricks Builder Site Build | Web Developer | All WP builds |
| 03 | `03-seo-audit-delivery.md` | SEO Audit Delivery | SEO Strategist | SEO audit engagements |
| 04 | `04-google-ads-launch.md` | Google Ads Campaign Launch | Paid Search Strategist | All Google Ads builds |
| 05 | `05-content-delivery.md` | Content Delivery | Content Strategist | Content retainer clients |
| 06 | `06-shopify-build.md` | Shopify Theme Build | Shopify Developer | All Shopify builds |
| 07 | `07-client-reporting.md` | Monthly Client Reporting | Account Lead / Strategist | All retainer clients |
| 08 | `08-client-handoff.md` | Project Completion and Client Handoff | Account Lead | All project completions |

---

## One-Line Descriptions

**01 — New Client Onboarding**
Everything from signed contract to active project kickoff: intake form, access gathering, ClickUp setup, folder structure, and first 30 days timeline by service type.

**02 — WordPress / Bricks Builder Site Build**
Full build workflow from Local by Flywheel setup through staging push and pre-client-review QA, including plugin stack, JetEngine CPT architecture for multi-location sites, and SEO configuration.

**03 — SEO Audit Delivery**
How to run the BND site audit crawler, score results across 8 categories (crawlability through JS rendering), build the remediation priority matrix, and pitch the retainer at delivery.

**04 — Google Ads Campaign Launch**
Granular Theme Ad Group methodology, Exact + Phrase match pairing, RSA copy formula, WhatConverts conversion tracking setup, campaign settings checklist, and 30-day optimization cadence.

**05 — Content Delivery**
Content brief creation, Sparkle app usage for AI-assisted drafting, de-AI-ify editorial process, SEO optimization checklist, image alt text standards, and Monday 8AM publishing workflow.

**06 — Shopify Theme Build**
Shopify CLI setup, Liquid templating patterns, metafield architecture, Google Ads conversion tracking for Shopify, Klaviyo and reviews app integration, and go-live checklist.

**07 — Monthly Client Reporting**
Data pull cadence from GA4, GSC, WhatConverts, and Google Ads; report template structure and section-by-section commentary guidelines; delivery email template; archive requirements.

**08 — Project Completion and Client Handoff**
Deliverables checklist by service type, 60-minute training call agenda, documentation package contents (logins, style guide, site overview), retainer pitch timing and objection handling, and clean offboarding steps.

---

## Key Tools Referenced

| Tool | Location / URL |
|---|---|
| Site audit crawler | `~/Claude/_tools/site-audit/` |
| Google Ads account builder | `~/Claude/_tools/google-ads/` |
| Sparkle content app | `~/Claude/_internal/content/` |
| Hub builder (CPT bulk creation) | `~/Claude/_tools/hub-builder/` |
| n8n automation | bearnorth.app.n8n.cloud |
| Project management | ClickUp (BND workspace) |
| Local dev environment | Local by Flywheel |
| WP hosting | Flywheel / bearnorth.flywheelstaging.com |
| Call tracking | WhatConverts |
| Client templates | `~/Claude/_templates/home-service-websites/` |

---

## Conventions

- All client work lives under `~/Claude/_clients/{client-name}/`
- Folder names are lowercase-kebab-case, no spaces, no dates
- Each active project should have its own `CLAUDE.md` and `.claude/` directory
- Credentials stored in 1Password — never in plaintext files or Slack
- ClickUp is the source of truth for task status across all client projects

---

## Updating These SOPs

When a process changes:
1. Edit the relevant SOP file directly
2. Update the "Last Updated" date in the file header
3. Update the "Last Updated" date in this README
4. Note the change in the weekly ClickUp brief (`~/Claude/_ops/clickup-cowork/`)

These SOPs are living documents. If a step no longer matches how we actually work, fix it immediately — an outdated SOP is worse than no SOP.
