---
layer: bible
status: living
---
# JoyceFit — Project Bible

> Single source of truth for what JoyceFit IS, is NOT, and the rules that keep it coherent.
> README says how to open and print it; this says how to think about it. The finish line lives in
> `docs/RELEASE.md`.

## 1. The one sentence {#JF-§1}
A complete, static launch kit for a Chicago in-home personal trainer: website, business card, flyer, logo set
and pitch deck that all say the same thing.

## 2. The product promise {#JF-§2}
- Every customer-facing piece is designed to match.
- One action everywhere: "Text JOYCEFIT", so every lead arrives the same way.
- Print files are ready for the printer, sized with bleed.
- Looks the same on every machine: fonts ship with the repo.

## 3. What it is NOT {#JF-§3}
- Not a web app: no build step, no server, no framework, no JavaScript dependencies.
- Not a booking or payment system.
- Not an ongoing product: once the real details are in and the print files are regenerated, it is handed over.

## 4. Architecture canon {#JF-§4}
```
 index.htm (hub) ──► frontpage.htm   one-page responsive site
                 ──► card.htm        business card preview  ─► joycefit-businesscard-PRINT.pdf
                 ──► flyer.htm       tear-tab flyer (Letter) ─► joycefit-flyer-PRINT.pdf
                 ──► deck.htm        15-slide scroll-snap deck
 brand.css (fonts, palette, type stacks: linked by every page)   fonts/ (WOFF2, OFL)   joycefit-*.svg (six logo lock-ups)   docs/images (screenshots)
```
### 4.1 Files
Each `.htm` is plain HTML + CSS that opens straight from disk. The brand (the `@font-face` rules, the palette and
the three type stacks) lives once in `brand.css`, linked before each page's own `<style>`, which holds only that
page's layout (JF-T42).
### 4.2 The nouns
The hub, the site, the card, the flyer, the deck, the brand (logos, palette, type).
### 4.3 The verbs
Text JOYCEFIT (an `sms:` link and QR codes); print (PDF exports).

## 5. The Laws {#JF-§5}
Inherits `MindAttic.HouseRules.md` by reference.
1. One call to action everywhere: text JOYCEFIT to the one number. {#JF-LAW-1}
2. Palette is ink `#16130E`, bone `#F2ECDF`, scarlet `#C42E22`, steel `#7B7A72`, paper `#FBF8F1`. {#JF-LAW-2}
3. Fonts are self-hosted (Big Shoulders Display, Archivo, Chivo Mono); no third-party font service. {#JF-LAW-3}
4. When the number changes, the QR codes and both PRINT PDFs change with it. {#JF-LAW-4}
5. Reduced-motion visitors get a fixed phrase, not the rotating word. {#JF-LAW-5}

## 6. Verified state {#JF-§6}
All four pieces and six logo lock-ups are built; deck keyboard navigation, desktop fit and phone CTA spacing are
fixed (JF-T20, JF-T12, JF-T13). Placeholders (`555-0143`, `<< ... >>`, `$##`) are still in place.

## 7. Active frontier {#JF-§7}
`docs/RELEASE.md` — milestone MS-66 "Go-live kit".

## 8. Quality bar {#JF-§8}
Each page opens straight from disk with no console errors, fits phone and desktop widths with no sideways
scroll, and prints to the intended paper size.

## 9. Glossary {#JF-§9}
- **Lock-up** — one arrangement of the logo (primary, reversed, one-colour, stacked, mark, ink mark).
- **Tear tab** — the flyer's six tear-off strips, each with the number and a QR code.
- **PRINT PDF** — the printer-ready export of the card or flyer.
