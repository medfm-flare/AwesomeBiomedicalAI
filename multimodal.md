# Multimodal AI

Cross-modal health models without a single dominant biomedical domain.

**Maintainer:** @Yeonwoo Seo ([Homepage](https://yws0322.github.io/) / [LinkedIn](https://www.linkedin.com/in/yeonwoo-seo-8950372bb/) / [GitHub](https://github.com/yws0322))

**41 entries** · **Last updated: 202612** · [Back to index](README.md)

## Paper overview

Click a model name to jump to its expandable record. A dash (—) means the value has not been confirmed from the paper or an official release.

| Date | Model | Venue | Model Size | Modalities | Pre-training | Downstream Tasks |
| --- | --- | --- | --- | --- | --- | --- |
| 202612 | [Ontology-Guided Chest CT FM](#model-ontology-chest-ct-fm-202612) | arXiv | — | 3D chest CT + radiology report text | vision-language contrastive, LoRA on frozen encoders | zero-shot finding detection, clinical characterization +1 |
| 202612 | [GABI](#model-gabi-202612) | Med. Image Anal. | ~56.0M | Structural MRI slices + clinical tabular data (demographics, APOE4, CSF, PET-derived values, cognitive scores) | BYOL-initialized image encoder, supervised + image–tabular contrastive, gate fine-tuning | AD/MCI classification, CDR staging, autism detection, glioma grading +1 |
| 202611 | [MultiTIPS Framework](#model-multitips-202611) | Med. Image Anal. | — | Portal-venous CT (deep features + radiomics) + clinical tabular data | frozen 3D CT encoder, staged supervised multi-task training | survival, portal pressure regression, hepatic encephalopathy, segmentation |
| 202611 | [VirTues-M2](#model-virtues-m2-202611) | arXiv | ~322M | H&E histopathology + multiplex spatial proteomics (+ protein sequence) | self-supervised, multimodal iBOT + DINO | tissue phenotyping, panoptic cell segmentation +3 |
| 202611 | [STAT](#model-stat-202611) | arXiv | 0.65M trained (frozen encoders) | 3D CT + radiology report text | frozen encoders, supervised linear head on report-derived weak labels | zero-shot finding classification, localization |
| 202611 | [Sage-Med](#model-sage-med-202611) | arXiv | 35B (3B activated) | Medical images + text | continual pretraining, mid-training, staged SFT, adaptive RL | medical VQA, report generation +2 |
| 202611 | [BioLoom](#model-bioloom-202611) | arXiv | 454M | Biomedical figure images + captions/text | contrastive image-text, structure-aware relation loss | zero-shot classification, image-text retrieval +1 |
| 202611 | [DIINN](#model-diinn-202611) | npj Digit. Med. | — | Preoperative CT + H&E whole-slide images | end-to-end supervised (ResNet50 tile features, ViT on CT, late fusion) | disease-free survival prediction, risk stratification +2 |
| 202611 | [Multimodal MoE Asthma Biomarker](#model-asthma-moe-202611) | npj Digit. Med. | 362,679 trained (frozen encoders) | Voice (sustained vowel + reading passage) + clinical/demographic variables | frozen encoders (BYOL-A, Whisper), supervised mixture-of-experts | self-reported asthma identification |
| 202611 | [THREADS](#model-threads-202611) | Nat. Cancer | 11.3M slide encoder (+ frozen CONCHv1.5 ViT-L) | H&E WSI + bulk RNA-seq + targeted DNA panel | multimodal contrastive, slide–molecular InfoNCE | subtyping, mutation prediction +4 |
| 202611 | [MyoECG](#model-myoecg-202611) | arXiv | — | 12-lead ECG + cardiac MRI (CMR used in pretraining only) | cross-modal teacher-student alignment, CMR-phenotype guided | cardiomyopathy detection, subtype classification +1 |
| 202610 | [DP-VIB](#model-dp-vib-202610) | Med. Image Anal. | — | H&E whole-slide images + bulk RNA-seq (pathway tokens) | VIB-derived prototype priors, then Cox + contrastive fusion training | pan-cancer survival prediction, NSCLC subtyping |
| 202610 | [MedVTok](#model-medvtok-202610) | arXiv | Not disclosed | 2D images + 3D volumes across 9 medical imaging modalities | slice differential regularization + multi-expert representation alignment | classification, retrieval, segmentation, synthesis, VQA, report generation |
| 202610 | [EchoChat](#model-echochat-202610) | arXiv | Not disclosed | Echocardiography video + text (reports/instructions) | instruction tuning with chain-of-thought visual grounding | condition recognition, quantification, report co-generation |
| 202610 | [MedGemma](#model-medgemma-202610) | Nat. Med. | 4B / 27B (+ ~400M vision encoder) | Chest X-ray, dermatology, histopathology, retinal, CT, MRI, ultrasound + medical text | continued pretraining then post-training on medical tasks | image classification, VQA, report generation, agentic reasoning +1 |
| 202610 | [EVLF-FM](#model-evlf-fm-202610) | Nat. Med. | ~9B | Medical images (11 modalities, 6 specialties) + clinical text | supervised fine-tuning then GRPO reinforcement fine-tuning | diagnosis/classification, VQA, visual grounding, reasoning |
| 202610 | [B-RAD](#model-b-rad-202610) | npj Digit. Med. | — | Breast ultrasound images + clinical reports (text) | cross-modal retrieval-augmented alignment | biopsy-triage classification, BI-RADS assessment, lesion localization |
| 202609 | [NV-Reason-CT](#model-nv-reason-ct-202609) | arXiv | ~4B+ (Qwen3.5-4B LLM plus vision encoder, total not disclosed) | Volumetric 3D CT + radiology report text | supervised fine-tuning then GRPO reinforcement learning | abnormality classification, report generation, Q&A, reasoning dialogue |
| 202609 | [WILSON](#model-wilson-202609) | arXiv | ~133.7M | Histopathology (composite whole-slide images) + pathology report text | vision-language alignment against report text | diagnostic classification, subtyping, TIL grading, text retrieval |
| 202608 | [oFM](#model-ofm-202608) | arXiv | 421M trained + 5.1B frozen (PRISM2) | EHR/clinical text + DNA + RNA + H&E pathology | three-stage: TSDAE reconstruction, masked/JEPA-style trajectory prediction | prognostic prediction, treatment-benefit ranking +1 |
| 202608 | [VirTues](#model-virtues-202608) | Nature | ~43.4M | Multiplex spatial proteomics + protein sequence | self-supervised, masked autoencoding | reconstruction, cell typing, niche annotation, biomarker discovery +1 |
| 202607 | [PRISM2](#model-prism2-202607) | Nat. Med. | 4.6B | Histopathology + clinical text | contrastive, next-token prediction | detection, subtyping, grading +4 |
| 202607 | [RisQ](#model-risq-202607) | medRxiv | — | EHR/diagnoses + labs + lifestyle + genetics | N/A (supervised, no separate pretraining) | zero-shot disease risk prediction |
| 202607 | [DeepComp](#model-deepcomp-202607) | Ann. Oncol. | — | Preoperative CT (tumor + peritumoral + body composition) + clinical variables | frozen foundation-model embeddings, supervised tabular fusion | complication prediction, survival prediction |
| 202605 | [Breast Cancer Prognostication AI](#model-breast-cancer-prognostication-202605) | Nat. Commun. | — | H&E histopathology images + structured clinical variables | self-supervised (pathology encoder), supervised prognosis fusion | recurrence/death prediction |
| 202604 | [APOLLO](#model-apollo-202604) | arXiv | — | EHR (diagnoses, meds, labs, notes) + pathology images | masked modeling | patient retrieval, disease onset, progression +3 |
| 202602 | [MAOSS](#model-maoss-202602) | Nat. Commun. | — | Non-contrast CT + CT biomarkers + demographics + labs | supervised two-stage, ordinal regression + curated distillation | steatosis grading, fibrosis detection, cirrhosis risk |
| 202601 | [Emu3](#model-emu3-202601) | Nature | 8.49B | Text + image + video | next-token prediction, autoregressive | image gen, video gen, vision-language understanding |
| 202512 | [GigaTIME](#model-gigatime-202512) | Cell | ~9M | H&E histopathology → multiplex immunofluorescence | supervised, cross-modal translation | H&E-to-mIF translation, biomarker discovery, stratification |
| 202512 | [SurvPGC](#model-survpgc-202512) | npj Digit. Med. | — | Histopathology + transcriptomics + clinical text | frozen foundation encoders, supervised fusion | pan-cancer survival prediction |
| 202512 | [PathGen](#model-pathgen-202512) | Nat. Commun. | — | Histopathology to gene-expression generation | diffusion-based generative, conditioned on WSI embeddings | grading, subtyping, survival prediction |
| 202511 | [GlioSurv](#model-gliosurv-202511) | npj Digit. Med. | — | Multiparametric MRI + clinical + molecular markers | self-supervised (imaging), frozen (clinical) | survival prediction, risk stratification |
| 202510 | [MRI-PTPCa](#model-mri-ptpca-202510) | Nat. Cancer | — | Multiparametric MRI (input) + pathology labels | self-supervised contrastive (BYOL), multi-level supervised | PCa diagnosis, CSPCa diagnosis +1 |
| 202509 | [PROGPath](#model-progpath-202509) | Signal Transduct. Target. Ther. | — | Histopathology + clinical variables | self-supervised (patch encoder), weakly supervised (fusion) | pan-cancer survival prediction |
| 202508 | [AD Biomarker Fusion](#model-ad-biomarker-fusion-202508) | Nat. Commun. | — | Demographics + history + biomarkers + structural MRI | supervised, two-stage | amyloid/tau PET-status classification |
| 202507 | [LUCID](#model-lucid-202507) | Cell Rep. Med. | ~632M | CT + chief complaints (text) + labs + demographics | supervised, two-stage | EGFR mutation prediction, survival prediction |
| 202507 | [TRIBE](#model-tribe-202507) | arXiv | ~1B | Video + audio + text | frozen encoders, supervised fusion | whole-brain fMRI response prediction |
| 202505 | [MDLM](#model-mdlm-202505) | npj Digit. Med. | — | CT + histopathology + clinical features | supervised (ImageNet), supervised fusion | survival prediction, radiotherapy stratification |
| 202503 | [Orpheus](#model-orpheus-202503) | Nat. Commun. | — | Histopathology + pathology text reports | self-supervised (tiles), supervised regression | recurrence-score regression, risk stratification |
| 202502 | [Renal CT-Pathology AI](#model-renal-ct-pathology-202502) | Nat. Commun. | — | Pre-operative CT + linked pathology/outcome labels | supervised, segmentation pretraining | malignancy prediction, aggressiveness prediction |
| 202408 | [MuMo](#model-mumo-202408) | Signal Transduct. Target. Ther. | — | CT + histopathology (HER2 IHC) + clinical reports | supervised, pretrained segmentation preprocessing | treatment response prediction |

## Details

Click a model to expand its record.

<a id="model-ontology-chest-ct-fm-202612"></a>
<details>
<summary><b>Ontology-Guided Chest CT FM</b> — An Ontology-Guided Chest CT Foundation Model with Large-Scale Radiology Report Supervision <i>(arXiv 202612)</i></summary>

**[An Ontology-Guided Chest CT Foundation Model with Large-Scale Radiology Report Supervision](https://arxiv.org/abs/2612.07933)**

*arXiv* · 202612 · Han Liu & Dorin Comaniciu (Siemens Healthineers) · [arXiv:2612.07933](https://arxiv.org/abs/2612.07933)

| | |
| --- | --- |
| **Parameters** | Not disclosed (about 2.4M trainable vision LoRA parameters on a frozen ViT-B backbone; the paper does not give a model name and calls its model "Ours") |
| **Backbone** | V-JEPA 2.1 ViT-B video encoder adapted to CT with LoRA (backbone frozen, 768-d pooled feature) and a frozen CXR-BERT text encoder with trainable LoRA and projection layers |
| **Pre-training** | vision-language contrastive, LoRA on frozen encoders<br>A compositional clinical ontology, built by an LLM-based ontology agent from report observations plus clinical guidelines, supplies shared targets. Image features are jointly aligned with reports, anatomy, findings and attributes using report-level InfoNCE, finding-level presence, attribute-level categorical/ordinal, and anatomy-level patch cross-entropy + Dice losses. |
| **Training data** | Five internal collections plus the public CT-RATE<br>**~250K** CT images · **81,072** patients · **1.7M** findings · **1.8M** attributes · **12.7M** anatomical structures |
| **Downstream tasks** | zero-shot finding detection, clinical characterization, frozen-encoder probing<br>Three in-house benchmarks (~41K CT images, lung cancer screening and diagnostic cohorts, multiple institutions) plus frozen-encoder probing on public CT-RATE; qualitative finding localization. |
| **Modalities** | 3D chest CT + radiology report text |
| **Code** | — (no public release or release statement found) |
| **Weights** | — |
| **License** | — |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| In-house lung cancer screening, radiologist-labelled (32 findings) | zero-shot AUC | 0.853 | vs. 0.726 for NV-Reason-CT (next best); paired gain 0.126 (95% CI 0.102–0.157); sensitivity 0.387, precision 0.462 |
| In-house lung cancer screening, report-parsed (89 findings) | zero-shot AUC | 0.895 | vs. 0.725 for NV-Reason-CT |
| In-house diagnostic CT, report-parsed (93 findings) | zero-shot AUC | 0.928 | vs. 0.795 for NV-Reason-CT |
| Clinical attribute characterization (LCS / diagnostic) | mean categorical AUC | 0.726 / 0.741 | vs. 0.606 / 0.617 for NV-Reason-CT |
| CT-RATE (frozen-encoder probing) | mean AUC | 0.882 | vs. 0.871 for FlexiCT and for NV-Reason-CT native VQA |
| Cholecystectomy detection | AUC | 0.993 | vs. 0.815 for RADAR+ |

</details>

<a id="model-gabi-202612"></a>
<details>
<summary><b>GABI</b> — Vision-Language-guided Granularity Alignment and balanced fusion for multimodal brain data <i>(Med. Image Anal. 202612)</i></summary>

**[Vision-Language-guided Granularity Alignment and balanced fusion for multimodal brain data](https://doi.org/10.1016/j.media.2026.104423)**

*Medical Image Analysis* · 202612 (published 2026-12-08) · Yinuo Zhang & Cong Cong · [doi:10.1016/j.media.2026.104423](https://doi.org/10.1016/j.media.2026.104423)

| | |
| --- | --- |
| **Parameters** | 56.0M total (56,013,635) |
| **Backbone** | ResNet-50 image encoder (2,048-d) over 128×128 2D slices from the axial, coronal and sagittal planes; a transformer tabular encoder adapted from TIP (512-d); two-layer MLP heads projecting both into a shared 128-d space; a hypergraph module (HCRL) over tabular feature nodes with intra-patient hyperedges and inter-patient top-8 cosine-similarity hyperedges; sigmoid channel-wise modality gates and [CLS]-token cross-attention fusion with a linear classifier. A frozen Qwen2.5-VL labels each slice with structured anatomical attributes (e.g. hippocampus/ventricle visibility, orientation) that are appended as extra tabular columns. |
| **Pre-training** | self-supervised initialization, supervised + image–tabular contrastive, gate fine-tuning<br>The image encoder is initialized by BYOL self-supervised pretraining. Stage 1 trains jointly on a learnable-weighted sum of cross-entropy and a symmetric image-to-tabular contrastive loss (temperature 0.1, batch 256). Stage 2 freezes both encoders and fine-tunes only the modality gates with a logit-margin term plus an L2 penalty on the gap between the two gates, to balance the modalities. Qwen2.5-VL is used frozen for inference-only attribute generation, with discrete attributes scaled by its confidence; subject-level predictions average slice-level softmax outputs. |
| **Training data** | Five public cohorts, each split 7:2:1 by patient: ADNI (1,762 subjects, 47,054 slices), OASIS-1 (201, 14,010), ABIDE I (652, 46,166), AIBL (1,297, 84,500) and MU-Glioma-Post (200, 31,126); uninformative slices are removed by intensity, background and variance filters<br>**4,112** subjects · **222,856** slices · **5** cohorts |
| **Downstream tasks** | AD/MCI classification, CDR staging, autism detection, glioma grading, zero-shot cross-cohort transfer<br>CN/MCI/AD three-class classification on ADNI and AIBL; CDR 0/0.5/1 classification on OASIS-1; autism vs. typically developing controls on ABIDE I; high- vs. low-grade glioma on MU-Glioma-Post; zero-shot transfer from ADNI to AIBL and OASIS-1. |
| **Modalities** | T1-weighted structural MRI (2D slices, three planes), clinical tabular data (demographics, APOE4 genotype, CSF Aβ/tau/p-tau, FDG/AV45 PET-derived values, cognitive scores; IDH1/2 and MGMT for glioma), vision-language-model-generated slice attributes |
| **Code** | [github.com/Catrin-baze/GABI](https://github.com/Catrin-baze/GABI) |
| **Weights** | — |
| **License** | — |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| ADNI (CN/MCI/AD) | balanced accuracy / F1 / AUC | 71.67% / 70.80% / 85.46 | Best 3D baseline HyperFusion 67.27% / 65.88% / 86.62 (higher AUC); best 2D baseline DAFT BA 63.94%; mean of 5 seeds |
| AIBL (CN/MCI/AD) | balanced accuracy / AUC | 65.93% / 86.77 | Flex-MoE BA 64.08% |
| OASIS-1 (CDR staging) | balanced accuracy | 63.50% | HyperFusion 61.77%; McNemar p = 1.0 on 20 test patients |
| ABIDE I (ASD vs. TC) | balanced accuracy | 59.20% | Flex-MoE 58.12% |
| MU-Glioma-Post (HGG vs. LGG) | balanced accuracy / AUC | 74.86% / 90.58 | STiL BA 73.12% |
| ADNI → AIBL zero-shot transfer | balanced accuracy / AUC | 60.72% / 82.35 | No training on the target cohort |
| Compute | GFLOPs | 3.03 | vs. 325.7 for a 3D ResNet-50 |

</details>

<a id="model-multitips-202611"></a>
<details>
<summary><b>MultiTIPS Framework</b> — Post-TIPS prediction via multimodal interaction: A multi-center dataset and framework for survival, complication, and portal pressure assessment <i>(Med. Image Anal. 202611)</i></summary>

**[Post-TIPS prediction via multimodal interaction: A multi-center dataset and framework for survival, complication, and portal pressure assessment](https://doi.org/10.1016/j.media.2026.104396)**

*Medical Image Analysis* · 202611 (published 2026-11-24) · Junhao Dong & Zhicheng Zhao · [doi:10.1016/j.media.2026.104396](https://doi.org/10.1016/j.media.2026.104396)

| | |
| --- | --- |
| **Model** | No single model name stated; the framework accompanies the MultiTIPS dataset (its segmentation component is named DSDA-MT) |
| **Parameters** | Not disclosed |
| **Backbone** | Portal-vein segmentation by either DSDA-MT (DeepLabV3+ with ResNet-101, Mean Teacher with UniMatch dual-stream strong augmentation) or a MedSAM2-style fine-tuned SAM2-Tiny (Hiera encoder, box prompts); a frozen MedicalNet 3D ResNet-50 extracting 1,280-d voxel features (blocks 1 and 3); 1,595 PyRadiomics features in 103 groups and 5 clinical groups, each embedded by two-layer SNNs (d=256); radiomics–deep feature interaction through Sinkhorn optimal-transport co-attention with global attention pooling (MGRA), an orthogonality-based disentanglement module with a dynamic mask (POD), per-stream transformer encoders, clinical-guided OT co-attention (CGPE), and three MLP prediction heads. |
| **Pre-training** | frozen 3D CT encoder, staged supervised multi-task training<br>No new large-scale pretraining; the MedicalNet 3D ResNet-50 is used frozen. Segmentation: DSDA-MT is first trained fully supervised on 3D-IRCADB portal-vein labels, then semi-supervised with Dice plus weak-to-strong consistency on EMA-teacher pseudo-labels (confidence threshold rising from 0.8 to 0.95; SGD, 200 epochs); the MedSAM2 variant fine-tunes the image encoder and mask decoder with Dice + cross-entropy, prompt encoder frozen (AdamW, 100 epochs). Prognosis: stage I jointly trains the fusion backbone and survival head with a discrete-time NLL survival loss plus 0.1× orthogonality loss (20 epochs); stage II freezes the backbone, trains the portal-pressure head with an L2 loss on the pressure-gradient change, then the hepatic-encephalopathy head with NLL (20 epochs each; Adam, lr 2e-4, batch 1). |
| **Training data** | MultiTIPS, a new public multi-center dataset from 3 Chinese centers: internal Nanfang Hospital cohort (n=306, 5-fold cross-validation; 32 with voxel-level labels) and external Guangzhou (n=27) + Guangxi (n=110) test cohorts. Each patient has four-phase CT, three-structure masks, clinical features and five outcomes (only the portal-venous phase is used); 3D-IRCADB is used only for segmentation pretraining<br>**443** patients · **3** centers · **137** external test patients |
| **Downstream tasks** | survival prediction, portal pressure regression, hepatic encephalopathy prediction, segmentation<br>Overall-survival prediction, post-TIPS portal pressure gradient (PPG) regression, overt hepatic encephalopathy (OHE)-free survival prediction, portal-vein segmentation, and Kaplan–Meier risk stratification. |
| **Modalities** | portal-venous-phase CT (deep voxel features + radiomics of the segmented portal vein), structured clinical data (baseline information, pressure indicators, blood and biochemistry labs, Child-Pugh/MELD/FIPS scores, prior procedures) |
| **Code** | [github.com/djh-dzxw/TIPS_master](https://github.com/djh-dzxw/TIPS_master) (dataset and code) |
| **Weights** | — |
| **License** | — |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Overall survival, internal 5-fold | C-index | 0.7178 (MedSAM2) / 0.7060 (DSDA-MT) | Best trimodal baselines HSFSurv 0.6930, SlotSPE 0.6845 |
| Overall survival, external test | C-index | 0.6891 (95% CI 0.584–0.797) | MedSAM2 segmentation; LD-CVAE 0.6676. DSDA-MT variant 0.6711 vs. SlotSPE 0.6449 |
| Portal pressure gradient regression | MAE / RMSE | 2.766 / 3.541 internal; 2.985 / 3.859 external | MedSAM2 segmentation |
| OHE-free survival | C-index | 0.6802 internal / 0.6686 external | Ablation baseline 0.6332 |
| Portal-vein segmentation | Dice | 91.32% (MedSAM2, box prompts) / 79.53% (DSDA-MT) | Next-best semi-supervised DDFP 78.54%; supervised-only 71.41% |

</details>

<a id="model-virtues-m2-202611"></a>
<details>
<summary><b>VirTues-M2</b> — A multimodal foundation model for tissue proteomics and morphology in cancer <i>(arXiv 202611)</i></summary>

**[A multimodal foundation model for tissue proteomics and morphology in cancer](https://arxiv.org/abs/2611.31451)**

*arXiv* · 202611 · Benedikt von Querfurth & Charlotte Bunne · [arXiv:2611.31451](https://arxiv.org/abs/2611.31451)

| | |
| --- | --- |
| **Parameters** | ~322M (321,585,408 in the released ViT-L backbone weights per Hugging Face; the paper gives no total) |
| **Backbone** | Single-encoder, early-fusion vision transformer initialized from Hibou-L (an H&E foundation model); modality-specific patch tokenizers, with marker identity injected via ESM-2 protein sequence embeddings; a CellViT/InstanSeg-style decoder for segmentation |
| **Pre-training** | self-supervised, multimodal iBOT + DINO<br>Two-scale DINOv2-style pretraining: patch-level multimodal iBOT (masked-patch prediction) and crop-level multimodal DINO (self-distillation across views and modalities), plus a KDE objective on global embeddings and modality dropout for robustness to missing modalities. Global batch size 1,664 on 64 GH200 GPUs. |
| **Training data** | Open multiplex spatial proteomics collection with partially paired H&E images, including a newly collected University Hospital Zurich cohort; 13+ primary cancer types<br>**5,849** patients · **37** cohorts · **17,275** multiplex tissues · **2,948** paired H&E samples · **~933K** multiplex crops · **~212K** H&E crops (+3M unpaired H&E crops) |
| **Downstream tasks** | tissue phenotyping, panoptic cell segmentation, virtual staining, biomarker discovery, adaptive marker panel selection<br>Also survival stratification in NSCLC (1,053-patient discovery cohort with a 316-patient held-out test, external cohort n=39) and RL-based minimal marker-set design. |
| **Modalities** | H&E histopathology, multiplex spatial proteomics (PhenoCycler, Orion, IMC, MIBI; 314 markers), protein sequence (marker identity) |
| **Code** | [github.com/bunnelab/virtues-m2](https://github.com/bunnelab/virtues-m2) |
| **Weights** | [huggingface.co/bunnelab/virtues-m2](https://huggingface.co/bunnelab/virtues-m2) (v2 branch: backbone, multimodal segmentation and virtual-staining heads) |
| **License** | MIT (code) / CC-BY-NC-4.0 (weights) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| NSCLC overall survival, held-out test (n=316), multiplex + H&E | C-index / HR (tertiles) | 0.646 / 3.09 | p=5.1e-10; multiplex-only 0.634 / 2.55, H&E-only 0.642 / 2.96; baselines: demographic 0.577, diagnostic 0.605, immune ratio 0.570 |
| NSCLC overall survival, external cohort (n=39, median split) | HR / C-index | 3.02 / 0.645 (multiplex) | p=0.029; multimodal 2.87 / 0.636 (p=0.039); original T-cell and immune ratios not significant (p=0.91 / 0.42) |
| CRC tissue classification (H&E) | macro-F1 | 0.79 | vs. 0.75 for UNI2-H; ranked first across 9 H&E benchmarks |
| NSCLC grading | — | multimodal beats H&E-only, multiplex-only and late fusion | p=3.4e-4, 5.0e-4 and 0.027 |
| Panoptic cell segmentation | F1 at IoU 0.5 | 0.650 | multimodal input |

</details>

<a id="model-stat-202611"></a>
<details>
<summary><b>STAT</b> — Clinical Reports Are Not Image Captions <i>(arXiv 202611)</i></summary>

**[Clinical Reports Are Not Image Captions](https://arxiv.org/abs/2611.36039)**

*arXiv* · 202611 · Ömer Faruk Durugöl & Bernhard Kainz · [arXiv:2611.36039](https://arxiv.org/abs/2611.36039)

| | |
| --- | --- |
| **Parameters** | 0.65M trained; frozen encoders: 0.14B image encoder (FlexiCT-2D) and Qwen3-Embedding-8B text encoder |
| **Backbone** | Frozen FlexiCT-2D (DINOv3-style ViT, axial slices, 16-pixel patches) and frozen Qwen3-Embedding-8B, joined by linear projections with LayerNorm (d=128) and log-sum-exp pooling over patch tokens; an open-weight LLM (Qwen3-30B-A3B) compiles report sentences into typed findings |
| **Pre-training** | frozen encoders, supervised linear head on report-derived weak labels<br>Each finding is supervised with its status (present, absent, uncertain) and stated location against the scan's patch tokens using a weighted sigmoid loss; only the linear head is trained. The image encoder was further trained on 266,227 report-free CT volumes from 56 public datasets. |
| **Training data** | CT-RATE (chest) and Merlin (abdominal)<br>**45,850** chest CT volumes (23,469 scans) · **15,309** abdominal CT studies · **14,630** compiled finding concepts |
| **Downstream tasks** | zero-shot finding classification, localization<br>Zero-shot classification on CT-RATE (18 findings), external RAD-ChestCT (16 findings) and Merlin (30 findings); localization from query maps scored against radiologist masks. |
| **Modalities** | 3D CT + radiology report text |
| **Code** | — (the paper states code and model will be released) |
| **Weights** | — |
| **License** | — |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| CT-RATE (in-domain chest CT, zero-shot) | macro AUROC | 87.7 |  |
| RAD-ChestCT (external chest CT, zero-shot) | macro AUROC | 82.8 | 3.9 points above the best prior zero-shot model |
| Merlin (abdominal CT, zero-shot) | macro AUROC | 92.3 |  |

</details>

<a id="model-sage-med-202611"></a>
<details>
<summary><b>Sage-Med</b> — Sage-Med: Scaling Medical Multimodal Intelligence <i>(arXiv 202611)</i></summary>

**[Sage-Med: Scaling Medical Multimodal Intelligence](https://arxiv.org/abs/2611.34575)**

*arXiv* · 202611 · Ming Hu & Yirong Chen (Sage-Med Team) · [arXiv:2611.34575](https://arxiv.org/abs/2611.34575)

| | |
| --- | --- |
| **Parameters** | 35B total, 3B activated (Sage-Med-Preview) |
| **Backbone** | Initialized from Intern-S2-Preview, a 35B scientific multimodal foundation model |
| **Pre-training** | continual pretraining, mid-training, staged SFT, adaptive RL<br>Continual pretraining on 83.8M records and task-oriented mid-training on 28.1M records, followed by three-stage progressive supervised fine-tuning and adaptive reinforcement learning with policy-conditioned difficulty sampling and reference replay. |
| **Training data** | Curated from a 322.7M-record candidate pool (200+ public datasets, 120M+ literature records from 25M documents, 100+ private resources)<br>**~93.8M** pretraining records · **~69.6M** SFT records · **~0.3M** RL records |
| **Downstream tasks** | medical VQA, report generation, visual grounding, clinical reasoning<br>Evaluated on 238 clinical tasks from 61 public and 13 private multi-center benchmarks against 77 models. |
| **Modalities** | medical images (single-image, multi-image and multi-frame inputs) + text |
| **Code** | [github.com/Sage-Med/Sage-Med-Preview](https://github.com/Sage-Med/Sage-Med-Preview) (serving instructions only; no training code) · [project page](https://sage-med-preview.github.io/) |
| **Weights** | [huggingface.co/internlm/Sage-Med-Preview](https://huggingface.co/internlm/Sage-Med-Preview) |
| **License** | Apache-2.0 (repository); weights license not specified |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| 31 public multimodal medical benchmarks | average score | 58.26% | vs. 50.99% for Hulu-Med-235B-A22B and 52.24% for Intern-S2-Preview |
| Private multi-center benchmarks | average score | 57.72% | vs. 51.24% for GPT-6.2-Sol |
| CheXpert Plus report generation | RaTEScore | 53.20% | best of 13 models; 53.10% for Intern-S2-Preview |
| MIMIC-CXR report generation | RaTEScore / ROUGE-L | 54.63% / 33.37% | RaTEScore beats 11 of 12 comparators; ROUGE-L vs. 31.90% for Intern-S2-Preview |
| 8 specialized-modality localization tasks | mean mIoU | 36.45% | vs. 25.63% for Intern-S2-Preview and 20.28% for ClinFusion-32B |

</details>

<a id="model-bioloom-202611"></a>
<details>
<summary><b>BioLoom</b> — Scaling Biomedical Vision-Language Models by Learning from the Structure of Scientific Articles <i>(arXiv 202611)</i></summary>

**[BioLoom: Scaling Biomedical Vision-Language Models by Learning from the Structure of Scientific Articles](https://arxiv.org/abs/2611.33151)**

*arXiv* · 202611 · Yuwei Yang & Serena Yeung-Levy · [arXiv:2611.33151](https://arxiv.org/abs/2611.33151)

| | |
| --- | --- |
| **Parameters** | 454M |
| **Backbone** | CLIP-style dual encoder: ViT-L/14 vision encoder (224x224; random init or DFN-2B init) and BioClinical ModernBERT text encoder (max 512 tokens), trained jointly |
| **Pre-training** | contrastive image-text, structure-aware relation loss<br>InfoNCE-style loss on exact image-text pairs with same-figure and same-article pairs removed from negatives, plus a relation loss that treats same-figure pairs as semi-positives and upweights same-content-type cross-article hard negatives. 10 epochs, global batch size 1,536. |
| **Training data** | Loom52M, built from BIOMEDICA figure records; panel boxes and descriptions generated with Gemini 3.5 Flash-Lite<br>**52.4M** image-text pairs · **13.1M** whole-figure · **39.3M** panel |
| **Downstream tasks** | zero-shot classification, image-text retrieval, linear probing<br>Zero-shot classification on 67 tasks from 43 datasets across 10 domains; retrieval on BioLoomBench and BioMedFlickr; linear probing on 12 MedMNIST 2D datasets. |
| **Modalities** | biomedical figure images (radiology, histopathology, microscopy, dermatology, ophthalmology, charts) + captions/text |
| **Code** | [github.com/yuweiyang-anu/BioLoom](https://github.com/yuweiyang-anu/BioLoom) · [project page](https://bioloom-clip.github.io/) |
| **Weights** | [huggingface.co/ChartFoundation/BioLoom-models](https://huggingface.co/ChartFoundation/BioLoom-models) (DFN-2B default, Scratch, initialization variants and ViT-S/B/H sizes) |
| **License** | MIT (code); weights license not specified |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| 67 zero-shot tasks (43 datasets, 10 domains) | domain-balanced mean accuracy | 56.82% | BioLoom (DFN-2B); vs. 48.77% for MedPMC-CLIP |
| BioLoomBench (concise captions) | bidirectional mean Recall@1 | 63.20% | vs. 46.37% for the strongest baseline |
| BioMedFlickr | bidirectional mean Recall@1 | 10.59% | I2T 9.73% / T2I 11.45%; vs. 7.55% for the strongest baseline |
| 12 MedMNIST 2D datasets (linear probing) | accuracy / macro-F1 | 84.45% / 72.20% | BioLoom (Scratch); on par with ImageNet-21k ViT-L/16 (84.42% / 72.36%) |

</details>

<a id="model-diinn-202611"></a>
<details>
<summary><b>DIINN</b> — Multimodal CT-pathology imaging deep learning model for risk stratification in resected stage I lung adenocarcinoma <i>(npj Digit. Med. 202611)</i></summary>

**[Multimodal CT-pathology imaging deep learning model for risk stratification in resected stage I lung adenocarcinoma](https://doi.org/10.1038/s41746-026-03467-8)**

*npj Digital Medicine* · 202611 (published 2026-11-23) · Jialiang Wen & Chang Chen · [doi:10.1038/s41746-026-03467-8](https://doi.org/10.1038/s41746-026-03467-8)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Dual-information instance neural network (DIINN): WSI branch uses CLAM tissue segmentation, 256x256 tiles encoded by a pretrained ResNet50 (1,024-d) and a kNN (k=8) tile graph processed by three graph attention (GAT) layers, with multiple-instance aggregation over all WSIs of a patient; CT branch uses a Vision Transformer on 150x150 lesion ROIs (16x16 patches, 768-d embeddings); features are fused by concatenation (late fusion) |
| **Pre-training** | end-to-end supervised, no separate pretraining<br>The two branches are trained jointly with a discrete-time survival loss (weighted negative log-likelihood plus uncensored-event loss), Adam, learning rate 2e-4, 100 epochs, no augmentation or early stopping. The ResNet50 tile encoder is pretrained; a frozen UNI encoder was compared in ablation. |
| **Training data** | Retrospective multicenter cohort of completely resected stage I lung adenocarcinoma (five hospitals)<br>**1,078** patients · **512** training (512 CT, 1,104 WSI) · **402** validation set 1 (678 WSI) · **164** validation set 2 (245 WSI, four other centers) |
| **Downstream tasks** | disease-free survival prediction, risk stratification, adjuvant chemotherapy benefit exploration, interpretability<br>Three-tier risk groups, an exploratory scoring system with clinicopathological factors, attention and Grad-CAM visualization with CellViT cell typing, and RNA-seq analysis (129 tumors) of high-risk tumors. |
| **Modalities** | preoperative thin-slice CT + postoperative H&E whole-slide images |
| **Code** | [github.com/Kim12312/WSI_CT-based_AI_Evaluation](https://github.com/Kim12312/WSI_CT-based_AI_Evaluation) (visualisation scripts and data only; no training or model code) |
| **Weights** | — (not released; data available from the corresponding author on request) |
| **License** | Apache-2.0 (code; commercial use requires permission from the corresponding author) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Validation set 1 / 2 (DFS) | C-index | 0.70 / 0.73 | CT-only 0.62 / 0.63; WSI-only 0.60 / 0.60 |
| Validation set 1 / 2 (DFS) | 5-year AUC | 0.73 / 0.71 | CT-only 0.62 / 0.65; WSI-only 0.62 / 0.59 |
| Validation set 1 / 2, combined with clinicopathological model | C-index | 0.82 / 0.84 | Exploratory; lacks independent external validation |
| Leave-one-center-out | C-index | 0.72-0.75 | Single external centers range 0.68-0.82 |

</details>

<a id="model-asthma-moe-202611"></a>
<details>
<summary><b>Multimodal MoE Asthma Biomarker</b> — Multimodal digital biomarker for asthma: complementary roles of vocal, clinical and demographic factors <i>(npj Digit. Med. 202611)</i></summary>

**[Multimodal digital biomarker for asthma: complementary roles of vocal, clinical and demographic factors](https://doi.org/10.1038/s41746-026-03465-w)**

*npj Digital Medicine* · 202611 (published 2026-11-22) · Vladimir Despotovic & Guy Fagherazzi · [doi:10.1038/s41746-026-03465-w](https://doi.org/10.1038/s41746-026-03465-w)

| | |
| --- | --- |
| **Parameters** | 362,679 trainable (both audio encoders are frozen) |
| **Backbone** | Mixture-of-Experts over frozen audio embeddings: BYOL-A (2048-d) for sustained vowel phonation and Whisper Large V3 encoder (1280-d, mean-pooled) for reading passage, plus structured clinical/demographic features; linear projections to 64/64/32 dimensions, ten experts (4 vowel, 4 reading, 2 clinical) and hierarchical gating at expert and modality-group level |
| **Pre-training** | frozen encoders, supervised mixture-of-experts<br>No new pre-training: audio embeddings are extracted once from pretrained encoders and cached; only the projection layers, experts and gating networks are trained with binary cross-entropy (Adam, lr 1e-4, batch size 64, 30 epochs, temperature-annealed softmax gating). |
| **Training data** | Colive Voice study, matched case-control cohort (sex, age, language)<br>**1,218** participants · **609** self-reported asthma · **609** healthy controls · English **742** / French **476** |
| **Downstream tasks** | self-reported asthma identification<br>Repeated 10x10 stratified cross-validation; modality ablations, gating-weight analysis against symptom burden, subgroup and cross-lingual transfer evaluation. |
| **Modalities** | voice recordings (sustained vowel phonation, reading passage) + clinical and demographic variables (age, sex, language, BMI, smoking, alcohol, stress, antihistamine use, respiratory quality of life, fatigue) |
| **Code** | [git.lih.lu/vdespotovic/moe_asthma](https://git.lih.lu/vdespotovic/moe_asthma) (public; training code and cached audio embeddings) |
| **Weights** | — (not released; only cached embeddings are shared) |
| **License** | — (no license stated in the repository) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Colive Voice, 10x10 cross-validation | AUROC | 0.83 | 95% CI 0.81-0.84; clinical-only 0.75, vowel-only 0.69, reading-only 0.64 |
| Colive Voice, 10x10 cross-validation | Brier score | 0.18 | 95% CI 0.17-0.19 |
| Colive Voice, 10x10 cross-validation | sensitivity / specificity | 0.70 / 0.75 | XGBoost baseline reaches AUROC 0.81 with sensitivity 0.65 |
| Cross-lingual transfer | AUROC | 0.79 / 0.80 | French to English / English to French |

</details>

<a id="model-threads-202611"></a>
<details>
<summary><b>THREADS</b> — A multimodal foundation model for molecular and morphologic data in oncology <i>(Nat. Cancer 202611)</i></summary>

**[A multimodal foundation model for molecular and morphologic data in oncology](https://doi.org/10.1038/s43018-026-01252-w)**

*Nature Cancer* · 202611 (published 2026-11-20) · Anurag Vaidya & Faisal Mahmood · [doi:10.1038/s43018-026-01252-w](https://doi.org/10.1038/s43018-026-01252-w)

| | |
| --- | --- |
| **Parameters** | 11.3M slide encoder (two attention heads); the CONCHv1.5 ViT-L patch encoder is frozen |
| **Backbone** | Frozen CONCHv1.5 ViT-L patch encoder (512x512 patches at x20) feeding a multi-head gated attention-based MIL slide encoder (1,024-d slide embedding); during pretraining, an scGPT transformer (12 layers, initialized from a pan-cancer checkpoint on 5.7M cells) encodes bulk RNA expression and a four-layer MLP encodes SNV, indel and CNV profiles |
| **Pre-training** | multimodal contrastive, slide–molecular InfoNCE<br>CLIP-style cross-modal contrastive learning aligns each slide embedding with the embedding of its paired RNA or DNA profile from an adjacent tissue section; the RNA encoder is fully fine-tuned. Four A100 GPUs, batch size 300 per GPU, up to 101 epochs, AdamW with cosine decay from 1e-5, 512 sampled patches per slide, checkpoint selection by embedding rank (RankMe) instead of downstream performance. |
| **Training data** | MBTG-47K: paired H&E WSIs and molecular profiles from MGH (6,899, RNA), DFCI/BWH (20,556, targeted DNA), TCGA (10,209, RNA) and GTEx (9,507, RNA)<br>**47,171** WSIs · **39** organs · **26,615** with RNA · **20,556** with DNA · **125M** patches · **40.7 TB** |
| **Downstream tasks** | subtyping and grading, TME characterization, mutation prediction, IHC status prediction, survival prediction, treatment response<br>107 tasks from 35 cohorts by linear probing and fine-tuning; cross-cohort transfer, few-shot learning, case retrieval, and molecular prompting (zero-shot classification against RNA-derived class prototypes). |
| **Modalities** | H&E whole-slide images, bulk RNA expression, targeted DNA sequencing (SNVs, indels, CNVs) |
| **Code** | [github.com/mahmoodlab/threadsmodel](https://github.com/mahmoodlab/threadsmodel) · benchmark: [github.com/mahmoodlab/patho-bench](https://github.com/mahmoodlab/patho-bench) |
| **Weights** | [huggingface.co/MahmoodLab/threads](https://huggingface.co/MahmoodLab/threads) |
| **License** | — |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| 107-task benchmark, linear probing | mean performance | 0.705 | PRISM 0.642, GigaPath 0.629, CHIEF 0.649; best on 75 of 107 tasks |
| Task families, linear probing (subtyping/TME, mutation, IHC, prognosis) | mean performance | 0.654 / 0.762 / 0.804 / 0.627 | Gains of 4.1–6.6 points over the second-best model in every family |
| 107-task benchmark, fine-tuning | mean performance | 0.697 | GigaPath 0.631, CHIEF 0.512, ABMIL from scratch 0.659 |
| Breast (IDC vs. ILC) / lung (LUAD vs. LUSC) subtyping, frozen embeddings + linear head | AUC | 0.983 / 0.982 | Comparable to supervised ABMIL (0.983 / 0.980) |
| External transfer: lung subtype, breast subtype, ER, PR | AUC | 0.984 / 0.965 / 0.885 / 0.794 | Trained on TCGA, tested on MGB or BCNB; best in 8 of 9 transfer tasks |
| Treatment response: temozolomide (GBM) / bevacizumab (ovarian) | AUC | 0.741 / 0.863 | Best baseline 0.642 / 0.620 |
| IDH mutation by molecular prompting (TCGA to EBRAINS) | AUC | 0.960 | Linear probing 0.961; PRISM text prompting 0.855 |
| Rare brain tumour retrieval (EBRAINS, 30 classes) | mAP@1 | 0.706 | PRISM 0.648, GigaPath 0.607, CHIEF 0.502 |

</details>

<a id="model-myoecg-202611"></a>
<details>
<summary><b>MyoECG</b> — Cardiac MRI-informed electrocardiography enables biologically grounded cardiomyopathy detection <i>(arXiv 202611)</i></summary>

**[Cardiac MRI-informed electrocardiography enables biologically grounded cardiomyopathy detection](https://arxiv.org/abs/2611.23925)**

*arXiv* · 202611 · Zhengyao Ding & Zhengxing Huang (Zhejiang University) · [arXiv:2611.23925](https://arxiv.org/abs/2611.23925)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | ST-MEM transformer ECG encoder (12-lead, 10 s at 250 Hz) aligned to a frozen CMR teacher built on a masked self-supervised long-axis four-chamber cine-CMR encoder with a semantic MLP and phenotype head; the CMR branch is discarded after pretraining, so inference needs ECG only |
| **Pre-training** | cross-modal teacher-student alignment, CMR-phenotype guided<br>Three steps: (1) train a CMR semantic teacher to predict 27 quantitative CMR phenotypes; (2) align the ECG encoder to the frozen teacher on UK Biobank with cosine semantic distillation, ECG-to-phenotype SmoothL1 regression and a phenotype-guided relational KL loss (weights 1.0 / 1.0 / 0.5); (3) adapt on Fuwai Central China Cardiovascular Hospital (FCCCH) pairs with semantic distillation only. The aligned ECG encoder is then fine-tuned end-to-end on FCCCH for binary cardiomyopathy detection and DCM/HCM/RCM classification. |
| **Training data** | Paired ECG-CMR examinations from UK Biobank and FCCCH for pretraining; FCCCH ECGs with cardiomyopathy labels for fine-tuning; evaluated on 1,801,712 ECGs from seven sources<br>**45,241** paired ECG-CMR (UKB 41,128 + FCCCH 4,113) · **1,444** cardiomyopathy / **2,669** non-cardiomyopathy FCCCH patients |
| **Downstream tasks** | cardiomyopathy detection, DCM/HCM/RCM subtype classification, clinician-assistance reader study<br>External validation on HEEDB, MIMIC-IV-ECG, SRRSH, FAHZU and SAHZU against five pretrained ECG models (ECGFounder, ECGFM-KED, ST-MEM, FG-CLEP, MERL); six-cardiologist reader study on 403 ECGs; GWAS, genetic correlation, Mendelian randomization, proteomic and phenome-wide analyses of the model score in UK Biobank. |
| **Modalities** | 12-lead ECG (training and inference) + long-axis four-chamber cine cardiac MRI (pretraining only) |
| **Code** | [github.com/Yukui-1999/MyoECG](https://github.com/Yukui-1999/MyoECG) |
| **Weights** | [huggingface.co/Yukui1999/MyoECG](https://huggingface.co/Yukui1999/MyoECG) (fine-tuned detection model, aligned ECG encoder and CMR teacher checkpoints) |
| **License** | MIT |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| FCCCH internal test (n=823) | AUROC | 0.800 | 95% CI 0.766-0.830; the five ECG baselines reach 0.728-0.779 |
| External cardiomyopathy detection (SRRSH, FAHZU, SAHZU, HEEDB, MIMIC) | AUROC | 0.811 / 0.974 / 0.958 / 0.819 / 0.836 | Best among all compared models in every dataset; FAHZU and SAHZU are case-control sets with relatively healthy controls. UKB (0.2% prevalence, used in pretraining): 0.808. |
| FCCCH internal subtype classification | macro AUROC | 0.941 | DCM 0.949, HCM 0.959, RCM 0.914; external macro AUROC 0.759-0.912 |
| Six-cardiologist reader study (FCCCH-RS, 403 ECGs) | sensitivity / specificity change | +0.109 / +0.056 | With MyoECG assistance; sensitivity 0.569 to 0.678 |
| UK Biobank genetic analysis (n=41,128) | genetic correlation with cardiomyopathy | 0.409 | DCM 0.371; four genome-wide significant loci; 69 associated plasma proteins. Fell to 0.131 (not significant) after adjusting for 27 CMR traits. |

</details>

<a id="model-dp-vib-202610"></a>
<details>
<summary><b>DP-VIB</b> — Learning discriminative prototypes via Variational Information Bottleneck for multimodal cancer survival prediction <i>(Med. Image Anal. 202610)</i></summary>

**[Learning discriminative prototypes via Variational Information Bottleneck for multimodal cancer survival prediction](https://doi.org/10.1016/j.media.2026.104361)**

*Medical Image Analysis* · 202610 (published 2026-10-26) · Zhiyong Tan & Chunhou Zheng · [doi:10.1016/j.media.2026.104361](https://doi.org/10.1016/j.media.2026.104361)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Frozen UNI patch encoder over 20× non-overlapping tiles (CLAM tissue segmentation); attention-based MIL pooling feeding a Gaussian latent encoder (variational information bottleneck); a GMM-based probabilistic prototype module (K=16, EM soft assignment); pathway tokens from a learnable non-linear projection of 50 MSigDB Hallmark gene sets (4,241 genes); a 9-layer tri-branch transformer histology–genomics encoder with learnable fusion tokens; a joint-attention cross-modal fusion module over prototype and pathway tokens; a linear Cox risk head. |
| **Pre-training** | VIB-derived prototype priors, Cox + contrastive fusion<br>Stage I trains a survival-supervised variational information bottleneck (NLL survival loss plus β·KL to a standard normal prior, β = 1e-4), then fits a K-component GMM to the training-set posterior means; these global context priors initialize the patch-level prototype GMM in place of the usual K-means. Stage II refines the prototypes and trains multimodal fusion with Cox negative partial log-likelihood plus a symmetric InfoNCE loss (learnable temperature) aligning each patient's pooled histology and genomic vectors. UNI is used as a pretrained feature extractor, with no further large-scale pretraining. AdamW with cosine decay, lr 1e-4, weight decay 1e-5, 50 epochs, batch 64. |
| **Training data** | Five TCGA cohorts with site-stratified 5-fold cross-validation: BLCA (359), BRCA (868), LUAD (412), STAD (318), KIRC (340); RNA-seq from UCSC Xena (log RPM); auxiliary NSCLC subtyping trained on TCGA-NSCLC and tested zero-shot on CPTAC-NSCLC<br>**2,297** patients · **5** TCGA cohorts · **50** Hallmark pathways |
| **Downstream tasks** | survival prediction, risk stratification, subtype classification<br>Survival risk prediction across five cancer types, Kaplan–Meier risk stratification with log-rank tests, NSCLC subtype classification with external CPTAC validation, and interpretability analyses (prototype–pathway association, integrated gradients, pathway ablation). |
| **Modalities** | H&E whole-slide images, bulk RNA-seq gene expression (Hallmark pathway tokens) |
| **Code** | Not found; no repository or weights link in the paper |
| **License** | — |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Survival, 5 TCGA cohorts (mean) | C-index | 0.697 | MMP 0.675, HDMoE 0.653 |
| Per cohort: BLCA / STAD / LUAD / BRCA / KIRC | C-index | 0.668 / 0.644 / 0.654 / 0.764 / 0.756 |  |
| 10 matched seeds, overall | C-index | 0.683 ± 0.010 | MMP 0.662 ± 0.007; paired Wilcoxon p = 0.00195 |
| Prototype initialization ablation | mean C-index | 0.697 (VIB) / 0.646 (K-means) / 0.643 (random) |  |
| NSCLC subtyping, TCGA / external CPTAC zero-shot | balanced accuracy | 0.956 / 0.942 | Best baselines MMP 0.945 / SurvPath 0.937 |
| Histology-only variant DP-VIB (P) | mean C-index | 0.643 | PANTHER 0.636 |

</details>

<a id="model-medvtok-202610"></a>
<details>
<summary><b>MedVTok</b> — A General-Purpose Medical Visual Tokenizer <i>(arXiv 202610)</i></summary>

**[MedVTok: A General-Purpose Medical Visual Tokenizer](https://arxiv.org/abs/2610.35842)**

*arXiv* · 202610 · Chenglong Ma & [Hongming Shan](https://scholar.google.com/citations?user=RYfSzKwAAAAJ)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Reported as a CLIP-style vision encoder with mean pooling (a "medvtok-clip-meanpool" variant is referenced in the released usage code), producing a 1152-dimensional global feature, 256 spatial patch tokens, and a 48-dimensional continuous latent per input; architecture detail beyond this is not independently confirmed. |
| **Pre-training** | Two components reported: "slice differential regularization," which enforces inter-slice anatomical coherence between 2D and 3D representations, and "multi-expert representation alignment," which aligns the tokenizer's representations against several existing medical expert encoders to inject clinical semantics while preserving modality-specific detail. Exact loss formulations are not independently confirmed from accessible sources. |
| **Training data** | Reported as 28 million images and 70,000+ volumes spanning 9 medical imaging modalities; specific dataset names are not disclosed in accessible sources. |
| **Downstream tasks** | Classification, retrieval, segmentation, synthesis, visual question answering, and report generation. |
| **Modalities** | 2D images and 3D volumes unified across 9 distinct medical imaging modalities into one shared tokenizer/latent space (note: this spans multiple imaging modalities rather than fusing imaging with a non-imaging modality such as text or omics). |
| **Code** | [github.com/Masaaki-75/medvtok](https://github.com/Masaaki-75/medvtok) |
| **Weights** | Hugging Face, massaki75/medvtok (MIT license) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| 24 benchmarks across classification, retrieval, segmentation, synthesis, VQA, report generation | state of the art | Claimed across all 24 | specific metric values not independently confirmed from accessible sources |

Note: this is an unreviewed preprint (reported as accepted at NeurIPS 2026 per the Hugging Face model card, not independently confirmed via an official listing). The senior author has an established Nature-portfolio record (Nature Machine Intelligence, 2019; Nature Communications, 2021), clearing this file's preprint track-record bar.

</details>

<a id="model-echochat-202610"></a>
<details>
<summary><b>EchoChat</b> — Multimodal Generative AI Assists Comprehensive Echocardiographic Interpretation <i>(arXiv 202610)</i></summary>

**[Multimodal Generative AI Assists Comprehensive Echocardiographic Interpretation](https://arxiv.org/abs/2610.32880)**

*arXiv* · 202610 · Yi Qin & Xiaomeng Li

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Not disclosed in accessible sources |
| **Pre-training** | Instruction tuning on echocardiography-instruction pairs, incorporating a chain-of-thought reasoning mechanism that grounds generated conclusions in visual evidence; further training stages are not disclosed in accessible sources. |
| **Training data** | Echocardiography-instruction pairs derived from 46,358 examinations; external evaluation conducted across six international medical centers. |
| **Downstream tasks** | Comprehensive echocardiographic interpretation across 33 cardiac conditions/findings (15 newly added), condition recognition, quantification, and co-generated echo reports. |
| **Modalities** | echocardiography video/imaging, text (reports/instructions) |
| **Code** | Not found; appears unreleased at the time of this preprint |
| **License** | CC-BY-NC-SA-4.0 |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| 15 newly-added conditions, external evaluation | average F1 | 73.7% |  |
| Shared recognition tasks vs. existing best foundation models | average recall | +13.54% |  |
| Shared quantification tasks | average R² | +0.275 |  |
| Reader study, with vs. without EchoChat co-generation | F1 | 72.78% → 82.75% |  |

Note: this is an unreviewed preprint. The corresponding author is reported to have at least one Nature Communications paper (per institutional bio, not independently verified against a Scholar profile), a track record roughly comparable to other preprint authors already included in this file.

</details>

<a id="model-medgemma-202610"></a>
<details>
<summary><b>MedGemma</b> — An open vision-language model for diverse medical applications <i>(Nat. Med. 202610)</i></summary>

**[An open vision-language model for diverse medical applications](https://www.nature.com/articles/s41591-026-04626-w)**

*Nature Medicine* · 202610 · Andrew Sellergren & Lin Yang (Google) · [doi:10.1038/s41591-026-04626-w](https://doi.org/10.1038/s41591-026-04626-w)

| | |
| --- | --- |
| **Parameters** | MedSigLIP vision encoder ~400M; MedGemma 4B variant 4B; MedGemma 27B / 27B-Text variants 27B |
| **Backbone** | A Gemma 3 decoder-only language model (4B and 27B variants) paired with MedSigLIP, a SigLIP-derived vision encoder adapted for medical images |
| **Pre-training** | Continued pretraining of the base Gemma 3 model, mixing the original general-purpose Gemma 3/SigLIP data replay with newly introduced medical image-text paired data, followed by post-training stages (supervised fine-tuning, and reinforcement learning for some evaluation tasks) on domain-specific medical tasks. |
| **Training data** | A mixture of public datasets (including MIMIC-CXR, EyePACS, and the SCIN dermatology dataset) and private de-identified datasets (EHR-derived QA, dermatology and pathology multiple-choice QA sets, CT and MRI QA sets, internal histopathology and dermatology collections); exact patient/sample counts are not disclosed. |
| **Downstream tasks** | Medical image classification, medical visual question answering, open-ended clinical reasoning, chest X-ray report generation, agentic clinical reasoning, anatomical localization. |
| **Modalities** | chest X-ray, dermatology images, histopathology/digital pathology images, ophthalmology/retinal images, CT, MRI, ultrasound, medical text (clinical notes, EHR-derived QA) |
| **Code** | [github.com/google-health/medgemma](https://github.com/google-health/medgemma) |
| **Weights** | Hugging Face, google/medgemma-4b-it and sibling 27B / 27B-Text / MedSigLIP checkpoints |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Medical image QA / CXR finding classification, vs. base Gemma 3 4B | relative improvement | +2.6–10% / +15.5–18.1% |  |
| MIMIC-CXR report generation | RadGraph F1 | 30.3 | reported as state-of-the-art for this metric/dataset |
| AgentClinic-MedQA / AgentClinic-MIMIC-IV, MedGemma 27B | agentic reasoning accuracy | Exceeded human-physician performance | +10.8% vs. base model |

</details>

<a id="model-evlf-fm-202610"></a>
<details>
<summary><b>EVLF-FM</b> — Explainable Vision Language Foundation Model for Medicine <i>(Nat. Med. 202610)</i></summary>

**[EVLF-FM: Explainable Vision Language Foundation Model for Medicine](https://www.nature.com/articles/s41591-026-04655-5)**

*Nature Medicine* · 202610 · Yang Bai & Daniel Shu Wei Ting · [doi:10.1038/s41591-026-04655-5](https://doi.org/10.1038/s41591-026-04655-5)

| | |
| --- | --- |
| **Parameters** | ~9B, built on an InternVL3-8B backbone |
| **Backbone** | InternVL3-8B vision-language foundation model, adapted for medical images and text |
| **Pre-training** | A hybrid strategy combining supervised fine-tuning with a reinforcement fine-tuning stage (reported as using Group Relative Policy Optimization); exact stage-by-stage objectives and reward design are not disclosed in accessible sources. |
| **Training data** | Over 1.3 million samples aggregated from 23 global public datasets for development/testing; external validation used 8,884 independent samples from 10 additional datasets |
| **Downstream tasks** | Multi-disease diagnosis/classification, visual question answering, pixel-level visual grounding, clinical reasoning. |
| **Modalities** | medical images across 11 imaging modalities spanning 6 specialties (dermatology, hepatology, ophthalmology, pathology, pulmonology, radiology), clinical text |
| **Code** | [github.com/baiyang4/EVLF](https://github.com/baiyang4/EVLF) |
| **Weights** | Hugging Face, yangbai123/EVLF-FM |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Internal diagnosis | average accuracy / F1-score | 0.858 / 0.797 | reported higher than compared generalist/specialist models |
| Visual grounding, 9 modalities | mean IoU / Acc@0.5 | 0.743 / 0.837 |  |
| External validation | — | Strong zero-/few-shot performance reported | specific numbers not disclosed in accessible sources |

</details>

<a id="model-b-rad-202610"></a>
<details>
<summary><b>B-RAD</b> — Interpretable multimodal retrieval augmented diagnosis for breast ultrasound with multinational clinical validation and reader study <i>(npj Digit. Med. 202610)</i></summary>

**[Interpretable multimodal retrieval augmented diagnosis for breast ultrasound with multinational clinical validation and reader study](https://www.nature.com/articles/s41746-026-03272-3)**

*npj Digital Medicine* · 202610 · Han Jang & Soochahn Lee, Kyu Sung Choi · [doi:10.1038/s41746-026-03272-3](https://doi.org/10.1038/s41746-026-03272-3)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | A retrieval-augmented framework (BI-RADS-aware retrieval-augmented diagnosis, "B-RAD") that pairs an ultrasound image encoder with a cross-modal retrieval module over exemplar image-report pairs, using segmentation-guided attention for BI-RADS classification |
| **Pre-training** | Learns image-report alignment from unpaired data by jointly minimizing cross-modal mismatch and ordinal BI-RADS prediction error, then uses the retrieved exemplars to support few-shot lesion detection at inference. |
| **Training data** | Public breast ultrasound datasets (specific names not disclosed in accessible text); validated across 11 cohorts, 8,311 images, from 7 countries |
| **Downstream tasks** | Biopsy-triage classification; BI-RADS category assessment; lesion localization. |
| **Modalities** | breast ultrasound images, clinical reports (text) |
| **Code** | Not found; no code or weights release confirmed |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Biopsy-triage classification, institutional validation cohort | AUROC | 0.952 | without fine-tuning |
| Four-reader study | diagnostic accuracy and inter-reader agreement | Improved | agreement moved from moderate to substantial |

</details>

<a id="model-nv-reason-ct-202609"></a>
<details>
<summary><b>NV-Reason-CT</b> — 3D Visual Language Model for CT Analysis <i>(arXiv 202609)</i></summary>

**[NV-Reason-CT: 3D Visual Language Model for CT Analysis](https://arxiv.org/abs/2609.27511)**

*arXiv* · 202609 · Andriy Myronenko & Daguang Xu

| | |
| --- | --- |
| **Parameters** | Not disclosed as a single total; the language model is Qwen3.5-4B (~4B parameters), connected to a separate 3D vision encoder and projector whose combined size is not stated |
| **Backbone** | A Primus 3D Vision Transformer encoder (initialized from COLIPRI pretrained weights; 192×192×192 voxel input, 8×8×8 patches, giving a 24×24×24 grid of 13,824 visual tokens with no spatial merging) connected via a learned projector to a Qwen3.5-4B language model, with 3D positional (depth/height/width) encoding preserved through the decoder |
| **Pre-training** | Two-stage training: (1) supervised fine-tuning end-to-end across the vision encoder, projector, and language model, using autoregressive cross-entropy loss on curated instruction data; (2) a reinforcement-learning stage using GRPO (Group Relative Policy Optimization) with region-aware abnormality and report-structure reward signals. |
| **Training data** | About 550,000 multimodal instruction examples drawn from 70,111 unique CT studies: CT-RATE (47,149 chest cases / 20,000 patients), an internal NIH set (15,991 cases), and CancerVerse (22,720 abdominal/pelvic cases) |
| **Downstream tasks** | Abnormality classification across 18 CT-RATE findings; structured radiology report generation; interactive question answering (binary, location, severity); multi-turn reasoning dialogue; refusal/input-validity assessment. |
| **Modalities** | volumetric 3D CT images (chest/abdomen), free-text radiology reports and instructions |
| **Code** | [github.com/NVIDIA-Medtech/NV-Reason-CT](https://github.com/NVIDIA-Medtech/NV-Reason-CT) (OpenMDW-1.1 license, research-only, not a medical device) |
| **Weights** | Hugging Face, nvidia/NV-Reason-CT (per the repository README) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| CT-RATE abnormality classification (18 findings) | Macro-F1 / Macro-AUROC | 0.614 / 0.871 |  |
| CT-RATE report generation | GREEN score | 0.407 |  |
| External validation, Merlin (abdominal) | Macro-F1 | 0.551 |  |
| External validation, RAD-ChestCT | Macro-F1 | 0.598 |  |
| Reader study | interpretation/reporting time | ~50% reduction |  |

</details>

<a id="model-wilson-202609"></a>
<details>
<summary><b>WILSON</b> — a pathology foundation model framework for patient-level analysis and diagnostic text generation <i>(arXiv 202609)</i></summary>

**[WILSON: a pathology foundation model framework for patient-level analysis and diagnostic text generation](https://arxiv.org/abs/2609.25123)**

*arXiv* · 202609 · Saghir Alfasly & Hamid Tizhoosh

| | |
| --- | --- |
| **Parameters** | ~133.7M per one secondary source; not independently confirmed from the primary paper text |
| **Backbone** | Reported as a ConvNeXt-Base visual encoder producing a single composite, multi-magnification representation per whole slide (and per multi-slide patient case), paired with a text side for report alignment — architecture detail not independently confirmed from the primary paper text |
| **Pre-training** | Represents each whole-slide image, and each multi-slide patient case, as one composite multi-magnification image rather than encoding thousands of tiles separately; trained using the corresponding pathology report as supervisory text (vision-language alignment), evaluated zero-shot on internal cohorts, then fine-tuned end-to-end on a smaller labeled cohort for specific subtyping/grading tasks. |
| **Training data** | Approximately 189,000 whole slides from Mayo Clinic, spanning 42 organs and 829 diagnostic entities, with paired pathology reports; a separate fine-tuning cohort of 508 triple-negative breast cancer (TNBC) cases |
| **Downstream tasks** | Zero-shot case-level diagnostic classification; fine-tuned histologic subtyping and stromal tumor-infiltrating-lymphocyte (TIL) grading in TNBC; diagnostic text retrieval; report/caption generation. |
| **Modalities** | histopathology (composite whole-slide images), paired pathology report text |
| **Code** | Not publicly available as of this preprint |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Case-level diagnostic classification (zero-shot) | macro-F1 | 0.52 | vs. 0.38 for a dedicated case-level baseline |
| Efficiency vs. larger slide-level foundation models | compute | 272–2,155x lower | while matching models up to 9.4x larger |
| Diagnostic-text retrieval | recall@1 | 75.6% | vs. 58.1% for the PRISM baseline model |
| TNBC fine-tuning, subtyping / TIL grading | macro-F1 improvement | +0.16 / +0.11 | after fine-tuning on the 508-case TNBC cohort |

Note: this is an unreviewed preprint. Unlike other preprints already in this catalogue, neither author has an identified Nature-portfolio publication (their prior work is concentrated in Medical Image Analysis, IEEE journals, and Mayo Clinic Proceedings Digital Health) — included here at the maintainer's explicit request despite not clearing the track-record bar otherwise applied to preprints in this file.

</details>

<a id="model-ofm-202608"></a>
<details>
<summary><b>oFM</b> — A Multimodal Foundation Model for Longitudinal Patient Representation and Scalable Insight Generation in Oncology <i>(arXiv 202608)</i></summary>

**[A Multimodal Foundation Model for Longitudinal Patient Representation and Scalable Insight Generation in Oncology](https://arxiv.org/pdf/2608.24688v1)**

*arXiv* · 202608 · [Eugene Vorontsov](https://scholar.google.com/citations?user=5o1gS_sAAAAJ) & [Siqi Liu](https://scholar.google.com/citations?user=ADyo_cAAAAAJ) (Tempus AI)

| | |
| --- | --- |
| **Parameters** | 421M trained (episode encoder 358M, trajectory encoder 25.2M, heads/projectors 38.1M) + 5.1B frozen pathology encoder (PRISM2: Virchow2 tile encoder 632M, Perceiver + attention pooler 620M, Phi-3-Mini 3.8B) |
| **Backbone** | Hierarchical multimodal Transformer: (1) an episode encoder — a fine-tuned GatorTron-base-2k clinical BERT (hidden dim 1024, max 2048 tokens) augmented with a Fourier Number Embedding (FoNE) pathway for lab/measurement values; (2) a frozen PRISM2 pathology slide encoder (Virchow2 tiles → Perceiver attention pooler → Phi-3-Mini) producing one 8192-d embedding per biospecimen, linearly projected to 1024-d; (3) a trajectory encoder — a 2-layer Transformer (16 heads, 4096-d feed-forward, rotary day-offset position encoding, modality-tagged tokens, FlashAttention, bidirectional self-attention) whose output CLS token is the patient-state embedding h(t*) ∈ R¹⁰²⁴ |
| **Pre-training** | three-stage curriculum: TSDAE reconstruction, then masked/JEPA-style trajectory prediction<br>Stage I pretrains the episode encoder alone via Transformer-based Sequential Denoising Auto-Encoding (60% token dropout, autoregressive token + numeric reconstruction; decoder discarded afterward). Stage II freezes the episode and PRISM2 encoders and trains the trajectory encoder with masked episode/pathology reconstruction plus an I-JEPA-style anchor-conditioned joint-embedding objective (EMA teacher predicts a later patient state from a student view masked before an intervention anchor). Stage III unfreezes the episode encoder for end-to-end joint fine-tuning. |
| **Training data** | Tempus de-identified multimodal real-world oncology corpus, partitioned by patient-ID hash<br>**1,672,203** patients total · **1,045,011** for Stage I · **386,382** (109,938 with H&E) for Stage II · **92,567** with paired DNA+RNA for Stage III · 445,804 deaths observed · 704,273 patients with ≥1 intervention |
| **Downstream tasks** | prognostic prediction, treatment-benefit ranking, mechanism discovery<br>Linear probing for overall survival, progression-free survival and treatment-response AUC across tumor × therapy strata; Cox-based (UV-Cox) treatment-benefit ranking and per-arm prognostic C-index across 11 comparative-treatment cohorts (breast, colorectal, NSCLC, renal-cell, prostate, pan-cancer); an evidence-grounded temporal-graph framework linking downstream model outputs to clinical/biological mechanisms. |
| **Modalities** | EHR/clinical text (daily "episodes": diagnoses, labs, medications, notes), DNA + RNA sequencing, H&E whole-slide pathology images |
| **Code** | Not found; built on Tempus's proprietary de-identified patient corpus, no code or weights release mentioned |
| **Weights** | Not publicly released |
| **License** | CC-BY-NC-ND-4.0 (arXiv preprint) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Overall survival (linear probing) | mean AUC | 0.774 | vs. 0.563 for curated-feature baseline |
| Progression-free survival (linear probing) | mean AUC | 0.688 | vs. 0.544 for baseline |
| Treatment response, CR/PR vs. SD/PD (linear probing) | mean AUC | 0.585 | vs. 0.513 for baseline; beat baseline on 78% of strata (95% for OS/PFS) |
| Treatment-benefit ranking, 11 cohorts | tAUTOC/SD | 4.61 | vs. 1.38 for baseline (does not clear its 1.85 permutation null); p = 0.0003; oFM wins in 9/11 cohorts |
| Treatment-benefit ordering | pooled HRR | 0.671 | vs. 0.949 for baseline (lower is better); p = 0.0100 |

</details>

<a id="model-virtues-202608"></a>
<details>
<summary><b>VirTues</b> — The Virtual Tissues foundation model resolves spatial proteomics across scales <i>(Nature 202608)</i></summary>

**[The Virtual Tissues foundation model resolves spatial proteomics across scales](https://doi.org/10.1038/s41586-026-10884-y)**

*Nature* · 202608 · [Johann Wenckstern](https://scholar.google.com/citations?user=3FAQWrAAAAAJ&hl=de) & [Charlotte Bunne](https://scholar.google.com/citations?user=U80atIAAAAAJ&hl=en) · [doi:10.1038/s41586-026-10884-y](https://doi.org/10.1038/s41586-026-10884-y)

| | |
| --- | --- |
| **Parameters** | ~43.4M (43,374,656 in the released weights per Hugging Face: encoder 34.6M + decoder 8.8M; the paper gives no absolute count) |
| **Backbone** | Vision Transformer variant with a tokenization scheme fusing spatial image-patch tokens and marker tokens (marker identity embedded via the ESM-2 protein language model, esm2_t30_150M_UR50D), plus patch/cell/niche/tissue summary tokens |
| **Pre-training** | self-supervised, masked autoencoding<br>Random per-marker-channel and per-patch token masking with a reconstruction objective; marker identity is injected by adding ESM-2 protein-language-model embeddings to the corresponding image tokens, letting one model generalize across different antibody panels. |
| **Training data** | The "spora" dataset — described as the largest open spatial-proteomics dataset to date<br>**12,000+** multiplex images · **5,000+** patients · **31** clinical cohorts |
| **Downstream tasks** | reconstruction, cell typing, niche annotation, biomarker discovery, patient stratification<br>Marker reconstruction/inpainting, cell typing and segmentation, niche annotation, zero-shot cross-panel annotation (generalizing to marker panels not seen in training), spatial biomarker discovery, and patient stratification. |
| **Modalities** | multiplex spatial proteomics imaging (imaging mass cytometry-type, multi-channel protein marker maps), protein sequence |
| **Code** | [github.com/bunnelab/virtues](https://github.com/bunnelab/virtues) |
| **Weights** | [huggingface.co/bunnelab/virtues](https://huggingface.co/bunnelab/virtues) (variants virtues-sp32, virtues-sp31, virtues-imc14) |
| **License** | MIT (virtues-sp31 weights) / CC-BY-NC-4.0 (virtues-sp32, virtues-imc14 weights); custom repository license |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| NeoTRIP cohort (TNBC), anti-PD-L1 immunotherapy response | AUROC | 0.817 |  |
| Disease-free survival stratification | C-index | 0.628 | vs. 0.606 for the comparison baseline |
| Held-out marker channel reconstruction | Pearson r | 0.723 ± 0.157 |  |

</details>

<a id="model-prism2-202607"></a>
<details>
<summary><b>PRISM2</b> — End-to-end multimodal pathology foundation model with clinical dialogue <i>(Nat. Med. 202607)</i></summary>

**[End-to-end multimodal pathology foundation model with clinical dialogue](https://doi.org/10.1038/s41591-026-04521-4)**

*Nat. Med.* · 202607 · [Eugene Vorontsov](https://scholar.google.com/citations?user=5o1gS_sAAAAJ) & [Siqi Liu](https://scholar.google.com/citations?user=ADyo_cAAAAAJ) · [doi:10.1038/s41591-026-04521-4](https://doi.org/10.1038/s41591-026-04521-4)

| | |
| --- | --- |
| **Parameters** | 4.6B |
| **Backbone** | Virchow2 tile encoder, Perceiver slide encoder (541M, plus a 79M attention pooler), BioGPT language encoder and a Phi-3 Mini 3.8B decoder-only LLM reached through a 29M-parameter MLP adapter |
| **Pre-training** | contrastive, next-token prediction<br>Two-stage language-supervised multimodal pre-training: contrastive slide-report alignment against BioGPT text embeddings plus an autoregressive dialogue objective, then a second stage in which the contrastive objective is dropped, the slide encoder is frozen and Phi-3 Mini is fine-tuned end-to-end on the dialogue objective alone. |
| **Training data** | H&E whole-slide images with paired clinical reports, converted into question-answer pairs<br>**2,350,518** WSI · **685,507** specimens · **200,692** patients · **14,000,000** QA pairs |
| **Downstream tasks** | detection, subtyping, grading, biomarker prediction, survival prediction, question answering, report generation<br>Prompt-based cancer detection and subtyping via yes/no and multiple-choice question answering; diagnostic, biomarker and survival prediction by linear probing on the base and diagnostic embeddings; staging and grading on external public data; pathology report completion following CAP guidelines. |
| **Modalities** | histopathology, text |
| **Code** | [Zenodo linear-probe code](https://doi.org/10.5281/zenodo.19056118) (evaluation notebook, embeddings and dataset tables, CC-BY-4.0); example inference code ships with the Hugging Face weights; training pipeline not released |
| **Weights** | [huggingface.co/paige-ai/Prism2](https://huggingface.co/paige-ai/Prism2) (gated) · [Prism2-survival](https://huggingface.co/paige-ai/Prism2-survival) |
| **License** | CC-BY-NC-ND-4.0 |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| MSK pan-cancer detection (linear probing) | AUC | 0.967 | diagnostic embedding; 0.956 with the base embedding, 0.947 with PRISM and 0.931 with TITAN. Drop on rare cancers is modest, 0.967 to 0.957. |
| MSK colorectal cancer recurrence-free survival | C-index | 0.809 | PRISM2 survival embeddings, versus 0.773 for a survival specialist model trained from scratch on the same 225,597-case dataset |
| CAMELYON17 tumour staging (external, five-fold) | quadratic weighted kappa | 0.888 / 0.881 | base / diagnostic embeddings, versus 0.852 for PRISM and 0.641 for TITAN |
| PANDA-SI prostate cancer grading (external) | quadratic weighted kappa | 0.862 | diagnostic embedding; 0.836 base, 0.841 PRISM, 0.750 TITAN |
| Biomarker prediction, 10 MSK datasets (linear probing) | mean AUC | 0.854 | PRISM2 base embedding; next best is COBRA at 0.846. On overlapping TCGA biomarkers PRISM2 reaches 0.784 against 0.781 for TITAN. |

</details>

<a id="model-risq-202607"></a>
<details>
<summary><b>RisQ</b> — Learning the shared structure of human health across diseases, modalities, and time <i>(medRxiv 202607)</i></summary>

**[Learning the shared structure of human health across diseases, modalities, and time](https://doi.org/10.64898/2026.07.07.26357373)**

*medRxiv* · 202607 · [Paul Hager](https://scholar.google.com/citations?user=LeI7UOYAAAAJ&hl=en&oi=ao) & [Francesco Paolo Casale](https://scholar.google.com/citations?user=AUFp6j4AAAAJ&hl=en&oi=ao) · [doi:10.64898/2026.07.07.26357373](https://doi.org/10.64898/2026.07.07.26357373)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Transformer encoder producing a shared health representation, queried by a cross-attention decoder at chosen time horizons |
| **Pre-training** | N/A<br>Not built via self-supervised pretraining — the encoder-decoder is trained end-to-end via direct supervised disease-risk prediction across the full UK Biobank multimodal feature set, then evaluated zero-shot on disease chapters withheld from training. |
| **Training data** | UK Biobank participant records; external validation on All of Us<br>**488,170** UK Biobank participants · **257,538** All of Us participants |
| **Downstream tasks** | zero-shot risk prediction<br>Zero-shot disease-risk prediction across disease chapters not seen during training, benchmarked against demographic, disease-specific, multi-disease, and tabular foundation-model (XGBoost, TabPFN v3) baselines. |
| **Modalities** | diagnostic/EHR history, medications, labs/biomarkers, physical measurements, lifestyle, environmental exposures, genetics |
| **Code** | [github.com/RisQ-Lab/RisQ](https://github.com/RisQ-Lab/RisQ) (no pretrained weights released; using the pipeline requires a separate UK Biobank data-access agreement) |
| **Weights** | Not released |
| **License** | MIT |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| UK Biobank held-out test (n=33,705) | macro AUC, 1 / 2 / 5 / 10-yr | 0.791 / 0.790 / 0.768 / 0.760 | 545 targets; CIs e.g. 1-yr 0.783–0.800 |
| UK Biobank held-out test | survival C-index | 0.760 (95% CI 0.754–0.766) | P = 0.043 vs. optimized XGBoost Survival; ECE ≤ 0.002, Brier ≤ 0.006 |
| UK Biobank, low-prevalence diseases (<0.1%) | AUC, 2 / 10-yr | 0.800 / 0.754 | vs. 0.770 / 0.708 for XGBoost Survival |
| All of Us external, zero-shot (n=257,538) | AUC, 1 / 2 / 5-yr | 0.703 / 0.709 / 0.698 | vs. XGBoost Survival 0.582 / 0.587 / 0.509 and Delphi-2M 0.535 / 0.537 / 0.541; no retraining or recalibration |
| UKB to All of Us transfer | macro C-index drop | 0.055 | vs. 0.155 for Delphi-2M and 0.157 for XGBoost Survival |
| Zero-shot, out-of-disease-chapter | C-index | 0.667 (95% CI 0.660–0.673) | vs. 0.632 (0.625–0.639) for an age-and-sex-only RisQ model; 569 held-out targets |
| Joint multi-disease vs. single-disease models | macro C-index | 0.757 vs. 0.634 | Multi-disease better on 484 of 545 diseases; rarest 20%: 0.753 vs. 0.518 |
| Temporal extrapolation (5-yr supervision, unseen 10-yr horizon) | macro AUC | 0.730 | vs. 0.742 with 10-yr supervision |

</details>

<a id="model-deepcomp-202607"></a>
<details>
<summary><b>DeepComp</b> — A multimodal deep learning model for preoperative prediction of post-operative complications in gastric cancer <i>(Ann. Oncol. 202607)</i></summary>

**[A multimodal deep learning model for preoperative prediction of post-operative complications in gastric cancer](https://doi.org/10.1016/j.annonc.2026.07.004)**

*Annals of Oncology* · 202607 · P. A. Ding & Q. Zhao · [doi:10.1016/j.annonc.2026.07.004](https://doi.org/10.1016/j.annonc.2026.07.004)

| | |
| --- | --- |
| **Parameters** | Not disclosed (frozen MedGemma 1.5 vision encoder; trainable TabM tabular-fusion head size not stated) |
| **Backbone** | Frozen MedGemma 1.5 medical vision-language foundation model as region-specific image encoder, feeding a TabM (parameter-efficient batch-ensembled tabular deep learning) backbone with two task-specific heads |
| **Pre-training** | frozen foundation-model embeddings, supervised tabular fusion<br>MedGemma 1.5's vision encoder — externally pretrained on large-scale medical imaging data — is held frozen and extracts a 1152-dimensional embedding from each of five CT-derived regions per patient (target lesion, 5-mm peritumoral region, and three L3 body-composition compartments). Embeddings pass through a training-only feature-selection pipeline (intraclass-correlation filtering, bootstrap-LASSO, Spearman decorrelation), are concatenated with structured clinical variables, and fused in a TabM architecture; two heads are trained via focal loss (CD ≥II complication classification) and Cox partial-likelihood loss (overall survival), with 5-fold stratified cross-validation and no self-supervised pretraining of DeepComp's own parameters. |
| **Training data** | 11-center Chinese multicenter cohort plus six prospective registered neoadjuvant trials<br>**5,237** patients with gastric adenocarcinoma (training n=1,398; two time-split internal validation sets n=350/362; two geographic external validation sets n=568/753; robot-assisted cohort n=529) · plus 6 registered trials (n=1,277 pooled) spanning neoadjuvant chemotherapy, chemoradiation and immunochemotherapy |
| **Downstream tasks** | complication prediction, survival prediction<br>Preoperative prediction of Clavien–Dindo grade ≥II post-operative complications and overall survival; benchmarked against 9 clinical risk scores and 10 surgeons, and used in target-trial emulation of ICU monitoring, nutritional prehabilitation and minimally invasive triage strategies. |
| **Modalities** | preoperative portal-venous-phase CT (target lesion region, peritumoral region, L3 skeletal muscle/subcutaneous/visceral adipose compartments), structured clinical variables |
| **Code** | [github.com/hebeidpa/DeepComp](https://github.com/hebeidpa/DeepComp) (currently unavailable: returns 404 as of 2026-12-09; an archived May 2026 snapshot shows code, README and LICENSE) |
| **Weights** | Pretrained weights stated in the paper's data-availability section to be in the GitHub repo (with inference code, evaluation scripts and example data); not downloadable while the repo returns 404 |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| CD ≥II complication, merged internal validation | AUC | 0.888 (95% CI 0.854–0.921) | vs. best clinical baseline, +15.3 points, p < 0.001 |
| CD ≥II complication, 9 external cohorts | AUC | 0.824–0.869 | outperformed all 9 established clinical scores, p < 0.001 each |
| Surgeon assistance | mean sensitivity of 10 surgeons | 47.1% → 87.9% | with DeepComp assistance, p < 0.001 |
| Overall survival, pooled non-training cohorts | C-index | 0.766 | adjusted HR 3.08 per SD (95% CI 2.91–3.25) |
| Overall survival by DeepComp risk quintile | 5-year survival | 97.5% (Q1) to 2.4% (Q5) | trend p < 0.001 |
| Target-trial emulation interventions | absolute CD ≥II risk reduction | 5.9% / 20.6% / 11.7% | ICU monitoring / nutritional support+delayed surgery / minimally invasive triage; all p < 0.01, E-values 1.90–5.73 |

</details>

<a id="model-breast-cancer-prognostication-202605"></a>
<details>
<summary><b>Breast Cancer Prognostication AI</b> — Multi-modal AI for comprehensive breast cancer prognostication <i>(Nat. Commun. 202605)</i></summary>

**[Multi-modal AI for comprehensive breast cancer prognostication](https://doi.org/10.1038/s41467-026-73088-y)**

*Nature Communications* · 202605 · Jan Witowski & Krzysztof J. Geras · [doi:10.1038/s41467-026-73088-y](https://doi.org/10.1038/s41467-026-73088-y)

| | |
| --- | --- |
| **Model** | No single model name stated |
| **Parameters** | Not disclosed |
| **Backbone** | A pan-cancer histopathology foundation model (Vision Transformer) for feature extraction, fused with structured clinical variables; exact fusion architecture not disclosed |
| **Pre-training** | The histopathology Vision Transformer is self-supervised-pretrained on pan-cancer whole-slide images; resulting features are combined with clinical variables and trained/calibrated to predict recurrence and death (the specific downstream fusion/training method, e.g. Cox model vs. MLP, is not disclosed in accessible sources). |
| **Training data** | 8,161 female breast cancer patients across 15 cohorts from 7 countries; 3,502 patients across 5 cohorts held out for evaluation only; a subset of 858 patients used for head-to-head comparison against Oncotype DX |
| **Downstream tasks** | Prediction of breast cancer recurrence and death (disease-free interval as the primary endpoint), including performance within the triple-negative breast cancer (TNBC) subgroup. |
| **Modalities** | H&E-stained whole-slide histopathology images, structured clinical variables |
| **Code** | Not found; no repository or weights link located |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Pooled evaluation cohorts | C-index | 0.71 [0.68–0.75] | HR 3.63 [3.02–4.37], p < 0.001 |
| Head-to-head vs. Oncotype DX (n=858) | C-index | 0.67 [0.61–0.74] vs. 0.61 [0.49–0.73] | AI vs. Oncotype DX; combined multivariate HR 3.11 [1.91–5.09], p < 0.001 |
| TNBC subgroup | C-index | 0.71 [0.62–0.81] | HR 3.81 [2.35–6.17], p = 0.02 |

</details>

<a id="model-apollo-202604"></a>
<details>
<summary><b>APOLLO</b> — A multimodal and temporal foundation model for virtual patient representations at healthcare system scale <i>(arXiv 202604)</i></summary>

**[A multimodal and temporal foundation model for virtual patient representations at healthcare system scale](https://arxiv.org/pdf/2604.18570)**

*arXiv* · 202604 · [Andrew Zhang](https://scholar.google.com/citations?user=WDiKxmcAAAAJ&hl=en) & [Faisal Mahmood](https://scholar.google.com/citations?user=9MsdbKoAAAAJ&hl=en)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Transformer (base configuration: 12 blocks, hidden size 768, 12 heads) |
| **Pre-training** | masked modeling<br>Masking-and-reconstruction (temporal masked-event modeling) over structured EHR events and clinical notes spanning 28 modalities, learning a shared patient representation without task-specific labels. |
| **Training data** | MGB-7M, a health-system-scale longitudinal EHR corpus<br>**7,155,044** patient records · **25,296,943,893** distinct medical events · 33 years · 17 institutions |
| **Downstream tasks** | patient retrieval, disease onset, disease progression, treatment response, adverse events, hospital operations<br>322 downstream tasks: patient retrieval (61 cohorts), new disease onset (95 tasks), disease progression (78 tasks), treatment response (59 tasks), drug adverse events (17 tasks), hospital operations endpoints (12 tasks). |
| **Modalities** | diagnoses (ICD-10), medications (RxNorm), labs (LOINC), vitals/flowsheets, clinical notes, pathology images (28 modalities total) |
| **Code** | Not released; the paper says code will be made available for academic research upon publication (no URL given) |
| **Weights** | Not released |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| All-cause mortality | AUROC | 0.92 |  |
| Heart failure onset | AUROC | 0.88 | vs. 0.77 baseline |
| Type 2 diabetes onset | AUROC | 0.85 | vs. 0.61 baseline |
| Trastuzumab response, HER2+ breast cancer | AUROC | 0.93 | vs. 0.66 baseline |
| Disease-onset tasks (95 total) | tasks beating baseline | 74/95 | p < 0.05 |

</details>

<a id="model-maoss-202602"></a>
<details>
<summary><b>MAOSS</b> — Multi-modal AI for opportunistic screening, staging and progression risk stratification of steatotic liver disease <i>(Nat. Commun. 202602)</i></summary>

**[Multi-modal AI for opportunistic screening, staging and progression risk stratification of steatotic liver disease](https://doi.org/10.1038/s41467-026-68414-3)**

*Nature Communications* · 202602 · Yuan Gao & Yu Shi · [doi:10.1038/s41467-026-68414-3](https://doi.org/10.1038/s41467-026-68414-3)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | ViLT-style transformer encoder with multi-head self-attention blocks interleaved with Missing-Aware Modality Alignment (MAMA) adapters (learnable modality-alignment and missing-aware prompts, length 16, with masked attention); image branch is a 3D ResNet-34 patch encoder plus a learned texture encoder (K=8 codewords) on the cropped 3D liver (384x256x64, 512-d embeddings); numerical features are linearly projected; ordinal-regression and distillation tokens feed three linear heads (steatosis, fibrosis, distillation) |
| **Pre-training** | supervised two-stage, ordinal regression + curated distillation<br>No self-supervised pretraining. Stage 1 trains the backbone on modality-complete biopsy-labelled (gold-standard) cases with ordinal-regression heads for steatosis and fibrosis. Stage 2 freezes the self-attention blocks and trains only the MAMA adapters on complete and incomplete cases, while a distillation head learns from radiology-report labels only when an ensemble of the stage-1 models agrees with the report (KL loss, λ=0.5). Adam, lr 1e-4, batch size 60, four V100 GPUs. |
| **Training data** | Shengjing Hospital (SHCMU) development cohort, 2008–2021: biopsy-graded gold-standard subset plus radiology-report-graded subset<br>**968** histology-confirmed cases · **1,103** radiology-confirmed cases · **660** histology validation (191 internal, 347 external, 122 CECT) · **375** MRI-PDFF validation · **18,504** real-world NCCT patients · **1,192** risk-stratification cohort |
| **Downstream tasks** | steatosis grading, fibrosis detection, cirrhosis risk<br>Steatosis (S0–S3) and fibrosis (F0–F4) grading from non-contrast CT with optional clinical inputs, real-world opportunistic screening on chest and abdominal CT, an 11-radiologist reader study, and a MAOSS + FIB-4 + FAST referral pathway compared against the AASLD pathway for steatohepatitis, advanced fibrosis and cirrhosis risk. |
| **Modalities** | 3D non-contrast CT (cropped liver), CT-derived biomarkers (liver attenuation, liver-spleen ratio and difference, segmental volume ratio, surface nodularity, spleen volume), demographics and physical measurements, ~50 serum and laboratory tests |
| **Code** | [github.com/YGOX/MAOSS](https://github.com/YGOX/MAOSS) (inference and evaluation code only; full training code is under patent applications CN 202310814888 and CN 202411205413) |
| **Weights** | Not released (the README expects user-supplied 5-fold checkpoints) |
| **License** | Apache-2.0 (code) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Steatosis S0 vs ≥S1 (internal / external histology) | AUC | 0.917 / 0.904 | MRI-PDFF test: 0.929 |
| Steatosis ≤S1 vs ≥S2 (internal / external histology) | AUC | 0.922 / 0.934 | Unimodal-image 0.913 / 0.916; unimodal-clinical 0.886 / 0.886 |
| Fibrosis F0-1 vs ≥F2 (internal / external histology) | AUC | 0.888 / 0.824 |  |
| Fibrosis ≤F2 vs ≥F3 (internal / external histology) | AUC | 0.912 / 0.905 | Transient elastography (LSM): 0.749 / 0.738 |
| Reader study, S0 vs ≥S1 (11 radiologists) | AUC | 0.709 to 0.798 | Unassisted to MAOSS-assisted |
| Risk-stratification cohort (n=1,192), at-risk steatohepatitis | sensitivity / NPV | 52.4% / 92.6% | MAOSS pathway vs 16.6% / 89.1% for the AASLD pathway |
| Cirrhosis follow-up (n=236) | hazard ratio | 5.54 | Intermediate-high vs low risk under the MAOSS pathway (95% CI 2.69–11.42) |

</details>

<a id="model-emu3-202601"></a>
<details>
<summary><b>Emu3</b> — Multimodal learning with next-token prediction for large multimodal models <i>(Nature 202601)</i></summary>

**[Multimodal learning with next-token prediction for large multimodal models](https://www.nature.com/articles/s41586-025-10041-x)**

*Nature* · 202601 · [Xinlong Wang](https://scholar.google.com/citations?user=DPz0DjYAAAAJ) & [Tiejun Huang](https://scholar.google.com/citations?user=knvEK4AAAAAJ)

| | |
| --- | --- |
| **Parameters** | 8.49B (32 layers, hidden size 4096); 1.5B ablation variant |
| **Backbone** | Transformer, decoder-only |
| **Pre-training** | next-token prediction, autoregressive<br>A single decoder-only transformer trained purely by next-token prediction over text, image and video tokens unified into one discrete vocabulary — no separate contrastive or diffusion stage is used. |
| **Training data** | Large-scale multimodal corpus (~3PB) spanning text, images and video |
| **Downstream tasks** | image generation, video generation, vision-language understanding |
| **Modalities** | text, image, video |
| **Code** | [github.com/baaivision/Emu3](https://github.com/baaivision/Emu3) |
| **Weights** | [Hugging Face](https://huggingface.co/BAAI/Emu3-Gen) (BAAI/Emu3-Gen, Emu3-Chat, Emu3-Stage1, Emu3-VisionTokenizer) / ModelScope |
| **License** | Apache-2.0 (code and weights) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Text-to-image (GenEval) | score | 70.0 | vs. SDXL 66.9 |
| Vision-language understanding (12 benchmarks) | average accuracy | 62.1 | vs. LLaVA-1.6 61.8 |
| Text-to-video (VBench) | score | 81.0 | vs. Open-Sora-1.2 79.8 |
| Robotic manipulation (CALVIN) | success rate | 87.0% (5-step) / 98.5% (1-step) |  |

</details>

<a id="model-gigatime-202512"></a>
<details>
<summary><b>GigaTIME</b> — Multimodal AI generates virtual population for tumor microenvironment modeling <i>(Cell 202512)</i></summary>

**[Multimodal AI generates virtual population for tumor microenvironment modeling](https://doi.org/10.1016/j.cell.2025.11.016)**

*Cell* · 202512 · [Jeya Maria Jose Valanarasu](https://scholar.google.com/citations?user=vphpzPYAAAAJ&hl=en) & [Hoifung Poon](https://scholar.google.com/citations?user=yqqmVbkAAAAJ&hl=en) · [doi:10.1016/j.cell.2025.11.016](https://doi.org/10.1016/j.cell.2025.11.016)

| | |
| --- | --- |
| **Parameters** | Not stated in the Cell paper; ~9M per the authors' follow-up GigaTIME-Flash paper (arXiv 2607.18218), whose variant has 23.8M |
| **Backbone** | NestedUNet (UNet++) encoder-decoder CNN, five feature levels {32, 64, 128, 256, 512}, 256×256 H&E patch in → 21 mIF channel patches out, stitched to whole slides. A pretrained ViT-giant (>1B params) variant gave only a slight Dice gain at ~10× compute and was not used. The later GigaTIME-Flash builds on the GigaPath-Flash ViT-S encoder. |
| **Pre-training** | supervised, cross-modal translation<br>Supervised image-to-image translation trained to predict 21-channel multiplex immunofluorescence (mIF) protein-activation maps directly from H&E whole-slide images, benchmarked against a CycleGAN baseline — not a self-supervised or contrastive scheme. |
| **Training data** | Paired H&E/mIF data from Providence Health, applied at scale to generate a large virtual mIF cohort<br>**~40,000,000** paired cells (21 protein channels) · **14,256** patients / 51 hospitals · **299,376** virtual mIF slides generated across 24 cancer types · external validation on **10,200** TCGA patients |
| **Downstream tasks** | H&E-to-mIF translation, biomarker discovery, patient stratification<br>H&E-to-mIF image translation, protein-biomarker discovery, patient stratification by stage/survival, and cross-cohort (TCGA) validation. |
| **Modalities** | H&E whole-slide pathology imaging → multiplex immunofluorescence (spatial protein data) |
| **Code** | [aka.ms/gigatime_code](https://aka.ms/gigatime_code) → [github.com/prov-gigatime/GigaTIME](https://github.com/prov-gigatime/GigaTIME) |
| **Weights** | Released with the code per the paper (Hugging Face, research-use only) |
| **License** | Apache-2.0 (code); article CC BY 4.0 |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| H&E → mIF translation, held-out test (21 channels) | Dice | 0.72 (DAPI) | vs. 0.12 for the average-activation baseline; significantly beat CycleGAN on 15 of 21 channels, no significant difference on the other 6 |
| Cell-count agreement per window | Pearson r | 0.59 (DAPI) | vs. 0.03 for CycleGAN |
| Slide-level activation ratio (immunoscore-style) | Spearman ρ | 0.98 (DAPI) / 0.56 (all channels) | CycleGAN near zero on all channels |
| Protein–biomarker–staging–survival associations | count | 1,234 significant associations | Providence virtual population, 14,256 patients |
| Providence vs. TCGA virtual populations (10,200 TCGA tumors) | Spearman ρ of activations | 0.88 | 80 protein–biomarker associations significant in both |

</details>

<a id="model-survpgc-202512"></a>
<details>
<summary><b>SurvPGC</b> — Multimodal deep learning for cancer prognosis prediction with clinical information prompts integration <i>(npj Digit. Med. 202512)</i></summary>

**[Multimodal deep learning for cancer prognosis prediction with clinical information prompts integration](https://doi.org/10.1038/s41746-025-02257-y)**

*npj Digital Medicine* · 202512 · Jiaxin Hou & [Wenjian Qin](https://scholar.google.com/citations?user=QulpzUAAAAAJ&hl=en) · [doi:10.1038/s41746-025-02257-y](https://doi.org/10.1038/s41746-025-02257-y)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Per-modality foundation-model encoders (CONCH for clinical-text prompts, scFoundation for transcriptomics, UNI for WSI patches) combined through a dual-path cross-attention fusion module (clinical–pathology and genomic–pathology) |
| **Pre-training** | frozen foundation encoders, supervised fusion<br>The three per-modality encoders are used frozen from their own external pretraining (CONCH, scFoundation, UNI); only the dual cross-attention fusion module is trained, via a supervised survival loss on labeled TCGA cohorts — this paper performs no new self-supervised pretraining of its own. |
| **Training data** | TCGA cohorts, 5-fold cross-validation<br>TCGA-LIHC (n=354) · TCGA-BRCA (n=1,035) · TCGA-COADREAD (n=298) |
| **Downstream tasks** | survival prediction<br>Pan-cancer prognosis/survival prediction across three cancer types. |
| **Modalities** | histopathology (WSI), bulk transcriptomics, clinical data (converted to text prompts) |
| **Code** | [github.com/Houjiaxin123/SurvPGC](https://github.com/Houjiaxin123/SurvPGC) (no pretrained-weight download found; only a Baidu Pan link for visualization outputs) |
| **Weights** | Not released |
| **License** | None stated (no LICENSE file in the repository) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| TCGA-LIHC | C-index | 0.701 |  |
| TCGA-BRCA | C-index | 0.701 |  |
| TCGA-COADREAD | C-index | 0.676 |  |

</details>

<a id="model-pathgen-202512"></a>
<details>
<summary><b>PathGen</b> — Generating crossmodal gene expression from cancer histopathology improves multimodal AI predictions <i>(Nat. Commun. 202512)</i></summary>

**[Generating crossmodal gene expression from cancer histopathology improves multimodal AI predictions](https://doi.org/10.1038/s41467-025-66961-9)**

*Nature Communications* · 202512 · Samiran Dey & [Tapabrata Chakraborti](https://scholar.google.com/citations?user=ZIBre_IAAAAJ&hl=en) · [doi:10.1038/s41467-025-66961-9](https://doi.org/10.1038/s41467-025-66961-9)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Diffusion model conditioned on patch-level whole-slide-image embeddings, built on the UNI pathology foundation-model encoder with an MCAT-style co-attention framework linking synthesized transcriptomic features back to spatial WSI regions |
| **Pre-training** | Diffusion-based generative training, conditioned on histopathology patch embeddings, to synthesize gene-expression values across biologically meaningful gene groups — a one-directional generation (histopathology to transcriptomics), not a bidirectional alignment; the pipeline adds conformal prediction for uncertainty/coverage guarantees on the generated expression values. |
| **Training data** | Public multimodal cancer cohorts spanning four cancer types<br>TCGA-GBM (glioblastoma) · TCGA-LGG (low-grade glioma) · TCGA-KIRC (renal) · CPTAC (uterine, breast) — exact patient/slide counts not disclosed in accessible sources |
| **Downstream tasks** | Cancer grading/subtyping and patient survival-risk prediction, using the synthesized transcriptomic features alongside WSIs, with conformal coverage guarantees and co-attention-based interpretability. |
| **Modalities** | histopathology (WSI) — generates gene expression/transcriptomics as an output modality |
| **Code** | [github.com/Samiran-Dey/PathGen](https://github.com/Samiran-Dey/PathGen) |
| **Weights** | Trained checkpoints linked via Google Drive in the repository README |
| **License** | CC-BY-NC-ND-4.0 |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Grading, TCGA-GBMLGG / KIRC / UCEC | AUC (WSI / WSI+synthetic / WSI+real) | 0.823 / 0.890 / 0.907; 0.714 / 0.773 / 0.778; 0.796 / 0.821 / 0.828 |  |
| Grading, CPTAC-GBM / UCEC (external, no fine-tuning) | AUC (WSI / WSI+synthetic / WSI+real) | 0.736 / 0.865 / 0.863; 0.508 / 0.593 / 0.593 |  |
| Survival, TCGA-GBMLGG / KIRC / UCEC / BRCA | C-index (WSI / WSI+synthetic / WSI+real) | 0.842 / 0.861 / 0.866; 0.671 / 0.681 / 0.697; 0.663 / 0.673 / 0.680; 0.603 / 0.720 / 0.720 |  |
| Survival, CPTAC-GBM / UCEC | C-index (WSI / WSI+synthetic / WSI+real) | 0.547 / 0.565 / 0.564; 0.518 / 0.530 / 0.533 |  |
| WSI + synthetic vs. WSI only | significance | p < 0.05 | Wilcoxon rank-sum; synthetic vs. real not significantly different (p > 0.05) |
| Synthesized vs. real expression | Spearman r | 0.436–0.717 | Across the six cohorts (e.g. GBMLGG 0.713, KIRC 0.717, UCEC 0.436) |

</details>

<a id="model-gliosurv-202511"></a>
<details>
<summary><b>GlioSurv</b> — interpretable transformer for multimodal, individualized survival prediction in diffuse glioma <i>(npj Digit. Med. 202511)</i></summary>

**[GlioSurv: interpretable transformer for multimodal, individualized survival prediction in diffuse glioma](https://doi.org/10.1038/s41746-025-02018-x)**

*npj Digital Medicine* · 202511 · Junhyeok Lee & [Kyu Sung Choi](https://scholar.google.co.kr/citations?user=XYh6Z0gAAAAJ) · [doi:10.1038/s41746-025-02018-x](https://doi.org/10.1038/s41746-025-02018-x)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | ViT for imaging, BERT-style encoder for clinical/molecular data, modality-specific adaptors, cross-attention fusion, Weibull accelerated-failure-time survival head |
| **Pre-training** | self-supervised (imaging), frozen (clinical)<br>The ViT imaging encoder is self-supervised-pretrained on the internal development-cohort MRI volumes; the BERT-style clinical/molecular encoder is kept frozen; only the cross-attention fusion module and survival head are trained on labeled outcomes. |
| **Training data** | Internal and multi-institutional external glioma cohorts<br>**1,944** patients total: 713 internal dev · 178 internal val · 84 external (SNUH) · 470 (UCSF) · 499 (UPenn) |
| **Downstream tasks** | survival prediction, risk stratification, prognostic factor attribution<br>Individualized survival prediction, risk stratification, and attribution of prognostic factors. |
| **Modalities** | multiparametric MRI (T1, post-contrast T1, T2, FLAIR), clinical variables, molecular markers (IDH, 1p/19q, MGMTp), treatment data |
| **Code** | [github.com/snuh-rad-aicon/GlioSurv](https://github.com/snuh-rad-aicon/GlioSurv) |
| **Weights** | [Official pretrained checkpoints](https://github.com/snuh-rad-aicon/GlioSurv/releases) released publicly as GitHub Release v1.0 |
| **License** | MIT |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Internal/external cohorts | C-index | 0.61–0.80 |  |
| Internal/external cohorts | IAUC | 0.68–0.86 |  |
| Internal/external cohorts | IBS | 0.10–0.21 |  |
| vs. CNN / ViT / non-imaging multimodal transformer baselines | significance | p < 0.01 | GlioSurv outperformed all baselines |

</details>

<a id="model-mri-ptpca-202510"></a>
<details>
<summary><b>MRI-PTPCa</b> — An MRI–pathology foundation model for noninvasive diagnosis and grading of prostate cancer <i>(Nat. Cancer 202510)</i></summary>

**[An MRI–pathology foundation model for noninvasive diagnosis and grading of prostate cancer](https://doi.org/10.1038/s43018-025-01041-x)**

*Nature Cancer* · 202510 (online 2025-09-02) · Lizhi Shao & Shancheng Ren · [doi:10.1038/s43018-025-01041-x](https://doi.org/10.1038/s43018-025-01041-x)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | mp-MRI foundation encoder pretrained with BYOL-style contrastive learning (CNN for 2D slices, ViT for multi-sequence input), feeding a multi-input vision transformer under multiple supervision (MIMSViT): three parallel MobileNet_v3 CNNs for T2WI, DWI and ADC, two multiple-instance-learning networks (T2 and fusion) and a ViT predictor with FusionViT and T2ViT branches; outputs probabilities for benign and GGG1–5 |
| **Pre-training** | self-supervised contrastive (BYOL), multi-level supervised<br>The mp-MRI encoder is pretrained with BYOL on MRI only, randomly masking DWI and/or ADC (zero-filled) so the model tolerates missing sequences; 113,813 original samples augmented to 1,138,130 (1,296,950 paired images in total). MIMSViT is then trained end-to-end with a joint multi-level loss (cross-entropy on every branch plus T2-vs-fusion consistency) on biopsy and radical-prostatectomy pathology labels, prioritising RP labels; Adam, lr 1e-3, batch 16, dropout 0.5, >160,000 iterations. Pathology is the supervision target, not a model input. |
| **Training data** | Peking University Third Hospital training set; validation on seven external Chinese test sets, the public PI-CAI set and a prospective cohort<br>**5,747** patients · **1,636** training (1,448 needle biopsy, 876 RP) · **986** PI-CAI · **100** prospective · **1,296,950** paired images |
| **Downstream tasks** | PCa diagnosis, CSPCa diagnosis, Gleason grade group grading<br>Comparison against PSA, PI-RADS and biopsy grading; up/downgrading analysis against whole-mount RP histopathology; reader study with ten radiologists in parallel and red-flag modes. |
| **Modalities** | multiparametric MRI (T2WI required; DWI and ADC optional) as input; biopsy and RP histopathology grades as supervision labels |
| **Code** | [github.com/StandWisdom/MRI-based-Predicted-Transformer-for-Prostate-cancer](https://github.com/StandWisdom/MRI-based-Predicted-Transformer-for-Prostate-cancer) |
| **Weights** | [T2/ADC/DWI extractor weights](https://github.com/StandWisdom/MRI-based-Predicted-Transformer-for-Prostate-cancer/tree/main/pretrained_weights) in the repository; the fusion model (vit_fusion.pth) via a Baidu Netdisk link listed there |
| **License** | None stated (no LICENSE file in the repository) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| PCa vs. non-PCa, retrospective biopsy patients | AUC | 0.983 (95% CI 0.980–0.986) | Sensitivity 0.988, specificity 0.981; PSA alone 0.664 |
| PCa vs. non-PCa, external sets #1–#4 / PI-CAI | AUC | 0.986 / 0.984 / 1.0 / 0.984 / 0.977 |  |
| CSPCa vs. non-CSPCa, overall | AUC | 0.978 (95% CI 0.975–0.981) | PI-RADS 0.749; external sets #1–#4 0.984 / 0.965 / 0.987 / 0.999; PI-CAI 0.972 |
| CSPCa within the PCa subgroup | AUC | 0.928 (95% CI 0.920–0.936) |  |
| Grade group grading vs. RP histopathology | multiclass accuracy | 0.891 (95% CI 0.882–0.899) | ≥84% in every retrospective test set; biopsy grading 0.604 |
| Concordance with RP grade group | agreement | 89.0% vs. 59.8% for biopsy | Upgrading reduced by 23.3%, downgrading by 5.9% |
| Prospective cohort (n=100) | AUC (PCa / CSPCa) and grading accuracy | 1.0 / 1.0; 0.823 (95% CI 0.791–0.855) | Corrected 52.2% of biopsy up/downgrading cases |

</details>

<a id="model-progpath-202509"></a>
<details>
<summary><b>PROGPath</b> — Pancancer outcome prediction via a unified weakly supervised deep learning model <i>(Signal Transduct. Target. Ther. 202509)</i></summary>

**[Pancancer outcome prediction via a unified weakly supervised deep learning model](https://doi.org/10.1038/s41392-025-02374-w)**

*Signal Transduction and Targeted Therapy* · 202509 · Wei Yuan & [Anant Madabhushi](https://scholar.google.com/citations?user=deMrrCkAAAAJ) · [doi:10.1038/s41392-025-02374-w](https://doi.org/10.1038/s41392-025-02374-w)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Virchow2 (ViT) patch features aggregated via attention-guided multiple-instance learning (AMIL), fused with clinical data through a cross-attention transformer and a mixture-of-experts cancer-aware router |
| **Pre-training** | self-supervised (patch encoder), weakly supervised (fusion)<br>The Virchow2 patch encoder is used via its own externally pretrained self-supervised weights, frozen; PROGPath's own AMIL fusion module and MoE router are trained via a weakly supervised survival loss using only slide-level outcome labels, with no patch-level annotation. |
| **Training data** | TCGA plus a large external validation panel<br>**7,999** WSIs / **6,670** patients (TCGA, 15 cancer types) · external: **7,374** WSIs / **4,441** patients across 17 cohorts |
| **Downstream tasks** | survival prediction<br>Pan-cancer overall survival prediction. |
| **Modalities** | histopathology (WSI), structured clinical variables |
| **Code** | [github.com/Valeyards/ProgPath](https://github.com/Valeyards/ProgPath) |
| **Weights** | Released via linked Google Drive |
| **License** | CC-BY-NC-SA-4.0 |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| TCGA held-out, 15 cancer types | mean C-index | 0.731 | Histology-only 0.694, clinical-only 0.683; MCAT 0.683, MOTCAT 0.689, SurvPath 0.678; best in 14 of 15 types |
| TCGA held-out | mean AUC | 0.737 | MCAT 0.678, MOTCAT 0.688, SurvPath 0.689 |
| External PLCO / CPTAC / independent clinical cohorts | mean C-index | 0.727 / 0.664 / 0.677 | Histology-only 0.657 / 0.579 / 0.624. The paper gives different values (0.643 / 0.661 / 0.654) elsewhere without explanation. |
| External, gain over MCAT / MOTCAT / SurvPath | relative C-index | PLCO 10.8 / 13.6 / 11.2%; CPTAC 13.5 / 11.4 / 15.9% | Higher mean C-index in 15 of 17 external datasets, significant in 10 |

</details>

<a id="model-ad-biomarker-fusion-202508"></a>
<details>
<summary><b>AD Biomarker Fusion</b> — AI-driven fusion of multimodal data for Alzheimer's disease biomarker assessment <i>(Nat. Commun. 202508)</i></summary>

**[AI-driven fusion of multimodal data for Alzheimer's disease biomarker assessment](https://doi.org/10.1038/s41467-025-62590-4)**

*Nature Communications* · 202508 · [Varuna H. Jasodanand](https://scholar.google.com/citations?user=VZwxdNQAAAAJ&hl=en) & [Vijaya B. Kolachalama](https://scholar.google.com/citations?user=YgjYrrcAAAAJ&hl=en) · [doi:10.1038/s41467-025-62590-4](https://doi.org/10.1038/s41467-025-62590-4)

| | |
| --- | --- |
| **Model** | No single model name stated |
| **Parameters** | Not disclosed |
| **Backbone** | Transformer with attention-based fusion and random feature masking for missing modalities; Swin UNETR for structural-MRI feature extraction |
| **Pre-training** | supervised, two-stage<br>Stage 1 classifies amyloid-β / meta-tau PET-positivity directly from demographics, medical history, medications, fluid biomarkers, neuropsychological scores and structural MRI; stage 2 predicts regional tau status. Random feature masking during training lets the model handle missing modalities at inference. |
| **Training data** | 7 cohorts spanning training and external test sets<br>**12,185** patients (NACC, OASIS3, A4, AIBL, FHS for training; ADNI, HABS, NACC-subset for testing) |
| **Downstream tasks** | PET-status classification<br>Amyloid-β / tau PET-positivity classification from non-PET data. |
| **Modalities** | demographics, medical history, medications, fluid biomarkers, neuropsychological assessments, structural MRI |
| **Code** | [github.com/vkola-lab/ncomms2025](https://github.com/vkola-lab/ncomms2025) |
| **Weights** | [Stage-1 and stage-2 checkpoints](https://github.com/vkola-lab/ncomms2025/tree/main/dev/ckpt) plus the Swin UNETR MRI-encoder checkpoint, in the repository |
| **License** | AGPL-3.0 |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Aβ status (combined test: ADNI, HABS, held-out NACC) | AUROC / AP | 0.79 / 0.78 | History-only features: 0.59 / 0.55 |
| Meta-temporal τ status (combined test) | AUROC / AP | 0.84 / 0.60 | History-only 0.53; adding MRI raises AUROC 0.53 to 0.74 |
| Regional τ status, macro-average | AUROC / AP | 0.80 / 0.42 | Per-region AUROC 0.71–0.84 |
| CatBoost baseline (no MRI) | AUROC / AP | Aβ 0.81 / 0.79; meta-τ 0.83 / 0.53 | Regional τ macro 0.77 / 0.38 |
| Agreement with PET quantification | Pearson r | 0.58 (Aβ vs. centiloid); 0.59 (τ vs. meta-τ SUVr) | n = 1,392 and 619 |

</details>

<a id="model-lucid-202507"></a>
<details>
<summary><b>LUCID</b> — AI-enabled molecular phenotyping and prognostic predictions in lung cancer through multimodal clinical information integration <i>(Cell Rep. Med. 202507)</i></summary>

**[AI-enabled molecular phenotyping and prognostic predictions in lung cancer through multimodal clinical information integration](https://doi.org/10.1016/j.xcrm.2025.102216)**

*Cell Reports Medicine* · 202507 · Yuxing Lu & Xiaoying Huang · [doi:10.1016/j.xcrm.2025.102216](https://doi.org/10.1016/j.xcrm.2025.102216)

| | |
| --- | --- |
| **Parameters** | ~632M (ViT-h stage) |
| **Backbone** | Two-stage: ViT-h image encoder (Stage 1) plus a cross-attention transformer fusing CT, text, labs and demographics (Stage 2) |
| **Pre-training** | supervised, two-stage<br>Stage 1 fine-tunes ViT-h on CT images directly against EGFR-mutation and survival labels; Stage 2 adds the cross-attention transformer that fuses the Stage-1 CT embedding with free-text chief complaints, lab results and demographics, trained end-to-end with AdamW over 50 epochs with cosine-annealing LR across 5 random seeds. Fully supervised throughout, with no self-supervised or contrastive stage. |
| **Training data** | West China Hospital cohort with external validation<br>**5,175** patients (West China Hospital) · **1,285** patients (external, Sun Yat-sen Memorial Hospital) |
| **Downstream tasks** | EGFR mutation prediction, survival prediction |
| **Modalities** | CT images, free-text chief complaints, laboratory results, demographics |
| **Code** | [github.com/YuxingLu613/LUCID](https://github.com/YuxingLu613/LUCID) (README is a stub; data available on reasonable request only) |
| **Weights** | Not released |
| **License** | None stated in the repository (the Zenodo code snapshot is tagged CC-BY-4.0, likely the default) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| EGFR mutation prediction | AUC | 0.851–0.881 |  |
| Survival prediction | AUC | 0.821–0.912 | varying time horizons |
| External validation | AUC | 0.876 |  |

</details>

<a id="model-tribe-202507"></a>
<details>
<summary><b>TRIBE</b> — TRImodal Brain Encoder for whole-brain fMRI response prediction <i>(arXiv 202507)</i></summary>

**[TRIBE: TRImodal Brain Encoder for whole-brain fMRI response prediction](https://arxiv.org/abs/2507.22229)**

*arXiv* · 202507 · Stéphane d'Ascoli & [Jean-Rémi King](https://scholar.google.com/citations?user=XZOgIwEAAAAJ)

| | |
| --- | --- |
| **Parameters** | ~1B |
| **Backbone** | Transformer fusing three frozen pretrained foundation encoders — Llama-3.2 (text), V-JEPA 2 (video), Wav2Vec-BERT (audio) |
| **Pre-training** | frozen encoders, supervised fusion<br>The three backbone encoders (Llama-3.2, V-JEPA 2, Wav2Vec-BERT) are used frozen from their own independent pretraining; only TRIBE's fusion transformer is trained, via supervised regression against recorded whole-brain (1000-parcel) fMRI BOLD signal — this paper performs no new self-supervised pretraining. |
| **Training data** | Courtois NeuroMod dataset<br>fMRI recordings across ~700 individuals |
| **Downstream tasks** | fMRI response prediction<br>Whole-brain (1000-parcel) fMRI response prediction to naturalistic video/audio/text stimuli — the Algonauts 2025 competition benchmark. |
| **Modalities** | video, audio, text (dialogue transcript) |
| **Code** | [github.com/facebookresearch/algonauts-2025](https://github.com/facebookresearch/algonauts-2025) (training code) |
| **Weights** | Not released for this model; the successor TRIBE v2 (a separate paper) has weights at [huggingface.co/facebook/tribev2](https://huggingface.co/facebook/tribev2) |
| **License** | CC-BY-NC-4.0 (code) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Algonauts 2025 (out-of-distribution films) | rank / mean Pearson r | 1st of 263 teams / 0.2146 | Runner-up 0.2096; mean of four subjects |
| Friends season 7 (in-distribution) | mean Pearson r | 0.3195 |  |
| Noise-ceiling normalized | normalized Pearson r | 0.54 ± 0.1 | ~54% of explainable variance across parcels |
| Modality ablation | encoding score | text 0.22 / audio 0.24 / video 0.25 / text+video 0.30 / trimodal 0.31 | Per-subject training 0.29; without transformer 0.23 |

</details>

<a id="model-mdlm-202505"></a>
<details>
<summary><b>MDLM</b> — Multimodal fusion model for prognostic prediction and radiotherapy response assessment in head and neck squamous cell carcinoma <i>(npj Digit. Med. 202505)</i></summary>

**[Multimodal fusion model for prognostic prediction and radiotherapy response assessment in head and neck squamous cell carcinoma](https://doi.org/10.1038/s41746-025-01712-0)**

*npj Digital Medicine* · 202505 · Ruxian Tian & Xicheng Song · [doi:10.1038/s41746-025-01712-0](https://doi.org/10.1038/s41746-025-01712-0)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | 3D-ResNet50 for CT, ResNet50 with attention-based multiple-instance learning for WSI |
| **Pre-training** | supervised (ImageNet), supervised fusion<br>Both ResNet50 branches are ImageNet-pretrained (standard supervised image classification, not self-supervised); the CT+WSI fusion head is then trained end-to-end via a supervised overall-survival / disease-free-survival loss on the labeled HNSCC cohort. |
| **Training data** | Multi-center China cohort plus a public external set<br>**1,087** HNSCC patients (multi-center China) · **56** patients (TCIA, external) |
| **Downstream tasks** | survival prediction, radiotherapy benefit stratification |
| **Modalities** | contrast-enhanced CT, histopathology (WSI), clinical features |
| **Code** | [github.com/yyyhd/MDLM](https://github.com/yyyhd/MDLM) (bare repo, no README/documentation as of check; no weights found) |
| **Weights** | Not released |
| **License** | None stated (no LICENSE file in the repository) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Internal test, overall survival | C-index | 0.745 |  |
| Internal test, disease-free survival | C-index | 0.741 |  |
| External cohorts | C-index | 0.674–0.747 |  |
| High-risk group | postoperative radiotherapy benefit | Prolonged OS | vs. no significant benefit in the low-risk group |

</details>

<a id="model-orpheus-202503"></a>
<details>
<summary><b>Orpheus</b> — Multimodal histopathologic models stratify hormone receptor-positive early breast cancer <i>(Nat. Commun. 202503)</i></summary>

**[Multimodal histopathologic models stratify hormone receptor-positive early breast cancer](https://doi.org/10.1038/s41467-025-57283-x)**

*Nature Communications* · 202503 · [Kevin M. Boehm](https://scholar.google.com/citations?user=3t7ftQwAAAAJ&hl=en) & [Jakob Nikolas Kather](https://scholar.google.com/citations?user=w6-uFdEAAAAJ&hl=en) · [doi:10.1038/s41467-025-57283-x](https://doi.org/10.1038/s41467-025-57283-x)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | CTransPath (Swin Transformer) tile encoder plus a fine-tuned PathologyBERT text encoder, combined via tensor fusion into a transformer regression head |
| **Pre-training** | self-supervised (tiles), supervised regression<br>The CTransPath tile encoder is used via its own externally self-supervised pretraining; Orpheus's own tensor-fusion and regression head are trained supervised, directly regressing the Oncotype DX Recurrence Score from paired WSI tiles and synoptic pathology-report text. |
| **Training data** | Three-institution cohort with two external validation sets<br>**6,172–6,203** cases across 3 institutions · external: **452** and **575** cases |
| **Downstream tasks** | recurrence-score regression, high-risk classification, recurrence risk stratification |
| **Modalities** | histopathology (WSI), synoptic pathology text reports |
| **Code** | [github.com/kmboehm/orpheus](https://github.com/kmboehm/orpheus) (checkpoints saved during training are local training outputs only; no pretrained weights released) |
| **Weights** | Not released (only an auxiliary visualisation GAN is posted at [synapse.org/breastGAN](https://www.synapse.org/breastGAN)) |
| **License** | Custom MSK "Orpheus Terms of Use": academic, non-commercial use only; no redistribution or clinical use |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Recurrence-score regression, combined modality | Pearson r | 0.68 | vs. 0.63 WSI-only, 0.58 text-only |
| High-risk detection (RS > 25) | AUROC | 0.89 | vs. 0.73 clinicopathologic nomogram; AUPRC 0.64 |
| RS ≤ 25 patients, metastatic recurrence | time-dependent AUC | 0.75 | vs. 0.49 for RS alone |

</details>

<a id="model-renal-ct-pathology-202502"></a>
<details>
<summary><b>Renal CT-Pathology AI</b> — Artificial intelligence links CT images to pathologic features and survival outcomes of renal masses <i>(Nat. Commun. 202502)</i></summary>

**[Artificial intelligence links CT images to pathologic features and survival outcomes of renal masses](https://doi.org/10.1038/s41467-025-56784-z)**

*Nature Communications* · 202502 · Ying Xiong & [Shuo Wang](https://scholar.google.com/citations?user=mAhTSxcAAAAJ&hl=en) · [doi:10.1038/s41467-025-56784-z](https://doi.org/10.1038/s41467-025-56784-z)

| | |
| --- | --- |
| **Model** | No single model name stated |
| **Parameters** | Not disclosed |
| **Backbone** | Multi-view CNN (ResNet18) with intermediate feature fusion; nnU-Net for tumor segmentation |
| **Pre-training** | supervised, segmentation pretraining<br>The nnU-Net segmentation stage is pretrained supervised on the public KiTS renal-tumor segmentation dataset; the downstream malignancy and aggressiveness CNN classifiers are then trained supervised end-to-end on labeled CT–pathology–outcome triples, with no self-supervised or foundation-model-style pretraining. |
| **Training data** | Pre-operative CT cohort linked to pathology and outcome<br>**13,261** CT volumes · **4,557** patients |
| **Downstream tasks** | malignancy prediction, aggressiveness prediction |
| **Modalities** | multi-phase pre-operative CT, linked to pathology and survival/outcome labels |
| **Code** | [github.com/shuowang26/renal-mass-ai](https://github.com/shuowang26/renal-mass-ai) |
| **Weights** | Available on request, subject to a non-commercial research agreement (not a public download) |
| **License** | Apache-2.0 (code); weights under a separate non-commercial agreement |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Malignancy, internal / external / prospective / TCIA test | AUC | 0.898 / 0.853 / 0.871 / 0.881 | n = 598 / 561 / 610 / 388; outperformed the R.E.N.A.L. nephrometry nomogram and a radiomics model |
| Malignancy vs. 7 radiologists (prospective set) | operating points | better than 6 of 7 | At the radiologists' average sensitivity, specificity exceeded their average; no radiologist AUC reported |
| Aggressiveness, internal / external / prospective / TCIA test | AUC | 0.792 / 0.763 / 0.783 / 0.755 |  |
| AI-predicted aggressive vs. indolent, external test (multivariable, adjusted for TNM and ISUP grade) | HR (DSS / RFS / OS) | 5.80 / 3.78 / 4.31 | Univariate 20.61 / 9.69 / 13.19 |

</details>

<a id="model-mumo-202408"></a>
<details>
<summary><b>MuMo</b> — Predicting gastric cancer response to anti-HER2 therapy or anti-HER2 combined immunotherapy based on multi-modal data <i>(Signal Transduct. Target. Ther. 202408)</i></summary>

**[Predicting gastric cancer response to anti-HER2 therapy or anti-HER2 combined immunotherapy based on multi-modal data](https://doi.org/10.1038/s41392-024-01932-y)**

*Signal Transduction and Targeted Therapy* · 202408 · Zifan Chen & Lin Shen · [doi:10.1038/s41392-024-01932-y](https://doi.org/10.1038/s41392-024-01932-y)

| | |
| --- | --- |
| **Parameters** | Not disclosed |
| **Backbone** | Transformer-based multimodal fusion; MnasNet for CT feature extraction |
| **Pre-training** | supervised, pretrained segmentation preprocessing<br>A pretrained lesion-segmentation model preprocesses the CT scans; the MnasNet CT encoder and transformer fusion model are then trained supervised end-to-end against treatment-response labels, with no self-supervised pretraining stage of their own. |
| **Training data** | Two treatment cohorts plus external validation<br>**429** HER2+ gastric cancer patients (2 cohorts) · **39** patients (external validation) |
| **Downstream tasks** | treatment response prediction, PFS/OS risk stratification |
| **Modalities** | CT (lesion-annotated), histopathology (HER2 IHC score), clinical/radiology/pathology reports |
| **Code** | [github.com/czifan/MuMo](https://github.com/czifan/MuMo) (bare repo, no README/documentation as of check; no weights found) |
| **Weights** | Not released |
| **License** | None stated (no LICENSE file in the repository) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Anti-HER2 therapy response | AUC | 0.821 |  |
| Anti-HER2 + immunotherapy response | AUC | 0.914 |  |
| External validation | AUC | 0.884 |  |

</details>

---

## Curation notes

- Entries are ordered by publication month, newest first.
- Parameter counts are shown only when the paper or an official release states a value; architecture names are never converted into inferred parameter counts.
- The compact overview table is for discovery; expandable records hold full architecture, training, and reported-performance detail. Pre-training descriptions always spell out the actual training procedure — a bare "supervised" or "self-supervised" tag in the overview table is expanded to specifics in the corresponding record.
- Papers from conference proceedings (e.g. MICCAI) or IEEE venues are out of scope for this file — entries here are restricted to journal publications (Nature-family, Cell-family, npj, JCO, STTT, etc.) or their arXiv/medRxiv/bioRxiv preprints.
