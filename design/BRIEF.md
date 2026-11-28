# Design system spec: aircraft-noise.org

What the design system for this site should contain, and the rules it has to respect. Written 2026-11-28, replacing a brief that asked for four CSS files: standalone Claude Design closes 2026-12-14, and a design system is now an Artifact made from the **Design System** type. See `~/.claude/design-handoff.md`.

## Build it from this repository, not from a description

The site already has a working, structured stylesheet. It is the source: take exact values from it and never approximate them.

| Source | Holds |
|---|---|
| `assets/css/tokens.css` | 64 tokens in four groups: Palette, Type, Space, Structure |
| `assets/css/components.css` | the component layer, depending only on those tokens |
| `_layouts/default.html` | the only template: nav, content, footer |

The token groups map onto `tokens.json` families directly. `color` takes the palette (`--nav-*`, `--accent-*`, `--bg`, `--surface*`, `--fg*`, `--border*`, `--rule`); `type` takes the 14 `--text-*` sizes with `--font-*`, `--weight-*`, `--leading-*` and `--tracking-*`; `spacing` takes the 10 `--space-*` steps; `radius` takes the two `--radius-*`. The remaining structural tokens (`--gutter-*`, `--max-*`) go in a family of their own.

Every family but `type` is a **list**, `{"tokens":[{"name","value","usage"}]}`, not a name-to-value map. A map is valid JSON the page cannot read.

## The palette is settled

The accent is azure, set 2026-11-28 and measured against the existing grounds:

| Token | Value | Contrast |
|---|---|---|
| `--accent` | `#1a5fb4` | 6.02:1 on `--bg` |
| `--accent-dark` | `#14498a` | 8.56:1 on `--bg` |
| `--accent-light` | `#e8f0fb` | carries `--accent` at 5.48:1 |
| `--accent-on-dark` | `#7cb2ec` | 7.66:1 on `--nav-bg` |

Azure was chosen to stay clear of the yellow-through-red range the figures use, so site chrome is never mistaken for data, and to be unmistakable against the sibling site `grid-coordination.energy`, whose green this stylesheet originally carried. Carry these values across unchanged and put the measured contrast in each token's `usage` note.

One theme, light. The sibling sites are light only and the type scale assumes it.

## Components to carry

From `components.css`, in the order they matter: `hero` (home page only), `card` and `card-grid`, `callout`, `container`, `caption`, `table-scroll`, `actions`. Plus the bare elements Kramdown emits, which the stylesheet also dresses: headings at `h2` and `h3` only, long technical paragraphs with frequent inline links, lists, and tables.

`banner` and `banner--event` came from the sibling site and this site's template does not use them. Decide whether they earn a place or are dropped.

Each component needs `components/<Comp>/README.md` whose first sentence is a summary, and a `components/<Comp>/preview.html` whose line 1 is a `@dsCard` marker.

## Figures constrain the palette

The pages will carry scientific figures from the published paper: overflight counts as hexagon grids, population density maps, 3D flight-track visualizations, and sound-level traces with vertical time markers. They are saturated, multi-hue and not restyleable.

A figure component with a caption and a neutral mat is needed, and nothing in the palette may compete with that imagery. This is the reason the accent is azure rather than anything in the warm range.

## Assets

**There is no logo or wordmark.** Do not invent one: the site name sets in type, and the system should say so rather than ship a placeholder. The sibling `grid-coordination.energy` has shipped `logo-placeholder.svg` for months because a mark was never chosen; do not repeat that.

System font stack only. No web fonts, so `type.fonts` is empty and `type.families` names the stack.

## What the site does with it

`aircraft-noise.github.io` is static Jekyll built by GitHub Pages: no build step, no bundler, no JavaScript. It cannot consume a bundle.

So the system is the source and the site derives from it: `tokens.json` is authoritative, and `assets/css/tokens.css` in this repo is regenerated from it rather than hand-edited. The page generates its own `tokens.css`, `api/` and `manifest.json`; never hand-write those.

The test this has to pass is unchanged from the old brief: after a copy change, every page regenerates from Markdown without going back to the design system.

## Accessibility

Body text and every state at WCAG AA against its own background, which the current token file already annotates per token. Keep those annotations; they are why the azure values above are stated with their ratios.
