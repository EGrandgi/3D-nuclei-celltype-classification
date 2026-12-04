### 3D-nuclei-celltype-classification
##### TL;DR
We trained 3D CNNs to evaluate whether 3D nuclear morphology alone (DAPI staining) carries sufficient predictive signal to infer cell type without molecular markers.
##### 🎯 Overview and motivation
*  Accurate cell quantification in tissue traditionally requires multi-channel immunofluorescence staining or cytometry, but both have key drawbacks: cytometry destroys tissue architecture, while immunofluorescence is limited by antibody penetration, spectral overlap, and labour-intensive protocols.
*  This repository contains a proof-of-concept pipeline, evaluating whether 3D nuclear morphology alone (DAPI stain) carries sufficient signals to predict cell type with deep learning models (3D CNNs).
*  Here, cell types refers to **cell type as defined by CD45 and CD34 expression** (which provides a practical reference, yet remains incomplete).
##### 🛠️ Pipeline Highlights
<p align="center">
<img src="docs/images/nuclei_extraction-overview.png" alt="Overview of the 3D nuclei extraction and per-nucleus labelling pipeline" width="70%">
</p>

*   **3D nuclei extraction (a):** 3D nuclei are extracted from 3D confocal image stacks using our NucGen3D-trained segmentation models (see [GitHub repository](https://github.com/mathieuserr/nucgen3D) | [🤗 Hugging Face Dataset](https://huggingface.co/datasets/mathieuserr/nucgen3D)).
*   **Ground truth labelling (b):** automated per-nucleus labelling using <span style="color: #F52900;">CD45 (immune cells)</span> and <span style="color: #EDC200;">CD34 (stromal/endothelial cells)</span> immunofluorescence markers.
*   **Multi-label classification model training:** 3D CNNs trained on 8-slice 3D nuclear crops (8x64x64), with a multi-label binary cross-entropy loss. To prevent data leakage, evaluation follows a 4-fold cross-validation protocol with a strict full-image split (all nuclei from a given 3D image remain in the same split).
*   **Prediction:** predicting and visualising the markers on 3D nuclei images, computing per-label metrics (accuracy, precision, recall, F1-score), aggregated macro/micro averages, exact match accuracy, threshold-independent metrics (AUROC, AUPRC), and tissue sample cell composition proportions.
<p align="center">
<img src="docs/images/markers-prediction-example.png" alt="3D confocal image showing nuclear staining and marker predictions" width="70%">
</p>

<sub>3D confocal microscopy image showing raw nuclear staining and corresponding model predictions for markers: <span style="color: #F52900;">CD45 (red)</span> and <span style="color: #EDC200;">CD34 (yellow)</span> status. <span style="color: #00C94A;">Both = green</span>, <span style="color: #797979;">None = grey</span>.</sub>
*   **Model explainability:** feature attribution analysis using Grad-CAM and Saliency Maps to evaluate nuclear attention regions.
<p align="center">
<img src="docs/images/Grad-CAM-maps-example.png" alt="Grad-CAM explainability heatmaps for representative nuclei" width="70%">
</p>

<sub>Example of classification explainability maps (Grad-CAM) for representative nuclei (central slice displayed).</sub>
*   **Additional Module: data augmentation by interpolation:** reconstructs denser 3D nuclear volumes by interpolating intermediate slices between acquired z-planes. This reduces axial directional bias and enriches training data augmentation (e.g. generating 8 interpolated slices to feed 8-slice model training, or upsampling to train full 64-slice 3D models) while enabling flexible reslicing in arbitrary orientations.
<p align="center">
<img src="docs/images/nucleus-interpolation-example.png" alt="Reconstruction of interpolated 3D nuclei volumes allowing arbitrary reslicing" width="70%">
</p>

<sub>Reconstruction of an interpolated 3D nucleus volume (input 8 slices interpolated to 64³), enabling flexible reslicing in arbitrary orientations and generating augmented 3D training crops.</sub>
##### 📊 Key Findings & Results
*   **Predictive signal in 3D nuclear morphology:** Per-label metrics (F1-score, AUROC, AUPRC) and exact match evaluation confirm that 3D nuclear morphology alone (DAPI stain) carries discriminative cues for cell type identification without molecular markers.
*   **Differential marker predictability:** CD45+ immune cells are classified more reliably than CD34+ stromal/endothelial cells, as immune nuclei display distinct morphological features whereas stromal cells exhibit greater structural overlap.
*   **Sample composition recovery:** Evaluating predicted versus ground-truth cell type proportions shows that aggregated model predictions effectively recover global trends for major cell types (e.g. immune cells), though performance drops for rare double-positive progenitors (CD45+/CD34+).
*   **Model explainability:** Grad-CAM attribution heatmaps verify that predictions for positive markers focus directly on internal 3D nuclear regions, whereas negative predictions shift focus outside the nucleus due to the absence of supporting features.
*   **Study limitations:** This proof of concept is constrained by a modest dataset size (1,125 nuclei across 15 images), class imbalance, reliance on only two reference markers (CD34 being non-specific), and a noticeable performance gap between training and validation sets.
##### ⏳ Code Release
⚠️ The codebase is currently being refactored and cleaned for open-source release. Complete scripts for data processing, 3D models training, and evaluation will be published shortly, along with documentation.
##### 📕 More Information
For more details, methods, and full results, you can read **Chapter 6** of:
Grandgirard E. *Simulation-based deep learning for 3D nuclei segmentation and cell type classification in label-free imaging.* PhD thesis, Artificial Intelligence [cs.AI], Université de Toulouse, 2025. NNT: 2025TLSES300. [HAL: tel-05649643](https://hal.science/tel-05649643v1)
##### 🤝 Project Contributors
*  Emma Grandgirard ✉️ egrandgi@gmail.com
*  Corinne Barreau
*  Coralie Sengenès
*  Mathieu Serrurier
*  Célestin Meyer
[RESTORE](https://restore-lab.fr/) | [ANITI](https://aniti.univ-toulouse.fr/fr_fr/) | [IRIT](https://www.irit.fr/) | [EUR CARe](https://care-graduateschool.fr/) | [Université de Toulouse](https://www.utoulouse.fr/)
