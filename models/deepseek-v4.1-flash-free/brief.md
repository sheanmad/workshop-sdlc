# KILAT — Pre-order page, brief v1

**One page. One laptop screen. One action: open WhatsApp.**

---

## Goal, as a number

**500 pre-order messages from the page in the first 30 days.** That is ~17 a day.

A landing page cannot count sales by itself (there is no server), so the countable thing is: **a WhatsApp order chat opened from the page**. Nadia's WhatsApp is the system of record. The page's whole job is to turn an Instagram follower into a chat where the order already says what they want.

## Who it is for

Nadia's Instagram followers, **18–30**, arriving from a link in bio or a story swipe. They already like the brand; they came to the page because they want to know **where to order**. They are not shopping around.

They open it on a **cheap laptop** — Chromebook-class, low RAM, 1366×768, a slow connection, maybe a second-hand Windows machine. They are mildly impatient and one scroll away from leaving. Phone comes in v2, so in v1 the laptop is the only reader that matters.

## Feel in 5 seconds

The visitor should think, roughly in this order:

> **"That looks ice cold."** → **"That's actually premium."** → **"Rp 99.000 for six."** → **"I'll message them — I pay when it arrives."**

Four beats, four jobs for the page: the can looks cold and expensive, the price is impossible to miss, and ordering costs nothing upfront. Heat and hesitation are the enemy — a warm page, a hidden price, or any hint that money leaves their account now kills the click.

## In scope, version 1

- One static page, `public/index.html`. No build step, no CDN, no image files, no fonts to download.
- Laptop layout, designed on a 1440 px canvas, **must hold together at 1366×768** without sideways scrolling.
- Hero: the can, cold — condensation, ice, lime and lychee, a dark premium ground. Drawn in SVG/CSS.
- The price, stated plainly: **Rp 99.000 per pack of 6 cans**, lime and lychee.
- **Pay on delivery.** Stated as a promise, not a footnote. This is the risk-remover.
- **One primary action:** a WhatsApp link to **+62 812 0000 0000** with the order message pre-filled (pack, quantity, name, address).
- A three-line FAQ that answers the only real blockers: how do I pay, when does it arrive, where do you deliver.
- Meta and OG title/description so the link previews cleanly when it's pasted in a story or DM.

## Out of scope, version 1

- **Server, API, database, any order record.** The order lives in the chat.
- **Payment of any kind.** It's cash on delivery; nothing to integrate.
- **Cart, quantity picker, totals, discount codes.** Quantity is a line of text in the message.
- **Email capture, waitlist, form submission, analytics.** No backend to receive them.
- **Mobile and tablet layout.** v2.
- **Photography, video, 3D can, scroll animation, custom web fonts.** The "cold" comes from drawing and colour.
- **Any second page** — about, story, press. One page.
- **A promised launch date.** The brand ships "next month"; the page says pre-order, not a date it can't keep.

## Done when — four true-or-false checks

1. **A stranger on a 1366×768 laptop, without scrolling, can say out loud what the drink is, that the pack is Rp 99.000, and that they pay on delivery.** — true / false
2. **Clicking the main button opens WhatsApp to +62 812 0000 0000 with an order message already written in the box, including the pack, quantity and price.** — true / false
3. **Opening `public/index.html` straight from the file, with the network off, still shows the hero, the price and a working WhatsApp link.** — true / false
4. **Nothing on the page claims a countdown, a stock number, a launch date, a certification, or a payment method other than pay on delivery.** — true / false

---

## Assumptions I made (change any of these and say so)

| Assumption | Why |
|---|---|
| A pack is 6 cans, mixed lime **and** lychee; Rp 99.000 is per pack, no per-can price shown | Client gave one price for one pack. Showing a per-can price makes it look cheaper per unit, but a single honest number is easier to trust. |
| Bahasa Indonesia body copy, English brand lines | Audience is Indonesian IG followers; "premium soda" language carries in English. |
| No product photography exists — the can is drawn in SVG/CSS | "No image files" rule, and a drawn can is faster to make genuinely cold-looking than a bad cutout. |
| +62 812 0000 0000 looks like a placeholder | It must be the real WhatsApp number before launch, or every order goes nowhere. |
| Delivery area and cost are unknown, so the page promises neither — the chat arranges it | Inventing a shipping price on a page with no server creates a promise nobody can honour. |
| The 500 is Nadia's target, not the page's guarantee | At ~10% of visitors opening a chat, 500 messages needs ~5,000 visitors. Traffic is Instagram's job; the page's job is not to waste them. |
