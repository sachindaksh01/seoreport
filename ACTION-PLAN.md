# SEO Action Plan: grafiq.in

**Generated:** 2026-04-26 · SEO Health Score: 39/100  
**Goal:** Fix critical rendering and indexation issues first, then build authority

---

## CRITICAL — Fix Immediately

### C1. Fix JavaScript-Rendered Titles (`generateMetadata()`)
**Impact:** Unblocks indexation of 1,076 pages currently showing "Loading..." to Google  
**Effort:** 1–2 developer days  
**How:** In Next.js App Router, add `generateMetadata()` to every dynamic route:
```
app/product/[slug]/page.tsx  → export async function generateMetadata({ params })
app/category/[slug]/page.tsx → export async function generateMetadata({ params })
app/keywords/[slug]/page.tsx → export async function generateMetadata({ params })
```
Verify: `curl -A "Googlebot" https://grafiq.in/product/standard-visiting-cards | grep "<title>"`

### C2. Fix Canonical `undefined` Bug
**Impact:** Stops product pages from pointing to broken canonical URLs  
**Effort:** 30 minutes  
**How:** Ensure `NEXT_PUBLIC_BASE_URL=https://grafiq.in` in production `.env`. Find the canonical generation code (likely in a layout or `<Head>` wrapper) and add a fallback:
```js
const baseUrl = process.env.NEXT_PUBLIC_BASE_URL || 'https://grafiq.in'
```

### C3. Address 927 Thin Keyword Pages
**Impact:** Removes site-wide quality demotion risk from Helpful Content system  
**Effort:** 1–2 weeks (strategic decision + implementation)  
**Options (choose one):**
- **Option A (Fast):** Add `<meta name="robots" content="noindex">` to all /keywords/ pages with < 600 unique words until they can be improved
- **Option B (Long-term):** Enrich each keyword page cluster with: city-specific delivery info, material/paper guides, buying FAQs, minimum 800 unique words. Start with highest-traffic clusters first.
- **Option C (Structural):** Merge /keywords/ into /category/ pages with proper canonical pointing to the category.

---

## HIGH — Fix Within 1 Week

### H1. Add Product Schema to All Product Pages
**Impact:** Enables Google Shopping carousel and product rich results  
**Effort:** 1 developer day (template-driven)  
**Schema to add on each `/product/[slug]` page:**
```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "{{product_name}}",
  "image": ["{{product_image_url}}"],
  "description": "{{product_description}}",
  "brand": { "@type": "Brand", "name": "Grafiq" },
  "offers": {
    "@type": "Offer",
    "priceCurrency": "INR",
    "price": "{{price}}",
    "availability": "https://schema.org/InStock",
    "url": "https://grafiq.in/product/{{slug}}"
  }
}
```

### H2. Add Security Headers to nginx
**Impact:** Removes clickjacking, XSS, and fingerprinting vulnerabilities  
**Effort:** 1 hour  
```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
server_tokens off;
```
In `next.config.js`: `poweredByHeader: false`

### H3. Fix Cache-Control for Non-Authenticated Routes
**Impact:** Enables CDN caching, reduces origin load, improves TTFB globally  
**Effort:** 2 hours  
**In `next.config.js`:**
```js
async headers() {
  return [
    { source: '/product/:slug', headers: [{ key: 'Cache-Control', value: 's-maxage=3600, stale-while-revalidate=86400' }] },
    { source: '/category/:slug', headers: [{ key: 'Cache-Control', value: 's-maxage=3600, stale-while-revalidate=86400' }] },
    { source: '/keywords/:slug', headers: [{ key: 'Cache-Control', value: 's-maxage=86400, stale-while-revalidate=604800' }] },
  ]
}
```

### H4. Add Organization + WebSite Schema to Homepage
**Impact:** Brand knowledge panel, sitelinks search box eligibility  
**Effort:** 1 hour  
Add both JSON-LD blocks to the homepage `<head>`. See Full Report §4.2 for exact code.

### H5. Render Reviews Server-Side on Product Pages
**Impact:** Makes trust signals visible to Google; enables AggregateRating schema  
**Effort:** 1–3 developer days  
Move rating data fetch from client component to server component. Add:
```json
"aggregateRating": {
  "@type": "AggregateRating",
  "ratingValue": "4.8",
  "reviewCount": "127"
}
```
to Product schema once server-side.

---

## MEDIUM — Fix Within 1 Month

### M1. Add og:image to Product and Category Pages
**Impact:** Rich social previews when pages are shared — indirect CTR boost  
**Effort:** 2 hours  
In `generateMetadata()`, include:
```js
openGraph: { images: [{ url: product.imageUrl, width: 1200, height: 630 }] }
```

### M2. Add FAQPage Schema to /faq
**Impact:** AI Overview and LLM citation readiness (FAQ is the site's strongest citation asset)  
**Effort:** 2 hours  
Wrap each Q&A pair in FAQPage JSON-LD. The FAQ page already has 2,288 words — it's citation-ready.

### M3. Add lastmod Dates to sitemap-pages.xml
**Impact:** Helps Googlebot prioritize re-crawling after fixes  
**Effort:** 30 minutes  
Add `<lastmod>{{date}}</lastmod>` to all 7 entries in sitemap-pages.xml.

### M4. Fix Schema Image URLs (Relative → Absolute)
**Impact:** Resolves schema validation errors on category pages  
**Effort:** 30 minutes  
Change `"/api/default/image/..."` to `"https://grafiq.in/api/default/image/..."` in CollectionPage schema.

### M5. Capitalize H1s on Keyword Pages
**Impact:** Brand consistency, minor UX improvement  
**Effort:** 30 minutes  
Apply `.toTitleCase()` or CSS `text-transform: capitalize` to keyword page H1 rendering.

### M6. Add Breadcrumbs to Product Pages
**Impact:** Improves internal linking depth; BreadcrumbList schema already used on category pages  
**Effort:** 1 developer day  
Add the same breadcrumb component used on category pages. Schema: `Home > Category > Product`.

### M7. Create llms.txt
**Impact:** Signals to AI crawlers (ChatGPT, Perplexity, Claude) which content to use  
**Effort:** 1 hour  
Create `/llms.txt` at root level. See Full Report §6 for template.

### M8. Add a Delivery Pincode Checker to Product Pages
**Impact:** Resolves biggest trust blocker for "near me" intent visitors  
**Effort:** 2–3 developer days  
Simple input: "Enter pincode → Show delivery ETA". This converts a bounce risk into a conversion.

### M9. Add Bulk Quote CTA to Category Pages
**Impact:** Unlocks B2B segment currently bouncing with no quote mechanism  
**Effort:** 1–2 developer days  
"Get a Bulk Quote" button linking to a simple form (product, quantity, date, contact).

### M10. Add Trust Strip to Homepage
**Impact:** Lifts trust score for all personas, especially new visitors  
**Effort:** 4 hours (frontend only)  
Elements: total orders fulfilled ("2,400+ orders delivered"), WhatsApp number, "GST Invoice included", free sample kit offer.

---

## LOW — Backlog

### L1. Add a Content / Blog Section
**Impact:** Topical authority, long-tail keyword coverage, AI citation readiness  
**Effort:** Ongoing  
Start with 5 articles at 1,500+ words:
- "How to Design a Business Card That Actually Works"
- "Best Paper GSM for Business Cards in India (2026)"
- "Self-Inking vs. Rubber Stamp: Which is Right for Your Business?"
- "How to Print a Pamphlet: File Setup Guide"
- "Wedding Invitation Card Sizes and Paper Stocks Explained"

### L2. Reduce HTML Payload (419 KB → < 150 KB)
**Impact:** CWV improvement (LCP, FCP)  
**Effort:** 3–5 developer days  
Use Next.js bundle analyzer. Defer product grid data, paginate category listings, avoid serializing full catalog state into SSR HTML.

### L3. Enable CDN (Cloudflare)
**Impact:** Global TTFB improvement, DDoS protection, SSL management  
**Effort:** 1 day  
Cloudflare free tier is sufficient to start. Configure caching rules aligned with Cache-Control headers set in H3.

### L4. Retire "Near Me" Keyword Pages or Replace with Geo Landing Pages
**Impact:** Fixes SERP page-type mismatch for local intent queries  
**Effort:** 2–4 weeks  
Create city-level pages: `/printing-services/bangalore`, `/printing-services/delhi`, etc. with LocalBusiness schema, service area, and delivery timelines.

### L5. Add Video Content to Product Pages
**Impact:** Rich results eligibility, dwell time, conversion  
**Effort:** Ongoing  
Short clips: print process walkthrough, unboxing, finish comparison. Add VideoObject schema.

---

## Score Projection

| Fix Set | Expected Score | Timeframe |
|---|---|---|
| Current | 39/100 | Now |
| After C1 + C2 (JS rendering fix) | 52/100 | Week 1 |
| After all Critical + High | 64/100 | Week 2 |
| After all Medium | 73/100 | Month 2 |
| After all (including Low) | 82/100 | Month 4 |

---

*Action plan generated by Claude SEO · grafiq.in · 2026-04-26*
