# Action Plan & Roadmap: Website Builder Customization Service Page

**Project**: Sublime UX (`astro-flowbite`)  
**Target Route**: `/services/website-builder-customization`  
**File**: `src/pages/services/website-builder-customization.astro`  
**Objective**: Launch a dedicated service page for small service-based businesses that want to customize, expand, or rebuild generic AI/DIY website builder sites (GoDaddy Airo, Wix, Squarespace, and similar platforms) so they actually show up in Google Search, Google Maps, and AI search answers.  
**Governing Standards**:
- **Sublime UX Brand Voice Bible** (`.agent/skills/sublime-ux-brand-voice`): Champion Expert identity, lead with business frustration rather than tech features, AI as a loyal day-one employee, "invisible to indispensable", **zero em dashes**.
- **Modern Web Guidance**: Answer-first AEO blocks, semantic HTML, strict heading hierarchy, Core Web Vitals (LCP/CLS/INP), WCAG AA/AAA contrast, and clean JSON-LD schema.

---

## 1. Strategic Positioning & Decisions Locked In

| Decision | Choice |
| :--- | :--- |
| **Route Slug** | `/services/website-builder-customization` (matches real search intent around customizing an existing site rather than jargon like "rescue") |
| **Target Audience** | Small service-based businesses (contractors, outdoor/drainage/excavation pros, home services, local clinics, and trade firms) |
| **Platforms Named** | GoDaddy Airo (primary example), Wix, Squarespace, and other generic AI/DIY site builders |
| **Pricing Visibility** | Publicly listed for all four offers with a clear addendum stating that prices are estimates |
| **CMS Messaging** | Frame around keeping client control via an easy-to-use CMS dashboard (do **not** name EmDash until it is in active production) |
| **Anchor Proof** | `precise-outdoor.com` (approved by client): rebuilt from a 5-page GoDaddy Airo site with no real SEO and no schema to ~40 pages (11 service pages, 8 service-area pages, custom schema on every page), plus ongoing retainer for site improvements and Google Business Profile management |
| **Relationship to Existing Pages** | Sibling route to `/services/small-business-seo-aeo`; cross-link both pages clearly without competing for the exact same primary keyword |

### 1.1 Copy & Integrity Rules
1. **Zero Em Dashes**: Never use `—` in page copy, schema text, FAQs, or supporting docs. Use periods, commas, colons, or parentheses.
2. **Lead with the Frustration, Not the Stack**: Open with the reality of launching a quick AI builder site that looks fine as a brochure yet leaves a skilled business owner invisible online. Keep implementation details (Astro, HTML semantics, JSON-LD types, CMS connection) in dedicated "What's Included" or "Under the Hood" sections.
3. **Verified Proof Only**: Use only confirmed facts for Precise Outdoor (`5 pages` to `~40 pages`, `11 service pages`, `8 service-area pages`, `no schema` to `custom schema on every page`, plus active retainer and GBP management). Do **not** invent Lighthouse scores, traffic lifts, or unapproved quotes. Confirm whether the quote currently on `src/pages/services/small-business-seo-aeo.astro` is client-approved before reusing it.
4. **Transparent Platform Honesty**: Clearly explain what can and cannot be changed inside closed builders like GoDaddy Airo so business owners trust Sublime UX before buying.

---

## 2. Public Offer & Estimate Pricing Structure

Include a prominent note right below the pricing grid:
> *All prices shown are estimates based on typical small service business scopes. Your exact quote depends on your current site platform, number of services and locations, and whether you prefer to tune up your existing builder or move to a custom build.*

| Offer | Best For | Key Deliverables | Estimated Price |
| :--- | :--- | :--- | :--- |
| **Entry: Search & AI Visibility Audit** | Owners who want clear answers before committing | Review of current builder site (speed, mobile UX, missing SEO/schema, AI visibility) plus a plain-English report showing why local competitors appear first | **\$250 to \$500** *(est.)* |
| **Tier 1: Website Builder Tune-Up** | Owners who want to keep their GoDaddy Airo, Wix, or Squarespace login | On-page copy rewrite, AEO FAQ blocks, title/meta fixes, embedded schema/HTML (where the platform allows), and full Google Business Profile optimization | **\$750 to \$1,250** *(est.)* |
| **Tier 2: Custom Search & AI Rebuild** | Owners ready to outgrow builder limits and compete across multiple services and cities | Full custom Astro site, dedicated service pages and service-area pages, custom schema on every page, fast mobile performance, call/form tracking, GBP overhaul, and optional CMS connection so you can still edit text, photos, and posts yourself | **\$2,500 to \$5,000** *(est.)* |
| **Tier 3: Ongoing Growth & AEO Retainer** | Tier 1 or Tier 2 clients who want steady local growth | Ongoing site improvements, 2 to 4 new local/project pages per month, Google Business Profile management and posts, review request workflow, and search/AI visibility tracking | **\$750 to \$1,500/mo** *(est.)* |

---

## 3. Multi-Phase Implementation Roadmap

```text
Phase 1: Content & Schema Preparation (site.json + Proof Assets)
   │
   ▼
Phase 2: Build /services/website-builder-customization
   │
   ▼
Phase 3: Cross-Linking, Navigation & Optional Case Study Entry
   │
   ▼
Phase 4: Brand Voice, Modern Web Guidance & Accessibility QA
   │
   ▼
Phase 5: Agent Discovery, Build & Verification
```

---

## Phase 1: Knowledge Graph, Navigation & Proof Prep

**Goal**: Prepare global metadata, service catalog entries, and visual assets before building the page.

### Tasks
- [x] **1.1 Update `src/data/site.json`**:
  * Add `{ "title": "Website Builder Customization", "href": "/services/website-builder-customization" }` under `pages[services].subpages`.
  * Add `"Website Builder Customization"`, `"GoDaddy Airo Customization"`, and `"Service Area Page Architecture"` to `schema.knowsAbout`.
  * Add `"Website Builder Customization & Rebuild"` offer entry to `schema.hasOfferCatalog`.
- [x] **1.2 Confirm Proof Assets for `precise-outdoor.com`**:
  * Confirmed: use `src/assets/images/precise-outdoor.webp` only for v1 (additional screenshots to be added later).
  * Confirmed: leave placeholder quote off the new page until the real client quote arrives.

---

## Phase 2: Build `/services/website-builder-customization`

**Goal**: Create a focused, conversion-ready, AEO-structured service page tailored to small service-based businesses stuck on thin AI/DIY builder sites.

### Page Sections & Outline
- [x] **2.1 Hero Section (The Guide)**:
  * **Eyebrow**: `GoDaddy Airo, Wix & Squarespace Customization`
  * **H1**: *"Turn Your Starter Website Builder Into a Site Customers Actually Find."*
  * **Subheadline**: *"AI site builders help you get online fast, but a generic 5-page brochure rarely brings in steady local calls. We customize your existing builder site or rebuild it into a fast, full-scale growth engine while letting you keep control of your content."*
  * **CTA Pair**: Primary *"Request a Visibility Audit"* (`/RequestAudit` or `/#contact-us`) + Secondary *"Compare Options & Pricing"* (`#packages`).
  * **Proof Visual**: `src/assets/images/precise-outdoor.webp` (`loading="eager"`, `fetchpriority="high"`, locked aspect ratio) paired with a crisp snapshot card: `precise-outdoor.com` (5 pages to ~40 pages, 11 service pages, 8 service-area pages, ongoing retainer + GBP management).
- [x] **2.2 Answer-First Section: Why Starter Builder Sites Stay Invisible**:
  * **H2**: *"Why isn't my GoDaddy Airo, Wix, or Squarespace site showing up in Google or AI search?"*
  * 40 to 50 word direct answer explaining thin brochure structure, missing service/location depth, missing schema, and heavy builder DOM traps, validating that the builder fell short (not the owner's craft).
  * 3 clean problem cards written in plain language:
    1. **Thin 5-Page Structure** (lumping every service onto one generic page).
    2. **Invisible Credentials** (search engines and AI tools cannot verify what you do or where you serve).
    3. **No Room to Grow** (hard to expand into city pages, project proof, and real customer Q&As).
- [x] **2.3 Real-World Proof Spotlight: `precise-outdoor.com`**:
  * Semantic comparison table (**Before: GoDaddy Airo Starter Site** vs. **After: Custom Search-Ready Site**):
    * Page Count: `5 starter pages` vs. `~40 structured pages`
    * Service Coverage: `Generic overview` vs. `11 dedicated service pages`
    * Local Coverage: `No city/area landing pages` vs. `8 dedicated service-area pages`
    * Structured Data: `No schema markup` vs. `Custom schema on every page`
    * Ongoing Growth: `Static brochure` vs. `Active retainer for continuous site improvements & Google Business Profile management`
  * Direct link to `https://precise-outdoor.com` (`target="_blank" rel="noopener noreferrer"`).
- [x] **2.4 Options & Estimated Pricing (`#packages`)**:
  * 4-card / 2-row or Entry + 3-Tier layout covering: Audit (\$250 to \$500 est.), Builder Tune-Up (\$750 to \$1,250 est.), Custom Rebuild with CMS (\$2,500 to \$5,000 est.), and Ongoing Growth & AEO Retainer (\$750 to \$1,500/mo est.).
  * Explicit **Pricing Estimate Addendum** directly beneath the cards.
  * Transparent **GoDaddy Airo Caveat Callout**: clearly note that closed builders limit server headers, deep crawl settings, and DOM control, and explain how Tune-Up clients can roll forward into a custom rebuild later if they hit a ceiling in competitive areas.
- [x] **2.5 "You Still Keep Control" (CMS + AI as a Practical Tool)**:
  * Address the #1 objection ("I like my DIY builder because I can edit it myself"): explain that custom rebuilds can connect to a clean, easy-to-use CMS dashboard so owners can update text, photos, services, and posts without breaking the code or search foundation.
  * Brief Partner framing: AI search tools act like a loyal day-one employee when your site clearly lays out your real services, service areas, and track record.
- [x] **2.6 Under the Hood (Optional `<details>` / Compact Summary)**:
  * Keep stack talk neatly separated so non-technical buyers aren't overwhelmed, while technical buyers and AI crawlers see clean facts: Astro static/edge architecture, semantic HTML, Core Web Vitals, JSON-LD (`LocalBusiness` / `HomeAndConstructionBusiness`, `Service`, `FAQPage`), Google Business Profile alignment.
- [x] **2.7 Targeted FAQ Section & Embedded `FAQPage` Schema**:
  * 6 practical questions:
    1. *"Can you customize my existing GoDaddy Airo, Wix, or Squarespace site without rebuilding it?"*
    2. *"What are the limits of customizing a GoDaddy Airo website?"*
    3. *"If I upgrade to a custom website, can I still edit my own text and photos?"*
    4. *"Why do I need separate service pages and service-area pages?"*
    5. *"How accurate are the prices listed on this page?"* (reinforces estimate addendum)
    6. *"Do you also handle Google Business Profile management after launch?"*
- [x] **2.8 Closing CTA + Cross-Link**:
  * Link to audit/contact form and cross-link to `/services/small-business-seo-aeo` for owners who already have a custom site and want local SEO & AI search optimization.
- [x] **2.9 Page-Level JSON-LD Schema**:
  * `@type: "Service"` (`serviceType: "Website Builder Customization and Rebuild"`), `provider` pointing to Sublime UX, `areaServed` (Greensboro, Piedmont Triad, NC, US), `hasOfferCatalog` with all four offers and estimate notes, plus `FAQPage` schema synced 1:1 with visible FAQs.

---

## Phase 3: Cross-Linking, Navigation & Optional Case Study

**Goal**: Make the new service discoverable across the site without cannibalizing `/services/small-business-seo-aeo`.

### Tasks
- [x] **3.1 Cross-Link from `src/pages/services/small-business-seo-aeo.astro`**:
  * Add a concise contextual callout/link for visitors who are currently stuck on GoDaddy Airo, Wix, or Squarespace ("Stuck on a generic 5-page builder site? Explore Website Builder Customization.").
- [x] **3.2 Footer & Navigation Verification**:
  * Confirm `Nav.astro` picks up the new subpage from `site.json`.
  * Add a link to `/services/website-builder-customization` in `src/components/Footer.astro` under **Expertise** (or adjust the column neatly so it stays balanced).
- [ ] **3.3 Optional Follow-Up: Dedicated Precise Outdoor Case Study**:
  * Consider adding `src/content/projects/precise-outdoor-project/index.mdx` later once "before" screenshots and 30 to 60 day Search Console / GBP call metrics are ready to document.

---

## Phase 4: Brand Voice, Modern Web Guidance & Accessibility QA

**Goal**: Confirm every line matches brand standards and modern web best practices.

### Tasks
- [ ] **4.1 Brand Voice Checklist**:
  * Leads with business frustration (not tech jargon)?
  * Validates the owner's craft and reputation?
  * Frames AI as a practical tool / loyal day-one employee?
  * Includes the "invisible to indispensable" trajectory?
  * Zero buzzwords ("disrupt", "synergy", "leverage", "get rich quick", "guaranteed results")?
  * **Zero em dashes (`—`)** anywhere in the file, schema, or copy?
- [ ] **4.2 Technical & A11y Checklist**:
  * Single `<h1>`, strict `<h2>` -> `<h3>` hierarchy with no skipped levels.
  * Hero image uses `loading="eager"`, `fetchpriority="high"`, and locked aspect ratio (`aspect-[4/3]`).
  * Table wrapped in `overflow-x-auto` with proper `<thead>`/`<th scope="col">` semantics.
  * WCAG AA/AAA contrast (`text-teal-700 dark:text-brand-teal` on light/dark surfaces).
  * Zero unnecessary client-side JS hydration.
  * Ensure all pricing dollar amounts and ranges are clear and accessible.

---

## Phase 5: Agent Discovery & Verification

**Goal**: Ensure crawlers, sitemaps, and builds pick up the new route cleanly.

### Tasks
- [x] **5.1 Update `public/llms.txt` and `public/llms-full.txt`**:
  * Register `/services/website-builder-customization`, summarize the 4 estimated tiers, CMS support, and the `precise-outdoor.com` transformation.
- [x] **5.2 Verify Checks & Build**:
  * Run `npx astro check` (0 errors, 0 warnings on touched files).
  * Run `npm run build` and verify `/services/website-builder-customization` builds cleanly and appears in `sitemap-index.xml`.
  * Verify JSON-LD output validity and zero em dashes via grep/python check.

---

## 4. Confirmed Decisions (Resolved)

1. **Before/after screenshots:** Using `src/assets/images/precise-outdoor.webp` only for v1; additional screenshots will be added later.
2. **Existing quote check:** Left placeholder quote off the new page; real client quote will be added when received.
3. **Rendering mode:** Kept SSR (no `export const prerender = true;`) to match all other `/services/*.astro` pages and keep `Accept: text/markdown` active.
