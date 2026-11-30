---
layer: release
status: living
---
# JoyceFit — Release charter

> The one finish line this repo is working toward. Every open ticket in this repo sits under one of the epics
> below, and every epic is part of the milestone. Work that does not fit is out of scope until this milestone is
> reached (owner, 2026-11-27, MAT-T319).

## 1. What this is
A static launch kit for a Chicago in-home personal trainer: one-page website, print-ready business card and
tear-tab flyer, logo set and a pitch deck, all plain HTML/CSS with self-hosted fonts.

## 2. The milestone: JoyceFit go-live kit {#milestone}
- **Milestone:** MS-66, "Go-live kit: real details in, print files regenerated, deck fits every screen"
- **Published means:** the repo itself (open `index.htm`) plus the two `*-PRINT.pdf` files handed to a printer.
- **The natural stopping point:** every placeholder is replaced with the client's real details, the QR code and
  both PRINT PDFs carry the real number, and the deck reads on small phones. The kit is then finished and handed
  over; nothing more is built.

## 3. Done when (acceptance checks)
1. exists — `joycefit-businesscard-PRINT.pdf` and `joycefit-flyer-PRINT.pdf` regenerated with the real number.
2. harness — no `555-0143`, `$#` or `<<` placeholder left in any `.htm` file.
3. signoff — the owner pages through the deck on a phone and approves the kit.

## 4. Epics, in priority order
| Priority | Epic (ticket) | What it delivers | Features |
|---|---|---|---|
| 900 | JF-T27 Go-live kit | Real details, print files, deck on small phones | JF-T28 Real details (990), JF-T29 Print files (980), JF-T30 Deck on small phones (970) |

One epic: the kit has one finish line and no second system to build.

## 5. Out of scope (not before this milestone)
MS-66 is the finished product: nothing is planned after it. The permanent rejections (new pieces, booking,
payments, a hosted domain, generic sweeps) are on the **Never in the product** list in [SPEC.md](SPEC.md).

## 6. Current verified state
- Site, card, flyer, deck and six logo lock-ups built; deck keyboard navigation fixed (41e20e7, JF-T20); deck
  screenshots fit 1280x720/1366x768 (ec0bf63, JF-T12); phone CTA spacing (74b6066, JF-T13).

## 7. Decision record
- 2026-11-27 — charter drafted from README/code/tickets; Legion vote: Approve, unanimous among voters that answered (plurality quorum reached), no dissent (9 of 9).
- Triage: 5 open → done 0, duplicate 0, wont-do 4, kept 1 (JF-T15), new 2 (JF-T31 real details, JF-T32 QR and PRINT PDFs; JF-T31 needs the client details from the owner).
- 2026-11-30 — MAT-T360 consolidation: 7 open → done 0, superseded 0, wont-do 0, kept 7; spec: built 4, active 3,
  next milestones 0 stories (MS-66 is the finished product).
