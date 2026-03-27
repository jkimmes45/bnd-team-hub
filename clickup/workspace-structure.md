# Bear North Digital — ClickUp Workspace Structure

> Last updated: 2026-03-26
> This document defines the canonical ClickUp workspace hierarchy, custom fields, status workflows, and automation rules for Bear North Digital.

---

## Overview

BND's ClickUp workspace is organized into **Spaces**. Each active client gets their own Space. Internal agency work lives in the **Bear North Digital (Internal)** Space.

---

## Space: Bear North Digital (Internal)

**Purpose:** All internal agency operations, admin, team tasks, and non-client deliverables.

| List | Purpose |
|------|---------|
| Tasks | Day-to-day team tasks not tied to a specific client |
| Projects | Agency-level initiatives (tool builds, process improvements, automation) |
| Team | HR, onboarding, team meetings, performance check-ins |
| Admin | Billing, contracts, vendor management, subscriptions |
| Leads & Proposals | Sales pipeline, outreach, proposal tracking |
| New Clients | Intake queue — tasks created automatically by n8n intake webhook |

---

## Space: [Client Name] (one Space per client)

**Naming convention:** Client name as it appears in the contract, e.g. "Caster Central", "Lucas Concrete".

Each client Space contains the following Folders and Lists:

---

### Folder: Website Build

| List | Purpose |
|------|---------|
| Design | Wireframes, mockups, Figma reviews, client design approvals |
| Development | WordPress/Shopify build tasks, theme work, plugin config |
| Content | Copywriting, page content, media uploads |
| QA | Cross-browser testing, mobile QA, form testing, link checks |
| Launch | DNS cutover, staging → production push, post-launch checklist |

**Status workflow:** `Backlog → In Progress → Client Review → Revisions → Approved → Complete`

---

### Folder: Google Ads

| List | Purpose |
|------|---------|
| Setup | Account creation, billing, conversion tracking, campaign build |
| Active Campaigns | Running campaign monitoring tasks |
| Optimization | Bid adjustments, negative keywords, ad copy tests, extensions |
| Reporting | Monthly performance report tasks |

**Status workflow:** `Backlog → Building → Active → Paused → Complete`

---

### Folder: SEO

| List | Purpose |
|------|---------|
| Audit | Monthly SEO audit tasks (auto-created by n8n scheduler) |
| On-Page | Title tag, meta, H-tag, schema, internal linking tasks |
| Content | Blog posts, service page expansions, landing pages |
| Link Building | Outreach tasks, citation building, press |
| Reporting | Monthly SEO report tasks |

**Status workflow:** `Backlog → In Progress → Review → Delivered → Monitoring`

---

### Folder: Shopify

| List | Purpose |
|------|---------|
| Theme Build | Theme customization, section development, Liquid templates |
| Apps & Config | App installs, config, third-party integrations |
| Product Data | Product uploads, collections, metafields |
| CRO | Conversion optimization tasks, A/B tests |
| Reporting | Monthly Shopify/revenue reporting tasks |

**Status workflow:** `Backlog → In Progress → Client Review → Revisions → Approved → Complete`

---

### Folder: Monthly Reporting

| List | Purpose |
|------|---------|
| [Month Year] | Rolling monthly report — e.g. "March 2026". New list created each month. Tasks auto-created by n8n weekly-reporting-trigger workflow. |

**Naming convention for lists:** `MMM YYYY` (e.g. "Mar 2026")

**Status workflow:** `Backlog → In Progress → Review → Sent → Archived`

---

### List: Leads (at Space level, no Folder)

Auto-populated by the n8n WhatConverts lead notification workflow.

| Field | Notes |
|-------|-------|
| Lead source (Google Ads / Organic / Direct / Other) | Tagged automatically |
| Lead type (Call / Form / Chat) | From WhatConverts payload |
| Status | New → Contacted → Converted → Lost |

---

## Custom Fields (Standard Across All Client Spaces)

Apply these custom fields at the **Space** level so they inherit to all Folders and Lists.

| Field Name | Type | Options / Notes |
|------------|------|----------------|
| Client Name | Text | Auto-populated on task creation |
| Service Type | Dropdown | Web Build, Google Ads, SEO, Shopify, Content, Reporting |
| Priority | Dropdown | P1 Critical, P2 High, P3 Medium, P4 Low |
| Estimated Hours | Number | Decimal allowed |
| Actual Hours | Number | Updated when logging time |
| Due Date | Date | Appears in List and Calendar views |
| Assigned To | People | Supports multiple assignees |
| Status | Dropdown | See per-workflow status values above |
| Client Approval | Checkbox | Check when client has signed off |
| Billable | Checkbox | Check for billable tasks (feeds time reporting) |
| Sprint / Week | Text | Optional: used for sprint planning (e.g. "W13 2026") |
| Notes | Long Text | Internal notes, links to reference docs |

---

## Status Workflows (Detail)

### Web Build & Shopify
```
Backlog → In Progress → Client Review → Revisions → Approved → Complete
```
- **Backlog:** Not yet started. May be unassigned.
- **In Progress:** Actively being worked.
- **Client Review:** Delivered to client for feedback. Clock paused on our side.
- **Revisions:** Client feedback received, revisions in progress.
- **Approved:** Client has given written/verbal approval.
- **Complete:** Live or fully delivered.

### Google Ads
```
Backlog → Building → Active → Paused → Complete
```
- **Building:** Campaign structure being built, not yet live.
- **Active:** Campaign is live and running.
- **Paused:** Campaign temporarily paused (seasonal, budget, etc.).

### SEO
```
Backlog → In Progress → Review → Delivered → Monitoring
```
- **Review:** Internal QA before delivery to client.
- **Delivered:** Report or deliverable sent to client.
- **Monitoring:** Ongoing watch — no active work, just tracking results.

### Monthly Reporting
```
Backlog → In Progress → Review → Sent → Archived
```
- **Sent:** Report delivered to client (email, PDF, Google Slides).
- **Archived:** Moved to archive list after 90 days.

---

## ClickUp Automation Rules

Set these up under **Space Settings → Automations** for each client Space.

### Automation 1 — Client Review Notification
- **Trigger:** Task status changes to "Client Review"
- **Action:** Notify assignee + notify Space owner (Josh)
- **Message:** "Task '{{task.name}}' has moved to Client Review. Await client feedback."

### Automation 2 — Overdue Escalation
- **Trigger:** Due date passes AND status is not "Complete" AND status is not "Archived"
- **Action:** Change priority to "P1 Critical" + notify assignee
- **Message:** "OVERDUE: '{{task.name}}' was due on {{task.dueDate}}. Escalated to P1."

### Automation 3 — Monthly Report Due Date
- **Trigger:** Task created in any "Monthly Reporting" list
- **Action:** Set due date to the 5th of the current month
- **Note:** If created after the 5th, set to 5th of next month.

### Automation 4 — New Lead Assignment
- **Trigger:** Task created in "Leads" list (from n8n webhook)
- **Action:** Assign to Josh + set status to "Backlog" + notify Josh
- **Message:** "New lead received: '{{task.name}}'"

### Automation 5 — Completed Task Time Log Reminder
- **Trigger:** Task status changes to "Complete"
- **Condition:** Actual Hours field is empty
- **Action:** Notify assignee
- **Message:** "Please log your actual hours on '{{task.name}}' before closing."

---

## Views to Configure in Each Client Space

| View | Type | Filter |
|------|------|--------|
| Active Work | List | Status not in [Backlog, Complete, Archived] |
| This Week | Calendar | Due date = this week |
| Client Approvals Needed | List | Status = Client Review |
| All Tasks Board | Board | Grouped by Status |
| Billable Hours | List | Billable = checked, grouped by Service Type |
| Monthly Reports | List | Service Type = Reporting |

---

## Folder / Space Naming Conventions

- **Spaces:** `[Client Name]` — Title Case, matches contract name
- **Folders:** Consistent names from the list above — do not rename per client
- **Lists inside Folders:** Use the standard list names; only "Monthly Reporting" lists get date suffixes
- **Tasks:** `[Action verb] + [specific deliverable]`, e.g. "Write homepage headline copy" not "Homepage"
- **Subtasks:** Granular checklist items that belong to a parent task

---

## Integrations Connected to ClickUp

| Source | Method | What It Creates |
|--------|--------|----------------|
| n8n (Intake Webhook) | API | Task in "New Clients" list |
| n8n (WhatConverts) | API | Task in client "Leads" list |
| n8n (Fireflies) | API | Action item tasks after meetings |
| n8n (Weekly Reporting) | API | Monthly report prep tasks |
| n8n (Site Audit Scheduler) | API | Monthly SEO audit tasks |
| n8n (Content Calendar) | API | Content publishing tasks |

---

## Client Space Setup Checklist (New Client Onboarding)

When a new client Space needs to be created in ClickUp:

- [ ] Create Space named after client
- [ ] Apply standard custom fields at Space level
- [ ] Create folders: Website Build / Google Ads / SEO / Shopify (as applicable)
- [ ] Create standard lists inside each folder
- [ ] Set up status workflows per folder type
- [ ] Configure Automation Rules 1–5
- [ ] Add Client Name to Active Clients Google Sheet (triggers reporting workflows)
- [ ] Add ClickUp List IDs to Google Sheet columns for n8n routing
- [ ] Set default view to "Active Work"
- [ ] Invite client as Guest (view-only on approved lists only)
