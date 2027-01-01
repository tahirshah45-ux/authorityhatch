# AuthorityHatch — Production-Ready Handoff Checklist

- **Stage:** `03-production-handoff` (Branch: `gemini-advisory`)
- **Target Merge Branch:** `main` (Requires explicit Founder approval)
- **Advisory Reviewer:** Gemini (1 January 2027)

---

## 1. Ready-to-Review Artifacts on `gemini-advisory`

| Artifact | Path | QA Status | Notes |
| :--- | :--- | :--- | :--- |
| Repository Overview & Branch Governance | `README.md` | Ready | Includes dual-track architecture, disclosures, and promotion rules |
| Website-Level Architecture Spec | `01-drafts/website-architecture-spec.md` | Ready | Mirrors Notion Section 8 spec |
| Interactive Clickable Prototype | `02-previews/authorityhatch_prototype.html` | QA PASS | Verified zero runtime errors; includes 4 real ecosystem profiles + unclaimed demo |

---

## 2. Pre-Merge Gate into `main` (Founder / Dot / Codex)

- [ ] **Brand & Domain Check:** Confirm `AuthorityHatch` final domain & trademark clearance before public launch.
- [ ] **Blogger Baseline Backup:** Complete read-only audit and full XML + theme backup of existing Blogger account before any edits.
- [ ] **Portfolio Disclosure Verification:** Confirm transparent disclosures on **AIwithTahir** (LLC not registered), **911MAKERS** (independent agency), **ToolHatch**, and **SEOHatch** match current legal/operating status.
- [ ] **19-Point Pre-Launch Gate:** Run SEOHatch / 911MAKERS 19-point pre-launch technical SEO & security audit prior to Track 2 production deployment.
- [ ] **Security & Auth Gate (Track 2):** Enforce Google OAuth/OIDC + MFA, strict tenant isolation, zero in-house password/card storage, and rate-limited scoped APIs.
- [ ] **Paid Pilot Gate:** Keep billing disabled until `1,000+` measured monthly organic sessions and `50+` credible claimed profiles are verified and approved by Founder.

---

## 3. Advisory Escalation & Next Handoff

Once Founder approves the current prototype on `gemini-advisory`, the next advisory batch will add:
1. `01-drafts/first-10-sme-topics.md` — First 10 Pakistani SME editorial topics for Days 1–30 Blogger pilot.
2. `01-drafts/editorial-policy-and-corrections.md` — Publishable Editorial Policy and Corrections Log templates.
3. `03-production-handoff/track2-api-contract.md` — Scoped API & tenant schema contract for Codex implementation.
