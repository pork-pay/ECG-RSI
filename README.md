<div align="center">

<p><img src="assets/readme-zju.svg" height="38" align="middle" alt="Zhejiang University"> &nbsp;&nbsp; <img src="assets/readme-ant.svg" height="38" align="middle" alt="Ant Group"> &nbsp;&nbsp; <img src="assets/readme-shanghai-ai.svg" height="38" align="middle" alt="Shanghai AI Lab"> &nbsp;&nbsp; <img src="assets/readme-sjtu.svg" height="38" align="middle" alt="SJTU"></p>

<h1><img src="assets/ecg-rsi-mark.svg" height="28" align="middle" alt=""> ECG-RSI: Recursive Self-Improvement through<br>Targeted Electrocardiogram Waveform Evolution</h1>

<p>Xiaoliang Wang, Zhuo Chen, Chuanyang Zheng, Jiangwei Lao, Quanbin Wang, Honglin Lin, Jiajia Liu, Zhihong Lu, Hao Jin, Jian Wang, Jinjie Gu, Lijun Wu</p>

<p><strong>Correspondence:</strong> Lijun Wu · <a href="mailto:wlj554215@antgroup.com">wlj554215@antgroup.com</a></p>

<p><strong>ECG-RSI improves ECG reasoning by verifying edited waveforms and targeting the concepts a model gets wrong.</strong></p>

[![Paper](https://img.shields.io/badge/Paper-PDF-b31b1b.svg)](https://arxiv.org/pdf/2610.17718)
[![Website](https://img.shields.io/badge/Website-ECG--RSI-625087.svg)](https://pork-pay.github.io/ECG-RSI/)
[![GitHub stars](https://img.shields.io/github/stars/pork-pay/ECG-RSI?style=social)](https://github.com/pork-pay/ECG-RSI/stargazers)
[![Code status](https://img.shields.io/badge/Code-Being%20prepared-6C757D.svg)](#release-plan)

<p>
  <a href="#waveform-generation-demo"><img src="assets/icons/clapper.svg" width="16" height="16" align="middle" alt=""> <b>Demo</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works"><img src="assets/icons/building_construction.svg" width="16" height="16" align="middle" alt=""> <b>Method</b></a> &nbsp;·&nbsp;
  <a href="#results"><img src="assets/icons/bar_chart.svg" width="16" height="16" align="middle" alt=""> <b>Results</b></a> &nbsp;·&nbsp;
  <a href="#release-plan"><img src="assets/icons/open_file_folder.svg" width="16" height="16" align="middle" alt=""> <b>Release plan</b></a>
</p>

</div>

<span id="waveform-generation-demo"></span>

## <img src="assets/icons/clapper.svg" width="20" height="20" align="middle" alt=""> Waveform generation demo

This ECG-RSI Studio recording shows waveform generation, independent review, operator refinement, and blind reading from the ECG image alone.

<p align="center">
  <img src="assets/waveform-rsi-demo.gif" width="100%" alt="Looping ECG-RSI Studio demo showing waveform generation, independent review, operator refinement, and image-only blind reading.">
</p>

<span id="how-it-works"></span>

## <img src="assets/icons/building_construction.svg" width="20" height="20" align="middle" alt=""> How ECG-RSI works

1. <img src="assets/icons/test_tube.svg" width="16" height="16" align="middle" alt=""> **Generate and verify examples.** Edit source ECGs and remeasure them to check the target change. Verify that each answer follows from the edited signal. Failed checks guide generator repair.
2. <img src="assets/icons/dart.svg" width="16" height="16" align="middle" alt=""> **Train on learner weaknesses.** Use development errors to propose training recipes. Train competing candidates from the same parent model.
3. <img src="assets/icons/ballot_box_with_check.svg" width="16" height="16" align="middle" alt=""> **Select the next learner.** Compare candidates on a separate development set and carry the selected model into the next round.

<img src="assets/icons/microscope.svg" width="16" height="16" align="middle" alt=""> **Independent evaluation.** Held-out ECG benchmarks measure how well the selected models generalize.

<details>
<summary><img src="assets/icons/film_strip.svg" width="16" height="16" align="middle" alt=""> Animated method walkthrough</summary>

<p align="center">
  <a href="https://pork-pay.github.io/ECG-RSI/#ecg-demo"><img src="assets/ecg-evolution.gif" width="100%" alt="Schematic walkthrough of waveform construction, learner feedback, candidate selection, and independent evaluation."></a>
</p>

</details>

[Open the interactive walkthrough →](https://pork-pay.github.io/ECG-RSI/#ecg-demo)

<span id="results"></span>

## <img src="assets/icons/bar_chart.svg" width="20" height="20" align="middle" alt=""> Results

**Qwen3.5-35B-A3B · main results on seven external benchmarks · three rounds.**
Accuracy and multi-label F1 are reported on a 0–100 scale.

| Benchmark | Metric | Base (R0) | ECG-RSI (R3) |
|:--|:--|--:|--:|
| MMMU-ECG (ECGBench) | Accuracy | 42.00 | **57.50** |
| CSN | Accuracy | 30.91 | **67.23** |
| G12EC | Accuracy | 41.36 | **66.24** |
| ECG-QA (PTB-XL) | Exact-match accuracy | 23.99 | **33.18** |
| PTB-XL | F1 | 29.50 | **38.30** |
| CPSC2018 | F1 | 13.10 | **22.80** |
| CODE-15% | F1 | 30.20 | **41.00** |
| **QA mean (4 benchmarks)** | Accuracy | **34.57** | **56.04** |
| **Classification mean (3 datasets)** | F1 | **24.27** | **34.03** |

The two means give equal weight to each benchmark within the corresponding task group. CSN denotes Chapman–Shaoxing–Ningbo; G12EC denotes the Georgia 12-Lead ECG Challenge Database.

[Full results and comparisons →](https://pork-pay.github.io/ECG-RSI/#findings)

<span id="release-plan"></span>

## <img src="assets/icons/open_file_folder.svg" width="20" height="20" align="middle" alt=""> Release plan

| Item | Status |
|:--|:--|
| Paper (PDF) | ✅ [Available](https://arxiv.org/pdf/2610.17718) |
| Project page & interactive demo | ✅ [Available](https://pork-pay.github.io/ECG-RSI/) |
| arXiv | ✅ [2610.17718](https://arxiv.org/abs/2610.17718) |
| Discovered programs | ⏳ Being prepared |
| Full codebase | ⏳ Being prepared |
| Reproduction scripts | ⏳ Being prepared |

Related project: [MedEvo](https://pork-pay.github.io/MedEvo/)

[Icon credits](assets/icons/README.md)

<details>
<summary><img src="assets/icons/page_facing_up.svg" width="16" height="16" align="middle" alt=""> Citation</summary>

```bibtex
@misc{wang2026ecgrsi,
  title = {{ECG-RSI}: Recursive Self-Improvement through Targeted Electrocardiogram Waveform Evolution},
  author = {Wang, Xiaoliang and Chen, Zhuo and Zheng, Chuanyang and Lao, Jiangwei and Wang, Quanbin and Lin, Honglin and Liu, Jiajia and Lu, Zhihong and Jin, Hao and Wang, Jian and Gu, Jinjie and Wu, Lijun},
  year = {2026},
  eprint = {2610.17718},
  archivePrefix = {arXiv},
  primaryClass = {cs.AI},
  doi = {10.48550/arXiv.2610.17718},
  url = {https://arxiv.org/abs/2610.17718}
}
```

</details>

