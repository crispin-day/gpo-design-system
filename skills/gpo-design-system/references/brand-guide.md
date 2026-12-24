# Good People Only: Brand & Style Guide

**Design world: "Toy Box"** · v2.0 · November 2026
Source of truth: www.goodpeopleonly.com (repo `crispin-day/good-people-only`, branch `main`).
This document supersedes `docs/archive/STATE-OF-PLAY-BRAND-GUIDE.md` (v1.0, July 2026), which describes the retired cream and contour identity. The State of Play site itself is archived at tag `state-of-play-v1`.

How to use this: everything here is prescriptive. If you are generating visual material for GPO (web pages, decks, one-sheets, social assets), follow the tokens and rules exactly. The "Never" list at the end is as binding as the palette. Where this guide and the live site disagree, the live site wins and this guide is wrong: fix it.

---

## 1. The idea

Good People Only is a boutique artist management company, record label and label services operation, with a brand partnership agency (Good People Culture) and a set of ventures around it. The identity is called **Toy Box**: a newsprint page, warm ink, one red, and a handful of solid geometric toys you can knock about.

The register is **playful and intentional, never childish**. Play shows up as five solid shapes that react when you touch them, a red full stop, a punchline in the copy. It never shows up as cartoon energy, mascots, or decoration for its own sake.

Three behaviors define the system:

1. **The toys live in one box.** Five solid shapes (squircle, disc, triangle, half-disc, pill) sit in the homepage hero and move under physics, pushed by the logo, which is the cursor. That is the system's single motion moment. Elsewhere the shapes appear still, if at all. Do not invent a second motif.
2. **Red is punctuation, not paint.** Red appears on the smallest unit that carries the meaning: the full stop after a headline or the wordmark, an arrow, a 6px dot, the cursor, a focus outline. The one large red thing in the system is the half-disc toy in the hero.
3. **Newsprint ground, hard edges.** Every surface is newsprint grey. Lines are 1px ink. Type is heavy, uppercase and tight. Photos are the only soft-cornered thing on the page.

---

## 2. Logo

The mark is a solid ink disc with **GOOD** stacked as **GO / OD** knocked out of it, so the ground shows through the letterforms. The knockout is the point: the logo has no white in it, ever. On newsprint, newsprint shows through; on ink, use the white-disc variant.

<img src="public/logo-knockout.png" width="130" alt="Knockout logo: ink disc with GOOD cut out"> &nbsp;&nbsp; <img src="public/logo-circle-black.png" width="130" alt="One-color black and white disc"> &nbsp;&nbsp; <img src="public/logo-circle-white.png" width="130" alt="White disc for ink and dark grounds">

*Left to right: knockout (default, on newsprint), one-color disc, white disc (for ink grounds; shown here on a light page, so it reads faint by design).*

**Files** (in `public/` of the site repo):

| File | What it is | Use on |
|---|---|---|
| `logo-knockout.png` | Ink disc, letters knocked out (transparent) | Newsprint and light grounds. Default. Also the hero cursor. |
| `logo-circle-black.png` | Black-and-white disc | Favicon source, one-color contexts |
| `logo-circle-white.png` | White disc | Ink and dark grounds |
| `wordmark-good-black.png` / `-white.png` | GOOD wordmark alone | Rare, small lockups |

**Rules**

- Clear space: at least 25% of the disc's diameter on all sides.
- Minimum size: 24px diameter on screen. The nav mark is 32px.
- Never recolor the disc red or green. Never add a white plate behind it.
- Motion: in the nav, the mark turns one full revolution on hover (CSS `rotate: 360deg` over 3.6s linear). In the hero, the mark is the cursor, tilted -10°, and pushes the toys (see section 5).
- The full company name set in type ("GOOD PEOPLE ONLY.") always takes a red full stop. The full stop is red; the words are ink.

---

## 3. Color

Nothing is pure black or pure white. Contrast figures are against newsprint `#E4E4DF`.

| Token | Hex | Contrast | Role |
|---|---|---|---|
| `--paper` | `#E4E4DF` | | **Newsprint.** The ground. Every surface is this grey. |
| `--paper-2` | `#D9D9D2` | 1.11:1 | Photo placeholders and image wells while loading |
| `--ink` | `#1A1A18` | 13.66:1 | Text, rules, the logo, toy shapes, buttons, the footer bar. Warm near-black. |
| `--body-copy` | `#3D3D37` | 8.57:1 | Long-form body text (bios, About, leads) |
| `--dim` | `#56564F` | 5.80:1 | Kickers, labels, captions, secondary text |
| `--red` | `#D0130F` | 4.35:1 | Punctuation only. Below 4.5:1, so large or bold marks only, never body text. |
| `--grey` | `#B9B9B1` | 1.55:1 | The disc toy; form field underlines. Never text. |
| `--hair` | `#C6C6BE` | 1.35:1 | Hairlines between list rows. Never text. |
| `--green` | `#00712C` | 4.84:1 | Reserve accent. Not used on the site; do not introduce it without a reason. |

Footer text on the ink bar is `#C9C9C2` (10.47:1).

**Red usage rules (strict)**

Allowed: the full stop after a display headline or the wordmark; arrows (↗) on links; small dots and separators (the 6px dots between logos); the red half-disc toy in the hero; the cursor; the focus outline; error text in forms.
Not allowed: backgrounds, button fills, panels, borders, body-size red text, more than one red element competing in a viewport (the hero's half-disc and the wordmark's full stop are the sanctioned pair).

---

## 4. Typography

One family carries the identity: **Jost** (Google Fonts, variable weight). It is an open revival of Futura. Fallback stack: `Jost, "Futura", "Avenir Next", "Century Gothic", system-ui, sans-serif`. True Futura PT is an acceptable paid substitute.

**JetBrains Mono** (400/500) is the second voice, for small labels and data: list numbers (01, 02), section labels ("STATEMENT", "SUPPORTED BY"), form labels, the artist back link and genre line. Never for navigation, headings, body or buttons.

**The voices**

| Voice | Spec | Example use |
|---|---|---|
| Hero wordmark | Jost 800, UPPERCASE, `clamp(24px, 5vw, 76px)`, letter-spacing 0.06em, line-height 1, ink with red full stop | "GOOD PEOPLE ONLY." |
| Display | Jost 800, UPPERCASE, `clamp(48px, 7vw, 96px)`, letter-spacing -0.01em, line-height 0.92, `text-wrap: balance` | Page titles: "WHERE BRANDS MEET CULTURE." |
| Row title | Jost 800, UPPERCASE, `clamp(30px, 4.4vw, 56px)`, line-height 1 | Ventures list names |
| Artist name | Jost 800, UPPERCASE, `clamp(44px, 6vw, 68px)`, line-height 0.95 | Artist page headings |
| Kicker | Jost 500, UPPERCASE, 12px, letter-spacing 0.24em, `--dim` | "GOOD PEOPLE ARTIST MANAGEMENT" above a title |
| Nav / button label | Jost 600, UPPERCASE, 13px, letter-spacing 0.22em to 0.24em | "MANAGEMENT", "VISIT GOOD PEOPLE CULTURE ↗" |
| Lead (standfirst) | Jost 400, `clamp(18px, 1.45vw, 21px)`, line-height 1.5, `--body-copy`, max-width 38em (about 800px) | The intro under a page title: three to five long lines |
| Body | Jost 400, 16 to 17px, line-height 1.65 to 1.7, `--body-copy` | Bios, About |
| Mono label | JetBrains Mono, 11px, letter-spacing 0.22em to 0.24em, `--dim` | "STATEMENT", "01", "← LABEL" |
| Tile caption | Jost 600 16px name; Jost 500 10px uppercase 0.2em genre in `--dim` | Roster grid |

**Rules**

- Display type is uppercase. Sentence-case display is not used.
- Display headlines end in a red full stop when they are a statement ("WHERE BRANDS MEET CULTURE.", "WHAT WE'RE BUILDING."). Labels and names do not ("MANAGEMENT", "THE LABEL", "WHO WE ARE").
- The setup/punchline pattern is a house move: a quiet kicker hands off to the payoff ("Surround yourself with" → "GOOD PEOPLE ONLY.").
- **No em dashes or en dashes anywhere in copy.** Use commas, colons, or full stops. This is absolute.

---

## 5. The Toy Box (the motif)

The system's single graphic device: **five solid toys in a box**, all ink except one grey and one red.

| Toy | Shape | Color | Base size (at 1440px wide) |
|---|---|---|---|
| Squircle | Square, `border-radius: 26%` | ink | 300 × 300, -14° |
| Disc | Circle | grey `#B9B9B1` | 200 × 200 |
| Triangle | Isosceles, point up | ink | 240 × 208, 18° |
| Half-disc | Semicircle, flat side down | red | 260 × 130, -8° |
| Pill | Stadium, `border-radius: 999px` | ink | 120 × 260, 24° |

Sizes scale with the box: `s = clamp(0.42, width / 1440, 1)`. Shapes are solid fills: no outlines, no gradients, no shadows, no texture.

**Homepage hero (the one place they move):**

- The hero fills the screen under the nav (`100svh` minus the nav height, minimum 520px).
- With a mouse, the logo replaces the cursor and follows the pointer (eased, 0.55 per frame), knocking the toys. Toys bounce off the box walls (0.8 restitution) and off each other, drift to rest with friction, and spin when struck off-centre. When the pointer leaves, the logo eases home.
- On touch, the logo snaps to the finger when it lands, follows it as it drags (knocking the toys exactly as a mouse does) and eases home when the finger lifts. The hero takes the drag, so the page scrolls from the nav bar and footer.
- With `prefers-reduced-motion`, the box is drawn once, still, and the normal cursor stays.
- The words sit at bottom left above the toys: kicker "Surround yourself with", wordmark "GOOD PEOPLE ONLY." Each carries a hard **newsprint outline** (SVG text, stroke painted under the fill: 7px on the wordmark, 2px on the kicker), clipped so pointed letters (W, N) square off level with the rest of the outline. Never stacked text-shadows (they stair-step) and never `-webkit-text-stroke` (it spikes).
- Triple-click or triple-tap on the hero opens the staff portal. Do not remove it.

**Everywhere else:** the toys may appear still, as composed solid shapes, to anchor a cover, slide or divider. One box per surface, maximum. They never move outside the homepage hero.

---

## 6. Layout & composition

- Max content width 1520px; page padding `clamp(16px, 2.8vw, 40px)`.
- **Page head:** kicker, then display title 18px below, then an optional lead 24px below. Head padding `clamp(48px, 5vw, 80px)` top, `clamp(36px, 4vw, 56px)` bottom. Keep it compact: on Brands the head, button and logo strip fit one laptop screen (1440 by 800 and up).
- **Rules are 1px ink, and the nav bar has the only full-width one.** Page heads end in space, not a rule: a second line under the nav reads as a double line when the page scrolls (owner, December 2026). Hairlines (`--hair`) separate rows inside lists. There is no 2px rule.
- **Frameless sections.** Sections separate by space and rules, not boxes or panels.
- **Corners:** square everywhere except roster photo tiles (12px radius), circles, and the toy shapes. Buttons are square.
- **Grids:** roster 5 columns (3 under 1100px, 2 under 640px), gaps 48px row / 28px column. About and Contact are two columns (1 under 800px).
- **Numbered rows** (01, 02 in mono) are used where the list is countable: Ventures. Row: number, title and blurb, tag (uppercase, `--dim`, hidden under 700px), arrow.
- Spacing scale: 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 / 192px.

---

## 7. Components

**Nav bar.** Sticky on every page, newsprint fill, 1px ink bottom rule, min-height 64px. Mark at left (32px), six links at right: Management, Label, Brands, Ventures, About, Contact. The current page and hover get a 2px ink underline that grows left to right. Under 860px the links collapse to a **MENU** button that opens a full-screen newsprint panel of the six links in display type (Jost 800, `clamp(40px, 11vw, 64px)`), with a red full stop marking the current page. Escape and CLOSE dismiss it.

**Footer.** A single ink bar: "© 2026 GOOD PEOPLE ONLY" left, "TORONTO · LOS ANGELES" right, 11px, letter-spacing 0.2em, `#C9C9C2`.

**Button.** Ink fill, newsprint text, Jost 600 13px uppercase, letter-spacing 0.24em, padding 20px 32px, square corners, arrow after the label. One primary button per page, at most.

**Link with arrow.** Label in ink, a red ↗ after it; on hover the arrow nudges up and right (3px).

**Roster tile.** 4:5 photo, 12px radius, newsprint-2 well, photo scales to 1.04 on hover. Name and genre below.

**Artist page.** 540px column, centred: mono back link, square photo with round 48px prev/next buttons (1.5px ink ring, fill on hover) that wrap around the roster, name, mono genre, links with red arrows, full bio.

**Logo strip** (/brands only). Partner logos in a 60s linear loop, red 6px dots between them, edge-fade mask, pauses on hover, static and wrapped under reduced motion.

**Form.** Mono 11px labels above underline-only fields (1px `--grey`, ink on focus), ink SEND button, status line below.

---

## 8. Motion

Motion is the "play" in the system, and it is rationed.

- **One payoff per site: the Toy Box hero.** Subpages get small affordances only (underline grows, arrow nudges, photo scales 1.04, logo strip loop).
- Easing: `--ease: cubic-bezier(0.2, 0.8, 0.4, 1)`. Durations 160ms (fast), 240ms (base), 480ms (slow).
- Entrances: 16px fade-up, 600ms, staggered 60ms (kicker, then title, then lead).
- Physics only in the hero, time-based (dt-scaled), and off under reduced motion.
- Every animation and transition is disabled under `prefers-reduced-motion`.

---

## 9. Cursor system (web)

- One cursor everywhere: a 10px red dot (inline SVG data-URI, hotspot centred). It does not change over clickable elements; the elements carry their own hover states.
- Text fields keep the caret. Touch devices are unaffected.
- Inside the homepage hero, with a mouse, the OS cursor hides and the logo is the cursor.
- Never reintroduce the hand pointer. If you add clickable elements, check no stylesheet brings back `cursor: pointer`.

---

## 10. Photography & imagery

- Roster: 4:5 portrait tiles, 12px radius. Artist pages: square, no radius. Photos sit straight on newsprint: no veil, no duotone, no filter.
- No blurred-image backgrounds, no circle or porthole crops of people.
- Illustration and 3D are off-brand. The toys are the only graphics.
- **Partner and client logos** run greyscale (`filter: grayscale(1) contrast(1.1)`) at 72% opacity, 100% on hover; or, in static materials, recolored to ink. Never in their brand colors inside GPO materials. Files live in `public/brands/`.

---

## 11. Voice & copy

- Short declaratives. Concrete nouns. The confidence of understatement.
- Setup and punchline is the house rhythm.
- **No em dashes or en dashes.** Ever.
- No AI-inflected filler: avoid "elevate", "seamless", "unlock", "delve", stacked hype adjectives, rhetorical throat-clearing. If a sentence could open any company's site, cut it.
- Approved lines in use: "Surround yourself with GOOD PEOPLE ONLY.", "Where brands meet culture.", "What we're building.", "Who we are", "Get in touch".
- Locations line: "Toronto · Los Angeles" (interpunct separator).
- Email: contact@goodpeopleonly.com. Brand partnership inquiries go to Good People Culture (hello@goodpeopleculture.com).

---

## 12. Never (rejected by the founder; do not reintroduce)

1. Physics or bouncing animation anywhere except the homepage Toy Box hero.
2. Circle or porthole crops on photos of people.
3. Blurred image backgrounds.
4. Monospace type in navigation, headings, body or buttons.
5. Scrolling marquees of text or artist names (the /brands logo strip is the single sanctioned carousel).
6. "Pause motion" UI buttons.
7. Visible frames or boxed panels around content sections.
8. Pure white `#FFFFFF` or pure black `#000000` surfaces.
9. Red as a background, panel, or button fill.
10. Em dashes or en dashes in any copy.
11. Childish or forced playfulness: mascots, faces on the toys, confetti. If an idea needs the word "fun" to justify it, cut it.
12. Second decorative motifs, textures, gradients, or drop shadows. The retired cream ground and contour rings count as second motifs now.

---

## 13. Token appendix (CSS)

```css
:root {
  --paper: #E4E4DF;      --paper-2: #D9D9D2;
  --ink: #1A1A18;        --body-copy: #3D3D37;  --dim: #56564F;
  --red: #D0130F;        --grey: #B9B9B1;       --hair: #C6C6BE;
  --green: #00712C;

  --font-display: "Jost", "Futura", "Avenir Next", "Century Gothic", system-ui, sans-serif;
  --font-sans:    "Jost", "Futura", "Avenir Next", "Century Gothic", system-ui, sans-serif;
  --font-mono:    "JetBrains Mono", ui-monospace, "SF Mono", Menlo, monospace;
  --fw-display: 800;

  --text-xs: 12px; --text-sm: 14px; --text-base: 16px; --text-md: 18px;
  --text-lg: 22px; --text-xl: 28px; --text-2xl: 36px;  --text-3xl: 48px;
  --text-4xl: 64px; --text-5xl: 88px; --text-6xl: 128px;

  --radius-tile: 12px;
  --ease: cubic-bezier(0.2, 0.8, 0.4, 1);
  --dur-fast: 160ms; --dur-base: 240ms; --dur-slow: 480ms;

  --max-w: 1520px;
  --page-pad-x: clamp(16px, 2.8vw, 40px);
}

body {
  background: var(--paper);
  color: var(--ink);
  cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="10" height="10"><circle cx="5" cy="5" r="5" fill="%23D0130F"/></svg>') 5 5, auto;
}
a, button, [role='button'], summary, label, select {
  cursor: inherit; /* the UA stylesheet's hand on links would beat the dot */
}
a:focus-visible, button:focus-visible, input:focus-visible, textarea:focus-visible {
  outline: 2px solid var(--red);
  outline-offset: 4px;
}
```

The site's `app/globals.css` also keeps the older token names (`--fg-*`, `--bg-*`, `--border-*`, `--gray-*`) pointed at Toy Box values, so older pages and decks pick up the new look. New work should use the names above.

**Structure facts** for resource pages: divisions are Management, Good People Record Co. (label), Brands (run through Good People Culture, the in-house partnerships agency), and Ventures (Good Merch Only, Good People Culture, MonteraHQ, Stay Level Distribution, The Cabin Recording; listed A to Z). Nav order: Management, Label, Brands, Ventures, About, Contact.
