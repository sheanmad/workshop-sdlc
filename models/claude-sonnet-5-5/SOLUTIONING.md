# SOLUTIONING: KILAT pre-order page

Read this before you touch the project. It answers the questions you would otherwise ask us. Source: `brief.md`. If the two disagree, `brief.md` wins and this file gets fixed.

## 1. What it is and why

KILAT is a new sparkling soda (lime and lychee) from founder Nadia. It launches next month. Instagram followers keep asking where to order, and she has no place to send them.

Version 1 is one premium landing page that turns that interest into orders on her WhatsApp (+62 812 0000 0000), where she already handles orders.

- **Goal:** 500 pre-orders in 30 days, about 17 a day. A pre-order counts when Nadia has a WhatsApp order with a quantity and a delivery address.
- **Audience:** Nadia's Instagram followers, 18 to 30, mostly on cheap laptops.
- **Offer:** Rp 99.000 per pack of 6 cans, pay on delivery.
- **Feel in 5 seconds:** "That looks ice cold. I want one. I know what it costs and how to get it." The can is the hero: frosted, with condensation, in lime and lychee colours on a cold palette.

## 2. Rules for version 1

- One web page, nothing else. *Why: one page is all the goal needs, and it ships fastest.*
- No server, no database, no API. Static files only. *Why: nothing needs storing, and Nadia's WhatsApp already takes the orders.*
- The main action is a link: a button to `https://wa.me/6281200000000?text=…` (URL-encoded). *Why: it needs no backend and sends the order to where Nadia already works.*
- The prefilled message is in Indonesian and names KILAT, 1 pack of 6 cans and Rp 99.000. *Why: it makes each order complete, and customers change the quantity in the chat.*
- Design for a laptop screen, tested at 1366×768. *Why: most visitors use cheap laptops.*
- The can, headline, price and order button must all be visible without scrolling. *Why: the visitor has 5 seconds to want one.*
- The page must not break on a phone, but do not design for one. *Why: mobile is version 2, but nobody should hit a broken page.*
- Indonesian copy in a casual tone, like her Instagram. *Why: the audience is young Indonesian followers.*
- State "pay on delivery" on the page. *Why: it removes the biggest worry about ordering from a new brand.*
- No online payment, checkout, stock counter, sold-out state or analytics. *Why: out of scope. Nadia counts orders in WhatsApp.*
- One product, one price, one pack size. *Why: the offer is fixed, and extra choices slow the decision.*
- Total page weight stays under 2 MB, with an optimised can image and no heavy libraries. *Why: cheap laptops and slow connections.*
- Host on a free static host. *Why: the cost should stay near zero.*
- Look ice cold: cool palette, frost and condensation on the can, and plenty of empty space. Avoid loud or cluttered layouts. *Why: "premium" here means ice cold.*
- If the can image, logo or colours are missing, use a placeholder and note it in the change log. *Why: it keeps work moving without waiting on Nadia.*
- Delivery area is unknown, so show "Delivery area: to be confirmed". *Why: Nadia hasn't told us, and we must not invent it.*
- No launch date on the page, only "Pre-order open". *Why: "next month" has no fixed day.*
- When something is unclear, pick the simpler option, do it, and write the assumption in the change log. *Why: nobody should be blocked on a question.*

## 3. Tasks

- [x] T-1 [design] Write the look and the copy: palette, can treatment, headline, short Indonesian body copy, price and pay-on-delivery line, and the prefilled WhatsApp message · done when a one-screen layout for 1366×768 and all the Indonesian text are written down and show can, headline, price and button above the fold
- [x] T-2 [page] Build the single static page from the T-1 design · done when `index.html` (plus CSS and image) opens with no server and shows can, headline, price, pay on delivery and the delivery-area line
- [ ] T-3 [page] Add the WhatsApp order button · done when clicking it opens a chat with +62 812 0000 0000 and a prefilled message naming KILAT, 1 pack of 6 cans and Rp 99.000
- [ ] T-4 [page] Optimise the can image and publish to a free static host · done when total page weight is under 2 MB and the page loads from a public URL
- [ ] T-5 [check] Run the four "Done when" checks from `brief.md` on the published page · done when all four are true at 1366×768 and the result is recorded in the change log

### Later

Not now. Do not start these in version 1.

- Version 2: a server and an API (order capture, stock cap and sold-out state, analytics, online payment)
- Version 2: a mobile version designed for phones

## 4. Change log

- 2026-12-09 · v1 planned
- 2026-12-09 · Design: three directions made (`design-a/b/c.html`). C (frozen can in an ice block) chosen. `prototype.html` made from it with notes: bigger can, button visible on 1440×900, colder.
- 2026-12-09 · Built `public/index.html` (64 KB, one file, no script, inline SVG) from `prototype.html`. T-1 and T-2 ticked. Checked on the local file at 1366×768 and 1440×900: can, headline, price and button are on the first screen and nothing scrolls. It also fits at 1366×650 and 1366×600.
- 2026-12-09 · T-3 left open: the link is correct (`wa.me/6281200000000` with the Indonesian message naming KILAT, 1 pack isi 6 kaleng, Rp 99.000, bayar di tempat). Nobody has clicked it yet, so we haven't seen the chat open. Press the button and confirm.
- 2026-12-09 · T-4 left open: weight is fine (65,585 bytes, no image files). Publishing to a free static host is not done.
- 2026-12-09 · T-5 left open: all four brief checks came out true on the local file, except that the chat opening is untested. Repeat on the published page after T-3 and T-4.
- 2026-12-09 · Assumptions: the can is a placeholder drawing (lime body, pink band, bolt, "KILAT") until Nadia sends her real can, logo and colours. The delivery-area line is in Indonesian ("Area pengiriman: segera diumumkan"), not the English wording in the rules. Delivery area and launch date still unknown, so none is shown. The WhatsApp number is the placeholder from the brief.
- 2026-12-09 · Added beyond the brief: a minimal phone fallback (panels stack, no sideways scroll), the line "Pesan WhatsApp sudah terisi, tinggal kirim", and the style line "Dibekukan dulu, baru dibuka". Fonts are system fonts, measured on macOS only, so check on a Windows laptop.
