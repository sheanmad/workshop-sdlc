# SOLUTIONING.md — KILAT Pre-Order Landing Page

> **Read this file before touching the project.** It holds every decision so
> no agent ever has to ask us. Source of truth for goals: `brief.md`.
> If a change is made, log it in the Change log at the bottom.

## 1 · What it is and why

KILAT is a new sparkling soda (lime & lychee) launching next month. Nadia's
Instagram followers (18–30, on cheap laptops) keep asking where to order.
This page is the answer: one premium, ice-cold landing page whose single job
is to move a visitor into a WhatsApp chat with a pre-filled order.

- **Goal:** 500 pre-orders in 30 days (Rp 99.000/pack of 6 ≈ Rp 49,5 jt).
- **Feel in 5 seconds:** *"That can looks ice cold. I want one — and I can
  order it right now."*
- **Orders:** WhatsApp **+62 812 0000 0000**, pay on delivery — Nadia already
  sells this way.

## 2 · Rules for version 1

One web page, no server, its main action a link. Each rule: one line, with
its why.

1. **One self-contained HTML page** (`public/index.html`, inline CSS/JS) —
   no build step, hosts anywhere, easy to hand off.
2. **No server, no backend, no database** — WhatsApp *is* the order system;
   v1 adds nothing Nadia doesn't already run.
3. **Main action is a link:** CTA opens `wa.me/6281200000000` with a
   pre-filled message (name, flavor choice, number of packs) — orders land
   where Nadia already works; zero typing beyond personal details.
4. **No CDN, no image files, no external requests** — all visuals drawn in
   SVG/CSS; must load fast on cheap laptops and work fully offline.
5. **Laptop-first, designed at 1440×900** — the audience's device; mobile
   layout is Later, not v1.
6. **Above the fold: the can, the price (Rp 99.000/6), the CTA** — the
   5-second "ice cold" moment decides the conversion.
7. **Single SKU:** Rp 99.000 per pack of 6; flavor split (all-Lime /
   all-Lychee / mixed 3+3) chosen via simple selector that edits the
   WhatsApp message — one decision per visitor, no cart complexity.
8. **Pay on delivery stated at the CTA and in the FAQ** — removes payment
   friction and matches how Nadia already sells.
9. **Language: English display headlines, Bahasa Indonesia body** — premium
   feel for an Indonesian 18–30 Instagram audience.
10. **Design bar = "ice cold":** condensation, frost, craveable can art —
    premium here means *thirst*, not luxury-gold or corporate.
11. **Editable constants in one `CONFIG` block** (WhatsApp number, price,
    launch date) at the top of the script — Nadia edits without touching code.
12. **No health or ingredient claims** (no "sugar-free", "real fruit", etc.)
    — never promise what Nadia hasn't stated.
13. **Launch countdown uses a placeholder date in `CONFIG`** — flagged as
    the first thing to cut if v1 must shrink (noted in brief.md).
14. **Files:** design explorations and prototype live at repo root
    (`design-*.html`, `prototype.html`); only the final page lives in
    `public/` — keeps deliverable separate from process.

## 3 · Tasks

### Version 1 (max 5)

- [x] **T-1** [design] Three design directions `design-a.html`,
  `design-b.html`, `design-c.html` (self-contained, 1440 px, SVG art, no
  CDN), each a different hero idea aimed at the 5-second feel · **done when**
  all three open in a browser, pass a 5-second test on a fresh viewer, and
  one is voted the winner with 2–3 change notes.
  → DONE 2026-12-09: directions A/B/C built; judge voted **A "Midnight Frost"**
  with notes: bigger can as hero, CTA above the 1440×900 fold, colder.
- [x] **T-2** [design] `prototype.html`: the winning direction with the
  judge's notes applied — full page (hero, flavors, offer, pre-order
  section, FAQ, footer), main action working with made-up data · **done
  when** it passes the 5-second test again and the judge approves.
  → DONE 2026-12-09: prototype built with all 3 notes applied; judge approved
  by green-lighting implementation.
- [x] **T-3** [page] Build `public/index.html` from the approved prototype:
  one self-contained file, `CONFIG` block on top, flavor/pack selector that
  builds the WhatsApp message, CTA links to `wa.me/6281200000000` · **done
  when** clicking the CTA opens WhatsApp with the correct pre-filled message
  and the page matches the approved prototype.
  → DONE 2026-12-09 (agent 1): faithful port; builder proven by executing the
  inline script in Node (flavor/packs/total/message correct, qty clamped
  1–20); 4 logged fixes (inert Instagram link, no-JS fallback hrefs, 2 a11y).
- [x] **T-4** [check] Content audit against `brief.md`: both flavors named,
  Rp 99.000/pack of 6, pay-on-delivery at CTA + FAQ, launch timing, FAQ
  covers payment/launch/delivery, no invented health claims · **done when**
  every fact on the page traces to brief.md or a logged assumption.
  → DONE 2026-12-09 (agent 2): PASS after 2 fixes — removed untraced
  "delivered cold" claim (hero) and delivery-sequencing promise (FAQ Q2);
  footer CTA also wired into the message builder.
- [ ] **T-5** [check] Run all 4 "Done when" checks from `brief.md`
  (CTA → correct chat + message; can + price + CTA above the fold at
  1440×900; fully offline single file, zero external requests; 5-second
  test on a fresh viewer) · **done when** all four are true and ticked here.
  → STATIC PASS 2026-12-09 (agent 2, no server per judge instruction):
  checks 1–3 proven (Node-executed CTAs; 72+1+820=893px ≤ 900px fold math;
  zero external requests). OPEN: judge opens `public/index.html` in a
  browser for the live 5-second test (check 4), then tick this task.

### Later

- **Version 2:** server + API (order capture beyond WhatsApp), online
  payment, order tracking/ dashboard, delivery-zone logic, analytics.
- **Mobile version:** dedicated small-screen layout (audience is
  laptop-first for v1).
- Real brand photography to replace SVG can art; final launch date;
  multi-SKU (12-packs, merch).

## 4 · Change log

- **2026-12-09** — v1 planned. brief.md approved by client answers; scope,
  rules, and 5 tasks written.
- **2026-12-09** — v1 built. Design A "Midnight Frost" won the vote;
  prototype approved; `public/index.html` shipped by 2 agents (page + audit);
  T-1–T-4 done, T-5 static checks 1–3 pass — awaiting judge's browser run
  (5-second test) to close T-5. Placeholders open: launch date in `CONFIG`,
  Instagram URL, final WhatsApp number.
