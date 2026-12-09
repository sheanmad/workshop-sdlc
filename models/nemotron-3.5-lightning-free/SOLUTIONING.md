# SOLUTIONING.md – KILAT Premium Pre‑order Page

## 1. What it is and why (from the brief)

**KILAT** is a new sparkling soda in lime & lychee flavours, founded by Nadia. The launch is next month and Instagram followers are already asking where to order. The goal is to collect **500 pre‑orders in 30 days**. This file defines a *version‑1* solution that:

- Provides a single landing page for Nadia’s Instagram followers (ages 18‑30).
- Conveys a **premium, ice‑cold** visual feel so visitors instantly desire the product.
- Requires **no server, no API, no backend** – a static page that can be hosted for free and linked from Instagram’s “link‑in‑bio”.
- The **main action** is a link that opens WhatsApp (+62 812 0000 0000) so Nadia can handle orders manually (pay‑on‑delivery).
- Must look great on cheap laptops (low‑resolution, 1366×768) as the primary screen, with phone layout deferred to v2.

---

## 2. Rules for version 1 – one decision per line (with why)

- **One static web page** – eliminates need for a server, reduces cost, and can be deployed on GitHub Pages or similar free hosting.  
- **Laptop‑first layout** – the majority of visitors use cheap laptops; design must work at 1366×768 without horizontal scroll.  
- **No server, no database, no API** – keeps development fast, zero hosting cost, and avoids backend complexity for launch.  
- **Main action is a single WhatsApp link** – the CTA “Pre‑order now” opens `whatsapp://send?phone=+6281200000000`; this matches Nadia’s existing order workflow.  
- **Premium ice‑cold visual theme** – cool colour palette (blues/whites), high‑quality can imagery, crisp typography to create the “I want one” feeling within 5 seconds.  
- **Lightweight assets only** – optimized images, no heavy frameworks (e.g., no React, no jQuery), ensuring page loads < 3 s on low‑spec laptops.  
- **Minimal copy** – headline, short tagline, price (Rp 99.000 per pack of 6), flavour names, WhatsApp CTA; no lengthy paragraphs.  
- **No mobile‑first layout** – phone design is out of scope for v1; will be addressed in v2.  
- **No payment gateway, no order tracking** – pay‑on‑delivery is handled manually via WhatsApp; no cart or inventory system needed yet.  
- **No SEO or analytics scripts** – the page is a direct response to Instagram traffic; tracking can be added later.

---

## 3. Tasks – version 1 (at most 5) and later (v2)

### Version 1 tasks
- [x] **T-1 design · done when** the visual mock‑up conveys a premium, ice‑cold feel (cool palette, can imagery, crisp typography) and is approved by Nadia.  
- [x] **T-2 page · done when** a single static HTML/CSS page renders correctly at 1366×768 laptop resolution without horizontal scroll.  
- [x] **T-3 check · done when** the “Pre‑order now” link opens WhatsApp with +62 812 0000 0000 and works in Chrome and Edge.  
- [x] **T-4 check · done when** the page loads in under 3 seconds on a typical low‑spec laptop (network throttling, optimized images).  
- [x] **T-5 copy · done when** headline, tagline, price, flavours, and CTA are present, concise, and free of jargon.

### Later (version 2)
- [ ] **T‑L server & API** – set up a lightweight backend (e.g., Node/Express or serverless function) to capture pre‑order data, store orders, and provide a simple dashboard for Nadia.  
- [ ] **T‑L mobile version** – design and build a phone‑first responsive layout that adapts the same content for small screens, with touch‑friendly WhatsApp CTA.

---

## 4. Change log

| Date (UTC) | Version | Note |
|------------|---------|------|
| 2026‑12‑09 | v1 planned | Initial solution plan for KILAT premium pre‑order page; based on brief and Nadia’s requirements. |
| 2026‑12‑09 | v1 completed | Page public/index.html created; all version‑1 tasks T‑1 through T‑5 ticked; change‑log updated. |

---
*This file is intended for any agent that works on the KILAT project, so they can read it once and never have to ask for clarification on scope, rules, or tasks.* 