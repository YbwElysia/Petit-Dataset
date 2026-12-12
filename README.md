<div align="center">

<img src="assets/logo.svg" alt="PetitBench" width="180" height="180" />

# PetitBench

**A Visual Perception & Temporal Detection Benchmark Suite for *Petit Planet***

[![Benchmark](https://img.shields.io/badge/benchmark-Models%204%2F8-2c5f7c)](docs/beachcombing.md)
[![Game](https://img.shields.io/badge/game-Petit%20Planet-d6a24a)](#benchmark-branches)
[![Scale](https://img.shields.io/badge/beachcombing-78%20Videos%20%7C%2038%2C467%20GT%20Frames-3d8b7d)](docs/beachcombing.md)
[![Companion](https://img.shields.io/badge/ecosystem-MaaPetit-4c8bf5)](https://github.com/architect9331/MaaPetit)
[![License](https://img.shields.io/badge/usage-Non--Commercial%20Research-55606b)](#copyright--compliance)

[Branches](#benchmark-branches) · [Beachcombing Report](docs/beachcombing.md) · [Download](#dataset-download) · [Quick Start](#quick-start) · [Compliance](#copyright--compliance)

</div>

## Overview

**PetitBench** is an open, video-level visual benchmark suite built from real gameplay recordings of *Petit Planet*, designed to evaluate object detection, fine-grained pose recognition, and temporal stability under real in-game lighting and occlusion shifts. All media are irreversibly stripped of player UIDs.

## Benchmark Branches

| Branch | Task | Scale | Best Baseline | Details |
| --- | --- | --- | --- | --- |
| **Beachcombing** | Fine-grained marine species & posture detection | 78 videos (39N+39D) · 38,467 GT frames · 79,670 boxes · 15 IDs | `eval_yolov8n_640` (53.0% Test mAP@50) | **[Full Report & Charts →](docs/beachcombing.md)** |
| *Future Branches* | Fishing / Foraging / UI perception | Planned | - | *Contributions welcome* |

## Dataset Download

| Package | Hosting | Access Code | Contents |
| --- | --- | :---: | --- |
| **PetitBench Archives** | [Baidu Netdisk (PetitBench)](https://pan.baidu.com/s/1lPiyg1o-1QWjj91d4OTQGw?pwd=MaaP) | `MaaP` | `10fps_dataset.tar` (11.14 GB: 38,467 1080p frames + YOLO labels) & `origin-data.tar` (3.47 GB: 78 UID-free 30fps videos) |
| **Metadata, Splits & Weights** | Synced in this repository | — | Portable `data_*.yaml`, zero-leakage split lists, analysis figures, and trained weights (`models/weights/*.pt` & `models/onnx/*.onnx`) |

## Quick Start

```python
from ultralytics import YOLO

# Inference with a released PetitBench weight
model = YOLO("models/weights/eval_yolov8n_640.pt")
results = model.predict("frame.jpg", imgsz=640, conf=0.25)

# Reproduce training after extracting 10fps_dataset.tar (zero path edits required)
YOLO("yolo11n.pt").train(data="10fps_dataset/data_eval_70_15_15.yaml", epochs=50, imgsz=640, cls=1.0)
```

## Repository Structure

```text
PetitBench/
├── assets/                    # Project logo & publication figures
├── docs/beachcombing.md       # Dedicated Beachcombing dataset report, charts & benchmarks
├── 10fps_dataset/             # Portable YAMLs, metadata.json, split lists (images/labels via Netdisk)
├── models/                    # RTX 5090 benchmark weights (.pt / .onnx), metrics & evaluation curves
└── origin-data/               # [Netdisk] 78 UID-free 30fps raw gameplay videos
```

## Copyright & Compliance

- **Visual Assets**: All *Petit Planet* gameplay footage, character models, creatures, and UI elements remain the intellectual property of **miHoYo / HoYoverse**. No open-source license applies to official game assets.
- **Non-Commercial Scope**: Provided strictly for academic research and non-commercial technical exchange, aligned with [MaaPetit](https://github.com/architect9331/MaaPetit). No unpacked assets or confidential test content are included. Rights holders may request immediate takedown via GitHub Issues.
