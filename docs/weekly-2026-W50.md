# 📄 论文周报 | 2026-W50（2026-12-02 ~ 2026-12-08）

过去 7 天共推送 38 篇论文，以下为按热度（投票 / 星标 / 开源代码）重排的 Top 15：

## 1. MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale 📦代码

_高票/有代码 👍43_

> Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatically translate into end-to-end speedups. On modern GPUs, realized efficiency is gov...

[📄 论文](https://arxiv.org/abs/2612.07395) | [📥 PDF](https://arxiv.org/pdf/2612.07395)

## 2. CodeV: Taming Video Generation via Agentic Coding 📦代码

_高票/有代码 👍35_

> Recent advances in video generation are shifting the paradigm from coarse-grained synthesis toward fine-grained directorial control. However, existing models still struggle to satisfy complex, composi...

[📄 论文](https://arxiv.org/abs/2612.07890) | [📥 PDF](https://arxiv.org/pdf/2612.07890)

## 3. PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game 📦代码

_高票/有代码 👍27_

> Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history. To our knowledge, we are the first to study this gap over hours of play...

[📄 论文](https://arxiv.org/abs/2612.07628) | [📥 PDF](https://arxiv.org/pdf/2612.07628)

## 4. MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents 📦代码

_高票/有代码 👍16_

> Mobile-use agents that operate smartphones through graphical user interfaces are advancing from research prototypes to commercial personal assistants. Their access to personal data, payments, and devi...

[📄 论文](https://arxiv.org/abs/2612.07271) | [📥 PDF](https://arxiv.org/pdf/2612.07271)

## 5. Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own? 📦代码

_高票/有代码 👍15_

> Over the past week, frontier AI labs and independent researchers have reported a series of results suggesting that general-purpose AI agents can draw on knowledge of proteins to perform tasks ranging ...

[📄 论文](https://arxiv.org/abs/2612.05675) | [📥 PDF](https://arxiv.org/pdf/2612.05675)

## 6. WBench-Long: Benchmarking Interactive World Models from Minute to Hour 📦代码

_高票/有代码 👍13_

> Interactive world models must follow navigation commands and preserve spatial memory over long interactions. Existing benchmarks rarely evaluate interactions beyond several minutes. We introduce WBenc...

[📄 论文](https://arxiv.org/abs/2612.05396) | [📥 PDF](https://arxiv.org/pdf/2612.05396)

## 7. Denoising Predictive Coding: End-to-End Generative World Models 📦代码

_高票/有代码 👍12_

> World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perce...

[📄 论文](https://arxiv.org/abs/2612.07941) | [📥 PDF](https://arxiv.org/pdf/2612.07941)

## 8. Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents 📦代码

_高票/有代码 👍10_

> Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to t...

[📄 论文](http://arxiv.org/abs/2612.07857v1) | [📥 PDF](https://arxiv.org/pdf/2612.07857v1) | [💻 代码](https://github.com/yagobski/EvoPrivacy)

## 9. How Much Usable Scientific Knowledge Do Zero-Shot LLMs Bring? A Controlled Evaluation Protocol Applied to Tropical Cyclones 📦代码

_高票/有代码 👍10_

> Large language model (LLM) agents now sit inside scientific workflows, where they weigh tool outputs and decide which evidence to trust, yet most evaluations use baselines too weak to show what the la...

[📄 论文](http://arxiv.org/abs/2612.07644v1) | [📥 PDF](https://arxiv.org/pdf/2612.07644v1) | [💻 代码](https://github.com/USTC-AI4EEE/StormDesk)

## 10. Neuro-Symbolic Out-of-Distribution Detection via Scene Graph Reasoning 📦代码

_高票/有代码 👍10_

> Out-of-distribution (OOD) detection is essential for deploying neural networks in open-world settings, yet many existing detectors operate on neural statistics and provide limited insight into why an ...

[📄 论文](http://arxiv.org/abs/2612.07247v1) | [📥 PDF](https://arxiv.org/pdf/2612.07247v1) | [💻 代码](https://github.com/kkirchheim/sgr-ood)

## 11. AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights 📦代码

_高票/有代码 👍10_

> Single demonstrations show that an LLM agent can repair a language model by editing its weights, but not how often this works or how far a result can be trusted. We introduce AWE-bench, a benchmark in...

[📄 论文](http://arxiv.org/abs/2612.06726v1) | [📥 PDF](https://arxiv.org/pdf/2612.06726v1) | [💻 代码](https://github.com/chi2liu/awe-bench)

## 12. Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples 📦代码

_高票/有代码 👍10_

> In claim verification, retrieval-augmented generation (RAG) reduces hallucination by supplying external context, but the retrieved evidence is combined inside the model's generation, so each fact's in...

[📄 论文](http://arxiv.org/abs/2612.06456v1) | [📥 PDF](https://arxiv.org/pdf/2612.06456v1) | [💻 代码](https://github.com/afshinsadeghi/gbf-evidential-graph-reasoning)

## 13. TraceMetis: Towards Agent Comprehensibility 📦代码

_高票/有代码 👍10_

> Large language model (LLM) agents now carry out tasks that span hundreds of steps over hours or days, and people increasingly review such runs only at milestones or after they finish. To trust a run, ...

[📄 论文](http://arxiv.org/abs/2612.05953v1) | [📥 PDF](https://arxiv.org/pdf/2612.05953v1) | [💻 代码](https://github.com/tencent/tracemetis)

## 14. PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI 📦代码

_高票/有代码 👍10_

> Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve use...

[📄 论文](http://arxiv.org/abs/2612.05593v1) | [📥 PDF](https://arxiv.org/pdf/2612.05593v1) | [💻 代码](https://github.com/imperador/anomaly-detection-agentic-ai)

## 15. Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights 📦代码

_高票/有代码 👍10_

> Segmentation networks deployed to inspect civil infrastructure lose accuracy when their weights are corrupted, compressed for edge devices or exposed to new imaging conditions, and retraining is often...

[📄 论文](http://arxiv.org/abs/2612.05434v1) | [📥 PDF](https://arxiv.org/pdf/2612.05434v1) | [💻 代码](https://github.com/aishaajmal-sydney/weights2fix)


---
_由 [AI Paper Daily](https://github.com/alloevil/AI-Paper-Daily) 自动生成_