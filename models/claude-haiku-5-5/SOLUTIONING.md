# KILAT Pre-order Page: Solutioning

## 1. What it is and why

KILAT is a new sparkling soda (lime and lychee) from Nadia, launching next month. Her Instagram followers keep asking where to order. The goal is 500 pre-orders within 30 days of launch.

Version 1 is one landing page, shown on a laptop screen, that makes the can look ice cold and lets a visitor order on WhatsApp with one tap. The visitor sees the can, reads Rp 99.000 for a pack of 6, and taps the button. Nadia already handles orders on WhatsApp, so the page does not need a backend.

Full brief: `brief.md`.

## 2. Rules for version 1

- **One web page, `index.html`:** the whole deliverable is a single file, so it is easy to host and review.
- **No server, no API, no database:** the brief requires a static page, and Nadia's orders already go to WhatsApp.
- **Main action is a link:** a `wa.me` link opens WhatsApp with the order text filled in, so the page needs no form handling.
- **Laptop first, 1366 × 768 is the reference:** most visitors use cheap laptops, and the brief's first check uses that size.
- **Bahasa Indonesia copy:** the audience is Indonesian and orders go through WhatsApp. (Assumption, to confirm.)
- **One product: pack of 6 cans, Rp 99.000:** the only product Nadia has priced. (Assumption.)
- **Payment on delivery, stated on the page:** Nadia has chosen it, and it avoids a payment gateway. (From Nadia.)
- **WhatsApp number: +62 812 0000 0000, as given in the brief:** the link must use this exact number. Confirm it is her real number before launch.
- **Delivery area and courier handled in WhatsApp:** not on the page, to keep v1 small. (Assumption.)
- **Visual: cold and premium, with the can as the hero:** the feel must come from the image and light, not from text. (From the brief.)
- **Static assets in `assets/`, no build step:** plain HTML and CSS keep the page openable from a folder or any static host.
- **No external scripts or tracking:** keeps the page light on cheap laptops and keeps check 3 true.

## 3. Tasks

- [ ] T-1 [design] Choose the visual direction: cold palette, condensation, lime and lychee accents, and the can as hero, so the page reads "ice cold, I want one" in 5 seconds · done when a one-screen mockup is approved by Nadia.
- [x] T-2 [page] Build `index.html` with the hero can, the price Rp 99.000 for a pack of 6, pay on delivery, and the order button · done when the page renders from the file with no server and shows all four elements.
- [x] T-3 [page] Make the order button a `wa.me/6281200000000` link with "KILAT, pack of 6, Rp 99.000" URL-encoded in the text · done when clicking the button opens WhatsApp to +62 812 0000 0000 with the text prefilled.
- [x] T-4 [check] Check the page against brief checks 1 to 3 on a 1366 × 768 screen, with no server and no network calls other than the WhatsApp link · done when all three pass and the result is noted in this file's change log.
- [ ] T-5 [check] Check every price and promise on the page against the brief, and confirm the WhatsApp number with Nadia · done when check 4 passes and Nadia has confirmed the number in writing.

**Later (version 2, not started):**
- A server and an API: order records, stock counts, and a payment gateway if Nadia wants it.
- A mobile version: a responsive layout for phones.

## 4. Change log

- v1 planned. Brief written, rules set, five v1 tasks listed. No files built yet.
- T-2, T-3 built: `public/index.html` from prototype.html. Made-up counter and prototype note removed; layout sized to fit 1366 × 768 and 1440 × 900; viewport meta changed to device-width. Agent report: one self-contained file, wa.me link decoded and matches the brief, no external URLs except that link.
- T-4 passed: headless Chrome render at 1366 × 768 shows can, price and button with no scrolling; static grep finds no scripts, links, images, fetch or localStorage; the only external URL is the wa.me link. The WhatsApp app opening was not tested.
- T-5 partly done: check 4 passes (Rp 99.000, pack of 6, pay on delivery). Open: Nadia's written confirmation of the number and copy. Copy to confirm: the tagline "Dingin sampai tegukan terakhir" is not in the brief.
- T-1 still open: design approval by Nadia.
