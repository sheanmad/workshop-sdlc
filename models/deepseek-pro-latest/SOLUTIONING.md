# SOLUTIONING.md — KILAT Pre-order Page

Read this before touching the project. It is derived from `brief.md`; if anything conflicts, `brief.md` wins unless the change log says otherwise.

## 1. What it is and why
A single static **landing page** for KILAT, Nadia's new sparkling soda (lime & lychee). Its Instagram followers age 18–30 keep asking where to order, so the page gives them one clear answer and sends them to Nadia's WhatsApp to pre-order. Goal: **500 pre-orders in 30 days**. The offer is **Rp 99.000 per 6-pack, pay on delivery**. The page must feel **ice cold and premium** — see the can, want one.

## 2. Rules for Version 1 (one decision per line, with why)
- **One web page, nothing else.** Because the whole job is answering "where do I order?" — a second page adds friction.
- **No server.** Because the page only needs to look great and forward people to WhatsApp; Nadia already handles orders there.
- **Main action is a link** to WhatsApp `+62 812 0000 0000`. Because that's where orders are actually taken; the page must not pretend to take an order itself.
- **Desktop/laptop-first layout.** Because visitors mostly use cheap laptops; mobile is explicitly later.
- **Static file, no framework, no build step.** Because it must open from a plain folder and be trivial to host and edit.
- **No cart, quantity, or payment on the page.** Because pay-on-delivery means payment happens offline, on Nadia's side.
- **One fixed offer** (6-can pack, Rp 99.000). Because a single, unambiguous offer converts better than choices, and pricing is confirmed.
- **Invent the look; use placeholder imagery swappable later.** Because there's no brand kit yet, but the "ice cold" feel is the core requirement.
- **Fulfillment is placeholder text.** Because delivery scope is undecided; don't block on it.
- **Respect `brief.md`'s four "Done when" checks.** Because those are the acceptance criteria.

## 3. Tasks

Version 1 (max 5):
- [x] T-1 [design] Define the ice-cold/premium visual direction. · Done when palette, typography, and can imagery approach are fixed and ready to code against.
- [x] T-2 [page] Build the single static landing page (laptop-first). · Done when it renders correctly from a plain folder with no server.
- [x] T-3 [page] Show the hero and offer: KILAT, lime & lychee, 6-pack at Rp 99.000, pay-on-delivery. · Done when all of it is visible above the fold at laptop width.
- [x] T-4 [page] Make the primary CTA a link that opens WhatsApp `+62 812 0000 0000`. · Done when clicking the CTA opens WhatsApp to that number.
- [x] T-5 [check] Verify all four "Done when" checks in `brief.md`. · Done when every box is true.

Later:
- Version 2 — a server and an API (capture orders, quantity/cart, payment beyond pay-on-delivery).
- A mobile version (phone layout, responsive).

## 4. Change log
- 2026-12-09 — v1 planned.
- 2026-12-09 — v1 built: T-1–T-5 done, `public/index.html` ready (no server started).