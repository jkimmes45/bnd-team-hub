# SOP 01 — New Client Onboarding

**Last Updated:** March 2026
**Owner:** Account Lead
**Applies To:** All new clients regardless of service type

---

## Overview

This SOP covers everything from signed contract to active project kickoff. Follow every step in order. Do not begin any production work until the pre-kickoff checklist is complete.

---

## Phase 1: Pre-Kickoff Checklist

Complete before scheduling the kickoff call.

### Contracts & Admin
- [ ] Contract signed and countersigned
- [ ] Invoice for first payment issued and collected (or payment plan confirmed)
- [ ] Client added to BND CRM / ClickUp contact record
- [ ] NDA on file if required

### Intake Form
- [ ] Client intake form sent (use BND intake template)
- [ ] Intake form received and reviewed
- [ ] Clarification questions sent and answered (if any)
- [ ] Key contacts confirmed: primary, billing, technical (if separate)

### Access Gathering
Collect all credentials before the kickoff call. Use the access checklist below matched to service type.

| Access Item | Web Build | Google Ads | SEO | Content |
|---|---|---|---|---|
| WordPress admin (role: Administrator) | Required | — | Required | Required |
| Hosting control panel (Flywheel / WP Engine / other) | Required | — | — | — |
| Domain registrar (read access minimum) | Required | — | Required | — |
| Google Analytics 4 property (Editor) | Required | Required | Required | Required |
| Google Search Console (Full) | Required | — | Required | Required |
| Google Ads account (Standard or Admin) | — | Required | — | — |
| Facebook Ads Manager (if applicable) | — | Optional | — | — |
| WhatConverts account or admin access | — | Required | — | — |
| Existing logo files (SVG + PNG) | Required | — | — | — |
| Brand colors and fonts doc | Required | — | — | — |
| Copywriting assets / existing content | Required | — | — | Required |

**Credential storage:** Save all credentials to the client's 1Password vault entry. Never store in plaintext files or Slack.

---

## Phase 2: Folder & Project Structure Setup

Run immediately after contract is signed.

### Local Folder (~/Claude)

```bash
mkdir -p ~/Claude/_clients/{client-name}
```

Create subfolders for each active service:

```
_clients/{client-name}/
  shopify-theme/       # if Shopify build
  wordpress/           # if WP build
  google-ads/          # if Google Ads
  seo/                 # if SEO
  content/             # if content retainer
  assets/              # logos, brand files, received from client
```

### ClickUp Space Setup

1. Log in to ClickUp (BND workspace)
2. Create a new **Space** named: `{Client Name}` (title case, no abbreviations)
3. Set Space color to client brand color if known
4. Create the following **Folders** inside the Space:

| Folder | Purpose |
|---|---|
| `Admin` | Contracts, invoices, intake docs |
| `Web Build` | If applicable — phases, pages, QA |
| `Google Ads` | If applicable — campaigns, ad groups, copy |
| `SEO` | If applicable — audits, fixes, tracking |
| `Content` | If applicable — briefs, drafts, publishing |
| `Reporting` | Monthly reports, data pulls |

5. Within each active service Folder, create **Lists** for workflow stages:
   - Web Build: `Discovery`, `Design`, `Development`, `QA`, `Launch`, `Post-Launch`
   - Google Ads: `Research`, `Build`, `Launch`, `Optimize`
   - SEO: `Audit`, `Fixes`, `Monitoring`
   - Content: `Brief`, `Draft`, `Review`, `Published`

6. Assign all team members to the Space with appropriate roles
7. Set up a **recurring monthly task** in Reporting: "Pull monthly report data" — due 3rd of each month

---

## Phase 3: Required Access Items by Role

### WordPress Admin Access
- Minimum role: **Administrator**
- Create a BND-specific admin user (do not share login with client's own admin account)
- Username format: `bnd-admin`
- Enable two-factor authentication if the host supports it

### Google Analytics 4
- Navigate to: Admin > Account Access Management
- Add `team@bearnorthdigital.com` with **Editor** role
- Confirm GA4 is linked to Google Ads (if running ads)
- Confirm GA4 events are firing (use DebugView)

### Google Search Console
- Navigate to: Settings > Users and permissions
- Add `team@bearnorthdigital.com` with **Full** permission
- Verify the property is verified (HTML tag, DNS, or GA4 method)

### Google Ads
- Client navigates to: Admin > Access and security > Invite user
- Add `team@bearnorthdigital.com` with **Standard** access minimum
- Confirm billing is set up on client's payment method (not BND's)
- Confirm conversion tracking is in place or schedule setup

### WhatConverts
- Create a new Profile for the client
- Set up tracking numbers (local + toll-free as needed)
- Install tracking script on the website
- Connect to Google Ads account for offline conversion import

---

## Phase 4: Kickoff Call Agenda Template

**Duration:** 60 minutes
**Attendees:** BND account lead, assigned strategist/developer, client primary contact, client technical contact (if applicable)

```
[0:00–0:10] Introductions and overview of agenda
[0:10–0:25] Client business review
  - Top 3 business goals this year
  - Current marketing wins and pain points
  - Primary competitors (name 3–5)
  - Target customer profile / geography
  - Seasonal patterns in the business
[0:25–0:40] Project scope walkthrough
  - Review signed SOW line by line
  - Confirm deliverables, timeline, milestones
  - Clarify any open questions from intake form
[0:40–0:50] Access and tools confirmation
  - Walk through access checklist — confirm items received or set due date
  - Introduce project management space in ClickUp
  - Set communication norms (Slack channel vs email, response time SLAs)
[0:50–0:55] Next steps
  - BND: [specific action + owner + date]
  - Client: [specific action + owner + date]
[0:55–1:00] Open questions
```

**Post-call actions (within 24 hours):**
- [ ] Send call recap email with decisions and next steps
- [ ] Update ClickUp with all confirmed action items
- [ ] Create kickoff milestone task in ClickUp: "Kickoff Complete" — mark complete

---

## Phase 5: First 30 Days Timeline by Service Type

### Web Build (WordPress or Shopify)

| Week | Milestone |
|---|---|
| Week 1 | Intake complete, access gathered, Local environment set up, template selected |
| Week 2 | Homepage and primary service pages in build |
| Week 3 | All pages drafted, internal review complete |
| Week 4 | Client review round 1, revisions applied |
| End of Day 30 | Staging site delivered to client for review |

### Google Ads

| Week | Milestone |
|---|---|
| Week 1 | Keyword research complete, campaign structure approved by client |
| Week 2 | Ad copy written, conversion tracking installed and verified |
| Week 3 | Campaigns built in Google Ads (paused), client review |
| Week 4 | Campaigns launched, first optimization check at Day 7 post-launch |

### SEO (Audit-First Engagement)

| Week | Milestone |
|---|---|
| Week 1 | Site audit crawl complete (site-audit tool), data reviewed internally |
| Week 2 | Audit report drafted, remediation priority matrix built |
| Week 3 | Report delivered to client, walkthrough call scheduled |
| Week 4 | Fixes begin (Tier 1: critical issues), GSC baseline established |

### Content Retainer

| Week | Milestone |
|---|---|
| Week 1 | Content calendar for 90 days drafted and approved |
| Week 2 | First 2 briefs written and approved |
| Week 3 | First post drafted, reviewed, formatted |
| Week 4 | First post published, second post in review |

---

## Phase 6: Deliverables Checklist (At Kickoff Completion)

- [ ] Client folder created at `~/Claude/_clients/{client-name}/`
- [ ] ClickUp Space, Folders, and Lists created
- [ ] All required access items collected and saved to 1Password
- [ ] Kickoff call completed and recap email sent
- [ ] First milestone tasks created in ClickUp with due dates and assignees
- [ ] Client communication channel established (Slack or email thread)
- [ ] 30-day timeline shared with client
- [ ] Billing confirmed active

---

## Notes

- If a client is unresponsive on access items for more than 5 business days, escalate via phone call and note it in ClickUp. Do not start billable work without required access.
- For clients on a retainer, set a monthly recurring task: "Client check-in call" — first Monday of each month.
