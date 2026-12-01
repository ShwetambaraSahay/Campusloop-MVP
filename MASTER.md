# CampusLoop: design system (genjutsu paint)

## Theses (validated 2026-12-01, amended "quirky")

**Visual thesis.** A bright, chalky hostel mailroom: every scattered WhatsApp message becomes a paper slip with a coloured tab, sorted into 3px ink-ruled pigeonholes (Events, Merch, NEEDZ, Clubs) on a cool blue-grey wall, far from the navy-and-crest look of anything official. Near-black ink; tangerine marks every action; the four tab colours mark only category; green/amber/red mark only NEEDZ stock state. Display: Bricolage Grotesque (uneven, ink-trapped shapes read student-made). Body: Plus Jakarta Sans. JetBrains Mono only as label-maker tape on tags and timestamps. Medium-airy spacing, one 1140px column, one left edge. Flat paper slips, 5px corners, hairline borders, 2px paper lip. Quirk comes from mailroom objects: rubber stamps, tear-off ticket stubs, a clothesline for merch, a mail slot for the email field.

**First screen.** "40 group chats. One loop." beside the rack of sample slips that sorts itself on load. Phone: headline first, rack as 2x2.

**Interaction thesis.** 300ms, cubic-bezier(.2,.8,.2,1). Hover: slips lift 2px and straighten; hanging merch swings 3deg. No scroll reveals, no parallax. Forbidden: bounce/overshoot, looping animations, marquees, confetti, typewriter text, glass, glow, blobs.

**The one motion.** On load, slips start scattered above the rack and drop into their pigeonholes (620ms each, 70ms stagger), then a SORTED stamp lands. Never runs: rack shown sorted. Reduced motion: 150ms fade.

**Allowed patterns:** mono label-maker tags; coloured slip tabs; slight tilt on hero slips, stamps and hanging merch; rubber-stamp marks; NEEDZ stock bars on a track (sample data); labelled sample content.

**Set aside:** phone mockup + feature grid + store badges; bare text page; WhatsApp chat clone; pinned notice board. **Kept:** hostel mailroom sorting rack.

## Tokens

| Token | Value | Job |
|---|---|---|
| --c-wall | #E8EEF0 | page ground |
| --c-paper | #F7F9FA | slips, cards |
| --c-ink | #1B2421 | text, rules |
| --c-ink-2 | #4A5652 | secondary text (7.2:1 on paper) |
| --c-line | #C5D0D2 | hairlines |
| --c-action | #F2601F | every clickable action, ink text on it (4.9:1) |
| --c-events / merch / needz / clubs | #E8508A / #9B7BF0 / #9BD64B / #45A8E6 | category tabs only |
| --c-ok / --c-ok-text | #2E9E5B / #1F7A45 | in stock (bar / text) |
| --c-low | #B7800A text, #E0A21B bar | running low |
| --c-out | #C23A33 | out of stock |

Type: display Bricolage Grotesque 800 (fallback "Arial Narrow", system-ui); body Plus Jakarta Sans 400/600/700 (fallback "Segoe UI", system-ui); mono JetBrains Mono 500. Scale: 12 / 14 / 16 / 18 / 22 / 28 / clamp(2rem,4vw,3rem) / clamp(2.75rem,7.5vw,5.75rem).

Spacing (4px base): 4 8 12 16 24 32 48 72 112. Radii: 3 (tags), 5 (slips), 10 (panels), 999 (pills only on buttons). Elevation: 0, 2px paper lip `0 2px 0 rgba(27,36,33,.1)`, stamp-press none.

Motion: --dur 300ms, --dur-sort 620ms, --stagger 70ms, --ease cubic-bezier(.2,.8,.2,1). Reduced motion: opacity only, 150ms.

Dials sent to search.py: variance 7 (from "slight tilt, rack, clothesline": asymmetric but ordered), motion 4 (from "300ms, no scroll reveals, one motion"). Density left out: the thesis says "medium-airy", which settles no number.
