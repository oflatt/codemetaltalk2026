# Demos

Three short egglog programs to run during the talk.

All output below was observed with this binary (egglog `2.0.0_2026-12-09_1fc572b1`,
branch `oflatt-refactor` of `egglog-encoding`):

```sh
EGGLOG=path/to/egglog-encoding/target/release/egglog-experimental
```

Run the commands from this directory. All three exit with status 0 and print
nothing on stderr.

| Demo | Needs |
| --- | --- |
| `01-intro.egg` | plain egglog |
| `02-effect-safe-extraction.egg` | egglog-experimental (`set-effectful`, `:extractor effsafe`) |
| `03-proofs.egg` | the `--proofs` flag (plain egglog is enough) |

## 1. `01-intro.egg`: a first look

The program `((a * 2) / 2) * 2`, two rewrite rules (`x * 2 => x << 1` and
`(x * 2) / 2 => x`), run to saturation, a `check` that the program equals
`a << 1`, and an `extract` of the cheapest equal program.

```sh
$EGGLOG 01-intro.egg
```

```
(Shl (Var "a") (Num 1))
```

`check` prints nothing when it succeeds.

The `:cost` annotations matter. With every operator at the default cost,
`a * 2` and `a << 1` tie and `extract` prints `(Mul (Var "a") (Num 2))`.

## 2. `02-effect-safe-extraction.egg`: effect-safe extraction

The `update` example from the slides:

```
fun foo(a, x, ω0):
  (v1, ω1) = update(a, x,   ω0)
  (v2, ω2) = update(a, x+1, ω1)
  return (v1, ω2)
```

`(Update address value memory)` stands for the pair an `update` returns;
`OldValue` and `NewState` take its two halves. The redundant-write rule adds
`update(a, x+1, ω0)` and unions its old value with `v1` and its new state with
`ω2`. The file then extracts `foo` twice.

```sh
$EGGLOG 02-effect-safe-extraction.egg
```

```
(Return (OldValue (Update (Var "a") (Var "x") (Memory))) (NewState (Update (Var "a") (Add (Var "x") (Num 1)) (Memory))))
(Return (OldValue (Update (Var "a") (Add (Var "x") (Num 1)) (Memory))) (NewState (Update (Var "a") (Add (Var "x") (Num 1)) (Memory))))
```

Line 1 is `(extract $foo)`. The value comes from `update(a, x, ω0)` and the
state from `update(a, x+1, ω0)`: two different writes that both consume
`(Memory)`. This is the non-linear term from the slides. It happens with the
default costs, because `x` is smaller than `x+1` and one write is smaller than
two; nothing in the file steers it.

Line 2 is `(extract $foo :extractor effsafe)`. There is one write,
`update(a, x+1, ω0)`, and `Return` uses both of its halves. The output is
printed as a tree, so that single `Update` appears twice in the text.

Notes:

- This build has no `effsafe-extract` command. The syntax is
  `(extract <expr> :extractor effsafe)`; `(effsafe-extract ...)` fails with
  `Unbound function effsafe-extract`.
- The root must be effectful, and the `set-effectful` rules must have run
  before the extraction. Otherwise: `extraction root is not effectful`.
- Do not pass `--proofs` to this demo. It fails with `Command is not supported
  by the current proof term encoding implementation`.
- Plain `egglog` rejects the file at the first `set-effectful`
  (`Unbound symbol Expr`).
- `:regions` is not needed here; the program has no branches or loops.

## 3. `03-proofs.egg`: a proof certificate

The program and rules of demo 1, with the rules named, ending in
`(prove (= $prog (Shl (Var "a") (Num 1))))`.

```sh
$EGGLOG --proofs 03-proofs.egg
```

The complete output (22 lines):

```
(
(let t (Mul (Var "a") (Num 2)))
(let t_1 (Div t (Num 2)))
(let t_2 (Mul t_1 (Num 2)))
(let t_3 (Shl (Var "a") (Num 1)))
(Trans
  (= t_2 t_3)
  (Congr
    (= t_2 t)
    (Fiat (= t_2 t_2))
    (Rule
      (= t_1 (Var "a"))
      (name "div-cancels-mul")
      (premises (Fiat (= t_1 t_1)))
      (substitution (@rewrite_var___1 t_1) (x (Var "a"))))
    0)
  (Rule
    (= t t_3)
    (name "mul-by-2-to-shift")
    (premises (Fiat (= t t)))
    (substitution (@rewrite_var__ t) (x (Var "a")))))
)
```

Reading it: `t_2` is the program and `t_3` is `a << 1`. `div-cancels-mul`
proves `(a * 2) / 2 = a`. `Congr` applies that to child 0 of the outer
multiplication, giving `t_2 = a * 2`. `mul-by-2-to-shift` proves
`a * 2 = a << 1`, and `Trans` chains the two. With `--proofs` the proof is
checked by egglog's proof checker before it is printed.

Notes:

- `--proofs` is required. Without it, `prove` panics in this build
  (`index out of bounds` at `egglog/src/proofs/proof_extraction.rs:124`,
  exit status 101).
- The file has no `extract`. Under `--proofs`, any `extract` in this build
  prints a warning on stderr about an internal name
  (``Global `@cv_18` should start with `$` ``); the result is still correct.
- `@rewrite_var__` in a `substitution` is the name `rewrite` gives to the
  whole matched term. Writing the rules as
  `(rule ((= e (Mul x (Num 2)))) ((union e (Shl x (Num 1)))) :name "...")`
  prints `(e t)` there instead.
- Without `:name`, the proof names a rule by its full text, for example
  `(name "(rewrite (Mul x (Num 2)) (Shl x (Num 1)))")`.
- A `prove` of something false stops the run with
  `Could not find a proof due to query not matching` and exit status 1.

## Web demo

Not tested in a browser. The web demo is not built from the `egglog-encoding`
repo: `egglog/www/index.html` there only redirects to
<https://egraphs-good.github.io/egglog-demo/>, and
`egglog-experimental/README.md` says that demo is built on the latest
`egglog-experimental`. Demo 1 uses only plain egglog. Demo 2 needs a web demo
whose egglog-experimental includes effect-safe extraction. Demo 3 needs proofs
turned on, which on the command line is `--proofs`.
