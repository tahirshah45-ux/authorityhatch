<div align="center">

<a href="https://github.com/tahirshah45-ux/authorityhatch"><img src="assets/banner.png" alt="AuthorityHatch - Evidence-Backed SME Publication, Verified Business Portfolio and Startup Opportunities" width="100%"></a>

<p><em>Evidence-backed SME guides, verified business and owner profile cards, and zero-paywall startup opportunities - built on clean search indexing and transparent disclosures.</em></p>

<p>
  <a href="https://aiwithtahir.com"><img alt="Owner AIwithTahir" src="https://img.shields.io/badge/Owner-AIwithTahir-E5B83B?style=for-the-badge&labelColor=141210"></a>
  <a href="https://github.com/tahirshah45-ux/authorityhatch/tree/gemini-advisory"><img alt="Advisory Branch" src="https://img.shields.io/badge/Branch-gemini--advisory-E5B83B?style=for-the-badge&logo=github&logoColor=E5B83B&labelColor=141210"></a>
  <a href="https://911makers.com"><img alt="911MAKERS" src="https://img.shields.io/badge/Agency-911MAKERS-E5B83B?style=for-the-badge&labelColor=141210"></a>
  <a href="https://toolhatch.net"><img alt="ToolHatch" src="https://img.shields.io/badge/Tools-ToolHatch-E5B83B?style=for-the-badge&labelColor=141210"></a>
</p>

<p>
  <img alt="Status Draft Pre-Launch" src="https://img.shields.io/badge/Status-Draft_Pre--Launch-141210?style=flat-square">
  <img alt="Theme Light Gold Authority" src="https://img.shields.io/badge/Theme-Light_Gold_Authority-141210?style=flat-square">
  <img alt="Track 1 Blogger Pilot" src="https://img.shields.io/badge/Track_1-Blogger_Pilot-141210?style=flat-square">
  <img alt="Track 2 First-Party Registry" src="https://img.shields.io/badge/Track_2-First--Party_Registry-141210?style=flat-square">
  <img alt="SEO SEOHatch GEO/AEO" src="https://img.shields.io/badge/SEO-SEOHatch_GEO%2FAEO-141210?style=flat-square">
  <img alt="Zero Paid Rankings" src="https://img.shields.io/badge/Policy-Zero_Paid_Rankings-059669?style=flat-square">
</p>

**[What's inside](#whats-inside)** · **[Brand identity](#brand-identity)** · **[How a profile gets verified](#how-a-profile-gets-verified)** · **[Founding profiles](#founding-profiles)** · **[Run it locally](#run-it-locally)** · **[How work ships](#how-work-ships)** · **[Docs](#docs)**

</div>

## What's inside

<table>
<tr>
<td width="50%" valign="top">

### Public site &amp; registry

Humanized SME blog and buyer comparisons, verified business cards with embedded **Business Owner Profile Cards**, a **Startup Opportunities Hub**, and a free 4-step claim flow. Warm archival ivory, burnished authority gold, `Anton` and `Archivo`.

</td>
<td width="50%" valign="top">

### Advisory &amp; platform workspace

Dedicated `gemini-advisory` branch keeping `main` Founder-gated. Holds per-business Advisory + BD drafts, Light Gold Authority design tokens, `robots.txt` / `sitemap-index.xml` / `JSON-LD` foundations, and pre-merge handoff checklists.

</td>
</tr>
</table>

| Area | Routes |
|---|---|
| 🏛️ **Business Portfolio** | `/directory`, `/business/[slug]` - verified cards, embedded Business Owner Cards &amp; Public Fact Ledgers |
| 🚀 **Startup Opportunities** | `/opportunities` - free Founding Profiles, Launchpad Spotlights, ToolHatch co-listings &amp; Advisory intake |
| ✍️ **Editorial Blog &amp; Guides** | `/blog`, `/guides`, `/comparisons`, `/case-studies` - Answer-First GEO blocks &amp; Public Corrections Log |
| 🤖 **SEO &amp; Robots Foundation** | `/seo-foundation`, `/robots.txt`, `/sitemap-index.xml` - 5 search/AI crawlers allowed, `Organization + Person` JSON-LD |
| ✅ **Claim &amp; Verify** | `/claim` - free 4-step ownership proof with live Authority Card preview (`rel="ugc"`, zero pay-to-rank) |
| 🔐 **First-Party Portal (Track 2)** | `/dashboard`, `/dashboard/analytics`, `/dashboard/inquiries`, `/developers/api` - OAuth/OIDC + MFA, tenant isolated |

## Brand identity

<table>
<tr>
<td width="22%" align="center" valign="middle">
  <img src="assets/authorityhatch-icon.png" alt="AuthorityHatch Gold Emblem" width="84"><br>
  <sub><b>Extracted Gold Icon</b><br><code>512x512</code></sub>
</td>
<td width="22%" align="center" valign="middle">
  <img src="assets/favicon-32x32.png" alt="AuthorityHatch Favicon" width="44"><br>
  <sub><b>Browser Favicon</b><br><code>32x32</code> · <code>180x180</code></sub>
</td>
<td width="56%" valign="top">

**Light Gold Authority System** (adapted from `911MAKERS_Graphic_Portfolio`)

- **Surfaces:** Warm Ivory `#FAF7F0` · Alabaster `#FFFFFF` · Champagne `#F4ECE0`
- **Authority Gold:** Burnished `#B88A1E` · Foil CTA `#E5B83B` · Pressed `#8F6A12`
- **Ink &amp; Trust:** Deep Ink `#141210` · Trust Emerald `#059669` *(verified facts only)*
- **Copy Discipline:** ASCII hyphens (`-`) only, zero fake social proof, zero pay-to-rank

</td>
</tr>
</table>

## How a profile gets verified

```mermaid
flowchart LR
    O([Business Owner]) --> C[Free 4-step claim at /claim]
    C --> P[Ownership proof: Domain Email or DNS TXT]
    P --> R{Manual Fact Ledger Review}
    R --> V[Verified Ownership Card + Owner Profile]
    V --> I([Indexed in sitemap-directory.xml + JSON-LD])
```

Unclaimed listings stay marked `Unclaimed - Not Verified` and carry `noindex, follow` until the real owner claims and verifies ownership.

## Founding profiles

Every related portfolio business is disclosed publicly on its profile card:

| Profile | Official URL | Role &amp; Public Disclosure | Verified Grounding |
|---|---|---|---|
| **AIwithTahir** | [aiwithtahir.com](https://aiwithtahir.com) | Platform Owner - Founder-led tech business (LLC not registered) | Nora infrastructure, B.A.T.T.L.E agent ops, Founder CRM (`7faace7` QA PASS) |
| **911MAKERS** | [911makers.com](https://911makers.com) | Independent Global Digital Agency - portfolio relationship disclosed | 74 unique designs from 24 clients, since 2016, active 90-day GSC pilot |
| **ToolHatch** | [toolhatch.net](https://toolhatch.net) | Free Utility &amp; Calculator SaaS - portfolio product under AIwithTahir | 58 utility entries in source registry; Dec 28 GSC: 680 impressions, 71 indexed |
| **SEOHatch** | *Standalone domain pending* | AI SEO &amp; GEO/AEO Audit Engine - portfolio engine under AIwithTahir | 19-point pre-launch gate, real-data GSC audits, zero guaranteed-ranking claims |

## Run it locally

```bash
git clone -b gemini-advisory https://github.com/tahirshah45-ux/authorityhatch.git
cd authorityhatch
# Open 02-previews/authorityhatch_website.html in any modern browser
```

<details>
<summary><b>90-Day Validation &amp; Paid Pilot Gates (Governance Notice)</b></summary>

<br>

- **Current Status:** Draft / Pre-Launch. No domain purchased, no old Blogger content deleted, no post auto-published, and no billing active.
- **Days 1-30 (Track 1):** Read-only Blogger backup + 3-5 reviewed SME posts/week + GSC &amp; schema baseline.
- **Days 31-60 (Track 2):** Verified business cards, embedded Business Owner Profile Cards, Startup Opportunities Hub, and manual verification.
- **Days 61-90 (Paid Pilot Gate):** Paid tiers remain strictly inactive until **1,000+ measured monthly organic sessions**, **50+ credible claimed profiles**, and explicit Founder approval.

</details>

## How work ships

| Step | What happens |
|---|---|
| 1 · Branch | Advisory drafts, assets and specs live on `gemini-advisory`, never directly on `main` |
| 2 · Preview | Interactive prototypes and per-business BD drafts stage in `01-drafts/` and `02-previews/` |
| 3 · Approve | Founder reviews the preview, handoff checklist and Notion alignment before granting Go |
| 4 · Merge | Approved specs in `03-production-handoff/` merge to `main` for Track 1 / Track 2 builds |

The README stays designed and current: any change to brand assets, routes, or governance also updates this file.

## Docs

| Read this | For |
|---|---|
| [`DESIGN.md`](DESIGN.md) | Light Gold Authority colors, type, crop marks and components |
| [`assets/`](assets/) | `banner.png`, `authorityhatch-logo.png`, `authorityhatch-icon.png`, `favicon-32x32.png`, `apple-touch-icon.png` |
| [`01-drafts/businesses/`](01-drafts/businesses/) | Per-business Advisory + BD drafts (AIwithTahir, 911MAKERS, ToolHatch, SEOHatch, AuthorityHatch) |
| [`01-drafts/website-architecture-spec.md`](01-drafts/website-architecture-spec.md) | Dual-track sitemap and page-by-page wireframe blueprint |
| [`03-production-handoff/SEO_ROBOTS_SCHEMA_FOUNDATION.md`](03-production-handoff/SEO_ROBOTS_SCHEMA_FOUNDATION.md) | Production `robots.txt`, split sitemaps and `JSON-LD` contract |
| [`03-production-handoff/HANDOFF_CHECKLIST.md`](03-production-handoff/HANDOFF_CHECKLIST.md) | Pre-merge QA, security and Founder sign-off gate |

## License

© AIwithTahir. All rights reserved. AuthorityHatch brand assets, verification ledgers, and client portfolio records belong to their respective owners and may not be reused without permission.

<div align="center"><sub>Owned by <b>AIwithTahir</b> · Advisory &amp; Architecture by <b>Gemini</b></sub></div>