# TD Довідник — TouchDesigner українською

Static reference site for TouchDesigner operators, written in Ukrainian. Lives at
**https://0mandrock1.github.io** — no build step, no framework, just hand-written HTML and one
stylesheet.

## Why

TouchDesigner's own docs are English-only and reference-dense. This is the version I actually keep
open while patching: every operator on one scrollable page per family, described in a sentence you
can read at a glance, with inputs/outputs, the parameters that matter, and a link straight to the
matching page on `docs.derivative.ca` when you need the full story.

## Contents

| Page | Family | Operators |
|---|---|---|
| `tops.html` | TOP — Texture | 53 |
| `chops.html` | CHOP — Channel | 50 |
| `sops.html` | SOP — Surface | 37 |
| `dats.html` | DAT — Data | 29 |
| `comps.html` | COMP — Component | 16 |
| `mats.html` | MAT — Material | 11 |

Each entry gives the operator's one-line signature (e.g. `noise(x,y) → texture`), input and output
counts, a short Ukrainian description of what it's for and the parameters worth knowing, and an
external doc link. `index.html` is a hub: colour-coded section cards, a flat index of every
operator, and a short "how to read this" block.

## Run it locally

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

Or just open `index.html` in a browser — there is nothing to compile.

## Status

196 operators covered out of roughly 340 in TouchDesigner. TOP / CHOP / SOP / DAT are the useful
part; MAT and COMP are still thin. Adding an operator means adding one card block to the relevant
page — the markup is repetitive on purpose.
