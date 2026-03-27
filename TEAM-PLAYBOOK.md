# Bear North Digital — Team Playbook

> Version: 1.0 — March 2026
> Owner: Josh Kimmes, Founder
> This document is the single source of truth for how BND operates. Read it on your first day. Reference it when you're unsure. Update it when something changes.

---

## 1. Who We Are

Bear North Digital is a digital marketing agency focused on helping small and medium businesses grow through strategic web presence and paid advertising. We are not a generalist shop. We have a defined lane and we execute it well.

### Mission

Help home service businesses and local SMBs attract more qualified leads through great websites, targeted Google Ads, and content-driven SEO — and report the results with radical transparency.

### What We Actually Do

- **WordPress Websites** — Built with Bricks Builder + ACSS on Flywheel hosting. Performance-first, conversion-optimized, built to rank.
- **Google Ads Management** — Search campaigns only. Granular Theme methodology: one theme per ad group, Exact + Phrase match pairing, aggressive negative keyword management.
- **Local SEO** — On-page optimization, technical audits, content strategy, GBP management.
- **Shopify Builds** — Theme customization, custom sections via Liquid, conversion-focused UX.
- **Content** — Service page copy, blog content, landing pages. Written to rank and convert, not to fill space.

### Client Verticals (Primary Focus)

We work primarily in **home services**: HVAC, plumbing, electrical, roofing, garage doors, concrete. We also serve contractors, local B2B services, and ecommerce (Shopify). We do not take on medical, legal, or gambling verticals.

### What Makes BND Different

1. **We don't hide behind dashboards.** Every client sees the real numbers, including the ones that are down.
2. **We use the Granular Theme methodology for ads.** Not broad match, not smart campaigns, not letting Google decide for us.
3. **We build sites that actually load.** 70+ mobile PageSpeed is a minimum, not a stretch goal.
4. **We automate the boring stuff.** n8n handles lead alerts, reporting reminders, and intake so our team focuses on work that moves the needle.
5. **We document everything.** ClickUp, Fireflies, Google Sheets, Git. If it wasn't written down, it didn't happen.

---

## 2. Tech Stack Reference

### Websites

| Tool | Purpose | Access |
|------|---------|--------|
| WordPress 6.x | CMS | Per-site credentials in 1Password |
| Bricks Builder 2.x | Page builder | License at bearnorthdigital.com/licenses |
| ACSS (Automatic CSS) | Utility CSS framework | License at bearnorthdigital.com/licenses |
| JetEngine | Dynamic data, CPTs, repeaters | License at bearnorthdigital.com/licenses |
| Rank Math Pro | SEO plugin | License |
| Gravity Forms | Form handling | License |
| WP Rocket | Caching + performance | License |
| Local by Flywheel | Local development environment | Install at localwp.com |
| Flywheel | Managed WordPress hosting | josh@bearnorthdigital.com account |

### Ads & Analytics

| Tool | Purpose | Access |
|------|---------|--------|
| Google Ads | PPC campaign management | MCC linked to josh@bearnorthdigital.com |
| Google Analytics 4 | Traffic and conversion tracking | bearnorthdigital.com GA4 account |
| Google Tag Manager | Tag deployment | Per-client containers |
| Google Search Console | Organic performance, indexing | Per-site property |
| WhatConverts | Call + form lead tracking | bearnorthdigital.whatconverts.com |

### SEO Tools

| Tool | Purpose | Access |
|------|---------|--------|
| Site Audit Tool | `~/Claude/_tools/site-audit/` — internal crawler | Local CLI |
| Google Search Console | See above | |
| Google Keyword Planner | Free keyword research via Ads account | Google Ads UI |

### Shopify

| Tool | Purpose | Access |
|------|---------|--------|
| Shopify Partner Account | Client store access | josh@bearnorthdigital.com |
| Shopify CLI | Theme development | `npm install -g @shopify/cli` |
| Liquid | Shopify templating language | shopify.dev/docs |

### Project Management & Communication

| Tool | Purpose | Access |
|------|---------|--------|
| ClickUp | Task management, client work tracking | bearnorthdigital.clickup.com |
| Gmail | Client and team email | @bearnorthdigital.com accounts |
| Google Calendar | Scheduling, client calls | Google Workspace |
| Fireflies.ai | Meeting transcription and action items | fireflies.ai (linked to Google account) |
| Google Sheets | Client data, reporting, tracking spreadsheets | Google Drive |
| Google Drive | File storage and sharing | Google Workspace |

### Automation & Development

| Tool | Purpose | Access |
|------|---------|--------|
| n8n (cloud) | Workflow automation | bearnorth.app.n8n.cloud |
| Make (Integromat) | Secondary automation (some legacy flows) | make.com |
| GitHub | Version control (sites, tools, scripts) | bearnorthdigital GitHub org |
| Figma | Design mockups, wireframes | figma.com (BND team) |
| Claude Code | AI-assisted development and content ops | Anthropic / workspace license |

### Internal Tools

| Path | Tool |
|------|------|
| `~/Claude/_tools/site-audit/` | Site audit crawler CLI |
| `~/Claude/_tools/google-ads/` | Google Ads account builder (Granular Theme) |
| `~/Claude/_tools/hub-builder/` | Client hub spreadsheet generator |
| `~/Claude/_internal/content/` | Content automation apps (sparkle + compass) |
| `~/Claude/_tools/whatconverts/` | WhatConverts API Python CLI |

---

## 3. Development Environment Setup

For new team members setting up a machine for BND work:

### Required Software

```bash
# Package manager (macOS)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Node.js (use nvm for version management)
brew install nvm
nvm install 20
nvm use 20

# Python (for internal tools)
brew install python@3.11

# Git
brew install git

# Shopify CLI
npm install -g @shopify/cli @shopify/theme

# Local by Flywheel
# Download from: localwp.com
```

### VS Code Extensions (Recommended)

- PHP Intelephense
- Prettier
- ESLint
- Tailwind CSS IntelliSense
- Liquid (Shopify)
- GitLens
- YAML

### Access Requests

On your first day, request access to:
- [ ] 1Password (password manager) — Josh provides invite
- [ ] Google Workspace (@bearnorthdigital.com account)
- [ ] ClickUp workspace
- [ ] GitHub organization
- [ ] Figma team
- [ ] n8n cloud (view/edit workflows)
- [ ] Flywheel shared team account
- [ ] Google Analytics MCC
- [ ] Google Ads MCC (read access minimum)
- [ ] WhatConverts account

### Local Development Standard

All WordPress development starts in **Local by Flywheel**. Never develop directly on staging or production. The standard workflow is:

```
Local environment → Push to Flywheel staging → Client approval → Push to production
```

---

## 4. Naming Conventions

### Files and Folders

| Context | Convention | Example |
|---------|-----------|---------|
| Project folders | `lowercase-kebab-case` | `caster-central-shopify` |
| WordPress child themes | `client-bricks-child` | `lucas-concrete-bricks-child` |
| Script files | `verb-noun.php` | `fix-copy-errors.php` |
| n8n workflow JSONs | `workflow-name.json` | `client-intake-webhook.json` |
| Google Sheets | `[Client] — [Purpose]` | `Caster Central — Lead Tracker` |
| Figma files | `[Client] — [Project] — [Version]` | `Lucas Concrete — Site Design — v2` |

### ClickUp Tasks

Pattern: `[Action verb] [specific deliverable]`

- Good: "Write HVAC service page copy for Lucas Concrete"
- Bad: "Content" or "Lucas homepage"

Use subtasks for granular steps. Parent task = deliverable. Subtasks = steps to complete it.

### Git Branches

| Type | Pattern | Example |
|------|---------|---------|
| Feature / build work | `feature/description` | `feature/homepage-hero-section` |
| Bug fix | `fix/description` | `fix/mobile-nav-overflow` |
| Client-specific | `client/name/description` | `client/caster-central/product-page-cro` |
| Hotfix (urgent) | `hotfix/description` | `hotfix/contact-form-404` |

Always branch from `main`. Never commit directly to `main` without a PR review.

### Google Ads Naming

Campaign: `[Client] — [Network] — [Service/Theme] — [Location]`
Ad Group: `[Exact Theme] — [Match Type]`

Example:
- Campaign: `Lucas Concrete — Search — Concrete Driveway — Minneapolis`
- Ad Group: `Concrete Driveway Installation — Exact+Phrase`

### Email Subject Lines (Client Comms)

- Reports: `[Client Name] — [Month] Performance Report`
- Deliverables: `[Client Name] — [Deliverable] Ready for Review`
- Action needed: `[Client Name] — Action Needed: [Topic]`

---

## 5. Communication Standards

### Response Times

| Channel | Expected Response |
|---------|-----------------|
| Client email | Within 1 business day (same day when possible) |
| Internal team email/Slack | Within 4 business hours during business hours |
| Urgent client (phone/text) | Within 2 hours during business hours |
| n8n lead alert | Client should be notified within minutes (automated); team follow-up same day |

### Business Hours

Monday–Friday, 8AM–5PM Central. After-hours responses are a courtesy, not an expectation — unless an emergency (site down, ads suspended, etc.).

### Client Communication Rules

1. **Always reply from @bearnorthdigital.com** — never personal email.
2. **Document decisions.** If a client approves something verbally on a call, follow up with an email confirmation. "Per our call today, you approved X."
3. **No surprises.** If a deadline is at risk, tell the client before the deadline passes.
4. **One point of contact.** Client-facing communication goes through Josh or the designated account lead. Team members don't send deliverables directly without Josh's sign-off (see Tier system below).
5. **Scope creep.** Anything outside the agreed scope gets flagged to Josh before doing the work. We do not absorb scope silently.
6. **Tone.** Confident, direct, jargon-light. We're experts but we don't talk down to clients.

### Fireflies Usage

Every client call and internal meeting with decisions should be recorded via Fireflies. After the meeting:
- Fireflies sends a webhook to n8n
- n8n extracts action items and creates ClickUp tasks automatically
- Review the created tasks within 1 hour of meeting end
- Add context, assign to the right person, set due dates

If Fireflies didn't auto-join, manually upload the recording or paste the summary into the n8n webhook endpoint.

---

## 6. Code Quality Standards

### Before Pushing / Deploying

Checklist for every code change:

- [ ] Tested locally — it works as expected
- [ ] Mobile tested (resize to 375px minimum)
- [ ] No console errors in DevTools
- [ ] No PHP errors in debug log
- [ ] Images are compressed and have alt text
- [ ] Forms tested end-to-end (submission + confirmation)
- [ ] Page loads in < 3 seconds locally
- [ ] No hardcoded credentials or API keys in code
- [ ] WordPress: no direct edits to parent theme files — all changes in child theme or plugin
- [ ] Serialized data modifications use proper unserialize → walk → re-serialize approach (never string-replace raw serialized content)

### PHP Standards

- Use the WordPress Coding Standards as a baseline
- All custom functionality goes in the child theme `functions.php` or a dedicated plugin (not `wp-config.php` unless environment-specific)
- Always escape output: `esc_html()`, `esc_url()`, `esc_attr()`
- Use nonces for form submissions
- Test with `WP_DEBUG` and `WP_DEBUG_LOG` enabled locally

### JavaScript / TypeScript

- Prefer TypeScript for new Next.js / React work
- No `console.log` in production commits
- Avoid `any` types in TypeScript
- Use `const` over `let` over `var`

### Shopify / Liquid

- Never edit `.min.css` or `.min.js` — edit source files
- Test section schema changes in a development theme first
- Metafields: use Shopify admin UI to create, then reference in Liquid — don't create via API unless tooling requires it

---

## 7. Client Tier System

BND categorizes clients into tiers to set service level expectations internally. Tiers are not visible to clients.

### Tier 1 — Strategic Partners

- Monthly retainer of $2,000+
- Multiple active services (e.g., Ads + SEO + site maintenance)
- Regular monthly calls (scheduled, Fireflies recorded)
- Josh is primary account lead on all communications
- Monthly reports delivered personally via email with narrative
- Priority for same-day responses

### Tier 2 — Active Retainers

- Monthly retainer of $500–$1,999
- Typically one service (Ads only, SEO only)
- Monthly report sent via automated template
- Team member may handle day-to-day; Josh reviews before client delivery
- Business day response time

### Tier 3 — Project-Based

- One-time project (website build, Shopify setup, audit)
- No ongoing retainer
- Defined scope in contract
- Project manager handles communication
- Team escalates to Josh at key milestones: design approval, launch, invoice

### Tier 4 — Legacy / Low Touch

- Historical clients, very low spend, or grandfathered arrangements
- Minimal communication unless client initiates
- No proactive reporting unless contracted
- Review quarterly for upgrade or offboarding

---

## 8. Escalation Process

### Team Can Do Autonomously

- Creating ClickUp tasks and updating statuses
- Day-to-day task execution within approved scope
- Responding to internal Slack/email questions
- Running audits and compiling data
- Writing and editing content drafts
- Building local development environments
- Making changes in staging (never production without sign-off)

### Requires Josh's Approval Before Acting

- Any client-facing communication about scope, pricing, timelines, or deliverables
- Pushing changes to production (client sites)
- Creating or pausing Google Ads campaigns
- Spending or changing budgets in any ad platform
- Sending monthly reports to Tier 1 clients
- Signing any contract or agreeing to any scope change
- Giving a client access to any tool, account, or credential
- Removing or archiving any live content or URL

### Emergency Escalation (Site Down, Ads Suspended)

1. Text Josh immediately (do not wait for email response)
2. Diagnose root cause — document in ClickUp task
3. Do not attempt a fix on production until Josh is aware
4. If Josh is unreachable after 30 minutes and client is experiencing revenue impact, use judgment and document every action taken

---

## 9. Tool Access

### Who Has Access to What

| Tool | Josh | Team Lead | Team Member | Contractor |
|------|------|-----------|-------------|------------|
| Google Ads MCC | Admin | Admin | Read | Read |
| Google Analytics | Admin | Edit | Read | Read |
| ClickUp | Owner | Admin | Member | Limited Guest |
| Flywheel | Owner | Collaborator | Collaborator | No |
| n8n | Owner | Edit | View | No |
| GitHub | Owner | Admin | Write | Read (per repo) |
| WhatConverts | Admin | Admin | View | No |
| 1Password | Owner | Manager | Member | No |
| Figma | Owner | Editor | Editor | View |
| Fireflies | Admin | Admin | Member | No |

### Requesting Access

1. Submit request to Josh via ClickUp task in the "Admin" list, Internal Space
2. Include: tool name, access level needed, reason/project
3. Josh reviews and provisions within 1 business day
4. Credentials go into 1Password, never Slack/email

### Revoking Access (Offboarding)

When a team member or contractor ends their engagement:
- [ ] Remove from ClickUp
- [ ] Remove from GitHub org
- [ ] Remove from Google Workspace (deactivate account)
- [ ] Remove from Figma
- [ ] Remove from Flywheel
- [ ] Remove from Google Ads and Analytics
- [ ] Revoke 1Password access
- [ ] Change shared passwords that were used during tenure
- [ ] Remove from Fireflies
- [ ] Log offboarding date in ClickUp (Admin list)

---

## 10. The BND Way

### How We Approach Problems

**1. Diagnose before prescribing.**
Don't recommend a solution until you understand the problem. If a client's leads are down, look at the data before assuming it's the ads. It might be call tracking, seasonality, or the landing page.

**2. Simple over clever.**
The best solution is usually the simplest one that works reliably. Avoid complex setups that require constant maintenance unless the complexity delivers a clear, measurable advantage.

**3. Document as you go.**
If you have to figure something out, document what you learned. The next person — or future you — will thank you. Undocumented knowledge is a liability.

**4. Measure everything that matters, report honestly.**
We track leads, not just clicks. We track conversions, not just traffic. And when numbers are down, we say so and explain why, rather than burying it in a chart.

**5. Client success is our KPI.**
Internal metrics (hours logged, tasks completed) are inputs. The output is: did the client get more leads, more sales, more calls? That's what we optimize for.

### Communication Philosophy

- Say what you'll do. Do what you said. Report back.
- Short emails beat long emails. Long emails beat no emails.
- "I don't know, but I'll find out" is always an acceptable answer.
- Never make a client feel dumb for asking a question.

### Quality Bar

We ship work we're proud to put our name on. If you're about to deliver something and you wouldn't want Josh to see it without warning, it's not ready. Ask for a review, give it one more pass, or flag the issue.

### The Small Agency Advantage

We move faster than big agencies. We know our clients by name. We can pick up the phone. We make decisions in hours, not weeks. This is our edge — protect it. Don't create bureaucracy where it isn't needed, and don't let process become a substitute for thinking.

---

## Appendix A: Key File Locations

| What | Where |
|------|-------|
| This playbook | `/Users/joshuakimmes/Claude/_ops/team-hub/TEAM-PLAYBOOK.md` |
| ClickUp workspace structure | `/Users/joshuakimmes/Claude/_ops/team-hub/clickup/workspace-structure.md` |
| ClickUp task templates | `/Users/joshuakimmes/Claude/_ops/team-hub/clickup/task-templates.md` |
| n8n workflow blueprints | `/Users/joshuakimmes/Claude/_ops/team-hub/n8n-workflows/` |
| Site audit tool | `/Users/joshuakimmes/Claude/_tools/site-audit/` |
| Google Ads builder | `/Users/joshuakimmes/Claude/_tools/google-ads/` |
| Content automation | `/Users/joshuakimmes/Claude/_internal/content/` |
| Home service site templates | `/Users/joshuakimmes/Claude/_templates/home-service-websites/` |
| SOPs | `/Users/joshuakimmes/Claude/_ops/team-hub/SOPs/` |

## Appendix B: Key URLs

| What | URL |
|------|-----|
| BND Website | https://bearnorthdigital.com |
| n8n Cloud | https://bearnorth.app.n8n.cloud |
| ClickUp | https://app.clickup.com |
| Flywheel | https://getflywheel.com |
| WhatConverts | https://app.whatconverts.com |
| Fireflies | https://app.fireflies.ai |
| GitHub | https://github.com/bearnorthdigital |

---

*This playbook is a living document. When you find something that's out of date or missing, update it. Keeping this document accurate is everyone's responsibility.*
