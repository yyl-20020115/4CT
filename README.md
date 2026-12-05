# 4CT — Four Color Theorem

A static, educational website explaining a proposed proof of the **Four Color Theorem** through Kempe chains and degree-5 vertex analysis.

> The project currently presents 14 chapters and full English/Japanese/Chinese paper-style versions. Its computational assumptions should be considered carefully: the `Product Bound`, `SO1`, and `SO2` are described and tested in the paper, but some still require formal proof.

## About

The Four Color Theorem states that every planar graph can be colored with at most four colors so that adjacent vertices have different colors.

This repository provides:

- A 14-chapter step-by-step educational explanation
- An English original paper
- A Japanese original paper
- Chinese translations of the chapters and paper
- Shared HTML/CSS pages using MathJax for mathematical notation

## Reading

Open [`index.html`](index.html) for the Japanese main index, or [`zh/index.html`](zh/index.html) for the Chinese index.

### Chapter outline

| Part | Chapters | Topics |
|---|---:|---|
| I. Foundations | 1–4 | Graph theory, graph coloring, Kempe chains, degree-5 setup |
| II. Algebraic foundations | 5–7 | Cycle-rank identities, boundary connectivity, Jordan separation |
| III. B4 analysis | 8–12 | Product bound, consequences, B4 structure, conservation, no-B4 recursion |
| IV. Completing the proof | 13–14 | Kempe-chain game and the Four Color Theorem |

### Full papers

- [English paper](four_color_theorem_paper.html)
- [Japanese paper](four_color_theorem_paper_ja.html)
- [Chinese paper](zh/four_color_theorem_paper.html)

## Project structure

```text
.
├── index.html                         # Japanese educational index
├── style.css                          # Shared Japanese/English page styles
├── 01_graph_basics.html               # Chapter 1
├── 02_coloring.html                   # Chapter 2
├── ...
├── 14_four_color.html                 # Chapter 14
├── four_color_theorem_paper.html      # English paper
├── four_color_theorem_paper_ja.html   # Japanese paper
└── zh/
    ├── index.html                     # Chinese educational index
    ├── style.css                      # Chinese page styles
    ├── 01_graph_basics.html           # Chinese chapter 1
    ├── ...
    ├── 14_four_color.html             # Chinese chapter 14
    ├── four_color_theorem_paper.html  # Chinese paper
    └── four_color_theorem_paper_ja.html
```

## Run locally

No build step is required. Serve the repository with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then visit:

- Japanese: http://localhost:8000/
- Chinese: http://localhost:8000/zh/

MathJax is loaded from jsDelivr, so an internet connection is required to render formulas.

## Technologies

- HTML5
- CSS
- JavaScript
- [MathJax 3](https://www.mathjax.org/) for LaTeX-style mathematical notation

## Proof status

The website describes an argument organized around several layers:

1. **Unconditional results:** cycle-rank identities, boundary connectivity, Jordan separation, and the conservation law.
2. **Product Bound:** a central computational assertion about complementary Kempe pair component counts.
3. **Supplementary observations:** `SO1` and `SO2`, used to bound the Kempe exchange strategy.
4. **Main result:** the proposed degree-5 handling and an induction-based proof of the theorem.

The paper explicitly records that the Product Bound has been exhaustively tested on graphs with 8–20 vertices but does not yet contain a formal proof. Readers should therefore treat this repository as an educational and experimental presentation rather than an established replacement for the standard peer-reviewed proof.

## Fork information

This repository is a fork of [aniimura/4CT](https://github.com/aniimura/4CT).

## License

No license is currently specified in this repository. All rights remain with the respective content authors unless a license is added.
