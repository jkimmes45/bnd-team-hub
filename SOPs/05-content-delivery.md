# SOP 05 — Content Delivery

**Last Updated:** March 2026
**Owner:** Content Strategist
**Applies To:** All blog content and content retainer engagements

---

## Overview

BND's content workflow moves from strategic brief creation through AI-assisted drafting, editorial review, SEO optimization, and scheduled publishing. The minimum output for content retainer clients is one blog post per week, published Mondays at 8AM.

---

## Phase 1: Content Brief Creation

### When to Write a Brief

Write a brief for every post before any writing begins. Briefs are required — no draft without an approved brief.

### Using the Content Brief Slash Command

In a Claude Code session, use the `/content-brief` command:

```
/content-brief
```

Provide the following inputs when prompted:
- Target keyword (primary)
- Secondary keywords (2–4)
- Client business and service context
- Competitor URLs to analyze (2–3 top-ranking pages)
- Target word count (typically 1,200–2,000 words for home service blogs)
- Audience (homeowners, business owners, etc.)
- CTA goal (call, form, service page link)

### Brief Components

Every brief must include:

| Section | Description |
|---|---|
| Working title | H1 candidate with primary keyword |
| Search intent | Informational / Navigational / Commercial / Transactional |
| Target keyword | Primary keyword + monthly search volume |
| Secondary keywords | Supporting terms to include naturally |
| Audience | Who is reading this and what do they need? |
| Outline | H2s and H3s with brief notes on each section |
| Competitor analysis | What the top 3 results cover that we must address |
| Internal links | 2–3 existing pages to link to |
| CTA | What action should the reader take? |
| Schema type | Article, HowTo, FAQPage |
| Meta description draft | 140–160 character summary |

### Brief Approval

Send brief to client or internal reviewer before drafting. If no feedback within 3 business days, proceed with draft.

Save brief to: `~/Claude/_clients/{client-name}/content/briefs/{slug}-brief.md`

---

## Phase 2: Sparkle App — Content Generation

The Sparkle app handles AI-assisted first-draft generation.

**Location:** `~/Claude/_internal/content/` (sparkle app)

### Running Sparkle

```bash
cd ~/Claude/_internal/content/

# Generate a blog post draft from a brief file
python3 sparkle.py --brief briefs/{slug}-brief.md --output drafts/{slug}-draft.md

# Optional: specify tone
python3 sparkle.py --brief briefs/{slug}-brief.md --tone "conversational, helpful, authoritative" --output drafts/{slug}-draft.md
```

### What Sparkle Produces

- Full draft in Markdown format
- Headings matching the brief outline
- Target keyword integrated (title, H1, first paragraph, at least 2 body sections)
- CTA section at end
- Suggested meta description
- Estimated word count in header comment

### Sparkle Output Location

Save output to: `~/Claude/_clients/{client-name}/content/drafts/{slug}-draft.md`

---

## Phase 3: De-AI-ify Process

Every Sparkle-generated draft must go through editorial review and de-AI-ification before publishing. AI-generated content that reads as AI will hurt SEO and erode client credibility.

### What "AI Writing" Sounds Like — Red Flags

Watch for and eliminate:
- Opening with "In today's fast-paced world..." or any broad generalization
- Hollow transition phrases: "It's important to note that...", "It's worth mentioning..."
- Over-use of "comprehensive," "crucial," "vital," "seamless," "transformative"
- Generic listicles without specific, useful detail
- Filler paragraphs that restate what was just said
- Passive voice without purpose
- Bulleted lists where sentences would be stronger
- Ending with "In conclusion, X is important for Y" — just stop writing when done

### De-AI-ify Checklist

- [ ] Read the full draft aloud — does it sound like a real person speaking?
- [ ] Replace every AI cliche phrase (see list above)
- [ ] Add at least one specific, concrete detail per major section (a stat, a cost, a name, a process step)
- [ ] Shorten sentences that run more than 25 words
- [ ] Add a unique POV or opinion somewhere in the post — "In our experience..." or "The thing most {service} guides miss is..."
- [ ] Vary sentence length — mix short punchy sentences with longer explanatory ones
- [ ] Ensure the intro hooks within the first 2 sentences — if it doesn't grab you, rewrite it

### Originality Check

Run the final draft through Originality.ai or similar before publishing:
- Aim for AI detection score: < 20% AI-flagged
- Aim for plagiarism score: < 5% matched

---

## Phase 4: SEO Optimization Checklist

Apply before handing off for publishing.

### Keyword Integration

- [ ] Primary keyword in:
  - [ ] H1 (exact or close variant)
  - [ ] First 100 words of body content
  - [ ] At least 1 H2
  - [ ] Meta description
  - [ ] At least one image alt text
- [ ] Secondary keywords distributed naturally throughout body content (not forced)
- [ ] No keyword stuffing — primary keyword density should not exceed 2% of total word count

### Headings Structure

- [ ] One H1 only (must match or be very close to the target title/keyword)
- [ ] H2s cover major topic sections (use secondary keywords here)
- [ ] H3s for sub-points within H2 sections
- [ ] No heading skips (no jumping from H1 to H3 without H2)

### Meta Description

- [ ] 140–160 characters
- [ ] Contains primary keyword
- [ ] Reads as a genuine summary — not keyword stuffing
- [ ] Ends with a soft CTA or benefit statement

### Internal Links

- [ ] Minimum 2 internal links to existing pages on the site
- [ ] Anchor text is descriptive (not "click here" or "read more")
- [ ] Link to a primary service page if the post is service-adjacent
- [ ] Link to at least one other blog post (if 2+ posts exist)

### Image Alt Text Standards

Every image must have alt text. Follow these rules:

| Image Type | Alt Text Formula |
|---|---|
| Hero/feature image | Descriptive — what is literally shown, include keyword if natural |
| Infographic / diagram | Short description of what the image conveys |
| People / team photos | "Person's name or role — context" e.g. "HVAC technician repairing air conditioner" |
| Logos / icons | Brand name or icon purpose — not "logo" alone |
| Decorative images | If truly decorative, use `alt=""` (empty alt, not missing alt) |

Alt text must not:
- Be the same as the filename
- Start with "image of" or "photo of"
- Stuff keywords: "best HVAC repair Minneapolis MN cheap" is not alt text
- Exceed 125 characters

### Schema Markup

For blog posts, add Article schema. In Rank Math:
1. Open the post in the editor
2. Rank Math sidebar > Schema > Article
3. Confirm: Article type, published date, author

For how-to posts, use HowTo schema. For FAQ sections, use FAQPage schema (Rank Math supports this natively).

---

## Phase 5: Publishing Workflow

### Draft → Review → Schedule

```
Brief Approved
    │
    ▼
Sparkle Draft Generated
    │
    ▼
Editorial Review + De-AI-ify
    │
    ▼
SEO Optimization (Phase 4 checklist complete)
    │
    ▼
Internal Review (QA Pass)
    │
    ▼
Client Review (if required by contract)
    │
    ▼
Revisions Applied
    │
    ▼
Published / Scheduled in WordPress
```

### WordPress Publishing Steps

1. Create new post in WordPress
2. Paste content from the draft Markdown file — use the **Text** editor tab in WordPress, or convert to HTML first
3. Assign:
   - [ ] Category (must match existing site taxonomy — do not create new categories without approval)
   - [ ] Tags (2–5 relevant tags)
   - [ ] Featured image (1200×628px recommended, WebP format)
   - [ ] Author (use real staff member name, not "admin")
4. Set Rank Math SEO:
   - [ ] Focus keyword
   - [ ] Meta title
   - [ ] Meta description
   - [ ] Schema type
5. Set publish date/time: **Monday at 8:00 AM** (client's local time)
6. Click **Schedule** (not Publish now — unless urgent)

### Blog Schedule

- Frequency: minimum 1 post per week
- Day: Monday
- Time: 8:00 AM (client local time)
- Plan 4 weeks ahead: have at least 2 posts in draft at all times
- Maintain a 90-day content calendar in ClickUp

### Content Calendar in ClickUp

For each content retainer client, maintain a List in ClickUp: `Content > Published/Scheduled`

Task per post:
- Title: working headline
- Due date: Monday publish date
- Status: Brief | Draft | Review | Scheduled | Published
- Custom fields: Target keyword, Word count, Author

---

## Phase 6: Quality Control Before Each Post Goes Live

Final pass — do not skip:

- [ ] Read the entire post as a reader, not an editor
- [ ] All links work (no broken internal or external links)
- [ ] Featured image looks correct on desktop and mobile (check WordPress preview)
- [ ] No placeholder text remains (`{CLIENT_NAME}`, `TBD`, `[ADD STAT HERE]`)
- [ ] Categories and tags applied
- [ ] Rank Math score: aim for 80+ (green)
- [ ] Scheduled date and time confirmed
- [ ] Post URL slug reviewed — should be short and keyword-focused, e.g. `/blog/ac-repair-cost/` not `/blog/how-much-does-it-cost-to-repair-an-air-conditioner-in-minneapolis/`
