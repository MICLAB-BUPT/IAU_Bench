<div align="center">

<h1>IAU-Bench: A New Benchmark Towards Fine-Grained Industrial Anomaly Understanding with Multimodal Large Language Models</h1>

<!-- TODO: replace "#" with the arXiv / AAAI proceedings / HuggingFace links once they are public -->
<a href="#"><img src="https://img.shields.io/badge/AAAI-2027-1f6feb" alt="AAAI 2027"></a>
<a href="#"><img src="https://img.shields.io/badge/Paper-coming%20soon-b31b1b" alt="Paper"></a>
<a href="#"><img src="https://img.shields.io/badge/Dataset-IAU--Bench-f2a900" alt="Dataset"></a>
<a href="#"><img src="https://img.shields.io/badge/Model-Anomaly--IAU--8B-8a2be2" alt="Model"></a>

<!-- TODO: add homepage links to the author names if available -->
Dongqing Liu<sup>1,2,3</sup>, Mengshi Qi<sup>1,2,3,✉</sup>

<sup>1</sup>State Key Laboratory of Networking and Switching Technology<br>
<sup>2</sup>Beijing Key Laboratory of Internet of Things and Intelligent Computing<br>
<sup>3</sup>Beijing University of Posts and Telecommunications, Beijing, China

<sup>✉</sup>Corresponding author

</div>

<p align="center">
  <img src="assets/figure2_iau_bench_examples.png" width="95%" alt="IAU-Bench examples">
</p>

Industrial inspection needs more than a yes/no anomaly decision. A useful inspection model should tell **what** is abnormal, **where** the evidence appears, and **how** the defect affects the inspected product. **IAU-Bench** turns public industrial anomaly datasets into reference-guided reasoning questions: every example pairs a **normal reference image** with a **query image** and asks a four-option question about anomaly evidence, object context, or defect implications, together with a **four-stage inspection trace**. The same data is used for both training and evaluation, so supervision and automatic scoring share one answer space.

On top of IAU-Bench we build **Anomaly-IAU-8B**, post-trained from Qwen3-VL-8B with trace-to-answer SFT and rule-based GRPO. It reaches **90.2 / 67.2** Acc. / BERTScore-F1 on IAU-Bench and **84.20** average accuracy on the external MMAD benchmark.

## 📰 News

<!-- TODO: fill in the real dates -->
- **[2026/12]** 🔥 IAU-Bench is accepted by **AAAI 2027**!
- **[Coming soon]** Release of the IAU-Bench dataset, evaluation code, and Anomaly-IAU-8B weights.

## 📊 IAU-Bench

**Overview.** IAU-Bench contains **91,308** multiple-choice questions built from **28,688** sampled industrial images, covering **111** object categories and **362** defect categories. Each item provides a normal reference, a query image, a question, four options, the ground-truth answer, and a four-stage reasoning trace (reference/query understanding → cross-image evidence localization → task-specific judgment → option verification). The splits are query-disjoint: **73,152 / 9,019 / 9,137** questions for train / val / test.

<p align="center">
  <img src="assets/figure1_iau_bench_construction.png" width="95%" alt="IAU-Bench construction pipeline">
</p>

**Data sources.** Real-IAD, PD-REAL, Manta, MIAD, CableInspect, IMDD-1M, BSData, and 3CAD. Items linked to official MMAD images are removed, so MMAD stays a clean external benchmark.

| Source | Images | Questions | Objects | Defects |
|:--|--:|--:|--:|--:|
| Real-IAD | 20,831 | 75,107 | 30 | 9 |
| PD-REAL | 679 | 4,516 | 15 | 11 |
| Manta | 3,010 | 4,095 | 38 | 42 |
| MIAD | 1,487 | 1,878 | 6 | 9 |
| CableInspect | 1,288 | 1,727 | 3 | 7 |
| IMDD-1M | 784 | 2,335 | 10 | 258 |
| BSData | 406 | 933 | 1 | 1 |
| 3CAD | 203 | 717 | 8 | 25 |
| **Total** | **28,688** | **91,308** | **111** | **362** |

**Nine task types.**

| Group | Tasks |
|:--|:--|
| Anomaly side | Anomaly Discrimination (AD), Defect Classification (DC), Defect Description (DD), Defect Localization (DL), Defect Analysis (DA) |
| Object side | Object Category (OC), Object Detail (OD), Object Structure (OS), Object Analysis (OA) |

Following MMAD's grouping, results report OC as *Object Classification* and pool OA, OD, and OS into *Object Analysis*.

<p align="center">
  <img src="assets/figure3_mmad_vs_iau_bench.png" width="95%" alt="MMAD-style QA vs. IAU-Bench">
</p>

**Comparison with existing resources.**

| Dataset | Obj. / Def. | Img. / Ques. (K) | Tokens (M) / per Q | Output / Trace |
|:--|:--:|:--:|:--:|:--:|
| MMAD | 38 / 244 | 8.4 / 39.7 | 0.58 / 14.6 | MCQ / No |
| Anomaly-Instruct-125K | 463 / – | 125.0 / 125.0 | 10.0 / 80 | Open / Short |
| MMR-AD | 188 / 395 | 127.1 / 127.1 | 26.0 / 204.5 | Det.-Loc. / Detail |
| **IAU-Bench** | 111 / 362 | 28.7 / 91.3 | **37.2 / 407.8** | **MCQ / Detail** |

## 🏆 Results

**Evaluation setup.** A model receives the normal reference, the query image, the question, and four options, and must output a parseable final answer. Accuracy is the primary metric; for models that generate rationales we also report BERTScore-F1 averaged over the four trace stages.

### IAU-Bench (test split, Acc. / BERTScore-F1)

| Model | AD | DC | DL | DD | DA | Obj. Cls. | Obj. Ana. | **Avg.** |
|:--|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Qwen2.5-VL-7B | 67.6/29.1 | 45.1/25.5 | 60.0/29.3 | 54.0/26.5 | 43.2/24.2 | 79.6/24.6 | 88.2/31.0 | 64.6/27.9 |
| Qwen3-VL-8B | 76.3/29.7 | 54.7/28.9 | 72.6/31.3 | 66.3/29.7 | 47.2/27.0 | 76.6/28.2 | 87.8/29.5 | 70.9/29.3 |
| InternVL3-8B | 70.0/28.2 | 46.6/25.5 | 56.4/27.8 | 52.5/25.7 | 50.9/23.6 | 69.4/24.0 | 87.4/27.9 | 64.7/26.6 |
| InternVL3.5-8B | 65.5/26.8 | 38.0/24.2 | 57.5/25.3 | 56.8/24.8 | 46.5/22.0 | 58.7/23.4 | 87.3/28.2 | 61.1/25.5 |
| LLaVA-Llama3-8B | 53.0/22.5 | 34.5/20.3 | 34.8/26.3 | 38.3/20.5 | 55.8/19.7 | 53.4/17.2 | 76.7/25.5 | 52.2/22.4 |
| **Anomaly-IAU-8B (ours)** | **83.3/66.0** | **95.4/68.7** | **78.7/68.4** | **96.1/69.4** | **88.6/63.4** | **99.0/66.9** | **95.5/67.8** | **90.2/67.2** |

<p align="center">
  <img src="assets/figure4_taskwise_gain_qwen3vl8b.png" width="70%" alt="Task-wise gains over Qwen3-VL-8B">
</p>

### MMAD (1-shot, grouped protocol, accuracy %)

| Model | Scale | AD | DC | DL | DD | DA | Obj. Cls. | Obj. Ana. | **Avg.** |
|:--|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Human (expert) | – | 95.24 | 75.00 | 92.31 | 83.33 | 94.20 | 86.11 | 80.37 | 86.65 |
| GPT-4o | – | 68.63 | 65.80 | 55.62 | 73.21 | 83.41 | 94.98 | 82.80 | 74.92 |
| Qwen3-VL | 8B | 68.71 | 63.27 | 61.01 | 68.18 | 79.99 | 92.27 | 83.96 | 73.91 |
| EMIT | 8B | 73.87 | **80.85** | 76.39 | 83.00 | 85.92 | 90.26 | 83.37 | 81.95 |
| AD-Copilot | 7B | 73.95 | 74.29 | 76.40 | 84.92 | 86.93 | 91.86 | 87.67 | 82.29 |
| **Anomaly-IAU (ours)** | 8B | **79.54** | 74.03 | **76.66** | **86.02** | **88.74** | 95.09 | **89.35** | **84.20** |

See the paper for the full comparison with more general and anomaly-specialized MLLMs.

### Ablation on IAU-Bench

| Setting | Acc. | BERTScore-F1 |
|:--|:--:|:--:|
| w/o reasoning data | 82.4 | 45.3 |
| w/o CoT cold-start | 78.2 | 42.1 |
| w/o reinforcement learning | 84.3 | 60.0 |
| w/o contrastive sampling | 86.0 | 63.5 |
| **Anomaly-IAU-8B** | **90.2** | **67.2** |

## 🚀 Run Your Own Evaluation

> Code, data, and weights are being cleaned up and will be released here soon. The commands below show the planned usage.

<!-- TODO: replace the placeholders below with the released paths, HF repo ids, and script names -->

### Benchmark

```python
# NOTE: pip install datasets
from datasets import load_dataset

iau_bench = load_dataset("MICLAB-BUPT/IAU-Bench")  # TODO: final HuggingFace id
print(iau_bench)
```

Each item contains:

| Field | Description |
|:--|:--|
| `reference_image` | normal reference image |
| `query_image` | image to inspect |
| `task` | one of AD / DC / DD / DL / DA / OC / OD / OS / OA |
| `question`, `options` | the question and four candidate answers |
| `answer` | ground-truth option |
| `trace` | four-stage inspection trace |

### Installation

```bash
conda create -n iau python=3.11 -y
conda activate iau

git clone https://github.com/MICLAB-BUPT/IAU_Bench.git
cd IAU_Bench
pip install -r requirements.txt   # torch 2.9, vLLM 0.12, PEFT 0.18, flash-attn 2.8
```

### Evaluation

```bash
# TODO: final script name and arguments
python eval/run_vllm_eval.py --model <path-or-hf-id> --split test
```

### Training

```bash
# Stage 1: trace-to-answer SFT (LoRA on Qwen3-VL-8B-Instruct)
bash scripts/train_sft.sh     # TODO

# Stage 2: rule-based GRPO with VeRL
bash scripts/train_grpo.sh    # TODO
```

## 🙏 Acknowledgement

Our SFT code is built upon [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL), GRPO training upon [VeRL](https://github.com/volcengine/verl), and inference upon [vLLM](https://github.com/vllm-project/vllm). IAU-Bench is constructed from [Real-IAD](https://realiad4ad.github.io/Real-IAD/), PD-REAL, Manta, MIAD, CableInspect, IMDD-1M, BSData, and 3CAD, and evaluated together with [MMAD](https://github.com/jam-cc/MMAD). We thank all the authors for releasing their excellent work.

This work is partly supported by the National Natural Science Foundation of China (Grant 62572072) and the Beijing Natural Science Foundation (Grant L243027).

## 📝 Citation

If you find our benchmark and code useful in your research, please consider giving us a star ⭐ and citing our work 📝:

```bibtex
@inproceedings{liu2027iaubench,
  title     = {IAU-Bench: A New Benchmark Towards Fine-Grained Industrial Anomaly Understanding with Multimodal Large Language Models},
  author    = {Liu, Dongqing and Qi, Mengshi},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
