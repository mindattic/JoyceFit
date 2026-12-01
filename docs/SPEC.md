---
layer: spec
status: living
---
# JoyceFit — Product specification

> The complete product, written down before it is built (owner, 2026-11-30, MAT-T360). Every epic, feature and
> story the finished product will have is listed here, built or not. The ticket tree mirrors this file one to one:
> every ID below is a ticket. Nothing gets built unless it is here, and anything taken out of here is closed wont-do
> in the tree. `docs/RELEASE.md` says which part of this the current milestone delivers.

## 1. Product definition
**Place in the ecosystem:** a product (a client site and print kit) in the MindAttic ecosystem; it uses no platform service at runtime.

A complete, static launch kit for a Chicago in-home personal trainer: a one-page website, a print-ready business
card and tear-tab flyer, six logo lock-ups and a pitch deck, all plain HTML and CSS with self-hosted fonts and one
call to action, "Text JOYCEFIT". The finished product is the kit with the client's real details in it, the print
files regenerated and the deck reading on small phones, handed over (MS-66).

## 2. Scope boundary
### 2.1 In the product
- The hub, the site, the card, the flyer, the deck and the logo set, in one palette and three typefaces.
- Print-ready PDFs of the card and the flyer.

### 2.2 Never in the product
- **New pieces** (social templates, more print items): the kit is complete as four pieces.
- **Booking, payments or a hosted domain**: not a web app, no server (BIBLE §3).
- **A build step, framework or JavaScript dependency**.
- **Generic sweeps** (test runs, /simplify cleanups, exhaustive bughunts): there is no test project.

## 3. Users and roles
- **Prospect**: reads the site, card, flyer or deck and texts JOYCEFIT.
- **The trainer (client)**: hands out the card, pins the flyer, presents the deck; supplies the real details.
- **The owner**: fills in the details and hands the kit over.

## 4. Requirements
Status is **built** (closed ticket, with evidence) or **MS-n**: the milestone in §7 that delivers it.

### E1. The launch kit — JF-T35 — built
#### F1.1 Kit pieces — JF-T36 — built
- **S1.1.1 One-page site** — JF-T37 — built (frontpage.htm, 74b6066 JF-T13).
- **S1.1.2 Card and flyer** — JF-T38 — built (card.htm, flyer.htm).
- **S1.1.3 Pitch deck** — JF-T39 — built (deck.htm, 41e20e7 JF-T20, ec0bf63 JF-T12).
- **S1.1.4 Logo set** — JF-T40 — built (six `joycefit-*.svg`, d9334cc JF-T22).
- **S1.1.5 The hub** — JF-T41 — built (index.htm, ac66be6).
- **S1.1.6 One brand stylesheet (debt)** — JF-T42 — built
  Acceptance: Given the five pages, then the fonts, the palette and the type stacks come from one `brand.css` that
  every page links, and each page keeps only its own layout; the pages look as before.

### E2. Go-live kit — JF-T27 — MS-66 (active)
#### F2.1 Real details — JF-T28 — MS-66
- Task JF-T31: the client's real number, rates and certifications replace every placeholder. Given the kit, then no
  `555-0143`, `$#` or `<<` placeholder is left in any `.htm` file. Needs the details from the owner.
#### F2.2 Print files — JF-T29 — MS-66
- Task JF-T32: the QR codes and both `*-PRINT.pdf` files carry the real number.
#### F2.3 Deck on small phones — JF-T30 — built
- Task JF-T15: on a 320x568 phone every deck slide fits without its content cut off. Built: measured, no slide
  clips its text at 320x568 or 390x844 (before: slides 6, 7, 8, 11, 12, 13, 15).

## 5. Non-functional requirements
- Each page opens straight from disk with no console errors, fits phone and desktop widths with no sideways scroll,
  and prints to its paper size with bleed.
- Palette and type per BIBLE §5; reduced-motion visitors get a fixed phrase.

## 6. Interfaces and dependencies
None at runtime. Fonts (OFL) ship in `fonts/`; the PRINT PDFs are exported from the browser.

## 7. Release sequence
1. **MS-66 Go-live kit** (active): E2 (900). The finished product; the kit is handed over when it is reached.

## 8. Change log
| Date | Change to scope | Ticket |
|---|---|---|
| 2026-11-30 | Specification written from BIBLE, README content (docs/overview.md), the code and the ticket history | MAT-T392 |
| 2026-11-30 | MAT-T462 single-source pass: tree already abstract (one outcome epic, three capability features); no changes besides this section 1 line | MAT-T469 |
| 2026-11-30 | Build-up comb (MAT-T484): built S1.1.5 the hub (JF-T41), which no story covered; debt S1.1.6 (JF-T42), the brand block copied with drift into five pages | JF-T42 |
