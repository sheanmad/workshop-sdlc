# KILAT Pre-Order Page — Brief

## Goal (the number)
**500 pre-orders in 30 days** from launch of the page.

## Who it is for
Instagram followers of KILAT, **18–30**, arriving from a link in bio on **cheap laptops**. They are curious, impatient, and decide fast. They will not fill in a long form or wait for a heavy page to load.

## Feel in 5 seconds
> "That's an ice-cold KILAT. I want one."

The page opens on the can, dripping and cold, on a dark background — not on a headline. Price and pack size are readable without scrolling, and there is one obvious thing to click.

## In scope — version 1
- One landing page, **laptop-first** (works down to ~1280×720 and degrades gracefully).
- Static only: **no server, no API, no database, no build-time dependencies**. Just HTML/CSS/JS files.
- The single main action is **a link**: builds a WhatsApp message to **+62 812 0000 0000** with the order prefilled (flavour, quantity, name, address).
- Pay-on-delivery stated plainly; price **Rp 99.000 / pack of 6 cans** shown near the top.
- Product story: lime + lychee, what KILAT is, why it's worth pre-ordering now.
- Social proof strip (Instagram handle, early interest) using only assets we actually have.
- Fast and light: no heavy frameworks, images sized for the web.

## Out of scope — version 1
- Online payment, carts, accounts, checkout flows.
- Server, API, database, CMS, analytics beyond a simple page counter if free and zero-backend.
- Mobile-specific design pass (page must not break on phones, but phones are a later, dedicated effort).
- Multiple pages, blog, or CMS-driven content.
- Localization beyond copy we ship in v1.

## Done when — 4 checks (true or false)
1. **On a cheap laptop at 1280×720, the can, the price (Rp 99.000 / 6 cans) and the pre-order link are all visible or one scroll away, and the page loads in under 3 seconds.** ☐
2. **Clicking the main action opens WhatsApp at +62 812 0000 0000 with a prefilled, sendable order message — no typing required from the visitor.** ☐
3. **The page runs from static files with no server, no API calls, and no backend to maintain.** ☐
4. **A stranger landing from Instagram can say within 5 seconds what KILAT is, what it costs, and how to order.** ☐

## Assumptions (best judgement, per Nadia)
- **Order handling stays on WhatsApp.** Nadia already manages orders there; the page's job is to start that chat with full context, not to replace it.
- **Pay on delivery** is the only payment method; no payment gateway in v1.
- **"Premium" = visibly ice cold.** The design bar is the product shot: dark, high-contrast, condensation, one hero can. Copy stays short so the image does the selling.
- **Laptop-first** because that's where the traffic is; phones must remain usable (no horizontal scroll, tap targets intact) but are not designed for in v1.
- **500 pre-orders in 30 days** implies the page must convert on first visit: one page, one action, no navigation away.
- **Placeholder assets** (product imagery, logo, Instagram handle) are used until Nadia supplies final ones; swapping them must not require a redesign.
- WhatsApp number, price, and pack size live in one obvious place in the code so they can be corrected without touching layout.
