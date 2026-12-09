# SOLUTIONING — KILAT pre-order page

Read this file before any work on this project. The brief is `brief.md`; where this file and the brief differ, the brief wins. If a detail is not covered here or in the brief, use the brief's assumptions and do not invent new facts about price, payment, or delivery.

## 1. What it is and why

KILAT is Nadia's new sparkling soda, in lime and lychee, launching next month. Her Instagram followers keep asking where to order, so version 1 is one premium pre-order landing page that sends them to Nadia on WhatsApp. The goal is **500 pre-orders within 30 days of launch**, counted by Nadia from completed WhatsApp orders, at **Rp 99.000 per pack of 6 cans**, pay on delivery. The page is for her Instagram followers aged 18–30, mostly on cheap laptops. Within 5 seconds a visitor should see the can, feel it looks ice cold, want one, and understand they can order now on WhatsApp and pay when it arrives.

## 2. Rules for version 1

- One static landing page, no server, API, or database — because Nadia already handles orders on WhatsApp and v1 only has to send visitors there.
- Laptop screen first — because most visitors will use cheap laptops, so the layout is designed and checked at laptop size before anything else.
- Keep the page light, with no heavy frameworks, video, or external assets — because the visitors' cheap laptops must load it fast.
- The main action is one link to WhatsApp at +62 812 0000 0000 — because that is where orders are placed and pay-on-delivery is arranged.
- Show lime, lychee, Rp 99.000 per pack of 6 cans, and pay on delivery clearly on the page — because those are the confirmed facts a visitor needs in 5 seconds.
- “Premium” means the can looks ice cold, not luxury wording — because the brief defines premium as “you see the can and you want one.”
- Language is Bahasa Indonesia in a young, direct tone — because the audience is Indonesian Instagram followers (assumption from the brief).
- Draw the can in inline SVG/CSS and use no photos, logo files, CDN, or external fonts — because no brand assets were supplied and external files would slow cheap laptops (assumption from the brief).
- No form, data storage, analytics, stock countdown, or order tracking — because there is no server in v1 and Nadia counts the 500 orders manually from WhatsApp.
- Do not publish delivery area, delivery fee, launch/dispatch dates, or pack flavour-mix rules — because none are confirmed yet, so Nadia settles them in the WhatsApp chat (assumption from the brief).
- The finished page is one self-contained file, `public/index.html`, with styles and any scripts inline — because a static file is what gets linked from Instagram and needs no hosting setup to work.

## 3. Tasks

- [x] T-1 [design] Make three hero directions, `design-a.html`, `design-b.html`, and `design-c.html`, each self-contained for a 1440 px laptop screen and aiming at the ice-cold “Feel in 5 seconds” line · done when each file opens alone with no CDN or external files and has one line explaining its idea.
- [x] T-2 [design] Build `prototype.html` from the chosen direction with review notes applied · done when the prototype shows the chosen hero at laptop size and a first-time viewer gives the ice-cold, want-one reaction in 5 seconds.
- [x] T-3 [page] Build `public/index.html` as one static, self-contained page from the prototype · done when it opens with no server or API and lime, lychee, Rp 99.000 per pack of 6, and pay on delivery are all visible.
- [x] T-4 [page] Make the main action a WhatsApp link to +62 812 0000 0000 · done when pressing the main button opens that WhatsApp chat and nothing on the page submits or stores data.
- [x] T-5 [check] Check the finished page in `public/` at laptop size · done when all four “Done when” checks in `brief.md` are true and the page loads with no external requests.

### Later

- Version 2: a server and an API.
- A mobile version.

## 4. Change log

- 2026-12-09 — v1 planned.
- 2026-12-09 — v1 built: `public/index.html` created from the prototype and checked at 1440×900; main action links to WhatsApp. No server started.
