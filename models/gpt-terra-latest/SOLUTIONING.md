# KILAT — solution plan

## 1. What it is and why

KILAT is a new lime and lychee sparkling soda launching next month. Nadia needs a premium pre-order landing page for her Instagram followers, mainly 18–30-year-olds using inexpensive laptops. The page should make the can look ice cold and make ordering feel easy. The goal is **500 confirmed pre-orders in the first 30 days after the page goes live**, counted by Nadia in WhatsApp.

## 2. Version 1 rules

- Build one laptop-first landing page in Indonesian — visitors need to understand the offer quickly on the devices they use most.
- Use static HTML and CSS, with no server, API, database, or build step — the page must be lightweight and simple to host.
- Make the main action a direct WhatsApp link to `https://wa.me/6281200000000?text=Halo%20Nadia%2C%20saya%20ingin%20pre-order%20KILAT%20%281%20pack%20isi%206%20kaleng%29.` — Nadia already handles orders in WhatsApp.
- Show **Rp 99.000 per pack of 6 cans** and payment on delivery — visitors need the price and payment method before ordering.
- Feature a large, ice-cold-looking can and a clear lime-and-lychee description — the product should be desirable within five seconds.
- Use supplied or Nadia-approved can artwork; if unavailable, use a clearly provisional visual and obtain approval before launch — the page must not misrepresent the product.
- Keep images optimised and avoid heavy libraries or effects — inexpensive laptops should load and use the page comfortably.
- Leave delivery areas, fees, timing, and availability to the WhatsApp conversation — these details have not been confirmed.
- Do not add checkout, online payments, accounts, inventory, or automated order tracking — Nadia completes and counts orders herself.
- Publish on static hosting when a host is chosen — the hosting provider is not yet specified.
- Defer mobile-specific design and optimisation — laptop is the version 1 priority.

## 3. Tasks

- [x] T-1 [design] Define the laptop layout and ice-cold product treatment · done when the can, offer, and pre-order action are prominent on a typical laptop screen.
- [x] T-2 [page] Build the lightweight Indonesian landing page · done when it shows the soda, Rp 99.000 per pack of 6 cans, and payment on delivery using static HTML and CSS.
- [ ] T-3 [page] Add the WhatsApp pre-order link · done when it opens a conversation with +62 812 0000 0000 and the prefilled pack request.
- [ ] T-4 [check] Review the page on a typical laptop · done when the can, product description, price, payment method, and link are visible and usable, and the product visual is approved before launch.
- [ ] T-5 [check] Verify the ordering flow and static operation · done when the link opens the intended WhatsApp chat, the page works without a server or API, and Nadia can count confirmed orders manually.

T-3 and T-5: the link target and prefilled message were checked, but the WhatsApp chat and Nadia's counting process have not been verified. T-4: the laptop layout was checked, but Nadia's artwork approval is still needed before launch.

### Later

- Version 2: a server and an API.
- A mobile version.

## 4. Change log

- 2026-12-09: v1 planned
- 2026-12-09: v1 static page built and laptop layout checked; WhatsApp flow and artwork approval remain open.
