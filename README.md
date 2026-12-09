# Unlocking E-Graphs for New Domains: Binders, Effects, Proofs, and More

Slides for the talk outlined in [outline.md](outline.md). The deck is a Rhombus
program built on `pict` and `slideshow`: every slide is a pict whose epochs are
the presses.

## Build

Install Rhombus from a nightly snapshot
(https://users.cs.utah.edu/plt/rhombus-snapshots/; last run on the 2026-10-12
snapshot, Racket v9.3.0.10) and put its `bin` on `PATH`. The fonts are in
`slidehelpers/fonts/`, except Times New Roman or Tinos for the notation.

| Command | Does |
|---|---|
| `make show` | runs the talk (`racket talk.rhm`) |
| `make show SKIP=9` | runs it from slide 10 |
| `make` | builds `talk.pdf`, one page per press |
| `make check` | lists every press and every turn between slides, and fails on a press that changes nothing, a slide that opens empty, ink past the page, a jump between presses, or a bad pan |
| `make frames` | renders every press to `frames/` as PNGs |

On a machine with no display, prefix a command with `xvfb-run -a`.

## Layout

`talk.rhm` is the running order and nothing else.

| Folder | Holds |
|---|---|
| `slidehelpers/` | the drawing library, copied from the general exam deck ([its README](slidehelpers/README.md)) |
| `shared/` | sections, palette and artwork (`theme.rhm`, `media/`), e-graph nodes, the paper's notation, the stage cards |
| `background/` | title, e-graphs in practice, how Luminal uses egglog, why egglog, the extensions real tools need |
| `effects/` | effect-safe extraction |
| `compilation/` | extensions via compilation: proofs and binders |
| `omega/` | omega e-graphs |
| `conclusion/` | future work |
| `demos/` | the `.egg` programs run in the web demo ([its README](demos/README.md)) |
| `oliversgenerals/` | the general exam deck these slides were taken from, untouched |

`oliversgenerals/HELPERS.md` describes the vocabulary the slides are written in.

## Running order

| # | Slide | File | From |
|---|---|---|---|
| 1 | Title | `background/title.rhm` | new |
| 2 | E-graphs in practice (logos) | `background/logos.rhm` | generals, without its bubbles |
| 3 | How a tool uses egglog: Luminal | `background/luminal.rhm` | new |
| | *demo: `demos/01-intro.egg`* | | |
| 4 | Why egglog: multipatterns and analysis | `background/why_egglog.rhm` | new |
| 5 | The logos again: which tools need proofs, effects, binding, analysis | `background/logos.rhm` | generals |
| 6 | Outline | `divider` in `shared/theme.rhm` | |
| 7 | The `update` example | `effects/updates.rhm` | generals (eggcc talk) |
| 8 | The effectful pipeline | `effects/workflow.rhm` | generals (eggcc talk) |
| 9–10 | Extraction time, performance | `effects/results.rhm` | generals (eggcc talk) |
| | *demo: `demos/02-effect-safe-extraction.egg`* | | |
| 11 | Outline | | |
| 12 | The ideal pipeline | `compilation/pipeline.rhm` | generals |
| 13 | E-graph landscape in 2025 | `compilation/landscape.rhm` | generals |
| 14 | Two architectures, and the languages between the passes | `compilation/architecture.rhm` | generals |
| 15 | Equality edges as `Eq` terms, then `UF` terms | `compilation/eq_terms.rhm` | generals |
| 16 | The congruence pass | `compilation/lowering.rhm` | generals |
| 17 | One more extension is one more pass | `compilation/extensions.rhm` | new |
| | *demo: `demos/03-proofs.egg`* | | |
| 18 | Outline | | |
| 19 | Two loops, and coinductive rebuilding | `omega/cycles.rhm` | new, a draft |
| 20 | Outline | | |
| 21 | Who checks the checker? | `compilation/pipeline.rhm` | generals |
| 22 | Rules as Lean theorems | `conclusion/lean.rhm` | generals |
| 23 | Title again | `background/title.rhm` | new |

## Notes on the content

- The running example of slides 15, 16 and 22, `((a * 2) / 2) * 2 = a << 1`, is
  the program in `demos/01-intro.egg` and `demos/03-proofs.egg`. The slides do
  not introduce it; the first demo does.
- `omega/cycles.rhm` was written from the outline alone, without the paper it
  is meant to follow. Its example (two identical loop counters that congruence
  closure cannot merge) is a standard one for cyclic terms and may not be the
  paper's.
- The Lean on slide 22 is a sketch of a proposed interface; no prototype exists.
- What slide 3 says about Luminal is taken from Luminal's README.
