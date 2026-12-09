# KILAT Pre-Order Landing Page — Brief v1

Sparkling soda, lime & lychee. Founder: Nadia. Launch: next month.

## Goal (the number)

**500 pre-orders in 30 days.**

One page, one job: turn an Instagram follower into a WhatsApp pre-order.

## Who it is for

Nadia's Instagram followers, 18–30, who keep asking "where do I order?" in comments and DMs. They arrive from a link in bio or a story, mostly on cheap laptops (per Nadia), so the laptop screen is the design target; phones come later.

## Feel in 5 seconds

**"That can looks freezing cold and premium. I want one."**

Within five seconds the visitor should register three things: KILAT is a premium sparkling soda (lime & lychee), a 6-pack costs Rp 99.000, and ordering is one tap away on WhatsApp.

## In scope (v1)

- One static landing page, laptop-first (design at 1280×720, usable at 1024×768).
- Ice-cold premium visual direction: frosted, condensation-covered can hero, lime & lychee palette, crisp restrained type, generous whitespace. Light files only, so it loads fast on cheap laptops.
- Product block: KILAT sparkling soda, lime & lychee, 6 cans per pack, Rp 99.000.
- One primary action: a WhatsApp link to **+62 812 0000 0000** with a prefilled order message.
- Short "how it works": pre-order on WhatsApp → pay on delivery ("bayar saat diterima").
- Bahasa Indonesia copy throughout.
- One self-contained HTML file, no server.

## Out of scope (later)

- Server, API, database, order storage, admin.
- Cart, checkout, online payment (pay on delivery is handled in WhatsApp).
- Mobile-first layout (phone version is a later pass).
- Extra pages (FAQ, legal), variants, subscriptions, stock management.
- Analytics or ads tracking.
- Real product photography (until Nadia has packaging shots).

## Done when (true or false)

1. Within 5 seconds of loading on a 1280×720 laptop, the visitor can see the can, "KILAT", "Rp 99.000 / 6 cans", and the WhatsApp order button. **T / F**
2. Clicking the main button opens WhatsApp to +62 812 0000 0000 with a prefilled order message, and the page explains payment on delivery. **T / F**
3. The page is one self-contained HTML file: no server, no API, no placeholder or lorem ipsum copy; every fact matches Nadia's answers. **T / F**
4. On a cheap laptop at 1024×768 the page has no horizontal scroll, no overlapping text, body text is at least 16px, and the total file size stays small. **T / F**

## Assumptions (until corrected)

- Copy is Bahasa Indonesia; prices in IDR.
- The main action is a WhatsApp deep link with prefilled text, not a form; nothing is stored on the page.
- Pay on delivery: no payment UI; the page says payment happens when the order arrives.
- Shipping cost and coverage are confirmed in the WhatsApp chat, not on the page.
- No brand assets or product photos exist yet, so I create the visual direction and a code-rendered can.
- Single SKU only: 6-can pack, no variants.
- No exact launch date on the page ("pre-order" only), since "next month" may move.
