# SOLUTIONING — KILAT Pre-Order Landing Page (v1)

> Read this file before working on the project. It is the single source of decisions for v1 so no follow-up questions are needed.

## 1. What it is and why
- **What:** A premium, single-page landing page for **KILAT**, a new lime & lychee sparkling soda launching next month.
- **Who:** Instagram followers aged **18–30** who keep asking where to order; most visit on **cheap laptops**.
- **Why:** Convert that interest into reservations with a clear, desirable offer. **Goal:** **500 pre-orders in 30 days** (counted as WhatsApp pre-order messages received by Nadia).
- **Offer:** **Rp 99.000 per pack of 6 cans**, **pay on delivery**. Main action is a WhatsApp link to **+62 812 0000 0000** with a pre-filled pre-order message.
- **Feel (5 seconds):** “This looks ice-cold and premium — I want a pack right now.” (Source: `brief.md`.)

## 2. Rules for version 1 (decision · why)
- **One web page (single static file/page) · why:** v1 must be simple to ship and review with no moving parts.
- **No server, no API, no backend/database/CMS · why:** Nadia already handles orders manually; v1 avoids build/ops complexity.
- **Main action is a link (WhatsApp `wa.me` to +62 812 0000 0000 with pre-filled message) · why:** meets “no server/form submission” constraint and routes orders to Nadia’s existing workflow.
- **Pay on delivery, reservation via WhatsApp (not online payment) · why:** matches how Nadia operates today; reduces friction for first-time buyers.
- **Laptop-first layout (optimize for common laptop widths; cheap-laptop friendly) · why:** primary audience device; performance and clarity matter on modest hardware.
- **Phone/mobile optimization is out of scope for v1 · why:** explicit constraint; ship laptop-first now, mobile later.
- **Hero must show the can/product with ice-cold premium visual treatment · why:** the “feel in 5 seconds” is the conversion driver.
- **Show the full offer above the fold: KILAT lime & lychee, Rp 99.000 / pack of 6 cans, pay on delivery, launching next month · why:** visitor must understand and act without scrolling or guessing.
- **No invented business facts (no fake delivery zones, stock caps, fees, exact launch date) · why:** keep copy honest; only confirmed details are displayed.
- **Language/tone: simple, premium, direct (English or light EN/ID mix acceptable) · why:** fits 18–30 Instagram audience and premium positioning.
- **No brand assets provided = propose a premium ice-cold look (cold palette, frost/condensation cues, clean type, can visual/placeholder) · why:** v1 must still communicate “premium & ice-cold” without blocking on assets.
- **Static, lightweight implementation (no heavy frameworks required) · why:** loads well on cheap laptops and keeps the deliverable portable.

## 3. Tasks

### Version 1 (max 5)
- [x] T-1 [design] Define the laptop-first hero layout and ice-cold premium visual direction (palette, type, frost/condensation cues, can focal point) · done when a clear hero composition spec exists showing can placement, headline/offer/CTA hierarchy, and the cold-premium look.
- [x] T-2 [page] Build the single static landing page (`index.html`, self-contained CSS/assets as needed) with hero, offer copy (lime & lychee, Rp 99.000 / pack of 6 cans, pay on delivery, launching next month), and “how it works” + contact · done when the page renders locally by opening the file with no server and shows the full offer above the fold on a typical laptop viewport.
- [x] T-3 [page] Implement the main CTA as a WhatsApp link to `https://wa.me/6281200000000` with a pre-filled pre-order message (KILAT, pack of 6, quantity/name/city prompt) · done when clicking the CTA opens WhatsApp targeting +62 812 0000 0000 with the pre-filled message.
- [x] T-4 [check] Verify v1 rules and brief “Done when” checks: static/no server, laptop-first, offer visible in hero, CTA is a working link, ice-cold premium feel present · done when all 4 brief checks are TRUE and no out-of-scope features (server/API/mobile-specific build/payment) were added.
- [x] T-5 [check] Copy/assumption QA: confirm no invented facts, price/pack/pay-on-delivery/WhatsApp number are exact, and assumptions remain documented · done when page text matches confirmed details only and `brief.md`/`SOLUTIONING.md` assumptions are consistent.

### Later
- **Version 2:** a server and an API (order capture/storage, admin view, integrations).
- **Version 2:** a mobile version (mobile-optimized/responsive layout and performance pass).
- **Later backlog:** online payment/checkout, inventory/stock limits, delivery zones/fees, analytics, CMS/multi-page.

## 4. Change log
- **2026-12-09** — v1 planned.
- **2026-12-09** — v1 built: Design A "Glacier Clean" prototype chosen; `public/index.html` created (self-contained static, laptop-first 1440x900, hero can + ice-cold premium visuals, WhatsApp CTA link with pre-filled message). T-1–T-5 checked and marked done. No server started.
