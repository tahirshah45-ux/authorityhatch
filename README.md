<p align="left">
  <img src="assets/authorityhatch-logo.png" alt="AuthorityHatch - Light Gold Authority Registry" height="64" />
</p>

# AuthorityHatch

**Light Gold Authority - Evidence-Backed SME Publication, Verified Business Portfolio & Startup Opportunity Platform**

[![Status: Draft / Pre-Launch](https://img.shields.io/badge/Status-Draft%20%2F%20Pre--Launch-B88A1E?style=flat-square)](#rollout--validation-gates)
[![Advisory Branch: gemini-advisory](https://img.shields.io/badge/Branch-gemini--advisory-141210?style=flat-square)](#gemini-advisory--business-development-workspace)
[![Owner: AIwithTahir](https://img.shields.io/badge/Owner-AIwithTahir-8F6A12?style=flat-square)](#founding-verified-business-profiles)
[![Repository: GitHub](https://img.shields.io/badge/GitHub-tahirshah45--ux%2Fauthorityhatch-181717?style=flat-square&logo=github)](https://github.com/tahirshah45-ux/authorityhatch)

[Architecture](#dual-track-architecture) · [Brand Assets](#brand-assets--favicon) · [Design System](DESIGN.md) · [Business Drafts](#gemini-advisory--business-development-workspace) · [SEO & Robots](03-production-handoff/SEO_ROBOTS_SCHEMA_FOUNDATION.md) · [Handoff Gate](03-production-handoff/HANDOFF_CHECKLIST.md)

> **Governance Notice:** AuthorityHatch (working name; domain and trademark check pending) is owned and built by **AIwithTahir**. No old Blogger content has been deleted, no domain purchased, no billing activated, and no post auto-published. Authority means verified facts, transparent ownership, and clean search indexing - never paid rankings.

---

## Brand Assets & Favicon

| Asset | Path | Usage |
| :--- | :--- | :--- |
| **Primary Logo Lockup** | `assets/authorityhatch-logo.png` | README banner, light-surface documentation & editorial headers |
| **Extracted Gold Icon** | `assets/authorityhatch-icon.png` | Navbar brand badge, footer mark & social avatar (`512x512` transparent) |
| **Browser Favicon (PNG)** | `assets/favicon-32x32.png` | Standard modern browser tab favicon (`32x32` high-contrast badge) |
| **Apple Touch Icon** | `assets/apple-touch-icon.png` | iOS / mobile home-screen shortcut icon (`180x180`) |

---

## Dual-Track Architecture

| Track | Stack & Surface | Core Routes | Timeline |
| :--- | :--- | :--- | :--- |
| **Track 1 - Editorial Publication** | Blogger Pilot (OAuth API, draft-only at start) | `/`, `/blog`, `/guides`, `/comparisons`, `/case-studies`, `/about`, `/editorial-policy`, `/corrections` | Days 1-30 |
| **Track 2 - Verified Authority Platform** | Dedicated First-Party Web App + Scoped APIs | `/directory`, `/business/[slug]`, `/opportunities`, `/claim`, `/seo-foundation`, `/dashboard`, `/developers/api` | Days 31-90 |

---

## Gemini Advisory & Business Development Workspace

All advisory work, website design specs, brand assets, interactive previews, and per-business Business Development (BD) drafts live on the **`gemini-advisory`** branch so `main` stays Founder-gated:

```text
authorityhatch/ (branch: gemini-advisory)
├── README.md                                          # Scannable platform overview & logo banner
├── DESIGN.md                                          # Light Gold Authority design system
├── assets/
│   ├── authorityhatch-logo.png                        # Full horizontal transparent logo lockup
│   ├── authorityhatch-icon.png                        # Extracted gold A-crescent emblem (512x512)
│   ├── favicon-32x32.png                              # Browser tab favicon (32x32)
│   └── apple-touch-icon.png                           # Mobile touch icon (180x180)
├── 01-drafts/
│   ├── website-architecture-spec.md                   # Dual-track sitemap & wireframe spec
│   └── businesses/                                    # Per-business Advisory + BD drafts (Notion-aligned)
│       ├── aiwithtahir-advisory-bd.md
│       ├── 911makers-advisory-bd.md
│       ├── toolhatch-advisory-bd.md
│       ├── seohatch-advisory-bd.md
│       └── authorityhatch-advisory-bd.md
├── 02-previews/
│   └── authorityhatch_website.html                    # Full Light Gold Authority clickable prototype
└── 03-production-handoff/
    ├── HANDOFF_CHECKLIST.md                           # Pre-merge Founder / Dot / Codex gate
    └── SEO_ROBOTS_SCHEMA_FOUNDATION.md                # robots.txt, sitemap.xml & JSON-LD specs
```

---

## Founding Verified Business Profiles

| Profile | Official URL | Role | Public Disclosure | Verified Grounding |
| :--- | :--- | :--- | :--- | :--- |
| **AIwithTahir** | [aiwithtahir.com](https://aiwithtahir.com) | Platform Owner & Tech Business | Founder-led tech business (LLC not registered) | Nora infrastructure, B.A.T.T.L.E agent ops, Founder CRM (`7faace7` QA PASS) |
| **911MAKERS** | [911makers.com](https://911makers.com) | Independent Global Digital Agency | Independent operating business; portfolio relationship disclosed | 74 unique designs from 24 clients; operating since 2016; active 90-day GSC SEO pilot |
| **ToolHatch** | [toolhatch.net](https://toolhatch.net) | Free Utility & Calculator SaaS | Portfolio product under AIwithTahir | 58 utility entries in source registry; Dec 28 GSC snapshot: 680 impressions, 71 indexed |
| **SEOHatch** | *Standalone domain pending* | AI SEO & GEO/AEO Audit Engine | Portfolio engine under AIwithTahir | 19-point pre-launch gate; real-data GSC auditing; zero guaranteed-ranking claims |

---

## Rollout & Validation Gates

| Phase | Deliverables | Validation Target (Hypothesis, Not Forecast) |
| :--- | :--- | :--- |
| **Days 1-7** | Read-only Blogger audit & full XML/theme backup; Light Gold prototype sign-off; 10-topic queue | Baseline verified, 10 candidate topics, 5 reviewed drafts |
| **Days 8-30** | Manual editorial publishing (3-5 reviewed posts/wk); GSC, robots.txt & JSON-LD validation | 15-20 useful articles, baseline GSC clicks/impressions, first 10 opt-in users |
| **Days 31-60** | Verified business cards, owner profile cards, startup opportunities hub & manual verification | 30-40 total articles, 25 claimed profiles, 10 founder interviews |
| **Days 61-90** | Analytics, attribution, retention tracking, gated paid-pilot & scoped API prototype | 45-60 useful articles, 50 claimed profiles, 10 paid-pilot EOIs |

> **Paid Pilot Gate:** No paid subscriptions activate until AuthorityHatch reaches **1,000+ measured monthly organic sessions** and **50+ credible claimed profiles**, with explicit Founder approval.

---

*Maintained under **AIwithTahir** ([github.com/tahirshah45-ux/authorityhatch](https://github.com/tahirshah45-ux/authorityhatch)) - Advisory & Business Development branch (`gemini-advisory`) by Gemini (1 January 2027).*
