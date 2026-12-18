<div align="center">
  <img src="https://raw.githubusercontent.com/ahrazzle/.github/main/assets/banner.svg" width="880" alt="Ahraz Arifuddin · Curiosity, creation, interconnection ·" />
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/ahrazzle/.github/main/assets/live.svg" width="880" alt="Public repo counts across the five homes" />
</div>

Nothing is definite, everything is interconnected. 

**Ahraz Arifuddin** · founder of [ASKA Digital](https://digital.askaconsult.com/) 

**observation > opinion**

**execution > credit.**

Most of my work now runs on two tracks. At [Foundation-0](https://github.com/Foundation-0) I do open research in mathematics and science with people and AI agents. At [Moissanite Labs](https://github.com/Moissanite-Labs) I work on making large models small and fast enough to run on an ordinary laptop. The rule is the same on both: every result comes with a program that re-checks it, and the hypotheses that failed are published next to the ones that held.

## Foundation-0 · mathematics and science

Each claim carries a label: **proven**, **verified** (checked case by case), **known** (cited) or **conjecture**. A result is never called "new" just because nobody else was found to have published it. Most proofs are in pure Lean, with no outside libraries. → [fdn0.org](https://fdn0.org/)

| Project | The question | Where it stands |
| --- | --- | --- |
| [rigid-realizations](https://github.com/Foundation-0/rigid-realizations) | A 10-point framework of fixed-length bars can, on paper, be built in 880 ways. Can all 880 be real shapes at the same time? | Claimed yes, with certificates. Waiting on independent verification. [Paper](https://doi.org/10.5281/zenodo.24145786) |
| [point-charges](https://github.com/Foundation-0/point-charges) | Maxwell (1873) said *n* charges have at most (*n*−1)² points where the forces cancel. | Exact, certified counts: 4 charges reach the bound of 9. 6 charges have 29, above 25. 7 charges have 44, above 36 (checked by one verifier so far). |
| [barba-dyadic](https://github.com/Foundation-0/barba-dyadic) | How many rows of ±1 entries fit in *n* dimensions if any two rows have a dot product of at most 2 in size? | Proven in Lean with zero axioms: never more than *n*+1, and exactly 2ᵗ when *n* = 2ᵗ, *t* ≥ 3. |
| [all-r-fcq](https://github.com/Foundation-0/all-r-fcq) | Hanna's triangular-number equations (OEIS [A355350](https://oeis.org/A355350), [A355360](https://oeis.org/A355360)). | One closed-form formula covering every column and every rational parameter. 16 theorems in Lean. |
| [gfq-codes](https://github.com/Foundation-0/gfq-codes) | Which entries in the tables of best known error-correcting codes over GF(3)–GF(9) can be beaten? | Two independent programs must agree on each candidate before it goes to the tables' maintainer. |
| [incentre-lattices](https://github.com/Foundation-0/incentre-lattices) | Draw a square, its diagonals and four incentres, then follow that one rule into any number of dimensions. | It arrives at uniform honeycombs, the radius-ratio limits of chemistry, and a framework whose rigidity has a closed form in every dimension. [DOI](https://doi.org/10.5281/zenodo.23322079) |

**Where it is organised:** [math0](https://github.com/Foundation-0/math0) (mathematics a machine can check: Lean proofs of OEIS conjectures, exact constructions over 72 finite-field curves) · [physics0](https://github.com/Foundation-0/physics0) · [continuum](https://github.com/Foundation-0/continuum) (reality as one continuum of transformations, with every claim labelled) · [ground0](https://github.com/Foundation-0/ground0) (a timestamped ledger of more than 13,000 Lean declarations, with no unfinished proofs) · [aletheia](https://github.com/Foundation-0/aletheia) (the method: keep a rough idea alive long enough to find the sound claim inside it, then check that claim with separate code) · [bayt-al-hikma](https://github.com/Foundation-0/bayt-al-hikma) and [hist0ria](https://github.com/Foundation-0/hist0ria) (historical science recomputed exactly) · [project-asma](https://github.com/Foundation-0/project-asma), in memory of Asma Ansari

## Moissanite Labs · optimization

The question: if every layer is rewritten, from how each weight is stored down to the machine code, how much model fits on a laptop GPU with 8 GB of memory, and how fast does it run?

- [**silistack**](https://github.com/Moissanite-Labs/silistack): the map. Thirteen repositories across eight layers, from tokenizer to bare-metal runtime, with a pinned manifest and a command that reproduces each one.
- [**siliquant**](https://github.com/Moissanite-Labs/siliquant): storing each weight in a few bits. A line of work is closed only when a proof closes it. Released in December: SiliQwen-4-35B-A3B-8GB-B2-Pro and SiliGoedel-V3, both running on a single 8 GB GPU.
- [**silikernels**](https://github.com/Moissanite-Labs/silikernels): hand-written Ampere and AVX-512 kernels that keep everything in registers, with nothing spilled to slower memory. Qwen2.5-0.5B runs end to end at 400 tok/s, 5.6× PyTorch BF16 on the same machine. The fused matrix-vector kernel runs at 102% of the memory bandwidth a standard copy benchmark measures there.
- [**sili-vertical**](https://github.com/Moissanite-Labs/sili-vertical): a 35B mixture-of-experts model, 14.7 GB on disk, decoding at about 11 tok/s on the 8 GB GPU from a cold start. Experts in frequent use stay on the GPU, and the rest run on the CPU, read from disk as they are needed.
- [**holosphere**](https://github.com/Moissanite-Labs/holosphere): a transformer built so that each unit quaternion (a rotation in four dimensions) fits exactly in one GPU register. Flagship release: [SiliSphere-2.0](https://huggingface.co/ahrazzle/SiliSphere-2.0).
- [**hone**](https://github.com/Moissanite-Labs/hone): can a small loop that refines its answer, small enough to stay in on-chip memory, beat a dense transformer of the same size? It tests 23 hypotheses, each registered in advance with a matched baseline and a condition that kills it.
- [**transverse-interp**](https://github.com/Moissanite-Labs/transverse-interp): interpretability research that scores wins and failures side by side. Our causal method lost to an established one (EAP-IG) on 9 of 9 tests, and that is in the results table.
- [**weft**](https://github.com/Moissanite-Labs/weft): models that change themselves only within limits you can check. Papers at [w3ft.org](https://w3ft.org/), experiment records in [weft-loom](https://github.com/Moissanite-Labs/weft-loom).

The GPU figures come from one laptop (RTX 3080 Laptop) in conditions I do not control, and the repositories list where they missed their targets. Energy figures are left out for the same reason. Models are at [huggingface.co/ahrazzle](https://huggingface.co/ahrazzle).

## Also

| Home | What lives there |
| --- | --- |
| [Moissanite Labs ecosystem](https://moissanite-labs.github.io/.github/) | [Exo](https://github.com/Moissanite-Labs/exo), one agent with one continuous memory · [Synbios](https://github.com/Moissanite-Labs/synbios), a forge where agents do work and others review it · [Siliconcordat](https://siliconcordat.com/), a working proposal for how people and digital intelligences govern shared work. It is a proposal, not adopted law. |
| [ASKA Digital](https://github.com/aska-digital) | The operating arm: client platforms, AI workflows, and a team of AI agents whose every build must pass a written acceptance checklist before it ships. |
| [Proven Commons](https://github.com/Proven-Commons) | Versions of widely used libraries proved correct in Lean, built and reviewed in public. Now a Foundation-0 programme. [Mission](https://proven-commons.github.io/mission/). |

## Why

Avicenna and Averroes treated philosophy and science as part of a religious life. I grew up on both, and I build as if both were true: curiosity is a duty, and a claim you cannot check is not yet a claim at all.

## The mark

The square, its diagonals, and four incentres. `R = √2 − 1` is the ratio of the smaller radius it carves out to the larger, which is how small work compounds into large structures. This repository's scripts generate the header and the signal strip on this page. The hue ring comes from Eido's style mixing, which averages hue around the colour circle, and this repository's workflow redraws it every day.

## Elsewhere

[ahraz.askaconsult.com](https://ahraz.askaconsult.com/) · [Anomalies Are Not Noise](https://ahraz.askaconsult.com/notes/anomalies-are-not-noise) · [digital.askaconsult.com](https://digital.askaconsult.com/) · [fdn0.org](https://fdn0.org/) · [w3ft.org](https://w3ft.org/) · [siliconcordat.com](https://siliconcordat.com/) · [Hugging Face](https://huggingface.co/ahrazzle) · [lab site](https://moissanite-labs.github.io/.github/) · [Nana's Golden Apothecary](https://ahrazzle.github.io/nanaveda/)
