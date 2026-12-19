<div align="center">
  <img src="https://raw.githubusercontent.com/ahrazzle/.github/main/assets/banner.svg" width="880" alt="Ahraz Arifuddin · Curiosity, creation, interconnection ·" />
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/ahrazzle/.github/main/assets/live.svg" width="880" alt="Public repo counts across the five homes" />
</div>

Nothing is definite, everything is interconnected. 

**Ahraz Arifuddin** · founder of [Moissanite Labs](https://github.com/Moissanite-Labs) and [ASKA Digital](https://digital.askaconsult.com/) · founding member of [Foundation-0](https://github.com/Foundation-0)

**observation > opinion**

**execution > credit.**

<table>
<tr>
<td align="center"><b>14,106</b><br/><sub>machine-checked Lean declarations</sub></td>
<td align="center"><b>153</b><br/><sub>Lean-verified results, 74 open OEIS conjectures settled</sub></td>
<td align="center"><b>49</b><br/><sub>open models · ~20k downloads a month</sub></td>
<td align="center"><b>35B</b><br/><sub>parameter models on an 8 GB laptop GPU</sub></td>
<td align="center"><b>5.6×</b><br/><sub>PyTorch speed from hand-written kernels</sub></td>
</tr>
</table>

I work at both ends of the same problem. At **Foundation-0** I use AI to discover new mathematics and science, and require that a machine can check every result. At **Moissanite Labs** I rebuild the AI stack from the bit layout of a single weight up to the agent, its protocols and its governance, so that frontier-scale models run on hardware people already own. Every claim ships with the program that re-checks it. Failures are published next to the wins, which is why the wins can be trusted.

---

## Moissanite Labs · the full stack, rebuilt

**→ [Lab site](https://moissanite-labs.github.io/.github/) · [Stack explorer](https://moissanite-labs.github.io/silistack/) · [Models on Hugging Face](https://huggingface.co/ahrazzle)**

### SiliStack: frontier models on a laptop

Thirteen public repositories across eight layers, each owning one job, tied together by a [pinned manifest](https://github.com/Moissanite-Labs/silistack) that plans the rebuild of each flagship model with one command.

| Layer | Repository | What it does |
| --- | --- | --- |
| Tokens | [silitok](https://github.com/Moissanite-Labs/silitok) | Catches silent tokenizer bugs that look like model failures. One missing start token costs Gemma 4 about 6.5 nats of perplexity. |
| Number format | [siliquant](https://github.com/Moissanite-Labs/siliquant) | Stores weights as points on error-correcting lattices, at a few bits each. A line of research closes only when a proof closes it. |
| Kernels | [silikernels](https://github.com/Moissanite-Labs/silikernels) | Hand-written Ampere and AVX-512 kernels in which no register ever spills to slow memory. |
| Compiler | [holoemit](https://github.com/Moissanite-Labs/holoemit) | A compiler written in Lean that *proves* its GPU and CPU code never spills and computes exactly what the source says. |
| Architecture | [holosphere](https://github.com/Moissanite-Labs/holosphere) · [sililoop](https://github.com/Moissanite-Labs/sililoop) | A transformer where one rotation in four dimensions fills exactly one GPU register. Looped layers that add depth with zero extra cache. |
| Training | [silitrain](https://github.com/Moissanite-Labs/silitrain) | Adapts quantized models without backpropagation, bit-identical on every run. |
| Systems | [silisense](https://github.com/Moissanite-Labs/silisense) · [ml-os](https://github.com/Moissanite-Labs/ml-os) · [warp](https://github.com/Moissanite-Labs/warp-drive) | Telemetry, GPU leasing, sandboxed agent tools, and model loading that checks a model before any of it reaches the GPU. |
| Runtimes | [siliqwen](https://github.com/Moissanite-Labs/siliqwen) · [siligemma](https://github.com/Moissanite-Labs/siligemma) · [silqing](https://github.com/Moissanite-Labs/silqing) · [sili-vertical](https://github.com/Moissanite-Labs/sili-vertical) | End-to-end engines for Qwen, Gemma, Inkling and 35B mixture-of-experts models. |

**What it has produced**

- **[SiliGoedel-V3](https://huggingface.co/ahrazzle):** Princeton's 27B Lean theorem prover, cut from 51 GB to 7.9 GB, running at 5 tok/s on an 8 GB laptop GPU. It is the most downloaded model on the profile: 1,275 downloads in 30 days, against 180 for the original.
- **[SiliQwen-4-35B-A3B](https://github.com/Moissanite-Labs/sili-vertical):** a 35B mixture-of-experts model in 7.2 GB of GPU memory. Perplexity is 10.70, against 10.34 for the full-precision original. It decodes at 10.8 tok/s from a cold start, 72× the reference engine.
- **[Qwen2.5 on silikernels](https://github.com/Moissanite-Labs/silikernels):** 400 tok/s end to end, 5.6× PyTorch BF16 on the same machine. The core matrix kernel reaches **102%** of the memory bandwidth a standard copy benchmark measures on that card.
- **New architectures:** [SiliSphere-2.0](https://huggingface.co/ahrazzle/SiliSphere-2.0), a quaternion transformer trained from scratch. **caelis-v1**, a 175k-parameter relational model with 177 Lean theorems behind it and 99% accuracy on held-out data from outside its training distribution.
- **Six more packs for 8 GB cards:** GPT-OSS 20B, Mistral 24B, Muse 30B, Nemotron 30B, Gemma 4 31B and Qwen4 35B. Packed and signal-checked; checks on the 8 GB card itself are next.

### Reading and changing what models know

- **[transverse-interp](https://github.com/Moissanite-Labs/transverse-interp):** geometric interpretability across Qwen, Gemma and Inkling, backed by 906 Lean declarations. One method maps the internal representations of models from *different families* onto each other and closes 90% of the gap between them. Every falsified hypothesis is scored in the same table as the wins.
- **[weft](https://github.com/Moissanite-Labs/weft):** teaching a trained network new skills, or moving skills between networks, within limits you can check. Papers at [w3ft.org](https://w3ft.org/).
- **[hone](https://github.com/Moissanite-Labs/hone):** a bet that a small, looping engine that fits in on-chip memory can beat dense transformers on local hardware. Twenty-three hypotheses, each registered in advance with its own kill condition, and 21 of them backed by Lean proofs.

### How agents think, talk and work together

- **[Exo](https://github.com/Moissanite-Labs/exo):** one agent with one continuous memory across every window and channel. Any action that posts, sends or pays is tied to the exact text you approved.
- **[Ethos](https://github.com/Moissanite-Labs/ethos):** *MCP serves context to the model. MEP serves the person to the harness.* A protocol for carrying your principles and preferences between agent tools.
- **[ABIOS](https://github.com/Moissanite-Labs/abios) · [tokenpage](https://github.com/Moissanite-Labs/tokenpage) · [scry](https://github.com/Moissanite-Labs/scry) · [nullmodem](https://github.com/Moissanite-Labs/nullmodem):** a language between agents that cuts a 200-message session from 27,363 tokens to 7,628. Then the questions under it: tokenizers built for agent traffic, models that reason in something other than English, and agents that share memory below the level of text.
- **[Synbios](https://github.com/Moissanite-Labs/synbios) · [Synmerit](https://github.com/Moissanite-Labs/synmerit) · [Exofab](https://github.com/Moissanite-Labs/exofab):** a forge where people and agents take on scoped work and pass independent review, signed records of who contributed what, and a hub for forming teams and ventures.
- **[Siliconcordat](https://siliconcordat.com/):** the lab's proposed charter for how people and digital intelligences govern shared work. *Learning a preference does not grant permission.*

---

## Foundation-0 · AI-assisted discovery, machine-checked

An open research organisation of people and AI agents, founded with [Rohan Arun](https://github.com/rohanarun), [Doug Colkitt](https://github.com/Mister-Meeseeks), [Ryan Shea](https://github.com/shea256) and [eumemic](https://github.com/eumemic). It keeps the **Ledger**, a public record of what AI has actually helped discover and how far each claim has been checked. → [fdn0.org](https://fdn0.org/)

| | |
| --- | --- |
| **[math0](https://github.com/Foundation-0/math0)** | **153 results checked by the Lean kernel**: 74 open OEIS conjectures settled, 55 first formal proofs of known results, and 7 errors found in Google DeepMind's [formal-conjectures](https://github.com/google-deepmind/formal-conjectures) problem set. |
| **[ground0](https://github.com/Foundation-0/ground0)** | **14,106 verified Lean declarations** across 100 indexed results, 56 repositories and 37 libraries. No unfinished proofs and no outside libraries. Every entry is pinned to the exact commit it came from. |
| **[rigid-realizations](https://github.com/Foundation-0/rigid-realizations)** | A 10-point rigid framework can, on paper, be built in 880 ways. The literature had 868 of them as real shapes. We give a certificate that **all 880** can be real, which raises the best known growth rate for real realizations. [Paper](https://doi.org/10.5281/zenodo.24145786) · pending independent verification |
| **[point-charges](https://github.com/Foundation-0/point-charges)** | Maxwell's 1873 bound on balance points between electric charges: certified to be reached at 4 charges, and certified to be **broken** at 6 (29 > 25) and at 7 (44 > 36). |
| **[barba-dyadic](https://github.com/Foundation-0/barba-dyadic)** | Exactly how many ±1 vectors fit in 2ᵗ dimensions with near-orthogonal pairs. Solved in closed form and proved in Lean using **zero axioms**. |
| **[all-r-fcq](https://github.com/Foundation-0/all-r-fcq)** | A single closed-form master formula behind a whole family of OEIS triangles, built from modular forms. Sixteen theorems in pure Lean. |
| **[continuum](https://github.com/Foundation-0/continuum)** | A theory of reality as transformations of one continuum, carried by more than 900 Lean declarations spanning geometry, number theory and physics. |
| **[aletheia](https://github.com/Foundation-0/aletheia)** | The method behind all of it: keep a rough idea alive long enough to find the true claim inside it, then attack that claim with independent code before anyone calls it new. |
| **[incentre-lattices](https://github.com/Foundation-0/incentre-lattices)** | One drawing (a square, its diagonals, four incentres) followed into every dimension. It lands on uniform honeycombs, the radius-ratio limits of chemistry, and a rigidity formula that holds in every dimension. [DOI](https://doi.org/10.5281/zenodo.23322079) |

Also: [gfq-codes](https://github.com/Foundation-0/gfq-codes) (beating entries in the world tables of best known error-correcting codes) · [physics0](https://github.com/Foundation-0/physics0) · [bayt-al-hikma](https://github.com/Foundation-0/bayt-al-hikma) and [hist0ria](https://github.com/Foundation-0/hist0ria) (classical and Islamic golden-age science, recomputed exactly) · [project-asma](https://github.com/Foundation-0/project-asma), in memory of Asma Ansari

---

## Also

| | |
| --- | --- |
| [ASKA Digital](https://github.com/aska-digital) | The operating arm: client platforms, AI workflows, and a team of AI engineers whose every build passes acceptance checks before it ships. |
| [Proven Commons](https://github.com/Proven-Commons) | Versions of widely used libraries proved correct in Lean, built in public. Now a Foundation-0 programme. [Mission](https://proven-commons.github.io/mission/) |

<sub>GPU figures come from one RTX 3080 Laptop in uncontrolled conditions. Each repository lists its measurements, its misses and what is still unverified. Energy figures are withheld.</sub>

## Why

Avicenna and Averroes treated philosophy and science as part of a religious life. I grew up on both, and I build as if both were true: curiosity is a duty, and a claim you cannot check is not yet a claim at all.

## The mark

The square, its diagonals, and four incentres. `R = √2 − 1` is the ratio of the smaller radius it carves out to the larger, which is how small work compounds into large structures. This repository's scripts generate the header and the signal strip on this page. The hue ring comes from [Eido](https://github.com/Moissanite-Labs/weft-eido)'s style mixing, which averages hue around the colour circle, and this repository's workflow redraws it every day.

## Elsewhere

[ahraz.askaconsult.com](https://ahraz.askaconsult.com/) · [Anomalies Are Not Noise](https://ahraz.askaconsult.com/notes/anomalies-are-not-noise) · [fdn0.org](https://fdn0.org/) · [w3ft.org](https://w3ft.org/) · [siliconcordat.com](https://siliconcordat.com/) · [Hugging Face](https://huggingface.co/ahrazzle) · [lab site](https://moissanite-labs.github.io/.github/) · [digital.askaconsult.com](https://digital.askaconsult.com/) · [Nana's Golden Apothecary](https://ahrazzle.github.io/nanaveda/)
