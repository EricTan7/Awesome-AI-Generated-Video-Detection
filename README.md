# Awesome AI-Generated Video Detection

<div align="center">
  <img src="assets/logo.png" alt="AI-generated video forensics repository logo" width="600">
</div>

This repository accompanies **AI-Generated Video Detection: A Comprehensive Survey from Statistical Signals to Semantic Reasoning**.

[Papers & resources](#study-list) · [Detection strategies](#detection-strategies) · [Datasets](#datasets) · [Reproducibility](#reproducibility) · [Citation](#citation)

## Introduction

Modern Text-to-Video (T2V) and Image-to-Video (I2V) systems synthesize complete scenes, objects, interactions, and camera motion. This survey focuses on full-scene AI-generated video (AIGV) detection and connects generation mechanisms, observable forensic evidence, and the strategies used to assess authenticity.

<div align="center">
  <a href="assets/architecture-3.pdf"><img src="assets/intro.png" alt="Survey overview from the current manuscript: background and problem definition, AIGV anomalies, detection strategies, datasets and evaluation protocols, real-world requirements, and challenges and future directions" width="1100"></a>
  <p><em>Survey overview from the current manuscript (Figure 1). Click the image for the original PDF.</em></p>
</div>

<a id="survey-corpus"></a>
<a id="study-list"></a>
## Research papers and related resources

**Survey inventory: 65 studies** (v1.6), numbered **S1–S65**, with a literature cutoff of **August 31, 2026**. The 18 supplementary entries that follow use **U** for post-cutoff methods, **B** for newly collected benchmarks, and **R** for retained related resources; they are outside the 65-study count. Click an ID for detailed records and sources.

**Date** is the first public release month when verified; **†** marks a formal-publication month used when the earliest public month is unresolved. **-** in “Formal publication” means no confirmed formal publication is recorded; **-** or **—** elsewhere indicates missing or unrecorded information. Rows are ordered by displayed date within the survey and supplementary groups, with undated resources last.

| ID | Date (YYYY-MM) | Paper | Code / project | Formal publication |
| --- | --- | --- | --- | --- |
| <a id="study-s001"></a><a id="study-s1"></a>[S1](survey-corpus/2026-08/README.md#s1) | [2024-02](https://arxiv.org/abs/2402.02085v1) | [Detecting AI-Generated Video via Frame Consistency](https://doi.org/10.1109/icme59968.2025.11210049) | [GitHub](https://github.com/LongMa-2025/DeCoF) | 2025-06<br>[ICME 2025](https://doi.org/10.1109/icme59968.2025.11210049) |
| <a id="study-s002"></a><a id="study-s2"></a>[S2](survey-corpus/2026-08/README.md#s2) | [2024-03](https://arxiv.org/abs/2403.16638v1) | [AI-Generated Video Detection via Spatial-Temporal Anomaly Learning](https://doi.org/10.1007/978-981-97-8792-0_32) | [GitHub](https://github.com/multimediaFor/AIGVDet) | 2024-11<br>[PRCV 2024](https://doi.org/10.1007/978-981-97-8792-0_32) |
| <a id="study-s003"></a><a id="study-s3"></a>[S3](survey-corpus/2026-08/README.md#s3) | [2024-04](https://arxiv.org/abs/2404.15955v1) | [Beyond Deepfake Images: Detecting AI-Generated Videos](https://openaccess.thecvf.com/content/CVPR2024W/WMF/html/Vahdati_Beyond_Deepfake_Images_Detecting_AI-Generated_Videos_CVPRW_2024_paper.html) | — | 2024-06<br>[CVPR Workshops 2024](https://openaccess.thecvf.com/content/CVPR2024W/WMF/html/Vahdati_Beyond_Deepfake_Images_Detecting_AI-Generated_Videos_CVPRW_2024_paper.html) |
| <a id="study-s004"></a><a id="study-s4"></a>[S4](survey-corpus/2026-08/README.md#s4) | [2024-05](https://arxiv.org/abs/2405.19707v1) | [DeMamba: AI-Generated Video Detection on Million-Scale GenVideo Benchmark](https://doi.org/10.1007/s11432-024-4894-0) | [GitHub](https://github.com/chenhaoxing/DeMamba) | 2026-05<br>[Science China Information Sciences 2026](https://doi.org/10.1007/s11432-024-4894-0) |
| <a id="study-s005"></a><a id="study-s5"></a>[S5](survey-corpus/2026-08/README.md#s5) | [2024-05](https://arxiv.org/abs/2405.15343v1) | [Distinguish Any Fake Videos: Unleashing the Power of Large-Scale Data and Motion Features](https://arxiv.org/abs/2405.15343v1) | — | - |
| <a id="study-s006"></a><a id="study-s6"></a>[S6](survey-corpus/2026-08/README.md#s6) | [2024-05](https://arxiv.org/abs/2405.04133v1) | [Exposing AI-Generated Videos: A Benchmark Dataset and a Local-and-Global Temporal Defect Based Detection Method](https://arxiv.org/abs/2405.04133v1) | — | - |
| <a id="study-s007"></a><a id="study-s7"></a>[S7](survey-corpus/2026-08/README.md#s7) | [2024-06](https://arxiv.org/abs/2406.09601v1) | [Turns Out I'm Not Real: Towards Robust Detection of AI-Generated Videos](https://arxiv.org/abs/2406.09601v1) | — | - |
| <a id="study-s008"></a><a id="study-s8"></a>[S8](survey-corpus/2026-08/README.md#s8) | [2024-06](https://arxiv.org/abs/2406.19568v1) | [What Matters in Detecting AI-Generated Videos Like Sora?](https://openaccess.thecvf.com/content/ICCV2025/html/Chang_How_Far_are_AI-generated_Videos_from_Simulating_the_3D_Visual_ICCV_2025_paper.html) | [Project](https://justin-crchang.github.io/3DCNNDetection.github.io/) | 2025-10<br>[ICCV 2025](https://openaccess.thecvf.com/content/ICCV2025/html/Chang_How_Far_are_AI-generated_Videos_from_Simulating_the_3D_Visual_ICCV_2025_paper.html) |
| <a id="study-s009"></a><a id="study-s9"></a>[S9](survey-corpus/2026-08/README.md#s9) | [2024-10](https://arxiv.org/abs/2410.23623v1) | [On Learning Multi-Modal Forgery Representation for Diffusion Generated Video Detection](https://papers.nips.cc/paper_files/paper/2024/hash/dccbeb7a8df3065c4646928985edf435-Abstract-Conference.html) | [GitHub](https://github.com/SparkleXFantasy/MM-Det) | 2024-12<br>[NeurIPS 2024](https://papers.nips.cc/paper_files/paper/2024/hash/dccbeb7a8df3065c4646928985edf435-Abstract-Conference.html) |
| <a id="study-s010"></a><a id="study-s10"></a>[S10](survey-corpus/2026-08/README.md#s10) | [2024-12](https://arxiv.org/abs/2412.12278v1) | [Towards a Universal Synthetic Video Detector: From Face or Background Manipulations to Fully AI-Generated Content](https://doi.org/10.1109/cvpr52734.2025.02612) | — | 2025-06<br>[CVPR 2025](https://doi.org/10.1109/cvpr52734.2025.02612) |
| <a id="study-s011"></a><a id="study-s11"></a>[S11](survey-corpus/2026-08/README.md#s11) | [2025-02](https://arxiv.org/abs/2502.14994v1) | [LAVID: An Agentic LVLM Framework for Diffusion-Generated Video Detection](https://arxiv.org/abs/2502.14994v1) | — | - |
| <a id="study-s012"></a><a id="study-s12"></a>[S12](survey-corpus/2026-08/README.md#s12) | [2025-04](https://arxiv.org/abs/2504.20669v1) | [Advance Fake Video Detection via Vision Transformers](https://doi.org/10.1145/3733102.3733129) | — | 2025-06<br>[IH&MMSec 2025](https://doi.org/10.1145/3733102.3733129) |
| <a id="study-s014"></a><a id="study-s13"></a>[S13](survey-corpus/2026-08/README.md#s13) | [2025-05](https://arxiv.org/abs/2505.12620v1) | [BusterX: MLLM-Powered AI-Generated Video Forgery Detection and Explanation](https://arxiv.org/abs/2505.12620v8) | [GitHub](https://github.com/l8cv/BusterX) | - |
| <a id="study-s015"></a><a id="study-s14"></a>[S14](survey-corpus/2026-08/README.md#s14) | [2025-06](https://arxiv.org/abs/2506.14827v1) | [DAVID-XR1: Detecting AI-Generated Videos with Explainable Reasoning](https://arxiv.org/abs/2506.14827v1) | — | - |
| <a id="study-s016"></a><a id="study-s15"></a>[S15](survey-corpus/2026-08/README.md#s15) | [2025-06](https://arxiv.org/abs/2506.00979v1) | [Ivy-Fake: A Unified Explainable Framework and Benchmark for Image and Video AIGC Detection](https://doi.org/10.1145/3805622.3810615) | [Dataset](https://huggingface.co/datasets/AI-Safeguard/Ivy-Fake) | 2026-06<br>[ICMR 2026](https://doi.org/10.1145/3805622.3810615) |
| <a id="study-s017"></a><a id="study-s16"></a>[S16](survey-corpus/2026-08/README.md#s16) | [2025-06](https://arxiv.org/abs/2506.16802v1) | [Seeing What Matters: Generalizable AI-Generated Video Detection with Forensic-Oriented Augmentation](https://doi.org/10.52202/085713-0891) | [GitHub](https://github.com/grip-unina/WaveRep-SyntheticVideoDetection) | 2025-12<br>[NeurIPS 2025](https://doi.org/10.52202/085713-0891) |
| <a id="study-s018"></a><a id="study-s17"></a>[S17](survey-corpus/2026-08/README.md#s17) | [2025-07](https://arxiv.org/abs/2507.00583v1) | [AI-Generated Video Detection via Perceptual Straightening (ReStraV)](https://papers.nips.cc/paper_files/paper/2025/hash/1d9a43752c2819e03967c5c1b708169c-Abstract-Conference.html) | [GitHub](https://github.com/ChristianInterno/ReStraV) | 2025-12<br>[NeurIPS 2025](https://papers.nips.cc/paper_files/paper/2025/hash/1d9a43752c2819e03967c5c1b708169c-Abstract-Conference.html) |
| <a id="study-s019"></a><a id="study-s18"></a>[S18](survey-corpus/2026-08/README.md#s18) | [2025-07](https://arxiv.org/abs/2507.14632v1) | [BusterX++: Towards Unified Cross-Modal AI-Generated Content Detection and Explanation with MLLM](https://arxiv.org/abs/2507.14632v4) | [GitHub](https://github.com/l8cv/BusterX) | - |
| <a id="study-s020"></a><a id="study-s19"></a>[S19](survey-corpus/2026-08/README.md#s19) | [2025-08](https://arxiv.org/abs/2508.00701v1) | [D3: Training-Free AI-Generated Video Detection Using Second-Order Features](https://doi.org/10.1109/iccv51701.2025.01194) | [GitHub](https://github.com/Zig-HS/D3) | 2025-10<br>[ICCV 2025](https://doi.org/10.1109/iccv51701.2025.01194) |
| <a id="study-s021"></a><a id="study-s20"></a>[S20](survey-corpus/2026-08/README.md#s20) | [2025-08](https://arxiv.org/abs/2508.00397v1) | [Video Forgery Detection with Optical Flow Residuals and Spatial-Temporal Consistency](https://arxiv.org/abs/2508.00397v1) | — | - |
| <a id="study-s022"></a><a id="study-s21"></a>[S21](survey-corpus/2026-08/README.md#s21) | [2025-09](https://doi.org/10.1109/IJCB65343.2025.11410820)† | [Detecting Hyper-Realistic Videos Generated by Diffusion Models via Text-Guided Semantic Enhancement](https://doi.org/10.1109/IJCB65343.2025.11410820) | — | 2025-09<br>[IJCB 2025](https://doi.org/10.1109/IJCB65343.2025.11410820) |
| <a id="study-s023"></a><a id="study-s22"></a>[S22](survey-corpus/2026-08/README.md#s22) | [2025-09](https://arxiv.org/abs/2509.22646v1) | [Learning Human-Perceived Fakeness in AI-Generated Videos via Multimodal LLMs](https://arxiv.org/abs/2509.22646v2) | [Project](https://deeptracereward.github.io/) | - |
| <a id="study-s024"></a><a id="study-s23"></a>[S23](survey-corpus/2026-08/README.md#s23) | [2025-10](https://arxiv.org/abs/2510.08073v1) | [Physics-Driven Spatiotemporal Modeling for AI-Generated Video Detection](https://doi.org/10.52202/085713-5810) | [GitHub](https://github.com/ZSHsh98/NSG-VD) | 2025-12<br>[NeurIPS 2025](https://doi.org/10.52202/085713-5810) |
| <a id="study-s025"></a><a id="study-s24"></a>[S24](survey-corpus/2026-08/README.md#s24) | [2025-10](https://arxiv.org/abs/2510.02282v1) | [VidGuard-R1: AI-Generated Video Detection and Explanation via Reasoning MLLMs and RL](https://iclr.cc/virtual/2026/poster/10008143) | [GitHub](https://github.com/kyoungjunpark/VidGuard-R1) | 2026-04<br>[ICLR 2026](https://iclr.cc/virtual/2026/poster/10008143) |
| <a id="study-s026"></a><a id="study-s25"></a>[S25](survey-corpus/2026-08/README.md#s25) | [2025-11](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5699186) | [Detecting AI-Generated Videos via Global Semantic Awareness and Inter-Frame Semantic Consistency](https://doi.org/10.1016/j.neucom.2026.133530) | — | 2026-07<br>[Neurocomputing 2026](https://doi.org/10.1016/j.neucom.2026.133530) |
| <a id="study-s027"></a><a id="study-s26"></a>[S26](survey-corpus/2026-08/README.md#s26) | [2025-12](https://arxiv.org/abs/2512.13665v1) | [Grab-3D: Detecting AI-Generated Videos from 3D Geometric Temporal Consistency](https://arxiv.org/abs/2512.13665v1) | — | - |
| <a id="study-s028"></a><a id="study-s27"></a>[S27](survey-corpus/2026-08/README.md#s27) | [2025-12](https://arxiv.org/abs/2512.01843v1) | [PhyDetEx: Detecting and Explaining the Physical Plausibility of T2V Models](https://doi.org/10.1007/978-3-032-37098-3_10) | [GitHub](https://github.com/Zeqing-Wang/PhyDetEx) | 2026-09<br>[ECCV 2026](https://doi.org/10.1007/978-3-032-37098-3_10) |
| <a id="study-s029"></a><a id="study-s28"></a>[S28](survey-corpus/2026-08/README.md#s28) | [2025-12](https://arxiv.org/abs/2512.10248v1) | [RobustSora: De-Watermarked Benchmark for Robust AI-Generated Video Detection](https://arxiv.org/abs/2512.10248v2) | — | - |
| <a id="study-s030"></a><a id="study-s29"></a>[S29](survey-corpus/2026-08/README.md#s29) | [2025-12](https://arxiv.org/abs/2512.15693v1) | [Skyra: AI-Generated Video Detection via Grounded Artifact Reasoning](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Skyra_AI-Generated_Video_Detection_via_Grounded_Artifact_Reasoning_CVPR_2026_paper.html) | [GitHub](https://github.com/JoeLeelyf/Skyra) | 2026-06<br>[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Skyra_AI-Generated_Video_Detection_via_Grounded_Artifact_Reasoning_CVPR_2026_paper.html) |
| <a id="study-s031"></a><a id="study-s30"></a>[S30](survey-corpus/2026-08/README.md#s30) | [2026-01](https://arxiv.org/abs/2601.21408v1) | [MPF-Net: Exposing High-Fidelity AI-Generated Video Forgeries via Hierarchical Manifold Deviation and Micro-Temporal Fluctuations](https://arxiv.org/abs/2601.21408v2) | — | - |
| <a id="study-s032"></a><a id="study-s31"></a>[S31](survey-corpus/2026-08/README.md#s31) | [2026-02](https://arxiv.org/abs/2602.17260v1) | [EA-Swin: An Embedding-Agnostic Swin Transformer for AI-Generated Video Detection](https://arxiv.org/abs/2602.17260v2) | — | - |
| <a id="study-s033"></a><a id="study-s32"></a>[S32](survey-corpus/2026-08/README.md#s32) | [2026-02](https://arxiv.org/abs/2602.08828v1) | [VideoVeritas: AI-Generated Video Detection via Perception Pretext Reinforcement Learning](https://proceedings.mlr.press/v306/tan26b.html) | [GitHub](https://github.com/EricTan7/VideoVeritas) | 2026-07<br>[ICML 2026](https://proceedings.mlr.press/v306/tan26b.html) |
| <a id="study-s034"></a><a id="study-s33"></a>[S33](survey-corpus/2026-08/README.md#s33) | [2026-03](https://arxiv.org/abs/2603.15026v1) | [Training-Free Detection of Generated Videos via Spatial-Temporal Likelihoods](https://openaccess.thecvf.com/content/CVPR2026/html/Hayun_Training-free_Detection_of_Generated_Videos_via_Spatial-Temporal_Likelihoods_CVPR_2026_paper.html) | [Project](https://omerbenhayun.github.io/stall-video) | 2026-06<br>[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Hayun_Training-free_Detection_of_Generated_Videos_via_Spatial-Temporal_Likelihoods_CVPR_2026_paper.html) |
| <a id="study-s035"></a><a id="study-s34"></a>[S34](survey-corpus/2026-08/README.md#s34) | [2026-03](https://openaccess.thecvf.com/content/WACV2026/html/Brokman_Training-free_Detection_of_Text-to-video_Generations_via_Over-coherence_WACV_2026_paper.html)† | [Training-Free Detection of Text-to-Video Generations via Over-Coherence](https://openaccess.thecvf.com/content/WACV2026/html/Brokman_Training-free_Detection_of_Text-to-video_Generations_via_Over-coherence_WACV_2026_paper.html) | — | 2026-03<br>[WACV 2026](https://openaccess.thecvf.com/content/WACV2026/html/Brokman_Training-free_Detection_of_Text-to-video_Generations_via_Over-coherence_WACV_2026_paper.html) |
| <a id="study-s036"></a><a id="study-s35"></a>[S35](survey-corpus/2026-08/README.md#s35) | [2026-04](https://arxiv.org/abs/2604.04029v1) | [ATSS: Detecting AI-Generated Videos via Anomalous Temporal Self-Similarity](https://arxiv.org/abs/2604.04029v1) | [GitHub](https://github.com/hwang-cs-ime/ATSS) | - |
| <a id="study-s037"></a><a id="study-s36"></a>[S36](survey-corpus/2026-08/README.md#s36) | [2026-04](https://arxiv.org/abs/2604.16987v1) | [DVAR: Adversarial Multi-Agent Debate for Video Authenticity Detection](https://doi.org/10.1145/3767308.3836490) | — | 2026 (month unverified)<br>[ACM Multimedia 2026](https://doi.org/10.1145/3767308.3836490) |
| <a id="study-s038"></a><a id="study-s37"></a>[S37](survey-corpus/2026-08/README.md#s37) | [2026-04](https://arxiv.org/abs/2604.01654v1) | [Moiré Video Authentication: A Physical Signature Against AI Video Generation](https://doi.org/10.1007/978-3-032-37152-2_14) | — | 2026-10<br>[ECCV 2026](https://doi.org/10.1007/978-3-032-37152-2_14) |
| <a id="study-s039"></a><a id="study-s38"></a>[S38](survey-corpus/2026-08/README.md#s38) | [2026-04](https://iclr.cc/virtual/2026/poster/10008992)† | [Preserving Forgery Artifacts: AI-Generated Video Detection at Native Scale](https://iclr.cc/virtual/2026/poster/10008992) | — | 2026-04<br>[ICLR 2026](https://iclr.cc/virtual/2026/poster/10008992) |
| <a id="study-s040"></a><a id="study-s39"></a>[S39](survey-corpus/2026-08/README.md#s39) | [2026-05](https://arxiv.org/abs/2605.06912v1) | [Advancing Reliable Synthetic Video Detection: Insights from the SAFE Challenge](https://doi.org/10.1016/j.fsidi.2026.302120) | — | 2026 (month unverified)<br>[Forensic Science International: Digital Investigation 2026](https://doi.org/10.1016/j.fsidi.2026.302120) |
| <a id="study-s041"></a><a id="study-s40"></a>[S40](survey-corpus/2026-08/README.md#s40) | [2026-05](https://arxiv.org/abs/2605.17133v1) | [CAM-VFD: Cross-Attention Multimodal Video Forgery Detection](https://arxiv.org/abs/2605.17133v1) | [GitHub](https://github.com/Hoda-Osama/CAM-VFD) | - |
| <a id="study-s042"></a><a id="study-s41"></a>[S41](survey-corpus/2026-08/README.md#s41) | [2026-05](https://arxiv.org/abs/2605.00630v1) | [CMTA: Leveraging Cross-Modal Temporal Artifacts for Generalizable AI-Generated Video Detection](https://arxiv.org/abs/2605.00630v1) | [GitHub](https://github.com/hwang-cs-ime/CMTA) | - |
| <a id="study-s043"></a><a id="study-s42"></a>[S42](survey-corpus/2026-08/README.md#s42) | [2026-05](https://arxiv.org/abs/2606.00101v1) | [CoCoVideo: The High-Quality Commercial-Model-Based Contrastive Benchmark for AI-Generated Video Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_CoCoVideo_The_High-Quality_Commercial-Model-Based_Contrastive_Benchmark_for_AI-Generated_Video_Detection_CVPR_2026_paper.html) | [GitHub](https://github.com/DonoToT/CoCoVideo) | 2026-06<br>[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_CoCoVideo_The_High-Quality_Commercial-Model-Based_Contrastive_Benchmark_for_AI-Generated_Video_Detection_CVPR_2026_paper.html) |
| <a id="study-s044"></a><a id="study-s43"></a>[S43](survey-corpus/2026-08/README.md#s43) | [2026-05](https://arxiv.org/abs/2605.05895v1) | [Detecting AI-Generated Videos with Spiking Neural Networks](https://arxiv.org/abs/2605.05895v2) | — | - |
| <a id="study-s045"></a><a id="study-s44"></a>[S44](survey-corpus/2026-08/README.md#s44) | [2026-05](https://arxiv.org/abs/2605.17311v1) | [SpecSem-Net: Integrating Spectral and Semantic Features for Robust AI-Generated Video Detection](https://arxiv.org/abs/2605.17311v1) | — | - |
| <a id="study-s046"></a><a id="study-s45"></a>[S45](survey-corpus/2026-08/README.md#s45) | [2026-05](https://arxiv.org/abs/2605.21977v1) | [Video as Natural Augmentation: Towards Unified AI-Generated Image and Video Detection](https://arxiv.org/abs/2605.21977v1) | — | - |
| <a id="study-s047"></a><a id="study-s46"></a>[S46](survey-corpus/2026-08/README.md#s46) | [2026-06](https://arxiv.org/abs/2606.31004v1) | [Auditing Generalization in AI-Generated Video Detection: A Six-Control Protocol and the VidAudit Toolkit](https://arxiv.org/abs/2606.31004v1) | — | - |
| <a id="study-s048"></a><a id="study-s47"></a>[S47](survey-corpus/2026-08/README.md#s47) | [2026-06](https://arxiv.org/abs/2606.04706v1) | [ReConFuse: Reconstruction-Error Guided Semantic Fusion for AI-Generated Video Detection](https://arxiv.org/abs/2606.04706v1) | — | - |
| <a id="study-s049"></a><a id="study-s48"></a>[S48](survey-corpus/2026-08/README.md#s48) | [2026-06](https://arxiv.org/abs/2606.16742v1) | [Revealing Artifacts via Noise Amplification: A Novel Perspective for AI-Generated Video Detection](https://arxiv.org/abs/2606.16742v1) | — | - |
| <a id="study-s050"></a><a id="study-s49"></a>[S49](survey-corpus/2026-08/README.md#s49) | [2026-06](https://doi.org/10.1145/3785353.3815083)† | [Seeing the Unseen: Enhancing Synthetic Video Detector Transferability to New AI Video Generation Models via Virtual Generators](https://doi.org/10.1145/3785353.3815083) | — | 2026-06<br>[IH&MMSec 2026](https://doi.org/10.1145/3785353.3815083) |
| <a id="study-s051"></a><a id="study-s50"></a>[S50](survey-corpus/2026-08/README.md#s50) | [2026-07](https://proceedings.mlr.press/v306/zhu26ap.html)† | [Beyond Pixels: Mining Compressed Domain Artifacts for Efficient AI-Generated Video Detection](https://proceedings.mlr.press/v306/zhu26ap.html) | — | 2026-07<br>[ICML 2026](https://proceedings.mlr.press/v306/zhu26ap.html) |
| <a id="study-s052"></a><a id="study-s51"></a>[S51](survey-corpus/2026-08/README.md#s51) | [2026-07](https://arxiv.org/abs/2607.13234v1) | [Continuously Evolving Deepfake Detection: An Architecture and Public-Benchmark Evaluation of a Dynamic Detection System](https://arxiv.org/abs/2607.13234v1) | — | - |
| <a id="study-s053"></a><a id="study-s52"></a>[S52](survey-corpus/2026-08/README.md#s52) | [2026-07](https://arxiv.org/abs/2607.00948v1) | [Dataset Biases and Shortcut Learning in Motion-Based AI-Generated Video Detection](https://arxiv.org/abs/2607.00948v1) | — | - |
| <a id="study-s054"></a><a id="study-s53"></a>[S53](survey-corpus/2026-08/README.md#s53) | [2026-07](https://arxiv.org/abs/2607.04607v1) | [G2VD: Generalizable AI-Generated Video Detection via Counterfactual Intervention and Causal Disentanglement](https://arxiv.org/abs/2607.04607v2) | [GitHub](https://github.com/DMOSCAR-98/G2VD) | - |
| <a id="study-s055"></a><a id="study-s54"></a>[S54](survey-corpus/2026-08/README.md#s54) | [2026-07](https://proceedings.mlr.press/v306/li26be.html)† | [Hermes: An Evidence-Driven Agentic Framework for Trustworthy and Explainable AI-Generated Video Detection](https://proceedings.mlr.press/v306/li26be.html) | — | 2026-07<br>[ICML 2026](https://proceedings.mlr.press/v306/li26be.html) |
| <a id="study-s056"></a><a id="study-s55"></a>[S55](survey-corpus/2026-08/README.md#s55) | [2026-07](https://arxiv.org/abs/2607.25543v1) | [Less is More: Modality-Decoupling for General AIGC Audio-Video Detection](https://arxiv.org/abs/2607.25543v1) | [GitHub](https://github.com/tuffy-studio/DAV-Det) | - |
| <a id="study-s057"></a><a id="study-s56"></a>[S56](survey-corpus/2026-08/README.md#s56) | [2026-07](https://proceedings.mlr.press/v306/fang26s.html)† | [Real Data Lies: Unveiling and Closing the Quality Shortcut in Generalizable AI-Generated Video Detection](https://proceedings.mlr.press/v306/fang26s.html) | — | 2026-07<br>[ICML 2026](https://proceedings.mlr.press/v306/fang26s.html) |
| <a id="study-s058"></a><a id="study-s57"></a>[S57](survey-corpus/2026-08/README.md#s57) | [2026-07](https://arxiv.org/abs/2607.15321v1) | [Rethinking the Readout: Unlocking Video Backbones for AI-Generated Video Detection](https://arxiv.org/abs/2607.15321v1) | [Code](https://anonymous.4open.science/r/PVP-81B3/) | - |
| <a id="study-s059"></a><a id="study-s58"></a>[S58](survey-corpus/2026-08/README.md#s58) | [2026-07](https://arxiv.org/abs/2607.03069v1) | [SafeGuard: A Multi-Agent Perception-Reasoning Framework for Social-Risk AI-Generated Video Detection](https://doi.org/10.1007/978-3-032-37029-7_33) | [GitHub](https://github.com/williamw99/SafeGuard) | 2026-09<br>[ECCV 2026](https://doi.org/10.1007/978-3-032-37029-7_33) |
| <a id="study-s060"></a><a id="study-s59"></a>[S59](survey-corpus/2026-08/README.md#s59) | [2026-07](https://arxiv.org/abs/2607.02886v1) | [SPLIT: Training-Free AI-Generated and Partially Edited Video Detection via Spatial Patch-Level Incoherence and Temporal Roughness](https://doi.org/10.1007/978-3-032-37429-5_29) | [GitHub](https://github.com/mldljyh/SPLIT) | 2026-09<br>[ECCV 2026](https://doi.org/10.1007/978-3-032-37429-5_29) |
| <a id="study-s061"></a><a id="study-s60"></a>[S60](survey-corpus/2026-08/README.md#s60) | [2026-08](https://github.com/ai-safety-workshop-ijcai2026/ai-safety-workshop-ijcai2026.github.io/commit/78e72e1ce5ecdec4a25a8168a033d1ddf237e8e9) | [GEF-VA: Gated Evidence Fusion for General AI-Generated Video-Audio Detection](https://raw.githubusercontent.com/ai-safety-workshop-ijcai2026/ai-safety-workshop-ijcai2026.github.io/78e72e1ce5ecdec4a25a8168a033d1ddf237e8e9/pdf/GEF-VA_Gated_Evidence_Fusion_for_General_AI-Generated_Video-Audio_Detection.pdf) | — | - |
| <a id="study-s062"></a><a id="study-s61"></a>[S61](survey-corpus/2026-08/README.md#s61) | [2026-08](https://github.com/ai-safety-workshop-ijcai2026/ai-safety-workshop-ijcai2026.github.io/commit/78e72e1ce5ecdec4a25a8168a033d1ddf237e8e9) | [Modality-Specific Latent Realness Modeling for General AI-Generated Audio-Video Detection](https://raw.githubusercontent.com/ai-safety-workshop-ijcai2026/ai-safety-workshop-ijcai2026.github.io/78e72e1ce5ecdec4a25a8168a033d1ddf237e8e9/pdf/Modality-Specific_Latent_Realness_Modeling_for_General_AI-Generated_Audio-Video_Detection.pdf) | — | - |
| <a id="study-s063"></a><a id="study-s62"></a>[S62](survey-corpus/2026-08/README.md#s62) | [2026-08](https://github.com/ai-safety-workshop-ijcai2026/ai-safety-workshop-ijcai2026.github.io/commit/78e72e1ce5ecdec4a25a8168a033d1ddf237e8e9) | [MVADetector: Modality-Specific Manifold Contrastive Learning for General AIGC Audio-Video Detection](https://raw.githubusercontent.com/ai-safety-workshop-ijcai2026/ai-safety-workshop-ijcai2026.github.io/78e72e1ce5ecdec4a25a8168a033d1ddf237e8e9/pdf/MVADETECTOR_Modality-Specific_Manifold_Contrastive_Learning_for_General_AIGC_Audio-Video_Detection.pdf) | — | - |
| <a id="study-s064"></a><a id="study-s63"></a>[S63](survey-corpus/2026-08/README.md#s63) | [2026-08](https://github.com/ai-safety-workshop-ijcai2026/ai-safety-workshop-ijcai2026.github.io/commit/78e72e1ce5ecdec4a25a8168a033d1ddf237e8e9) | [Sparse Visual Expert Activation and Structured Fusion for AI-Generated Audio-Video Detection](https://raw.githubusercontent.com/ai-safety-workshop-ijcai2026/ai-safety-workshop-ijcai2026.github.io/78e72e1ce5ecdec4a25a8168a033d1ddf237e8e9/pdf/Sparse_Visual_Expert_Activation_and_Structured_Fusion_for_AI-Generated_Audio-Video_Detection.pdf) | — | - |
| <a id="study-s065"></a><a id="study-s64"></a>[S64](survey-corpus/2026-08/README.md#s64) | [2026-08](https://arxiv.org/abs/2608.01334v1) | [SphereVideo: Prototype-Anchored Hyperspherical Boundary for Continual AI-Generated Video Detection](https://doi.org/10.1145/3767308.3835218) | — | 2026 (month unverified)<br>[ACM Multimedia 2026](https://doi.org/10.1145/3767308.3835218) |
| <a id="study-s066"></a><a id="study-s65"></a>[S65](survey-corpus/2026-08/README.md#s65) | [2026-08](https://arxiv.org/abs/2608.11201v1) | [VidForensics-M1: Meta-Detection Reinforcement Learning with Verifiable Temporal Grounding for AI-Generated Video Forensics](https://arxiv.org/abs/2608.11201v1) | — | - |
| <a id="living-updates"></a><a id="additional-resources"></a><a id="post-cutoff-methods"></a><a id="update-u001"></a>[U001](living-updates/README.md#u001) | [2026-09](https://arxiv.org/abs/2609.00742v1) | [Mind the Rift: Cross-Scale Coupling Mismatch for AI-Generated Video Detection](https://arxiv.org/abs/2609.00742v1) | [Code](https://github.com/Litsay/RIFT) | 2026-11<br>[ACM Multimedia 2026](https://doi.org/10.1145/3767308.3835693) |
| <a id="new-benchmarks"></a><a id="update-b001"></a>[B001](living-updates/README.md#b001) | [2026-09](https://arxiv.org/abs/2609.07369v1) | [DF26: We Cannot Tell Fake From Real Anymore](https://arxiv.org/abs/2609.07369v2) | [Dataset](https://huggingface.co/datasets/DF26/DF26) | - |
| <a id="update-u002"></a>[U001](living-updates/README.md#u002) | [2026-09](https://arxiv.org/abs/2609.15562v1) | [PIVOT: Physics-Grounded Verification for AI-Generated Audio-Video Detection](https://arxiv.org/abs/2609.15562v1) | - | - |
| <a id="update-u003"></a>[U002](living-updates/README.md#u003) | [2026-09](https://arxiv.org/abs/2609.25775v1) | [TRACE: Trajectory Representation and Consistency Estimation for AI-Generated Video Detection](https://arxiv.org/abs/2609.25775v1) | - | - |
| <a id="update-u004"></a>[U003](living-updates/README.md#u004) | [2026-10](https://arxiv.org/abs/2610.06378v1) | [MTOR: Generalizable AI-Generated Video Detection with Multimodal Semantics and Temporal Over-Regularity](https://arxiv.org/abs/2610.06378v1) | [Project; code pending](https://github.com/hwang-cs-ime/MTOR) | - |
| <a id="update-u005"></a>[U004](living-updates/README.md#u005) | [2026-10](https://arxiv.org/abs/2610.30866v1) | [Verus-Insight: Towards Explainable Artifact Detection in AI-Generated Videos](https://arxiv.org/abs/2610.30866v2) | [Code](https://github.com/zhangzhuoran997997/Verus-Insight) · [Project](https://verus-team.github.io/Verus-Insight-Preview/) | - |
| <a id="update-u006"></a>[U005](living-updates/README.md#u006) | [2026-10](https://arxiv.org/abs/2610.35148v1) | [Temporal Slice Learning for AI-Generated Video Detection with 400× Fewer FLOPs](https://arxiv.org/abs/2610.35148v1) | [Project; code not released](https://shangwei5.github.io/TSC-Net/) | - |
| <a id="update-u007"></a>[U006](living-updates/README.md#u007) | [2026-11](https://www.ffspub.com/index.php/jicn/article/view/159) | [Semantic-Aware Contrasting with Explicitly Disentangled Representations for AI-Generated Video Detection](https://www.ffspub.com/index.php/jicn/article/view/159) | - | 2026-11<br>[Journal of Intelligent Computing and Networking 2(4)](https://doi.org/10.64509/jicn.24.159) |
| <a id="update-u008"></a>[U007](living-updates/README.md#u008) | [2026-11](https://arxiv.org/abs/2611.21114v1) | [VAE Rhythm: Temporal Decoding Traces for AI-Generated Video Detection](https://arxiv.org/abs/2611.21114v1) | [Code](https://github.com/showlab/vae-rhythm) · [Project](https://showlab.github.io/vae-rhythm/) | - |
| <a id="update-u009"></a>[U008](living-updates/README.md#u009) | [2026-11](https://arxiv.org/abs/2611.21373v1) | [WeVisForensics: Self-Evolving Agent for Omni AI-Generated Video Detection](https://arxiv.org/abs/2611.21373v1) | [Code](https://github.com/Tencent/WeVisForensics) · [Project](https://tencent.github.io/WeVisForensics/) | - |
| <a id="update-u010"></a>[U009](living-updates/README.md#u010) | [2026-11](https://arxiv.org/abs/2611.22996v1) | [The Rhythm of Generated Video: Latent Chunking Leaves Periodic Traces in Compressed Bitstreams](https://arxiv.org/abs/2611.22996v1) | - | - |
| <a id="update-u011"></a>[U010](living-updates/README.md#u011) | [2026-11](https://arxiv.org/abs/2611.26116v1) | [Learning Reconstruction Errors as Spatiotemporal Evidence for AI-Generated Video Detection](https://arxiv.org/abs/2611.26116v1) | - | - |

<a id="detection-strategies"></a>
<a id="research-papers"></a>

## Detection strategies

The tables below group the 65 retained studies by their primary contribution in the survey. Click a paper name to return to its full entry; hybrid methods may draw on several evidence types.

<a id="detection-paradigms"></a>
<div align="center">
  <a href="assets/problem_definition.pdf"><img src="assets/problem_definition.png" alt="Traditional and explainable AIGV detection paradigms from the current manuscript: inputs, detectors and learning, authenticity verdicts, and structured forensic evidence" width="1100"></a>
  <p><em>Traditional and explainable AIGV detection paradigms from the current manuscript (Figure 2). Click the image for the original PDF.</em></p>
</div>

<a id="anomaly-taxonomy"></a>
<a id="detailed-artifact-taxonomy"></a>
[Detailed anomaly descriptions](docs/anomaly-taxonomy.md).

<a id="statistical-detection"></a>
### Statistical signal-based detection

#### Residual-based approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S7 | [Turns Out I’m Not Real](#study-s7) | Combines RGB and diffusion-reconstruction evidence with temporal modeling. |
| S9 | [MM-Det](#study-s9) | VQ-VAE reconstruction cues and multimodal forgery representations. |
| S47 | [ReConFuse](#study-s47) | Signed reconstruction residuals from a wavelet-flow VAE with semantic fusion. |
| S50 | [STREAM](#study-s50) | Compressed-domain motion and prediction residuals with reference-frame features. |

#### Pixel- and frequency-domain approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S3 | [Beyond Deepfake Images](#study-s3) | Denoising residuals and Fourier-spectrum traces of synthetic video. |
| S16 | [WaveRep](#study-s16) | Forensic wavelet representations and frequency-oriented augmentation. |
| S44 | [SpecSem-Net](#study-s44) | Semantic-guided spectral denoising and frequency–semantic fusion. |
| S48 | [Noise Amplification](#study-s48) | Amplifies weak low-order pixel-bit-plane evidence for video discrimination. |

#### Optical flow-based approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S2 | [AIGVDet](#study-s2) | RGB appearance and optical-flow evidence in a dual-stream detector. |
| S5 | [DuB3D / GenVidDet](#study-s5) | Fuses explicit optical flow and appearance/spatiotemporal representations. |
| S20 | [Optical Flow Residuals](#study-s20) | Optical-flow residuals and spatiotemporal consistency. |

#### Implicit temporal sequence-based approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S4 | [DeMamba / GenVideo](#study-s4) | Mamba-based spatial and temporal feature interaction; also introduces GenVideo. |
| S31 | [EA-Swin](#study-s31) | Factorized temporal window attention over pretrained embeddings. |
| S43 | [MAST](#study-s43) | Pseudo-event temporal residuals and semantic feature aggregation. |
| S59 | [SPLIT](#study-s59) | Patch incoherence and temporal roughness; training-free scoring. |
| S33 | [STALL / ComGenVid](#study-s33) | Likelihoods of frame features and temporal differences under real-video statistics. |
| S34 | [Over-Coherence](#study-s34) | Training-free scoring of excessive inter-frame coherence. |

<a id="physical-detection"></a>
### Explicit physical prior-based detection

#### Dynamics and trajectory-based approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S19 | [D3](#study-s19) | Second-order temporal differences of pretrained frame features; training-free. |
| S23 | [NSG / NSGVD](#study-s23) | Probability-flow conservation and normalized spatiotemporal gradients. |
| S17 | [ReStraV](#study-s17) | Perceptual straightness and geometry of pretrained representation trajectories. |

#### 3D geometric-based approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S8 | [What Matters / L3DE](#study-s8) | Appearance, motion, and monocular-depth experts for learned geometric evaluation. |
| S26 | [Grab-3D](#study-s26) | Vanishing-point trajectories and 3D geometric temporal consistency. |
| S40 | [CAM-VFD](#study-s40) | Depth/geometric cues integrated with appearance and motion through cross-attention. |

<a id="semantic-detection"></a>
### Semantic and logical reasoning-based detection

#### Semantic feature extraction-based approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S1 | [DeCoF](#study-s1) | Frozen CLIP frame embeddings with a lightweight temporal Transformer. |
| S6 | [Temporal Defect Detector](#study-s6) | Pretrained BEiT features for local motion and global appearance changes. |
| S12 | [Advance Fake Video Detection](#study-s12) | Temporally aware frozen video-captioning ViT representations. |
| S10 | [UNITE](#study-s10) | Frozen SigLIP representations with temporal aggregation and attention diversity. |
| S25 | [SemaDet](#study-s25) | Global semantic Transformer and inter-frame semantic consistency branches. |
| S30 | [MPF-Net](#study-s30) | MetaCLIP-v2 manifold deviations with complementary micro-temporal evidence. |
| S38 | [Native-Scale Detector](#study-s38) | Native-scale video encoding with Qwen2.5-VL to preserve forensic detail. |
| S45 | [VINA](#study-s45) | Image/video representation alignment through supervised contrastive learning. |

#### Multimodal evidence integration approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S21 | [Text-Guided Semantic Enhancement](#study-s21) | Text-guided enrichment of visual forensic representations. |
| S35 | [ATSS](#study-s35) | Visual, textual, and cross-modal temporal self-similarity. |
| S41 | [CMTA](#study-s41) | Coarse and fine temporal evolution of visual–textual alignment. |
| S55 | [DAV-Det](#study-s55) | Separate visual/acoustic evidence extraction followed by decision-level fusion. |
| S61 | [DiFuse](#study-s61) | Modality-specific authenticity features, feature augmentation, and fusion. |
| S60 | [GEF-VA](#study-s60) | Reliability-aware gating of visual and acoustic evidence. |
| S63 | [SparseAVF](#study-s63) | Sparse visual experts, audio detection, and structured posterior fusion. |
| S62 | [MVADetector](#study-s62) | Modality-specific contrastive learning and late audio–visual fusion. |

#### Monolithic MLLM reasoning-based approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S27 | [PhyDetEx / PID](#study-s27) | LoRA-adapted VLM for physical plausibility and explanations; distinct from binary origin detection. |
| S13 | [BusterX](#study-s13) | MLLM reinforcement learning guided by decision correctness and response constraints. |
| S14 | [DAVID-XR1](#study-s14) | Supervised authenticity reasoning with spatial and temporal grounding. |
| S15 | [Ivy-Fake / Ivy-xDetector](#study-s15) | GRPO with accuracy and format supervision for explainable detection. |
| S18 | [BusterX++](#study-s18) | Cross-modal MLLM detection with explicit reasoning-quality rewards. |
| S32 | [VideoVeritas](#study-s32) | Perception-pretext RL with spatiotemporal grounding and object-counting objectives. |
| S29 | [Skyra / ViF-Bench](#study-s29) | Grounded artifact inspection with asymmetric decision and evidence-check rewards. |
| S65 | [VidForensics-M1](#study-s65) | Meta-detection RL and evidence-guided temporal reward redistribution. |
| S24 | [VidGuard-R1](#study-s24) | Reasoning MLLM trained with temporal-artifact and generation-complexity rewards. |
| S22 | [DeepTraceReward](#study-s22) | Fine-tuned MLLMs for human-perceived fakeness, localization, and explanation. |

#### Agentic evidence-guided reasoning-based approaches

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S11 | [LAVID](#study-s11) | Video-conditioned tool selection, evidence acquisition, and prompt refinement. |
| S36 | [DVAR](#study-s36) | Competing natural and generative hypotheses with agentic arbitration. |
| S58 | [SafeGuard / SafeVid](#study-s58) | Perceptual evidence acquisition followed by self-reflective verification. |
| S54 | [Hermes](#study-s54) | Evidence reasoning graphs and multi-role forensic deliberation. |

<a id="deployment-studies"></a>
### Generalization and deployment-oriented studies

These studies are discussed primarily in the manuscript’s generalization, evaluation, and future-direction sections.

#### Training, transfer, continual detection, and selective inference

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S51 | [BitMind Forensics](#study-s51) | Dynamic detection with refreshed data and open adversarial evaluation. |
| S53 | [G2VD](#study-s53) | Counterfactual intervention and causal disentanglement for transfer. |
| S57 | [V-PVP](#study-s57) | Lightweight temporal readout of frozen video-backbone features. |
| S64 | [SphereVideo](#study-s64) | Prototype-anchored boundaries for continual adaptation across generators. |
| S42 | [CoCoVideo / CoCoDetect](#study-s42) | Contrastive detection with confidence-gated escalation to an MLLM. |
| S56 | [Real Data Lies](#study-s56) | Quality matching and data expansion to mitigate real/fake shortcuts. |
| S49 | [Virtual Generators](#study-s49) | Virtual-generator augmentation for transfer to unseen synthesis models. |

<a id="complementary-studies"></a>
### Evaluation and complementary forensic studies

These entries support evaluation, robustness analysis, artifact understanding, or complementary authentication. They are not presented as interchangeable binary real/fake detectors.

#### Evaluation, auditing, artifact recognition, and active authentication

| ID | Paper | Evidence / contribution |
| --- | --- | --- |
| S39 | [SAFE Challenge](#study-s39) | Blind challenge protocols and detector evaluation; not a newly proposed detector. |
| S52 | [Dataset Biases](#study-s52) | Audits motion, sampling, and preprocessing shortcuts in existing detectors. |
| S28 | [RobustSora](#study-s28) | Watermark removal/spoofing benchmark and watermark-aware training augmentation. |
| S46 | [VidAudit / TemporalSpec / XSFF](#study-s46) | Cutoff-era audit protocol with TemporalSpec/XSFF method controls; later revisions differ. |
| S37 | [Moiré Video Authentication](#study-s37) | Active physical authentication using a grating and moiré signature; requires a capture-time setup. |

<a id="datasets"></a>
<a id="benchmarks--datasets"></a>
## Datasets and benchmarks

The **46 dataset and benchmark entries** below follow the current manuscript’s overview table in row order, values, units, and documented availability. They are counted separately from the 65-study survey inventory.

**Year** denotes the first paper or release announcement. **Scale** counts videos unless noted; I, V, and AV denote images, videos, and audiovisual samples. F and R refs. denote generated and authentic reference videos; base videos are counted once across compression versions. **Train / Val / Test** gives documented partition percentages. **R:F** is the real-to-fake ratio (video labels for MVAD). **Res.** is width × height unless noted; **Var.** denotes heterogeneity and **†** preprocessing. **Prompt / R/F Pairs / Reason.** indicate generation conditioning, source/semantic alignment, and forensic explanations. **No** means not documented or provided; **Partial** means limited coverage; **Open** indicates an identified release or research-access procedure. **-** denotes an absent, unreported, or inapplicable value. Method-specific evaluation protocols are excluded.

| Year | Dataset | Scale | Train / Val / Test (%) | R:F | Res. | FPS | Prompt | R/F Pairs | Reason. | Characteristics | Open |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2024 | [GVD](https://github.com/multimediaFor/AIGVDet) | 11,618 | - / - / - | 0:1 | Var. | 8–50 | Yes | No | No | Community-created scenes with varied motion, including water ripples | Yes |
| 2024 | [GVF](https://github.com/LongMa-2025/DeCoF) | 4,820 (core)<br>+ 350 (additional test) | Core: 79.98 / 9.96 / 10.06<br>Additional: - / - / 100 | Core: 1:4<br>Additional: 0:1 | Var. | 4/8/24/30 | Yes | Yes | No | People, animals and objects with actions, fluid motion and lighting changes | Yes |
| 2024 | [GenVideo](https://modelscope.cn/datasets/cccnju/Gen-Video) | 2,314,182 | 99.15 / – / 0.85 | 1:0.89 | Var. | 8–24 | Yes | No | No | People, animals and objects in landscapes and built environments | Yes |
| 2025 | [GenVideo-100K](https://doi.org/10.1007/s11432-024-4894-0) | 200,000 media files | - / - / - | 1:1 | Var. | R: ≈24<br>F: 4–30 | No | No | No | Real and generated clips from a compact GenVideo release | Yes |
| 2024 | [He's Dataset](https://arxiv.org/abs/2405.04133) | 5,000 | 80 / 10 / 10 | 1:4 | - | - | Yes | Yes | No | People and buildings with varied motion across eight spatial groups | No |
| 2024 | [Vahdati's Dataset](https://arxiv.org/abs/2404.15955) | 18,349 | 75.49 / 7.67 / 16.84 | 1:0.82 | Var. | Var. | Partial | No | No | Varied scenes and activities from shared prompts and public clips | Yes |
| 2024 | [GenVidDet](https://arxiv.org/abs/2405.15343) | 2,663,312 | - / - / - | 1:0.82 | Var. | Var. | Yes | No | No | Open-domain web scenes with text- and image-conditioned generation | No |
| 2024 | [CVR](https://arxiv.org/abs/2406.19568) | 15,638 | 88.83 / - / 11.17 | 1:1 | Var. | - | Partial | Yes | No | People and animals in natural, urban and indoor scenes | No |
| 2024 | [DIVID](https://arxiv.org/abs/2406.09601) | 2,826 clip entries | - / - / - | 1:0.99 | - | - | Yes | Yes | No | Source-video scenes with theme- or first-frame-matched generation | No |
| 2024 | [DVF](https://github.com/SparkleXFantasy/MM-Det) | 6,688 listed clips | - / - / - | 1:1.43 | Var. | 7/8/24/30 | Yes | Partial | No | Source scenes recreated from captions or frames, plus online clips | Yes |
| 2024 | [RFRD](https://github.com/SparkleXFantasy/MM-Det) | 5,500 frame–text pairs | - / - / - | 1:1.86<br>(frames) | - | - | No | No | Yes | DVF frames with explanations of color, depth and object artifacts | Yes |
| 2025 | [GenVidBench](https://huggingface.co/datasets/jian-0/GenVidBench/tree/main) | 6,784,490 | 98.97 / - / 1.03 | 1:14.73 | Var. | 4-30 | Yes | Yes | No | People, animals and cartoon/game scenes across locations and actions | Yes |
| 2025 | [VideoDiffusion](https://doi.org/10.1145/3733102.3733129) | 3,018 base videos | 70 / 10 / 20 | 1:5 | 640×360 | 23-60 | Yes | Yes | No | Objects and backgrounds with local edits and season or weather changes | Yes |
| 2025 | [PID](https://github.com/Zeqing-Wang/PhyDetEx) | 3,088 | 83.81 / - / 16.19 | 1:1.14 | Var. | ≈8–30 | Yes | Yes | Yes | Physical interactions contrasting plausible and implausible events | Yes |
| 2025 | [GenBuster-200K](https://huggingface.co/datasets/l8cv/GenBuster-200K) | 200,000 | 100 / - / - | 1:1 | 1024×1024 | 24 | Yes | No | No | People, animals and scenery with realistic, non-cartoon prompts | Yes |
| 2025 | [GenBuster-200K-mini](https://arxiv.org/abs/2505.12620v8) | 9,800 | 100 / - / - | 24:25 | 1024×1024 | 24 | No | No | No | Real and generated clips in a compact video-only collection | Yes |
| 2026 | [GenBuster-Unified](https://arxiv.org/abs/2507.14632v4) | 5,000 I<br>+ 5,000 V | 100 / - / - | 1:1 | V: 1024×1024<br>I: - | V: 24<br>I: - | No | No | No | Real and generated images and videos curated from two parent corpora | Yes |
| 2026 | [GenBuster-Bench](https://arxiv.org/abs/2505.12620v8) | 3,150 | - / - / 100 | 20:43 | 1024×1024 | 24 | Partial | No | No | Human and non-human scenes, including realistic social-media forgeries | Yes |
| 2025 | [GenBuster-Bench++](https://huggingface.co/datasets/l8cv/GenBuster_plusplus) | 2,000 I<br>+ 2,000 V | - / - / 100 | 1:1 | V: 1920×1080<br>I: 1024×1024 | 24 | Yes | No | No | Real-world image/video scenes with realistic synthetic counterparts | Yes |
| 2025 | [Ivy-Fake](https://huggingface.co/datasets/AI-Safeguard/Ivy-Fake) | 196,848 I<br>+ 119,078 V | I: 98.73 / - / 1.27<br>V: 91.64 / - / 8.36 | I: ≈1:1.727<br>V: ≈1:0.985 | Var. | - | No | No | Yes | General image/video content across visual styles, without a scene taxonomy | Yes |
| 2025 | [Hyper-Realistic](https://web.comp.polyu.edu.hk/csajaykr/myhome/papers/IJCB2025.pdf) | 1,088 | - / - / - | 1:1 | H: 360† | - | Partial | Yes | No | People, food, sports and scenery, including interviews and cooking | No |
| 2025 | [ViF-CoT-4K](https://huggingface.co/datasets/JoeLeelyf/ViF-CoT-4K) | 4,034 annotated<br>video records | 100 / - / - | 1:1 | Short: 256† | 8/16/24 | Yes | Yes | Yes | Real-life recordings, TV scenes and semantically matched human actions | Yes |
| 2025 | [ViF-Bench](https://joeleelyf.github.io/Skyra/) | 3,160 video files | - / - / 100 | 165:2,995 | Var. | 16/24 | Yes | Partial | No | Real-life recordings, TV scenes and actions with high-resolution sources | Yes |
| 2025 | [Static AI-Video](https://arxiv.org/pdf/2512.13665) | 5,606 | - / - / - | 1:1.45 | Var. | 8-30 | Yes | Yes | No | Static indoor architecture and objects with camera motion only | No |
| 2025 | [DeepTraceReward](https://huggingface.co/datasets/DeeptraceReward/RewardData) | 6,636 | 80 / 10 / 10 | 1:1 | Var. | 7.53–60 | Yes | No | Partial | People and objects in dynamic scenes without global synthetic distortions | Yes |
| 2025 | [MVAD](https://huggingface.co/datasets/mengxuebobo/MVAD) | 121,000 AV samples | 82.64 / - / 17.36 | 89:32 | Var. | - | Yes | Yes | No | Humans, animals and objects in realistic/anime audiovisual scenes | Yes |
| 2025 | [RobustSora](https://arxiv.org/abs/2512.10248) | 6,500 | 80 / - / 20 | 1:1.17 | - | - | No | No | No | Activities, landscapes and urban scenes with watermark-altered variants | No |
| 2025 | [Video Reality Test](https://video-reality-test.github.io/) | 1,628 | - / - / 100 | 1:10 | Var. | 16-60 | Yes | Partial | No | Hands and objects in ASMR cutting, squeezing and peeling actions | Yes |
| 2025 | [VidGuard-R1](https://github.com/kyoungjunpark/VidGuard-R1) | 140,000 | 92.86 / - / 7.14 | 1:1 | 720×480 | 8 | Yes | Yes | Partial | Source-video scenes matched through first frames and descriptions | Yes |
| 2026 | [15Model-140K](https://iclr.cc/virtual/2026/poster/10008992) | ∼140,000 | 100 / - / - | ≈1:1 | Var. | 6-60 | Yes | No | No | Prompt-described scenes with separately sampled authentic videos | No |
| 2026 | [Magic Videos](https://iclr.cc/virtual/2026/poster/10008992) | 1,874 | - / - / 100 | 1:2.70 | Var. | 15-60 | Yes | Yes | No | Photorealistic landscapes, architecture and interactions with real news clips | Yes |
| 2026 | FVBench | 121,902 | - / - / - | 1:1.05 | - | - | Yes | Partial | No | General video scenes spanning authentic, edited and generated content | Yes |
| 2026 | [GenVideoLens](https://arxiv.org/abs/2603.18625) | 500 | - / - / 100 | 1:4 | Var. | - | No | No | No | People, objects and natural scenes with convincing synthetic motion | No |
| 2026 | [SynthForensics](https://arxiv.org/abs/2602.04939) | 6,815 F<br>+ 1,363 R refs. | 52.82 / 10.27 / 36.90<br>(source IDs) | 1:5 | Var. | 8-24 | Yes | Yes | No | Human subjects with source-matched actions and full-scene synthesis | Yes |
| 2026 | [SAFE Video](https://doi.org/10.1016/j.fsidi.2026.302120) | 6,000 | - / - / 100 | - | Var. | Var. | Partial | Partial | No | Sports, drone and driving scenes with overlays and multi-shot composites | No |
| 2026 | [MintVid](https://www.modelscope.cn/datasets/EricTanh/MintVid) | 4,992 | - / - / 100 | 1:3.45 | Var. | 12-30 | Partial | Partial | No | General scenes, facial gestures and fact-checkable social-media clips | Yes |
| 2026 | [AIGVDBench](https://huggingface.co/datasets/AIGVDBench/AIGVDBench) | >440,000 | Open: 70 / 15 / 15<br>Extra: - / - / 100 | - | Var. | Var. | Yes | Yes | No | People, objects and nature with actions, fluid motion and lighting changes | Yes |
| 2026 | [EA-Video](https://arxiv.org/abs/2602.17260) | 127,054 | 56.88 / 24.38 / 18.74 | ≈1:1.05 | - | - | No | No | No | Web and game scenes, including non-physical game bugs as comparisons | No |
| 2026 | [Wei et al.'s Benchmark](https://arxiv.org/abs/2605.17311) | 38,000 | 94.74 / - / 5.26 | 1:1 | - | - | Partial | Partial | No | Kinetics-derived actions matched by setting and camera descriptions | No |
| 2026 | [HardGVD](https://arxiv.org/abs/2606.16742) | 4,000 | - / - / 100 | 1:1 | Var. | Var. | Yes | No | No | People, plants, vehicles and buildings from difficult content categories | No |
| 2026 | [SafeVid](https://doi.org/10.1007/978-3-032-37029-7_33) | 20,356 collected clips | - / - / - | 1:1 | - | - | Yes | Partial | No | Traffic accidents, protests and riots with social and environmental risks | No |
| 2026 | [Li et al.'s Continual Benchmark](https://doi.org/10.1145/3767308.3835218) | 16,500 (core) | 90 / - / 10 | 1:1 | Var. | 8-30 | Partial | No | No | Diverse real-world and generated scenes without a reported scene taxonomy | No |
| 2026 | [Liu et al.'s Training Set](https://arxiv.org/abs/2608.11201) | 100,000 video samples<br>(before filtering) | - / - / - | 1:1 | - | - | No | Yes | Yes | Human activities with generated segments inserted into authentic clips | No |
| 2026 | [CoCoVideo-26K](https://github.com/DonoToT/CoCoVideo) | 26,000 | 70 / 15 / 15 | 1:1 | Var. | 24-30 | Yes | Yes | No | People, cooking, plants and architecture matched by first frame and text | Yes |
| 2026 | [ComGenVid](https://openaccess.thecvf.com/content/CVPR2026/html/Hayun_Training-free_Detection_of_Generated_Videos_via_Spatial-Temporal_Likelihoods_CVPR_2026_paper.html) | 5,100 | - / - / 100 | 1:2 | Var. | 10–60 | No | No | No | Community-generated scenes with authentic clips sampled from MSVD | Yes |
| 2026 | [New Generations (NG)](https://openaccess.thecvf.com/content/WACV2026/html/Brokman_Training-free_Detection_of_Text-to-video_Generations_via_Over-coherence_WACV_2026_paper.html) | 1,680 | - / - / 100 | 0:1 | Var. | 6.67–96 | Partial | No | No | Community-created synthetic scenes from Civitai, generated videos only | Yes |

<a id="reproducibility"></a>
## Reproducibility

The controlled evaluation in **Section 5.4.2 and Tables 9–10** is documented in the revised manuscript:

- **Benchmark data:** [AIGVDBench](https://huggingface.co/datasets/AIGVDBench/AIGVDBench) provides the benchmark data and original splits. The evaluation-specific subsets are described in Section 5.4.2.
- **Protocol and detector settings:** Section 5.4.2 describes validation, checkpoint selection, and decision thresholds. Appendix C (*Detector Configurations*) reports model initialization, training budgets, frame sampling, preprocessing, and video-level scoring.
- **Evaluation software — planned supplementary release:** Evaluation manifests, detector configurations, threshold-selection and evaluation scripts, and instructions for reproducing Tables 9–10 are planned for submission as Supplementary Software with the revised manuscript. These files are not included in this repository version.

This repository currently hosts the survey's literature collection and illustration assets.

<a id="citation"></a>
## Citation

```bibtex
@unpublished{feng2026aigvsurvey,
  title  = {{AI}-Generated Video Detection: A Comprehensive Survey from Statistical Signals to Semantic Reasoning},
  author = {Feng, Weilun and Li, Yuqi and Duan, Huiran and Tan, Hao and Yin, Xin and Yang, Chuanguang and An, Zhulin and Xu, Yongjun and Wan, Jun and Lei, Zhen and Huang, Tingwen and Tian, Yingli},
  year   = {2026},
  note   = {Manuscript}
}
```
