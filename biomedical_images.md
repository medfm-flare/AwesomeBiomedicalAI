# Biomedical Images — Other

Ultrasound, microscopy, retinal imaging, optical coherence tomography (OCT), dermatology, endoscopy, cytology, and other biomedical imaging modalities.

**Maintainers:** @Terry Fu · [Zaiyou He](https://github.com/zaiyouzy) ([LinkedIn](https://www.linkedin.com/in/zaiyouhe))

**28 papers** · **Last updated: 2026-12** · [Back to index](README.md)

## Paper overview

Click a model name to jump to its expandable record. `Not reported` means that no parameter count was found in the paper or supplementary information; `not publicly verifiable` means that public code or weights were also unavailable. Counts marked `computed` were reproduced from the cited official implementation, configuration, or released weights.

| Date | Model | Venue | Modality | Training data | Model size | Training / adaptation | Downstream tasks |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 202611 | [RobPicker](#model-robpicker-202611) | Nat. Methods | Cryo-electron tomography | Annotated cryo-ET datasets D1–D5 and the CZII benchmark; splits vary by benchmark | Configuration dependent; no single verified count | Meta-learning corrects noisy annotations and upweights small or rare particles during segmentation training | Macromolecule localization and particle picking |
| 202611 | [RetiME](#model-retime-202611) | Nat. Biomed. Eng. | Color fundus photography | UK Biobank fundus images linked to death-registry outcomes; external evaluation on SEED, UEMS and AREDS | Not reported for the adapted system | LoRA adapts RetiZero to cumulative mortality targets derived from Gompertz models; predicted curves are used to model individual lifespan trajectories | Mortality-risk estimation, ageing trajectories and disease-risk stratification |
| 202611 | [GlioTrace](#model-gliotrace-202611) | Nat. Commun. | Time-lapse confocal fluorescence microscopy | Morphology dataset: 7,800 manually curated cell images from six patient-derived models, split into train, validation and test | No verified system-wide count | Supervised six-class morphology classification with stratified splits and oversampling; tracked cells feed probabilistic transition modeling | Single-cell tracking, invasion phenotype classification and state-transition analysis |
| 202610 | [DeepCellMorpho](#model-deepcellmorpho-202610) | Nat. Methods | High-content fluorescence microscopy, Cell Painting | JUMP–Cell Painting: approximately 1.77 million five-channel images covering 119,876 compounds from seven laboratories | No verified count per released variant | Compare DINO self-distillation, MAE and iTPN masked modeling, and hybrid DINOv2 on a shared multi-channel ViT backbone | Morphological profiling, perturbation retrieval and image-based phenotype representation |
| 202610 | [EndoRare](#model-endorare-202610) | Nat. Commun. | Gastrointestinal endoscopy | One reference endoscopy image per synthesis example; evaluation spans four rare lesion types | Not reported for the complete framework | Optimizes a lesion prototype embedding from a reference image and varies non-diagnostic attributes to generate diverse examples | Rare-lesion image synthesis, downstream diagnostic augmentation and exploratory reader training |
| 202610 | [Autonomous liver ultrasound robot](#model-autonomous-liver-ultrasound-robot-202610) | Nat. Commun. | B-mode ultrasound | 641 expert demonstrations across four standard planes, comprising 186,700 image–pose–force triplets | Not reported for the complete control policy | Imitation learning from sonographer trajectories; conditional diffusion predicts multi-step probe poses and force commands | Autonomous acquisition of standard liver sonography planes |
| 202610 | [ETSAM](#model-etsam-202610) | Nat. Commun. | Cryo-electron tomography | Training: 83 experimental and 28 PolNet-simulated tomograms; independent test: 17 experimental tomograms | No verified count for the full two-stage system | Initialize both stages from SAM2.1 Base+ and fine-tune for membrane segmentation using consecutive tomogram slices | Cell-membrane segmentation in cryo-electron tomograms |
| 202610 | [Fast-MoNaLISA / RESOLFT](#model-fast-monalisa-resolft-202610) | Nat. Commun. | Live-cell fluorescence nanoscopy | Task-specific fluorescence microscopy recordings; sparse inputs for upsampling derived from densely sampled reference images | Configuration dependent; no verified single count | HDN variants restore low-signal images; the upsampling network learns to reconstruct sparse scans using single-frame or temporal context | Low-light denoising and faster live-cell time-lapse reconstruction |
| 202610 | [Visionary AI](#model-visionary-ai-202610) | Nat. Biotechnol. | Ultrawidefield fundus photography | Development cohort: 1,267 pregnancies; independent external validation at NYU | Not reported for the complete system | Segment retinal vessels, extract topological and geometric graph features, and fit a stability-optimized ensemble for risk prediction | Early risk prediction for preeclampsia and hypertensive disorders of pregnancy |
| 202609 | [AI4AB](#model-ai4ab-202609) | Nat. Commun. | Brightfield microscopy, high-content screening | 22 antibiotics × 4 concentrations + DMSO across 4 biological-replicate plates (89 classes; 3 train / 1 held out per split); as few as 8 images per condition in the data-efficiency experiment | 5,444,029 (official safetensors weights) | ImageNet-pretrained EfficientNet-B0 fine-tuned with 89-class cross-entropy; nine tile embeddings averaged before classification | treatment and sub-MIC classification, unseen-drug MoA assignment, novel-MoA detection |
| 202608 | [SFibAI](#model-sfibai-202608) | Nat. Commun. | Ultrasound, liver fibrosis | 9,588 participants / 167,702 images; train: 8,629 / 150,891; independent test: 959 / 16,811 | Not reported | end-to-end ResNet-50 ordinal training with local-KL + expected-score MSE + clinical-boundary loss; class-frequency-aware ROI crops | fine-grained fibrosis grading and F0–F3 mapping, screening and follow-up, Windows/Android deployment |
| 202608 | [RETFound age model](#model-retfound-age-model-202608) | Nat. Commun. | Color fundus photography | UK Biobank cross-validation cohort: 130,360 images / 71,343 participants; Rotterdam external validation: 10,354 images / 4,757 participants | 303.3M RETFound ViT-L/16 encoder (computed); regression head additional | RETFound CFP checkpoint fine-tuned end-to-end for age regression with participant-level five-fold splits; combined and sex-specific models; bias correction | age prediction, retinal age gap, disease-risk association, GWAS, sex-specific analysis |
| 202608 | [VirTues](#model-virtues-202608) | Nature | Spatial proteomics, multiplex tissue imaging | 3,102 patients in 15 IMC cohorts (core pretraining); extended multi-technology corpus: >5,100 patients | 43.4M (official weights) | masked marker-space reconstruction with marker and spatial attention; ESM-2 marker embeddings | virtual staining, cell and niche analysis, retrieval, biomarker discovery, patient stratification |
| 202608 | [ULTRA](#model-ultra-202608) | Cell | SRS, virtual H&E, 3D histology | component-specific training datasets for restoration, translation, staining and segmentation | 29.8M diffusion U-Net; 2.0M virtual-stain G; 11.4M protein G; 28.3M 3D CNN (computed) | diffusion restoration, paired cGAN translation, semi-supervised CycleGAN staining, supervised 3D classification | restoration, virtual staining, protein prediction, 3D tumor mapping |
| 202607 | [Retina4IRD](#model-retina4ird-202607) | Nat. Med. | CFP, OCT | Development: 1,137 patients / 2,197 eyes; development and external evaluation combined: 1,843 patients / 3,376 eyes | 303.3M per CFP/OCT ViT-L model (computed); stacking model not included | separate RETFound-initialized CFP and OCT models fine-tuned for 17 genotypes; prediction stacking with clinical metadata | genotype ranking, clinician decision support, management planning |
| 202607 | [MLLM-EDR](#model-mllm-edr-202607) | Nat. Commun. | Endoscopy, text | Training: TJ-EGD participant-level training split; full study: 203,838 images and 4,461 reports | ≥2.7B decoder; exact full-system total not reported | trainable CLIP vision encoder, frozen CLIP text encoder, multitask contrastive/classification losses; rank-16 LoRA on OPT-2.7B decoder | anatomical and mucosal recognition, 19-disease diagnosis, report generation |
| 202606 | [AIOC](#model-aioc-202606) | Nat. Commun. | Fetal ultrasound | OC-6000 development cohort: 28,994 images (80/10/10 case split); external validation: 16,145 images | 12.7M detector + 20.6M classifier (official ONNX weights) | joint rotated-box YOLOX structure detection and MILA/LSTM four-view classification; no external pretraining reported | structure detection, standard-view classification, case-level cleft diagnosis, education |
| 202605 | [MouseMapper](#model-mousemapper-202605) | Nature | 3D light-sheet microscopy | module-specific nerve, immune-cell, organ and tissue annotations | 31.4M VesselFM/DynUNet (computed); tissue nnU-Nets configuration dependent | VesselFM transfer with distillation or encoder freezing; supervised nnU-Net tissue models | nerve, immune-cell, organ and tissue mapping across whole bodies |
| 202605 | [MicroSplit](#model-microsplit-202605) | Nat. Methods | Fluorescence microscopy | 14 named datasets; 24 2D + 6 3D primary tasks | Task/configuration dependent; not reported | dedicated variational splitting encoder-decoder per task; supervised semantic separation with co-learned denoising | 2–4-way semantic unmixing, denoising, uncertainty maps, artifact removal |
| 202604 | [OCTCube-M](#model-octcube-m-202604) | Nat. Biomed. Eng. | 3D OCT, En face retinal imaging | OCTCube: 26,605 OCT volumes (1.62M slices); IR and EF variants use additional paired retinal images | No verified count per released variant | Pretrain base OCTCube on volumetric OCT; use COEP contrastive learning to align OCT with infrared and other en face images | Retinal disease prediction, cross-modality retrieval and geographic atrophy progression |
| 202604 | [BUSGen](#model-busgen-202604) | Nat. Biomed. Eng. | Breast ultrasound | BUS-3.5M: >3.5M images from 5,907 examinations and 4,636 patients | Not publicly verifiable | conditional DDPM pretraining; frozen backbone with LoRA adapters for downstream BUS-DMs | screening, diagnosis, prognosis |
| 202604 | [Reti-Pioneer](#model-reti-pioneer-202604) | Nat. Med. | Color fundus photography, clinical variables | 107,730 images from 53,865 individuals | 303.3M RETFound + 86.9M Swin V2-B (computed); ViM-S and fusion heads additional | bilateral features from RETFound, Swin V2-B and ViM-S fused with image-quality and clinical metadata | six-disease screening and 5-/10-year risk prediction |
| 202603 | [FluoResFM](#model-fluoresfm-202603) | Nat. Commun. | Fluorescence microscopy, text prompts | 4,303,086 paired patches across 3 restoration tasks and >20 structures | 683.7M U-Net; 6,721 parameters adapted for new tasks (computed; text encoder excluded) | paired L1 restoration with frozen BiomedCLIP prompt embeddings; new-task tuning limited to input/output blocks | denoising, deconvolution, multi-scale super-resolution and four additional restoration settings |
| 202603 | [OVFM](#model-ovfm-202603) | Nat. Biomed. Eng. | Ophthalmic surgical video | 1.1M clips across 144 surgery types | Base 121.3M; Small 36.2M; Tiny 7.8M (computed) | DINO-style self-distillation with spatiotemporal transformers; Base checkpoint used in released downstream scripts | step/tool recognition, complications, skills, segmentation, nucleus localization |
| 202602 | [Autonomous cytopathology pipeline](#model-cytopathology-202602) | Nature | Whole-slide cytology, single cells | detector: 242,669 nuclei / 348 images; classifier: 168,569 augmented training images from 354 slides | MaxViT classifier 118.7M (computed); YOLOX variant/count not specified | supervised YOLOX nucleus detection and ImageNet-initialized MaxViT-base 10-class cell classification | single-cell classification, LSIL+/HSIL+ detection, HPV abnormality stratification, triage |
| 202506 | [PanDerm](#model-panderm-202506) | Nat. Med. | Dermoscopy, clinical, TBP, dermatopathology | ~2.1M unlabeled images across four modalities | 303.3M paper ViT-L/16; 85.8M later Base release (computed) | CAEv2-style masked-image pretraining; downstream linear probing, full fine-tuning or segmentation heads | cancer screening, differential diagnosis, segmentation, longitudinal monitoring, prognosis |
| 202412 | [FMUE](#model-fmue-202412) | Cell Rep. Med. | OCT | 102,468 OCT images | 303.7M total; 0.393M rank-4 LoRA parameters plus task head (computed) | RETFound ViT-L initialization; frozen backbone with query/value LoRA in every attention block | retinal-disease diagnosis, calibrated uncertainty, OOD detection |
| 202309 | [RETFound](#model-retfound-202309) | Nature | CFP, OCT | 1.6M unlabeled retinal images | 303.3M ViT-L/16 encoder (computed) | modality-specific masked autoencoder pretraining followed by supervised task fine-tuning | ocular disease detection and systemic-disease prediction |

## Details

### 2026 additions

<a id="model-robpicker-202611"></a>
<details>
<summary><b>RobPicker</b> — RobPicker: a meta-learning framework for robust identification of macromolecules in cryo-electron tomograms <i>(Nat. Methods 2026-11)</i></summary>

**[RobPicker: a meta-learning framework for robust identification of macromolecules in cryo-electron tomograms](https://www.nature.com/articles/s41592-026-03250-3)**

*Nature Methods* · 2026-11 · [doi:10.1038/s41592-026-03250-3](https://doi.org/10.1038/s41592-026-03250-3)

| | |
| --- | --- |
| **Model** | RobPicker |
| **Model type** | Particle-picking framework |
| **Backbone** | Configurable 3D segmentation network with meta-learning modules and coordinate extraction |
| **Model size** | Configuration dependent; no single verified count |
| **Training / adaptation** | Meta-learning corrects noisy annotations and upweights small or rare particles during segmentation training |
| **Training data** | Annotated cryo-ET datasets D1–D5 and the CZII benchmark; splits vary by benchmark |
| **Downstream tasks** | Macromolecule localization and particle picking |
| **Modalities** | `Cryo-electron tomography` |
| **Code** | [https://github.com/RobPicker/CryoET-RobPicker](https://github.com/RobPicker/CryoET-RobPicker) |
| **Reproducibility code** | [https://doi.org/10.5281/zenodo.22261457](https://doi.org/10.5281/zenodo.22261457) |

> **Verification note:** The official example uses a ResNet-34 configuration. Treat benchmark-specific backbones and scores separately; Fig. 2 uses F1, whereas the CZII comparison in Fig. 3 uses F4.

</details>

<a id="model-retime-202611"></a>
<details>
<summary><b>RetiME</b> — Re-timing mortality risk through individualized modelling of lifespan trajectories <i>(Nat. Biomed. Eng. 2026-11)</i></summary>

**[Re-timing mortality risk through individualized modelling of lifespan trajectories](https://www.nature.com/articles/s41551-026-01822-4)**

*Nature Biomedical Engineering* · 2026-11 · [doi:10.1038/s41551-026-01822-4](https://doi.org/10.1038/s41551-026-01822-4)

| | |
| --- | --- |
| **Model** | RetiME |
| **Model type** | Retinal-image risk prediction system |
| **Backbone** | RetiZero foundation model adapted for annual cumulative mortality probability prediction |
| **Model size** | Not reported for the adapted system |
| **Training / adaptation** | LoRA adapts RetiZero to cumulative mortality targets derived from Gompertz models; predicted curves are used to model individual lifespan trajectories |
| **Training data** | UK Biobank fundus images linked to death-registry outcomes; external evaluation on SEED, UEMS and AREDS |
| **Downstream tasks** | Mortality-risk estimation, ageing trajectories and disease-risk stratification |
| **Modalities** | `Color fundus photography` |
| **Code** | [https://github.com/xt0402/RetiME](https://github.com/xt0402/RetiME) |

> **Verification note:** The released code expects separate RETFound and RetiZero initialization checkpoints. The training targets use linked registry data; the image model takes retinal photographs as input.

</details>

<a id="model-gliotrace-202611"></a>
<details>
<summary><b>GlioTrace</b> — Reconstructing the single-cell spatiotemporal dynamics of glioblastoma invasion <i>(Nat. Commun. 2026-11)</i></summary>

**[Reconstructing the single-cell spatiotemporal dynamics of glioblastoma invasion](https://www.nature.com/articles/s41467-026-78908-9)**

*Nature Communications* · 2026-11 · [doi:10.1038/s41467-026-78908-9](https://doi.org/10.1038/s41467-026-78908-9)

| | |
| --- | --- |
| **Model** | GlioTrace |
| **Model type** | Cell tracking and morphology analysis system |
| **Backbone** | Modular detection and tracking pipeline with a CNN morphology classifier and covariate hidden Markov models |
| **Model size** | No verified system-wide count |
| **Training / adaptation** | Supervised six-class morphology classification with stratified splits and oversampling; tracked cells feed probabilistic transition modeling |
| **Training data** | Morphology dataset: 7,800 manually curated cell images from six patient-derived models, split into train, validation and test |
| **Downstream tasks** | Single-cell tracking, invasion phenotype classification and state-transition analysis |
| **Modalities** | `Time-lapse confocal fluorescence microscopy` |
| **Code** | [https://github.com/Gliomethods/GlioTrace](https://github.com/Gliomethods/GlioTrace) |
| **Data** | [https://doi.org/10.5281/zenodo.21981544](https://doi.org/10.5281/zenodo.21981544) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Cell morphology classifier | overall accuracy | 87% | Five biological classes and one crowded/outlier class |

> **Verification note:** The codebase includes separate analysis components. The Zenodo link provides a subset of the time-lapse image data.

</details>

<a id="model-deepcellmorpho-202610"></a>
<details>
<summary><b>DeepCellMorpho</b> — Advancing morphological profiling with self-supervised learning through comparative insights into representation learning of cellular perturbations <i>(Nat. Methods 2026-10)</i></summary>

**[Advancing morphological profiling with self-supervised learning through comparative insights into representation learning of cellular perturbations](https://www.nature.com/articles/s41592-026-03270-z)**

*Nature Methods* · 2026-10 · [doi:10.1038/s41592-026-03270-z](https://doi.org/10.1038/s41592-026-03270-z)

| | |
| --- | --- |
| **Model** | DeepCellMorpho |
| **Model type** | Collection of pretrained image encoders and comparative benchmark |
| **Backbone** | Multi-channel ViT-B/16 backbone shared across four pretraining approaches |
| **Model size** | No verified count per released variant |
| **Training / adaptation** | Compare DINO self-distillation, MAE and iTPN masked modeling, and hybrid DINOv2 on a shared multi-channel ViT backbone |
| **Training data** | JUMP–Cell Painting: approximately 1.77 million five-channel images covering 119,876 compounds from seven laboratories |
| **Downstream tasks** | Morphological profiling, perturbation retrieval and image-based phenotype representation |
| **Modalities** | `High-content fluorescence microscopy`, `Cell Painting` |
| **Code / weights** | [https://github.com/johnsonandjohnson/DeepCellMorpho](https://github.com/johnsonandjohnson/DeepCellMorpho) |
| **Data** | [https://registry.opendata.aws/cellpainting-gallery/](https://registry.opendata.aws/cellpainting-gallery/) |

> **Verification note:** The public repository provides pretrained feature extractors and inference code. The JUMP–Cell Painting dataset is cpg0016 in the Cell Painting Gallery.

</details>

<a id="model-endorare-202610"></a>
<details>
<summary><b>EndoRare</b> — One-shot synthesis of rare gastrointestinal lesions improves diagnostic accuracy and clinical training <i>(Nat. Commun. 2026-10)</i></summary>

**[One-shot synthesis of rare gastrointestinal lesions improves diagnostic accuracy and clinical training](https://www.nature.com/articles/s41467-026-78492-y)**

*Nature Communications* · 2026-10 · [doi:10.1038/s41467-026-78492-y](https://doi.org/10.1038/s41467-026-78492-y)

| | |
| --- | --- |
| **Model** | EndoRare |
| **Model type** | One-shot image synthesis framework |
| **Backbone** | Language-guided concept disentanglement and latent diffusion generation |
| **Model size** | Not reported for the complete framework |
| **Training / adaptation** | Optimizes a lesion prototype embedding from a reference image and varies non-diagnostic attributes to generate diverse examples |
| **Training data** | One reference endoscopy image per synthesis example; evaluation spans four rare lesion types |
| **Downstream tasks** | Rare-lesion image synthesis, downstream diagnostic augmentation and exploratory reader training |
| **Modalities** | `Gastrointestinal endoscopy` |
| **Code** | [https://github.com/Jia7878/EndoRare](https://github.com/Jia7878/EndoRare) |

> **Verification note:** The one-shot input describes the lesion adaptation stage. The public code also exposes a separate diffusion fine-tuning branch. The reader study evaluates image-level recognition.

</details>

<a id="model-autonomous-liver-ultrasound-robot-202610"></a>
<details>
<summary><b>Autonomous liver ultrasound robot</b> — A lightweight portable ultrasound robot for autonomous liver sonography <i>(Nat. Commun. 2026-10)</i></summary>

**[A lightweight portable ultrasound robot for autonomous liver sonography](https://www.nature.com/articles/s41467-026-79007-5)**

*Nature Communications* · 2026-10 · [doi:10.1038/s41467-026-79007-5](https://doi.org/10.1038/s41467-026-79007-5)

| | |
| --- | --- |
| **Model** | Autonomous liver ultrasound robot |
| **Model type** | AI-guided ultrasound acquisition system |
| **Backbone** | Image, probe-pose and contact-force fusion with a conditional diffusion action generator |
| **Model size** | Not reported for the complete control policy |
| **Training / adaptation** | Imitation learning from sonographer trajectories; conditional diffusion predicts multi-step probe poses and force commands |
| **Training data** | 641 expert demonstrations across four standard planes, comprising 186,700 image–pose–force triplets |
| **Downstream tasks** | Autonomous acquisition of standard liver sonography planes |
| **Modalities** | `B-mode ultrasound` |
| **Code** | [https://github.com/Lthinker/Expert-level-liver-ultrasoud-robot](https://github.com/Lthinker/Expert-level-liver-ultrasoud-robot) |

> **Verification note:** Independent clinical evaluation covered 121 participants at two sites (102 healthy participants and 19 patients). The human-participant raw data are restricted.

</details>

<a id="model-etsam-202610"></a>
<details>
<summary><b>ETSAM</b> — ETSAM: effectively segmenting cell membranes in cryo-electron tomograms <i>(Nat. Commun. 2026-10)</i></summary>

**[ETSAM: effectively segmenting cell membranes in cryo-electron tomograms](https://www.nature.com/articles/s41467-026-77962-7)**

*Nature Communications* · 2026-10 · [doi:10.1038/s41467-026-77962-7](https://doi.org/10.1038/s41467-026-77962-7)

| | |
| --- | --- |
| **Model** | ETSAM |
| **Model type** | Cell-membrane segmentation model |
| **Backbone** | Two-stage SAM2.1 Base+ adaptation for serial tomogram slices |
| **Model size** | No verified count for the full two-stage system |
| **Training / adaptation** | Initialize both stages from SAM2.1 Base+ and fine-tune for membrane segmentation using consecutive tomogram slices |
| **Training data** | Training: 83 experimental and 28 PolNet-simulated tomograms; independent test: 17 experimental tomograms |
| **Downstream tasks** | Cell-membrane segmentation in cryo-electron tomograms |
| **Modalities** | `Cryo-electron tomography` |
| **Code** | [https://github.com/jianlin-cheng/ETSAM](https://github.com/jianlin-cheng/ETSAM) |
| **Weights** | [https://doi.org/10.5281/zenodo.17571925](https://doi.org/10.5281/zenodo.17571925) |

> **Verification note:** The published checkpoints correspond to the two stages. Component and system parameter counts require separate verification.

</details>

<a id="model-fast-monalisa-resolft-202610"></a>
<details>
<summary><b>Fast-MoNaLISA / RESOLFT</b> — Time-lapse RESOLFT nanoscopy empowered by deep learning <i>(Nat. Commun. 2026-10)</i></summary>

**[Time-lapse RESOLFT nanoscopy empowered by deep learning](https://www.nature.com/articles/s41467-026-78580-z)**

*Nature Communications* · 2026-10 · [doi:10.1038/s41467-026-78580-z](https://doi.org/10.1038/s41467-026-78580-z)

| | |
| --- | --- |
| **Model** | Fast-MoNaLISA / RESOLFT |
| **Model type** | Denoising and sparse-acquisition reconstruction workflow |
| **Backbone** | Hierarchical DivNoising denoiser and a separate upsampling network for Fast-MoNaLISA |
| **Model size** | Configuration dependent; no verified single count |
| **Training / adaptation** | HDN variants restore low-signal images; the upsampling network learns to reconstruct sparse scans using single-frame or temporal context |
| **Training data** | Task-specific fluorescence microscopy recordings; sparse inputs for upsampling derived from densely sampled reference images |
| **Downstream tasks** | Low-light denoising and faster live-cell time-lapse reconstruction |
| **Modalities** | `Live-cell fluorescence nanoscopy` |
| **Code** | [https://github.com/GuillaumeMinet/LISAI-resolft](https://github.com/GuillaumeMinet/LISAI-resolft) |
| **Weights / example data** | [https://doi.org/10.5281/zenodo.22877255](https://doi.org/10.5281/zenodo.22877255) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Reduced-light RESOLFT | time-lapse duration | Up to about 5× longer | Denoising demonstration |
| Fast-MoNaLISA | acquisition speed | Up to 4× | Sparse-scan reconstruction demonstration |

> **Verification note:** The two reported gains describe separate experiments. The archive includes training data, trained models and the data presented in the paper.

</details>

<a id="model-visionary-ai-202610"></a>
<details>
<summary><b>Visionary AI</b> — Decoding systemic vascular health and hypertensive disorders in pregnancy through retinal imaging and Visionary AI <i>(Nat. Biotechnol. 2026-10)</i></summary>

**[Decoding systemic vascular health and hypertensive disorders in pregnancy through retinal imaging and Visionary AI](https://www.nature.com/articles/s41587-026-03303-0)**

*Nature Biotechnology* · 2026-10 · [doi:10.1038/s41587-026-03303-0](https://doi.org/10.1038/s41587-026-03303-0)

| | |
| --- | --- |
| **Model** | Visionary AI |
| **Model type** | Interpretable retinal vascular risk prediction system |
| **Backbone** | Dedicated vessel segmentation network, graph-based vascular feature extraction and risk-prediction ensemble |
| **Model size** | Not reported for the complete system |
| **Training / adaptation** | Segment retinal vessels, extract topological and geometric graph features, and fit a stability-optimized ensemble for risk prediction |
| **Training data** | Development cohort: 1,267 pregnancies; independent external validation at NYU |
| **Downstream tasks** | Early risk prediction for preeclampsia and hypertensive disorders of pregnancy |
| **Modalities** | `Ultrawidefield fundus photography` |
| **Code** | [https://github.com/Shenhav-Lab/Visionary-AI-HDP](https://github.com/Shenhav-Lab/Visionary-AI-HDP) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Independent external cohort | Preeclampsia AUROC / average precision | 0.81 / 0.68 | Model transferred without retraining |

> **Verification note:** The linked repository is the analysis code identified by the paper. The scope of the released vessel-segmentation weights has not been verified.

</details>

<a id="model-ai4ab-202609"></a>
<details>
<summary><b>AI4AB</b> — Deep learning recognises antibiotic modes of action from brightfield images <i>(Nat. Commun. 2026-09)</i></summary>

**[Deep learning recognises antibiotic modes of action from brightfield images](https://www.nature.com/articles/s41467-026-76355-0)**

*Nature Communications* · 2026-09 · Daniel Krentzel & Christophe Zimmer · [doi:10.1038/s41467-026-76355-0](https://doi.org/10.1038/s41467-026-76355-0)

| | |
| --- | --- |
| **Model** | AI4AB |
| **Model type** | Supervised image classifier for bacterial phenotypic profiling (not a foundation model) |
| **Backbone** | EfficientNet-B0 convolutional backbone; each 2,160×2,160-pixel field of view is split into nine tiles that share the same filters, and tile embeddings are aggregated (avg-pool, 1,280-dimensional features) before the classifier |
| **Model size** | **5,444,029 parameters (5.44M)**, counted from the official released safetensors weight metadata for the brightfield, single-channel, 89-class configuration. |
| **Training / adaptation** | Supervised fine-tuning of an **ImageNet-pretrained EfficientNet-B0** from brightfield image tiles, using cross-entropy over the 89 drug–concentration classes. Each field of view is split into nine tiles processed by the shared backbone; the 1,280-dimensional tile embeddings are averaged before the classifier. No fluorescent channels are required for the headline brightfield model. |
| **Training data** | Four 96-well plates of *Escherichia coli* exposed to 22 reference antibiotics at 0.125×, 0.25×, 0.5× and 1× IC50 plus a DMSO control (89 classes). Fields of view are 2,160×2,160 pixels (139.32×139.32 µm) acquired with a 63× water-immersion objective; the four independently grown biological-replicate plates with randomised layouts are used in cross-validation, with three for training and one held out for testing per split. In the data-efficiency experiment, the model retains mode-of-action information with as few as **eight images per treatment condition**. |
| **Downstream tasks** | Distinguishing individual antibiotic treatments, detecting drug exposure at subinhibitory concentrations, assigning unseen drugs to a known mode of action, flagging compounds with a novel mode of action, and embedding-based phenotypic comparison for antibiotic discovery |
| **Modalities** | `brightfield microscopy`, `high-content screening` |
| **Code** | [github.com/krentzd/ai4ab](https://github.com/krentzd/ai4ab) |
| **Code / models** | [Zenodo software record](https://doi.org/10.5281/zenodo.22093635) |
| **Weights** | [huggingface.co/krentzd/ai4ab](https://huggingface.co/krentzd/ai4ab) |
| **Data** | [BioImage Archive S-BIAD1851](https://www.ebi.ac.uk/biostudies/BioImages/studies/S-BIAD1851) · [Zenodo embeddings, predictions and source data](https://doi.org/10.5281/zenodo.20529251) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Brightfield-only, four held-out plate splits | well-level mode-of-action accuracy | 95.7% ± 3.6% | Mean ± standard deviation, Fig. 3c |
| Unseen-drug leave-one-compound-out evaluation | k-NN mode-of-action accuracy at IC50 | 75.0 ± 4.1% | mode of action represented by at least one training compound |
| Novel mode-of-action detection | AUC | 0.75–0.94 | five of six modes of action; PBP3 is the exception (0.38) |

> **Verification note:** Architecture, training design and performance were checked against the final Nature Communications article and supplementary information. The 5.44M model size comes from the official safetensors metadata, and the official code confirms ImageNet initialisation and nine-tile aggregation. AI4AB is the name used by the authors' official code and weights release; released weights also include *Klebsiella pneumoniae* and multi-channel variants.

</details>

<a id="model-sfibai-202608"></a>
<details>
<summary><b>SFibAI</b> — Deep learning for precision grading of Schistosoma japonicum-induced liver fibrosis in ultrasound images <i>(Nat. Commun. 2026-08)</i></summary>

**[Deep learning for precision grading of Schistosoma japonicum-induced liver fibrosis in ultrasound images](https://www.nature.com/articles/s41467-026-76287-9)**

*Nature Communications* · 2026-08 · Ziyang Xu & Tieyong Zeng · [doi:10.1038/s41467-026-76287-9](https://doi.org/10.1038/s41467-026-76287-9)

| | |
| --- | --- |
| **Model** | SFibAI |
| **Model type** | Ordinal ultrasound image-grading system for liver fibrosis (not a foundation model) |
| **Backbone** | ResNet-50 (official default) with the final fully connected layer replaced by a 36-unit ordinal output head |
| **Model size** | **Not reported.** The official implementation defaults to a ResNet-50 backbone with a 36-unit output head, but neither the article material reviewed nor the repository states a parameter count, and the manuscript checkpoint is not released. |
| **Training / adaptation** | Supervised end-to-end training of the ResNet-50 ordinal head with a hybrid loss combining local KL divergence over soft ordinal labels, MSE of the expected clinical score and a clinical-boundary penalty (weights 1.0/0.02/0.02); AdamW at 1e-4 for 120 epochs, batch 32, StepLR (step 15, gamma 0.6), optional mixed precision and distributed training. Augmentation includes gamma correction, horizontal flip, HSV saturation/value jitter, RGB contrast/brightness, Gaussian noise and class-frequency-aware ROI random crops (3–10 per annotated training image). |
| **Training data** | Multicentre cohort of **9,588 participants and 167,702 ultrasound images** from 20 centres, 26 B-mode devices and 10 endemic counties. The participant-level split contains **8,629 participants / 150,891 training images** and **959 participants / 16,811 independent test images**, labelled on a 36-level ordinal scale (0.0–3.5) mapping to F0–F3. The full dataset is not redistributed; 500 pre-segmented sample images are released. |
| **Downstream tasks** | Fine-grained fibrosis-score grading on a 36-level 0.0–3.5 scale, mapping to the four clinical grades F0–F3, for scalable ultrasound screening and follow-up; a deployable build runs on Windows and Android devices in under 400 ms per image |
| **Modalities** | `ultrasound`, `liver fibrosis` |
| **Code** | [github.com/StatXzy7/SFibAI](https://github.com/StatXzy7/SFibAI) |
| **Data** | [500 pre-segmented sample images](https://github.com/StatXzy7/SFibAI/tree/main/data/seg_samples_500); the full multicentre dataset is not redistributed |
| **Reproducibility code** | [archived release on Zenodo](https://doi.org/10.5281/zenodo.20628823) |
| **Weights** | Not publicly released; the manuscript checkpoint is not included in the repository |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Independent multicentre test set | predictions within 0.5 grades | 93.9% | 16,811 held-out images |
| Independent multicentre test set | mean absolute error | 0.116 | 36-level 0.0–3.5 scale |
| Deployed Windows/Android build | inference time | < 400 ms per image | reported in the article abstract |

> **Verification note:** Scope, first-online date, participant-level split, training procedure and performance were checked against the final Nature Communications article, supplementary information and official code. Model size is not reported and the manuscript checkpoint is not released, so no parameter count is inferred. SFibAI is the name used by the official repository.

</details>

<a id="model-retfound-age-model-202608"></a>
<details>
<summary><b>RETFound age model</b> — Deep learning aging marker from retinal images unveils sex-specific clinical and genetic signatures <i>(Nat. Commun. 2026-08)</i></summary>

**[Deep learning aging marker from retinal images unveils sex-specific clinical and genetic signatures](https://www.nature.com/articles/s41467-026-77102-1)**

*Nature Communications* · 2026-08 · Olga Trofimova & Sven Bergmann · [doi:10.1038/s41467-026-77102-1](https://doi.org/10.1038/s41467-026-77102-1)

| | |
| --- | --- |
| **Model** | No separate model name stated; RETFound ViT-L/16 fine-tuned for retinal age prediction |
| **Model type** | Retinal-image age-regression model used as an aging biomarker (fine-tuned foundation model) |
| **Backbone** | RETFound ViT-L/16 (masked-autoencoder colour-fundus checkpoint) with global average pooling and a single continuous-output regression head |
| **Model size** | **303,301,632 parameters (303.3M)** for the RETFound ViT-L/16 encoder, counted from the official RETFound implementation; the single-output regression head is additional and no total for the fine-tuned model is reported. |
| **Training / adaptation** | End-to-end fine-tuning of the RETFound ViT-L/16 colour-fundus checkpoint for continuous age regression with an L1 loss, AdamW and layer-wise learning-rate decay (0.65), 224×224 ImageNet-normalised inputs, RandomResizedCrop and rotation augmentation, and 50 epochs with warm-up and cosine decay. Participant-level five-fold cross-validation uses 60% training, 20% validation and 20% testing per rotation; combined, female and male cohorts yield 15 models. Eye-level and fold predictions are averaged and regression-to-the-mean bias is corrected before computing retinal age gap. |
| **Training data** | **130,360 UK Biobank colour-fundus images from 71,343 participants**, including sex-stratified, age-matched female and male cohorts (32,918 participants each; 0.1-year caliper). External validation uses **10,354 images from 4,757 Rotterdam Study participants**. Both datasets are access-restricted and are not redistributed. |
| **Downstream tasks** | Chronological age prediction from colour fundus images, retinal age gap computation, association with cardiometabolic traits, inflammation, cognitive performance, all-cause mortality, dementia, cancer and incident cardiovascular disease, genome-wide association of the retinal age gap, sex-specific comparison, and model attention/saliency analysis |
| **Modalities** | `color fundus photography` |
| **Code** | [github.com/ot710/retinal-age](https://github.com/ot710/retinal-age) |
| **Implementation** | [official RETFound repository](https://github.com/rmaphoh/RETFound) |
| **Reproducibility code** | [archived release on Zenodo](https://doi.org/10.5281/zenodo.21877477) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| UK Biobank, image level (130,360 images) | MAE / r / R² | 2.99 years / 0.88 / 0.78 | five-fold out-of-fold predictions |
| UK Biobank, participant level (71,343 participants) | MAE / r / R² | 2.85 years / 0.90 / 0.80 | eye-level predictions averaged per participant |
| Rotterdam Study, image level (10,354 images) | MAE / r / R² | 3.58 years / 0.83 / 0.61 | external validation |
| Rotterdam Study, participant level (4,757 participants) | MAE / r / R² | 3.35 years / 0.85 / 0.66 | external validation; eye-level predictions averaged |

> **Verification note:** Scope, first-online date, cohort construction, training procedure and internal/external performance were checked against the final Nature Communications article, supplementary information and official repository. No separate model name is stated, so this entry is labelled descriptively. The 303.3M count is for the RETFound encoder and was reproduced from the official implementation; the regression head is additional and fine-tuned checkpoints are not released.

</details>

<a id="model-virtues-202608"></a>
<details>
<summary><b>VirTues</b> — A virtual-tissue foundation model for spatial proteomics <i>(Nature 2026-08)</i></summary>

**[The Virtual Tissues foundation model resolves spatial proteomics across scales](https://www.nature.com/articles/s41586-026-10884-y)**

*Nature* · 2026-08 · [Bunne Lab](https://github.com/bunnelab) · [doi:10.1038/s41586-026-10884-y](https://doi.org/10.1038/s41586-026-10884-y)

| | |
| --- | --- |
| **Model** | VirTues |
| **Model type** | Foundation model for highly multiplexed tissue imaging and spatial proteomics |
| **Backbone** | Purpose-built Vision Transformer with factorized marker and spatial attention; ESM-2 protein representations encode marker identity |
| **Model size** | **43,374,656 parameters (43.4M)**, verified from the official Hugging Face safetensors metadata |
| **Training / adaptation** | Masked-autoencoding objective over marker-by-space tissue tensors. Pretraining masks individual measurements and larger marker/niche structures, then reconstructs the missing marker intensities. Downstream use includes prompting, retrieval, linear/readout models and task-specific analyses rather than one universal fine-tuning recipe. |
| **Training data** | Core pretraining corpus: **15 imaging mass cytometry cohorts, 3,102 patients and 146 markers**. The extended study covers 32 cohorts across IMC, CODEX, Orion and MIBI, representing **more than 5,100 patients and 239 markers**. |
| **Downstream tasks** | Missing-marker reconstruction and virtual staining; cell segmentation and typing; tissue-niche annotation; cross-cohort tissue and patient retrieval; survival and treatment-response biomarker discovery; patient stratification |
| **Modalities** | `IMC`, `CODEX`, `Orion`, `MIBI`, `multiplex tissue imaging`, `spatial proteomics` |
| **Code** | [github.com/bunnelab/virtues](https://github.com/bunnelab/virtues) |
| **Weights** | [huggingface.co/bunnelab/virtues](https://huggingface.co/bunnelab/virtues) |

> **Scope note:** VirTues overlaps computational pathology, but it fits this page because its primary inputs are multiplex biomedical tissue images and spatial-proteomic marker maps, and its core tasks include image reconstruction, segmentation and spatial image analysis.

</details>

<a id="model-retina4ird-202607"></a>
<details>
<summary><b>Retina4IRD</b> — Inherited retinal disease diagnosis and clinician decision support <i>(Nat. Med. 2026-07)</i></summary>

**[AI-based clinician decision support system for diagnosis of inherited retinal diseases: a multicenter, randomized trial](https://www.nature.com/articles/s41591-026-04545-w)**

*Nature Medicine* · 2026-07 · [Huixun Jia](https://orcid.org/0000-0001-9341-5587) & [Xiaodong Sun](https://orcid.org/0000-0001-5015-0945) · [doi:10.1038/s41591-026-04545-w](https://doi.org/10.1038/s41591-026-04545-w)

| | |
| --- | --- |
| **Model** | Retina4IRD |
| **Model type** | Clinical AI decision-support system |
| **Backbone** | ViT-L/16 image models for color fundus photography and OCT; the released implementation combines image predictions with clinical metadata using an ensemble/stacking model |
| **Model size** | **303,319,057 parameters (303.3M) per CFP or OCT image model**, computed from the official `vit_large_patch16` definition and 17-class configuration. The separate stacking model is not included because its serialized estimator was not independently counted. |
| **Training / adaptation** | Vision Transformer initialized from RETFound and fine-tuned for 17 genotype categories; CFP and OCT image predictions can be combined with patient metadata |
| **Training data** | Development stage: **1,137 patients and 2,197 eyes** across training, validation and internal testing. The complete development-plus-external evaluation population contains **1,843 genetically confirmed patients and 3,376 eyes** across China, South Korea and Poland; that larger number is not a training-only count. |
| **Downstream tasks** | Prediction of 17 genotype categories; top-k genetic diagnosis before genetic testing; clinician decision support; downstream management planning |
| **Modalities** | `color fundus photography`, `OCT`, `clinical metadata` |
| **Code** | [github.com/zycl2001/Retina4IRD](https://github.com/zycl2001/Retina4IRD) |
| **Weights** | [huggingface.co/zycl2001/Retina4IRD](https://huggingface.co/zycl2001/Retina4IRD) |
| **Data** | [Zenodo minimum dataset](https://zenodo.org/records/20489924); full clinical data require a material transfer agreement |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Internal validation | top-5 prediction accuracy | 90.4% | 95% CI 89.6–91.2% |
| External validation | top-5 prediction accuracy | 85.6% | 95% CI 85.0–86.3% |
| Randomized trial | top-5 genetic accuracy | 88.5% vs 67.3% | Retina4IRD-assisted specialist vs specialist alone; 295 participants in final analysis |

> **Verification note:** The parameter count is reproduced from the official released architecture/configuration, not stated by the paper. The cohort totals are separated so the full evaluation population is not mislabeled as training data.

</details>

<a id="model-mllm-edr-202607"></a>
<details>
<summary><b>MLLM-EDR</b> — Automatic esophagogastroduodenoscopy diagnosis and reporting <i>(Nat. Commun. 2026-07)</i></summary>

**[Bootstrapping multimodal large language model with medical knowledge for automatic esophagogastroduodenoscopy diagnosis and reporting](https://www.nature.com/articles/s41467-026-75377-y)**

*Nature Communications* · 2026-07 · Miaojing Shi & [Shuchang Xu](https://orcid.org/0000-0003-3170-2278) · [doi:10.1038/s41467-026-75377-y](https://doi.org/10.1038/s41467-026-75377-y)

| | |
| --- | --- |
| **Model** | MLLM-EDR |
| **Model type** | Medical multimodal large-language-model system |
| **Backbone** | CLIP/MedCLIP vision and text encoders; temporal adaptive pooling; one self-attention layer and three visual–text cross-attention blocks; an OPT-2.7B language decoder in the official software implementation; linear mucosa and disease heads |
| **Model size** | **At least 2.7B parameters** from the named OPT-2.7B decoder alone. The exact full-system total, including CLIP encoders, fusion blocks and heads, is not reported and cannot be reproduced without the authors' private local checkpoints. |
| **Training / adaptation** | Multitask learning with expert-verified GPT-4-assisted medical descriptions, diagnostic classification and vision–text alignment objectives. The official code trains the vision encoder, freezes the CLIP text encoder, and adapts the frozen OPT-2.7B decoder with rank-16 LoRA on attention and feed-forward projections. |
| **Training data** | **4,461 participants**, **203,838 EGD images**, and **4,461 reports** from four hospitals. The primary TJ-EGD dataset contains 118,802 images and 2,631 participants, split 70:30 at the participant level for training and internal testing. The other hospital cohorts and prospective dataset were used for evaluation. |
| **Downstream tasks** | Eight-site anatomical recognition; six-type gastric-mucosa classification; diagnosis of 19 gastrointestinal diseases; EGD report generation; video-level clinical assistance |
| **Modalities** | `endoscopy images`, `clinical reports`, `medical text` |
| **Code** | [Zenodo software record](https://doi.org/10.5281/zenodo.21023152) |
| **Weights** | Not publicly released |
| **Data** | Available by request under the restrictions described in the paper |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Nineteen GI diseases | average diagnostic accuracy | 0.882 | compared with 0.720 for evaluated AI baselines and 0.784 for junior endoscopists |
| Report generation | completeness and facticity | senior-endoscopist level | reported by the authors; no single aggregate number is stated in the abstract |
| Model-only generation | report generation time | 13.48 seconds | Average generation time for MLLM-EDR |
| AI-assisted clinical workflow | diagnosis and reporting time | 30.03 seconds | Includes endoscopist review; compared with about 7 minutes for manual reporting |

</details>

<a id="model-aioc-202606"></a>
<details>
<summary><b>AIOC</b> — Fetal orofacial-cleft detection and medical education <i>(Nat. Commun. 2026-06)</i></summary>

**[Artificial intelligence for detecting fetal orofacial clefts and advancing medical education](https://www.nature.com/articles/s41467-026-74119-4)**

*Nature Communications* · 2026-06 · [Yuanji Zhang](https://orcid.org/0000-0002-5398-7588) & [Dong Ni](https://orcid.org/0000-0002-9146-6003) · [doi:10.1038/s41467-026-74119-4](https://doi.org/10.1038/s41467-026-74119-4)

| | |
| --- | --- |
| **Model** | AIOC |
| **Model type** | Clinical ultrasound diagnostic and educational AI system |
| **Backbone** | Dual-branch system: YOLOX structure-detection branch plus a Mamba-Inspired Linear Attention (MILA) classification branch; an LSTM models relationships between global and local structural features |
| **Model size** | **12,659,177 parameters** in the released detector and **20,598,244 parameters** in the released four-view classifier, counted from the official ONNX initializers on Zenodo. |
| **Training / adaptation** | Supervised multitask training for rotated-box structure detection and four-view classification, followed by expert-knowledge-based case-level diagnosis. No external pretraining is reported. |
| **Training data** | **45,139 ultrasound images** from **9,215 fetuses** across **22 hospitals**. Internal OC-6000: 28,994 images from 6,010 fetuses, split 80/10/10 by case. External OC-3000: 15,848 images from 3,168 fetuses. OC-Early: 297 images from 37 fetuses. |
| **Downstream tasks** | Detection of five key structures; classification of four ultrasound views; Control/cleft lip/cleft lip-and-palate diagnosis; assistance for junior radiologists; AI-supported clinical education |
| **Modalities** | `fetal ultrasound` |
| **Code / models** | [Zenodo](https://doi.org/10.5281/zenodo.18805366) |
| **Data** | Patient data are restricted; access requests are reviewed by participating institutions |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| OC-6000 internal test | sensitivity / specificity | 93.67% / 98.59% | average AUC 95.57% |
| OC-3000 external test | sensitivity / specificity | 98.33% / 98.99% | average AUC 98.52% |
| Junior radiologists with AIOC | sensitivity | 96.09% | improvement of 6.18 percentage points over unassisted junior radiologists |

</details>

<a id="model-mousemapper-202605"></a>
<details>
<summary><b>MouseMapper</b> — Whole-body cellular and structural mapping with 3D microscopy <i>(Nature 2026-05)</i></summary>

**[A deep-learning framework reveals whole-body perturbations at cell level](https://www.nature.com/articles/s41586-026-10535-2)**

*Nature* · 2026-05 · Doris Kaltenecker & Ali Ertürk · [doi:10.1038/s41586-026-10535-2](https://doi.org/10.1038/s41586-026-10535-2)

| | |
| --- | --- |
| **Model** | MouseMapper |
| **Model type** | Modular whole-body 3D image-analysis framework |
| **Backbone** | Nerve-Module and Immune-Module based on VesselFM; Tissue-Module uses 3D U-Net models trained through nnU-Net; graph extraction follows segmentation |
| **Model size** | **31,420,554 parameters (31.4M)** for the published VesselFM-style MONAI DynUNet configuration, computed from the official code. Tissue/organ nnU-Net models are generated from dataset-specific plans, so no single additional count is valid. |
| **Training / adaptation** | Supervised learning from VR annotations. Nerve-Module fine-tunes VesselFM with Learning without Forgetting and KL-divergence distillation. Immune-Module freezes the VesselFM encoder and fine-tunes its decoder. Organ and tissue models are supervised 3D U-Nets. |
| **Training data** | Nerves: 84 annotated 300³ subvolumes plus 8 approximately 1,000³ subvolumes. Immune cells: five 256³ annotated volumes cropped into forty 128³ training patches. Organs: 27 organs in 12 whole-body scans (8 train, 4 test). Tissues: 387 final samples with about 2B adipose and 2B muscle voxels. |
| **Downstream tasks** | Peripheral-nerve segmentation and quantification; immune-cell and cluster segmentation; mapping of 31 organs and tissues; whole-body disease-perturbation analysis |
| **Modalities** | `3D light-sheet fluorescence microscopy`, `vDISCO`, `whole-body mouse imaging` |
| **Code** | [github.com/erturklab/mouseMapper](https://github.com/erturklab/mouseMapper) |
| **Interactive data** | [MouseMapper atlas](https://discotechnologies.org/MouseMapper/) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| Nerve segmentation | voxel Dice | 0.7494 | fine-tuned VesselFM |
| Cross-condition nerve segmentation | voxel Dice | 0.6916–0.7143 | different labels, imaging conditions, scales, and species |
| Immune-cell segmentation | voxel Dice | 0.7878 | compared with 0.2140–0.5468 for evaluated alternatives |

</details>

<a id="model-microsplit-202605"></a>
<details>
<summary><b>MicroSplit</b> — Semantic unmixing of fluorescence microscopy data <i>(Nat. Methods 2026-05)</i></summary>

**[MicroSplit: semantic unmixing of fluorescent microscopy data](https://www.nature.com/articles/s41592-026-03082-1)**

*Nature Methods* · 2026-05 · [Ashesh Ashesh](https://orcid.org/0000-0003-3778-0576) & Florian Jug · [doi:10.1038/s41592-026-03082-1](https://doi.org/10.1038/s41592-026-03082-1)

| | |
| --- | --- |
| **Model** | MicroSplit |
| **Model type** | Task-specific computational microscopy model; not a foundation model |
| **Backbone** | Variational Splitting Encoder–Decoder using lateral context; architecture resembles a hierarchical VAE / Ladder-VAE but predicts separated structures rather than reconstructing its input |
| **Model size** | **Task/configuration dependent; not reported.** Each 2D/3D task has a dedicated model whose target-channel count, input size, multiscale context and convolution strides can differ. |
| **Training / adaptation** | Supervised semantic unmixing from target channels with co-learned denoising; variational posterior sampling enables calibrated uncertainty/error maps. Each unmixing task requires a dedicated model; no external pretraining is reported. |
| **Training data** | Fourteen publicly downloadable named microscopy datasets. Evaluated on **24 2D** and **6 3D** semantic-unmixing tasks, plus six additional tasks in the supplementary material. The paper does not report one aggregate training-image count. |
| **Downstream tasks** | Separation of two, three, or four superimposed fluorescence structures; denoising; uncertainty estimation; structured-artifact removal; reduced channel count, acquisition time, and light exposure |
| **Modalities** | `2D fluorescence microscopy`, `3D fluorescence microscopy` |
| **Implementation** | [CAREamics MicroSplit API](https://careamics.github.io/latest/reference/careamics/config/algorithms/microsplit_algorithm_config/) |
| **Reproducibility code** | [github.com/CAREamics/MicroSplit-reproducibility](https://github.com/CAREamics/MicroSplit-reproducibility) |
| **Original research code** | [github.com/juglab/MicroSplit](https://github.com/juglab/MicroSplit) |

**Reported performance**

| Benchmark | Metric | Value | Note |
| --- | --- | --- | --- |
| All evaluated unmixing tasks | average PSNR | 32.53 | aggregate reported by the authors |
| All evaluated unmixing tasks | average MicroMS-SSIM | 0.886 | microscopy-adapted structural similarity metric |
| Task coverage | evaluated tasks | 24 2D + 6 3D | six further tasks are reported in the supplementary material |

</details>

<a id="model-octcube-m-202604"></a>
<details>
<summary><b>OCTCube-M</b> — A three-dimensional multi-modal foundation model for optical coherence tomography <i>(Nat. Biomed. Eng. 2026-04)</i></summary>

**[A three-dimensional multi-modal foundation model for optical coherence tomography](https://www.nature.com/articles/s41551-026-01662-2)**

*Nature Biomedical Engineering* · 2026-04 · [doi:10.1038/s41551-026-01662-2](https://doi.org/10.1038/s41551-026-01662-2)

| | |
| --- | --- |
| **Model** | OCTCube-M |
| **Model type** | Retinal imaging foundation-model family |
| **Backbone** | 3D OCT encoder with contrastive alignment to 2D retinal modalities in OCTCube-IR and OCTCube-EF |
| **Model size** | No verified count per released variant |
| **Training / adaptation** | Pretrain base OCTCube on volumetric OCT; use COEP contrastive learning to align OCT with infrared and other en face images |
| **Training data** | OCTCube: 26,605 OCT volumes (1.62M slices); IR and EF variants use additional paired retinal images |
| **Downstream tasks** | Retinal disease prediction, cross-modality retrieval and geographic atrophy progression |
| **Modalities** | `3D OCT`, `En face retinal imaging` |
| **Code** | [https://github.com/ZucksLiu/OCTCubeM](https://github.com/ZucksLiu/OCTCubeM) |
| **Weights** | [https://huggingface.co/zucksliu/OCTCubeM](https://huggingface.co/zucksliu/OCTCubeM) |

> **Verification note:** OCTCube-IR uses 26,685 OCT–infrared pairs. OCTCube-EF uses more than 4M OCT slices and 400,000 en face images. The public weights are for base OCTCube; OCTCube-EF access is restricted.

</details>

<a id="model-fluoresfm-202603"></a>
<details>
<summary><b>FluoResFM</b> — Multi-task fluorescence microscopy image restoration <i>(Nat. Commun. 2026-03)</i></summary>

**[A foundation model for multi-task cross-distribution restoration of fluorescence microscopy images](https://www.nature.com/articles/s41467-026-70307-4)**

*Nature Communications* · 2026-03 · [Qiqi Lu](https://orcid.org/0000-0001-6066-0690) & [Shenghua Cheng](https://orcid.org/0000-0003-3527-3845) · [doi:10.1038/s41467-026-70307-4](https://doi.org/10.1038/s41467-026-70307-4)

| | |
| --- | --- |
| **Model** | FluoResFM |
| **Model type** | Fluorescence-microscopy image-restoration foundation model |
| **Backbone** | Text-conditioned U-Net with residual blocks and text–image fusion blocks at every scale; cross-attention injects task, structure, and imaging-condition prompts encoded by BiomedCLIP |
| **Model size** | **683,650,561 parameters (683.7M)** in the restoration U-Net, computed from the official training configuration. The frozen external BiomedCLIP text encoder is excluded. The released `in-out` adaptation strategy updates **6,721 parameters**. |
| **Training / adaptation** | Supervised training on paired low/high-quality patches using L1 loss for 700,000 iterations. BiomedCLIP supplies the pretrained text encoder. Adaptation to new tasks uses the official `in-out` strategy, which updates the input block and final output block while freezing the rest of the U-Net. |
| **Training data** | **4,303,086 paired patches**, three restoration tasks, and more than 20 biological structures. Evaluation includes 302 internal and 51 external unseen datasets. |
| **Downstream tasks** | Denoising; deconvolution; ×2 super-resolution; adaptation to 3D restoration, surface projection, isotropic reconstruction, and ×3/×4/×8 super-resolution; preprocessing for cell/organelle segmentation |
| **Modalities** | `fluorescence microscopy`, `text prompts` |
| **Code** | [github.com/qiqi-lu/fluoresfm](https://github.com/qiqi-lu/fluoresfm) · [Zenodo](https://doi.org/10.5281/zenodo.18383925) |
| **Weights / example data** | [Zenodo](https://doi.org/10.5281/zenodo.18382702) |
| **Interactive tool** | [napari-fluoresfm](https://github.com/qiqi-lu/napari-fluoresfm) |

> **Verification note:** Counts are reproduced from the official released code/configuration rather than reported in the article. The 6,721 adapted parameters include the input block and output normalization/convolution block selected by the official `finetune(strategy="in-out")` method.

</details>

### Additional catalogue entries

These earlier records are retained from the existing catalogue and updated here where the paper, supplementary information, official code, configurations, or released weights support a more specific statement.

<a id="model-ultra-202608"></a>
<details>
<summary><b>ULTRA</b> — Ultrarapid deep 3D histology for intraoperative glioma mapping <i>(Cell 2026-08)</i></summary>

**[Ultrarapid deep 3D histology enables intraoperative mapping of glioma infiltration](https://doi.org/10.1016/j.cell.2026.07.026)**

*Cell* · 2026-08 · [Zhijie Liu](https://github.com/Zhijie-Liu) & [Lixue Shi](https://ibs.fudan.edu.cn/ibsen/42/73/c39095a475763/page.htm) · [doi:10.1016/j.cell.2026.07.026](https://doi.org/10.1016/j.cell.2026.07.026)

| | |
| --- | --- |
| **Model** | ULTRA |
| **Model type** | Multistage image-to-image translation and 3D histology analysis pipeline |
| **Backbone** | U-Net-based Poisson diffusion model (PBDM); U-Net-based conditional GAN; modified Stimulated Raman CycleGAN (SRC-GAN); six-layer 3D CNN for tumor segmentation |
| **Model size** | Multi-component pipeline: **29,763,329** parameters in the diffusion U-Net; **1,965,059** in the virtual-staining generator; **11,370,881** in the released lipid-to-protein generator; **28,269,826** in the 3D CNN. Counts are computed from the official default configurations; they must not be summed as one simultaneously executed model. |
| **Training / adaptation** | Self-supervised PBDM; supervised paired conditional GAN; semi-supervised SRC-GAN using paired and unpaired SRH–H&E data; supervised 3D CNN |
| **Training data** | PBDM: high-quality SRS images (count not reported); conditional GAN: 6,000 paired lipid–protein image fields; SRC-GAN: paired and unpaired SRH–H&E images (count not reported); 3D CNN: 20,064 paired histology blocks and labels; clinical validation on brain-tumor tissue from 17 patients |
| **Downstream tasks** | SRS image restoration; lipid-to-protein channel synthesis; virtual H&E staining; 3D nuclear morphometry; glioma subtype characterization; tumor segmentation; intraoperative infiltration-margin mapping |
| **Modalities** | stimulated Raman histology; virtual H&E; 3D histology |
| **Code** | [github.com/Zhijie-Liu/Ultrarapid-Deep-3D-Histology](https://github.com/Zhijie-Liu/Ultrarapid-Deep-3D-Histology) |

</details>

<a id="model-busgen-202604"></a>
<details>
<summary><b>BUSGen</b> — Generative foundation model for breast ultrasound <i>(Nat. Biomed. Eng. 2026-04)</i></summary>

**[A foundation generative model for breast ultrasound image analysis](https://www.nature.com/articles/s41551-026-01639-1)**

*Nature Biomedical Engineering* · 2026-04 · [Haojun Yu](https://scholar.google.com/citations?user=KpnMXvMAAAAJ&hl=en&oi=sra) & [Liwei Wang](https://scholar.google.com/citations?hl=en&user=VZHxoh8AAAAJ)

| | |
| --- | --- |
| **Model** | BUSGen |
| **Model type** | Breast-ultrasound generative foundation model |
| **Backbone** | U-Net denoiser inside a DDPM |
| **Model size** | **Not publicly verifiable.** No parameter count was found in the article material reviewed here, and public code or weights are not available. |
| **Training / adaptation** | Conditional DDPM pretraining for breast-ultrasound generation, conditioned on pathology, lesion location and device type. For downstream BUS-DMs, the pretrained backbone is frozen and LoRA adapters are fine-tuned for task-specific generation. |
| **Training data** | BUS-3.5M: **more than 3.5 million images** from **5,907 examinations**, **4,636 patients** and **3,749 lesions**. |
| **Downstream tasks** | Breast-cancer screening, diagnosis, and prognosis |
| **Modalities** | `breast ultrasound` |
| **Code / weights** | Not publicly released; pretraining code, adaptation code and an online API are available from the authors upon reasonable request |
| **Project page / demo** | [aibus.bio](https://aibus.bio/) |

> **Verification note:** The previous catalogue entry listed approximately 50M parameters, but this count was not found on the official article page reviewed for this draft, so it is omitted pending a citable source. The official aibus.bio site is listed as a project/demo, not as a model repository.

</details>

<a id="model-reti-pioneer-202604"></a>
<details>
<summary><b>Reti-Pioneer</b> — Multidisease detection and risk prediction from retinal imaging <i>(Nat. Med. 2026-04)</i></summary>

**[AI framework for multidisease detection via retinal imaging](https://www.nature.com/articles/s41591-026-04359-w)**

*Nature Medicine* · 2026-04 · Xiayin Zhang & Honghua Yu

| | |
| --- | --- |
| **Model** | Reti-Pioneer |
| **Model type** | Retinal-image multidisease screening and risk-stratification framework |
| **Backbone** | Ensemble of RETFound ViT-L/16, torchvision Swin V2-B and ViM-S/Visual Mamba feature extractors; bilateral-eye features are fused with image-quality scores and ten clinical metadata variables |
| **Model size** | **303,301,632** parameters for the RETFound encoder and **86,905,848** for the Swin V2-B encoder (computed from the official definitions). The ViM-S encoder and disease-specific fusion heads are additional; an exact complete-system total is not reported. |
| **Training / adaptation** | The three pretrained image encoders produce left/right-eye features. Disease-specific quality-aware fusion heads combine those features with fundus-image quality and clinical metadata for binary cross-sectional prediction and 5-/10-year risk prediction. The public training path uses cached encoder features and trains the fusion heads with AdamW. |
| **Training data** | 107,730 color fundus photographs from 53,865 individuals |
| **Downstream tasks** | Cross-sectional detection plus five- and ten-year risk prediction for type 2 diabetes, hypertension, hyperlipidemia, gout, osteoporosis, and thyroid disease |
| **Modalities** | `color fundus photography` |
| **Code** | [github.com/lyhyl/Reti-Pioneer](https://github.com/lyhyl/Reti-Pioneer) |

</details>

<a id="model-ovfm-202603"></a>
<details>
<summary><b>OVFM</b> — Ophthalmic surgical video recognition and navigation <i>(Nat. Biomed. Eng. 2026-03)</i></summary>

**[An ophthalmic video foundation model for surgical recognition and navigation with wet-lab porcine eye validation](https://www.nature.com/articles/s41551-026-01622-w)**

*Nature Biomedical Engineering* · 2026-03 · [Puxun Tu](https://scholar.google.com/citations?user=eluE08oAAAAJ&hl=zh-CN) & Xiaojun Chen

| | |
| --- | --- |
| **Model** | OVFM |
| **Model type** | Ophthalmic surgical-video foundation model |
| **Backbone** | Spatiotemporal Vision Transformer with divided space–time attention; the official repository provides Tiny, Small and Base encoders |
| **Model size** | **121,258,752 (Base)**, **36,233,728 (Small)** and **7,753,920 (Tiny)** encoder parameters, computed from the official no-head inference definitions. |
| **Training / adaptation** | DINO-style teacher–student self-distillation on ophthalmic surgical clips using spatiotemporal encoders. The released downstream fine-tuning scripts load the Base pretraining checkpoint and attach task-specific heads. |
| **Training data** | 1.1 million clips across 144 surgical types |
| **Downstream tasks** | Surgical-step and tool recognition; complication detection; skill assessment; scene and limbus segmentation; nucleus localization |
| **Modalities** | `ophthalmic surgical video` |
| **Code** | [github.com/puxuntu/OVFM](https://github.com/puxuntu/OVFM) |

</details>

<a id="model-cytopathology-202602"></a>
<details>
<summary><b>Autonomous cytopathology pipeline</b> — Whole-slide edge tomography for cervical cytology <i>(Nature 2026-02)</i></summary>

**[Clinical-grade autonomous cytopathology through whole-slide edge tomography](https://www.nature.com/articles/s41586-025-10094-y)**

*Nature* · 2026-02 · [Nao Nitta](https://scholar.google.com/citations?user=T13gRB0AAAAJ&hl=ja) & [Keisuke Goda](https://scholar.google.com/citations?user=gnB9CVgAAAAJ&hl=en)

| | |
| --- | --- |
| **Model** | No single model name stated; multistage autonomous cytopathology pipeline |
| **Model type** | Autonomous cytopathology pipeline using whole-slide edge tomography and CMD-based population analysis |
| **Backbone** | YOLOX nucleus detector; maxvit_base_tf_224 single-cell classifier; CMD-based slide/population analysis |
| **Model size** | **118,706,398 parameters (118.7M)** for the released 10-class MaxViT-base classifier configuration. The YOLOX variant and its parameter count are not specified in the public release, so no detector value is inferred. |
| **Training / adaptation** | Supervised YOLOX training on expert nucleus annotations. The MaxViT-base classifier is initialized with ImageNet-pretrained weights and fully optimized for ten cell classes using weighted cross-entropy and AdamW. |
| **Training data** | YOLOX: **348 images with 242,669 annotated nuclei**. MaxViT: **168,569 augmented training images** derived from **354 whole-slide images**, with 50,222 validation images. Multicentre evaluation involved **1,124 slides**; these evaluation slides are not training data. |
| **Downstream tasks** | Single-cell classification; slide-level LSIL+/HSIL+ detection; HPV-associated abnormality stratification; autonomous cervical-cytology triage |
| **Modalities** | `whole-slide cytology`, `single-cell imaging` |
| **Code** | [Zenodo code record](https://zenodo.org/records/17808303) |

</details>

<a id="model-panderm-202506"></a>
<details>
<summary><b>PanDerm</b> — Multimodal vision foundation model for clinical dermatology <i>(Nat. Med. 2025-06)</i></summary>

**[A multimodal vision foundation model for clinical dermatology](https://www.nature.com/articles/s41591-025-03747-y)**

*Nature Medicine* · 2025-06 · [Siyuan Yan](https://scholar.google.co.uk/citations?user=LGcOLREAAAAJ&hl=en&oi=ao) & [Zongyuan Ge](https://scholar.google.co.uk/citations?user=Q0gUrcIAAAAJ&hl=en&oi=ao)

| | |
| --- | --- |
| **Model** | PanDerm |
| **Model type** | Dermatology vision foundation model |
| **Backbone** | Paper model: ViT-L/16; the later public release also provides a ViT-B/16 checkpoint |
| **Model size** | **303,326,208 parameters (303.3M)** for the paper ViT-L/16 encoder; **85,807,872 (85.8M)** for the later Base release, computed from the official implementation. |
| **Training / adaptation** | CAEv2-style masked-image representation learning across dermoscopy, clinical photography, total-body photography and dermatopathology. Downstream protocols include linear probing, full supervised fine-tuning and task-specific segmentation heads. |
| **Training data** | Approximately 2.1 million unlabelled real-world skin-disease images |
| **Downstream tasks** | Skin-cancer screening; differential diagnosis across many skin conditions; lesion segmentation; longitudinal change monitoring; total-body-photography applications; prognosis prediction |
| **Modalities** | `dermoscopy`, `clinical photography`, `total-body photography`, `dermatopathology` |
| **Code** | [github.com/SiyuanYan1/PanDerm](https://github.com/SiyuanYan1/PanDerm) |

</details>

<a id="model-fmue-202412"></a>
<details>
<summary><b>FMUE</b> — Uncertainty-aware OCT retinal-disease diagnosis <i>(Cell Rep. Med. 2024-12)</i></summary>

**[Enhancing AI reliability: A foundation model with uncertainty estimation for optical coherence tomography-based retinal disease diagnosis](https://doi.org/10.1016/j.xcrm.2024.101876)**

*Cell Reports Medicine* · 2024-12 · [Yuanyuan Peng](https://scholar.google.ca/citations?user=UZGX1XkAAAAJ&hl=ko&oi=sra) & [Haoyu Chen](https://scholar.google.com/citations?hl=en&user=KWbcBucAAAAJ&view_op=list_works&sortby=pubdate)

| | |
| --- | --- |
| **Model** | FMUE |
| **Model type** | OCT foundation model with uncertainty estimation |
| **Backbone** | RETFound ViT-L/16 with rank-4 LoRA matrices inserted into the query and value projections of all 24 attention blocks |
| **Model size** | **303.7M total parameters** (exact count varies slightly with the task head). The LoRA matrices contribute **393,216 trainable parameters**; the classification head is also trainable (for example, 2,050 parameters for a binary head). Counts are computed from the official implementation. |
| **Training / adaptation** | Initialize from RETFound OCT masked-autoencoder weights; freeze pretrained parameters; train rank-4 query/value LoRA adapters and the task-specific classification head. Uncertainty and OOD decisions are derived from the resulting predictive outputs. |
| **Training data** | 102,468 OCT images |
| **Downstream tasks** | Retinal-disease diagnosis and out-of-distribution detection |
| **Modalities** | `OCT` |
| **Code** | [github.com/yuanyuanpeng0129/FMUE](https://github.com/yuanyuanpeng0129/FMUE) |

</details>

<a id="model-retfound-202309"></a>
<details>
<summary><b>RETFound</b> — Generalizable disease detection from retinal images <i>(Nature 2023-09)</i></summary>

**[A foundation model for generalizable disease detection from retinal images](https://www.nature.com/articles/s41586-023-06555-x)**

*Nature* · 2023-09 · [Yukun Zhou](https://scholar.google.com/citations?user=ALDx-VUAAAAJ&hl=zh-CN) & [Pearse Keane](https://scholar.google.co.uk/citations?user=-7KS8pYAAAAJ&hl=en)

| | |
| --- | --- |
| **Model** | RETFound |
| **Model type** | Retinal-image foundation model |
| **Backbone** | ViT-L/16 retinal encoder with separate CFP and OCT pretrained checkpoints |
| **Model size** | **303,301,632 parameters (303.3M)** for the no-head encoder used by the official downstream implementation, computed from the released model definition. |
| **Training / adaptation** | Modality-specific masked autoencoder pretraining on unlabeled CFP and OCT images, followed by supervised fine-tuning on ocular-disease and systemic-disease prediction tasks. |
| **Training data** | 1.6 million unlabelled retinal images |
| **Downstream tasks** | Ocular-disease detection and prognosis; prediction of systemic conditions including heart failure and myocardial infarction |
| **Modalities** | `color fundus photography`, `OCT` |
| **Code** | [github.com/rmaphoh/RETFound](https://github.com/rmaphoh/RETFound) |

</details>

---

## Curation notes

- Dates use the first online publication month, and overview entries are ordered by that date.
- Parameter counts are included only when reported by the paper, exposed by official weights, or reproducible from an official architecture/configuration. Each computed count is labeled; unknown or configuration-dependent totals remain explicit.
- The compact overview is intended for discovery. The expandable records hold architecture, data, resources, and representative reported results.
- Publisher PDFs and supplementary PDFs should not be committed to this public repository.
