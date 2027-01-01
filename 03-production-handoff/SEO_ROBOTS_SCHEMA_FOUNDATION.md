# AuthorityHatch - SEO, Robots.txt & Schema Foundation (Production Handoff)

- **Stage:** `03-production-handoff` (Branch: `gemini-advisory`)
- **Purpose:** Authoritative crawl, indexation, and 2026 GEO/AEO foundation for Track 1 (Blogger) and Track 2 (First-Party Platform).

---

## 1. Production `robots.txt` Policy

Explicitly welcome primary search spiders and AI retrieval crawlers while blocking private multi-tenant routes and parameterized duplicates:

```text
User-agent: Googlebot
Allow: /
Disallow: /dashboard/
Disallow: /api/private/
Disallow: /claim/session/

User-agent: Bingbot
Allow: /
Disallow: /dashboard/
Disallow: /api/private/

User-agent: OAI-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Claude-User
Allow: /

User-agent: *
Allow: /
Disallow: /dashboard/
Disallow: /api/private/
Disallow: /*?sort=
Disallow: /*?utm_

Sitemap: https://authorityhatch.com/sitemap-index.xml
```

---

## 2. Split XML Sitemap Architecture

- `/sitemap-index.xml` - Master index referencing two clean child sitemaps:
  - `/sitemap-editorial.xml` - Reviewed blog posts, guides, comparisons, case studies (`lastmod` synced on editorial updates only).
  - `/sitemap-directory.xml` - **Verified claimed business profiles only** (unclaimed thin stubs carry `noindex, follow` until claimed or enriched above quality threshold).

---

## 3. Structured Data (`JSON-LD`) Contract

Every verified business profile page (`/business/[slug]`) ships deterministic server-rendered JSON-LD combining `Organization` (or `LocalBusiness`) + `Person` (Business Owner Profile Card) + `BreadcrumbList`:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://authorityhatch.com/business/aiwithtahir#org",
      "name": "AIwithTahir",
      "url": "https://aiwithtahir.com",
      "founder": {
        "@type": "Person",
        "name": "Tahir Shah Bukhari",
        "jobTitle": "Founder & Operator"
      }
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://authorityhatch.com/" },
        { "@type": "ListItem", "position": 2, "name": "Directory", "item": "https://authorityhatch.com/directory" },
        { "@type": "ListItem", "position": 3, "name": "AIwithTahir", "item": "https://authorityhatch.com/business/aiwithtahir" }
      ]
    }
  ]
}
```

---

## 4. Link Qualification & Anti-Deception Standards

- User-contributed business profile links: `rel="ugc"`
- Commercial or sponsored placements: `rel="sponsored"` with visible disclosure
- Editorial citations: natural, unpurchased, never tied to paid plans
- Canonical tags: self-referencing `<link rel="canonical">` on every indexable route, HTTP 200 verified via GSC URL Inspection.
