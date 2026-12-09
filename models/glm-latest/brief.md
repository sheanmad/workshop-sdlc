# KILAT — Pre-order Landing Page · Brief (v1)

**Client:** Nadia, founder of KILAT — a new sparkling soda (lime and lychee), launching next month. People on Instagram keep asking where to order.

## Goal — one number

**500 pre-orders in 30 days.**
A pre-order = an order message in Nadia's WhatsApp (**+62 812 0000 0000**). Payment is on delivery, so v1 takes no money online.

## Who it is for

Nadia's Instagram followers, **18–30**, who saw KILAT on Instagram and want to know where to get it. Most will open the link on a **cheap laptop**. They are one tap from losing interest: they need the can, the price, and the order button immediately, with no friction.

## Feel in 5 seconds

> *"That looks ice cold — I want one right now. It's Rp 99.000 for 6 cans, and I can pre-order on WhatsApp and pay when it arrives."*

**Premium = looks ice cold:** you see the can and you want one. The visitor's thoughts, in order: **cold → want → price → easy.**

## In scope — v1

- One landing page, laptop layout (1280–1440 px), self-contained static HTML/CSS/JS. **No server.**
- Ice-cold hero: the can, condensation, lime and lychee, cold palette, premium type.
- Price up front: **Rp 99.000 per pack of 6 cans**.
- **One main action:** a WhatsApp link to +62 812 0000 0000 with a prefilled pre-order message.
- A short "how it works": pre-order on WhatsApp → pay on delivery.
- Small print: flavours, pack contents, delivery, Instagram handle.
- Static hosting (free tier) and the link in the Instagram bio.

## Out of scope — v1

- Mobile layout (phone comes later).
- Server, API, database, user accounts, online payment.
- Order dashboard or automatic order tracking — Nadia already handles orders in WhatsApp.
- Multi-page site, CMS, bundle/quantity selectors, bilingual versions.

## Assumptions (best judgement, written down)

- Page copy is in **Bahasa Indonesia**, casual-premium tone; prices in Rupiah.
- The WhatsApp link prefills an order message (e.g. *"Halo KILAT! Saya mau pre-order KILAT. 1 pack (6 kaleng), Rp 99.000. Boleh info pengirimannya?"*). Quantity and address are confirmed in chat, so the main action stays one link.
- Delivery areas and shipping costs are confirmed in chat; the page only promises "pay on delivery". If Nadia wants a fixed area stated (e.g. Jabodetabek), that changes copy, not scope.
- Nadia supplies the logo and can artwork/photos. If imagery is not ready in time, v1 uses clearly marked placeholders to swap before launch.
- Success is counted in Nadia's WhatsApp; v1 has no analytics beyond an optional free click counter.

## Done when — 4 true-or-false checks

1. On a 1366×768 laptop at 100% zoom, **without scrolling**, the visitor sees the can, "Rp 99.000 / pack of 6 cans", and the WhatsApp pre-order button.
2. The main action opens a WhatsApp chat with **+62 812 0000 0000** and a prefilled order message; there is no form, login, or payment step anywhere on the page.
3. The page is fully static: it runs from a folder with no server, and makes no API calls.
4. Five-second test with 3 first-time viewers: all 3 can say what KILAT is, what it costs, and how to order.
