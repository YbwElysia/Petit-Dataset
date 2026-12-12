<div align="center">

<img src="assets/logo.svg" alt="MAAPetit-Bench" width="180" height="180" />

# MAAPetit-Bench

**A Visual Perception & Temporal Detection Benchmark Suite for *Petit Planet***

[![Sub-Datasets](https://img.shields.io/badge/sub--datasets-1%20Released%20%7C%20Expanding-3d8b7d)](#benchmark-branches)
[![Game](https://img.shields.io/badge/game-Petit%20Planet-d6a24a)](#overview)
[![Ecosystem](https://img.shields.io/badge/ecosystem-MaaPetit-4c8bf5)](https://github.com/architect9331/MaaPetit)
[![Usage](https://img.shields.io/badge/usage-Non--Commercial%20Research-55606b)](#copyright--compliance)

[Branches](#benchmark-branches) · [Download](#dataset-download) · [Quick Start](#quick-start) · [Structure](#repository-structure) · [Compliance](#copyright--compliance)

</div>

## Overview

**MAAPetit-Bench** is an open, video-level visual benchmark suite built from real gameplay recordings of *Petit Planet*, designed to evaluate object detection, fine-grained pose recognition, and temporal stability under real in-game lighting and occlusion shifts. All media are irreversibly stripped of player UIDs.

## Benchmark Branches

| Branch | Task | Scale | Best Baseline | Details |
| --- | --- | --- | --- | --- |
| **Beachcombing** | Fine-grained marine species & posture detection | 78 videos (39N+39D) · 38,467 GT frames · 79,670 boxes · 15 IDs | `eval_yolo11s_960` (62.7% Test mAP@50) | **[Full Report & Charts →](docs/beachcombing.md)** |
| *Future Branches* | Fishing / Foraging / UI perception | Planned | - | *Contributions welcome* |

## Dataset Download

| Sub-Dataset | Hosting | Access Code | Archives & Contents |
| --- | --- | :---: | --- |
| **Beachcombing** | [Baidu Netdisk](https://pan.baidu.com/s/1lPiyg1o-1QWjj91d4OTQGw?pwd=MaaP) | `MaaP` | `10fps_dataset.tar` (11.14 GB: 38,467 1080p frames + YOLO labels) & `origin-data.tar` (3.47 GB: 78 UID-free 30fps videos) |
| *Future Sub-Datasets* | TBD | — | *Fishing / Foraging / UI perception (planned)* |

> Portable `data_*.yaml`, zero-leakage split lists, analysis figures, and trained weights (`models/weights/*.pt` & `models/onnx/*.onnx`) are synced directly in this repository.

## Quick Start

```python
from ultralytics import YOLO

# Inference with our flagship full-split weight (90% training videos; best accuracy for deployment)
model = YOLO("models/weights/full_yolo11s_960.pt")
results = model.predict("frame.jpg", imgsz=960, conf=0.25)

# Reproduce training after extracting 10fps_dataset.tar (zero path edits required)
YOLO("yolo11n.pt").train(data="10fps_dataset/data_eval_70_15_15.yaml", epochs=50, imgsz=640, cls=1.0)
```

## Repository Structure

```text
MAAPetit-Bench/
├── assets/                    # Project logo & publication figures
├── docs/beachcombing.md       # Dedicated Beachcombing dataset report, charts & benchmarks
├── 10fps_dataset/             # Portable YAMLs, metadata.json, split lists (images/labels via Netdisk)
├── models/                    # RTX 5090 benchmark weights (.pt / .onnx), metrics & evaluation curves
└── origin-data/               # [Netdisk] 78 UID-free 30fps raw gameplay videos
```

## Copyright & Compliance

- **Visual Assets**: All *Petit Planet* gameplay footage, character models, creatures, and UI elements remain the intellectual property of **miHoYo / HoYoverse**. No open-source license applies to official game assets.
- **Non-Commercial Scope**: Provided strictly for academic research and non-commercial technical exchange, aligned with [MaaPetit](https://github.com/architect9331/MaaPetit). No unpacked assets or confidential test content are included. Rights holders may request immediate takedown via GitHub Issues.
