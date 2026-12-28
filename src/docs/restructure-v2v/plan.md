# Action Plan & Roadmap: Restructuring the V2V Framework Page

**Project**: Sublime UX (`astro-flowbite`)  
**Current Route**: `/services/V2VFramework` (`src/pages/services/V2VFramework.astro`)  
**Proposed Route**: `/v2v-framework` (`src/pages/v2v-framework.astro`) *(or `/methodology/v2v-framework`, see Open Decisions)*  
**Objective**: Reclassify V2V as what it actually is (a proprietary implementation **framework/methodology**, not a standalone service), fix URL casing and inaccurate schema entities, add answer-first content and visible FAQs for Google SEO and AI Mode, and route readers cleanly into Sublime UX's real purchasable services.  
**Governing Standards**:
- **Modern Web Guidance**: Answer-first AEO blocks, semantic HTML, strict heading hierarchy, Core Web Vitals, WCAG AA/AAA contrast, visible-to-schema parity.
- **Zero Em Dashes**: Keep all updated copy, FAQs, and schema completely free of `—`.

---

## 1. Audit of Issues Found in the Current Page

| Area | Current State | Why It Hurts SEO / AI Mode / UX |
| :--- | :--- | :--- |
| **Route & Taxonomy** | `/services/V2VFramework` (CamelCase under `/services/`) | Frames a framework as a service; inconsistent with lowercase hyphenated routes (`/services/small-business-seo-aeo`, `/services/website-builder-customization`). |
| **Schema Type** | `@type: "Service"` | Misrepresents a methodology as a purchasable service; `provider.@type` uses `"LocalBusiness"` instead of `"ProfessionalService"` (`site.json`). |
| **Wrong `sameAs` Entities** | `"Information Gain"` links to `wikipedia.org/wiki/Information_gain_in_decision_trees`; `"GEO"` links to generic `Search_engine_optimization` | Links to ML decision-tree entropy instead of search/SEO information gain, muddying AI entity matching. |
| **Invisible FAQ Schema** | 2 `FAQPage` items in JSON-LD, **zero** rendered visibly on the page | Google requires FAQ structured data to match visible page content; 2 items is also thin for AI Mode extraction. |
| **Search-Intent Mismatch** | `<h1>` leads with branded acronym (`The V2V Framework: Architecting Information Gain.`) | Nobody searches Google for "V2V Framework" yet; real queries describe GEO, AI search citation, and non-profit/PPP digital strategy. |
| **No Conversion Path** | Page ends abruptly after Pillar 03 (no CTA, no links to services or case studies) | Leaves interested readers at a dead end instead of guiding them into an audit or service engagement. |
| **Code & Copy Defects** | Unused `Eye` import, typo `text-slate-800font-medium` (line 136), em dash in Pillar 01 (line 191), hero visual is `client:only="react"` | Minor rendering/lint bugs and brand-voice drift; keep all explanatory text in static semantic HTML. |

---

## 2. Multi-Phase Implementation Roadmap

```text
Phase 1: Confirm URL, Redirect & Positioning Decisions
   │
   ▼
Phase 2: Build Restructured Page & Fix Schema Entity Graph
   │
   ▼
Phase 3: Update All Internal Links, Navigation & 301 Redirect
   │
   ▼
Phase 4: Update Agent Discovery Files (llms.txt / llms-full.txt)
   │
   ▼
Phase 5: QA Checks, Sitemap & Production Build Verification
```

---

## Phase 1: Confirm Decisions Before Editing

**Goal**: Lock down taxonomy, redirect, and service-mapping details so implementation stays clean.

### Decisions to Confirm (Resolved)
- [x] **1.1 Final URL Slug**: `/v2v-framework`
- [x] **1.2 Navigation Placement (`src/data/site.json`)**: Moved out of `pages[services].subpages` into top-level `"How We Work"` link pointing to `/v2v-framework`.
- [x] **1.3 Claim Verification on Pillar 01**: Softened `"25X better lead qualification"` to non-guaranteed, outcome-oriented language.
- [x] **1.4 Case Study Links**: Linked `ncgtpedr-project` and `ncGTP-redesign-project`.
- [x] **1.5 Rendering Mode**: Kept SSR (no `export const prerender = true;`) matching the other `/services/*.astro` pages.

---

## Phase 2: Restructure the Page & Schema Graph

**Goal**: Rewrite the new route so it reads unmistakably as an authoritative **implementation framework**, ranks for real GEO/AI-search queries, and funnels readers into real services.

### Tasks
- [x] **2.1 Create New Route File**:
  * Created `src/pages/v2v-framework.astro` and removed `src/pages/services/V2VFramework.astro`.
- [x] **2.2 Hero Section (Plain-Language Search Intent + Branded Framework)**:
  * **Eyebrow**: `Our Implementation Framework`
  * **H1**: Lead with real search intent while naming the framework (e.g., *"The V2V Framework: A GEO & AI Search Methodology for High-Stakes Organizations"*).
  * **Subheadline**: One clear sentence explaining how Visibility, Trust, and Velocity turn fragmented institutional and business websites into sources Google and AI engines cite.
  * **CTAs**: Primary *"Start With an Audit"* (`/services/HighStakesAudit` or `/#contact-us`) + Secondary *"See How Each Phase Works"* (`#phases`).
  * Keep all core text in semantic HTML; leave `V2VHeroAnimation` strictly decorative.
- [x] **2.3 Answer-First Sections (Google AI Mode & LLM Ready)**:
  * Format every major `<h2>` as a natural question followed immediately by a 40 to 60 word direct answer:
    1. *"What is the V2V (Visibility-to-Velocity) Framework?"*
    2. *"How does the three-phase V2V process work?"* (`#phases`: Visibility, Trust, Velocity, with clean static HTML + fixed class typo `text-slate-800 font-medium` and zero em dashes).
    3. *"How is V2V applied across our services?"* (Bridge table/grid mapping each phase to the **actual purchasable services**: `High-Stakes Audit`, `Content Blueprint`, `Small Business SEO & AEO`, and `Website Builder Customization`).
    4. *"Who is the V2V Framework built for?"* (Clearly address non-profits, public-private partnerships, and how the same Visibility-Trust-Velocity foundation scales down for local service businesses).
    5. *"How do we measure success on a V2V implementation?"* (Plain-English scorecard covering crawlability/schema coverage, search impressions, AI citation presence, Core Web Vitals, and qualified leads).
- [x] **2.4 Case Studies Proof Section**:
  * Added 2-card strip linking to `/projects/ncgtpedr-project` and `/projects/ncGTP-redesign-project`.
- [x] **2.5 Visible FAQ Section (5 to 6 Questions)**:
  * Render every FAQ visibly on the page (strict 1:1 parity with `FAQPage` JSON-LD).
  * Cover real buyer/research prompts:
    1. *"What is the V2V Framework?"*
    2. *"Is V2V a standalone service I buy, or how you deliver services?"*
    3. *"How does Generative Engine Optimization (GEO) help non-profits and public-private partnerships?"*
    4. *"What is Information Gain in search and AI optimization?"*
    5. *"How long does it take to implement the V2V Framework?"*
    6. *"Can small businesses benefit from the same framework?"*
- [x] **2.6 Closing CTA Section**:
  * Clear dual pathway matching the homepage fork:
    * Institutional/PPP track -> `/services/HighStakesAudit` or `/#contact-us`
    * Small service business track -> `/services/small-business-seo-aeo` and `/services/website-builder-customization`
- [x] **2.7 Clean Schema Markup (`jsonLD`)**:
  * Switch `@type` from `"Service"` to **`"TechArticle"`** (plus **`"FAQPage"`** generated from the exact visible `faqs` array).
  * Fix `provider` / `publisher` to `"ProfessionalService"` matching `src/data/site.json`.
  * Remove the inaccurate `sameAs` link pointing `"Information Gain"` to Wikipedia's decision-trees article and the imprecise `"GEO"` -> `"Search_engine_optimization"` mapping.
  * Add `about` topics as clean `Thing` objects without wrong Wikipedia URLs, and link related services via `mentions` / `isBasedOn` or clean internal URLs.
  * Ensure strict `h1` -> `h2` -> `h3` heading order, WCAG AA/AAA contrast (`text-teal-700 dark:text-brand-teal`), and clean imports (remove unused `Eye` icon).

---

## Phase 3: Redirects & Internal Link Updates

**Goal**: Preserve link equity and ensure zero broken internal links anywhere in the site.

### Tasks
- [x] **3.1 Add Permanent `301` Redirects in `netlify.toml`**:
  * Redirect `/services/V2VFramework` -> `/v2v-framework` (`status = 301`, `force = true`).
  * Redirect `/services/V2VFramework/` -> `/v2v-framework` (`status = 301`, `force = true`).
  * *(Adjust target if Decision 1.1 chooses `/methodology/v2v-framework`.)*
- [x] **3.2 Update All References Across the Codebase**:
  * `src/data/site.json` (line 34; update navigation per Decision 1.2)
  * `src/components/MarketingHero.astro` (line 13: `ctaButton2Link`)
  * `src/components/React/MarketingHero.tsx` (line 137)
  * `src/pages/services.astro` (line 228)
  * `src/components/Footer.astro` (line 89)
  * `src/docs/small-business-redesign/plan.md` (optional doc reference note)
- [x] **3.3 Update `src/pages/services.astro` Framing**:
  * Clarify that V2V is the **framework powering our services**, not a competing service tier.

---

## Phase 4: Agent Discovery & Documentation Sync

**Goal**: Keep machine-readable discovery files aligned with the new URL and classification.

### Tasks
- [x] **4.1 Update `public/llms.txt`**:
  * Replace all 3 `https://www.sublimeux.com/services/V2VFramework` links (lines 5 to 7) with the new URL under **Core Frameworks**.
- [x] **4.2 Update `public/llms-full.txt`**:
  * Replace `https://www.sublimeux.com/services/V2VFramework` (line 67) with the new URL and confirm V2V is described as Sublime UX's implementation framework.

---

## Phase 5: QA, Sitemap & Production Build Verification

**Goal**: Verify zero regressions, clean schema, and proper indexing signals.

### Tasks
- [x] **5.1 Content & Voice QA**:
  * Confirm **zero em dashes (`—`)** and no unused imports/CSS typos (`text-slate-800font-medium` fixed).
  * Confirm visible FAQ count matches `FAQPage` JSON-LD 1:1.
  * Confirm heading hierarchy is strictly sequential (`h1` -> `h2` -> `h3`).
- [x] **5.2 Technical & Link Checks**:
  * Verified zero remaining live code references to `services/V2VFramework` (only redirect config in `netlify.toml` and historical plan docs).
  * `npx astro check --minimumSeverity error` passed with 0 errors (170 files).
  * `npm run build` passed with 0 errors, 0 warnings.

---

## 3. Definition of Done (DoD)

| Deliverable | Verification Criteria | Status |
| :--- | :--- | :--- |
| **New Framework Route** | Lives outside `/services/` with lowercase hyphenated slug (`/v2v-framework`) | Completed |
| **301 Redirects** | `netlify.toml` permanently redirects old URL (with and without trailing slash) | Completed |
| **Clean Schema** | `TechArticle` + visible-matched `FAQPage`, wrong `sameAs` links removed | Completed |
| **Internal Links & Nav** | All site links and `llms*.txt` point to the new URL with zero 404s | Completed |
| **Conversion Path** | Clearly bridges V2V phases to real services and case studies | Completed |
| **Build & Checks** | `astro check` 0 errors, `npm run build` clean, sitemap updated | Completed |
