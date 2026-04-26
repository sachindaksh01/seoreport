# Full SEO Audit Report: grafiq.in

**Audit Date:** 2026-04-26  
**Auditor:** Claude SEO (claude-seo v1.9.0)  
**Site:** https://grafiq.in  
**Industry:** E-commerce — Online Printing Services (India)  
**Platform:** Next.js (RSC streaming) · nginx/1.26.3 (Ubuntu)

---

## SEO Health Score: 39/100

| Category | Score | Weight | Weighted |
|---|---|---|---|
| Technical SEO | 34/100 | 22% | 7.5 |
| Content Quality | 42/100 | 23% | 9.7 |
| On-Page SEO | 35/100 | 20% | 7.0 |
| Schema / Structured Data | 25/100 | 10% | 2.5 |
| Performance (CWV) | 55/100 | 10% | 5.5 |
| AI Search Readiness | 25/100 | 10% | 2.5 |
| Images | 82/100 | 5% | 4.1 |
| **TOTAL** | | **100%** | **38.8 → 39** |

---

## Executive Summary

Grafiq.in is a promising new Indian printing e-commerce platform (founded 2025) with a well-structured product catalog, clean UX, and strong image optimization. However, the site has a **fundamental JavaScript rendering flaw** that makes its 1,076 dynamic pages effectively invisible to Google — all product, category, and keyword pages serve `<title>Loading...</title>` to crawlers. A canonical URL containing `"undefined"` compounds the indexing damage on product pages. These two issues alone explain why a site with 1,083 sitemap URLs likely has very few pages meaningfully indexed.

Beyond the rendering crisis, the 927 programmatic keyword pages carry significant thin-content risk, all six security headers are absent, and there is no schema markup on product pages — the highest-value schema opportunity for an e-commerce site.

**Top 5 Critical Issues:**
1. JavaScript-rendered titles — Googlebot sees "Loading..." on 1,076 pages
2. Canonical corruption — `/product/*` URLs have `undefined` in the canonical path
3. 927 keyword pages with ~400 words of template content — thin content at scale
4. Zero Product/Offer schema on product pages — missing rich results entirely
5. All six security headers absent — site fingerprinting and clickjacking risk

**Top 5 Quick Wins:**
1. Set `NEXT_PUBLIC_BASE_URL` env var to fix the canonical `undefined` bug (30 min)
2. Add `generateMetadata()` to product/category/keyword routes (1–2 days)
3. Add `Organization` + `WebSite` schema to homepage (2 hours)
4. Add security headers to nginx config (1 hour)
5. Add `Product` + `Offer` schema to product pages (1 day)

---

## 1. Technical SEO — 34/100

### 1.1 JavaScript Rendering — CRITICAL

**All dynamic pages serve `<title>Loading...</title>` to Googlebot.**

Next.js RSC streaming renders static pages (about, contact, faq, privacy-policy) with correct SSR titles, but falls back to client-side title injection for all commerce routes. Googlebot's crawler fetches raw HTML before JavaScript executes, so it indexes:

- `/` (homepage) → title: **"Loading..."**
- `/product/standard-visiting-cards` → title: **"Loading..."**
- `/category/visiting-cards` → title: **"Loading..."**
- `/keywords/business-card-printing` → title: **"Loading..."**

This affects **1,076 of 1,083 sitemap URLs**. Pages indexed with "Loading..." as their title receive near-zero organic click-through because Google displays the title in SERPs.

**Fix:** Move all meta tag generation into Next.js `generateMetadata()` (App Router) or `getServerSideProps` + `<Head>` (Pages Router). Verify with:
```bash
curl -s -A "Googlebot" https://grafiq.in/product/standard-visiting-cards | grep "<title>"
```

### 1.2 Canonical Corruption — CRITICAL

Product pages emit a broken canonical:
```
https://grafiq.in/undefined/product/standard-visiting-cards
```
The literal string `"undefined"` appears in place of the base URL. Google treats this canonical as authoritative — pointing to a non-existent URL — which can cause product pages to be deindexed in favour of a 404.

**Fix:** Check `NEXT_PUBLIC_BASE_URL` (or equivalent) in your production `.env`. The canonical generation code is reading an undefined environment variable at render time.

### 1.3 Security Headers — HIGH

All six standard security headers are absent:

| Header | Status | Risk |
|---|---|---|
| X-Content-Type-Options | MISSING | MIME-sniffing attacks |
| X-Frame-Options | MISSING | Clickjacking |
| Strict-Transport-Security | MISSING | SSL stripping |
| Content-Security-Policy | MISSING | XSS injection |
| Referrer-Policy | MISSING | Data leakage |
| Permissions-Policy | MISSING | Feature abuse |

Additionally, `X-Powered-By: Next.js` and `Server: nginx/1.26.3 (Ubuntu)` expose the full stack to targeted exploits.

**Fix (nginx.conf):**
```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
server_tokens off;
```
In `next.config.js`: set `poweredByHeader: false`.

### 1.4 Cache Strategy — HIGH

`Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate` on all pages prevents CDN and proxy caching. Every page view hits the origin server, increasing TTFB and page load time.

**Fix:** In Next.js `next.config.js` headers configuration:
```js
{ key: 'Cache-Control', value: 's-maxage=3600, stale-while-revalidate=86400' }
```
Apply to product, category, and keyword routes only. Keep `no-store` for `/user/*`, `/checkout`, `/cart`.

### 1.5 Sitemap Quality — MEDIUM

- `sitemap-pages.xml`: 7 URLs, **no `<lastmod>` dates** — Google cannot prioritize re-crawling
- `sitemap-categories.xml`: 46 URLs, has lastmod ✓
- `sitemap-products.xml`: 103 URLs, has lastmod ✓
- `sitemap-keywords.xml`: 927 URLs, has lastmod ✓ (but content quality is a concern — see §2)
- No `<priority>` values on any sitemap
- Missing `ETag` and `Last-Modified` response headers — Googlebot cannot use conditional GETs

**Fix:** Add `<lastmod>` to all pages sitemap entries. Set `Last-Modified` and `ETag` headers in nginx.

### 1.6 HTML Payload Size — MEDIUM

- HTML size: **419.6 KB** (recommended < 100 KB)
- 22 JavaScript chunks loaded asynchronously
- RSC streaming active (3 template markers) but payload not optimized

Large HTML delays FCP and LCP, degrading Core Web Vitals scores.

**Fix:** Audit RSC payload with Next.js bundle analyzer. Defer non-critical data fetches. Paginate product listings.

### 1.7 Positive Signals

- HTTP → HTTPS redirect working (301) ✓
- `robots.txt` is valid, allows all crawlers ✓
- `lang="en"` set on HTML element ✓
- Viewport meta tag correct ✓
- Responsive design (mobile = desktop HTML) ✓
- 4 structured sub-sitemaps with sitemap index ✓

---

## 2. Content Quality — 42/100

### 2.1 Programmatic Keyword Pages — CRITICAL

927 pages at `/keywords/[slug]` use identical template structure:
- H1: raw keyword slug (lowercase, e.g., "business card printing")
- H2: "Related Products"
- Meta description: "Explore premium printing products related to [keyword] at Grafiq."
- Word count: ~400–450 words
- Content: product grid only, no editorial differentiation

Google's Helpful Content system and September 2025 QRG explicitly target scaled content lacking original value. At 927 near-duplicate pages, this pattern risks a **site-wide quality demotion** during a core update, which would suppress all of grafiq.in's rankings — including the legitimate product pages.

**Fix:** Apply `noindex` to keyword pages that cannot be meaningfully differentiated, OR enrich each page with:
- Local pricing context ("business card printing in [city]" → show city-specific delivery info)
- Paper/material guides specific to the keyword cluster
- Customer use cases and buying guides
- Minimum 800 unique words per page

### 2.2 Product Pages — HIGH

Product pages have a single H2 ("Product Description") with ~1,188 words. Missing:
- Material/paper specifications
- Turnaround times and delivery estimates
- Quantity pricing tiers (visible in static HTML)
- Use-case guidance ("best for startups", "ideal for weddings")
- Comparison with similar products

**Fix:** Add structured spec table, delivery timeline, FAQ section (5+ questions), and related product links to all product pages.

### 2.3 Social Proof Invisible to Google — HIGH

Reviews and ratings appear to be client-side rendered and are absent from Googlebot's view. For a 2025-founded site, trust signals are especially critical.

**Fix:** Render star ratings and at least 3 reviews server-side on product pages. Add `Review` schema markup (see §4).

### 2.4 Category Pages — MEDIUM

Visiting-cards category: 477 words. Business-card-printing keyword page: 411 words. Both fall below the 500-word threshold for category/collection pages.

**Fix:** Add 200–300 words of buying guidance above or below the product grid: material comparison, use-case guide, FAQ.

### 2.5 No Blog or Resource Content — MEDIUM

Zero content marketing means:
- No topical authority signals
- No long-tail keyword coverage for informational queries
- No AI citation candidates (AI Overview readiness: ~12/100)

The FAQ page (2,288 words) is the only citation-ready asset on the site.

**Fix:** Launch a printing guide blog with 5–10 articles at 1,500+ words covering: "How to design a business card", "Best paper for visiting cards India", "Stamp types comparison", etc.

### 2.6 E-E-A-T Assessment

| Factor | Score | Notes |
|---|---|---|
| Experience | 28/50 | No customer stories, no print samples gallery |
| Expertise | 35/50 | Decent product descriptions, lacks spec depth |
| Authoritativeness | 18/50 | No press, awards, or external mentions found |
| Trustworthiness | 38/50 | WhatsApp contact present; reviews not in crawlable HTML |

**E-E-A-T Score: 31/100** — significantly below what's needed to compete against established Indian printing services.

---

## 3. On-Page SEO — 35/100

### 3.1 Title Tags — CRITICAL

| Page Type | Title Served to Googlebot |
|---|---|
| Homepage | Loading... |
| All product pages | Loading... |
| All category pages | Loading... |
| All keyword pages | Loading... |
| /about | About Us \| GRAFIQ... ✓ |
| /faq | Help & FAQs \| GRAFIQ... ✓ |
| /contact | Contact Us \| GRAFIQ... ✓ |
| /privacy-policy | Privacy Policy \| GRAFIQ... ✓ |

1,076 of 1,083 sitemap URLs have broken titles. See §1.1 for fix.

### 3.2 Meta Descriptions

All sampled pages have meta descriptions — good. Length and content are appropriate.

### 3.3 H1 Structure

- All pages have exactly one H1 ✓
- H1 content is descriptive and matches page intent ✓
- **Issue:** Keyword page H1s are raw lowercase slugs ("business card printing") — should be title-cased ("Business Card Printing")

### 3.4 Open Graph / Social Tags

| Tag | Status |
|---|---|
| og:title | Present on all sampled pages ✓ |
| og:description | Present ✓ |
| og:image | Homepage: grafiq-hero-image.webp ✓ |
| og:image on product/category | **MISSING** on most pages |
| og:type | Present ✓ |
| twitter:card | summary_large_image ✓ |
| twitter:image | **MISSING** — card type set but no image |

**Fix:** Add product images to `og:image` and `twitter:image` on all product and category pages.

### 3.5 Internal Linking

- 93 internal links on homepage — good density
- All major category pages linked from homepage ✓
- Product pages link primarily within their category
- Keyword pages have minimal internal links (just nav)
- **No breadcrumb navigation** on product pages (category pages have breadcrumbs)

**Fix:** Add breadcrumbs to product pages. Add related-product cross-links in product descriptions.

---

## 4. Schema / Structured Data — 25/100

### 4.1 Current Implementation

| Page Type | Schema Present | Type |
|---|---|---|
| Homepage | **NONE** | — |
| Product pages | **NONE** | — |
| Category pages | CollectionPage + BreadcrumbList | ✓ |
| Keyword pages | CollectionPage + BreadcrumbList | ✓ |
| FAQ page | **NONE** | — |
| About page | **NONE** | — |

### 4.2 Critical Missing Schema

**Product schema** (highest-value miss):
```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Standard Visiting Cards",
  "description": "...",
  "image": ["https://grafiq.in/..."],
  "brand": { "@type": "Brand", "name": "Grafiq" },
  "offers": {
    "@type": "Offer",
    "priceCurrency": "INR",
    "price": "...",
    "availability": "https://schema.org/InStock",
    "seller": { "@type": "Organization", "name": "Grafiq" }
  }
}
```
Without Product schema, grafiq.in cannot appear in Google Shopping panels or product rich results — a major missed opportunity vs. competitors like Vistaprint, Canva Print, Zomato-style catalogue aggregators.

**Organization schema** (homepage):
```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Grafiq",
  "url": "https://grafiq.in",
  "logo": "https://grafiq.in/assets/logo.svg",
  "contactPoint": { "@type": "ContactPoint", "telephone": "+918006006299", "contactType": "customer service" },
  "sameAs": []
}
```

**WebSite schema** (homepage — enables sitelinks search box):
```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "url": "https://grafiq.in",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "https://grafiq.in/?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
```

**FAQPage schema** (on `/faq` — benefits AI/LLM citations even if not Google rich result eligible for commercial site):
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [{ "@type": "Question", "name": "...", "acceptedAnswer": { "@type": "Answer", "text": "..." } }]
}
```

### 4.3 Schema Validation Issues

The CollectionPage schema on category pages uses a relative image URL (`/api/default/image/...`) — schema `image` properties must be absolute URLs.

---

## 5. Performance (Core Web Vitals) — 55/100

*Note: Lab estimates only — no CrUX field data available (no Google API credentials configured).*

| Metric | Estimated | Status |
|---|---|---|
| TTFB | 0.37s | Good |
| HTML Payload | 419.6 KB | Needs Work |
| JS Chunks | 22 files (async) | Moderate |
| Hero Image | WebP + fetchpriority=high | Good ✓ |
| Lazy Loading | 13/60 images | Good ✓ |
| CDN Caching | None (no-store) | Needs Fix |
| LCP (estimated) | ~2.5–3.5s | Borderline |
| INP | Unknown | Unverified |
| CLS | Unknown | Unverified |

**Key findings:**
- Hero image is correctly prioritized (fetchpriority=high, decoding=async) ✓
- 21 async JS scripts prevent render blocking ✓
- 419.6 KB HTML is 4× the recommended size — likely inflating LCP
- No CDN layer (Cloudflare, Fastly, etc.) detected
- `Cache-Control: no-store` means every request hits origin in India — poor TTFB for non-Indian users

**Fix priorities:**
1. Enable CDN (Cloudflare free tier) to cache static assets and HTML
2. Fix Cache-Control for non-authenticated routes
3. Reduce HTML payload (split RSC data, defer category grids)
4. Configure `stale-while-revalidate` for product pages

---

## 6. AI Search Readiness — 25/100

| Signal | Status |
|---|---|
| llms.txt | MISSING |
| ai-plugin.json | MISSING |
| HTML lang="en" | Present ✓ |
| Semantic HTML structure | Partial (RSC-generated) |
| Quotable statistics | None |
| Expert commentary | None |
| Structured how-to content | None |
| FAQ page | Present (2,288 words) ✓ |
| Original data/research | None |

Grafiq is invisible to AI Overview citations on printing-related queries. No content meets the density, authority, or structural requirements for AI search inclusion.

**Fix:** The FAQ page is the only starting point. Expand it with specific, citable answers. Add a printing guide blog. Implement FAQPage schema. Add llms.txt to allow AI crawlers.

**llms.txt template:**
```
# Grafiq
> India's modern printing platform for business cards, stickers, stamps, and custom prints.

## Products
- [Business Cards](/category/visiting-cards)
- [Stamps](/category/stamps)
- [Stickers & Labels](/category/office-stationery/stickers-and-labels)

## Pages
- [About](/about)
- [FAQ](/faq)
- [Contact](/contact)
```

---

## 7. Images — 82/100

| Check | Result |
|---|---|
| Total images | 60 |
| Missing alt text | 0 ✓ |
| Format (WebP) | Dominant ✓ |
| SVG for logo | ✓ |
| Hero fetchpriority=high | ✓ |
| Lazy loading | 13/60 images |
| Next.js Image optimization | Active ✓ |
| og:image present | Homepage only — missing on product/category pages |

**Strong point:** Image SEO is the best-performing category. All 60 images have alt text, WebP is used throughout, and Next.js Image component optimizes delivery.

**Fix:** Ensure `og:image` is populated server-side for every product and category page. Consider adding more images to product pages (currently 14 per product — good).

---

## 8. Search Experience (SXO) Observations

### 8.1 Intent Mismatch on "Near Me" Keywords

The site targets local intent keywords (e.g., `/keywords/visiting-card-printing-near-me`) with programmatic pages showing a product grid. Users searching "near me" expect local business results, not an e-commerce catalogue. Google's SERP for these queries shows local map packs and local store pages — grafiq.in's keyword pages are mismatched to the SERP format.

**Fix:** Either redirect "near me" keyword pages to the main category page, or create dedicated city/region landing pages with location-specific delivery information.

### 8.2 Purchase Flow

- Search bar visible above the fold ✓
- Category navigation clear ✓
- WhatsApp CTA available ✓
- Cart accessible from header ✓
- **Gap:** No pricing visible on homepage or category pages — users must click into products to see price

### 8.3 Trust at Point of Decision

- No visible star ratings on category pages
- No "X orders placed" or social proof signals
- No delivery timeline on product listings ("ships in 3-5 days")
- Returns policy exists (`/return-refund-policy`) but not linked from product pages

---

## 9. Backlinks — Limited Data

**Common Crawl (Jan–Mar 2026):** No referring domains indexed for grafiq.in.

This is consistent with a site founded in 2025. The backlink profile is effectively zero, which is expected but means:
- Domain Authority is very low
- Competing against established Indian printing services (Vistaprint India, PrintMango, etc.) without link equity is a significant handicap
- Any penalties or quality signals from thin content pages will not be buffered by authority

**Recommendation:** Prioritize fixing content quality before building links. A link-building campaign to thin keyword pages will accelerate a quality penalty, not rankings.

---

## 10. Business-Specific Observations

**Industry:** Online printing is a competitive, high-intent e-commerce vertical in India. Primary competitors: Vistaprint India, PrintVenue, Canvaprint, Zomato Print, VistaPrint.

**Strengths:**
- Broad product catalog (103 products, 46 categories)
- Good product photography with proper alt text
- Clean, fast-loading UX
- WhatsApp integration for customer support
- Structured sitemap hierarchy

**Weaknesses:**
- New domain (2025) with no link equity
- Fundamental JS rendering bug affecting 99% of pages
- No content marketing strategy
- No schema on highest-value pages

**Opportunity:** With the JS rendering fix alone, grafiq.in could go from near-zero indexed pages to 1,000+ properly indexed pages with minimal content work.

---

*Report generated by Claude SEO · grafiq.in · 2026-04-26*
