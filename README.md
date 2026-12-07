<div align="center">

<p><img src="assets/readme-zju.svg" height="38" align="middle" alt="Zhejiang University"> &nbsp;&nbsp; <img src="assets/readme-ant.svg" height="38" align="middle" alt="Ant Group"> &nbsp;&nbsp; <img src="assets/readme-shanghai-ai.svg" height="38" align="middle" alt="Shanghai AI Lab"> &nbsp;&nbsp; <img src="assets/readme-sjtu.svg" height="38" align="middle" alt="SJTU"></p>

<h1><img src="assets/ecg-rsi-mark.svg" height="28" align="middle" alt=""> ECG-RSI: Recursive Self-Improvement through<br>Targeted Electrocardiogram Waveform Evolution</h1>

<p>Xiaoliang Wang, Zhuo Chen, Chuanyang Zheng, Jiangwei Lao, Quanbin Wang, Honglin Lin, Jiajia Liu, Zhihong Lu, Hao Jin, Jian Wang, Jinjie Gu, Lijun Wu</p>

<p><strong>Correspondence:</strong> Lijun Wu · <a href="mailto:wlj554215@antgroup.com">wlj554215@antgroup.com</a></p>

[![Paper](https://img.shields.io/badge/Paper-PDF-b31b1b.svg)](https://arxiv.org/pdf/2610.17718)
[![Website](https://img.shields.io/badge/Website-ECG--RSI-625087.svg)](https://pork-pay.github.io/ECG-RSI/)
[![Demo](https://img.shields.io/badge/Demo-Watch-625087.svg)](#waveform-generation-demo)
[![GitHub stars](https://img.shields.io/github/stars/pork-pay/ECG-RSI?style=social)](https://github.com/pork-pay/ECG-RSI/stargazers)
[![Benchmarks](https://img.shields.io/badge/Benchmarks-7-267F70.svg)](#results)
[![Code status](https://img.shields.io/badge/Code-Being%20prepared-6C757D.svg)](#release-plan)

</div>

<p align="center">
  <a href="https://pork-pay.github.io/ECG-RSI/#evolution"><img src="assets/ecg-evolution.gif" width="100%" alt="ECG-RSI: measure PR, preserve R–R and QRS, and evolve waveform-grounded supervision — schematic"></a>
</p>

<p align="center">
  <strong>Advancing ECG reasoning through waveform-grounded self-improvement.</strong><br>
  <a href="https://pork-pay.github.io/ECG-RSI/#evolution">Explore the interactive walkthrough →</a>
</p>

## Waveform generation demo

ECG-RSI Studio generates a target waveform, refines its generation operator using independent review, and sends the resulting ECG for blind reading from the image alone. The paper's model-evolution pipeline also includes targeted training.

<p align="center">
  <a href="https://pork-pay.github.io/ECG-RSI/#waveform-demo"><img src="assets/waveform-rsi-demo-preview.gif" width="100%" alt="Waveform generation demo preview: source ECG, reviewer feedback, operator refinement, and blind reading. Watch the full video on the project page."></a>
</p>

<details>
<summary><strong>Play the full demo on GitHub</strong> (76 seconds)</summary>

https://github.com/user-attachments/assets/b7270973-e00c-4535-ba01-3fee8daef2d8

</details>

[Watch on the project page](https://pork-pay.github.io/ECG-RSI/#waveform-demo) · [Download MP4](https://pork-pay.github.io/ECG-RSI/assets/waveform-rsi-demo-en.mp4) · English captions · 1080p

## Results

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

## Release plan

| Item | Status |
|:--|:--|
| Paper (PDF) | ✅ [Available](https://arxiv.org/pdf/2610.17718) |
| Project page & interactive demo | ✅ [Available](https://pork-pay.github.io/ECG-RSI/) |
| arXiv | ✅ [2610.17718](https://arxiv.org/abs/2610.17718) |
| Discovered programs | ⏳ Being prepared |
| Full codebase | ⏳ Being prepared |
| Reproduction scripts | ⏳ Being prepared |

Related project: [MedEvo](https://pork-pay.github.io/MedEvo/)

<details>
<summary>Citation</summary>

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

