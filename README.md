# LAGER

**Language-Prior and Geometry-Guided Expert Routing for Robust 3D Object Detection**

Official repository for LAGER, a framework for robust camera–LiDAR 3D object detection. LAGER combines pretrained language priors with local geometric evidence to adapt the contributions of camera, LiDAR, and fusion experts for each object query.

## Overview

![LAGER framework](assets/framework.png)

LAGER consists of three components:

- **Query-aligned Reliability Evidence (QRE):** gathers semantic support from a frozen SigLIP encoder, cross-modal consistency, and local geometric support.
- **Evidence-guided Preference Correction (EPC):** refines the base router's expert preferences using query-local evidence.
- **Weighted Expert Aggregation (WEA):** combines available expert outputs through soft aggregation.

## Results

Performance of **LAGER-Soft** reported in the manuscript:

| Evaluation setting | mAP | NDS |
| --- | ---: | ---: |
| Clean nuScenes | 72.30 | 74.20 |
| nuScenes-R: mean over six sensor failures | 60.55 | 65.03 |

The sensor-failure-trained model is also evaluated on nuScenes-C weather corruptions without weather-specific training or fine-tuning.

## Visualization

Comparisons include **MoME**, **LAGER w/o SigLIP**, **LAGER-Hard**, and **LAGER-Soft**.

### Object-level LiDAR failure

![Detection comparison under object-level LiDAR failure](assets/object_failure.png)

In this example, target 1 retains only one LiDAR point. LAGER-Soft detects the trailer missed by the other three methods. The lower panel shows the selected targets' expert contributions and semantic support.

### Four-beam LiDAR reduction

![Detection comparison under four-beam LiDAR reduction](assets/beam_reduction.png)

Camera crops and bird's-eye-view predictions illustrate detection with sparse LiDAR input. All methods use a confidence threshold of 0.35. LAGER-Soft detects both highlighted cars, each with no remaining LiDAR points, and produces no false positives in this frame.

## Code

This repository currently provides the project overview and visualizations. Installation, training, and evaluation instructions will accompany the code release.
