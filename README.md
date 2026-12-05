# 4CT — Four Color Theorem / 四色定理

A static, educational website explaining a proposed proof of the **Four Color Theorem** through Kempe chains and degree-5 vertex analysis.

这是一个静态教学网站，通过 Kempe 链和五度顶点分析，介绍四色定理的一种拟议证明。

> The project currently presents 14 chapters and full English/Japanese/Chinese paper-style versions. Its computational assumptions should be considered carefully: the `Product Bound`, `SO1`, and `SO2` are described and tested in the paper, but some still require formal proof.

> 本项目目前包含 14 个章节，以及英文、日文、中文的论文全文版本。相关计算性假设需要审慎看待：论文中描述并测试了 `Product Bound`、`SO1` 和 `SO2`，其中部分内容仍需形式化证明。

## About / 项目简介

The Four Color Theorem states that every planar graph can be colored with at most four colors so that adjacent vertices have different colors.

**四色定理**指出：任意平面图都可以使用不超过四���颜色进行正常着色，即相邻顶点的颜色必须互不相同。

This repository provides:

本仓库提供：

- A 14-chapter step-by-step educational explanation（分为 14 章的循序渐进教学说明）
- An English original paper（英文论文）
- A Japanese original paper（日文论文）
- Chinese translations of the chapters and paper（章节及论文的中文翻译）
- Shared HTML/CSS pages using MathJax for mathematical notation（使用共享 HTML/CSS 页面及 MathJax 渲染数学公式）

## Reading / 阅读入口

Open [`index.html`](index.html) for the Japanese main index, or [`zh/index.html`](zh/index.html) for the Chinese index.

打开 [`index.html`](index.html) 阅读日文主目录，打开 [`zh/index.html`](zh/index.html) 阅读中文目录。

### Chapter outline / 章节概览

| Part / 部分 | Chapters / 章节 | Topics / 内容 |
|---|---:|---|
| I. Foundations / 基础概念 | 1–4 | Graph theory, graph coloring, Kempe chains, degree-5 setup / 图论、图染色、Kempe 链、五度顶点设定 |
| II. Algebraic foundations / 代数基础 | 5–7 | Cycle-rank identities, boundary connectivity, Jordan separation / 圈秩恒等式、边界连通性、若尔当分离 |
| III. B4 analysis / B4 分析 | 8–12 | Product bound, consequences, B4 structure, conservation, no-B4 recursion / 乘积上界及推论、B4 结构、守恒律、B4 不可递归 |
| IV. Completing the proof / 完成证明 | 13–14 | Kempe-chain game and the Four Color Theorem / Kempe 链博弈与四色定理 |

### Full papers / 完整论文

- [English paper / 英文论文](four_color_theorem_paper.html)
- [Japanese paper / 日文论文](four_color_theorem_paper_ja.html)
- [Chinese paper / 中文论文](zh/four_color_theorem_paper.html)

## Project structure / 项目结构

```text
.
├── index.html                         # Japanese educational index / 日文教学目录
├── style.css                          # Shared Japanese/English page styles / 日英共享样式
├── 01_graph_basics.html               # Chapter 1 / 第 1 章
├── 02_coloring.html                   # Chapter 2 / 第 2 章
├── ...
├── 14_four_color.html                 # Chapter 14 / 第 14 章
├── four_color_theorem_paper.html      # English paper / 英文论文
├── four_color_theorem_paper_ja.html   # Japanese paper / 日文论文
└── zh/
    ├── index.html                     # Chinese educational index / 中文教学目录
    ├── style.css                      # Chinese page styles / 中文页面样式
    ├── 01_graph_basics.html           # Chinese chapter 1 / 中文第 1 章
    ├── ...
    ├── 14_four_color.html             # Chinese chapter 14 / 中文第 14 章
    ├── four_color_theorem_paper.html  # Chinese paper / 中文论文
    └── four_color_theorem_paper_ja.html
```

## Run locally / 本地运行

No build step is required. Serve the repository with any static HTTP server:

无需构建。使用任意静态 HTTP 服务器即可运行本仓库：

```bash
python3 -m http.server 8000
```

Then visit / 然后访问：

- Japanese / 日文：http://localhost:8000/
- Chinese / 中文：http://localhost:8000/zh/

MathJax is loaded from jsDelivr, so an internet connection is required to render formulas.

MathJax 从 jsDelivr 加载，因此渲染公式需要网络连接。

## Technologies / 技术栈

- HTML5
- CSS
- JavaScript
- [MathJax 3](https://www.mathjax.org/) for LaTeX-style mathematical notation / 用于渲染 LaTeX 风格的数学公式

## Proof status / 证明状态

The website describes an argument organized around several layers:

本网站将论证分为多个层次：

1. **Unconditional results:** cycle-rank identities, boundary connectivity, Jordan separation, and the conservation law.（无条件成立的结果：圈秩恒等式、边界连通性、若尔当分离引理和守恒律。）
2. **Product Bound:** a central computational assertion about complementary Kempe pair component counts.（乘积上界：关于互补 Kempe 色对连通分量数的核心计算性断言。）
3. **Supplementary observations:** `SO1` and `SO2`, used to bound the Kempe exchange strategy.（补充观察：使用 `SO1` 和 `SO2` 限定 Kempe 交换策略。）
4. **Main result:** the proposed degree-5 handling and an induction-based proof of the theorem.（主要结果：所提出的五度顶点处理方法，以及基于归纳法的定理证明。）

The paper explicitly records that the `Product Bound` has been exhaustively tested on graphs with 8–20 vertices but does not yet contain a formal proof. Readers should therefore treat this repository as an educational and experimental presentation rather than an established replacement for the standard peer-reviewed proof.

论文明确指出，`Product Bound` 已在 8 至 20 个顶点的图上进行穷举测试，但尚未给出形式化证明。因此，读者应将本仓库视为一种教学与实验性的展示，而不是标准同行评审证明的既成替代方案。

## Fork information / Fork 信息

This repository is a fork of [aniimura/4CT](https://github.com/aniimura/4CT).

本仓库 Fork 自 [aniimura/4CT](https://github.com/aniimura/4CT)。

## License / 许可证

No license is currently specified in this repository. All rights remain with the respective content authors unless a license is added.

本仓库目前未指定许可证。除非后续添加许可证，否则相关内容的权利仍归其原作者所有。
