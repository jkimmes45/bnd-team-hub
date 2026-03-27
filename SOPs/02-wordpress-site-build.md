# SOP 02 — WordPress / Bricks Builder Site Build

**Last Updated:** March 2026
**Owner:** Web Developer
**Applies To:** All WordPress builds using Bricks Builder + ACSS

---

## Overview

This SOP covers the full lifecycle of a WordPress site build: Local setup through staging push and client QA. All BND WordPress builds use Bricks Builder as the page builder, ACSS for utility-class styling, and Rank Math for SEO. Multi-location home service sites additionally use JetEngine for CPT-based location pages.

---

## Phase 1: Local by Flywheel Setup

### Create the Local Site

1. Open Local by Flywheel
2. Click **+ Create new site**
3. Site name: `{client-name}` (lowercase, hyphens — no spaces)
4. Choose **Custom** environment:
   - PHP: **8.2**
   - Web server: **nginx**
   - MySQL: **8.0**
5. Set WordPress username: `admin`, password: use secure generated password
6. Click **Add Site**

### Post-Creation Configuration

```bash
# Note the site path — will be:
# ~/Local Sites/{client-name}/app/public/

# Note the MySQL socket path for any direct DB work:
# ~/Library/Application Support/Local/run/{socket-run-id}/mysql/mysqld.sock
```

7. Open site in browser, log in to wp-admin
8. Set permalink structure: **Post name** (`/%postname%/`)
9. Set timezone: **America/Chicago** (or client's local timezone)
10. Delete default plugins: Hello Dolly, Akismet (if not needed)
11. Delete default themes: Twenty Twenty-One, Twenty Twenty-Two, etc. Keep only the active theme.

### wp-config.php Memory Settings

Add to `wp-config.php` before the `/* That's all, stop editing! */` line:

```php
@ini_set('memory_limit', '256M');
define('WP_MEMORY_LIMIT', '256M');
define('WP_MAX_MEMORY_LIMIT', '512M');
```

---

## Phase 2: Required Plugins

Install in this order. Activate each before installing the next.

| Plugin | Purpose | License Required |
|---|---|---|
| Bricks Builder | Page builder | Yes — BND agency license |
| ACSS (Automatic.css) | Utility class system | Yes — BND license |
| JetEngine | CPTs, dynamic data, query builder | Yes — BND license (multi-location sites only) |
| Rank Math SEO | On-page SEO, schema, sitemap | Free (Pro for advanced schema) |
| WP Rocket | Caching and performance | Yes — BND license |
| Gravity Forms | Contact forms, lead capture | Yes — BND license |
| UpdraftPlus | Backups | Free (or client's preferred backup solution) |

### Bricks Builder Configuration

After activating Bricks:
1. Go to **Bricks > Settings**
2. Set builder mode to **Bricks** (not Classic)
3. Under **Post Types**, enable all post types that will use Bricks (pages, posts, any CPTs)
4. Under **Templates**, confirm global templates (header, footer) are enabled
5. License: activate with BND agency license key

### ACSS Configuration

1. Go to **Automatic CSS > Dashboard**
2. Configure brand colors: copy hex values from client brand guide
3. Set base font size and font family to match brand
4. Generate the stylesheet — confirm it loads in the browser dev tools

---

## Phase 3: Template Selection

Navigate to: `~/Claude/_templates/home-service-websites/`

Templates available by vertical:
- `hvac/` — HVAC, heating and cooling
- `roofing/` — Roofing contractors
- `plumbing/` — Plumbers
- `landscaping/` — Lawn and landscaping
- `garage-doors/` — Garage door services
- `general-contractor/` — General home services

### Template Import Steps

1. Copy the appropriate vertical folder to `~/Claude/_clients/{client-name}/wordpress/`
2. Review the copy guide in `{vertical}/copy-guide.md` before building
3. Import the Bricks template JSON files:
   - In Local, go to wp-admin > Bricks > Templates > Import
   - Import header, footer, and page templates
4. Review the `website-automation/` boilerplate in `_templates/website-automation/` for any shared components (blog loop, form sections, etc.)

---

## Phase 4: Page Build Order

Build in this sequence. Each page depends on the previous for internal linking.

1. **Home** — establish hero, services overview, trust signals, CTA
2. **Primary Service Pages** (one per core service, e.g., "AC Repair", "Furnace Installation")
3. **Location Pages** — if multi-location (see Phase 6 for JetEngine approach)
4. **About** — company story, team, trust elements
5. **Contact** — Gravity Forms contact form, map embed, phone/email
6. **Blog** — archive template + single post template
7. **Privacy Policy / Terms** — use client-provided or generate from template
8. **404 Page** — custom design, link back to home and key services

### Per-Page Build Checklist

For each page:
- [ ] H1 set (one per page, contains primary keyword)
- [ ] Meta title set in Rank Math (50–60 characters)
- [ ] Meta description set in Rank Math (140–160 characters)
- [ ] All images have alt text
- [ ] Internal links to at least 2 other pages
- [ ] CTA present (phone number or form)
- [ ] Mobile layout reviewed at 375px and 768px
- [ ] Page speed check (no render-blocking scripts above the fold)

---

## Phase 5: Bricks Component Usage

Use Bricks **global elements** (synced elements) for repeated components. Never duplicate-and-edit.

**Components to build as global elements:**
- Site header (nav + phone number)
- Site footer (links, address, copyright)
- Service card (icon + title + short description + link)
- CTA banner (headline + subhead + button)
- Testimonial card (quote + name + rating)
- Review stars strip (aggregate rating display)

**Creating a global element:**
1. Build the element in the Bricks editor
2. Right-click > **Save as Template** > enable **Global**
3. Name it descriptively: `global-header`, `cta-banner-orange`, etc.
4. Insert in other pages via **Templates** panel — it will stay in sync

---

## Phase 6: JetEngine CPT Setup (Multi-Location Sites)

Reference implementation: Advantage Air — 5 cities × 8 services = 40 location pages.

### Step 1: Define CPTs

In JetEngine > Post Types, create:

```
CPT: service-location
Slug: service-location
Labels: Service Location / Service Locations
Supports: title, editor, thumbnail, excerpt
```

Repeat for each service type if services need their own CPT (e.g., `hvac-service`, `plumbing-service`).

### Step 2: Create Custom Fields (Meta Boxes)

In JetEngine > Meta Boxes, create a meta box attached to `service-location`:

| Field Label | Field Name | Type |
|---|---|---|
| City | city | Text |
| State | state | Text |
| Service Name | service_name | Text |
| Service Description | service_description | Textarea |
| Phone Number | phone_number | Text |
| Schema Address | schema_address | Text |
| Latitude | lat | Text |
| Longitude | lng | Text |

### Step 3: Create Location Posts

Create one post per city × service combination:
- Title format: `{Service} in {City}, {State}` — e.g., "AC Repair in Duluth, MN"
- Slug format: `{service}-{city}` — e.g., `ac-repair-duluth`
- Fill all custom fields

For bulk creation, use the hub-builder tool:

```bash
cd ~/Claude/_tools/hub-builder/
python3 main.py --client {client-name} --cities "City1,City2,City3" --services "Service1,Service2"
```

### Step 4: Build the Dynamic Template

1. In Bricks, create a new Template: type = **Single** (for `service-location` CPT)
2. Use JetEngine dynamic tags to pull field values:
   - `{jet_engine_field:city}` — city name
   - `{jet_engine_field:service_name}` — service name
   - `{jet_engine_field:phone_number}` — phone
3. Build the page layout using these dynamic tags
4. Assign the template condition: Post Type = `service-location`

### Step 5: mu-plugin — Repeater Field Sync

If using JetEngine repeater fields, add the repeater sync mu-plugin to flatten repeater data for queries.

Create file: `wp-content/mu-plugins/repeater-sync.php`

```php
<?php
/**
 * Repeater Field Sync — Bear North Digital
 * Flattens JetEngine repeater field data into individual meta keys
 * for use in WP_Query meta_query arguments.
 *
 * Pattern from: Advantage Air implementation (advantage-repeater-sync.php)
 */

add_action('save_post', 'bnd_sync_repeater_fields', 20, 2);

function bnd_sync_repeater_fields($post_id, $post) {
    if (defined('DOING_AUTOSAVE') && DOING_AUTOSAVE) return;
    if (!in_array($post->post_type, ['service-location'])) return; // update CPT slugs as needed

    $repeater = get_post_meta($post_id, 'your_repeater_field_name', true); // update field name
    if (!is_array($repeater)) return;

    // Delete old flattened keys
    $existing = get_post_meta($post_id);
    foreach ($existing as $key => $val) {
        if (strpos($key, 'sync_') === 0) {
            delete_post_meta($post_id, $key);
        }
    }

    // Write flattened keys
    foreach ($repeater as $index => $row) {
        foreach ($row as $field => $value) {
            update_post_meta($post_id, "sync_{$field}_{$index}", $value);
        }
    }
}
```

Update the CPT slug and repeater field name to match the actual implementation.

---

## Phase 7: SEO Setup Checklist

### Rank Math Configuration

- [ ] Go to Rank Math > Setup Wizard — run the setup for "Advanced" mode
- [ ] Connect Google Search Console in Rank Math settings
- [ ] Sitemap: enable XML sitemap, include all public post types and taxonomies
- [ ] Enable `robots.txt` editor — confirm no `Disallow: /` on production (check this before launch)
- [ ] Set default meta title pattern: `%title% | %sitename%`
- [ ] Set default meta description: leave blank (force per-page entry)

### Schema Setup

- [ ] Global schema: LocalBusiness (or more specific sub-type: `HVACBusiness`, `Plumber`, etc.)
- [ ] Add to functions.php or a plugin — do not rely on Rank Math free for full LocalBusiness schema:

```php
add_action('wp_footer', 'bnd_localbusiness_schema');
function bnd_localbusiness_schema() {
    if (!is_front_page()) return;
    $schema = [
        '@context' => 'https://schema.org',
        '@type'    => 'LocalBusiness', // replace with specific type
        'name'     => get_bloginfo('name'),
        'url'      => home_url(),
        'telephone'=> '', // pull from ACF/options or hardcode
        'address'  => [
            '@type'          => 'PostalAddress',
            'streetAddress'  => '',
            'addressLocality'=> '',
            'addressRegion'  => '',
            'postalCode'     => '',
        ],
    ];
    echo '<script type="application/ld+json">' . wp_json_encode($schema) . '</script>';
}
```

- [ ] Service pages: add Service schema (via Rank Math schema builder or manual JSON-LD)
- [ ] FAQ pages: add FAQPage schema
- [ ] Blog posts: add Article schema

### Rank Math Per-Page SEO Targets

For each page, set in Rank Math sidebar:
- Focus keyword
- Title (50–60 chars)
- Description (140–160 chars)
- Schema type

---

## Phase 8: Staging → Production Deployment

### Push from Local to Flywheel Staging

1. In Local, click **Connect** (Flywheel integration)
2. Select the site > **Push to Flywheel**
3. Choose the existing Flywheel site or create new
4. Push: files + database
5. After push completes, visit the staging URL and verify:
   - [ ] Homepage loads
   - [ ] All pages accessible
   - [ ] Forms submit (check Gravity Forms entries)
   - [ ] No broken images
   - [ ] WP Rocket not caching staging (check WP Rocket settings — disable caching for staging)

### Push from Staging to Production

After client approval:
1. In Flywheel dashboard, click **Push to Live**
2. Confirm domain DNS is pointing to Flywheel
3. Enable SSL: Flywheel dashboard > SSL > Enable
4. After push:
   - [ ] Search and replace staging URL → production URL in DB (use Better Search Replace plugin)
   - [ ] Flush WP Rocket cache
   - [ ] Verify Rank Math sitemap at `{domain}/sitemap_index.xml`
   - [ ] Submit sitemap to Google Search Console
   - [ ] Verify GA4 tracking fires (use Realtime report)
   - [ ] Remove Better Search Replace plugin after use
   - [ ] Set up Flywheel nightly backups

---

## Phase 9: QA Checklist Before Client Review

### Functionality
- [ ] All navigation links work (no 404s)
- [ ] All forms submit and send notification emails
- [ ] Phone numbers are clickable (tel: links) on mobile
- [ ] All external links open in new tab with `rel="noopener noreferrer"`
- [ ] 404 page is custom-designed (not default WP 404)

### Visual / Layout
- [ ] Site reviewed at 375px (iPhone SE), 768px (tablet), 1280px, 1920px
- [ ] No text overflow or horizontal scroll at any breakpoint
- [ ] Images are not stretched or pixelated
- [ ] Consistent button styles site-wide
- [ ] Brand colors match approved palette

### SEO
- [ ] All pages have unique meta titles and descriptions
- [ ] All images have alt text
- [ ] H1 present (exactly one) on every page
- [ ] Internal linking present on all service pages
- [ ] XML sitemap accessible and valid
- [ ] No `noindex` tags on pages that should be indexed

### Performance
- [ ] WP Rocket caching enabled
- [ ] Images in WebP format (convert before upload)
- [ ] No render-blocking scripts (check Chrome DevTools > Lighthouse)
- [ ] Google PageSpeed Insights score: target 80+ mobile, 90+ desktop

### Tracking
- [ ] GA4 pageview tracking confirmed
- [ ] GA4 conversion events confirmed (form submit, phone click)
- [ ] WhatConverts tracking number active and receiving calls
- [ ] Google Ads conversion tag firing (if ads running)
