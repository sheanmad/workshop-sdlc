# SOLUTIONING — KILAT pre-order landing page (v1)

The one file to read before touching this project. It holds every decision, so no agent has to ask us. Read `brief.md` alongside it.

## 1. What it is and why

KILAT is a new sparkling soda (lime and lychee), founded by Nadia and launching next month. Her Instagram followers keep asking where to order. Version 1 is **one landing page for a laptop screen** whose single main action is a **WhatsApp link** to Nadia (**+62 812 0000 0000**) with a prefilled pre-order message; payment is on delivery.

- **Goal:** 500 pre-orders in 30 days, counted as order messages in Nadia's WhatsApp.
- **Price:** Rp 99.000 per pack of 6 cans.
- **Premium means:** it looks ice cold — you see the can and you want one.
- **Audience:** Nadia's Instagram followers, 18–30, mostly on cheap laptops.

Files in this folder: `brief.md` (the brief), `SOLUTIONING.md` (this file), `design-a.html` / `design-b.html` / `design-c.html` (three directions), `prototype.html` (the chosen direction), `public/index.html` (the page, served at http://localhost:3000).

## 2. Rules for version 1

Each decision on one line, with its why.

- **One web page only** — 500 pre-orders need one clear action, not a website.
- **No server** — v1 must run from any folder or any free static host; WhatsApp is the backend.
- **The main action is a link** — a `wa.me` link to +62 812 0000 0000 with a prefilled order message, because Nadia already takes orders there.
- **No online payment** — payment is on delivery, per Nadia; no gateway to set up before launch.
- **No form, login, accounts or saved data** — nothing is stored; the WhatsApp message is the order.
- **Laptop first: design at 1440 px, verify at 1366×768** — most visitors use cheap laptops; phone comes later.
- **Self-contained files** — inline CSS/JS, pictures drawn in SVG; no CDN, no image files, no npm install anywhere.
- **Serve with no dependencies** — e.g. `python3 -m http.server 3000` from `public/`; never `npm install`.
- **Copy in Bahasa Indonesia, casual-premium tone; prices in Rupiah** — the audience is Indonesian Instagram followers.
- **Above the fold: can, price, WhatsApp button** — the 5-second test and done-when check 1 depend on it.
- **Static hosting on a free tier; link lives in the Instagram bio** — zero running costs for v1.
- **Missing brand assets get clearly marked SVG placeholders, swapped before launch** — the page must not wait on artwork.
- **Success is counted in Nadia's WhatsApp; no analytics beyond an optional free click counter** — keep v1 tiny; no extras until the page runs.

## 3. Tasks

- [x] T-1 [design] Three design directions (`design-a.html`, `design-b.html`, `design-c.html`) · done when each is one self-contained 1440 px file with its own hero idea (layout, type, colour), pictures drawn in SVG, no CDN or image files, and a closing line stating the idea and why it fits "Feel in 5 seconds".
- [x] T-2 [design] Prototype (`prototype.html`) · done when it is the chosen direction with the judge's notes applied, one self-contained 1440 px file, and the main action works with made-up data; the changes are listed.
- [x] T-3 [page] Landing page (`public/index.html`) · done when it matches the approved prototype, all copy is Bahasa Indonesia, the price reads Rp 99.000 / pack of 6 cans, the only main action opens WhatsApp +62 812 0000 0000 with a prefilled order message, and the page makes no server or API calls.
- [x] T-4 [check] Technical done-when checks 1–3 · done when the above-the-fold check, the WhatsApp-link check and the fully-static check all pass and are ticked in this file · ticked from static inspection, no server started (per instruction); confirm visually when opening `public/index.html`.
- [ ] T-5 [check] Five-second test (check 4) with 3 first-time viewers · done when all 3 can say what KILAT is, what it costs, and how to order; the result is recorded here.

### Later (version 2 and beyond)

- Version 2: a server and an API (orders saved, a dashboard for Nadia, real analytics).
- A mobile version (phone layout).
- Online payment, bundle/quantity selector, bilingual copy, order tracking.

## 4. Change log

- 2026-12-09 · v1 planned.
- 2026-12-09 · v1 built: `public/index.html` from the approved prototype; T-1–T-4 ticked (T-4 checked statically, no server started); T-5 open for the team. Note: footer wa.me link has no target/rel — optional polish.
