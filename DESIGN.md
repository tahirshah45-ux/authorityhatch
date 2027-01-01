# AuthorityHatch Design System - Light Gold Authority

*Adapted from the craft discipline of `911MAKERS_Graphic_Portfolio/DESIGN.md` ("Gold Foil on Black Stock") into an editorial-grade **Light Gold Authority** system built for reading comfort, verified business credibility, and zero deception.*

---

## 1. Creative North Star

**"Burnished Gold Foil on Warm Archival Paper."**

AuthorityHatch reads like an authoritative printed business registry paired with a modern digital directory. Tall condensed `Anton` headlines carry billboard authority; calm `Archivo` copy speaks directly to small-business owners in plain language; subtle gold crop marks frame verified business and owner cards; and Trust Emerald is reserved strictly for verified ownership facts.

---

## 2. Color Tokens

| Token | Hex | Usage |
| :--- | :--- | :--- |
| **Warm Ivory Paper** | `#FAF7F0` | Primary page canvas |
| **Alabaster Surface** | `#FFFFFF` | Authority cards, business owner cards, modals, tables |
| **Champagne Wash** | `#F4ECE0` | Subtle tinted bands, active tab washes, disclosure banners |
| **Gold-Sand Hairline** | `#E5D9C3` | 1px card borders, rules, dividers |
| **Burnished Authority Gold** | `#B88A1E` | Primary authority accent, active borders, crop marks, focus rings |
| **Foil Gold Highlight** | `#E5B83B` | Primary CTA fill (with Deep Ink `#141210` text), typed caret |
| **Pressed Gold** | `#8F6A12` | High-contrast gold text labels on light surfaces, hover borders |
| **Deep Ink** | `#141210` | Headlines, primary text, CTA text on gold |
| **Warm Charcoal** | `#3D3832` | Body copy (max `58ch` line width) |
| **Muted Umber** | `#736B60` | Metadata, dates, counts (never for long sentences) |
| **Trust Emerald** | `#059669` | Strictly reserved for `Verified Ownership` badges & verified ledger rows |
| **Neutral Slate** | `#64748B` | Strictly reserved for `Unclaimed - Not Verified` safeguard badges |

---

## 3. Typography & Voice Rules

- **Display / Billboard:** `Anton, Impact, Arial Narrow, sans-serif` - Weight `400`, `line-height: 0.94`, uppercase. **No Kicker Rule:** Never place tiny fluff kicker labels above headings; let the headline speak.
- **Body & UI:** `Archivo, system-ui, sans-serif` - Weight `400` (`1rem`, `line-height: 1.6`, max `58ch`), titles weight `600-700`.
- **One Stylish Line Rule:** `Playfair Display, Georgia, serif` Italic `700` is used **once per page** in the closing footer CTA.
- **Technical / Schema / Metrics:** `JetBrains Mono, monospace` - Tabular numerals for GSC baselines, `robots.txt`, `sitemap.xml`, and `JSON-LD`.
- **Humanized Copy Rules:**
  - Use **ASCII hyphens (`-`) only** - never em dashes or en dashes.
  - Lead with the visitor's own words first.
  - Zero fabricated testimonials, fake client counts, or guaranteed-ranking promises.

---

## 4. Signature Authority Components

1. **Authority Business Card (Conversion-First):** Flat-at-rest (`1px solid #E5D9C3`, zero drop shadow at rest), gold corner crop marks, `Verified Ownership` emerald pill (or neutral gray `Unclaimed - Not Verified` safeguard), embedded **Business Owner Profile Card**, Public Verification Fact Ledger, and Schema/Index status pill. Hover lifts `3px` with Burnished Gold border.
2. **Business Owner Profile Card:** Compact executive block inside every business profile showing Owner Name, Role, Verification Method, Public Portfolio Disclosure, and Direct Claim/Inquiry action.
3. **Startup Opportunity Card:** Champagne-accented card with eligibility criteria, zero-paywall badge, and direct application modal.
4. **Typed Authority Hero:** Single hero keyword cycles (`VERIFIED.`, `INDEXED.`, `TRUSTED.`) with a `2px` Foil Gold caret (static under `prefers-reduced-motion`).
