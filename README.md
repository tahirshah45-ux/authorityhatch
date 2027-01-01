# AuthorityHatch

**Evidence-Backed SME Growth Publication & Verified Business Credibility Platform**

[![Status: Draft / Pre-Launch](https://img.shields.io/badge/Status-Draft%20%2F%20Pre--Launch-D97706?style=flat-square)](#5-rollout--validation-gates-90-day-plan)
[![Owner: AIwithTahir](https://img.shields.io/badge/Owner-AIwithTahir-111827?style=flat-square)](#3-founding-verified-ecosystem-profiles--disclosures)
[![Branch: gemini-advisory](https://img.shields.io/badge/Advisory%20Branch-gemini--advisory-1D4ED8?style=flat-square)](#2-gemini-advisory-branch-workflow)
[![Repository: GitHub](https://img.shields.io/badge/GitHub-tahirshah45--ux%2Fauthorityhatch-181717?style=flat-square&logo=github)](https://github.com/tahirshah45-ux/authorityhatch)

> **Governance Notice:** AuthorityHatch (working name; domain/trademark check pending) is owned and built by **AIwithTahir**. No old Blogger content has been deleted, no domain purchased, no billing activated, and no post auto-published. Authority means verified facts, expertise, and transparent citations—never purchased rankings or pay-to-verify scores.

---

## 1. Mission & Dual-Track Architecture

Small and medium business owners struggle to separate real operational software and trustworthy providers from hype and paid listicles. **AuthorityHatch** strictly separates its editorial pilot from its multi-tenant SaaS portal:

| Track | Channel / Stack | Scope & Core Routes | Timeline |
| :--- | :--- | :--- | :--- |
| **Track 1 · Editorial Publication** | Blogger Pilot (OAuth API, draft-only at start) | `/`, `/guides`, `/comparisons`, `/case-studies`, `/tools`, `/interviews`, `/about`, `/editorial-policy`, `/corrections`, `/privacy`, `/terms`, `/contact` | Days 1–30 |
| **Track 2 · First-Party SaaS Portal** | Dedicated First-Party Web App + Scoped APIs | `/directory`, `/business/[slug]`, `/claim`, `/pricing`, `/dashboard`, `/dashboard/analytics`, `/dashboard/inquiries`, `/developers/api` | Days 31–90 |

---

## 2. Gemini Advisory Branch Workflow

To keep `main` strictly Founder-gated while allowing continuous advisory work, all Gemini drafts, interactive previews, and production-ready handoffs live on the dedicated **`gemini-advisory`** branch in three staged folders:

```text
authorityhatch/ (branch: gemini-advisory)
├── README.md                                  # Project overview & branch governance
├── 01-drafts/
│   └── website-architecture-spec.md           # Sitemap, Editorial Trust tokens & wireframes
├── 02-previews/
│   └── authorityhatch_prototype.html          # Clickable HTML prototype (4 verified profiles)
└── 03-production-handoff/
    └── HANDOFF_CHECKLIST.md                   # QA, security & Founder sign-off gate for main
```

**Promotion Rule:** `01-drafts/` → `02-previews/` (visual & functional QA) → `03-production-handoff/` (signed off by Founder / Dot / Codex) → Pull Request from `gemini-advisory` into `main`.

---

## 3. Founding Verified Ecosystem Profiles & Disclosures

| Profile | Official URL | Role | Public Disclosure | Verified Grounding |
| :--- | :--- | :--- | :--- | :--- |
| **AIwithTahir** | [aiwithtahir.com](https://aiwithtahir.com) | Technology Business & Platform Owner | Founder-led tech business (LLC not registered) | Nora infrastructure, B.A.T.T.L.E agent ops, Founder CRM (`7faace7` QA PASS) |
| **911MAKERS** | [911makers.com](https://911makers.com) | Independent Global Digital Agency | Independent operating business; portfolio relationship disclosed | Active 90-day GSC SEO pilot (16 Dec 2026 – 15 Mar 2027), 19-point pre-launch gate |
| **ToolHatch** | [toolhatch.net](https://toolhatch.net) | Free Utility & Calculator SaaS | Portfolio product under AIwithTahir | 58 utility entries in source registry; supplies Tuesday tutorial tools |
| **SEOHatch** | *Open-source engine (standalone domain pending)* | AI SEO & GEO/AEO Audit Engine | Portfolio engine under AIwithTahir | Real-data GSC & crawler auditing; zero guaranteed-ranking claims |

---

## 4. Editorial Trust Design System

- **Palette:** Charcoal Ink `#111827` · Warm Paper `#FAF9F6` · Surface White `#FFFFFF` · Editorial Cobalt `#1D4ED8` · Trust Emerald `#059669` (*strictly verified facts*) · Caution Amber `#D97706` (*disclosures & unclaimed notices*).
- **Typography:** `Newsreader` / `Georgia` (editorial serif) · `Inter` (UI/directory) · `JetBrains Mono` (metrics/API specs).
- **Anti-Deception Badge Rule:** Verified profiles show an Emerald `Verified Ownership` badge with a dated Public Verification Fact Ledger; unclaimed listings show a neutral gray `Unclaimed · Not Verified` badge and explicit disclaimer banner.

---

## 5. Rollout & Validation Gates (90-Day Plan)

| Phase | Core Deliverables | Validation Target (Hypothesis, Not Forecast) |
| :--- | :--- | :--- |
| **Days 1–7** | Read-only Blogger audit & XML/theme backup; niche/brand confirmation; 10-topic queue | Baseline verified, 10 candidate topics, 5 reviewed drafts |
| **Days 8–30** | Manual editorial publishing (3–5 reviewed posts/wk); GSC & analytics setup | 15–20 useful articles, baseline GSC metrics, first 10 opt-in users |
| **Days 31–60** | Free directory prototype, manual business verification, first-party portal prototype | 30–40 total articles, 25 claimed profiles, 10 feedback interviews |
| **Days 61–90** | Analytics, attribution, paid-tier & scoped API prototype, Founder review | 45–60 useful articles, 50 claimed profiles, 10 paid-pilot EOIs |

> **Paid Pilot Gate:** No paid subscriptions (`$9` / `$19` / `$49`) activate until AuthorityHatch reaches **1,000+ measured monthly organic sessions** and **50+ credible claimed profiles**, with explicit Founder approval.

---

## 6. Local Preview

```bash
git clone -b gemini-advisory https://github.com/tahirshah45-ux/authorityhatch.git
cd authorityhatch
# Open 02-previews/authorityhatch_prototype.html in any modern browser
```

---

*Maintained under **AIwithTahir** ([github.com/tahirshah45-ux/authorityhatch](https://github.com/tahirshah45-ux/authorityhatch)) · Advisory Branch (`gemini-advisory`) curated by Gemini (1 January 2027).*
