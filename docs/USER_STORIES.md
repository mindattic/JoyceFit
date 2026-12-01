---
codex: 1
project: JoyceFit
code: JF
layer: stories
status: living
updated: 2026-10-12
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# JoyceFit — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Priority backlog
_Nothing recorded yet._

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| JF-T1 | 2026-10-12 | docs | closed | Start the permanent ticket log in USER_STORIES.md | — |
| JF-T2 | 2026-10-15 | chore | closed | Remove duplicate command copies (/quickload, /quicksave) now centralized at the user level (~/.claude/commands) | M.FLOW-T14 |
| JF-T3 | 2026-10-16 | chore | closed | install.ps1 adds this repo's 9 .prose/commands stubs for the shared global commands, so any LLM client finds them | mindattic-agent-standard/install.ps1 run 2026-10-16 |
| JF-T4 | 2026-10-16 | chore | closed | Bug hunt: run an exhaustive /bughunt over the whole repo and fix every real bug found (each fix under its own fix ticket), then hunt again; close this only when a full pass finds nothing | 2db79d7 |
| JF-T5 | 2026-10-16 | chore | wont-do | Run the full unit test suite and fix every failure (each under its own fix ticket) until it passes; put the passing run in --ref. No test project: close this wont-do saying so | portfolio reset: no test project |
| JF-T6 | 2026-10-16 | chore | wont-do | Clean up code and docs: remove dead code, stale comments and outdated or duplicated docs, and simplify where behaviour doesn't change (/simplify); tests stay green | portfolio reset: generic cleanup sweep |
| JF-T7 | 2026-10-16 | docs | wont-do | Bring README.md up to date with the code as it is now (what it is, setup, usage, commands, current state), following codex-standard/README-STYLE.md; README.htm regenerated if the repo has one | portfolio reset: README is current; go-live edits are a new task |
| JF-T8 | 2026-10-16 | docs | closed | Update USER_STORIES.md | — |
| JF-T9 | 2026-10-19 | chore | wont-do | Convert tracked source files to LF line endings via .gitattributes, per HOUSE-LAW-13 (low priority) | — |
| JF-T10 | 2026-10-20 | docs | closed | Publish JoyceFit docs to GitHub Pages via the shared Agency DocFX pipeline: run adopt-docs-site.ps1 (README.md as home page, docs/*.md as articles, API reference only where the code builds in CI), enable Pages with build_type=workflow, set the repo homepage URL, retire tools/build-readme.ps1 and README.htm, confirm the docs Actions run is green and https://mindattic.github.io/JoyceFit/ returns 200. Depends on MAT-T8. This is a static site: the Pages site is docs only and must not replace or clash with its real hosting (check MindAttic.Deploy first). | — |
| JF-T11 | 2026-10-21 | fix | closed | deck.htm: slides are width:100vw inside a scrolling .deck, so on Windows/classic scrollbars the deck overflows sideways, shows a horizontal scrollbar and snapped slides no longer fit the viewport | eb541ea |
| JF-T12 | 2026-10-21 | fix | closed | deck.htm: screenshot slides (card, flyer; website on phones) are taller than 100vh at 1280x720/1366x768, so overflow:hidden crops the kicker and heading off the top and the image off the bottom | ec0bf63 |
| JF-T13 | 2026-10-21 | fix | closed | frontpage.htm: the phone media query's .ctarow{gap:16px} sits before the base .ctarow rule, so the later gap:22px always wins and the mobile gap never applies | 74b6066 |
| JF-T14 | 2026-10-21 | fix | closed | frontpage.htm: the nav brand link targets header#top, which sits below the sticky nav, so clicking it scrolls the page 65px down and the nav covers the hero eyebrow on phones | 2db79d7 |
| JF-T15 | 2026-10-21 | fix | closed | deck.htm: on very small phones (320x568) the fixed 100vh slides with overflow:hidden crop text on slides 6, 8, 11, 12, 13 and 15; fixing it means letting slides grow past one screen (min-height + snap rework), a layout decision left for review | 32bdad8; measured: 320x568 slides 6,7,8,11,12,13,15 clipped before, none after |
| JF-T16 | 2026-10-21 | docs | closed | Update USER_STORIES.md | — |
| JF-T17 | 2026-10-22 | docs | closed | Update USER_STORIES.md | — |
| JF-T18 | 2026-10-24 | docs | closed | Update USER_STORIES.md | — |
| JF-T19 | 2026-11-02 | docs | closed | Adopt MindAttic.Agency docs-site pipeline, publish README to GitHub Pages (HOUSE-LAW-14) | — |
| JF-T20 | 2026-11-02 | fix | closed | Bughunt sweep, two passes: find and fix real bugs across tracked source (user request 2026-11-02) | — |
| JF-T21 | 2026-11-02 | fix | closed | Fix the open items the 2026-11-02 bughunt left for decision (deck slide 7 lock-up count) | — |
| JF-T22 | 2026-11-03 | fix | closed | deck.htm slide 7: show all six logo lock-ups, not four | d9334cc |
| JF-T23 | 2026-11-10 | chore | closed | Crash recovery: commit the command-catalog sync (.agent/commands/*.md) and regenerated docs/USER_STORIES.md left uncommitted by the session crash | — |
| JF-T24 | 2026-11-10 | chore | closed | Adopt the shared docs-site pipeline: turn on GitHub Pages | — |
| JF-T25 | 2026-11-17 | docs | closed | Update USER_STORIES.md | — |
| JF-T26 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: generic bughunt sweep |
| JF-T27 | 2026-11-27 | feature | open | Real details in, print files regenerated, deck fits every screen | — |
| JF-T28 | 2026-11-27 | feature | open | Replace every placeholder with the client's real details | — |
| JF-T29 | 2026-11-27 | feature | open | QR code and both PRINT PDFs carry the real number | — |
| JF-T30 | 2026-11-27 | feature | closed | The deck reads without cropping on 320x568 phones | children done |
| JF-T31 | 2026-11-27 | docs | open | Needs the client's details from the owner first. Replace every placeholder in frontpage.htm, flyer.htm, card.htm and deck.htm ((312) 555-0143, << CERT >>, << YEARS >>, << DEGREE >>, << GYM >>, << RATES >>/$##, << NEIGHBORHOODS >>, << EMAIL >>, << IG >>) and drop the README 'Before going live' table to a short note. Outcome: no placeholder left in any .htm file | — |
| JF-T32 | 2026-11-27 | chore | open | With the real number in place, regenerate the SMS QR code (command in flyer.htm's header comment) in card and flyer, and re-export joycefit-businesscard-PRINT.pdf and joycefit-flyer-PRINT.pdf. Outcome: both PDFs carry the real number and a QR that opens a text to it | — |
| JF-T33 | 2026-11-29 | feature | closed | Replace the README-rendered GitHub Page with a marketing brochure (.github/brochure.json, shared Agency generator, MAT-T356) | 01f8da6 |
| JF-T34 | 2026-11-29 | chore | closed | README.md becomes the standard short pointer to the repo's MindAttic docs wiki page; its full content moves to docs/overview.md, the wiki front page (MAT-T355) | — |
| JF-T35 | 2026-11-30 | feature | closed | Site, card, flyer, deck and logo set that all say the same thing | built: docs/BIBLE.md section 6 |
| JF-T36 | 2026-11-30 | feature | closed | The four customer-facing pieces and the brand | built |
| JF-T37 | 2026-11-30 | feature | closed | As a prospect, I read a responsive one-page site and text JOYCEFIT from it | built: frontpage.htm, 74b6066 JF-T13 |
| JF-T38 | 2026-11-30 | feature | closed | As the trainer, I hand out a business card and pin a tear-tab flyer, both print-ready with bleed | built: card.htm, flyer.htm |
| JF-T39 | 2026-11-30 | feature | closed | As the trainer, I page through a 15-slide deck by keyboard or swipe | built: deck.htm, 41e20e7 JF-T20, ec0bf63 JF-T12 |
| JF-T40 | 2026-11-30 | feature | closed | As the trainer, I have six logo lock-ups in one palette and self-hosted type | built: joycefit-*.svg, d9334cc JF-T22 |
| JF-T41 | 2026-11-30 | feature | closed | As the owner or client, I open one hub page (index.htm, the site root) that links the site, card, flyer and deck with a preview of each | built: ac66be6 (index.htm) |
| JF-T42 | 2026-11-30 | chore | closed | Abstract and rebuild the brand tokens: the seven @font-face rules, the palette (JF-LAW-2) and the three type stacks are copied into all five .htm pages and have drifted (the card's stacks differ); one brand.css holds them and every page links it, keeping only its own layout | 633e91e; 10 screenshots (5 pages x 1280/390) pixel-identical before/after |
| JF-T43 | 2026-11-30 | feature | open | Go-live kit works as one: the client's real details (F2.1) are what the QR codes and both PRINT PDFs carry (F2.2, so JF-T32 requires JF-T31), and the deck still fits a 320x568 phone with those real, longer lines in it (F2.3); prove it with no placeholder left in any .htm, a QR that opens a text to the real number, both PDFs regenerated, every deck slide uncropped at 320x568, and the hub linking every piece | — |
