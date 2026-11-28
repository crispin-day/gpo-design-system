# How the live site implements this

Read this when you are working inside the `crispin-day/good-people-only` repo, or
when you need to know why the code contains tokens the brand guide does not list.
For work outside that repo, `assets/tokens.css` is the cleaner starting point.

Source of truth for the identity is the site itself: `crispin-day/good-people-only`,
design world "Toy Box", v2.0 November 2026. The guide lives at the repo root as
`TOY-BOX-BRAND-GUIDE.md`, with an HTML rendering at `docs/gpo-brand-guide.html`. The
retired State of Play guide is at `docs/archive/STATE-OF-PLAY-BRAND-GUIDE.md` and the
State of Play site at tag `state-of-play-v1`. Do not take styling direction from
either, or from the older `docs/archive/GPO-BRAND-GUIDANCE.md` and `DESIGN_GUIDE.md`.

That repo auto-deploys to production on push to `main`, so site changes go through a
branch and a pull request.

## Where the pieces are

| Thing | Path in the site repo |
|---|---|
| Tokens and base rules | `app/globals.css` |
| Shared page styles (page head, grids, artist page, buttons, rows, forms) | `app/components/site.module.css` |
| Nav bar and phone menu | `app/components/Nav.tsx`, `Nav.module.css` |
| Footer | `app/components/Footer.tsx`, `Footer.module.css` |
| Toy Box hero (physics, logo cursor, outlined words) | `app/components/ToyBoxHero.tsx`, `ToyBoxHero.module.css` |
| Artist page | `app/components/ArtistProfile.tsx`, `ArtistKeys.tsx` |
| Roster grid | `app/roster/RosterClient.tsx` |
| The approved preview the site was built from | `app/decks/toy-box/data.ts` |
| Font loading | `app/layout.tsx` |
| Logos | `public/` |
| Partner and client logos | `public/brands/` |
| Artist photography | `public/artists/` |

## Font wiring

Both faces load through `next/font/google` in `app/layout.tsx` as CSS variables, so
the font tokens indirect through `--font-geo` and `--font-jetbrains`:

```css
--font-display: var(--font-geo), "Futura", "Avenir Next", "Century Gothic", system-ui, sans-serif;
--font-sans:    var(--font-geo), "Futura", "Avenir Next", "Century Gothic", system-ui, sans-serif;
--font-mono:    var(--font-jetbrains), ui-monospace, "SF Mono", Menlo, monospace;
```

Outside Next.js, load Jost and JetBrains Mono from Google Fonts and name the families
directly, as `assets/tokens.css` does.

`package.json` runs `scripts/patch-next-font.mjs` on `postinstall`. It works around
vercel/next.js#99114: Google Fonts sometimes returns extensionless font URLs and
Next 15.5 crashes the build on them. Leave it in until the site is on Next 16.

## Older token names still in globals.css

`app/globals.css` keeps the State of Play token names so older pages and the 60-odd
decks under `app/decks/` keep working. They now point at Toy Box values:

| Old name | Now |
|---|---|
| `--fg-1`, `--fg-2`, `--fg-3`, `--fg-4` | ink, `--body-copy`, `--dim`, `--grey` |
| `--bg-1`, `--bg-2`, `--bg-3` | paper, paper-2, `#EFEFEA` |
| `--border-1`, `--border-2` | `--hair`, `--grey` |
| `--gray-50` to `--gray-950` | a newsprint-tinted ramp |
| `--true-black`, `--true-white` | still `#000` and `#FFF`: never use them (Never item 8) |

New work should use the names in `assets/tokens.css`. Decks that define their own
palette inline keep it.

## A caution about existing pages

Not every page in the repo is a model of the system. The Good Kid pitch pages under
`app/good-kid/` and many decks were built for the State of Play look and only picked up
the new colours through the token names. Good Kid also has its own separate brand
guide. Do not read those CSS modules as a reference for Toy Box.
