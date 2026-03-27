# SOP 06 — Shopify Theme Build

**Last Updated:** March 2026
**Owner:** Shopify Developer
**Applies To:** All Shopify custom theme builds and significant theme customizations

---

## Overview

BND builds Shopify themes in Liquid, using Shopify CLI for local development and theme pushing. Reference implementations are in `~/Claude/_clients/caster-central/shopify-theme/`. Skill references live in `~/Claude/_reference/shopify/`.

---

## Phase 1: Shopify CLI Setup

### Install / Verify CLI

```bash
# Check if already installed
shopify version

# Install via Homebrew (if not installed)
brew tap shopify/shopify
brew install shopify-cli

# Verify
shopify version
# Should output: 3.x.x or higher
```

### Authenticate

```bash
# Log in to the client's Shopify store
shopify auth login --store {client-store}.myshopify.com
```

This opens a browser — log in with the Shopify admin credentials for the client's store.

### Initialize Local Theme Development

```bash
# Navigate to the project folder
cd ~/Claude/_clients/{client-name}/shopify-theme/

# Pull the current live theme (for customization work)
shopify theme pull --store {client-store}.myshopify.com

# OR: Clone the BND base theme / Dawn (for new builds)
shopify theme init {theme-name} --clone-url https://github.com/Shopify/dawn
cd {theme-name}
```

### Start Local Dev Server

```bash
shopify theme dev --store {client-store}.myshopify.com
```

This starts a local preview server with hot reload. The terminal will output a preview URL — open it in Chrome.

---

## Phase 2: Theme File Structure

Every Shopify theme follows this directory structure:

```
theme/
  assets/          # CSS, JS, image files, fonts
  config/          # settings_schema.json, settings_data.json
  layout/          # theme.liquid (main layout), password.liquid
  locales/         # Translation files (en.default.json, etc.)
  sections/        # Reusable section files (.liquid)
  snippets/        # Small reusable Liquid partials (.liquid)
  templates/       # Page type templates (JSON or .liquid)
    customers/     # Customer account templates
```

### Key Files

| File | Purpose |
|---|---|
| `layout/theme.liquid` | Master layout — wraps every page. `{{ content_for_layout }}` is where page content renders |
| `config/settings_schema.json` | Defines Theme Editor (Customizer) settings |
| `config/settings_data.json` | Stores current Customizer settings values |
| `sections/header.liquid` | Site header — nav, logo, cart icon |
| `sections/footer.liquid` | Site footer — links, copyright, social icons |
| `templates/index.json` | Homepage template — defines which sections appear and in what order |
| `templates/product.json` | Product page template |
| `templates/collection.json` | Collection (category) page template |

---

## Phase 3: Liquid Templating Patterns

### Output Variables

```liquid
{{ product.title }}
{{ product.price | money }}
{{ product.featured_image | img_url: '800x' | img_tag }}
{{ page.content }}
{{ shop.name }}
```

### Control Flow

```liquid
{% if product.available %}
  <button>Add to Cart</button>
{% else %}
  <button disabled>Sold Out</button>
{% endif %}

{% for variant in product.variants %}
  <option value="{{ variant.id }}">{{ variant.title }}</option>
{% endfor %}
```

### Rendering Sections and Snippets

```liquid
{%- render 'product-card', product: product -%}
{%- render 'icon-chevron' -%}
{% section 'featured-collection' %}
```

### Schema Blocks (Section Settings)

Every section file should have a `{% schema %}` block at the bottom:

```liquid
{% schema %}
{
  "name": "Featured Products",
  "settings": [
    {
      "type": "text",
      "id": "heading",
      "label": "Heading",
      "default": "Featured Products"
    },
    {
      "type": "collection",
      "id": "collection",
      "label": "Collection"
    }
  ],
  "presets": [
    {
      "name": "Featured Products"
    }
  ]
}
{% endschema %}
```

### CSS in Shopify Themes

- Global styles: `assets/base.css`
- Section-specific styles: write in `<style>` tags at top of each `.liquid` file in sections/
- Use CSS custom properties for brand colors — define in `base.css`, reference everywhere
- Avoid inline styles

```css
/* assets/base.css */
:root {
  --color-primary: #e85d04;
  --color-text: #1a1a1a;
  --color-bg: #ffffff;
  --font-body: 'Inter', sans-serif;
}
```

---

## Phase 4: Metafield Setup for Products and Collections

Metafields extend Shopify's default data model. Use them for product specs, comparison tables, FAQs, custom badges, etc.

### Define Metafield Definitions

1. Shopify Admin > Settings > Custom data
2. Select resource type: Products, Collections, Pages, etc.
3. Click **Add definition**:
   - Name: human-readable label
   - Namespace and key: `custom.{field_name}` — e.g., `custom.warranty_years`
   - Type: Single line text / Rich text / Integer / File / etc.
   - Validation: add min/max or character limits if needed
4. Click **Save**

### Common Metafield Patterns

| Use Case | Namespace.Key | Type |
|---|---|---|
| Product specs table | `custom.specifications` | JSON |
| Warranty info | `custom.warranty` | Single line text |
| Size guide | `custom.size_guide` | Rich text |
| Video embed | `custom.youtube_url` | URL |
| Custom badge text | `custom.badge` | Single line text |
| Materials list | `custom.materials` | List: single line text |

### Using Metafields in Liquid

```liquid
{% if product.metafields.custom.warranty != blank %}
  <p>Warranty: {{ product.metafields.custom.warranty }}</p>
{% endif %}

{%- assign specs = product.metafields.custom.specifications.value -%}
{% for spec in specs %}
  <tr>
    <td>{{ spec.label }}</td>
    <td>{{ spec.value }}</td>
  </tr>
{% endfor %}
```

---

## Phase 5: Google Ads Conversion Tracking for Shopify

### Purchase Conversion Tag

In Google Ads: Tools > Conversions > New Conversion Action > Website > Purchase

Install via Google & YouTube app (recommended) or manually:

**Manual installation — add to `layout/theme.liquid` before `</head>`:**

```liquid
<!-- Global site tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXXX');
</script>
```

**Add purchase event — in `templates/customers/order.liquid` or `sections/main-order.liquid`:**

```liquid
{% if first_time_accessed %}
<script>
  gtag('event', 'conversion', {
    'send_to': 'AW-XXXXXXXXXX/YYYYYYYYYY',
    'value': {{ checkout.total_price | divided_by: 100.0 }},
    'currency': '{{ shop.currency }}',
    'transaction_id': '{{ checkout.order_number }}'
  });
</script>
{% endif %}
```

Replace `AW-XXXXXXXXXX` with the Google Ads account ID and `YYYYYYYYYY` with the conversion label.

---

## Phase 6: App Integrations

### Klaviyo (Email Marketing)

1. Install Klaviyo app from Shopify App Store
2. Connect Klaviyo account: Apps > Klaviyo > Connect store
3. Klaviyo auto-injects its tracking script — verify it's loading in browser Network tab
4. Set up flows in Klaviyo:
   - Abandoned cart (trigger: Started Checkout, no purchase within 1 hour)
   - Welcome series (trigger: new email subscriber)
   - Post-purchase (trigger: Order fulfilled, send 7 days later)
5. Embed Klaviyo email signup form on homepage and footer (use Klaviyo embedded form code in a Shopify section)

### Product Reviews (Judge.me or Loox)

Preferred: Judge.me (free tier generous, Shopify-native feel)

1. Install Judge.me from Shopify App Store
2. Configure:
   - Auto-send review request: 7 days after fulfillment
   - Review display: star rating widget on product pages
3. Add review widget to product template:
   - Judge.me provides a Liquid snippet — add to `sections/main-product.liquid`

```liquid
{% render 'judgeme_widgets', widget_type: 'judgeme_preview_badge', jm_style: '', concierge_install: true, product: product %}
```

4. Enable rich snippet (schema) for reviews in Judge.me settings — improves Google star ratings in search results

### Other Common App Integrations

| App | Purpose | Notes |
|---|---|---|
| Yotpo | Reviews + loyalty | More expensive than Judge.me; use for larger clients |
| Rebuy | Upsells / cross-sells | AI-powered product recommendations |
| Gorgias | Customer support | Connects Shopify orders to support tickets |
| AfterShip | Order tracking | Branded tracking page |
| Privy | Popups / email capture | Use if client doesn't have Klaviyo yet |

---

## Phase 7: QA Checklist

### Functionality
- [ ] All navigation links work on desktop and mobile
- [ ] Product pages: Add to cart works, quantity selector works
- [ ] Cart: Update quantity, remove item, proceed to checkout
- [ ] Checkout: Complete a test order with a test payment method (Shopify Bogus Gateway)
- [ ] Contact/forms pages: submit test message, confirm delivery
- [ ] Search: returns relevant results
- [ ] 404 page: custom design present

### Visual / Responsive
- [ ] Tested at 375px, 768px, 1280px, 1920px
- [ ] No horizontal scroll at any breakpoint
- [ ] Images crisp and not pixelated (use 2x resolution for retina)
- [ ] Consistent typography and spacing site-wide
- [ ] Hover states on all interactive elements

### Performance
- [ ] Images compressed (aim for < 150KB per product image)
- [ ] Lazy loading enabled for off-screen images
- [ ] PageSpeed Insights: mobile > 60, desktop > 80
- [ ] No unused apps installed (each app adds JS weight)

### SEO
- [ ] Product pages: unique meta title and description
- [ ] Collection pages: unique meta title and description
- [ ] All product images have alt text
- [ ] Canonical URLs correct (Shopify sometimes creates duplicate URLs for products in multiple collections)
- [ ] `robots.txt` not blocking key pages
- [ ] Sitemap accessible at `{domain}/sitemap.xml`

---

## Phase 8: Go-Live Steps

### Pre-Go-Live
- [ ] Remove Shopify development store watermark (requires paid plan active)
- [ ] Client's custom domain connected: Shopify Admin > Settings > Domains
- [ ] SSL certificate auto-provisioned (Shopify handles this — verify HTTPS active)
- [ ] All test orders removed from order history
- [ ] Payment gateway switched from test mode to live (Shopify Payments or client's gateway)
- [ ] Shipping rates configured and tested
- [ ] Tax settings reviewed with client

### Publishing the Theme

```bash
# Push the finalized theme to the store
shopify theme push --store {client-store}.myshopify.com --theme {theme-id}
```

Or in Shopify Admin: Online Store > Themes > select the theme > **Publish**

### Post-Go-Live
- [ ] Confirm live site loads correctly at custom domain
- [ ] Place a real test order (then refund/cancel it)
- [ ] Verify Google Analytics 4 tracking
- [ ] Verify Google Ads conversion tag
- [ ] Submit sitemap to Google Search Console
- [ ] Notify client: go-live confirmation email with store URL and next steps
