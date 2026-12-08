---
title: "Bottle Quality Inspection with YOLO11 + ByteTrack"
description: "An industrial vision system that detects, tracks, and counts good vs. deformed bottles on a conveyor using YOLO11, ByteTrack, and a custom voting-based counter."
timestamp: 2026-12-08
tags: ["YOLOv11", "Computer Vision", "Object Tracking", "Deep Learning"]
githubUrl: "https://github.com/princySpatel/bottle-quality-inspection-yolo11"
slug: "bottle-quality-inspection"
---

## Overview

Manual bottle inspection on a production line is slow, subjective, and hard to sustain continuously. This project builds an automated vision pipeline that watches a conveyor video, classifies each bottle as **good** or **deformed**, tracks it across frames with a persistent ID, and counts it exactly once — surfaced through a live dashboard and a Streamlit interface.

The project was inspired by an open-source YOLOv11 bottle-inspection repo, which I rebuilt from the ground up: retraining the model, running a systematic set of optimizer experiments, and replacing the original counting logic with a more robust voting-based approach.

## Technical Architecture

* **Detection:** YOLO11n, fine-tuned on an 81-image dataset (2 classes: `good_bottle`, `deformed_bottle`) from Roboflow Universe.
* **Tracking:** ByteTrack, giving each detected bottle a persistent ID across video frames so it isn't recounted every frame.
* **Counting Logic:** A custom `BottleCounter` that takes a **majority vote** of a track's predicted class across all its frames (instead of trusting only the first frame), applies a **minimum-frames filter** to drop flickering false detections, and an **edge filter** to ignore bottles cut off at the frame boundary.
* **Interface:** A Streamlit app with live good/deformed/total counts, a confidence threshold slider, Start/Stop controls, and CSV export of per-bottle results.

## Key Results & Experiments

* **14 training configurations tested:** baseline (SGD, no augmentation) through 7 optimizers, data augmentation levels, cosine LR scheduling, weight decay, layer freezing, batch size, and model size — all evaluated on held-out validation and test splits.
* **Best configuration (NAdam + augmentation):** improved test mAP50-95 from **0.760 (baseline) to 0.887** — roughly a 15-point gain from systematic tuning alone, on a dataset of only 81 images.
* **Counting fix validated against ground truth:** on a held-out test clip with a known true count of 48 bottles, the original first-frame counting method overcounted significantly; the voting + edge-filter approach brought this much closer to the real count.
* **Extension — synthetic defect generation:** after sharing this project publicly, I was invited by [Repli5](https://www.repli5.com/) to trial their synthetic defect-generation platform. I extended the model to a 3th and 4th class (`scratch`, `stain`) using 23 generated images, with **no regression** on the original good/deformed task (0.900 mAP50-95 vs. 0.887 baseline) — while confirming that detecting the new defect types needs far more than 8–9 training examples per class to learn reliably.

## The Impact

The final pipeline turns a slow, subjective manual process into an automated one: a conveyor video goes in, and accurate good/deformed counts with a per-bottle audit trail come out. More broadly, the project is a worked example of how disciplined experimentation — systematic optimizer comparisons, honest evaluation against ground truth, and careful counting logic — can meaningfully improve a small, resource-constrained computer vision project, even without a large dataset or expensive compute.

## Next Steps

- **Larger-scale synthetic defect experiments:** Following the initial 23-image trial, **Repli5** granted additional generation credits to expand the study. The next phase focuses on generating a much larger, more diverse batch of synthetic `scratch` and `stain` examples to measure how detection accuracy scales with synthetic dataset size and where performance plateaus.

![Streamlit dashboard showing live good, deformed, and total bottle counts](/images/bottle-1.png)

![Streamlit dashboard showing live good, deformed, and total bottle counts](/images/bottle-2.png)

![Repli5 synthetic defect-generation](/images/bottle-3.png)

![Repli5 synthetic defect-generation interface used for the extension trial](/images/bottle-4.png)