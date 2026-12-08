# Yin Li

**Foundation model research · ML systems**

I study compute-efficient language models and build reliable training, inference,
and evaluation systems. AI & Computer Science undergraduate at the University of
Birmingham.

[Website](https://yinli-systems.github.io/Kevin-Li-2025.github.io/) · [Hugging Face](https://huggingface.co/epode-ai) · [Publications](#selected-publications) · [Upstream record](UPSTREAM.md)

## Selected research

| Project | Result |
|---|---|
| **[Epode](https://github.com/yinli-systems/epode)** | Sparse MoE language models designed and pretrained from scratch, from 0.5B to 15B parameters (Odyssey 15B in training). [Source](https://github.com/yinli-systems/epode) · [Hugging Face](https://huggingface.co/epode-ai). |
| **[Single-GPU Inference Lab](https://github.com/yinli-systems/single-gpu-inference-lab)** | Request-level prefill cost modelling and GPU serving optimization. [Technical report](https://github.com/yinli-systems/single-gpu-inference-lab/blob/main/docs/when-token-budgets-lie.md) · [Measured results](https://github.com/yinli-systems/single-gpu-inference-lab/tree/main/benchmarks/results). |
| **[L20 Pretraining Lab](https://github.com/yinli-systems/l20-pretraining-lab)** | 1.10B language model trained on 20B prediction tokens using one NVIDIA L20; 36-checkpoint matched evaluation. [Model card](https://github.com/yinli-systems/l20-pretraining-lab/blob/main/pretraining/MODEL_CARD.md). |
| **[L20-Edu-135M](https://github.com/yinli-systems/l20-edu-135m-pretrain)** | Auditable small-model pretraining, matched baselines and negative post-training findings. [Paper](https://arxiv.org/abs/2606.22189). |

[All public projects](PROJECTS.md)

## Open-source contributions

**Official release acknowledgment:** named in the [Apache DataFusion 55.0.0 release announcement](https://github.com/apache/datafusion-site/blob/ecfd190b9aecbe0523071c458ac0746aaf8f7e42/content/blog/2026-08-25-datafusion-55.0.0.md#L203-L208) (August 2026) for contributions to bounding external-sort spill-merge memory use ([PR #23066](https://github.com/apache/datafusion/pull/23066)).

| Project | Selected contribution |
|---|---|
| **vLLM** | Generate/derender logprob correctness: reported mismatches **215 → 0** over 1,632 positions; integer token IDs across Python/Rust. [#59518](https://github.com/vllm-project/vllm/pull/59518) · [#58181](https://github.com/vllm-project/vllm/pull/58181) |
| **PyTorch TorchTitan** | Vocabulary-sharded RL logprobs and entropy without full-vocabulary gathers, with gradient parity tests. [#4685](https://github.com/pytorch/torchtitan/pull/4685) |
| **Apache DataFusion** | Bounded spill merge; sliced-list component benchmark **184.46 → 0.823 µs** (not a whole-query speedup). [#23066](https://github.com/apache/datafusion/pull/23066) · [#25300](https://github.com/apache/datafusion/pull/25300) |
| **SWE-bench** | Skipped-test grading correction, adopted via [upstream commit a5ecda6](https://github.com/SWE-bench/SWE-bench/commit/a5ecda6640d13f89848a3dceaa08585431d258db); original [#598](https://github.com/SWE-bench/SWE-bench/pull/598) closed, not merged. |
| **Triton** | Cache integrity, autotuning and tensor-indexing correctness. [#10411](https://github.com/triton-lang/triton/pull/10411) · [#10413](https://github.com/triton-lang/triton/pull/10413) · [#10429](https://github.com/triton-lang/triton/pull/10429) |

[Full upstream record](UPSTREAM.md) — additional contributions, review work and open proposals.

## Selected publications

- **EPIC: Epitope–Paratope Interleaved Contact Learning for Antibody–Antigen Interface Prediction** — NeurIPS 2026 AI4DD Workshop, accepted; equal contribution. [Announcement](https://www.clickmab.com/en/news/epic-neurips-2026-ai4dd/).
- **Decomposing LLM Self-Correction: The Accuracy-Correction Paradox and Error Depth Hypothesis** — sole-author preprint. Introduces the Accuracy-Correction Paradox and Error Depth Hypothesis; extended to table reasoning in the [ACL 2026 SURGeLLM Workshop](https://aclanthology.org/2026.surgellm-1.19/). [arXiv](https://arxiv.org/abs/2601.00828).
- **L20-Edu-135M: An Auditable Single-GPU Study of Data-Efficient Small Language Modeling** — sole-author preprint. [arXiv](https://arxiv.org/abs/2606.22189).
- **When JSON Is Not Enough: Semantic Reliability of Schema-Constrained LLM Ordering Agents** — sole-author preprint; introduces OrderBench. [arXiv](https://arxiv.org/abs/2607.18261).
- **Transformer Beyond Semantics: Next-Generation Transformer Integrating Emotional Representations** — IEEE ACAI 2025, with Qingshi Wang; **Excellent Oral Presentation certificate**. [DOI](https://doi.org/10.1109/ACAI68217.2025.11406458).
- **Theoretical Analysis of Positional Encodings in Transformer Models: Impact on Expressiveness and Generalization** — sole-author preprint. [arXiv](https://arxiv.org/abs/2506.06398).

## Recognition

- **NVIDIA Nemotron Model Reasoning Challenge — Silver Medal**, 96/4,348 teams (top 2.21%). [Kaggle certificate](https://www.kaggle.com/certification/competitions/kevin250304/nvidia-nemotron-model-reasoning-challenge).
- **IEEE ACAI 2025 — Excellent Oral Presentation certificate.**

