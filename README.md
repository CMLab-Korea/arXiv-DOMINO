<h1><img src="https://cmlab-korea.github.io/DOMINO/domino-logo.png" width="32" alt="DOMINO logo"> DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing</h1>

**[Jeahun Sung](https://jeahun00.github.io/about/)**<sup>1,*</sup>, **[Seungho Choi](https://oh-gnues-iohc.github.io/)**<sup>1,*</sup>, **[Taekyung Kim](https://taekyungkim918.github.io/)**<sup>2,†</sup>, **[Jihyong Oh](https://cmlab-korea.github.io/)**<sup>1,†</sup>
<br>
<sup>1</sup> Chung-Ang University · <sup>2</sup> NAVER AI Lab
<br>
<sup>*</sup> Equal contribution · <sup>†</sup> Co-corresponding authors

[![Project Page](https://img.shields.io/badge/Project-Page-1E90FF)](https://cmlab-korea.github.io/DOMINO/)
[![arXiv](https://img.shields.io/badge/arXiv-2611.39488-b31b1b)](https://arxiv.org/abs/2611.39488)
[![Stars](https://img.shields.io/github/stars/CMLab-Korea/arXiv-DOMINO?style=social)](https://github.com/CMLab-Korea/arXiv-DOMINO/stargazers)

---

This is the official repository for **DOMINO**. The implementation is not yet public.

## News

- The [arXiv preprint](https://arxiv.org/abs/2611.39488) and [project page](https://cmlab-korea.github.io/DOMINO/) are available.

<details>
<summary><b>Abstract</b></summary>

DOMINO is a training-free agent for physically plausible multi-turn image editing. It uses a scene graph to plan both an edit and its physical consequences, such as updating a reflection after moving an object in front of a mirror. DOMINO-Bench evaluates these cause-and-effect relationships across successive edits in real-world scenes.

</details>

<details>
<summary><b>Method Overview</b></summary>

Weaver builds a scene graph. Forecaster plans the requested change and its physical consequences, and Sentinel reviews what should change or be preserved. Consequence-to-Region Attention then guides the frozen editor in the affected image regions.

</details>

---

## Code Release

**Code is coming soon.** Star or watch this repository to follow the release.

## Results

Visit the [project page](https://cmlab-korea.github.io/DOMINO/) to explore:

- **Interactive editing sequences** that follow the same scene across successive edits.
- **Region controls** that let you adjust where individual changes are applied.
- **DOMINO-Bench and qualitative comparisons** across physical scenarios.

---

## Citation

```bibtex
@misc{sung2026domino,
  title = {{DOMINO}: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing},
  author = {Sung, Jeahun and Choi, Seungho and Kim, Taekyung and Oh, Jihyong},
  year = {2026},
  eprint = {2611.39488},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  url = {https://arxiv.org/abs/2611.39488}
}
```

---

## Star History

<a href="https://www.star-history.com/?repos=CMLab-Korea%2FarXiv-DOMINO&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=CMLab-Korea/arXiv-DOMINO&amp;type=date&amp;theme=dark">
    <img alt="Star History chart for DOMINO" src="https://api.star-history.com/chart?repos=CMLab-Korea/arXiv-DOMINO&amp;type=date">
  </picture>
</a>
