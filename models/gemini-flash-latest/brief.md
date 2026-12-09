# KILAT Pre-Order Landing Page — Brief (v1)

## Goal
**500 pre-orders in 30 days** via WhatsApp from Instagram traffic ahead of next month's launch.

## Who It Is For
- **Audience:** Nadia's Instagram followers, ages 18–30, who already follow KILAT and ask where to buy.
- **Device priority (v1):** Visitors on entry-level laptops (standard laptop screen first; mobile layout comes later).

## Feel in 5 Seconds
*"That looks ice cold and legit—I want a pack of that Lime & Lychee soda right now."*

Visitors should immediately see a crisp, chilled can, understand what KILAT is (sparkling Lime & Lychee soda, Rp 99.000 for 6 cans, pay on delivery), and know they can reserve a pack in one click.

---

## Scope — Version 1

### In Scope
- **Single static landing page** designed for a laptop screen (no server, no backend).
- **Ice-cold product showcase** featuring KILAT Lime & Lychee sparkling soda (using bespoke lightweight visuals/SVG so it loads fast even on cheap laptops).
- **Clear offer & pre-order details:** Rp 99.000 per pack of 6 cans, pay on delivery (COD), launching next month.
- **Main action as a direct link:** A prominent pre-order button linking to Nadia's WhatsApp (`https://wa.me/6281200000000` with a pre-filled pre-order message).

### Out of Scope (Later)
- Backend server, API, or database for storing orders.
- Online payment processing or shopping cart checkout.
- Mobile-first / responsive phone layout (scheduled after v1).
- Live inventory counter, user accounts, or delivery-tracking dashboard.

---

## Assumptions
- **Pack & flavor selection:** The Rp 99.000 6-can pack is offered as a signature Lime & Lychee launch pack (or customers specify their flavor split and pack count directly in the pre-filled WhatsApp message).
- **Launch & delivery:** Batch 1 ships next month; exact delivery coverage and dates are confirmed by Nadia in the WhatsApp chat before cash/transfer on delivery.
- **Assets & copy:** No studio photography or final regulatory copy is provided yet, so v1 uses crisp vector/SVG can artwork and concise launch copy that works offline/without external CDNs.

---

## Done When (4 Checks)
1. **Single laptop page, no server:** Opening `index.html` (or serving static files) renders a complete, self-contained landing page sized cleanly for a laptop screen with zero backend dependencies. — `[ ] True / False`
2. **5-second cold & craveable impression:** Within 5 seconds above the fold, a visitor sees the KILAT Lime & Lychee can, the "ice-cold sparkling soda" positioning, and the Rp 99.000 / 6-can price. — `[ ] True / False`
3. **Working WhatsApp pre-order link:** Clicking the primary pre-order CTA opens `wa.me/6281200000000` (`+62 812 0000 0000`) with a pre-filled pre-order message mentioning KILAT, the 6-can pack (Rp 99.000), and pay-on-delivery. — `[ ] True / False`
4. **No out-of-scope features:** The page contains no server calls, API integrations, payment forms, or mobile-only workarounds. — `[ ] True / False`
