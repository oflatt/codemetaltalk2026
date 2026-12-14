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
| `make view` | runs it in a window, for iterating; takes `SKIP` too |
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
| `background/` | title, where e-graphs came from, GitHub stars, e-graphs in practice, how Luminal uses egglog, why egglog, the extensions real tools need |
| `effects/` | effect-safe extraction |
| `compilation/` | extensions via compilation: proofs and binders |
| `omega/` | omega e-graphs |
| `conclusion/` | future work |
| `demos/` | the `.egg` programs run in the web demo ([its README](demos/README.md)) |
| `oliversgenerals/` | the general exam deck these slides were taken from, untouched |

`oliversgenerals/HELPERS.md` describes the vocabulary the slides are written in.

## Running order

Each row's **Owner** is responsible for both presenting and writing/updating
that slide or demo. The seminar slot is 1 hour (Mon Dec 14, 12–1pm PST); rough
durations below target **42m** of slides and demos (~18m for Q&A: background
11m, effects 9m, compilation 10m, omega 8m, future work 4m).

| # | Slide | Owner | Duration | Elapsed | File | From |
|---|---|---|---|---|---|---|
| 1 | Title | Zach | 1m | 1m | `background/title.rhm` | new |
| 2 | The arc: where e-graphs came from | Zach | 1.5m | 2.5m | `background/arc.rhm` | new |
| 3 | GitHub stars for egg and egglog | Zach | 0.5m | 3m | `background/stars.rhm` | Star History |
| 4 | E-graphs in practice (logos) | Oliver | 1.5m | 4.5m | `background/logos.rhm` | generals, without its bubbles |
| 5 | How a tool uses egglog: Luminal | Oliver | 1.5m | 6m | `background/luminal.rhm` | new |
| | *demo: `demos/01-intro.egg`* | Saul | 2.5m | 8.5m | | |
| 6 | Why egglog: multipatterns and analysis | Zach | 1.5m | 10m | `background/why_egglog.rhm` | new |
| 7 | The logos again: which tools need proofs, effects, binding, analysis | Zach | 1m | 11m | `background/logos.rhm` | generals |
| 8 | Outline | Oliver | — | 11m | `divider` in `shared/theme.rhm` | |
| 9 | The `update` example | Oliver | 3m | 14m | `effects/updates.rhm` | generals (eggcc talk) |
| 10 | The effectful pipeline | Oliver | 1.5m | 15.5m | `effects/workflow.rhm` | generals (eggcc talk) |
| 11–12 | Extraction time, performance | Oliver | 2m | 17.5m | `effects/results.rhm` | generals (eggcc talk) |
| | *demo: `demos/02-effect-safe-extraction.egg`* | Oliver | 2.5m | 20m | | |
| 13 | Outline | Saul | — | 20m | `divider` in `shared/theme.rhm` | |
| 14 | Mutual Collaboration | Saul | 1.5m | 21.5m | `compilation/landscape.rhm` | adapted from generals |
| 15 | Modular passes and the IR stack | Saul | 1.5m | 23m | `compilation/architecture.rhm` | generals |
| 16 | Why proofs? | Saul | 1m | 24m | `compilation/why_proofs.rhm` | new |
| | *demo: `demos/03-proofs.egg`* | Saul | 2m | 26m | | |
| 17 | Equality as union-find terms | Saul | 1m | 27m | `compilation/eq_terms.rhm` | generals |
| 18 | The congruence pass | Saul | 1.5m | 28.5m | `compilation/lowering.rhm` | generals |
| 19 | One more extension is one more pass | Saul | 1.5m | 30m | `compilation/extensions.rhm` | new |
| 20 | Outline | Zach | — | 30m | | |
| 21 | Two loops, and coinductive rebuilding | Zach | 1.5m | 31.5m | `omega/cycles.rhm` | new, a draft |
| 22 | The trap: `0 + x ⇒ x` makes 1 = 2 | Zach | 2m | 33.5m | `omega/trap.rhm` | new, a draft |
| 23 | Which cycles are programs: the Büchi condition | Zach | 1.5m | 35m | `omega/buchi.rhm` | new, a draft |
| 24 | Nested loops need the parity condition | Zach | 1.5m | 36.5m | `omega/parity.rhm` | new, a draft |
| 25 | Results | Zach | 1.5m | 38m | `omega/results.rhm` | new, a draft |
| 26 | Outline | Oliver | — | 38m | | |
| 27 | Who checks the checker? | Oliver | 1m | 39m | `compilation/pipeline.rhm` | generals |
| 28 | Rules as Lean theorems | Oliver | 2m | 41m | `conclusion/lean.rhm` | generals |
| 29 | Title again | Zach | 1m | 42m | `background/title.rhm` | new |
| | **Total** | | **42m** | | | |

## Notes on the content

- The running example of slides 16–18 and 28, `((a * 2) / 2) * 2 = a << 1`, is
  introduced in `demos/01-intro.egg` and proved in `demos/03-proofs.egg`.
- `omega/cycles.rhm` was written from the outline alone, without the paper it
  is meant to follow. Its example (two identical loop counters that congruence
  closure cannot merge) is a standard one for cyclic terms and may not be the
  paper's.
- The Lean on slide 28 is a sketch of a proposed interface; no prototype exists.
- What slide 5 says about Luminal is taken from Luminal's README.
- Slide 29 currently ends with "Let's collaborate!" / "Questions?". A planned
  closing update is to cover how to get started with and install egglog and how
  to open GitHub issues.
