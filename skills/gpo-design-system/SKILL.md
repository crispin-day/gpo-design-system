---
name: gpo-design-system
description: >-
  The Good People Only (GPO) brand and style guide, "Toy Box". Use whenever
  producing or reviewing visual material for Good People Only, goodpeopleonly.com,
  Good People Record Co., GPO Management or GPO Brands, including web pages, landing
  pages, decks, one-sheets, pitch documents, social assets, email signatures, and any
  HTML/CSS/React work in the good-people-only repo. Also use when asked whether
  something is "on brand" for GPO, when writing GPO copy, or when placing partner
  logos in GPO materials. Reach for this even when the request never says "brand" or
  "design system", because GPO's rules are prescriptive and deliberately unlike
  default modern styling, so anything built without them will be wrong in predictable
  ways.
---

# GPO Design System: Toy Box

Good People Only is a boutique artist management company, record label and label
services operation, with a brand partnership agency (Good People Culture) and a set of
ventures around it. Its identity is called **Toy Box**: a newsprint page, warm ink,
one red, and a handful of solid geometric toys you can knock about.

The register is **playful and intentional, never childish**. Play shows up as five
solid shapes that react when you touch them, a red full stop, a punchline in the copy.
It never shows up as cartoon energy, mascots, or decoration for its own sake.

Toy Box replaced "A State of Play" (cream paper, red contour rings) in November 2026.
If you find State of Play material, cream `#EEE7D7`, or contour rings anywhere, it is
retired: do not copy from it.

This guide is prescriptive. The rules came from a founder who rejected specific things
by name, so the "Never" list is as binding as the palette.

## Before you build anything

1. Paste the tokens from `assets/tokens.css` rather than retyping hex values.
2. For web work, start from `assets/starter.html`: the ground, cursor, nav, page head,
   list rows and footer are already right.
3. Build.
4. Run the self-check at the bottom of this file before you deliver.

The full source document is `references/brand-guide.md`. Read it for anything the
summary below does not cover: exact toy sizes and physics, component specs, the full
type table. For how the live site implements this, read `references/implementation.md`.

## The default failure mode

The most likely wrong output is a competent generic modern website: white background,
rounded cards with soft shadows, a blue or gradient accent, pill buttons, a system
sans-serif, sentence-case headings, and em dashes in the copy. Every one of those is
off-brand here.

GPO is a newsprint grey page, heavy uppercase Jost, 1px ink rules, square corners,
frameless sections, and red used the way a printer uses a second ink: on the full
stop, the arrow, the dot. The only large colour is one red toy in the homepage box.

## Color

Nothing is pure black or pure white. Contrast is against newsprint.

| Token | Hex | Role |
|---|---|---|
| `--paper` | `#E4E4DF` | Newsprint. The ground. Every surface. |
| `--paper-2` | `#D9D9D2` | Photo wells and placeholders. |
| `--ink` | `#1A1A18` | Text, rules, logo, toys, buttons, footer bar. 13.66:1. |
| `--body-copy` | `#3D3D37` | Long-form body text. 8.57:1. |
| `--dim` | `#56564F` | Kickers, labels, captions. 5.80:1. |
| `--red` | `#D0130F` | Punctuation only. 4.35:1: large or bold marks, never body text. |
| `--grey` | `#B9B9B1` | The disc toy, form field underlines. Never text. |
| `--hair` | `#C6C6BE` | Hairlines between list rows. Never text. |
| `--green` | `#00712C` | Reserve. Not used on the site. |

**Red is punctuation, not paint.** Allowed: the full stop after a statement headline
or the wordmark, arrows (↗), 6px dots, the red half-disc toy in the hero, the cursor,
the focus outline, form error text. Never backgrounds, button fills, panels, borders,
or body text, and never two red elements competing in one viewport (the hero's
half-disc plus the wordmark's full stop is the one sanctioned pair).

## Typography

One family carries the identity: **Jost** (variable, an open revival of Futura).
Fallback `Jost, "Futura", "Avenir Next", "Century Gothic", system-ui, sans-serif`.

**JetBrains Mono** is the second voice for small labels and data only: list numbers
(01), section labels ("STATEMENT"), form labels, back links, genre lines. Never for
navigation, headings, body or buttons.

| Voice | Spec |
|---|---|
| Display | Jost 800, UPPERCASE, `clamp(48px, 7vw, 96px)`, tracking -0.01em, line-height 0.92, `text-wrap: balance` |
| Hero wordmark | Jost 800, UPPERCASE, `clamp(24px, 5vw, 76px)`, tracking 0.06em, ink with red full stop |
| Kicker | Jost 500, UPPERCASE, 12px, tracking 0.24em, `--dim` |
| Nav and button | Jost 600, UPPERCASE, 13px, tracking 0.22em to 0.24em |
| Lead (standfirst) | Jost 400, `clamp(18px, 1.45vw, 21px)`, line-height 1.5, `--body-copy`, max 38em (about 800px), three to five lines |
| Body | Jost 400, 16 to 17px, line-height 1.65 to 1.7, `--body-copy` |
| Mono label | JetBrains Mono 11px, tracking 0.24em, `--dim` |

Display type is uppercase. Statement headlines end in a red full stop ("WHERE BRANDS
MEET CULTURE."); labels and names do not ("MANAGEMENT", "WHO WE ARE"). The house
rhythm is setup and punchline: kicker "Surround yourself with" hands off to
"GOOD PEOPLE ONLY."

## Logo

A solid ink disc with **GOOD** stacked as **GO / OD** knocked out, so the ground shows
through. The logo contains no white, ever. On ink, use the one-color disc
(`logo-circle-black.png`): the disc sinks into the ink and the letters carry it.

| File (`assets/logos/`) | Use on |
|---|---|
| `logo-knockout.png` | Newsprint and light grounds. The default. |
| `logo-circle-black.png` | Ink and dark grounds, favicon source, one-color contexts. |
| `wordmark-good-black.png` / `-white.png` | Rare, small lockups. |

There is no white-disc GPO logo. A white disc with black GOOD letters is the Good
Merch Only logo: never use it in GPO material.

Clear space 25% of the diameter. Minimum 24px (the nav uses 32px). Never recolor it
red or green, never put a white plate behind it. In the nav it turns one revolution on
hover (3.6s linear). In the homepage hero it is the cursor.

The company name set in type always takes a red full stop: "GOOD PEOPLE ONLY."

## The Toy Box (the motif)

The single graphic device: **five solid toys**. Squircle (ink, 26% radius), disc
(grey), triangle (ink), half-disc (red, flat side down), pill (ink). Solid fills only:
no outlines, gradients, shadows, faces or texture.

On the homepage hero they move under physics, colliding on their real outlines:
with a mouse, the logo replaces the cursor and knocks them about; on touch, the logo
snaps to the finger, follows the drag and eases home on lift; under reduced motion
they are drawn once and stay still. That hero is the system's one motion moment.

Everywhere else the toys may appear still, as composed solid shapes anchoring a cover,
slide or divider. One box per surface, maximum. They never move anywhere else.

Words laid over the toys carry a hard newsprint outline, drawn as SVG text with the
stroke under the fill and clipped so pointed letters square off. Never stacked
text-shadows (they stair-step) and never `-webkit-text-stroke` (it spikes on W and N).

## Layout

- Max width 1520px. Page padding `clamp(16px, 2.8vw, 40px)`.
- Page head: kicker, display title 18px below, optional lead 24px below, then space.
  The nav bar's **1px ink rule** is the only full-width line: a second one under the
  nav reads as a double line on scroll. There is no 2px rule.
- Frameless sections: space and rules separate, never boxes or panels.
- Hairlines (`--hair`) separate rows inside lists only.
- Corners are square. Exceptions: roster photo tiles (12px), circles, the toys.
- Numbered rows (01 in mono) only where the list is countable.
- Spacing scale 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 / 192px.

## Components

- **Nav:** sticky, newsprint, 1px ink rule, mark left, six links right (Management,
  Label, Brands, Ventures, About, Contact), 2px underline grows on hover and current
  page. Under 860px: a MENU button opening a full-screen panel of the links in display
  type, a red full stop marking the current page.
- **Footer:** one ink bar, "© 2026 GOOD PEOPLE ONLY" and "TORONTO · LOS ANGELES",
  11px, tracking 0.2em, `#C9C9C2`.
- **Button:** ink fill, newsprint text, 13px uppercase 0.24em, 20px by 32px padding,
  square, arrow after the label that nudges up-right on hover. One per page at most.
- **Link with arrow:** ink label, red ↗ that nudges 3px on hover.
- **Roster tile:** 4:5 photo, 12px radius, scales to 1.04 on hover, name and genre below.
- **Form:** mono labels, underline-only fields (grey, ink on focus), ink SEND button.

## Motion

- One payoff per site: the Toy Box hero. Subpages get small affordances only.
- Easing `cubic-bezier(0.2, 0.8, 0.4, 1)`. Durations 160 / 240 / 480ms.
- Entrances: 16px fade-up, 600ms, 60ms stagger.
- The /brands logo strip is the only continuous loop (60s linear, pauses on hover,
  static under reduced motion).
- Everything respects `prefers-reduced-motion`.

## Cursor, on web

One cursor everywhere: a 10px red dot data-URI cursor. It does not change over
clickable elements. Text fields keep the caret. In the homepage hero the logo is the
cursor. Never reintroduce `cursor: pointer`.

## Photography and partner logos

Roster tiles 4:5 with 12px radius; artist pages square with no radius. Photos sit
straight on newsprint: no veil, duotone, blur or filter. No circle crops of people.
Illustration and 3D are off-brand.

Partner logos run greyscale at 72% opacity (100% on hover), or recolored to ink in
static materials. Never in their own brand colors.

## Voice and copy

Short declaratives. Concrete nouns. Understatement. Setup and punchline.

**No em dashes or en dashes, ever.** Commas, colons, full stops.

Avoid AI filler: "elevate", "seamless", "unlock", "delve", stacked hype adjectives.
If a sentence could open any company's website, cut it.

Lines in use: "Surround yourself with GOOD PEOPLE ONLY.", "Where brands meet
culture.", "What we're building.", "Who we are", "Get in touch". Locations line
"Toronto · Los Angeles". Email contact@goodpeopleonly.com; brand partnerships go to
Good People Culture, hello@goodpeopleculture.com.

## Structure facts

Divisions: Management, Good People Record Co. (label), Brands (run through Good People
Culture, the in-house partnerships agency), and Ventures (Good Merch Only, Good People
Culture, MonteraHQ, Stay Level Distribution, The Cabin Recording, listed A to Z).
Nav order: Management, Label, Brands, Ventures, About, Contact.

## Never

Rejected by the founder by name. If a request seems to call for one, say so and
propose the in-system alternative.

1. Physics or bouncing animation anywhere except the homepage Toy Box hero.
2. Circle or porthole crops on photos of people.
3. Blurred image backgrounds.
4. Monospace in navigation, headings, body or buttons.
5. Scrolling marquees of text or artist names (the /brands logo strip is the one
   sanctioned carousel).
6. "Pause motion" UI buttons.
7. Visible frames or boxed panels around content sections.
8. Pure white `#FFFFFF` or pure black `#000000` surfaces.
9. Red as a background, panel, or button fill.
10. Em dashes or en dashes in any copy.
11. Childish or forced playfulness: mascots, faces on the toys, confetti.
12. Second decorative motifs, textures, gradients, drop shadows. The retired cream
    ground and contour rings count as second motifs.

## Self-check before delivering

- Is the ground `#E4E4DF`, with no white, cream or pure black surface anywhere?
- Is every red instance a full stop, an arrow, a dot or the one red toy, with no red
  fills and no two reds competing in a viewport?
- Is display type Jost 800 uppercase, with mono confined to small labels?
- Are rules 1px ink, sections frameless, and corners square apart from photo tiles,
  circles and toys?
- If the toys appear, are they the five solid shapes in the set colours, moving only
  in a homepage hero and still everywhere else?
- Does everything respect `prefers-reduced-motion`?
- On web, is the red dot cursor present with no `cursor: pointer` sneaking back?
- Are partner logos greyscale or ink, never brand colors?
- Zero em or en dashes in the copy, and a red full stop on the wordmark?
- Read the Never list once more against what you built.
