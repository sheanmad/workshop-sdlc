# SOLUTIONING.md — KILAT Pre-Order Landing Page (v1)

> Read this file before working on the project. It is the single source of truth for v1 scope and decisions. Source brief: `brief.md`.

## 1. What it is and why (from brief)
- **What:** A single, premium, laptop-first landing page for **KILAT**, a new lime & lychee sparkling soda, launching next month.
- **Why:** Instagram followers keep asking where to order. Nadia needs one clear link-in-bio destination where they can pre-order.
- **Goal (number):** **500 pre-orders in 30 days** after launch.
- **Who:** KILAT’s Instagram followers, ages **18–30**.
- **Feel in 5 seconds:** “This looks ice-cold and premium — I can see the KILAT can and I want one right now.” Visitor immediately understands: KILAT lime & lychee sparkling soda, **Rp 99.000 / pack of 6 cans**, pre-order via WhatsApp (pay on delivery).
- **Main action:** One link that opens WhatsApp to **+62 812 0000 0000** with a pre-filled pre-order message.

## 2. Rules for version 1 (decision · why)
- **One web page only.** · Why: single link-in-bio destination; keeps focus on pre-orders.
- **No server, no backend, no API, no database.** · Why: v1 must be static and fast to ship; Nadia handles orders manually.
- **Main action is a link (WhatsApp).** · Why: Nadia already takes orders on WhatsApp (+62 812 0000 0000); no new ops system.
- **Pre-order = WhatsApp order-intent message (pay on delivery).** · Why: no online payment in v1; confirm/fulfill manually.
- **WhatsApp link uses a pre-filled message.** · Why: reduces friction and makes orders consistent (product, pack of 6, Rp 99.000, pay-on-delivery note; customer adds name/address/quantity).
- **Laptop-first layout (optimize for ~1280–1440px).** · Why: most visitors use cheap laptops; mobile is later.
- **Hero must show the can + price + pre-order action without scrolling.** · Why: delivers the “ice-cold, want one now” moment and the offer in 5 seconds.
- **Premium “ice-cold” visual: can is the focal point, cool/frosty lime-lychee cues, clean uncluttered layout.** · Why: this is the core brand feel that drives desire.
- **Single offer only: Rp 99.000 per pack of 6 cans.** · Why: clear decision, no complexity in v1.
- **Primary copy in Bahasa Indonesia (short English accents only if supportive).** · Why: matches local IG audience 18–30.
- **Static tech: HTML/CSS (+ minimal JS only if needed).** · Why: no server constraint; easy to host anywhere.
- **No mobile-specific work, no payments, no accounts/tracking, no integrations/analytics in v1.** · Why: explicitly out of scope to hit launch fast.

## 3. Tasks

### Version 1 (max 5)
- [ ] T-1 [design] Define the “ice-cold premium” laptop hero (layout, color/type direction, lime+lychee frosty cues) with the can as focal point. · done when a clear visual spec/wireframe exists showing hero content (can, headline, Rp 99.000/pack of 6, WhatsApp CTA) above the fold at ~1366px wide.
- [ ] T-2 [page] Build the static landing page (`index.html` + styles, optional minimal JS) with Bahasa Indonesia copy, the offer, and a KILAT can visual/wordmark placeholder that can be swapped. · done when the page renders locally as static files with no server/API and shows the full hero offer on a laptop-width view.
- [ ] T-3 [page] Wire the main CTA as a WhatsApp link to `+62 812 0000 0000` with a pre-filled pre-order message (KILAT, pack of 6, Rp 99.000, pay on delivery, prompts for name/address/quantity). · done when clicking the CTA opens WhatsApp chat to the correct number with the pre-filled message.
- [ ] T-4 [check] Verify against the v1 “Done when” checks in `brief.md` (hero clarity, WhatsApp link, static+laptop-first, premium ice-cold look). · done when all 4 brief checks are marked true with a quick manual pass noted.
- [ ] T-5 [check] Do a final content/QA pass (price/pack text, contact number, link encoding, no broken assets) and confirm the page is ready to share as an Instagram bio link. · done when the single shareable page has correct offer details and a working CTA.

### Later
- **Version 2:** a server and an API (order capture/management, integrations).
- **Version 2:** a mobile version (mobile-optimized/responsive layout).
- (Also later, per brief: online payment, accounts/tracking, analytics/email/SMS, multi-page.)

## 4. Change log
- 2026-12-09 — v1 planned.