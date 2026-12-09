# SOLUTIONING.md — KILAT Pre-Order Landing Page

> Every agent working on this project must read this file first so all decisions, constraints, and tasks are clear without asking questions.

## 1. What It Is and Why
- **What it is:** A single-page pre-order website for **KILAT**, Nadia's new Lime & Lychee sparkling soda launching next month.
- **Why:** People on Instagram keep asking where to order. This page gives Nadia's Instagram followers (ages 18–30) an immediate, ice-cold look at the product and a one-click path to pre-order before launch.
- **Target outcome:** **500 pre-orders in 30 days** at **Rp 99.000 per pack of 6 cans** (pay on delivery via WhatsApp).
- **5-second feel:** *"That looks ice cold and legit—I want a pack of that Lime & Lychee soda right now."*

---

## 2. Rules for Version 1
- **One static web page (`public/index.html`), no server** — keeps v1 fast to ship and zero-cost to host without backend maintenance.
- **Main action is a direct WhatsApp link (`https://wa.me/6281200000000` with a pre-filled pre-order text)** — Nadia already manages orders in WhatsApp (`+62 812 0000 0000`), so no order database or checkout form is needed.
- **Laptop-first layout (1440 px desktop viewport), mobile later** — most target visitors browse from entry-level laptops; optimizing for laptop first avoids diluting v1 scope.
- **Self-contained assets: inline CSS/JS, SVG artwork only, zero CDNs or external image files** — ensures instant loading on cheap laptops and works offline or from any static file server without broken assets.
- **Single fixed launch offer: Rp 99.000 / 6-can Lime & Lychee pack, Pay on Delivery (COD)** — eliminates cart/SKU complexity while letting buyers specify pack count or flavor notes inside the pre-filled WhatsApp message.
- **Show "ice-cold" above the fold** — condensation, crisp typography, and chilled Lime & Lychee can visuals must communicate refreshment and premium craft within 5 seconds.
- **No server, API, payment gateway, or user accounts in v1** — all dynamic persistence and online payments belong to Later (v2).

---

## 3. Tasks

### Version 1
- [x] T-1 [design] Create 3 self-contained 1440 px hero & landing page directions (`design-a.html`, `design-b.html`, `design-c.html`) using inline SVG artwork · done when all 3 files render cleanly at 1440 px with zero external requests and deliver the 5-second ice-cold feel.
- [x] T-2 [design] Build `prototype.html` from the chosen direction with review notes applied and working interactive pre-order link/preview state · done when `prototype.html` passes the 5-second test at 1440 px and demonstrates the WhatsApp pre-order action with sample pack data.
- [x] T-3 [page] Implement production static landing page in `public/index.html` with inline scripts/styles, SVG can visuals, Rp 99.000 / 6-can COD offer, and pre-filled WhatsApp CTA (`+62 812 0000 0000`) · done when `public/index.html` matches the approved prototype and opens cleanly at `http://localhost:3000`.
- [x] T-4 [check] Verify `public/index.html` against all 4 checks in `brief.md` (laptop layout, 5-second cold impression, working `wa.me/6281200000000` link with pre-filled message, zero server/API/mobile-only bloat) · done when all 4 `Done when` checks evaluate to True in a local browser.

### Later (Out of Scope for v1)
- **Version 2 — Server & API:** Backend order intake endpoint, persistent pre-order tracking toward the 500-pack goal, and automated confirmation / inventory caps.
- **Mobile version:** Dedicated responsive mobile layout for Instagram in-app browser traffic (375 px–430 px viewports).
- **Payments & fulfillment extras:** Online payment gateway integration (QRIS / e-wallet) alongside COD, plus delivery-zone validation.

---

## 4. Change Log
- `2026-12-09` — v1 planned
- `2026-12-09` — v1 designed (`design-a.html`, `design-b.html`, `design-c.html`, `prototype.html`), built (`public/index.html`), and verified (`T-1`–`T-4` checked)
