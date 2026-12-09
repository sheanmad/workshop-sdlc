# SOLUTIONING — KILAT pre-order page

**Read this before you touch the project. If something here is missing, the answer is in `brief.md`. If it is missing from both, do not invent it — write it where it belongs and note it in the change log.**

Working dir: this folder. Deliverable: `public/index.html`, one file, served on `http://localhost:3000`.

---

## 1. What it is and why

A single static landing page that turns an Instagram follower into a WhatsApp order chat. Nadia's followers keep asking *where to order*; the page answers that in one screen and one tap. Nothing else.

- **Goal:** 500 pre-order messages from the page in 30 days (~17/day). The countable event is a WhatsApp chat opened from the page — not a sale. There is no server, so the chat is the record.
- **Reader:** Nadia's followers, 18–30, from a link in bio or a story swipe, on a cheap laptop (1366×768, slow connection). Phone is v2.
- **Feel in 5 seconds:** *that looks ice cold → that looks premium → Rp 99.000 for six → I'll message them, I pay when it arrives.*
- **Product:** KILAT sparkling soda, lime and lychee. **Rp 99.000 per pack of 6 cans.** Pay on delivery.
- **Version 1 is one page.** No server. Its main action is a link.

## 2. Rules for version 1

Each line is a decision and its why. Do not quietly break one; change it here and say why.

1. One page, one file: `public/index.html`, all CSS inline, scripts inline if any. *Handover and hosting are trivial; there is nothing to install.*
2. No server, no API, no database, no form POST. *The order lives in the WhatsApp chat; a second place to lose an order is a liability.*
3. No network dependency at runtime: no CDN, no web fonts, no image files, no analytics script. *Cheap laptops on bad Wi-Fi; the page must render with the network off.*
4. The main action is a WhatsApp deep link: `https://wa.me/6281200000000?text=<URL-encoded order>`. *It is the one thing the page exists to do.* **Corrected 2026-12-09: the path was one zero short (12 digits). `+62 812 0000 0000` is 13 digits — 62 + 812 + 0000 + 0000. A `wa.me` path one digit short opens a chat with a stranger, and the URL still looks correct, so nothing catches it but counting.**
5. The message is **pre-filled**, not an empty chat: pack, quantity, price, and blanks for name and address. *A typed-out order is a countable order; an empty chat is a maybe.*
6. Exactly one primary action, repeated at most twice down the page. Nothing competes with it — no newsletter, no "follow us", no second button of equal weight. *One decision per screen.*
7. Price appears large next to **every** action — at most twice, once per action — as `Rp 99.000 · 6 cans`. No per-can price, no strikethrough, no "from". *Amended 2026-12-09: "once" was the wrong unit. The rule exists to stop a hedged or hidden price; the closing band repeats the action, and a repeated action with no price beside it sends people back up the page to check.*
8. **Pay on delivery** is stated as a promise near the button, not in small print. *It removes the fear that money leaves their account now — the risk-remover, per the brief.*
9. No payment UI of any kind: no card fields, no "secure checkout", no payment logos. *Cash on delivery; anything else is a lie.*
10. No countdown, no stock counter, no launch date, no certification, no invented testimonial or press logo. *Fake urgency burns a real brand the day it ships.*
11. Bahasa Indonesia body copy; English only for short brand lines (e.g. a tagline, a section label). *Audience is Indonesian; "premium soda" reads better in English accents.*
12. Designed on a 1440 px canvas, **must hold at 1366×768 with no sideways scroll and the price visible without scrolling**. *1440 is the canvas; 1366×768 is the real reader. Measured 2026-12-09: a 1366×768 laptop with browser chrome gives about 1351×657 of viewport, so the fold is shorter than the screen — price, sub-line, button and pay-on-delivery must survive 657.*
13. "Cold" is drawn, not photographed: SVG can, CSS gradients, condensation and ice as vector shapes. *No image files, and a drawn can beats a bad cutout.*
14. One dark, high-contrast ground with a cool accent (lime green against deep green/charcoal). Light text on dark, generous space. *Ice reads as dark glass, not a pastel background.*
15. The page must be readable with JavaScript off. *JS is optional decoration; the link is HTML.*
16. No mobile layout work in v1. If it reflows badly on a phone, that is accepted and deferred. *v2 is the mobile version — do not half-do it now.*
17. The WhatsApp number must be the real one before launch. `+62 812 0000 0000` is a placeholder. *Every order goes nowhere otherwise.*

## 3. Tasks

Version 1 is five tasks. Tags: `design`, `page`, `check`.

- [x] **T-1** `[design]` Three hero directions, `design-a.html` / `design-b.html` / `design-c.html`, self-contained, distinct ideas for layout, type and colour · done when each of the three opens at 1440 px and at 1366×768 with no sideways scroll, and each has a one-line "the idea, and why it fits the feel" written at the bottom of the file · **done 2026-12-09**
- [x] **T-2** `[design]` `prototype.html` from the chosen direction, notes applied, main action live · done when the button opens a WhatsApp chat with the order text already filled in, using a placeholder number · **done 2026-12-09** (direction A chosen; note that the placeholder number in the prototype carries the same 12-digit defect recorded under rule 4)
- [x] **T-3** `[page]` The can, drawn in SVG/CSS — condensation, lime, lychee, dark ground · done when the hero renders with zero image files and reads as cold in a screenshot · **done 2026-12-09** — 45 vector primitives, `document.images.length = 0`, screenshot confirms cold
- [ ] **T-4** `[page]` Build `public/index.html` — hero, price, pay-on-delivery, the one WhatsApp link, three-line FAQ, OG tags · done when brief checks 1 and 2 are true · **BLOCKED 2026-12-09: check 1 true, check 2 FALSE — the href has 12 digits (`628120000000`) where it needs 13 (`6281200000000`). One character, two places. Everything else in T-4 passes.**
- [ ] **T-5** `[check]` Prove it on the real target: 1366×768, network off, file opened directly · done when all four brief checks are true, each with a note on how it was verified, and the results are in the change log · **3 of 4 true on 2026-12-09; check 2 false on the phone number. Not done until T-4 is unblocked and re-checked.**

**Later**

- **v2 — a server and an API.** Orders recorded, a real order object, a dashboard Nadia can read, confirmation messages. Only once the WhatsApp inbox is the bottleneck.
- **v2 — a mobile version.** Phone-first layout, since most Instagram traffic is mobile; v1 deliberately ignores it.
- **v2 — real product photography** and a proper OG image, replacing the drawn can.
- **v2 — measurement.** Click-through and conversion, so the 30-day target is observable rather than felt.
- **Never, unless asked:** integrations, accounts, carts, subscriptions. This is one page with one link.

## 4. Change log

- **2026-12-09** — v1 planned.
- **2026-12-09** — v1 built and independently checked. `public/index.html`, 18,355 bytes, one file, zero external requests, identical with JavaScript off, no sideways scroll at 1366, 1440, 1351 or 1280. **3 of the 4 brief checks are true.**
  - **Check 2 fails: the WhatsApp path is 12 digits.** `+62 812 0000 0000` is 13 digits; the href says `628120000000`, one zero short, so the chat opens with a different number. Rule 4 is corrected above; `public/index.html` still carries the old string, and so does `prototype.html` and the three direction files. **Not launchable until both hrefs in the page are fixed.** Rule 17 still applies on top of this: the number is still a placeholder and the real one must come from Nadia.
  - Rule 7 amended — the price is once per action, not once per page.
  - Rule 12 now names the measured viewport (1351×657 with browser chrome). At that height the bottom-left line "Soda dingin dengan busa halus…" is clipped; the price, button and pay-on-delivery survive, so check 1 holds. Cosmetic, deferred.
  - Open for Nadia, not a rule breach but not a decision to make silently: "sebelum stok habis di minggu pertama" is an urgency claim the brand cannot verify yet.
  - No server started. The page is opened directly from disk.
