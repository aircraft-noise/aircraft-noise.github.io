# Design brief: aircraft-noise.org

Paste this into the Claude Design chat. It is deliberately narrow.

## What this site is

The public site for MONA, a volunteer-built system that measures aircraft noise on the ground, attributes it to identified overflights, and compares it against the FAA's prediction models. The audience is aviation and acoustics researchers, FAA and regulatory readers, and technically engaged members of affected communities. It has nothing to sell. Credibility matters more than polish: it should read as an instrument description written by the people who built it.

Static Jekyll, built by GitHub Pages from Markdown. **No build step, no bundler, no framework, no JavaScript.** Two stylesheets, `assets/css/tokens.css` and `assets/css/components.css`, linked from one template at `_layouts/default.html`.

## Deliver a renderer, not a rendering

Return **four files**, nothing else:

| File | Contents |
|---|---|
| `design/tokens.css` | CSS custom properties on `:root`. Palette, type scale, spacing scale. |
| `design/components.css` | All component styles. Must depend only on `tokens.css`. |
| `design/reference.html` | One static page demonstrating every component, **placeholder text only**. Links both stylesheets by relative path. |
| `design/README.md` | One short paragraph per component: what it is for, which class to apply. |

The test this has to pass: after a copy change, every page regenerates from Markdown without returning to Claude Design.

## The starting point

The `assets/css` pair began as a verbatim copy of grid-coordination.energy, a sibling site. Its structure is good and worth keeping: tokens grouped into palette, type, spacing, with every component value sourced from a token and nothing hard coded.

**The palette is already this site's own.** The accent is azure, set 2026-11-28 and measured: `--accent #1a5fb4` at 6.02:1 on `--bg`, `--accent-dark #14498a` at 8.56:1, `--accent-light #e8f0fb` carrying the accent at 5.48:1, `--accent-on-dark #7cb2ec` at 7.66:1 on the nav. Azure was chosen to stay clear of the yellow-through-red range the figures use, so chrome never reads as data, and to be unmistakable against the sibling site's green. Keep it unless there is a reason to change, and preserve the measured contrast if it moves.

What remains for a design pass is everything below: the components, and the figure treatment.

## Components the pages actually use

- **Nav.** Dark bar, site name left, six links right, active state.
- **Hero.** Home page only: site name and a one-sentence statement.
- **Card, highlighted.** A call-out pointing at the Geospatial Visualization application, used on the home page and the visualization page. Currently written as inline styles on a `div.card`, which the components layer should replace with a class.
- **Body prose.** Long technical paragraphs, frequent inline links, `h2` and `h3` only.
- **Tables.** Used on the publications page and in documentation.
- **Footer.** Dark, three columns of links, copyright line.

## Figures are coming, and they constrain the palette

The pages will carry scientific figures from the published paper: overflight counts rendered as hexagon grids, population density maps, 3D flight-track visualizations, and sound-level traces with vertical time markers. These are saturated, multi-hue, and not restyleable.

So the site palette has to sit **underneath** that imagery without competing with it. A figure component with a caption and a neutral mat is needed, and the accent hue should be one that does not collide with the heat-map colors typical of such maps.

## Constraints

- No logo or wordmark exists. Do not invent one. The site name sets in type.
- System font stack only. No web fonts.
- Light mode only, matching the sibling sites.
- Accessibility: body text and all states at WCAG AA against their background, as the current token file already annotates.
