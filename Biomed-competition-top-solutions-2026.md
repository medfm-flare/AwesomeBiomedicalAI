# 2026 Medical Image Analysis Challenge Top Solutions

## Challenge outline

**Segmentation and anatomical quantification**

- [Fast, Low-resource, Accurate, Robust, and Effectual Medical Image Analysis](#fast-low-resource-accurate-robust-and-effectual-medical-image-analysis-flare)
- [Automated Lesion Segmentation in Whole-Body PET/CT](#automated-lesion-segmentation-in-whole-body-petct-autopet)
- [Segmentation Challenge for Whole Brain Vessel Anatomy: Version 2 with More Labels and Clinical Focus](#segmentation-challenge-for-whole-brain-vessel-anatomy-version-2-with-more-labels-and-clinical-focus-topbrain)
- [Mitral Valve Anatomy Analysis Using Multimodal Imaging Data](#mitral-valve-anatomy-analysis-using-multimodal-imaging-data-mvaa)
- [Universal Multi-Sequence, Multi-Center and Multi-View CMR Segmentation and Quantification Challenge](#universal-multi-sequence-multi-center-and-multi-view-cmr-segmentation-and-quantification-challenge-cmrseg)
- [Self-supervised learning for 3D light-sheet microscopy image segmentation](#self-supervised-learning-for-3d-light-sheet-microscopy-image-segmentation-selma3d)
- [Domain adaptation for solving multivendor retinal optical coherence tomography dependence in deep learning models](#domain-adaptation-for-solving-multivendor-retinal-optical-coherence-tomography-dependence-in-deep-learning-models-da-oct)
- [Generalized Analysis of Vessels in Eye Edition 2](#generalized-analysis-of-vessels-in-eye-edition-2-gave2)
- [Grounding Free-Text Findings to 3D CT Segmentations](#grounding-free-text-findings-to-3d-ct-segmentations-rexgrounding)
- [Peripelvic Fracture Segmentation and Reduction Planning Challenge](#peripelvic-fracture-segmentation-and-reduction-planning-challenge-pengwin)
- [The 4th Semi-supervised Teeth Segmentation Challenge on Metal Artifact Reduction and Beyond](#the-4th-semi-supervised-teeth-segmentation-challenge-on-metal-artifact-reduction-and-beyond-sts)

**Classification, risk prediction and clinical decision support**

- [RSNA Knee Abnormality Detection](#rsna-knee-abnormality-detection)
- [Annotated Multi-Phase Liver Imaging For Artificial Intelligence](#annotated-multi-phase-liver-imaging-for-artificial-intelligence-amplifai)
- [AI for Cardiac Function Estimation, Assessment & Early Prediction of Therapy-Induced Cardiotoxicity from Echocardiography](#ai-for-cardiac-function-estimation-assessment--early-prediction-of-therapy-induced-cardiotoxicity-from-echocardiography-echorisk)
- [Combining HIstology, Medical imaging and molEcular data for medical pRognosis and diAgnosis Agent](#combining-histology-medical-imaging-and-molecular-data-for-medical-prognosis-and-diagnosis-agent-chimera-agent)

**Report generation and clinical information extraction**

- [A Benchmark for Vision–Language Models in Head CT Reporting](#a-benchmark-for-visionlanguage-models-in-head-ct-reporting-headline)
- [Multimodal Text Report Generation for Oral and Dental Image Analysis](#multimodal-text-report-generation-for-oral-and-dental-image-analysis-odin-challenge)
- [Pathologist Reasoning-Guided Report Generation Challenge](#pathologist-reasoning-guided-report-generation-challenge-reg2)
- [Extracting Executable Cohort Definitions for Medical Imaging Research](#extracting-executable-cohort-definitions-for-medical-imaging-research-cohortx)

**Visual question answering and reasoning**

- [Benchmarking Medical Multimodal Large Language Models](#benchmarking-medical-multimodal-large-language-models-medreason)
- [Foreign Object Contextual Understanding for Safe Surgical AI](#foreign-object-contextual-understanding-for-safe-surgical-ai-orena-focus)

**Detection and tracking**

- [Biohub - Cell Tracking During Development](#biohub---cell-tracking-during-development)

**Image synthesis, enhancement and reconstruction**

- [Synthesizing Virtual Contrast-Enhancement in Breast MRI](#synthesizing-virtual-contrast-enhancement-in-breast-mri-mama-synth)
- [A Generalizable Cross-Field MRI Translation and Harmonization Challenge](#a-generalizable-cross-field-mri-translation-and-harmonization-challenge-mrixfields)
- [Digital Phantoms Simulation for Physics-Based Scans Synthesis in Optical Coherence Tomography](#digital-phantoms-simulation-for-physics-based-scans-synthesis-in-optical-coherence-tomography-synthoct)
- [Big Cross-Modal Attenuation Correction Challenge](#big-cross-modal-attenuation-correction-challenge-bic-mac)
- [Towards Clinical Adoption of Ultra-Fast 4D Flow MRI](#towards-clinical-adoption-of-ultra-fast-4d-flow-mri-cmrxrecon2026)

**Radiotherapy dose prediction**

- [Real-time dose calculation in radiotherapy](#real-time-dose-calculation-in-radiotherapy-doserad2026)

**Multi-task image analysis**

- [Multimodal Vessel-Specific Intracranial Aneurysm Classification and Segmentation Challenge](#multimodal-vessel-specific-intracranial-aneurysm-classification-and-segmentation-challenge-topaneu)
- [Transformative Research and Efficient AI Technologies for Multimodal Management of Tuberculosis](#transformative-research-and-efficient-ai-technologies-for-multimodal-management-of-tuberculosis-treat-mmtb)
- [HEad and neCK TumOR Lesion Segmentation, Staging and Prognosis using Multimodal Data](#head-and-neck-tumor-lesion-segmentation-staging-and-prognosis-using-multimodal-data-hecktor)
- [BraTS 2026 Cluster of Challenges](#brats-2026-cluster-of-challenges-brats)
- [Vision-Language Modeling in 3D Medical Imaging](#vision-language-modeling-in-3d-medical-imaging-vlm3d)
- [Foundation Model Challenge for Brain MRI](#foundation-model-challenge-for-brain-mri-fomo26)
- [Endoscopic Vision Challenge 2026](#endoscopic-vision-challenge-2026-endovis)

## Segmentation and anatomical quantification

### Fast, Low-resource, Accurate, Robust, and Effectual Medical Image Analysis [(FLARE)](https://zenodo.org/records/19847954)

#### Task 1-1 · Pan-cancer Segmentation in CT Images

[Final results](https://www.codabench.org/competitions/15553/)

| Date   | First author             | Paper title                                                                                                                                                        | Real DSC | Real NSD | Real AUC-GPU | Perfect GPU | Real Runtime | Perfect Runtime | Code                                                       |
| ------ | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------: | -------: | -----------: | ----------: | -----------: | --------------: | ---------------------------------------------------------- |
| 202610 | Lopamudra Nayak           | [Coarse-Spacing nnU-Net with Tversky Loss for Pan-Cancer CT Segmentation](https://openreview.net/forum?id=Os4tClciJv)                                                 |   0.3394 |   0.2564 |        23949 |        100% |        33.86 |          84.70% | [Code](https://github.com/lophy95/PANSEG_SPI26/tree/main)     |
| 202610 | Evgeniia Przhezdzetskaia   | [PANTHER: PAN-cancer CT Segmentation with Two-tier Healthy-scan Ensemble Rejection](https://openreview.net/attachment?id=w9f1fdcYIb&name=pdf)                        |   0.3842 |   0.3214 |        33065 |          0% |        23.38 |          99.13% | [Code](https://github.com/Jehb4ik/PANTHER-FLARE2026)          |
| 202610 | Luca Pegolotti            | [Pan-cancer Lesion Segmentation in CT under Heterogeneous and Partial Annotation](https://openreview.net/forum?id=q7GnjovcPJ)                                       |   0.4184 |   0.3579 |        47290 |          0% |        30.07 |          97.55% | [Code](https://github.com/Nucleo-Research/omnilesion)         |

#### Task 1-2 · RECIST-to-3D

[Final results](https://www.codabench.org/competitions/15553/)

| Date   | First author  | Paper title | DSC    | NSD    | Runtime | Code |
| ------ | ------------- | ----------- | -----: | -----: | ------: | ---- |
| 202610 | Shashank Yadav | [SESeg-CT: Sparse Ensembles for Automatic and RECIST-Guided Pan-Cancer Lesion Segmentation in CT Images](https://openreview.net/forum?id=sbrp9WtYTl) | 0.7612 | 0.7158 | 45.86 | [Code](https://github.com/xinformatics/miccaiflare2026task1) |
| 202610 | Nicolas Basty | [Development and Deployment of RECIST-Guided CT Pan-Cancer 3D Lesion Segmentation for Radiology Workflows](https://openreview.net/forum?id=2E53svXdTe) | 0.7467 | 0.7066 | 19.98 | [Code](https://github.com/antoniocandito/Recist2Seg_OsiriXgrpc/) |
| 202610 | Yongsheng Pan | [From RECIST Lines to Volumes: Lightweight 3D Lesion Segmentation with Ball-Prior Iterative Refinement](https://openreview.net/forum?id=JYnUy4TNI5) | 0.7273 | 0.6861 | 11.44 | [Code](https://github.com/YaliShanda985/MICCAI-FLARE-2026-Task1-Subtask2) |

#### Task 2 · AutoMSC: Automated Medical Image Segmentation and Classification

[Final results](https://www.codabench.org/competitions/15553/)

| Date   | First author    | Paper title | Mean DSC | Mean NSD | Mean AUROC | Mean Balanced Accuracy | Code |
| ------ | --------------- | ----------- | -------: | -------: | ---------: | ---------------------: | ---- |
| 202610 | Renjun Cai      | [Leveraging Segmentation Representations for Efficient Classification: A Self-Configuring Framework based on nnU-Net](https://openreview.net/forum?id=QgYSRvGu9X) | 0.6831 | 0.7479 | 0.7809 | 0.6142 | [Code](https://github.com/cairenjun916-oss/FLARE2026TASK2) |
| 202610 | Lezhe Chen      | [A Self-Configuring Multi-Task Pipeline for Joint 3D Medical Image Segmentation and Classification in AutoMSC](https://openreview.net/forum?id=B7k6jEuxlB) | 0.6302 | 0.6442 | 0.6841 | 0.5245 | [Code](https://github.com/dowst111/AutoMSC-acce) |
| 202610 | Debapriya Hazra | [Evaluating Self-Configuring Multi-Task Learning for Joint Segmentation and Case-Level Classification of Heterogeneous 3D Medical Images](https://openreview.net/forum?id=tXb1bqy3vU) | 0.6534 | 0.6831 | 0.6370 | 0.4539 | [Code](https://github.com/hazrad-code/MICCAI-FLARE-2026-Task-2-AutoMSC-Challenge-by-Team-TheFlares) |

#### Task 3-2D · Multimodal Medical Image Parsing

[Codabench Awards](https://www.codabench.org/competitions/7151/)

| Date   | First author   | Paper title | Balanced Accuracy | F1 (Classification) | F1 (Detection) | MAE | Runtime (s) | Code |
| ------ | -------------- | ----------- | ----------------: | ------------------: | -------------: | --: | ----------: | ---- |
| 202610 | Taha Sabir     | [Multimodal Medical Image Parsing with Task-Specific Low-Rank Adapters](https://openreview.net/forum?id=3i4CYnXhig) | 0.8585 | 0.5310 | 0.8633 | 18.5286 | 6162 | [Code](https://github.com/TahaSabir0/FLARE26-Hexapus) |
| 202610 | Xiao Luan      | [MedParse: A Task-Specialized Vision-Language Framework for Medical Image Parsing](https://openreview.net/forum?id=ExW7VanPJs) | 0.8204 | 0.5366 | 0.7267 | 15.1703 | 5659 | [Code](https://github.com/tangaii/MedParse) |
| 202610 | Seonghyeon Ahn | [Modality-Wise Vision and Task-Wise Language Adapters for Multi-Task Medical Image Parsing](https://openreview.net/forum?id=guQjhKJrvs) | 0.8313 | 0.4694 | 0.6900 | 19.8822 | 1606 | [Code](https://github.com/BluG02/FLARE-2026-Task-3-2D-Team-AIMHI) |

#### Task 3-3D · Multimodal Medical Image Parsing

[Codabench Awards](https://www.codabench.org/competitions/7151/)

| Date   | First author | Paper title | Global VQA Accuracy | Local VQA Accuracy | GREEN | Runtime | Code |
| ------ | ------------ | ----------- | ------------------: | -----------------: | ----: | ------: | ---- |
| 202610 | Inhwa Son    | [Aligning a 3D CT Vision-Language Model with Task Structure: Prompt Fusion, Chain-Aware Calibration, and Coverage-Complete Reporting](https://openreview.net/forum?id=Kyz5l5KVIu) | 0.3769 | 0.5929 | 0.8222 | 13,130 | [Code](https://github.com/hwm31/FLARE-2026-Task-3-3D-Team-AIMHI) |

### Automated Lesion Segmentation in Whole-Body PET/CT [(AutoPET)](https://autopet-v.grand-challenge.org/)

#### Simulated interaction

[Final results](https://www.autopet.org/autopetv.html#Leaderboard)

| Date   | First author         | Paper title                                                                                                                                                                                                | Dice AUC ↑ | F1 AUC ↑ | Code                                                        |
| ------ | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | --------- | ----------------------------------------------------------- |
| 202610 | Libo Zhang           | [Three-Phase Scribble-Adaptive Curriculum Learning for autoPETV Grand Challenge](https://www.autopet.org/docu/autopetv/LiboZhang_Report.pdf)                                                                | 0.68        | 0.65      | [Code](https://github.com/Libo1023/autoPETV-Curriculum)      |
| 202610 | Yixin Chen           | [CYX-AI: Local Action Prediction and Topology-Constrained Updates for Interactive Whole-Body PET/CT Lesion Segmentation](https://www.autopet.org/docu/autopetv/CYX-AI_autoPETV_Preprint_Final.pdf)          | 0.62        | 0.60      | [Code](https://github.com/YixinChen-AI/autopet-v)            |
| 202608 | Pablo Lozano-Jimenez | [Anatomy-Aware Promptable Segmentation with Online Interactive Training for AUTOPET V](https://www.autopet.org/docu/autopetv/UAM_team_2608.28461v1.pdf)                                                     | 0.64        | 0.59      | [Code](https://github.com/BiometricsAI/AUTOPET_V_submission) |
| 202610 | Baidu Li             | [FightTumor: Scribble-to-Point Adaptation with a Two-Checkpoint DKFZ Ensemble for autoPET V](https://www.autopet.org/docu/autopetv/FightTumor_autopetv_fighttumor_dkfz_2fold_tta_technical_description.pdf) | 0.65        | 0.59      | [Code](https://github.com/Bardli/autopetv-scribble-to-point) |

#### Clinician-driven interaction

[Final results](https://www.autopet.org/autopetv.html#Leaderboard)

| Date   | First author   | Paper title                                                                                                                                                                                                | Dice AUC, reader 1 ↑ | Dice AUC, reader 2 ↑ | F1 AUC, reader 1 ↑ | F1 AUC, reader 2 ↑ | Code                                                                         |
| ------ | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | --------------------- | ------------------- | ------------------- | ---------------------------------------------------------------------------- |
| 202610 | Mohammad Agwan | [Tracer Adaptive LesionLocator Ensemble](https://www.autopet.org/docu/autopetv/Marchmello01_Tracer-Adaptive-LesionLocator-Ensemble-preprint.pdf)                                                            | 0.65                  | 0.64                  | 0.57                | 0.62                | [Code](https://github.com/marchmello1/Tracer-Adaptive-LesionLocator-Ensemble) |
| 202610 | Libo Zhang     | [Three-Phase Scribble-Adaptive Curriculum Learning for autoPETV Grand Challenge](https://www.autopet.org/docu/autopetv/LiboZhang_Report.pdf)                                                                | 0.64                  | 0.64                  | 0.60                | 0.63                | [Code](https://github.com/Libo1023/autoPETV-Curriculum)                       |
| 202610 | Baidu Li       | [FightTumor: Scribble-to-Point Adaptation with a Two-Checkpoint DKFZ Ensemble for autoPET V](https://www.autopet.org/docu/autopetv/FightTumor_autopetv_fighttumor_dkfz_2fold_tta_technical_description.pdf) | 0.67                  | 0.67                  | 0.55                | 0.59                | [Code](https://github.com/Bardli/autopetv-scribble-to-point)                  |

### Segmentation Challenge for Whole Brain Vessel Anatomy: Version 2 with More Labels and Clinical Focus [(TopBrain)](https://topbrain2026.grand-challenge.org/)

#### TA36 · Brain vessel segmentation

[Final results](https://topbrain2026.grand-challenge.org/evaluation/finaltest-ta36-seg/leaderboard/)

| Date   | First author | Paper title | Dice ↑        | clDice ↑      | B0 error ↓    | HD95 ↓          | Code                                                        |
| ------ | ------------ | ----------- | -------------- | -------------- | -------------- | ---------------- | ----------------------------------------------------------- |
| 202608 | —           | —          | 0.814 ± 0.046 | 0.866 ± 0.049 | 0.670 ± 0.157 | 15.674 ± 11.674 | [Code](https://zenodo.org/records/21959166) (TA36 container) |

### Mitral Valve Anatomy Analysis Using Multimodal Imaging Data [(MVAA)](https://mwm2026.github.io/mvaa)

#### Overall · CT, 3D echocardiography and surgical video

[Hidden-test metrics](https://www.codabench.org/competitions/17301/#/results-tab) · [Official awards](https://mwm2026.github.io/mvaa#certificates)

The organizers published the normalized overall scores under *Preliminary Results*. The DSC columns report raw hidden-test performance.

| Date | First author | Paper title | Normalized overall score ↑ | CT DSC ↑ | 3D echo DSC ↑ | Surgical video DSC ↑ | Code |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 202609 | Han Wu | [MVAA-UniSeg: A Query-Conditioned Universal Model with Modality-Specific Experts for Mitral Valve Segmentation](https://papers.miccai.org/miccai-2026-sat/MVAA_069.html) | 94.07 | 0.8536 | 0.9002 | 0.8501 | [Code](https://github.com/Fitz-Fitz/MVAA-UniSeg) |
| 202609 | Jie Xu | [From CT to Surgical Video: Robust Mitral Valve Segmentation across Multimodal Clinical Imaging](https://papers.miccai.org/miccai-2026-sat/MVAA_022.html) | 92.59 | 0.8462 | 0.8608 | 0.8546 | NA |
| 202609 | Matej Gazda | [Geometry-Aware and Semi-Supervised Ensembles for Multimodal Mitral Valve Segmentation](https://papers.miccai.org/miccai-2026-sat/MVAA_099.html) | 90.12 | 0.8494 | 0.8583 | 0.8386 | NA |

### Universal Multi-Sequence, Multi-Center and Multi-View CMR Segmentation and Quantification Challenge [(CMRSeg)](https://mwm2026.github.io/cmr-multi)

[Codabench · Leaderboard](https://www.codabench.org/competitions/15533/) · [Official awards](https://mwm2026.github.io/cmr-multi#certificates)

| Date | First author | Paper title | Final score ↑ | Cine weighted score ↑ | LGE weighted score ↑ | Code |
| --- | --- | --- | --- | --- | --- | --- |
| 202609 | Abdul Qayyum | [CardioMix: A Unified Framework for Multi-Sequence and Multi-View Cardiac MRI Segmentation](https://papers.miccai.org/miccai-2026-sat/CMRSeg_026.html) | 0.74 | 0.71 | 0.76 | NA |
| 202609 | Yixin Chen | [Acquisition-Structured nnU-Net Ensembles for Multi-Sequence Cardiac MRI Segmentation and Quantification](https://papers.miccai.org/miccai-2026-sat/CMRSeg_018.html) | 0.72 | 0.70 | 0.75 | NA |
| 202609 | Minh Nhat Trinh | [NATA-Net: A Network with Adaptive Task-Aware Heads for Universal Cardiac MRI Segmentation](https://papers.miccai.org/miccai-2026-sat/CMRSeg_009.html) | 0.71 | 0.69 | 0.73 | [Code](https://github.com/QBioImaging/CMRSEG_Challenge) |

### Self-supervised learning for 3D light-sheet microscopy image segmentation [(SELMA3D)](https://yingchen7.github.io/SELMA3D-2026.github.io/Home.html)

#### Task 1 · Fixed-data self-supervised learning

[Final results](https://selma3d2026.grand-challenge.org/evaluation/final-test-phase-task-1-with-ssl/leaderboard/)

| Date   | First author    | Paper title                                                                                                                                                                                                                                                                                                                                  | Isolated DSC ↑  | Isolated PQ ↑   | Contiguous DSC ↑ | Contiguous clDice ↑ | Code |
| ------ | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ---------------- | ----------------- | -------------------- | ---- |
| 202610 | Qiaoli Li       | [SparK Self-Supervised Pre-training for 3D Light-Sheet Microscopy Segmentation in SELMA3D2026](https://grand-challenge.org/media/evaluation-supplementary/852/8a00eb87-9d34-42a3-a6bc-40b575792706/SparK_Self-Supervised_Pre-training_for_3D_Light-Sheet_Microscopy_Segmentation_in_SELMA3D2026.pdf)                                          | 0.6392 ± 0.1910 | 0.4522 ± 0.2273 | 0.6161 ± 0.2333  | 0.6917 ± 0.2360     | NA   |
| 202609 | Mohammad Agwan  | [SELMA3D 2026 — Supplementary Method Description](https://grand-challenge.org/media/evaluation-supplementary/852/8fd94f0e-d823-43a7-a915-d04f7bc93d49/SELMA3D2026_Marchmello01_Method.pdf)                                                                                                                                                   | 0.5806 ± 0.2426 | 0.4171 ± 0.2713 | 0.6369 ± 0.2107  | 0.7165 ± 0.2135     | NA   |
| 202610 | Megha Sivakumar | [Self-Supervised Pretraining with Morphology-Specific Specialists for 3D Light-Sheet Microscopy Segmentation](https://grand-challenge.org/media/evaluation-supplementary/852/81888cd9-9e3f-4aff-ad43-0ecef41477b4/TCSR_Self_Supervised_Pretraining_with_Morphology_Specific_Specialists_for_3D_Light_Sheet_Microscopy_Segmentation_Final.pdf) | 0.5141 ± 0.2616 | 0.3605 ± 0.2525 | 0.6883 ± 0.1499  | 0.7763 ± 0.1392     | NA   |

#### Task 2 · Open-data self-supervised learning

[Final results](https://selma3d2026.grand-challenge.org/evaluation/final-test-phase-task-2-with-ssl/leaderboard/)

| Date   | First author   | Paper title                                                                                                                                                                                                                                                                                         | Isolated DSC ↑  | Isolated PQ ↑   | Contiguous DSC ↑ | Contiguous clDice ↑ | Code |
| ------ | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ---------------- | ----------------- | -------------------- | ---- |
| 202610 | Qiaoli Li      | [SparK Self-Supervised Pre-training for 3D Light-Sheet Microscopy Segmentation in SELMA3D2026](https://grand-challenge.org/media/evaluation-supplementary/852/8a00eb87-9d34-42a3-a6bc-40b575792706/SparK_Self-Supervised_Pre-training_for_3D_Light-Sheet_Microscopy_Segmentation_in_SELMA3D2026.pdf) | —               | —               | —                | —                   | NA   |
| 202609 | Mohammad Agwan | [SELMA3D 2026 — Supplementary Method Description](https://grand-challenge.org/media/evaluation-supplementary/852/e448ef0e-d907-461f-9be7-014e996e2866/SELMA3D2026_Marchmello01_Method.pdf)                                                                                                          | 0.5815 ± 0.2378 | 0.4097 ± 0.2635 | 0.6313 ± 0.2276  | 0.7083 ± 0.2291     | NA   |

### Domain adaptation for solving multivendor retinal optical coherence tomography dependence in deep learning models [(DA-OCT)](https://daoct.org/)

[Final results](https://ysm-res.cloudinary.com/image/upload/v1/yms/prod/9c6e2be8-d340-4b5f-8e5c-060832997ca3)

| Date   | First author | Paper title | Final score ↑ | Macula score ↑ | Widefield score ↑ | Code                                                                              |
| ------ | ------------ | ----------- | -------------- | --------------- | ------------------ | --------------------------------------------------------------------------------- |
| 202610 | Jaxon Zhang  | —          | 0.8068         | 0.84            | 0.78               | [Code](https://github.com/Yale-BIDS-Chen-Lab/yzjaxon-DA-OCT-Challenge-MICCAI-2026) |

### Generalized Analysis of Vessels in Eye Edition 2 [(GAVE2)](https://aistudio.baidu.com/competition/detail/1463)

#### Task 1 · Artery and vein segmentation

[Final results and task rankings](https://aistudio.baidu.com/competition/detail/1463/0/introduction)

| Date | First author | Paper title | Final-stage task score ↑ | Weighted task score ↑ | Code |
| --- | --- | --- | --- | --- | --- |
| 202610 | Hasna Mrabet | [Calibrating to the Metric: Decision-Level Fusion, Targeted Reconnection, and a Correction to the Baseline’s Topological Anchor (preliminary report)](https://github.com/hasnamrabert/Gave2-materials/releases/download/v1.0/GAVE2_Challenge_Technical_Report.pdf) | 8.453735 | 8.3946 | [Code](https://github.com/hasnamrabert/Gave2-materials) |

#### Task 2 · Fluorescein angiography-guided vessel segmentation

[Final results and task rankings](https://aistudio.baidu.com/competition/detail/1463/0/introduction)

| Date | First author | Paper title | Final-stage task score ↑ | Weighted task score ↑ | Code |
| --- | --- | --- | --- | --- | --- |
| 202610 | Hasna Mrabet | [Calibrating to the Metric: Decision-Level Fusion, Targeted Reconnection, and a Correction to the Baseline’s Topological Anchor (preliminary report)](https://github.com/hasnamrabert/Gave2-materials/releases/download/v1.0/GAVE2_Challenge_Technical_Report.pdf) | 8.501278 | 8.4412 | [Code](https://github.com/hasnamrabert/Gave2-materials) |
| 202610 | Gonzalo Plaza | — | 8.497290 | 8.4367 | [Code](https://github.com/GonzaloPlaaza/GAVE2) (postprocessing) |

#### Task 3 · Vascular biomarker quantification

[Final results and task rankings](https://aistudio.baidu.com/competition/detail/1463/0/introduction)

| Date | First author | Paper title | Final-stage task score ↑ | Weighted task score ↑ | Code |
| --- | --- | --- | --- | --- | --- |
| 202610 | Hasna Mrabet | [Calibrating to the Metric: Decision-Level Fusion, Targeted Reconnection, and a Correction to the Baseline’s Topological Anchor (preliminary report)](https://github.com/hasnamrabert/Gave2-materials/releases/download/v1.0/GAVE2_Challenge_Technical_Report.pdf) | 7.428700 | 7.4630 | [Code](https://github.com/hasnamrabert/Gave2-materials) |
| 202610 | Gonzalo Plaza | — | 6.998800 | 7.1936 | [Code](https://github.com/GonzaloPlaaza/GAVE2) (postprocessing) |

### Grounding Free-Text Findings to 3D CT Segmentations [(ReXGrounding)](https://rexrank.ai/ReXGroundingCT/challenge.html)

[Final results](https://rexrank.ai/ReXGroundingCT/challenge.html)

| Date   | First author        | Paper title | Dice ↑ | Hit rate ↑ | Instance precision ↑ | Instance recall ↑ | Instance F1 ↑ | Code                                                        |
| ------ | ------------------- | ----------- | ------- | ----------- | --------------------- | ------------------ | -------------- | ----------------------------------------------------------- |
| 202610 | Xi Ouyang           | —          | 0.375   | 0.768       | 0.272                 | 0.457              | 0.341          | [Code](https://github.com/uii-open-source/CIRCLE)            |
| 202610 | Rachel van ’t Hull | —          | 0.362   | 0.765       | 0.254                 | 0.487              | 0.334          | [Code](https://github.com/nki-radiology/TAGS-ReXGroundingCT) |

### Peripelvic Fracture Segmentation and Reduction Planning Challenge [(PENGWIN)](https://pengwin2026.grand-challenge.org/)

#### Task 1 · Automatic fracture segmentation

[Final results](https://pengwin2026.grand-challenge.org/evaluation/task-1-pengwin-auto-final-test/leaderboard/)

| Date   | First author | Paper title | Fracture Dice ↑ | Local Dice (20 mm) ↑ | HD95 (mm) ↓ | ASSD (mm) ↓ | Code                                                            |
| ------ | ------------ | ----------- | ---------------- | --------------------- | ------------ | ------------ | --------------------------------------------------------------- |
| 202610 | Yiheng Wang  | —          | 0.899            | 0.881                 | 9.449        | 2.554        | [Code](https://github.com/yiheng-wang-nv/pengwin_2026_solutions) |

#### Task 2 · Interactive fracture segmentation

[Final results](https://pengwin2026.grand-challenge.org/evaluation/task-2-pengwin-interact-final-test/leaderboard/)

| Date   | First author      | Paper title | Fracture Dice ↑ | Local Dice (20 mm) ↑ | HD95 (mm) ↓ | ASSD (mm) ↓ | Code                                                     |
| ------ | ----------------- | ----------- | ---------------- | --------------------- | ------------ | ------------ | -------------------------------------------------------- |
| 202610 | Jonathan Deissler | —          | 0.942            | 0.919                 | 5.448        | 1.323        | [Code](https://github.com/JonathanDeissler/PENGWIN2026T2) |

#### Task 3 · Peripelvic fracture reduction

[Final results](https://pengwin2026.grand-challenge.org/evaluation/task-3-pengwin-reduction-final-tset/leaderboard/)

| Date   | First author | Paper title | TRE (mm) ↓ | Translation (mm) ↓ | Rotation (°) ↓ | PA (%) ↑ | CD (mm) ↓ | Code                                                            |
| ------ | ------------ | ----------- | ----------- | ------------------- | ---------------- | --------- | ---------- | --------------------------------------------------------------- |
| 202610 | Yiheng Wang  | —          | 2.74        | 3.65                | 6.12             | 0.84      | 3.37       | [Code](https://github.com/yiheng-wang-nv/pengwin_2026_solutions) |
| 202610 | Wenxin Fan   | —          | 2.95        | 3.66                | 6.72             | 0.84      | 3.61       | [Code](https://github.com/WenxinFan/PENGWIN2026-Task3-IMIXR)     |

### The 4th Semi-supervised Teeth Segmentation Challenge on Metal Artifact Reduction and Beyond [(STS)](https://odin-workshops.org/2026/)

#### Task 1 · Metal-artifact CBCT tooth segmentation

[Final test results](https://nixy495.github.io/miccai2026/task1_winners.html) · [Codabench · Final Results](https://www.codabench.org/competitions/16027/)

| Date | First author | Paper title | Challenge score ↑ | Instance Dice ↑ | Instance mIoU ↑ | Instance NSD ↑ | Image Dice ↑ | Image mIoU ↑ | Image NSD ↑ | Identification accuracy ↑ | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 202609 | Rusheng Xu | [CBCT Tooth and Pulp Segmentation via Watershed Fusion and Lightweight Dual-Branch nnU-Net](https://papers.miccai.org/miccai-2026-sat/ODIN_challenges_016.html) | 0.730807 | 0.712187 | 0.668078 | 0.762043 | 0.849465 | 0.831939 | 0.922946 | 0.597627 | [Code](https://github.com/thisxu/TestMICCAI26) |
| 202609 | Fuyu Zhang | [Global-to-Local Tooth and Pulp Instance Segmentation in Dental CBCT](https://papers.miccai.org/miccai-2026-sat/ODIN_challenges_022.html) | 0.717407 | 0.702382 | 0.660873 | 0.751739 | 0.836681 | 0.814385 | 0.906636 | 0.557107 | [Code](https://github.com/LeguanFy/MICCAI-STSR-2026-Task1) |

#### Task 2 · CBCT–intraoral scan registration

[Final test results](https://nixy495.github.io/miccai2026/task2_winners.html) · [Codabench · Final Results](https://www.codabench.org/competitions/16042/)

| Date | First author | Paper title | Mean translation error (mm) ↓ | Mean rotation error (°) ↓ | Successful pairs | Code |
| --- | --- | --- | --- | --- | --- | --- |
| 202609 | Yi Zhu | [Registration Teaches Registration: Transform-Derived Crown Guidance for Semi-Supervised CBCT–IOS Alignment](https://papers.miccai.org/miccai-2026-sat/ODIN_challenges_001.html) | 7.902523 | 2.862457 | 198/198 | [Code](https://github.com/avalanchezy/RegistrationTeachesRegistration) |
| 202609 | Zhihao Lin | [Handedness-Aware Cross-Attention SVD for Multimodal Dental Registration](https://papers.miccai.org/miccai-2026-sat/ODIN_challenges_003.html) | 39.334334 | 11.696383 | 198/198 | [Code](https://github.com/qingfeng-dot/STSR2026) |
| 202609 | Alex Veronese | [Landmark-Guided Coarse-to-Fine Registration of Intraoral Scans and Cone-Beam CT](https://papers.miccai.org/miccai-2026-sat/ODIN_challenges_004.html) | 10114.828872 | 36.122669 | 160/198 | [Code](https://github.com/AImageLab-zip/L2L-Registration) |

#### Task 3 · Multimodal dental analysis

[Final test results](https://nixy495.github.io/miccai2026/task3_winners.html) · [Codabench · Final Results](https://www.codabench.org/competitions/16117/)

| Date | First author | Paper title | Total score (/100) ↑ | Diagnosis accuracy (points) ↑ | Oral exam (points) ↑ | Treatment plan (points) ↑ | Record completeness (points) ↑ | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 202610 | — | — | 17.70 | 5.56 | 1.49 | 4.71 | 5.95 | [Code](https://github.com/abc-w/stsr_task3_image_code) |
| 202609 | Nhi Ngoc-Yen Nguyen | [Entity-Constrained CBCT Retrieval for Low-Resource Dental Record Completion](https://papers.miccai.org/miccai-2026-sat/ODIN_challenges_017.html) | 11.37 | 4.89 | 0.00 | 2.72 | 3.76 | NA |
| 202609 | Changkai Ji | [Segmentation-Guided 3D Dental ROI Transformer for Structured Clinical Report Generation from CBCT](https://papers.miccai.org/miccai-2026-sat/ODIN_challenges_021.html) | 10.08 | 5.29 | 0.00 | 3.12 | 1.68 | [Code](https://github.com/duola-wa/MICCAI-2026-STS-Task-3) |

## Classification, risk prediction and clinical decision support

### [RSNA Knee Abnormality Detection](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection)

[Private leaderboard](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/leaderboard)

| Date | First author | Paper title | Private macro AUROC ↑ | Code |
| --- | --- | --- | --- | --- |
| 202610 | sakaku | [1st Place Solution](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution) | 0.960 | [Code](https://www.kaggle.com/code/tascj0/knee-final-20261022) |
| 202610 | zzzoll | [2nd Place Solution — Vision-LLM Soft Labels and Diverse Knee Views](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/2nd-place-gold-solution-vision-llm-soft-labels-an) | 0.960 | [Code](https://github.com/azamat1ch/rsna-knee-2nd-place) |
| 202610 | Zhengru Li | [3rd Place Solution: RSNA Knee Abnormality Detection 2026](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/3rd-place-solution-rsna-knee-abnormality-detectio) | 0.959 | [Code](https://github.com/lizhihong718-alt/rsna-knee-2026-3rd-place) |

### Annotated Multi-Phase Liver Imaging For Artificial Intelligence [(AMPLIFAI)](https://www.codabench.org/competitions/14290/)

[Test leaderboard](https://www.codabench.org/competitions/14290/#/results-tab) · [Official awards](https://um-ihc-ca2i.github.io/amplifai-challenge/communications.html#challenge-winners)

| Date | First author | Paper title | Final score ↑ | Adjusted QWK ↑ | Special category recognition ↑ | Completion rate ↑ | Code |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 202609 | Yuanye Liu | [Read to Decide: Interpretable Feature-Guided LI-RADS Categorization from Multiphase CT](https://papers.miccai.org/miccai-2026-sat/AMPLIFAI_002.html) | 0.8 | 0.85 | 0.55 | 1.0 | NA |
| 202609 | Yi Yang | [Multi-Source Feature Fusion for LI-RADS Classification in Multi-Phase CT](https://papers.miccai.org/miccai-2026-sat/AMPLIFAI_006.html) | 0.73 | 0.78 | 0.42 | 1.0 | NA |
| 202609 | Dharini Raghavan | [PHORA: Physiology-Guided Hierarchical Ordinal Radiomics for LI-RADS Classification in Multiphase CT](https://papers.miccai.org/miccai-2026-sat/AMPLIFAI_007.html) | 0.66 | 0.7 | 0.47 | 1.0 | [Code](https://github.com/rdharini2001/PHORA) |

### AI for Cardiac Function Estimation, Assessment & Early Prediction of Therapy-Induced Cardiotoxicity from Echocardiography [(EchoRisk)](https://echorisk-miccai.github.io/)

#### Task 1 · LVEF estimation

[Sheet entries](https://docs.google.com/spreadsheets/d/1WxY75dQwSYV4U2RNH1lkz0BlI_GW-vaFi146GfUk-y0/edit?gid=0#gid=0&range=Y74:AB74)

| Date   | First author        | Paper title                                                                                                                                                                  | MAE ↓ | Code |
| ------ | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | ---- |
| 202609 | João Freitas       | [Foundation Model Fine-Tuning with Attention-based Multi-View Fusion for Multi-Task Cardiac Function Assessment](https://papers.miccai.org/miccai-2026-sat/EchoRisk_018.html) | —     | NA   |
| 202609 | Anne-Marie Rickmann | [CNN and ViT Backbone Fine-Tuning with Pseudo-Label Segmentations for the EchoRisk Challenge](https://papers.miccai.org/miccai-2026-sat/EchoRisk_006.html)                    | —     | NA   |

#### Task 2 · LV dysfunction classification

[Sheet entries](https://docs.google.com/spreadsheets/d/1WxY75dQwSYV4U2RNH1lkz0BlI_GW-vaFi146GfUk-y0/edit?gid=0#gid=0&range=Y75:AB75)

| Date   | First author    | Paper title                                                                                                                                                                    | AUROC ↑ | Code |
| ------ | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ---- |
| 202609 | João Freitas   | [Foundation Model Fine-Tuning with Attention-based Multi-View Fusion for Multi-Task Cardiac Function Assessment](https://papers.miccai.org/miccai-2026-sat/EchoRisk_018.html)   | —       | NA   |
| 202609 | Hannah Ceballos | [Task-Specific Adaptation of Echocardiography Foundation Models for the EchoRisk-MICCAI Cardio-Oncology Challenge](https://papers.miccai.org/miccai-2026-sat/EchoRisk_012.html) | —       | NA   |
| 202609 | Ruizhe Jia      | [Deformation-Aware Expert Fusion for Echocardiographic Left Ventricular Dysfunction Assessment](https://papers.miccai.org/miccai-2026-sat/EchoRisk_019.html)                    | —       | NA   |

#### Task 3 · Early cardiotoxicity prediction

[Sheet entries](https://docs.google.com/spreadsheets/d/1WxY75dQwSYV4U2RNH1lkz0BlI_GW-vaFi146GfUk-y0/edit?gid=0#gid=0&range=Y76:AB76)

| Date   | First author  | Paper title                                                                                                                                            | AUROC ↑ | Code |
| ------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ---- |
| 202609 | Stella Balić | [Multi-View Beat-Clip Probing of an Echocardiography Foundation Model for Cardio-Oncology](https://papers.miccai.org/miccai-2026-sat/EchoRisk_017.html) | —       | NA   |

### Combining HIstology, Medical imaging and molEcular data for medical pRognosis and diAgnosis Agent [(CHIMERA-Agent)](https://chimera-agent.grand-challenge.org/)

#### Multimodal prostate cancer decision support

[Final results](https://chimera-agent.grand-challenge.org/evaluation/test/leaderboard/)

| Date   | First author | Paper title                                                                                                                                                     | Test score ↑ | Code                                                                      |
| ------ | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------- |
| 202610 | Jiahao Lin   | —                                                                                                                                                              | 0.7728        | [Code](https://github.com/Adrian-Russo/chimera4.0.git) (public components) |
| 202610 | Chinmay Raut | [Policy-Orchestrated Specialist Agents for Prostate-Cancer Decision Support](https://drive.google.com/file/d/1xMU1BuGgXIryBMFqYam-jP_Vj23jxz57/view?usp=sharing) | 0.7662        | [Code](https://github.com/ViciousDove19/chimera-agent-solution)            |

## Report generation and clinical information extraction

### A Benchmark for Vision–Language Models in Head CT Reporting [(HEADLINE)](https://headline.ccibonn.ai/)

[Final results](https://headline.ccibonn.ai/)

| Date   | First author   | Paper title                                                                                                                                                                                                                 | Automatic score ↑ | Human score ↑ | Final score ↑ | Code                                                             |
| ------ | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | -------------- | -------------- | ---------------------------------------------------------------- |
| 202609 | Louis Bellmann | [CIRCA: Maximising Per-Slice Detail for Head-CT Report Generation with a Windowed-RGB and Split-Slab Bone-Projection Representation for the HEADLINE Challenge](https://papers.miccai.org/miccai-2026-sat/HEADLINE_005.html) | 0.271              | 0.515          | 0.393          | NA                                                               |
| 202609 | Jinyong Park   | [Finding-Aware Contrastive Re-Alignment for Head CT Report Generation](https://papers.miccai.org/miccai-2026-sat/HEADLINE_007.html)                                                                                          | 0.270              | 0.280          | 0.275          | [Code](https://github.com/JINAILAB/Headline-CT-report-challenge)  |
| 202609 | Sanket Kachole | [FiReGen: Findings-Aware Retrieval and Reinforcement-Tuned Generation of Free-Text Head CT Radiology Reports](https://papers.miccai.org/miccai-2026-sat/HEADLINE_002.html)                                                   | 0.249              | 0.255          | 0.252          | [Code](https://github.com/IUCompPath/MICCAI26_Challenge_HEADLINE) |

### Multimodal Text Report Generation for Oral and Dental Image Analysis [(ODIN-challenge)](https://odin-workshops.org/)

#### ToothFairy4 · CBCT report generation

[Final results](https://odin2026.grand-challenge.org/challenge-winners/)

| Date   | First author    | Paper title                                                                                                                                                         | RadFact ↑ | BLEU-4 ↑ | METEOR ↑ | Aggregate score ↑ | Arena win rate ↑ | Arena score ↑ | Code                                                                   |
| ------ | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------- | --------- | ------------------ | ----------------- | -------------- | ---------------------------------------------------------------------- |
| 202609 | Shivam Singh    | [From Voxels to Views to Reports: A Segmentation-Guided VLM Pipeline for CBCT Report Generation](https://papers.miccai.org/miccai-2026-sat/ODIN_challenges_024.html) | 0.3924     | 0.1476    | 0.3269    | 0.3614             | 86.8%             | 1307           | [Code](https://github.com/CC-AIDent-Vienna/v2v2R)                       |
| 202610 | Viktor Buzovsky | —                                                                                                                                                                  | 0.2321     | 0.0865    | 0.2828    | 0.2226             | 73.3%             | 1172           | [Code](https://github.com/vbuzovsky/TF4_Segmentation-Grounded-Baseline) |
| 202610 | Ruiyang Hao     | [EviDent-CBCT: Evidence-Bottlenecked Report Generation from Dental CBCT under Non-Exhaustive Report Supervision](https://arxiv.org/abs/2610.02375)                   | 0.3245     | 0.1206    | 0.3171    | 0.3033             | 50.7%             | 985            | [Code](https://github.com/ryhnhao/EviDent-CBCT)                         |

#### Bite2Text · Orthodontic report generation

[Final results](https://odin2026.grand-challenge.org/challenge-winners/)

| Date   | First author      | Paper title | RadFact ↑ | BLEU-4 ↑ | METEOR ↑ | Aggregate score ↑ | Arena win rate ↑ | Arena score ↑ | Code                                                    |
| ------ | ----------------- | ----------- | ---------- | --------- | --------- | ------------------ | ----------------- | -------------- | ------------------------------------------------------- |
| 202610 | —                | —          | 0.5382     | 0.1876    | 0.3943    | 0.4888             | 82.6%             | 1236           | [Code](https://github.com/yuyuanm/bite2text)             |
| 202610 | Yoonha Eo         | —          | 0.4830     | 0.2797    | 0.4856    | 0.4630             | 55.7%             | 1049           | [Code](https://github.com/yoonhaeo/bitemark)             |
| 202610 | Ali Shadman Yazdi | —          | 0.4352     | 0.2165    | 0.3937    | 0.4092             | 50.0%             | 1024           | [Code](https://github.com/Ali5hadman/Bite2Text-odin2026) |

### Pathologist Reasoning-Guided Report Generation Challenge [(REG^2)](https://reg2026.grand-challenge.org/)

[Final results](https://reg2026.grand-challenge.org/leaderboard/)

| Date   | First author    | Paper title                                                                                                                                                            | Test phase 2 overall score ↑ | Code                                                             |
| ------ | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ---------------------------------------------------------------- |
| 202609 | Yihong Wu       | [Structured Context Rendering for Consistent Pathology Workflows and Reports from Whole-Slide Images](https://papers.miccai.org/miccai-2026-sat/REG2026_017.html)       | —                            | [Code](https://github.com/haloooo47/SEUMIA_official_repo_reg2026) |
| 202609 | Devansh Lalwani | [Grounded Ontology Walker: Interpretable Diagnostic Reasoning and Report Generation for Whole Slide Images](https://papers.miccai.org/miccai-2026-sat/REG2026_007.html) | 0.733                         | [Code](https://github.com/TurocratesAI/GOW-Reg2026)               |
| 202609 | Kyung A. Kim    | [A Branch-Aware, Confidence-Gated Reasoning Framework for Whole Slide Images](https://papers.miccai.org/miccai-2026-sat/REG2026_012.html)                               | 0.730                         | [Code](https://github.com/kim-kyunga/beaver)                      |

### Extracting Executable Cohort Definitions for Medical Imaging Research [(CohortX)](https://csisc.github.io/CohortX-MICCAI)

#### Task 1 · Cohort selection criteria

[Organizer results](https://raw.githubusercontent.com/csisc/CohortX/main/Posters.pdf)

| Date   | First author       | Paper title | Private composite score ↑ | Code                                                              |
| ------ | ------------------ | ----------- | -------------------------- | ----------------------------------------------------------------- |
| 202610 | Kyriaki Kolpetinou | —          | 0.612                      | [Code](https://github.com/KyriakiKolpetinou/cohort-x-task-1-final) |
| 202610 | Sanket Kachole     | —          | 0.571                      | [Code](https://github.com/IUCompPath/MICCAI_Challenge_CohortX)     |
| 202610 | Alan T. Andrea     | —          | 0.560                      | [Code](https://github.com/alantandrea/cohortx-task-1)              |

#### Task 2 · Criteria-to-triple extraction

[Organizer results](https://raw.githubusercontent.com/csisc/CohortX/main/Posters.pdf)

| Date   | First author   | Paper title | Task score ↑ | Code                                                               |
| ------ | -------------- | ----------- | ------------- | ------------------------------------------------------------------ |
| 202610 | Jason Karpeles | —          | 0.80          | [Code](https://github.com/KarpelesPublishing/cohortx-task2-triples) |
| 202610 | Mohit          | —          | —            | [Code](https://github.com/Mohit1053/cohortx-task-2)                 |

#### Task 3 · Mapping conditions to ICD-10-CM

[Organizer results](https://raw.githubusercontent.com/csisc/CohortX/main/Posters.pdf)

| Date   | First author   | Paper title | Task score ↑ | Code                                                 |
| ------ | -------------- | ----------- | ------------- | ---------------------------------------------------- |
| 202610 | Alan T. Andrea | —          | —            | [Code](https://github.com/alantandrea/cohortx-task-3) |

## Visual question answering and reasoning

### Benchmarking Medical Multimodal Large Language Models [(MedReason)](https://medreason26.github.io/)

[Final results](https://www.synapse.org/Synapse:syn74403682/wiki/643125)

| Date   | First author    | Paper title                                                                                                                                                                   | MCQ accuracy ↑ | Open-ended GT ↑ | Open-ended VA ↑ | Code                                                             |
| ------ | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ---------------- | ---------------- | ---------------------------------------------------------------- |
| 202609 | Hai-Dang Nguyen | [Candidate-Expanding Routing with Permutation-Stabilized Experts for Mixed-Format Medical VQA](https://papers.miccai.org/miccai-2026-sat/MedReason_014.html)                   | 62.00%          | 2.410            | 3.155            | [Code](https://github.com/dangindev/MICCAI_medreason26_challenge) |
| 202609 | Satoshi Kondo   | [CLINIC-VQA: Reasoning-Aware MLLM with Explicit Clinical Reasoning Traces for Medical Visual Question Answering](https://papers.miccai.org/miccai-2026-sat/MedReason_003.html) | 70.00%          | 2.195            | 2.965            | NA                                                               |

### Foreign Object Contextual Understanding for Safe Surgical AI [(ORena-FOCUS)](https://or-arena.org/)

#### FRAME · Single images

[Final results](https://frame.orena-focus-challenge.org/results/)

| Date   | First author     | Paper title | Copeland score ↑ | Mean accuracy (%) ↑ | Code                                                    |
| ------ | ---------------- | ----------- | ----------------- | -------------------- | ------------------------------------------------------- |
| 202610 | Orhun Utku Aydin | —          | +18               | 68.3                 | [Code](https://github.com/orhunutkuaydin/orena-surghint) |
| 202610 | Qianye Yang      | —          | +18               | 67.2                 | [Code](https://github.com/QianyeYang/orena26)            |
| 202610 | Weixi Yi         | —          | +18               | 67.9                 | [Code](https://github.com/wxyi057/orena-SurgMRS)         |

#### SEGMENT · Short videos

[Final results](https://segment.orena-focus-challenge.org/results/)

| Date   | First author  | Paper title | Copeland score ↑ | Mean accuracy (%) ↑ | Code                                                        |
| ------ | ------------- | ----------- | ----------------- | -------------------- | ----------------------------------------------------------- |
| 202610 | Lennart Maack | —          | +18               | 66.8                 | [Code](https://github.com/lennart-maack/ORENA_FOCUS_SEGMENT) |
| 202610 | Weixi Yi      | —          | +16               | 63.8                 | [Code](https://github.com/wxyi057/orena-SurgZoom)            |
| 202610 | Qianye Yang   | —          | +14               | 63.7                 | [Code](https://github.com/QianyeYang/orena26)                |

#### PROCEDURE · Full procedures

[Final results](https://procedure.orena-focus-challenge.org/results/)

| Date   | First author | Paper title | Copeland score ↑ | Mean accuracy (%) ↑ | Code                                              |
| ------ | ------------ | ----------- | ----------------- | -------------------- | ------------------------------------------------- |
| 202610 | Azza Jenane  | —          | +16               | 66.2                 | [Code](https://github.com/MLO-lab/orena-procedure) |
| 202610 | Weixi Yi     | —          | +14               | 64.9                 | [Code](https://github.com/wxyi057/orena-SurgScope) |
| 202610 | Qianye Yang  | —          | +12               | 64.9                 | [Code](https://github.com/QianyeYang/orena26)      |

## Detection and tracking

### [Biohub - Cell Tracking During Development](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development)

[Private leaderboard](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development/leaderboard)

| Date | First author | Paper title | Private combined tracking score ↑ | Code |
| --- | --- | --- | --- | --- |
| 202609 | Sergio Alvarez | [1st Place Solution — Tracking-by-Detection with a Per-Cell Visual Tracker](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development/writeups/1st-place-solution) | 0.97759 | [Code](https://www.kaggle.com/code/sersasj/biohub-1st-place-inference) |
| 202609 | Soheil Ayati | [2nd Place Solution — From Microscopy to Lineage Graphs](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development/writeups/2nd-place-solution) | 0.97041 | [Code](https://www.kaggle.com/code/soheilayati/biohub-2nd-place-notebook) |
| 202609 | Yusuke Uchida | [3rd Place Solution — Cell Tracking with 2.5D/3D Ensembles and Lineage Graph Optimization](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development/writeups/3rd-place-solution) | 0.96714 | [Code](https://github.com/yu4u/kaggle-biohub-3rd) |

## Image synthesis, enhancement and reconstruction

### Synthesizing Virtual Contrast-Enhancement in Breast MRI [(MAMA-Synth)](https://mama-research.github.io/mama-synth.html)

[Final rankings and evaluation](https://mama-research.github.io/mama-synth.html#final-rankings)

| Date   | First author     | Paper title                                                                                                                                                              | Final test scores | Code                                                                                       |
| ------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- | ------------------------------------------------------------------------------------------ |
| 202609 | Benjamin Hamm    | [Anguinus Sculpturae: Compositional Synthesis of Peak-Enhancement Breast DCE-MRI Scans](https://papers.miccai.org/miccai-2026-sat/MAMA_SYNTH_005.html)                    | —                | [Code](https://github.com/MIC-DKFZ/AnguinusSculpturae)                                      |
| 202609 | Kaushik Madapati | [When Regression Beats Generation: Virtual Contrast-Enhanced Breast MRI and What Its Metrics Reward](https://papers.miccai.org/miccai-2026-sat/MAMA_SYNTH_016.html)       | —                | [Code](https://github.com/kaushikmadapati7/synthetic-dce-mama)                              |
| 202609 | Zongjian Yang    | [Supervised Virtual Contrast Enhancement in Breast MRI with Multi-Domain Losses and Lesion-Aware Decoding](https://papers.miccai.org/miccai-2026-sat/MAMA_SYNTH_015.html) | —                | [Code](https://github.com/Saury997/Breast-MRI-Virtual-Contrast-Enhancement) (V1 submission) |
| 202609 | Qin Lei          | [Predictive Enhancement Calibration for Latent Breast MRI Virtual Contrast Enhancement](https://papers.miccai.org/miccai-2026-sat/MAMA_SYNTH_019.html)                    | —                | [Code](https://github.com/tanlei0/pec-breast-mri-vce)                                       |

### A Generalizable Cross-Field MRI Translation and Harmonization Challenge [(MRIxFields)](https://mrixfields.chihucloud.com/2026/)

[Final test tables](https://www.synapse.org/Synapse:syn72060672/wiki/643814) · [Task and metric definitions](https://mrixfields.chihucloud.com/2026/tasks.html)

#### Task 1 · Synthesis of 7 T MRI

| Date   | First author         | Paper title                                                                                                                                                                  | nRMSE ↓ | SSIM ↑  | Code                                                          |
| ------ | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------- | ------------------------------------------------------------- |
| 202609 | Jia Yu               | [Unified Source-Conditioned Translation with Shared-Cycle Refinement for Any-to-Any Cross-Field Brain MRI](https://papers.miccai.org/miccai-2026-sat/MRIxFields2026_002.html) | 0.283984 | 0.949226 | NA                                                            |
| 202609 | Siddharth Srivastava | [Fast Cross-Strength Multi-Contrast Brain MRI Translation using Latent Bridge Matching](https://papers.miccai.org/miccai-2026-sat/MRIxFields2026_004.html)                    | 0.280757 | 0.947478 | [Code](https://gitlab.com/siddharthsrivastava/mrixfields-2026) |

#### Task 2 · Enhancement from 0.1 T to higher field strengths

| Date   | First author   | Paper title                                                                                                                                                                  | nRMSE ↓ | SSIM ↑  | Code |
| ------ | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------- | ---- |
| 202609 | Zengxing Li    | [FieldMorphUNet: Conditional Multi-Field MRI Translation with Structure-Scale Decoupling](https://papers.miccai.org/miccai-2026-sat/MRIxFields2026_010.html)                  | 0.283842 | 0.925486 | NA   |
| 202609 | Changseon Park | [Multi-Field MRI Synthesis with Paired–Synthetic–Paired Latent Diffusion](https://papers.miccai.org/miccai-2026-sat/MRIxFields2026_015.html)                                | 0.252565 | 0.924123 | NA   |
| 202609 | Jia Yu         | [Unified Source-Conditioned Translation with Shared-Cycle Refinement for Any-to-Any Cross-Field Brain MRI](https://papers.miccai.org/miccai-2026-sat/MRIxFields2026_002.html) | 0.284210 | 0.926281 | NA   |

#### Task 3 · Controllable field-to-field synthesis

| Date   | First author         | Paper title                                                                                                                                                                  | nRMSE ↓ | SSIM ↑  | Code                                                          |
| ------ | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------- | ------------------------------------------------------------- |
| 202609 | Jia Yu               | [Unified Source-Conditioned Translation with Shared-Cycle Refinement for Any-to-Any Cross-Field Brain MRI](https://papers.miccai.org/miccai-2026-sat/MRIxFields2026_002.html) | 0.225260 | 0.946844 | NA                                                            |
| 202609 | Siddharth Srivastava | [Fast Cross-Strength Multi-Contrast Brain MRI Translation using Latent Bridge Matching](https://papers.miccai.org/miccai-2026-sat/MRIxFields2026_004.html)                    | 0.229246 | 0.944392 | [Code](https://gitlab.com/siddharthsrivastava/mrixfields-2026) |
| 202609 | Zengxing Li          | [FieldMorphUNet: Conditional Multi-Field MRI Translation with Structure-Scale Decoupling](https://papers.miccai.org/miccai-2026-sat/MRIxFields2026_010.html)                  | 0.249191 | 0.942018 | NA                                                            |

### Digital Phantoms Simulation for Physics-Based Scans Synthesis in Optical Coherence Tomography [(SynthOCT)](https://synthoct.com/)

[Final results](https://papers.miccai.org/miccai-2026-sat/paper/SynthOCT_000.pdf)

| Date   | First author      | Paper title                                                                                                                                                                  | Global score ↑ | MS-SSIM ↑ | LPIPS ↓ | Runtime per scan | Code                                                     |
| ------ | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ---------- | -------- | ---------------- | -------------------------------------------------------- |
| 202609 | Ura Modi          | [Coherent Differentiable Inversion for High-Fidelity Digital Phantom Generation in Optical Coherence Tomography](https://papers.miccai.org/miccai-2026-sat/SynthOCT_003.html) | 0.9946          | 0.9977     | 0.0042   | 258 s (GPU)      | NA                                                       |
| 202609 | Justin Namuk Kim  | [Phase-Pair Holographic Inversion for OCT Digital Phantom Synthesis](https://papers.miccai.org/miccai-2026-sat/SynthOCT_002.html)                                             | 0.9945          | 0.9978     | 0.0088   | 30 s (CPU)       | [Code](https://github.com/MasalaKimchi/SynthOCT-Bibimbap) |
| 202609 | Daniil Sukhorukov | [Speckle-Phase Refinement on an Exact Differentiable Scanner Twin for Inverse OCT Phantom Generation](https://papers.miccai.org/miccai-2026-sat/SynthOCT_001.html)            | 0.9813          | 0.9826     | 0.0200   | 150 s (GPU)      | NA                                                       |

### Big Cross-Modal Attenuation Correction Challenge [(BIC-MAC)](https://bic-mac-challenge.github.io/)

[Final leaderboard](https://bic-mac-challenge.github.io/#leaderboard)

| Date   | First author     | Paper title                                                                                                           | CT μ-map MAE ↓ | Brain outlier score ↓ | Organ bias (MARE %) ↓ | Whole-body SUV MAE ↓ | Code |
| ------ | ---------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------- | ---------------------- | ---------------------- | --------------------- | ---- |
| 202608 | Khoa Tuan Nguyen | [Region-Weighted Losses and Model Fusion for Cross-Modal PET Attenuation Correction](https://arxiv.org/abs/2608.21881) | 0.00578          | 0.0201                 | 1.85                   | 0.0275                | NA   |

### Towards Clinical Adoption of Ultra-Fast 4D Flow MRI [(CMRxRecon2026)](https://www.synapse.org/Synapse:syn64545434)

#### Regular task 1 · Highly accelerated reconstruction

[Final results](https://www.synapse.org/Synapse:syn64545434/wiki/643810)

| Date   | First author   | Paper title                                                                                                                                                                 | Adjusted SSIM ↑ | Adjusted nRMSE ↓ | Adjusted relative error ↓ | Adjusted angular error ↓ | Code |
| ------ | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ----------------- | -------------------------- | ------------------------- | ---- |
| 202609 | Ji-Hoon Jung   | [Separating Aliasing from Flow: Temporal-Frequency Regularization for Unrolled 4D flow MRI Reconstruction](https://papers.miccai.org/miccai-2026-sat/CMRxRecon2026_008.html) | 0.974236         | 0.025072          | 0.186777                   | 18.659129                 | NA   |
| 202609 | Alex Macintyre | [Spatiotemporal Context-Informed Unrolled Complex Reconstruction Networks for 4D Flow MRI](https://papers.miccai.org/miccai-2026-sat/CMRxRecon2026_014.html)                 | 0.973579         | 0.026582          | 0.230995                   | 22.900588                 | NA   |

#### Regular task 2 · Fast reconstruction

[Final results](https://www.synapse.org/Synapse:syn64545434/wiki/643810)

| Date   | First author   | Paper title                                                                                                                                                 | Adjusted complex-difference error change | Cases better than FlowVN | Total inference time (s) ↓ | Time per case (s) ↓ | Code |
| ------ | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | ------------------------ | --------------------------- | -------------------- | ---- |
| 202609 | Alex Macintyre | [Spatiotemporal Context-Informed Unrolled Complex Reconstruction Networks for 4D Flow MRI](https://papers.miccai.org/miccai-2026-sat/CMRxRecon2026_014.html) | −0.038893                               | 23/27                    | 309.2                       | 11.45                | NA   |

#### Special task 1 · New sites and diseases

[Final results](https://www.synapse.org/Synapse:syn64545434/wiki/643810)

| Date   | First author        | Paper title                                                                                                                                                                   | Adjusted SSIM ↑ | Adjusted nRMSE ↓ | Adjusted relative error ↓ | Adjusted angular error ↓ | Code                                         |
| ------ | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ----------------- | -------------------------- | ------------------------- | -------------------------------------------- |
| 202609 | Ji-Hoon Jung        | [Separating Aliasing from Flow: Temporal-Frequency Regularization for Unrolled 4D flow MRI Reconstruction](https://papers.miccai.org/miccai-2026-sat/CMRxRecon2026_008.html)   | 0.980014         | 0.029109          | 0.227153                   | 16.009449                 | NA                                           |
| 202609 | German Shâma Wache | [CLEAR: Complex Learned Explicit Analytical Regularization for Ultra-Accelerated 4D Flow CMR Reconstruction](https://papers.miccai.org/miccai-2026-sat/CMRxRecon2026_018.html) | 0.975120         | 0.032644          | 0.269773                   | 19.062522                 | [Code](https://github.com/Shamachrist7/CLEAR) |

#### Special task 2 · New anatomical regions

[Final results](https://www.synapse.org/Synapse:syn64545434/wiki/643810)

| Date   | First author     | Paper title                                                                                                                                                                                       | Adjusted SSIM ↑ | Adjusted nRMSE ↓ | Adjusted relative error ↓ | Adjusted angular error ↓ | Code                                         |
| ------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ----------------- | -------------------------- | ------------------------- | -------------------------------------------- |
| 202609 | Ji-Hoon Jung     | [Separating Aliasing from Flow: Temporal-Frequency Regularization for Unrolled 4D flow MRI Reconstruction](https://papers.miccai.org/miccai-2026-sat/CMRxRecon2026_008.html)                       | 0.990543         | 0.025154          | 0.254024                   | 21.905005                 | NA                                           |
| 202609 | Tristan Gottwald | [FlowMoDL: Model-Based Deep Learning with Conjugate-Gradient Data Consistency for Highly Accelerated 4D Flow MRI Reconstruction](https://papers.miccai.org/miccai-2026-sat/CMRxRecon2026_009.html) | 0.984592         | 0.034231          | 0.295536                   | 23.750449                 | [Code](https://github.com/tgottwald/FlowMoDL) |

## Radiotherapy dose prediction

### Real-time dose calculation in radiotherapy [(DoseRAD2026)](https://doserad2026.grand-challenge.org/)

#### Task 1 · Photon dose on CT

[Final results](https://doserad2026.grand-challenge.org/evaluation/final-testing-photon-dose-on-ct/leaderboard/)

| Date   | First author  | Paper title                                                                                                                                                                                                  | Beam MAE ↓      | IDD curve distance ↓ | Stratified plan MAE ↓ | Local gamma index ↑ | DVH clinical score ↓ | Runtime (s) ↓ | Code                                                    |
| ------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------- | --------------------- | ---------------------- | -------------------- | --------------------- | -------------- | ------------------------------------------------------- |
| 202609 | Chen Cheng    | [BEAM3R: Beam’s-Eye-View Architecture with Mamba-3 for Implicit Dose Reconstruction](https://arxiv.org/abs/2609.04747)                                                                                       | 0.0068 ± 0.0008 | 0.0024 ± 0.0009      | 0.0029 ± 0.0008       | 98.4182 ± 1.7963    | 0.2421 ± 0.2334      | 23.0049        | [Code](https://github.com/doserad-IX/ImageX-DoseRAD2026) |
| 202609 | Attila Simkó | [PyDoseRT Photon: Physics-Guided Pencil-Beam Dose Calculation with Neural Priors and Residual Correction for CT and MRI](https://arxiv.org/abs/2609.01085)                                                    | 0.0094 ± 0.0013 | 0.0033 ± 0.0014      | 0.0038 ± 0.0012       | 96.9959 ± 2.4884    | 0.2576 ± 0.2334      | 34.8172        | [Code](https://github.com/UMU-DDI/PyDoseRT)              |
| 202610 | Thilo Sentker | [PRISM-X/PRISM-P: Compact Analytic–Neural Dose Engines for Photon and Proton CT/MR](https://grand-challenge.org/media/evaluation-supplementary/838/5ace81d4-a0af-44dc-bf89-961cbcaff074/DoseRAD2026_UKE.pdf) | 0.0075 ± 0.0012 | 0.0040 ± 0.0024      | 0.0033 ± 0.0012       | 97.1053 ± 2.9450    | 0.2141 ± 0.2091      | 53.0154        | NA                                                      |

#### Task 2 · Photon dose on MRI

[Final results](https://doserad2026.grand-challenge.org/evaluation/final-testing-photon-dose-on-mr/leaderboard/)

| Date   | First author  | Paper title                                                                                                                                                                                                  | Beam MAE ↓      | IDD curve distance ↓ | Stratified plan MAE ↓ | Local gamma index ↑ | DVH clinical score ↓ | Runtime (s) ↓ | Code                                                    |
| ------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------- | --------------------- | ---------------------- | -------------------- | --------------------- | -------------- | ------------------------------------------------------- |
| 202609 | Chen Cheng    | [BEAM3R: Beam’s-Eye-View Architecture with Mamba-3 for Implicit Dose Reconstruction](https://arxiv.org/abs/2609.04747)                                                                                       | 0.0137 ± 0.0074 | 0.0122 ± 0.0111      | 0.0100 ± 0.0090       | 88.5240 ± 9.7894    | 2.9178 ± 4.7532      | 36.2074        | [Code](https://github.com/doserad-IX/ImageX-DoseRAD2026) |
| 202609 | Attila Simkó | [PyDoseRT Photon: Physics-Guided Pencil-Beam Dose Calculation with Neural Priors and Residual Correction for CT and MRI](https://arxiv.org/abs/2609.01085)                                                    | 0.0147 ± 0.0053 | 0.0184 ± 0.0055      | 0.0090 ± 0.0072       | 89.1926 ± 7.7541    | 2.1330 ± 4.2798      | 40.8233        | [Code](https://github.com/UMU-DDI/PyDoseRT)              |
| 202610 | Thilo Sentker | [PRISM-X/PRISM-P: Compact Analytic–Neural Dose Engines for Photon and Proton CT/MR](https://grand-challenge.org/media/evaluation-supplementary/838/4984ee86-bd1e-4a42-ad15-5ff16f599d63/DoseRAD2026_UKE.pdf) | 0.0146 ± 0.0078 | 0.0125 ± 0.0098      | 0.0095 ± 0.0069       | 87.0041 ± 10.7799   | 1.2822 ± 1.3399      | 63.6552        | NA                                                      |

#### Task 3 · Proton dose on CT

[Final results](https://doserad2026.grand-challenge.org/evaluation/final-testing-proton-dose-on-ct/leaderboard/)

| Date   | First author       | Paper title                                                                                                                                                                                                             | Beam MAE ↓      | IDD curve distance ↓ | Stratified plan MAE ↓ | Local gamma index ↑ | DVH clinical score ↓ | Runtime (s) ↓ | Code                                                    |
| ------ | ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | --------------------- | ---------------------- | -------------------- | --------------------- | -------------- | ------------------------------------------------------- |
| 202609 | Lukas Zimmermann   | [PyDoseRT Proton: A GPU Pencil-Beam Engine with a Convolutional Residual-Correction Network for Fast Proton Dose Calculation](https://arxiv.org/abs/2609.01018)                                                          | 0.0048 ± 0.0011 | 0.0019 ± 0.0010      | 0.0032 ± 0.0009       | 99.4221 ± 0.5592    | 0.2227 ± 0.1439      | 88.0222        | [Code](https://github.com/UMU-DDI/PyDoseRT)              |
| 202610 | Jiyoon Kweon       | [Fast Proton Dose Calculation via Beam’s-Eye-View ConvLSTM](https://grand-challenge.org/media/evaluation-supplementary/838/40bddd81-2c76-4add-bcdf-e31cf93c50be/DoseRAD2026_MIPL.pdf)                                   | 0.0061 ± 0.0014 | 0.0047 ± 0.0012      | 0.0055 ± 0.0015       | 96.7438 ± 2.7703    | 0.3095 ± 0.2100      | 17.2345        | NA                                                      |
| 202609 | Chen Cheng         | [BEAM3R: Beam’s-Eye-View Architecture with Mamba-3 for Implicit Dose Reconstruction](https://arxiv.org/abs/2609.04747)                                                                                                  | 0.0058 ± 0.0013 | 0.0027 ± 0.0008      | 0.0054 ± 0.0015       | 96.7192 ± 3.0408    | 0.3507 ± 0.2977      | 18.7414        | [Code](https://github.com/doserad-IX/ImageX-DoseRAD2026) |
| 202610 | Maxim Braunsburger | [A Factorised 3D U-Net in the Beamlet Frame for Proton Pencil-Beam Dose Calculation on CT](https://grand-challenge.org/media/evaluation-supplementary/838/2bd19a31-5587-418a-ac18-0513e1687448/DoseRAD2026_maximfyn.pdf) | 0.0065 ± 0.0017 | 0.0030 ± 0.0014      | 0.0054 ± 0.0016       | 97.6501 ± 2.3051    | 0.3755 ± 0.3030      | 17.6430        | NA                                                      |

#### Task 4 · Proton dose on MRI

[Final results](https://doserad2026.grand-challenge.org/evaluation/final-testing-proton-dose-on-mr/leaderboard/)

| Date   | First author     | Paper title                                                                                                                                                                                                                                                                    | Beam MAE ↓      | IDD curve distance ↓ | Stratified plan MAE ↓ | Local gamma index ↑ | DVH clinical score ↓ | Runtime (s) ↓ | Code                                             |
| ------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------- | --------------------- | ---------------------- | -------------------- | --------------------- | -------------- | ------------------------------------------------ |
| 202609 | Lukas Zimmermann | [PyDoseRT Proton: A GPU Pencil-Beam Engine with a Convolutional Residual-Correction Network for Fast Proton Dose Calculation](https://arxiv.org/abs/2609.01018)                                                                                                                 | 0.0169 ± 0.0102 | 0.0271 ± 0.0293      | 0.0206 ± 0.0201       | 85.6350 ± 11.6995   | 3.8052 ± 6.8934      | 95.7301        | [Code](https://github.com/UMU-DDI/PyDoseRT)       |
| 202610 | Cédric Hémon   | [Energy-Conditioned Residual 3D UNet for Proton Dose Prediction from CT and MRI with TotalSynth-Based Synthetic CT](https://grand-challenge.org/media/evaluation-supplementary/838/b654eeda-6d89-4b82-a2b7-7e5b90ec0e02/DoseRAD2026_BreizhDose.pdf)                             | 0.0188 ± 0.0097 | 0.0294 ± 0.0283      | 0.0226 ± 0.0178       | 83.3299 ± 10.2894   | 3.9023 ± 6.2596      | 52.0709        | NA                                               |
| 202610 | Kai Wang         | [A Unified Differentiable Physics-Prior Residual 3D U-Net for Beam-Level Dose Prediction across Photon and Proton Radiotherapy on CT and MRI](https://grand-challenge.org/media/evaluation-supplementary/838/e5afb9f4-adda-44be-b1eb-a7265c73aed2/DoseRAD2026_AMC_DoseCalc.pdf) | 0.0204 ± 0.0088 | 0.0319 ± 0.0248      | 0.0236 ± 0.0163       | 82.2570 ± 11.2053   | 4.1321 ± 6.0331      | 179.0467       | [Code](https://github.com/wangkaiwan/PhyPriorNet) |

## Multi-task image analysis

### Multimodal Vessel-Specific Intracranial Aneurysm Classification and Segmentation Challenge [(TopAneu)](http://topaneu-26.grand-challenge.org/)

#### Task 1 · Vessel-specific classification

[Final results](https://topaneu-26.grand-challenge.org/results/)

| Date   | First author | Paper title | F1 ↑  | Precision ↑ | Recall ↑ | MCC ↑ | Code                                                         |
| ------ | ------------ | ----------- | ------ | ------------ | --------- | ------ | ------------------------------------------------------------ |
| 202610 | Ryo Tamoto   | —          | 0.4106 | 0.5285       | 0.4221    | 0.4646 | [Code](https://github.com/tamotamo17/topaneu-2026-tamotamo17) |

#### Task 2 · Vessel-specific segmentation

[Final results](https://topaneu-26.grand-challenge.org/results/)

| Date   | First author  | Paper title                                                                                                                           | F1 ↑  | Precision ↑ | Recall ↑ | MCC ↑ | Dice ↑ | VolSim ↑ | HD95 ↓ | Code                                                         |
| ------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------ | ------------ | --------- | ------ | ------- | --------- | ------- | ------------------------------------------------------------ |
| 202606 | Pengcheng Shi | [Intracranial Aneurysm Classification and Segmentation via Tri-Axial ROI and Multi-Task Learning](https://arxiv.org/html/2606.26706v1) | 0.4197 | 0.4944       | 0.4689    | 0.5171 | 0.2283  | 0.2524    | 198     | NA                                                           |
| 202610 | Ryo Tamoto    | —                                                                                                                                    | 0.4106 | 0.5285       | 0.4221    | 0.4646 | 0.2032  | 0.2410    | 205     | [Code](https://github.com/tamotamo17/topaneu-2026-tamotamo17) |

### Transformative Research and Efficient AI Technologies for Multimodal Management of Tuberculosis [(TREAT-MMTB)](https://treat-mmtb.mi2rl.co/)

#### Task 1 · Cavity detection and segmentation

[Final results](https://treat-mmtb.mi2rl.co/#leaderboard) · [LIMITLESS lab award announcement](https://limitless.knu.ac.kr/news)

| Date   | First author | Paper title                                                                                                                                                                                | External final score ↑ | Accuracy ↑ | Dice ↑ | Code                                                                     |
| ------ | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------- | ----------- | ------- | ------------------------------------------------------------------------ |
| 202609 | Beodeul Kang | [Morphology-Informed Deep Ensemble Learning for Pulmonary Cavity Detection and Segmentation on Chest X-Rays](https://papers.miccai.org/miccai-2026-sat/TREAT-MMTB_007.html)                 | 0.5499 | 0.7343 | 0.1198 | NA                                                                       |
| 202609 | Seonyu Park  | [CaviFusionNet-T1: A Multi-Branch Ensemble for Pulmonary Cavity Detection and Segmentation in the TREAT-MMTB 2026 Challenge](https://papers.miccai.org/miccai-2026-sat/TREAT-MMTB_003.html) | 0.4849                  | 0.6425      | 0.1172  | NA                                                                       |
| 202609 | Seongeun Lee | [Detection-Gated Cavity Segmentation on Chest X-rays with Vision–Language Pretraining](https://papers.miccai.org/miccai-2026-sat/TREAT-MMTB_004.html)                                      | 0.5127                  | 0.6477      | 0.1975  | [Code](https://github.com/deepnoid-ai/TREAT-MMTB-2026-Task1-MultimodalAI) |

#### Task 2 · Tuberculosis classification

[Final results](https://treat-mmtb.mi2rl.co/#leaderboard)

| Date   | First author  | Paper title                                                                                                                                                                  | External full-set score ↑ | Code                                                                     |
| ------ | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | ------------------------------------------------------------------------ |
| 202609 | Yong Eun Jang | [Class-Weighted Metadata-Aware Ark+ Fusion for Multimodal Tuberculosis Classification](https://papers.miccai.org/miccai-2026-sat/TREAT-MMTB_006.html)                         | 0.8670                     | [Code](https://github.com/sampamisra/treat-mmtb.miccai2026_Task2_GleeLab) |
| 202609 | Seongeun Lee  | [Generalizable Tuberculosis Classification on Chest X-rays through Multi-Source Curation and Model Ensembling](https://papers.miccai.org/miccai-2026-sat/TREAT-MMTB_005.html) | 0.7982                     | [Code](https://github.com/deepnoid-ai/TREAT-MMTB-2026-Task2-MultimodalAI) |

### HEad and neCK TumOR Lesion Segmentation, Staging and Prognosis using Multimodal Data [(HECKTOR)](https://hecktor26.grand-challenge.org/)

[Final results](https://hecktor26.grand-challenge.org/testing-leaderboard/)

| Date   | First author | Paper title                                                                                                                                                  | Weighted score ↑ | Mean Dice ↑ | RFS C-index ↑ | T-stage balanced accuracy ↑ | N-stage balanced accuracy ↑ | Code |
| ------ | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- | ------------ | -------------- | ---------------------------- | ---------------------------- | ---- |
| 202609 | Xinlu Shi    | [Efficient Multi-Task Framework for Head and Neck Segmentation, Staging, and Prognosis](https://papers.miccai.org/miccai-2026-sat/HECKTOR_007.html)           | 0.6402            | 0.693        | 0.6388         | 0.5457                       | 0.6612                       | NA   |
| 202609 | Chenfan Xu   | [Wide-Field PET/CT Segmentation, Local Refinement, and Clinical-Variable Models for HECKTOR 2026](https://papers.miccai.org/miccai-2026-sat/HECKTOR_006.html) | 0.6327            | 0.6497       | 0.6593         | 0.5896                       | 0.5907                       | NA   |

### BraTS 2026 Cluster of Challenges [(BraTS)](https://challenges.synapse.org/Challenges/DetailsPage/Overview?id=syn74274097)

#### BraTS-METS · Brain metastases segmentation

[Sheet entries](https://docs.google.com/spreadsheets/d/1WxY75dQwSYV4U2RNH1lkz0BlI_GW-vaFi146GfUk-y0/edit?gid=0#gid=0&range=Y89:AB89)

| Date   | First author | Paper title                                                                                                                                          | Final test score | Code |
| ------ | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ---- |
| 202609 | Mahdi Islam  | [Brain Metastases Segmentation for BraTS 2026 Task 1: A Multi-Architecture Comparison](https://papers.miccai.org/miccai-2026-sat/BraTS_METS_027.html) | —               | NA   |

#### BraTS-PEDs · Pediatric brain tumor segmentation

[Official results, Table 2](https://papers.miccai.org/miccai-2026-sat/BraTS_PEDs_000.html)

| Date   | First author           | Paper title                                                                                                                                                                               | Whole-tumor DSC ↑ | Whole-tumor NSD ↑ | Code |
| ------ | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------ | ---- |
| 202609 | Long Lai               | [Mechanism-Aware Post-Processing Under a Submission Budget: FLAIR-Viaevum at the BraTS 2026 METS, PEDs and GoAT Challenges](https://papers.miccai.org/miccai-2026-sat/BraTS_PEDs_014.html) | 0.930 ± 0.112     | 0.849 ± 0.197     | NA   |
| 202609 | Yong Chen              | [LoG-Augmented nnU-Net Ensemble for Pediatric Brain Tumor Segmentation](https://papers.miccai.org/miccai-2026-sat/BraTS_PEDs_005.html)                                                     | 0.929 ± 0.110     | 0.845 ± 0.194     | NA   |
| 202609 | Ajesh Saviour Paravila | [Reliability-Weighted Supervision with Class Frequency Correction for Pediatric Brain Tumor Segmentation](https://papers.miccai.org/miccai-2026-sat/BraTS_PEDs_017.html)                   | 0.921 ± 0.118     | 0.822 ± 0.224     | NA   |

#### BraTS-GoAT · Generalization across tumor entities

[Sheet entries](https://docs.google.com/spreadsheets/d/1WxY75dQwSYV4U2RNH1lkz0BlI_GW-vaFi146GfUk-y0/edit?gid=0#gid=0&range=Y91:AB91)

| Date   | First author         | Paper title                                                                                                                                                                                                            | Final test score | Code                                                       |
| ------ | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ---------------------------------------------------------- |
| 202609 | Sanskriti Srivastava | [Self-Supervised Pretraining for Generalizable Brain Tumor Segmentation in the BraTS-GoAT Challenge](https://papers.miccai.org/miccai-2026-sat/BraTS_GoAT_011.html)                                                     | —               | [Code](https://github.com/sanskriti21mnnit/BraTS-GoAT-2026) |
| 202609 | Aarush Sinha         | [Generalisation Across Tumor Entities with a From-Scratch Residual-Encoder U-Net: A Baseline and an Analysis of Training–Validation Distribution Shift](https://papers.miccai.org/miccai-2026-sat/BraTS_GoAT_018.html) | —               | [Code](https://github.com/AagRaj/NeuroAI-BRATS-GoAT2026)    |

#### BraTS-Inpainting · Healthy-tissue synthesis

[Sheet entries](https://docs.google.com/spreadsheets/d/1WxY75dQwSYV4U2RNH1lkz0BlI_GW-vaFi146GfUk-y0/edit?gid=0#gid=0&range=Y92:AB92)

| Date   | First author  | Paper title                                                                                                                                                                | Final test score | Code |
| ------ | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ---- |
| 202609 | Quan Huu Cap  | [RESIN: Residual Synthesis for Healthy-Tissue Inpainting in Brain MRI](https://papers.miccai.org/miccai-2026-sat/BraTS_Inpainting_020.html)                                 | —               | NA   |
| 202609 | Hongjuan Wang | [Dynamic Shape-Aware Mask-Augmented Conditional 3D Pix2Pix for Healthy Tissue Inpainting in Brain MRI](https://papers.miccai.org/miccai-2026-sat/BraTS_Inpainting_005.html) | —               | NA   |
| 202609 | Bui Van Hung  | [Conditional Flow Matching for Local Synthesis of Healthy Brain Tissue in 3D MRI](https://papers.miccai.org/miccai-2026-sat/BraTS_Inpainting_004.html)                      | —               | NA   |

#### BraTS-Pathology · Glioblastoma subregion classification

[Official results, Table 4](https://papers.miccai.org/miccai-2026-sat/BraTS_Path_000.html)

| Date   | First author     | Paper title                                                                                                                                                                                            | Macro-F1 ↑ | MCC ↑ | BraTS-Path score ↑ | Code                                                        |
| ------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------- | ------ | ------------------- | ----------------------------------------------------------- |
| 202609 | Lingyi Zhao      | [Foundation-Model Ensembling with Vision–Language-Informed Representations for Glioblastoma Subregion Classification](https://papers.miccai.org/miccai-2026-sat/BraTS_Path_013.html)                   | 0.571       | 0.647  | 0.609               | [Code](https://github.com/lingyigt/bratspath-2026-inference) |
| 202609 | Agata Polejowska | [Neuropathology in the embedding space of glioblastoma heterogeneity: identifying classification-relevant signals with machine learning](https://papers.miccai.org/miccai-2026-sat/BraTS_Path_002.html) | 0.553       | 0.641  | 0.597               | NA                                                          |
| 202609 | Ujjwal Baid      | [Leakage-Free Patient-Grouped Evaluation of Frozen Pathology Foundation Models for Long-Tailed Glioma Sub-region Classification](https://papers.miccai.org/miccai-2026-sat/BraTS_Path_008.html)         | 0.532       | 0.642  | 0.587               | [Code](https://github.com/ujjwalbaid0408/BraTS2026_PATH)     |

### Vision-Language Modeling in 3D Medical Imaging [(VLM3D)](https://vlm3dchallenge.com/)

#### CT abnormality classification

[Submission results](https://huggingface.co/odurugol/vlm3d-beyond-normals)

| Date   | First author         | Paper title | AUROC ↑ | F1 ↑  | CRG ↑ | Code                                                                       |
| ------ | -------------------- | ----------- | -------- | ------ | ------ | -------------------------------------------------------------------------- |
| 202610 | Ömer Faruk Durugöl | —          | 0.8764   | 0.6487 | 0.5715 | [Code](https://huggingface.co/odurugol/vlm3d-beyond-normals/tree/main/code) |

#### CT volume generation

[Submission release](https://huggingface.co/EnyaWoooo/ctflowv2-vlm3d2026)

| Date   | First author | Paper title | Final test score | Code                                          |
| ------ | ------------ | ----------- | ---------------- | --------------------------------------------- |
| 202610 | Jiayi Wang   | —          | —               | [Code](https://github.com/WongJiayi/CTFlow-v2) |

### Foundation Model Challenge for Brain MRI [(FOMO26)](https://fomo26.github.io/)

#### Task 1 · Infarct classification

[Final results](https://fomo26.github.io/results/)

| Date   | First author      | Paper title | Methods AUROC ↑ | Open AUROC ↑ | Code                                               |
| ------ | ----------------- | ----------- | ---------------- | ------------- | -------------------------------------------------- |
| 202610 | Chunyi (Eric) Liu | —          | 0.795            | 0.788         | [Code](https://github.com/cliu238/fomo26-fariateam) |

#### Task 3 · Brain age estimation

[Final results](https://fomo26.github.io/results/)

| Date   | First author      | Paper title | Methods correlation ↑ | Methods MAE (years) ↓ | Open correlation ↑ | Open MAE (years) ↓ | Code                                               |
| ------ | ----------------- | ----------- | ---------------------- | ---------------------- | ------------------- | ------------------- | -------------------------------------------------- |
| 202610 | Chunyi (Eric) Liu | —          | 0.762                  | 8.60                   | 0.708               | 9.56                | [Code](https://github.com/cliu238/fomo26-fariateam) |

#### Task 4 · Trigeminal neuralgia segmentation, open track

[Final results](https://fomo26.github.io/results/)

| Date   | First author      | Paper title | Dice ↑ | NSD ↑ | Code                                               |
| ------ | ----------------- | ----------- | ------- | ------ | -------------------------------------------------- |
| 202610 | Chunyi (Eric) Liu | —          | 0.413   | 0.631  | [Code](https://github.com/cliu238/fomo26-fariateam) |
| 202610 | Suhyun Ahn        | —          | 0.171   | 0.324  | [Code](https://github.com/Ahn-Ssu/fomo26_CGVision)  |

#### Task 4 · Trigeminal neuralgia segmentation, methods track

[Final results](https://fomo26.github.io/results/)

| Date   | First author  | Paper title | Dice ↑ | NSD ↑ | Code                                                      |
| ------ | ------------- | ----------- | ------- | ------ | --------------------------------------------------------- |
| 202610 | Asbjørn Munk | —          | 0.447   | 0.679  | [Code](https://github.com/TTAsuka/FOMO26-FOMOHINT-Methods) |

#### Task 5 · Polymicrogyria classification, methods track

[Final results](https://fomo26.github.io/results/)

| Date   | First author | Paper title | AUROC ↑ | Code                                              |
| ------ | ------------ | ----------- | -------- | ------------------------------------------------- |
| 202610 | Charles Lane | —          | 0.789    | [Code](https://github.com/MedARC-AI/walnut-fomo26) |

#### Task 5 · Polymicrogyria classification, open track

[Final results](https://fomo26.github.io/results/)

| Date   | First author | Paper title | AUROC ↑ | Code                                              |
| ------ | ------------ | ----------- | -------- | ------------------------------------------------- |
| 202610 | Suhyun Ahn   | —          | 0.695    | [Code](https://github.com/Ahn-Ssu/fomo26_CGVision) |

#### Task 6 · Linear probing, methods track

[Final results](https://fomo26.github.io/results/)

| Date   | First author | Paper title | One-vs-rest F1 ↑ | One-vs-rest AUROC ↑ | Code                                              |
| ------ | ------------ | ----------- | ----------------- | -------------------- | ------------------------------------------------- |
| 202610 | Charles Lane | —          | 0.593             | 0.731                | [Code](https://github.com/MedARC-AI/walnut-fomo26) |

#### Task 7 · Bias and fairness, open track

[Final results](https://fomo26.github.io/results/)

| Date   | First author | Paper title | Fairness F1 ↑ | Fairness AUROC ↑ | Code                                              |
| ------ | ------------ | ----------- | -------------- | ----------------- | ------------------------------------------------- |
| 202610 | Suhyun Ahn   | —          | 0.927          | 0.938             | [Code](https://github.com/Ahn-Ssu/fomo26_CGVision) |

### Endoscopic Vision Challenge 2026 [(EndoVis)](https://endovis.org/)

#### RARE · Barrett’s esophagus neoplasia classification

[Final results](https://rare26.grand-challenge.org/evaluation/closed-testing-phase/leaderboard/)

| Date   | First author                | Paper title                                                                                                                                                                                              | Score ↑ | PPV at 90% recall ↑ | AUROC ↑ | AUPRC ↑ | Code                                                   |
| ------ | --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------- | -------- | -------- | ------------------------------------------------------ |
| 202610 | Sadudee Poliwat             | [INWZA 007: Integrated Neural Weighted Zoom Architecture for Early Barrett’s Neoplasia Detection](https://raw.githubusercontent.com/snowoakk/RARE26-SadudeeP/HEAD/manuscript/Rare26_Inwza_Algorithm.pdf) | 0.2175   | 0.2175               | 0.9819   | 0.7164   | [Code](https://github.com/snowoakk/RARE26-SadudeeP)     |
| 202610 | Chandra Harsha Rachabathuni | —                                                                                                                                                                                                       | 0.0953   | 0.0953               | 0.9542   | 0.6750   | [Code](https://github.com/rachac-umass/RAR26-Synth-ViT) |

#### SurgVU · Surgical tool detection

[Final results](https://surgvu26.grand-challenge.org/results/)

| Date   | First author | Paper title                                                                                                                                             | mAP ↑ | Code                                                                            |
| ------ | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------------------------------- |
| 202610 | Lu Ping      | —                                                                                                                                                      | 0.572  | [Code](https://github.com/lukestar-5/surgvu2026-cat1) (challenge implementation) |
| 202610 | Quan Huu Cap | [SurgVU Challenge 2026 — Team Capybara Team Report](https://github.com/huuquan1994/surgvu26-cat1-submission/raw/main/SurgVU26-Cat1-Capybara-Report.pdf) | 0.5719 | [Code](https://github.com/huuquan1994/surgvu26-cat1-submission)                  |

#### SurgVU · Visual question answering

[Final results](https://surgvu26.grand-challenge.org/results/)

| Date   | First author       | Paper title                                                                                                                                             | BERT-F1 ↑ | Code                                                                          |
| ------ | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ----------------------------------------------------------------------------- |
| 202610 | Quan Huu Cap       | [SurgVU Challenge 2026 — Team Capybara Team Report](https://github.com/huuquan1994/surgvu26-cat2-submission/raw/main/SurgVU26-Cat2-Capybara-Report.pdf) | 0.6873     | [Code](https://github.com/huuquan1994/surgvu26-cat2-submission)                |
| 202610 | Jiayuan Huang      | —                                                                                                                                                      | 0.6871     | [Code](https://github.com/mobarakol/UoM_SurgicalAI_SurgVU2026)                 |
| 202610 | Noah John Kalthoff | —                                                                                                                                                      | 0.6604     | [Code](https://github.com/opscribe-ai/MICCAI-EndoVis-SurgVU26-cat2-submission) |

#### STIR · 2D tissue point tracking

[Final results](https://www.synapse.org/Synapse:syn74381557/wiki/639995)

| Date   | First author | Paper title | Average Jaccard ↑ | Code                                                                                                                 |
| ------ | ------------ | ----------- | ------------------ | -------------------------------------------------------------------------------------------------------------------- |
| 202610 | Mayank Anand | —          | 0.688              | [Code](https://github.com/mohanreddythippireddy14-cell/STIR-CHALLENGE-2026-MICCAI-ENDOVIS) (challenge implementation) |

#### TIGER-SQ-AI · 31-class semantic segmentation

[Final results](https://www.synapse.org/Synapse:syn74209386/wiki/639941)

| Date   | First author       | Paper title | Dice ↑ | Normalized Hausdorff distance ↓ | Code                                                              |
| ------ | ------------------ | ----------- | ------- | -------------------------------- | ----------------------------------------------------------------- |
| 202610 | Thị Minh Thư Vũ | —          | 0.77    | 0.15                             | [Code](https://github.com/ThiMinhThuVu/Tiger_SQ_AI_Genesis_CVMAIL) |

#### CLiMB · Colonoscopy localization and mapping

[Submission report](https://github.com/JmeesInc/CLiMB26-jmees)

| Date   | First author     | Paper title                                                                                                                                                                                                                                 | CLiMB score (author-reported) | Code                                             |
| ------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------ |
| 202610 | Shunsuke Kikuchi | [Sub-map-aware feed-forward monocular SLAM for colonoscopy: windowed Depth Anything 3 with fisheye field-of-view correction and robust rotation averaging](https://github.com/JmeesInc/CLiMB26-jmees/raw/main/writeup/climb2026_jmees26.pdf) | 4.078                         | [Code](https://github.com/JmeesInc/CLiMB26-jmees) |
