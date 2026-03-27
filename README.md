# Bear North Digital — Team Hub

Central infrastructure repo for the BND web dev team. Contains SOPs, ClickUp templates, n8n workflow blueprints, slash commands, and the team playbook.

## Structure

```
team-hub/
├── SOPs/                    # Standard Operating Procedures
│   ├── 01-new-client-onboarding.md
│   ├── 02-wordpress-site-build.md
│   ├── 03-seo-audit-delivery.md
│   ├── 04-google-ads-launch.md
│   ├── 05-content-delivery.md
│   ├── 06-shopify-build.md
│   ├── 07-client-reporting.md
│   └── 08-client-handoff.md
├── n8n-workflows/           # Importable n8n workflow JSON files
│   ├── client-intake-webhook.json
│   ├── weekly-reporting-trigger.json
│   ├── lead-notification.json
│   ├── meeting-to-tasks.json
│   ├── site-audit-scheduler.json
│   └── content-publishing-reminder.json
├── clickup/                 # ClickUp workspace templates
│   ├── workspace-structure.md
│   └── task-templates.md
└── TEAM-PLAYBOOK.md         # Full team reference guide
```

## Quick Links

- **New client?** → `SOPs/01-new-client-onboarding.md` + `/new-client` slash command
- **Building a site?** → `SOPs/02-wordpress-site-build.md` + `/site-build` slash command
- **Running an audit?** → `SOPs/03-seo-audit-delivery.md` + `/audit-client` slash command
- **Launching ads?** → `SOPs/04-google-ads-launch.md` + `/ads-launch` slash command
- **Monthly report?** → `SOPs/07-client-reporting.md` + `/monthly-report` slash command

## Slash Commands (installed globally)

| Command | Purpose |
|---------|---------|
| `/new-client` | Scaffold new client folder + ClickUp setup |
| `/site-build` | WordPress build checklist walkthrough |
| `/audit-client` | Run site audit + generate remediation roadmap |
| `/ads-launch` | Google Ads campaign structure generator |
| `/monthly-report` | Client report generator |
| `/content-brief` | SEO content brief creator |

## n8n Workflows — Import Steps

1. Open [bearnorth.app.n8n.cloud](https://bearnorth.app.n8n.cloud)
2. Go to Workflows → Import
3. Paste or upload the JSON from `n8n-workflows/`
4. Set credentials (Gmail, Google Sheets, ClickUp, Webhook URLs)
5. Set workflow variables (see notes in each JSON)
6. Activate

## Last Updated
March 2026
