# AuthorityHatch — Website-Level Architecture & Design Spec (Draft)

- **Stage:** `01-drafts` (Branch: `gemini-advisory`)
- **Status:** Draft / Pre-Launch (Synced with Notion master plan `AuthorityHatch | Blogger, 90-day growth & SaaS plan`)
- **Owner:** AIwithTahir · **Advisory Architect:** Gemini (1 January 2027)

---

## 1. Dual-Track Sitemap

### Track 1 — Editorial Publication (Blogger Pilot · Days 1–30)
- `/` — Editorial Homepage (lead investigation, latest SME guides, featured verified profiles strip, editorial trust pledge)
- `/guides` — Practical SME implementation guides (Websites, CRM, ERP, AI Ops, Organic SEO)
- `/comparisons` — Evidence-backed software & agency comparison matrices
- `/case-studies` — Permission-backed SME case studies with real before/after metrics
- `/tools` — Practical Tuesday tutorials featuring ToolHatch & vetted free utilities
- `/interviews` — Founder & operator Q&As (Pakistan → Gulf & US)
- `/about`, `/editorial-policy`, `/corrections`, `/privacy`, `/terms`, `/contact`

### Track 2 — First-Party Business Platform & Scoped APIs (Days 31–90)
- `/directory` — Searchable verified business directory with category, region, and verification filters
- `/business/[slug]` — Individual Authority Profile with Public Verification Fact Ledger & transparent disclosures
- `/claim` — 4-step free business claim & ownership verification workflow
- `/pricing` — Transparent tiers (`$0` Free Launch; `$9`/`$19`/`$49` gated hypotheses)
- `/dashboard`, `/dashboard/analytics`, `/dashboard/inquiries`, `/developers/api` — Tenant-isolated authenticated portal (never hosted on Blogger)

---

## 2. Editorial Trust Design Tokens

- **Ink / Primary Text:** `#111827`
- **Background Paper:** `#FAF9F6`
- **Card Surface:** `#FFFFFF` (1px `#E5E7EB` hairline border)
- **Editorial Cobalt (Primary CTA):** `#1D4ED8`
- **Trust Emerald (Verified Facts Only):** `#059669`
- **Caution Amber (Disclosures & Unclaimed Notices):** `#D97706`
- **Typography:** `Newsreader` / `Georgia` (Headlines) · `Inter` (Body & UI) · `JetBrains Mono` (Metrics, timestamps, API specs)

---

## 3. Anti-Deception & Link Qualification Rules

1. **Zero Pay-to-Rank:** Paid tiers never buy higher directory placement, editorial endorsements, or preferential verification.
2. **Explicit Fact Ledgers:** Every verified profile must list *which* facts were verified (domain ownership, active service footprint, public disclosure status) and *when*.
3. **Unclaimed Safeguard:** Unclaimed listings display a neutral gray `Unclaimed · Not Verified` badge and a visible disclaimer banner.
4. **Link Attributes:** `rel="ugc"` on user-contributed profile links; `rel="sponsored"` on any commercial placement with visible disclosure.
