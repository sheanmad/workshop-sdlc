# SOLUTIONING.md — KILAT Pre-Order Landing Page

Read this before working on the project. Source of truth: `brief.md`. Read both before touching the page.

## 1. What it is and why, from the brief

A single landing page for KILAT (lime + lychee sparkling soda) giving Nadia's Instagram followers (18–30) a place to pre-order.

Why: her followers keep asking where to order; the brief sets a goal of **500 pre-orders in 30 days** at **Rp 99.000 per pack of 6**, paid on delivery via WhatsApp (+62 812 0000 0000), with "premium" meaning the page must feel **ice cold** — visitor sees the can and wants one.

## 2. Rules for version 1

- One web page. · Why: brief defines one pre-order destination; keeps v1 tight.
- No server. · Why: main action is a WhatsApp link; no backend is needed for v1.
- Main action is a link. · Why: payment on delivery is handled by Nadia via WhatsApp; no checkout in v1.
- Laptop-first. · Why: most visitors use cheap laptops; phone later.
- Static file. · Why: no server implies a static deliverable.

## 3. Tasks (version 1 — at most 5)

- [ ] T-1 [design] Hero that delivers the "ice cold / I want one" feeling in ≤5 seconds · done when: visitor sees the can and wants one within 5 seconds.
- [ ] T-2 [page] Build single static landing page, no server, laptop-first · done when: page opens without a server and holds on desktop/laptop.
- [ ] T-3 [page] Main action = WhatsApp link (+62 812 0000 0000), no competing primary CTA · done when: WhatsApp link is the single primary action.
- [ ] T-4 [check] Brief "Feel in 5 seconds" criteria satisfied by copy/visual · done when: brief requirement met.
- [ ] T-5 [check] Brief constraints present: Rp 99.000/pack of 6, 500 pre-orders/30 days, pay-on-delivery flow · done when: page reflects brief.

**Later (version 2):**
- [ ] T-6 [page] Add server and API · done when: backend exists for pre-orders.
- [ ] T-7 [page] Mobile version · done when: phone-first design shipped.

## 4. Change log

- 2026-12-09: v1 planned — created from Nadia's answers in `brief.md`.
