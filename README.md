# 3D-nuclei-celltype-classification

### TL;DR
We trained 3D CNNs to evaluate whether 3D nuclear morphology alone (DAPI staining) carries sufficient predictive signal to infer cell type without molecular markers.


### 🎯 Overview and motivation
*  Accurate cell quantification in tissue traditionally requires multi-channel immunofluorescence staining or cytometry, but both have major drawbacks: cytometry destroys tissue architecture, while immunofluorescence is limited by antibody penetration, spectral overlap, and labour-intensive protocols.
* This repository contains a proof-of-concept pipeline evaluating whether 3D nuclear morphology alone (DAPI stain) carries sufficient signals to predict cell type with deep learning models (3D CNNs).
* Here, cell types refers to **cell type as defined by CD45 and CD34 expression** (which provides a practical reference, yet remains incomplete).


### 🛠️ Pipeline Highlights
<p align="center">
  <img src="docs/images/nuclei_extraction-overview.png" alt="xxxxx" width="70%">
</p>
<p align="center">
<sub>Data preparation: segmentation and per-nucleus labelling workflow.</sub>
</p>

* **3D nuclei extraction (a):** 3D nuclei are extracted from 3D confocal image stacks using our NucGen3D-trained segmentation models (see [GitHub repository](https://github.com/mathieuserr/nucgen3D) | [🤗 Hugging Face Dataset](https://huggingface.co/datasets/mathieuserr/nucgen3D)).
* **Ground truth labelling (b):** automated per-nucleus labelling using <span style="color: #F52900;">CD45 (immune cells)</span> and <span style="color: #EDC200;">CD34 (stromal/endothelial cells)</span> immunofluorescence markers.
* **Multi-label classification model training:** 3D CNNs trained on 8-slice 3D nuclear crops (8x64x64), with a multi-label binary cross-entropy loss.
* **Prediction:** predicting and visualising the markers on 3D nuclei images, computing per-label metrics (accuracy, precision, recall, F1-score), aggregated macro/micro averages, exact match accuracy, threshold-independent metrics (AUROC, AUPRC), and tissue sample cell composition proportions.

<p align="center">
  <img src="docs/images/markers-prediction-example.png" alt="xxxxx" width="70%">
</p>

<p align="center">
<sub>3D confocal microscopy image showing DAPI-stained nuclei, and corresponding model predictions for markers: <span style="color: #F52900;">CD45 (red)</span> and <span style="color: #EDC200;">CD34 (yellow)</span> status. <span style="color: #00C94A;">Both = green</span>, <span style="color: #797979;">None = grey</span>.</sub>
</p>

* **Model explainability (attribution methods):** feature attribution analysis using Grad-CAM and Saliency Maps to identify image regions that contribute most to the predictions.
<p align="center">
  <img src="docs/images/Grad-CAM-maps-example.png" alt="xxxxx" width="70%">
</p>

<p align="center">
<sub>Example of classification Grad-CAM maps for representative nuclei (central slice displayed).</sub>
</p>

* **Additional module – data augmentation by interpolation:** reconstructs denser 3D nuclear volumes by interpolating intermediate slices between "real" z-planes. This reduces axial directional bias and enriches training data augmentation (e.g. generating 8 interpolated slices to feed 8-slice model training, or upsampling to train full 64-slice 3D models) while enabling flexible reslicing in arbitrary orientations.
<p align="center">
<img src="docs/images/nucleus-interpolation-example.png" alt="Reconstruction of interpolated 3D nuclei volumes allowing arbitrary reslicing" width="70%">
</p>

<p align="center">
<sub>Reconstruction of an interpolated 3D nucleus volume (input: 8 slices of 64x64 images, interpolated to 64³), enabling flexible reslicing in arbitrary orientations (a). Interpolated nuclei examples (b).</sub>
</p>


### 📊 Key Findings & Results
* **Predictive signal in 3D nuclear morphology:** per-label metrics (F1-score, AUROC, AUPRC) and exact match evaluation confirm that 3D nuclear morphology alone (DAPI stain) carries discriminative cues for cell type identification without molecular markers.
* **Differences in markers' predictability:** CD45+ immune cells are classified more reliably than CD34+ stromal/endothelial cells, as immune nuclei display distinct morphological features whereas stromal cells exhibit greater structural overlap.
* **Sample composition recovery:** evaluating predicted versus ground-truth cell type proportions shows that aggregated model predictions effectively recover global trends for major cell types (e.g. immune cells), though performance drops for rare double-positive nuclei (CD45+/CD34+).
* **Model explainability:** Grad-CAM attribution heatmaps seem to confirm that predictions for positive markers focus directly on regions inside nuclei, whereas negative predictions shift focus outside the nucleus due to the absence of supporting features.
* **Study limitations:** this PoC is constrained by a modest dataset size (1,125 nuclei across 15 images), class imbalance, reliance on only two reference markers (CD34 being non-specific), and a performance gap between training and validation sets.
* **Next steps**: to overcome these constraints, ongoing and future work focuses on scaling up to unlabelled multi-tissue datasets using self-supervised pre-training, expanding beyond CD45/CD34 to richer multi-marker panels, deploying native 3D architectures enriched by 3D interpolation, and developing 1-Lipschitz networks for calibrated, robust, and explainable label-free tissue characterisation.


### ⏳ Code Release
⚠️ The codebase is currently being refactored and cleaned for open-source release. Complete Python scripts for data processing, 3D models training, and evaluation will be published shortly, along with documentation.


### 📕 More Information
For more details, methods, and full results, you can read **Chapter 6** of:

Grandgirard E. *Simulation-based deep learning for 3D nuclei segmentation and cell type classification in label-free imaging.* PhD thesis, Artificial Intelligence [cs.AI], Université de Toulouse, 2025. NNT: 2025TLSES300. [HAL: tel-05649643](https://hal.science/tel-05649643v1)


### 🤝 Project Contributors
- Emma Grandgirard ✉️ egrandgi@gmail.com
- Corinne Barreau
- Coralie Sengenès
- Mathieu Serrurier
- Célestin Meyer

[RESTORE](https://restore-lab.fr/) | [ANITI](https://aniti.univ-toulouse.fr/fr_fr/) | [IRIT](https://www.irit.fr/) | [EUR CARe](https://care-graduateschool.fr/) | [Université de Toulouse](https://www.utoulouse.fr/)
