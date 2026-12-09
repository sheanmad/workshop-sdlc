# SOLUTIONING — KILAT Pre-Order Landing Page

Read `brief.md` first. This file records the decisions behind it so no one has to ask again.

## 1. What it is and why

KILAT is Nadia's new sparkling soda (lime & lychee), launching next month. Her Instagram followers keep asking where to order, so v1 is one premium landing page that sends them to her WhatsApp. The goal is a number: **500 pre-orders in 30 days**. "Premium" here means ice cold: you see the can and you want one. Most visitors use cheap laptops, so the laptop screen comes first; phone comes later.

## 2. Rules for version 1

- One web page, no server: a single self-contained HTML file, because the offer is one product and the action is a link.
- The main action is a link: the order button opens WhatsApp (`wa.me/6281200000000`) with a prefilled Indonesian message, because Nadia already handles orders there.
- No payment UI: payment is on delivery, so the page never asks for money or card data.
- Laptop first: design at 1280×720 and stay usable at 1024×768, because most visitors use cheap laptops.
- Light assets only: no video, heavy libraries, or large images, because cheap laptops and slow connections.
- Bahasa Indonesia copy, prices in IDR, because the audience is Nadia's Indonesian followers.
- One SKU only: 6 cans per pack at Rp 99.000, no variants.
- Nothing is stored: no form data, cookies, or analytics in v1, so there is nothing to secure or maintain.
- Facts only from the brief: no launch date, shipping promise, or claim Nadia has not given.
- Ice-cold is the visual rule: frosted condensation-covered can, lime & lychee palette, crisp restrained type, generous whitespace.

## 3. Tasks

### Version 1

- [x] T-1 [design] Set the ice-cold visual direction: palette, type scale, can treatment, layout grid · done when a short design note fixes those choices and the page uses them consistently.
- [x] T-2 [page] Build the hero: can, KILAT wordmark, "Rp 99.000 / 6 cans", WhatsApp order button · done when all four are visible in the first 1280×720 viewport.
- [x] T-3 [page] Add product block, how-it-works (pre-order → pay on delivery), and footer in Bahasa Indonesia · done when every fact matches the brief and no placeholder copy remains.
- [x] T-4 [page] Wire the main action · done when clicking the button opens WhatsApp to +62 812 0000 0000 with the prefilled order message.
- [x] T-5 [check] Run the brief's four done-when checks at 1280×720 and 1024×768 · done when all four are true, with no horizontal scroll or overlapping text.

### Later

- [ ] T-6 [server] Server and API for orders · done when orders can be stored and managed without WhatsApp (version 2).
- [ ] T-7 [mobile] Mobile version · done when the page is designed phone-first and passes the same checks at 390px width (version 2).

## 4. Change log

- 2026-12-09 · v1 planned.
- 2026-12-09 · v1 built and checked: public/index.html created; T-1–T-5 done.
