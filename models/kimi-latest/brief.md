# KILAT — Pre-Order Landing Page · Brief v1

**Client:** Nadia, founder of KILAT · **Date:** 2026-12-09 · **Status:** v1 planned

KILAT is a new sparkling soda (lime & lychee) launching next month. Instagram
followers keep asking where to order. This page turns that attention into
pre-orders.

## The goal as a number

**500 pre-orders in the first 30 days** (at Rp 99.000/pack ≈ Rp 49,5 jt in
orders). Every design decision is judged against this: does it move an
Instagram visitor to tap the WhatsApp button?

## Who it is for

Nadia's Instagram followers, **18–30**, arriving from the link in bio. They
browse on **cheap laptops**, so the page must be light and fast. They already
trust WhatsApp — Nadia takes orders there today.

## Feel in 5 seconds

*"That can looks ice cold. I want one — and I can order it right now."*

Premium here means cold and craveable: condensation, frost, a can you can
almost feel. Not luxury-gold, not corporate. If a viewer doesn't feel thirst
in 5 seconds, the page failed.

## The offer (facts from Nadia)

- Product: sparkling soda, two flavors — **Lime** and **Lychee**
- Price: **Rp 99.000 per pack of 6 cans** (single SKU, keeps the page simple)
- Payment: **pay on delivery**
- Ordering: **WhatsApp +62 812 0000 0000** — she already runs orders there

## In scope — version 1

- **One landing page**, designed for a 1440 px laptop screen
- **No server.** One self-contained HTML file; visuals drawn in SVG/CSS, no
  image files, no CDN — fast on a cheap laptop
- **Main action is a link:** the CTA opens WhatsApp (`wa.me/6281200000000`)
  with a pre-filled order message (name, flavor choice, number of packs)
- Hero built around the can — the "ice cold" moment, above the fold
- The offer: both flavors, Rp 99.000/pack of 6, pay on delivery
- Short FAQ: payment on delivery, launch timing, delivery
- Launch countdown (client-side JS; placeholder date until Nadia confirms) —
  *first candidate to cut if v1 needs to shrink*

## Out of scope — version 1 (Later)

- Server, API, order database, order tracking (v2)
- Online payment / payment gateway (v2)
- Mobile layout (comes after v1, per plan)
- Multiple SKUs, merch, store locator, analytics dashboard

## Assumptions (my judgement — Nadia can correct any of these)

1. **Language:** mixed — short English display headlines, Bahasa Indonesia
   body copy. Fits a premium 18–30 Indonesian Instagram audience.
2. **Flavor choice:** a pack can be all-Lime, all-Lychee, or mixed (3+3);
   chosen inside the pre-filled WhatsApp message, no extra UI.
3. **Launch date:** not confirmed, so the countdown ships with a placeholder
   date in one clearly marked line Nadia can edit.
4. **Delivery area & cost:** confirmed per-order in the WhatsApp chat; the
   page doesn't promise a region or shipping price.
5. **Brand assets:** none exist yet, so the full visual identity (logo, type,
   colors, can art) is invented for this page and drawn in SVG.

## Done when (4 true/false checks)

1. Clicking the pre-order CTA opens a WhatsApp chat to **+62 812 0000 0000**
   with a pre-filled message stating flavor choice and number of packs.
2. On a 1440×900 laptop screen, a first-time visitor sees **the can, the
   price (Rp 99.000/6), and the CTA without scrolling**.
3. The page is **one HTML file that works fully offline** — no server, no
   CDN, no external requests.
4. Five-second test: a first-time viewer, shown the page for 5 seconds, can
   say it's an **ice-cold premium soda (lime & lychee)** and that you
   **order via WhatsApp**.
