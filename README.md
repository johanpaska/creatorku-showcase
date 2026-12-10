# Creatorku

Two-sided creator-brand marketplace and campaign workspace built for Indonesian creator commerce — combining creator discovery, AI matching, structured briefs, automated contracts, payment holding, 9:16 content review, and payout workflows.

**Live:** [creatorku.web.id](https://creatorku.web.id) · **Interactive Demo (Brand & Creator):** [creatorku.web.id/brand](https://creatorku.web.id/brand)

> **Note:** Creatorku is a commercial, closed-source product. This repository contains no proprietary source code — it documents the product capabilities and system architecture for portfolio reference.

---

## Core Features

### 1. Creator Discovery & Decision Cards
- Multi-filter discovery across **100+ UGC creators** by niche (`Beauty`, `Food`, `Lifestyle`, `Tech`, `Travel`), city, platform (`TikTok`, `Instagram Reels`), budget range, and verified analytics status.
- Standardized creator cards designed around hiring decisions rather than vanity metrics: starting price, rating, average views, response speed, completion rate, weekly/monthly availability, and explicit **analytics source, confidence, and freshness timestamp**.

### 2. AI Match & AI Brief Generator
- **AI Match** recommends creators aligned with campaign goals, niche, target audience, and budget (metered per brand subscription tier).
- **AI Campaign Brief Generator** structures product details, campaign objectives, deliverables, usage licenses (e.g. organic social rights), deadlines, and revision limits before offers go out.

### 3. Dual Workspace Architecture
- **Brand Workspace:** Live campaign pipeline tracking active campaigns, open-campaign applicant comparisons, funded payment holding balances, and prioritized action queues (compare applicants, review submitted drafts, confirm payments).
- **Creator Workspace & Public Storefront (`Creator Link Page`):** Free public storefront for creators on V1 featuring portfolio items, rate cards, ready-to-order service packages (turnaround days, revision counts, license scope), direct inquiry forms, incoming brand offers, digital contract signing, and a payout/wallet tracker.

### 4. End-to-End Campaign Workflow & Payment Holding Core
- Supports both **direct hire from discovery** and **open campaign briefs** with applicant selection — both paths converge into the same formal offer and contract pipeline so no job bypasses payment guardrails.
- Transparent fee breakdown (`creator fee + platform fee`) displayed prior to funding; funds stay in **payment holding** until deliverables pass review.
- **9:16 Content Draft Review:** Creators submit vertical video drafts directly in-platform; brands approve or request bounded revisions, triggering payout release and full workflow audit logging (including dispute handling).

### 5. Tiered Brand SaaS Billing & Analytics
- **Free (`Rp0/mo`):** Limited monthly discovery searches (10/mo), basic creator profiles, draft campaigns, and analytics teasers.
- **UMKM (`Rp199k/mo`):** 200 searches/mo, 30 AI Matches/mo, core analytics (followers, engagement, avg. views, source/confidence/last-updated), shortlists, offers, and full campaign management.
- **Corporate (`Rp499k/mo`):** 1,000 searches/mo, 150 AI Matches/mo, advanced analytics with fraud signals, trend tracking, exports, saved talent pools, and campaign reporting.
- **Creators:** Free on V1 (storefront, packages, portfolio, and inquiries without a subscription).

### 6. Zero-Friction Interactive Evaluation Sandbox
- Available at [creatorku.web.id/brand](https://creatorku.web.id/brand): 1-click role switching between **Brand Demo** (`GlowLab Skincare`) and **Creator Demo** (`Vania Putri`) with realistic seeded campaigns, offers, 9:16 drafts, and simulated payment holding so evaluators can test both sides without manual sign-up.

---

## Interactive Demo Walkthrough

Visit **[creatorku.web.id/brand](https://creatorku.web.id/brand)** to evaluate both sides of the marketplace with zero registration:

| Demo Role | Persona | Flows You Can Test Immediately |
| :--- | :--- | :--- |
| **Brand Demo** | GlowLab Skincare (D2C Beauty) | Filter 100+ UGC creators, run AI Brief Generator, send contract offer, inspect simulated payment holding, review 9:16 drafts & release payout |
| **Creator Demo** | Vania Putri (Top UGC Creator, Bandung) | Review incoming brand offers, sign digital contracts, submit 9:16 vertical video drafts, handle revisions, inspect public LinkPage storefront & payout wallet |

---

## System & Workflow Architecture

```mermaid
flowchart LR
  subgraph Discovery["1. Discovery & Matching"]
    Search["Filter Discovery (Niche, City, Platform, Budget)"]
    AIMatch["AI Match & AI Brief Generator"]
    OpenBrief["Open Campaign Brief & Applicants"]
  end

  subgraph Agreement["2. Offer, Contract & Holding"]
    Offer["Formal Offer & Automated Contract"]
    Holding["Payment Holding Core (Creator Fee + Platform Fee)"]
  end

  subgraph Fulfillment["3. Production, Review & Payout"]
    Draft["Creator 9:16 Video Draft Submission"]
    Review["Brand Approval / Bounded Revisions"]
    Payout["Payout Release & Audit Trail"]
  end

  Search --> Offer
  AIMatch --> Offer
  OpenBrief --> Offer
  Offer --> Holding
  Holding --> Draft
  Draft --> Review
  Review -->|Approved| Payout
  Review -->|Revision| Draft
```

---

## Technical Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js (App Router, React Server Components), TypeScript |
| **Edge Runtime & Hosting** | OpenNext + Cloudflare Workers / Edge (`cfEdge` + `cfWorker`) |
| **UI & Styling** | Tailwind CSS, responsive dual-workspace dashboard & public storefront |
| **AI & Workflow** | AI Match & campaign brief generation, state-driven offer/contract/holding pipeline |

---

## Author

Built by **[Johan Paska](https://github.com/johanpaska)**.  
Live product: [creatorku.web.id](https://creatorku.web.id) · Interactive demo: [creatorku.web.id/brand](https://creatorku.web.id/brand)
