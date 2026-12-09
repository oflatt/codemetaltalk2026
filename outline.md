Title: Unlocking E-Graphs for New Domains: Binders, Effects, Proofs, and More

Abstract: E-graphs have seen success in a variety of domains for reasoning about and optimizing programs. However, many domains present challenges that make e-graphs impractical without substantial extensions: producing proof certificates, handling side effects, and handling variable binding. In this talk we show how we are tackling these issues in egglog, a state-of-the-art e-graph language, by compiling each extension down to a small egglog core rather than building it into the engine. We start with a quick tour of egglog, then dive into the encodings.


AI: try to avoid extra text besides what I say to add, mostly we want polished animations like those in the eggcc talk.
Follow this guide: https://www.oflatt.com/vibe-coding-pict-slides.html
Let’s have one thing appear at a time, so very fine grained. Also we don’t want things disappearing usually, my slide style is to only add things to slides until they are done, then move on to the next slide. If an example or something persists between two slides you can wipe everything else away but that during the transition, the way eggcc talk does.
Be careful with laying out bubbles, try to make them naturally attached to what they should be attached to, point to center of things, and not crowd each other.
Refer to the general exam report in the thesis folder.



File structure:
There will be a talk.rhm importing from subfolders background, effects, compilation, omega, and conclusion

Demos will be not in the slides, we'll alt-tab to egglog demo website. But we should have the .egg files.


# todos
- repo polish
- don't reference paper obviously in repo
- empower people to point agent at egglog
- more polished proof demo


# Outline 

## egglog background (Saul? Zach?) 10 min

- Zach: kick off, so excited, history, egglog, ect (title slide)
- Saul: chime in
- Oliver: Logo slide showing impact of e-graphs
  - logo slide taken from general exam
  - new slide: concrete example architecture for how to use egglog- program, rules, extraction, ect. use luminal as the example user
- Saul: Introducing egglog with example
  - webdemo or live demo in pict? (no slide, saul comes up with example)
- Zach: Justify why you need egglog- why is a lanugage good, how it brings built-in analysis and multipatterns
- Zach: there are still lots of problems where you can't use egglog out-of-the-box: variable binding, loops, proof certificates, performance, ect


## Our research- 10 minutes each


- Oliver: effect-safe extraction
  - ripped from oliver's generals
  - + demo of effect-safe extraction using effsafe-extract command
- Saul: Compilation: Proofs and slotted, how to write more extensions...
  - ripped from oliver's generals
  - Demo of proof production using prove command
- Zach: Omega e-graphs to handle cycles...
  - crib from pldi submission
  - hot off presses energy
  - coinductive rebuilding


## Saul: Future work for e-graph research (5 min)

- End by saying collaboration possible

