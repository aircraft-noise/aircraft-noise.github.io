# aircraft-noise.org

Source for <https://aircraft-noise.org>. The site documents the aircraft noise measurement system built by the MONA project, which is complete. Static Jekyll, built by GitHub Pages from Markdown, with no build step and no JavaScript.

## Layout

| Path | What |
|---|---|
| `index.md`, `architecture.md`, `measurement.md`, `analysis.md`, `visualization.md`, `publications.md` | the pages |
| `_layouts/default.html` | the only template: nav, content, footer |
| `assets/css/tokens.css`, `assets/css/components.css` | the stylesheet, in two parts |
| `design/` | design handoff working files, excluded from the build |
| `CNAME` | `aircraft-noise.org` |

Content comes from the OpenSky Symposium paper, <https://doi.org/10.3390/engproc2021013006>.

## Domain

The apex, `aircraft-noise.org`, serves this site. `www.aircraft-noise.org` is a CNAME to `gsv1.aircraft-noise.org` and serves the Geospatial Visualization application, which this site links to and does not replace.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```
