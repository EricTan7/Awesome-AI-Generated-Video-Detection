# ✨ Awesome AI-Generated Video Detection

<div align="center">
  <img src="assets/logo.png" alt="Logo" width="600">
  <h1 align="center">AI-Generated Video Detection: When Videos Lie</h1>
  <p align="center">
    This repository accompanies our survey paper:<br>
    <a href="https://github.com/EricTan7/Awesome-AI-Generated-Video-Detection"><strong>AI-Generated Video Detection: A Comprehensive Survey from Statistical Signals to Semantic Reasoning</strong></a>
  </p>

  [![Awesome](https://awesome.re/badge.svg)](https://github.com/EricTan7/Awesome-AI-Generated-Video-Detection) 
  [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
</div>

<div align="center">
  <a href="https://github.com/EricTan7/Awesome-AI-Generated-Video-Detection"><img src="https://img.shields.io/badge/Survey-PDF-b91c1c?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"></a>
  <a href="#quick-access"><img src="https://img.shields.io/badge/Quick_Access-Start_Here-2b8a3e?style=for-the-badge&logo=rocket&logoColor=white"></a>
  <a href="#benchmarks--datasets"><img src="https://img.shields.io/badge/Benchmarks-%26_Datasets-2563eb?style=for-the-badge&logo=databricks&logoColor=white"></a>
  <a href="#research-papers"><img src="https://img.shields.io/badge/Research-Papers-111827?style=for-the-badge&logo=googlescholar&logoColor=white"></a>
</div>

<a id="introduction"></a>

## Introduction

AI-generated video (AIGV) has evolved rapidly from localized face-centric manipulation to full-scene synthesis driven by modern Text-to-Video and Image-to-Video models. As foundation models such as Seedance2.0, Kling, and related generators reduce obvious low-level artifacts, reliable detection can no longer depend on narrow face-forensic cues alone. Our survey reframes the problem around a broader forensic lens that spans signal traces, physical consistency, and high-level semantic reasoning.

This repository collects recent work on **AI-generated video detection** and organizes the field around three complementary views:

1. **Artifact Taxonomy:** statistical signal anomalies, physical consistency violations, and semantic and logical discrepancies.
2. **Detection Strategy Taxonomy:** statistical signal-based detection, explicit physical prior-based detection, and semantic/logical reasoning-based detection.
3. **Evaluation Benchmarks:** recent datasets, benchmark protocols, benchmark aliases, and the open challenges highlighted in the survey, including the generalization dilemma and the interpretability-efficiency paradox.

<div align="center">
  <img src="assets/intro.png" alt="Survey overview diagram" width="980">
  <p><em>Unified roadmap from AI video generation and anomaly definition to detection strategies, datasets, benchmarking, and open challenges.</em></p>
</div>

For more details, please refer to our 📄[survey paper](https://github.com/EricTan7/Awesome-AI-Generated-Video-Detection).


<a id="quick-access"></a>

## 🚀 Quick Access

| If You Want To Start With ... | Recommended Entries |
| --- | --- |
| Recent commercial-generator coverage | [MintVid](https://www.modelscope.cn/datasets/EricTanh/MintVid), [EA-Video](https://arxiv.org/abs/2602.17260) |
| Large-scale cross-generator benchmarks | [GenVideo](https://modelscope.cn/datasets/cccnju/Gen-Video), [GenVidBench](https://huggingface.co/datasets/jian-0/GenVidBench/tree/main), [AIGVDBench](https://huggingface.co/datasets/AIGVDBench/AIGVDBench) |
| Explainable or grounded benchmarks | [ViF-CoT-4K](https://huggingface.co/datasets/JoeLeelyf/ViF-CoT-4K), [ViF-Bench](https://joeleelyf.github.io/Skyra/), [DeepTraceReward](https://huggingface.co/datasets/DeeptraceReward/RewardData), [VidGuard-R1](https://github.com/kyoungjunpark/VidGuard-R1) |
| Physical-violation focused resources | [PID](https://github.com/Zeqing-Wang/PhyDetEx), [GenVidDet](https://arxiv.org/abs/2405.15343), [CVR](https://justin-crchang.github.io/3DCNNDetection.github.io/) |
| MLLM / RL-based methods | [VideoVeritas](https://arxiv.org/abs/2602.08828), [BusterX++](https://arxiv.org/abs/2507.14632), [VidGuard-R1](https://arxiv.org/abs/2510.02282), [Skyra](https://arxiv.org/abs/2512.15693) |
| Training-efficient / training-free baselines | [D3](https://arxiv.org/abs/2508.00701), [DIVID](https://arxiv.org/abs/2406.09601), [DeMamba](https://arxiv.org/abs/2405.19707), [WaveRep](https://arxiv.org/abs/2506.16802) |

<a id="contents"></a>

## Contents

- [Quick Access](#quick-access)
- [Benchmarks \& Datasets](#benchmarks--datasets)
- [Research Papers](#research-papers)
- [Detailed Artifact Taxonomy](#detailed-artifact-taxonomy)
- [Citation](#citation)

---

<a id="benchmarks--datasets"></a>

## Benchmarks & Datasets

> **Note:** `Prompt` prompt annotations available | `Pairs` paired or contrastive real/fake construction | `CoT` chain-of-thought / grounded reasoning annotations

### General Video Detection Benchmarks

| Dataset | Link | Scale | Evaluation Generators | Prompt | Pairs | CoT | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GVD | [Dataset](https://github.com/multimediaFor/AIGVDet) | 11.6k | MoonValley, VideoCraft, Pika, NerverEnds, Emu, Hotshot, VideoPoet, Sora | No | No | No | Diverse real-world scenes beyond facial forgery |
| GVF | [Dataset](https://github.com/LongMa-2025/DeCoF) | 2.8k | Pika, Gen-2, Kling, Sora, Veo | Yes | Yes | No | Nine categories incl. people, food, plants |
| GenVideo | [Dataset](https://modelscope.cn/datasets/cccnju/Gen-Video) | 2.27M | MorphStudio, HotShot, Gen-2, Sora, WildScrape, et al. (10 total) | No | No | No | Large-scale, diverse objects and scenes |
| He's Dataset | [Paper](https://arxiv.org/abs/2405.04133) | 4k | other generators in the distribution | Yes | Yes | No | Eight scene groups with rich motion |
| Vahdati's Dataset | [Paper](https://arxiv.org/abs/2404.15955) | 14k | Sora, Pika, VideoCrafter2 | Yes | No | No | Natural scenes, animals, city views |
| GenVidDet | [Paper](https://arxiv.org/abs/2405.15343) | 2.66M | Open-Sora, DynamiCrafter, StreamingT2V | No | No | No | Focus on physical motion laws |
| CVR | [Paper](https://arxiv.org/abs/2406.19568) | 15.63k | Sora, Pika, Gen2 | Yes | No | No | Appearance and geometry cues |
| DIVID | [Paper](https://arxiv.org/abs/2406.09601) | 2.83k | Pika, Gen2, Sora | Yes | Yes | No | Rich object interactions |
| DVF | [Dataset](https://github.com/SparkleXFantasy/MM-Det) | 6.9k | VideoCrafter1, Zeroscope, OpenSora, Sora, Pika | Yes | Yes | No | Diffusion video benchmark |
| GenVidBench | [Dataset](https://huggingface.co/datasets/jian-0/GenVidBench/tree/main) | 6.78M | Sora, Kling, CogVideo | Yes | Yes | No | 3D labels: objects, actions, locations |
| GenBuster-200K | [Dataset](https://huggingface.co/datasets/l8cv/GenBuster-200K) | 200k | Sora, Pika, Gen3, Luma, WanX, Kling, Vidu | Yes | No | No | Fairness-aware, high-quality scenes |
| GenBuster++ | [Dataset](https://huggingface.co/datasets/l8cv/GenBuster_plusplus) | 4k | FLUX, GPT-4o, Seedance, SkyReels, et al. (13 total) | Yes | No | No | Unified Image and Video, high-quality |
| MintVid | [Dataset](https://www.modelscope.cn/datasets/EricTanh/MintVid) | ~3.7k | Jimeng 3.0, Seedance 1.0, Kling 2.5, Sora 2, OmniAvatar, et al. (9 total) | Yes | Yes | No | General, facial, and fact-based |
| AIGVDBench | [Dataset](https://huggingface.co/datasets/AIGVDBench/AIGVDBench) | >440k | Sora, Kling, Gen-3, Luma, Pika, Vidu, et al. (11 total) | Yes | Yes | No | 31 SOTA models, attribute-balanced |
| EA-Video | [Paper](https://arxiv.org/abs/2602.17260) | 130k | RealMotion2, Hailuo, Seedance, Mochi, Gen3, Luma, Vidu, Gen4, et al. (14 total) | Yes | No | No | Large-scale, latest commercial generators |
| CoCoVideo-26K | [Dataset](https://github.com/DonoToT/CoCoVideo) | 26k | Jimeng, Hailuo, Luma, Runway, Seedance, Veo, Kling, Pika, Vidu, Sora, et al. (13 total) | Yes | Yes | No | Contrastive commercial-model benchmark with aligned real-fake pairs |

### Explainable / Grounded Benchmarks

| Dataset | Link | Scale | Evaluation Generators | Prompt | Pairs | CoT | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RFRD | [Dataset](https://github.com/SparkleXFantasy/MM-Det) | 2.8k | - | Yes | Yes | Yes | Rich forgery reasoning for image-text MLLM tuning |
| PID | [Dataset](https://github.com/Zeqing-Wang/PhyDetEx) | 5.68k | WanX2.1, CogVideoX | Yes | Yes | Yes | Explicit physical violations |
| Ivy-Fake | [Dataset](https://huggingface.co/datasets/AI-Safeguard/Ivy-Fake) | 106k | Sora, FLUX.1, Lora Flux, Qwen-Image (4 total) | Yes | No | Yes | Unified image/video benchmark with lighting-focused artifacts |
| DAVID-X | [Paper](https://arxiv.org/abs/2506.14827) | 747 | Kling 2.0, Pika v2.2, Veo 2, MAGI-1 | Yes | Yes | Yes | Spatio-temporal defect annotations |
| ViF-CoT-4K | [Dataset](https://huggingface.co/datasets/JoeLeelyf/ViF-CoT-4K) | ~3k | - | Yes | Yes | Yes | Grounded artifact reasoning training split |
| ViF-Bench | [Dataset](https://joeleelyf.github.io/Skyra/) | ~4.5k | LTX-Video, Sora-2, Kling-v1, Gen4-Turbo, Hailuo, et al. (10 total) | Yes | Yes | Yes | Grounded artifact reasoning test split |
| DeepTraceReward | [Dataset](https://huggingface.co/datasets/DeeptraceReward/RewardData) | 6.6k | - (reward dataset without unseen split) | Yes | Yes | Yes | Human-perceived fakeness with localized evidence supervision |
| VidGuard-R1 | [Dataset](https://github.com/kyoungjunpark/VidGuard-R1) | 140k | Sora, Gen-2, SVD, MuseV, Mora, et al. (14 total) | Yes | Yes | Yes | Standardized metadata for CoT/RL training |
| Artifact-Bench | [Dataset](https://github.com/FrankYang-17/Artifact-Bench) | 1.35k | Veo, Kling, Wan, LTX, HunyuanVideo, et al. | No | Yes | Yes | MLLM evaluation for detection, realism comparison, and fine-grained artifact diagnosis |

### Specialized / Robustness / Multimodal Benchmarks

| Dataset | Link | Scale | Evaluation Generators | Prompt | Pairs | CoT | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Hyper-Realistic | [Paper](https://web.comp.polyu.edu.hk/csajaykr/myhome/papers/IJCB2025.pdf) | 1.09k | Pika, Sora, Luma, Runway | Yes | Yes | No | Balanced real-world scenarios with standardized video properties |
| Static AI-Video | [Paper](https://arxiv.org/pdf/2512.13665) | 5.5k | Sora, Veo, Gen-4 (3 total) | No | Yes | No | Static scenes with pure camera motion |
| MVAD | [Dataset](https://huggingface.co/datasets/mengxuebobo/MVAD) | 205k | Kling 2.1, Sora 2, Veo 3, et al. (6 total) | Yes | No | No | Comprehensive multimodal video-audio forgery dataset |
| RobustSora | [Paper](https://arxiv.org/abs/2512.10248) | 6.5k | Sora, Sora 2, Pika, Open-Sora 2, Kling (de-watermarked / spoofed) | No | Yes | No | Watermark robustness benchmark |
| Video Reality Test | [Dataset](https://video-reality-test.github.io/) | ~1.2k | Veo 3.1-Fast, Sora 2, Wan2.2, HunyuanVideo, OpenSora-v2, et al. (7 total) | Yes | Yes | No | ASMR-sourced benchmark for audio-visual realism judgment |
| ActivityForensics | [Dataset](https://activityforensics.github.io) | >6k forged segments | Wan, Scifi, FCVG, Vidu, VACE, LTX | Yes | No | No | Activity-level temporal forgery localization with intra-domain, cross-domain, and open-world protocols |
| EVID-Bench | [Paper](https://arxiv.org/abs/2606.04098) | 222 | AI generation, single-source editing, multi-source editing | No | Yes | No | Search-grounded video misinformation detection via cross-video evidence comparison |

---

<a id="research-papers"></a>

## 📚 Research Papers

### 1. Statistical Signal-Based Detection

| Title | Venue & Year | Subtype | Keywords | Code / Resource |
| --- | --- | --- | --- | --- |
| [SphereVideo: Prototype-Anchored Hyperspherical Boundary for Continual AI-Generated Video Detection](https://arxiv.org/abs/2608.01334) | arXiv 2026 | Continual representation learning | Prototype anchoring, hyperspherical decision boundary, temporal adaptation, catastrophic forgetting | N/A |
| [Less is More: Modality-Decoupling for General AIGC Audio-Video Detection](https://arxiv.org/abs/2607.25543) | arXiv 2026 | Decoupled audio-visual detection | Multi-granularity visual features, temporal-spectral audio modeling, decision-level fusion | [GitHub](https://github.com/tuffy-studio/DAV-Det) |
| [Continuously Evolving Deepfake Detection: An Architecture and Public-Benchmark Evaluation of a Dynamic Detection System](https://arxiv.org/abs/2607.13234) | arXiv 2026 | Continual / dynamic detection | Adversarial refresh, evolving generators, continual detector updates | N/A |
| [Rethinking the Readout: Unlocking Video Backbones for AI-Generated Video Detection](https://arxiv.org/abs/2607.15321) | arXiv 2026 | Patch-level temporal dynamics | V-PVP, patch velocity profiling, frozen video backbones, lightweight readout | [Code](https://anonymous.4open.science/r/PVP-81B3/) |
| [G2VD: Generalizable AI-Generated Video Detection via Counterfactual Intervention and Causal Disentanglement](https://arxiv.org/abs/2607.04607) | arXiv 2026 | Causal representation learning | Counterfactual intervention, causal disentanglement, cross-domain generalization | [GitHub](https://github.com/DMOSCAR-98/G2VD) |
| [SPLIT: Training-Free AI-Generated and Partially Edited Video Detection via Spatial Patch-Level Incoherence and Temporal Roughness](https://arxiv.org/abs/2607.02886) | ECCV 2026 | Training-free spatiotemporal inconsistency | Patch-level incoherence, temporal roughness, partial editing, ultra-low FPR | [GitHub](https://github.com/mldljyh/SPLIT) |
| [Revealing Artifacts via Noise Amplification: A Novel Perspective for AI-Generated Video Detection](https://arxiv.org/abs/2606.16742) | arXiv 2026 | Noise amplification | Bit-plane decomposition, pixel-region-frame aggregation, weak artifact enhancement | N/A |
| [Beyond Pixels: Mining Compressed Domain Artifacts for Efficient AI-Generated Video Detection](https://icml.cc/virtual/2026/poster/62999) | ICML 2026 | Compressed-domain forensics | I-frames, motion vectors, codec residuals, efficient detection without full decoding | N/A |
| [Seeing the Unseen: Enhancing Synthetic Video Detector Transferability to New AI Video Generation Models via Virtual Generators](https://doi.org/10.1145/3785353.3815083) | IH&MMSec 2026 | Virtual-generator augmentation | Autoregressive forensic patterns, virtual generators, unseen-generator transferability | N/A |
| [Real Data Lies: Unveiling and Closing the Quality Shortcut in Generalizable AI-Generated Video Detection](https://openreview.net/forum?id=sYzf4xhthY) | ICML 2026 | Quality-bias mitigation | Quality shortcut, real-fake quality matching, quality diversification, robust generalization | N/A |
| [ReConFuse: Reconstruction-Error Guided Semantic Fusion for AI-Generated Video Detection](https://arxiv.org/abs/2606.04706) | arXiv 2026 | Reconstruction error-based | WF-VAE reconstruction error, semantic fusion, Mamba temporal modeling | N/A |
| [SpecSem-Net: Integrating Spectral and Semantic Features for Robust AI-Generated Video Detection](https://arxiv.org/abs/2605.17311) | arXiv 2026 | Spectral-semantic fusion | Semantic-guided spectral denoising, high-frequency artifacts, gated fusion | N/A |
| [CAM-VFD: Cross-Attention Multimodal Video Forgery Detection](https://arxiv.org/abs/2605.17133) | arXiv 2026 | Appearance-motion-depth fusion | CLIP, VideoMAE, MiDaS depth, cross-attention fusion | [GitHub](https://github.com/Hoda-Osama/CAM-VFD) |
| [Video as Natural Augmentation: Towards Unified AI-Generated Image and Video Detection](https://arxiv.org/abs/2605.21977) | arXiv 2026 | Unified image-video detection | VINA, video as natural augmentation, cross-modal supervised contrastive learning | N/A |
| [Preserving Forgery Artifacts: AI-Generated Video Detection at Native Scale](https://openreview.net/pdf?id=XD43lfRCg6) | ICLR 2026 | Native-scale artifact preservation | Variable spatial resolutions, Qwen2.5-VL ViT, high-frequency forgery traces | N/A |
| [Training-free Detection of Generated Videos via Spatial-Temporal Likelihoods](https://arxiv.org/abs/2603.15026) | CVPR 2026 | Training-free likelihood modeling | STALL, spatial-temporal likelihoods, real-data statistics, ComGenVid | [Project](https://omerbenhayun.github.io/stall-video) |
| [Detecting AI-Generated Videos with Spiking Neural Networks](https://arxiv.org/abs/2605.05895) | arXiv 2026 | Spike-driven temporal residuals | MAST, SNNs, multi-channel temporal residuals, semantic trajectory compactness | N/A |
| [EA-Swin: An Embedding-Agnostic Swin Transformer for AI-Generated Video Detection](https://arxiv.org/abs/2602.17260) | arXiv 2026 | Implicit temporal sequence modeling | Factorized spatiotemporal attention, temporal window shift | N/A |
| [Training-Free Detection of Text-to-Video Generations via Over-Coherence](https://openaccess.thecvf.com/content/WACV2026/html/Brokman_Training-free_Detection_of_Text-to-video_Generations_via_Over-coherence_WACV_2026_paper.html) | WACV 2026 | Training-free temporal statistics | Frozen visual embeddings, inter-frame over-coherence, video-level coherence score | N/A |
| [Video Forgery Detection with Optical Flow Residuals and Spatial-Temporal Consistency](https://arxiv.org/abs/2508.00397) | arXiv 2025 | Optical flow residuals | Second-order motion derivatives, localized temporal noise | N/A |
| [Seeing What Matters: Generalizable AI-Generated Video Detection with Forensic-Oriented Augmentation](https://arxiv.org/abs/2506.16802) | NeurIPS 2025 | Spectral / wavelet forensics | WaveRep, diagonal mid-high frequencies, benchmark alias `Corvi's method` | [GitHub](https://github.com/grip-unina/WaveRep-SyntheticVideoDetection) |
| [DIP: Diffusion Learning of Inconsistency Pattern for General DeepFake Detection](https://arxiv.org/abs/2410.23663) | IEEE TMM 2025 | Directional temporal inconsistency | Direction-aware attention, inconsistency diffusion, spatiotemporal invariant loss, general DeepFake detection | N/A |
| [On Learning Multi-Modal Forgery Representation for Diffusion Generated Video Detection](https://arxiv.org/abs/2410.23623) | NeurIPS 2024 | Reconstruction + multimodal fusion | MM-Det, VQ-VAE residuals, In-and-Across Frame Attention | [GitHub](https://github.com/SparkleXFantasy/MM-Det) |
| [Turns Out I'm Not Real: Towards Robust Detection of AI-Generated Videos](https://arxiv.org/abs/2406.09601) | arXiv 2024 | Reconstruction error-based | DIVID, DIRE, residual maps, CNN-LSTM | N/A |
| [DeMamba: AI-Generated Video Detection on Million-Scale GenVideo Benchmark](https://arxiv.org/abs/2405.19707) | arXiv 2024 | Implicit temporal sequence modeling | 3D continuous scan Mamba, long-range spatiotemporal inconsistency | [GitHub](https://github.com/chenhaoxing/DeMamba) |
| [Distinguish Any Fake Videos: Unleashing the Power of Large-Scale Data and Motion Features](https://arxiv.org/abs/2405.15343) | arXiv 2024 | Optical flow / motion features | Motion features, DuB3D-style dual-branch modeling, large-scale data | N/A |
| [Beyond Deepfake Images: Detecting AI-Generated Videos](https://arxiv.org/abs/2404.15955) | CVPR 2024 | Spectral analysis forensics | Residual spectrum, Fourier peaks, grid artifacts | N/A |
| [AI-Generated Video Detection via Spatial-Temporal Anomaly Learning](https://arxiv.org/abs/2403.16638) | PRCV 2024 | Optical flow / anomaly learning | Dual-stream anomaly learning, RGB + flow, benchmark alias `AIGVDet*` | [GitHub](https://github.com/multimediaFor/AIGVDet) |

### 2. Explicit Physical Prior-Based Detection

| Title | Venue & Year | Subtype | Keywords | Code / Resource |
| --- | --- | --- | --- | --- |
| [MPF-Net: Exposing High-Fidelity AI-Generated Video Forgeries via Hierarchical Manifold Deviation and Micro-Temporal Fluctuations](https://arxiv.org/abs/2601.21408) | arXiv 2026 | Micro-physical fluctuations | Hierarchical manifold deviation, micro-temporal fluctuations | N/A |
| [Grab-3D: Detecting AI-Generated Videos from 3D Geometric Temporal Consistency](https://arxiv.org/abs/2512.13665) | arXiv 2025 | 3D geometry / vanishing points | Vanishing-point trajectory consistency, geometric drift | N/A |
| [Physics-Driven Spatiotemporal Modeling for AI-Generated Video Detection](https://arxiv.org/abs/2510.08073) | NeurIPS 2025 | Physical conservation modeling | NSG-VD, continuity equation, spatiotemporal physical consistency | [GitHub](https://github.com/ZSHsh98/NSG-VD) |
| [D3: Training-Free AI-Generated Video Detection Using Second-Order Features](https://arxiv.org/abs/2508.00701) | ICCV 2025 | Kinematic / trajectory dynamics | Second-order motion statistics, acceleration cues, training-free | [GitHub](https://github.com/Zig-HS/D3) |
| [AI-Generated Video Detection via Perceptual Straightening](https://arxiv.org/abs/2507.00583) | NeurIPS 2025 | Trajectory dynamics | ReStraV, temporal curvature, perceptual straightening, frozen feature spaces | [GitHub](https://github.com/ChristianInterno/ReStraV) |
| [How Far are AI-generated Videos from Simulating the 3D Visual World: A Learned 3D Evaluation Approach](https://arxiv.org/abs/2406.19568) | ICCV 2025 | 3D geometry / depth | CVR, relative and metric depth, projective consistency | [Project](https://justin-crchang.github.io/3DCNNDetection.github.io/) |

### 3. Semantic and Logical Reasoning-Based Detection

| Title | Venue & Year | Subtype | Keywords | Code / Resource |
| --- | --- | --- | --- | --- |
| [VidForensics-M1: Meta-Detection Reinforcement Learning with Verifiable Temporal Grounding for AI-Generated Video Forensics](https://arxiv.org/abs/2608.11201) | arXiv 2026 | RL-driven temporal grounding | Meta-detection RL, verifiable temporal evidence, evidence-guided reward redistribution | N/A |
| [SafeGuard: A Multi-Agent Perception-Reasoning Framework for Social-Risk AI-Generated Video Detection](https://arxiv.org/abs/2607.03069) | ECCV 2026 | Multi-agent perception and reasoning | Hierarchical forensic evidence, self-reflective verification, social-risk benchmark | [GitHub](https://github.com/williamw99/SafeGuard) |
| [Hermes: An Evidence-Driven Agentic Framework for Trustworthy and Explainable AI-Generated Video Detection](https://icml.cc/virtual/2026/poster/61817) | ICML 2026 | Agentic evidence reasoning | Evidence collection, cross-frame verification, evidence-backed explanation | N/A |
| [CoCoVideo: The High-Quality Commercial-Model-Based Contrastive Benchmark for AI-Generated Video Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_CoCoVideo_The_High-Quality_Commercial-Model-Based_Contrastive_Benchmark_for_AI-Generated_Video_Detection_CVPR_2026_paper.html) | CVPR 2026 | Cascaded classifier and MLLM reasoning | Contrastive R3D-18, confidence gating, LLaVA-NeXT-Video verification | [GitHub](https://github.com/DonoToT/CoCoVideo) |
| [DVAR: Adversarial Multi-Agent Debate for Video Authenticity Detection](https://arxiv.org/abs/2604.16987) | arXiv 2026 | Training-free multi-agent reasoning | Adversarial debate, natural-versus-generative hypotheses, minimum description length | N/A |
| [ATSS: Detecting AI-Generated Videos via Anomalous Temporal Self-Similarity](https://arxiv.org/abs/2604.04029) | arXiv 2026 | Cross-modal temporal alignment | Visual-textual self-similarity, cross-modal temporal similarity, bidirectional cross-attention | [GitHub](https://github.com/hwang-cs-ime/ATSS) |
| [Detecting AI-Generated Videos via Global Semantic Awareness and Inter-Frame Semantic Consistency](https://doi.org/10.1016/j.neucom.2026.133530) | Neurocomputing 2026 | Semantic consistency modeling | Global semantic awareness, inter-frame consistency, identity and relation drift | N/A |
| [CMTA: Leveraging Cross-Modal Temporal Artifacts for Generalizable AI-Generated Video Detection](https://arxiv.org/abs/2605.00630) | arXiv 2026 | Cross-modal semantic alignment | Cross-modal temporal artifacts, BLIP captions, CLIP visual-textual trajectories | [GitHub](https://github.com/hwang-cs-ime/CMTA) |
| [VideoVeritas: AI-Generated Video Detection via Perception Pretext Reinforcement Learning](https://arxiv.org/abs/2602.08828) | arXiv 2026 | Perception-pretext RL | Fact-based reasoning, perception pretext RL, MintVid | [GitHub](https://github.com/EricTan7/VideoVeritas) |
| [Your One-Stop Solution for AI-Generated Video Detection](https://arxiv.org/abs/2601.11035) | arXiv 2026 | Visual CoT / evaluation | Unified zero-shot pipeline, same paper also introduces AIGVDBench | [GitHub](https://github.com/LongMa-2025/AIGVDBench) |
| [Skyra: AI-Generated Video Detection via Grounded Artifact Reasoning](https://arxiv.org/abs/2512.15693) | CVPR 2026 | RL-driven grounded reasoning | Cold-start SFT + RL, timestamped and boxed evidence, benchmark alias `Skyra-RL(7B)` | [GitHub](https://github.com/JoeLeelyf/Skyra) |
| [VidGuard-R1: AI-Generated Video Detection and Explanation via Reasoning MLLMs and RL](https://arxiv.org/abs/2510.02282) | ICLR 2026 | RL-driven grounded reasoning | GRPO-based reasoning, temporal-artifact-aware rewards | [GitHub](https://github.com/kyoungjunpark/VidGuard-R1) |
| [Video Reality Test: Can AI-Generated ASMR Videos Fool VLMs and Humans?](https://arxiv.org/abs/2512.13281) | arXiv 2025 | Visual CoT / evaluation | Zero-shot VLM judgment, ASMR realism, audio-visual coupling | [Project](https://video-reality-test.github.io/) |
| [PhyDetEx: Detecting and Explaining the Physical Plausibility of T2V Models](https://arxiv.org/abs/2512.01843) | arXiv 2025 | Visual CoT / supervised explanation | Physical plausibility, textual rationale generation, dataset alias `PID` | [GitHub](https://github.com/Zeqing-Wang/PhyDetEx) |
| [Learning Human-Perceived Fakeness in AI-Generated Videos via Multimodal LLMs](https://arxiv.org/abs/2509.22646) | arXiv 2025 | Visual CoT / human-aligned reasoning | DeepTraceReward, human perception alignment, localized explanations | [Project](https://deeptracereward.github.io/) |
| [BusterX++: Towards Unified Cross-Modal AI-Generated Content Detection and Explanation with MLLM](https://arxiv.org/abs/2507.14632) | arXiv 2025 | Cross-modal direct RL reasoning | Unified image/video detection, cross-modal RL post-training | [GitHub](https://github.com/l8cv/BusterX) |
| [DAVID-XR1: Detecting AI-Generated Videos with Explainable Reasoning](https://arxiv.org/abs/2506.14827) | arXiv 2025 | Visual CoT / grounded explanation | CoT-aware SFT, temporal ranges, spatial points, dataset alias `DAVID-X` | N/A |
| [Ivy-Fake: A Unified Explainable Framework and Benchmark for Image and Video AIGC Detection](https://arxiv.org/abs/2506.00979) | arXiv 2025 | RL-driven grounded reasoning | Unified explainable framework, benchmark alias `Ivy-xDetector` | [Dataset](https://huggingface.co/datasets/AI-Safeguard/Ivy-Fake) |
| [BusterX: MLLM-Powered AI-Generated Video Forgery Detection and Explanation](https://arxiv.org/abs/2505.12620) | arXiv 2025 | Direct RL reasoning | SFT-free direct RL, binary-reward optimization | [GitHub](https://github.com/l8cv/BusterX) |
| [Advance Fake Video Detection via Vision Transformers](https://arxiv.org/abs/2504.20669) | arXiv 2025 | Semantic video representation | Frozen video-captioning ViT, temporal embedding aggregation, real prototypes, few-shot adaptation | N/A |
| [Impossible Videos](https://arxiv.org/abs/2503.14378) | arXiv 2025 | Visual CoT / evaluation | Zero-shot CoT evaluation for physically or logically impossible content | N/A |
| [LAVID: An Agentic LVLM Framework for Diffusion-Generated Video Detection](https://arxiv.org/abs/2502.14994) | arXiv 2025 | Visual CoT / zero-shot reasoning | Agentic LVLM, zero-shot CoT, training-free reasoning | N/A |
| [Detecting Hyper-Realistic Videos via Text-Guided Semantic Enhancement](https://web.comp.polyu.edu.hk/csajaykr/myhome/papers/IJCB2025.pdf) | IJCB 2025 | Semantic feature extraction | Text-guided semantic enhancement, prompt-conditioned consistency | N/A |
| [Towards a Universal Synthetic Video Detector: From Face or Background Manipulations to Fully AI-Generated Content](https://arxiv.org/abs/2412.12278) | CVPR 2025 | Semantic feature extraction | UNITE, SigLIP-So400m, attention-diversity loss | N/A |
| [Detecting AI-Generated Video via Frame Consistency](https://arxiv.org/abs/2402.02085) | ICME 2025 | Semantic feature extraction | DeCoF, CLIP frame consistency, semantic trajectory coherence | [GitHub](https://github.com/LongMa-2025/DeCoF) |
| [Exposing AI-Generated Videos: A Benchmark Dataset and a Local-and-Global Temporal Defect Based Detection Method](https://arxiv.org/abs/2405.04133) | arXiv 2024 | Semantic feature extraction | Local-global temporal defects, semantic-motion fusion | N/A |

---



<a id="detailed-artifact-taxonomy"></a>
<a id="artifact-taxonomy"></a>

## Artifact Taxonomy

<div align="center">
  <img src="assets/taxonomy.png" alt="Survey overview diagram" width="980">
  <p><em>Taxonomy of Artifacts in AI-generated Videos.</em></p>
</div>

### 1. Statistical Signal Anomalies

| Sub-dimension | Specific Artifact | Description |
| --- | --- | --- |
| Structural and Periodic Pattern Anomalies | High-Frequency Noise | Unnatural pixel-level noise or spectral anomalies typically resulting from diffusion denoising residuals. |
| \|__ | Grid/Checkerboard | Regular textures or periodic spectral peaks caused by up-sampling in GANs or specific decoders. |
| \|__ | Ringing/Haloing | Unnatural halos or ghosting at contours, creating artificial foreground-background separation. |
| Visual Fidelity Anomalies | Over-smoothing | Loss of micro-textures (pores, fabric), resulting in a smeared, plastic, or waxy appearance. |
| \|__ | Edge Blurring | Indistinct interfaces causing objects to appear artificially "pasted" onto the background. |
| \|__ | Localized Blurring | Synthesis-related blur in specific regions unrelated to camera Depth of Field. |
| Chromatic Anomalies | Color Banding | Non-smooth transitions, obvious blocking boundaries, or color bleeding across semantic regions. |
| \|__ | Oversaturation | Excessively vivid colors exceeding natural gamuts or inconsistent chromatic lighting reflections. |
| Sequential Signal Coherence Anomalies | Texture Boiling | Temporal instability on stationary surfaces where pixels drift or flicker like boiling water. |
| \|__ | Flickering/Jitter | Drastic fluctuations in global illumination or high-frequency oscillation of object contours. |
| \|__ | Frame Drops | Discontinuous temporal sequences characterized by sudden interruptions or motion jumps. |

### 2. Physical Logic Violations

| Sub-dimension | Specific Artifact | Description |
| --- | --- | --- |
| Kinetic Violations / Dynamics Anomalies | Rigidity Violation | Rigid bodies exhibiting fluid properties, spontaneous transformations, or gelatin-like distortions. |
| \|__ | Gravity Failure | Motion violating gravity, such as entities hovering or fluids failing to flow downwards. |
| \|__ | Clipping/Collision Failure | Unnatural interpenetration of objects or limbs passing through solid barriers without collision. |
| \|__ | Material Dynamics Mismatch | Motion failing to conform to inertia, fluid dynamics, or expected material properties. |
| Geometric / Spatial Violations | Perspective Distortion | Chaotic geometry where lines fail to converge or background architectures distort across frames. |
| \|__ | Scale Mismatch | Severe disproportion between objects or anatomical parts. |
| \|__ | Occlusion Relationship Error | Confused depth relationships where background objects appear in front of the foreground. |
| Optical Violations | Shadow Logic Errors | Inconsistent light source directionality or absence of shadows under strong illumination. |
| \|__ | Mirror Dissociation | Reflection inconsistencies in specular surfaces that violate geometric optics laws. |
| \|__ | Temporal Lighting Inconsistency | Illumination evolution contradicting logic, such as random flickering with static light sources. |

### 3. Semantic and Logical Discrepancies

| Sub-dimension | Specific Artifact | Description |
| --- | --- | --- |
| Biological and Structural Integrity | Anatomical Inconsistency | Biological malformations including polydactyly (six fingers), inverted joints, or misplaced features. |
| \|__ | Object Deformity | Illogical duplication, absence, or chaotic arrangement of components (for example, extra chair legs). |
| \|__ | Illegible Text | Textual elements rendered as nonsensical pseudo-glyphs or unreadable blurry strokes. |
| Identity Consistency | Identity / Class Drift | Subjects spontaneously morphing into different entities or classes during playback. |
| \|__ | Object Permanence Failure | Entities disappearing after brief occlusion or manifesting without proper context. |
| Causal Logic Violations | Interaction Failure | Causal failures in physical contact, such as doors opening prior to contact or interaction. |
| \|__ | Aimless Action | Actions lacking intent or context, including repetitive motions or incongruent expressions. |

---

<a id="citation"></a>

## Citation

If you find this repository useful, please cite the survey:

```bibtex
@article{feng2026aigvsurvey,
  title={AI-Generated Video Detection: A Comprehensive Survey from Statistical Signals to Semantic Reasoning},
  author={Feng, Weilun and Li, Yuqi and Duan, Huiran and Tan, Hao and Yin, Xin and Yang, Chuanguang and An, Zhulin and Wan, Jun and Lei, Zhen and Huang, Tingwen and Tian, Yingli},
  year={2026}
}
```
