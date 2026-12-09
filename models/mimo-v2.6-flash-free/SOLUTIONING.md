# SOLUTIONING.md — read this before working on KILAT

## 1. What it is and why

KILAT is a new sparkling soda (lime and lychee), launching next month. Founder Nadia keeps getting "where do I order?" comments on Instagram. This project is **one premium landing page that turns those comments into pre-orders**: 500 pre-orders in 30 days. The audience is her Instagram followers, 18–30, on cheap laptops, deciding in seconds. "Premium" means *ice cold* — you see the can and you want one. Orders are **pay on delivery** and happen on Nadia's existing WhatsApp (+62 812 0000 0000); the page's only job is to start that chat with the order already written. Full context lives in [brief.md](brief.md) — read it if anything here seems thin.

## 2. Rules for version 1

Each rule is one line: the decision, then why.

- **One web page** — the visitor never navigates away, because 500 orders in 30 days means converting on the first visit.
- **No server, no API, no database, no build step** — just static HTML/CSS/JS files, because anything else adds cost and failure points before a one-month campaign.
- **The main action is a link** — a `wa.me` URL with a prefilled order message, because Nadia already handles orders on WhatsApp and a link has nothing to break.
- **Laptop-first, 1280×720 minimum** — that's where the traffic is, per Nadia.
- **Phone: don't break it, don't design it** — no horizontal scroll and tap targets ≥44px, but a dedicated mobile pass is version 2.
- **Can first, headline second** — hero is the product shot on a dark background, because "feel in 5 seconds" is an image, not a sentence.
- **Price and pack size above the fold** — Rp 99.000 / 6 cans, because hiding price costs trust and costs orders.
- **Pay on delivery stated plainly** — no payment flow exists, so remove the "how do I pay?" hesitation in one line.
- **One action per screen** — exactly one primary CTA (pre-order), because two CTAs mean zero.
- **WhatsApp number, price, pack size in one constants spot** — so Nadia can correct facts without touching layout.
- **Placeholder assets must be swappable without a redesign** — final logo, photos, and Instagram handle arrive later.
- **Ship light: no frameworks, no third-party scripts, images compressed** — cheap laptops and a <3s load are part of "premium".
- **If a decision isn't in brief.md or here, pick the option that keeps the page static and the CTA a link** — that's the tie-breaker.

## 3. Tasks

- [x] T-1 [design] Visual direction + hero product shot (ice-cold can, dark, condensation) · done when the hero alone conveys "cold premium soda" at a glance and the image is web-optimized (<200 KB)
- [x] T-2 [page] Build the single static landing page: hero, price/pack (Rp 99.000 / 6 cans), pay-on-delivery line, lime+lychee story, social proof, footer · done when it renders correctly at 1280×720 with no horizontal scroll
- [x] T-3 [page] Wire the pre-order CTA: `wa.me/6281200000000` link with prefilled message (flavour, quantity, name, address) and all facts (number, price, pack) sourced from one constants block · done when one click opens WhatsApp with a complete, sendable order message
- [x] T-4 [check] Run the 4 "Done when" checks from brief.md on a cheap-laptop profile (throttled, 1280×720, cold cache) · done when all 4 are true and the results are recorded in the change log below
- [x] T-5 [check] Asset and handoff pass: placeholders clearly marked, real asset slots identified, Nadia's copy/number/price confirmed · done when swapping in final assets needs no layout change

### Later (version 2+)

- **Server + API** — order records, counts toward the 500 goal, analytics that don't depend on WhatsApp; only after v1 proves the funnel.
- **Mobile version** — dedicated phone design pass for the traffic that will inevitably show up.
- Also later: online payment (if pay-on-delivery becomes the bottleneck), multi-flavour bundle pricing, real social proof numbers.

## 4. Change log

- **2026-12-09** — v1 planned.
- **2026-12-09** — v1 built (`public/index.html`, single 24.4 KB static file) and verified: T-1–T-5 ticked; T-4 all 4 checks TRUE (headless Chrome, 1280×720, Fast-3G + 6× CPU throttle, cold cache: load 797 ms, scrollWidth 1280 = no horizontal scroll, CTA href → wa.me/6281200000000 with live-updating prefilled message, zero external requests); open caveats: `Nama`/`Alamat` lines prefilled blank (visitor types 2 short lines — decide v1 vs v2), `[placeholder]` note must be removed and `@kilat.soda` confirmed by Nadia before launch, real logo/product photo need a small `<img>` swap (layout-neutral, keep ~1:2 aspect), check 4 was a screenshot proxy, not a human 5-second test.
