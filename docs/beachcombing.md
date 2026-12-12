[← Back to MAAPetit-Bench](../README.md)

# MAAPetit-Bench · Beachcombing

> **Task Branch**: Fine-grained marine species & interactive posture detection in coastal *Petit Planet* gameplay.

**MAAPetit-Bench (Beachcombing)** comprises **78 continuous gameplay recordings** (39 Night, 39 Day) sampled at 10 fps into **38,467 1080p frames** with **100% human-verified ground truth** (**79,670 bounding boxes** across 15 standardized class IDs `0–14`). Every frame and source video undergoes irreversible bottom-right player UID erasure. To prevent temporal frame leakage common in video datasets, all benchmark splits are strictly stratified at the **video level**.

| Metric | Value |
| --- | --- |
| Videos / Resolution | 78 videos (39 Night + 39 Day) · `1920×1080` (`30 fps` raw / `10 fps` annotated) |
| Annotated Frames | 38,467 frames (22,067 species · 12,128 reef-only · 4,272 empty negatives) |
| Bounding Boxes / Classes | 79,670 instances · 13 active classes (12 marine species/poses + Reef Rock; 2 reserved slots) |
| Download | [Baidu Netdisk (MAAPetit-Bench / Beachcombing)](https://pan.baidu.com/s/1lPiyg1o-1QWjj91d4OTQGw?pwd=MaaP) · Access Code: `MaaP` |

---

## 1. Qualitative Showcase

![Qualitative Showcase](../assets/beachcombing/fig3_qualitative_showcase.jpg)

*Figure 1. Representative 100% ground-truth annotations across nocturnal (a–c) and diurnal (d–f) coastal scenes, illustrating small-object scale, partial occlusion, water glare, and fine-grained posture distinctions (`Clawed Lobster` vs. `Clawed Lobster (Raised)`, `Langoustine` vs. `Langoustine (Front)`). All player UIDs in the lower-right corner have been seamlessly removed.*

### Ground-Truth Temporal Demos (10 fps)

| Night Sequence (`V35` · 5.0 s) | Day Sequence (`V70` · 5.0 s) |
| :---: | :---: |
| ![Night GT Demo](../assets/beachcombing/demo_night_gt.gif) | ![Day GT Demo](../assets/beachcombing/demo_day_gt.gif) |

*Continuous 10 fps ground-truth sequences illustrating temporal annotation stability, multi-species coverage, and zero-UID rendering across nocturnal (left) and diurnal (right) gameplay.*

---

## 2. Dataset Statistics & Distribution Analysis

![Class Distribution](../assets/beachcombing/fig_class_distribution.png)

*Figure 2. Per-class instance distribution across all annotated categories ordered left-to-right on a logarithmic scale. Each class is assigned a distinct pastel gradient hue with paired Day (left, solid) and Night (right, hatched) bars; totals (Day + Night) are annotated above each class. `Unknown` (ID 11, reserved slot) has 0 instances.*

### Key Observations

- **Background Dominance & Long-Tail Postures**: `Reef Rock` accounts for 64.1% of all boxes (51,065 instances), acting as a dense structural distractor. Among marine species (28,593 boxes), common targets (`Crab`: 5,777; `Urchin / Sea Pineapple`: 3,988; `Fish Shadow`: 3,751) outnumber rare fine-grained states (`Langoustine (Front)`: 632; `Clawed Lobster (Raised)`: 868) by up to **9.1×**. Note that ID `3` (`Urchin / Sea Pineapple`) groups morphologically similar sessile benthic targets (sea urchins and sea pineapples/ascidians).
- **Diurnal Shift Despite 1:1 Video Balance**: Although video counts are strictly balanced (39 Night / 39 Day), night sequences are longer on average (23,505 vs. 14,962 frames) and exhibit higher `Crab` and `Clawed Lobster` density, whereas daytime recordings contain higher proportions of `Shrimp` (58% day), `Shell` (59% day), `Hermit Crab` (56% day), and `Fish Shadow` (56% day).
- **Zero-Leakage Stratification & Natural Negatives**: Retaining all 4,272 empty frames (11.1%) and 12,128 reef-only frames (31.5%) reflects realistic shoreline traversal and suppresses false positives on specular water reflections. Both `eval_70_15_15` (`54 / 12 / 12` videos) and `full_90_10` (`70 / 8` videos) guarantee 1:1 night/day video balance and 100% coverage of all 13 active classes (including `Langoustine`, present in only 7 videos) across every subset.

<details>
<summary><strong>Full 15-Class Taxonomy & Split Breakdown Tables</strong></summary>

#### Class Taxonomy (Mapped 1-to-1 with `10fps_dataset/classes.txt`)

| ID | English Class | Raw Label | Total | Night (V01–39) | Day (V40–78) |
| ---: | --- | --- | ---: | ---: | ---: |
| 0 | `Shrimp` | `虾` | 2,162 | 915 | 1,247 |
| 1 | `Crab` | `蟹` | 5,777 | 3,721 | 2,056 |
| 2 | `Hermit Crab` | `寄居蟹` | 1,533 | 668 | 865 |
| 3 | `Urchin / Sea Pineapple` | `海胆` | 3,988 | 2,294 | 1,694 |
| 4 | `Shell` | `贝壳` | 1,494 | 617 | 877 |
| 5 | `Langoustine` | `海螯虾` | 2,128 | 1,342 | 786 |
| 6 | `Langoustine (Front)` | `海螯虾正面` | 632 | 436 | 196 |
| 7 | `Clawed Lobster` | `螯龙虾` | 1,473 | 981 | 492 |
| 8 | `Clawed Lobster (Front)` | `螯龙虾正面` | 1,453 | 1,002 | 451 |
| 9 | `Clawed Lobster (Raised)` | `螯龙虾举钳` | 868 | 583 | 285 |
| 10 | `Spiny Lobster` | `龙虾` | 3,334 | 1,798 | 1,536 |
| 11 | `Unknown` | `未知` | 0 | 0 | 0 |
| 12 | `Other` | `其他` | 12 | 12 | 0 |
| 13 | `Fish Shadow` | `鱼影` | 3,751 | 1,657 | 2,094 |
| 14 | `Reef Rock` | `礁岩` | 51,065 | 33,647 | 17,418 |

#### Zero-Leakage Video Splits

| Split | Subset | Videos (N+D) | Frames (N+D) | Share | List File |
| --- | --- | ---: | ---: | ---: | --- |
| `eval_70_15_15` | `train` | 54 (27N+27D) | 23,913 (14,253N+9,660D) | 62.2% | `10fps_dataset/eval_train.txt` |
| `eval_70_15_15` | `val` | 12 (6N+6D) | 6,350 (4,122N+2,228D) | 16.5% | `10fps_dataset/eval_val.txt` |
| `eval_70_15_15` | `test` | 12 (6N+6D) | 8,204 (5,130N+3,074D) | 21.3% | `10fps_dataset/eval_test.txt` |
| `full_90_10` | `train` | 70 (35N+35D) | 33,775 (20,535N+13,240D) | 87.8% | `10fps_dataset/full_train.txt` |
| `full_90_10` | `val` | 8 (4N+4D) | 4,692 (2,970N+1,722D) | 12.2% | `10fps_dataset/full_val.txt` |

</details>

---

## 3. Detection Benchmark & Error Analysis

All baselines are trained on an NVIDIA RTX 5090 under a unified protocol: full natural frame distribution (all empty negatives retained), `cls=1.0`, `epochs=50`, `patience=15`, `cos_lr=True`, `close_mosaic=10`, `amp=True`, `seed=42`.

> **Choosing Between `eval_*` (Split) and `full_*` Models (Recommended for Deployment)**
> - **`eval_*` (`eval_70_15_15` · 54 Train / 12 Val / 12 Test videos)**: Strictly holds out 12 unseen videos (21.3% of frames) for unbiased cross-video benchmarking (`Test mAP@50`, `Test mAP@50:95`). Use `eval_*` for fair academic comparisons across architectures and resolutions.
> - **`full_*` (`full_90_10` · 70 Train / 8 Val videos) — ⭐ Recommended for Deployment**: Trains on **~90% of all videos (+41% more training frames: 33,775 vs. 23,913)** with an 8-video validation set solely for early stopping. Because `full_*` covers nearly all coastal scenes and rare posture samples, **always prefer `full_*` weights for production inference and MaaPetit integration** (`full_yolo11s_960` / `full_yolov8n_960` for highest accuracy; `full_yolo11n_640` for ultra-fast CPU inference).

### Quantitative Results (`8/8` Completed)

| Model | Split | Arch | Input | Status | Val P / R (%) | Val mAP@50 | Val mAP@50:95 | **Test mAP@50** | **Test mAP@50:95** | GPU (5090) | **CPU ONNX (1080p)** | Weights |
| --- | --- | --- | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `eval_yolov8n_640` | `eval_70_15_15` | YOLOv8n | 640 | Done (16.6m) | 62.8 / 56.8 | 57.9 | 29.6 | **53.0** | **25.9** | 0.21 ms | 32.1 ms (31 fps) | [PT](../models/weights/eval_yolov8n_640.pt) · [ONNX](../models/onnx/eval_yolov8n_640.onnx) |
| `eval_yolo11n_640` | `eval_70_15_15` | YOLO11n | 640 | Done (24.6m) | 59.4 / 57.9 | 56.6 | 28.2 | **51.0** | **25.4** | 0.34 ms | 28.1 ms (36 fps) | [PT](../models/weights/eval_yolo11n_640.pt) · [ONNX](../models/onnx/eval_yolo11n_640.onnx) |
| `full_yolov8n_640` ⭐ | `full_90_10` | YOLOv8n | 640 | Done (41.7m) | 62.1 / 58.3 | 58.4 | 32.0 | — | — | 0.21 ms | 37.9 ms (26 fps) | [PT](../models/weights/full_yolov8n_640.pt) · [ONNX](../models/onnx/full_yolov8n_640.onnx) |
| `full_yolo11n_640` ⭐ | `full_90_10` | YOLO11n | 640 | Done (45.8m) | 65.7 / 58.9 | 60.3 | 31.5 | — | — | 0.42 ms | 31.9 ms (31 fps) | [PT](../models/weights/full_yolo11n_640.pt) · [ONNX](../models/onnx/full_yolo11n_640.onnx) |
| `eval_yolov8n_960` | `eval_70_15_15` | YOLOv8n | 960 | Done (49.9m) | 65.1 / 59.5 | 59.9 | 30.3 | **60.4** | **30.9** | 0.76 ms | 68.6 ms (15 fps) | [PT](../models/weights/eval_yolov8n_960.pt) · [ONNX](../models/onnx/eval_yolov8n_960.onnx) |
| `full_yolov8n_960` ⭐ | `full_90_10` | YOLOv8n | 960 | Done (76.2m) | 71.6 / 58.5 | 61.8 | 32.9 | — | — | 1.01 ms | 74.5 ms (13 fps) | [PT](../models/weights/full_yolov8n_960.pt) · [ONNX](../models/onnx/full_yolov8n_960.onnx) |
| `eval_yolo11s_960` | `eval_70_15_15` | YOLO11s | 960 | Done (67.0m) | 68.9 / 65.5 | 64.8 | 32.7 | **62.7** | **30.9** | 1.09 ms | 196.7 ms (5 fps) | [PT](../models/weights/eval_yolo11s_960.pt) · [ONNX](../models/onnx/eval_yolo11s_960.onnx) |
| `full_yolo11s_960` ⭐ | `full_90_10` | YOLO11s | 960 | Done (102.1m) | 73.6 / 64.4 | 66.8 | 35.2 | — | — | 1.10 ms | 197.7 ms (5 fps) | [PT](../models/weights/full_yolo11s_960.pt) · [ONNX](../models/onnx/full_yolo11s_960.onnx) |

*Latency protocol: **GPU (5090)** reports Ultralytics FP16 pure inference time per frame on an NVIDIA RTX 5090. **CPU ONNX (1080p)** reports local end-to-end median latency (1920×1080 BGR letterbox preprocess + ONNX Runtime FP32 CPU inference, `opset=12`, 25 timed runs after warmup) on **Intel(R) Core(TM) Ultra 9 185H**. ⭐ denotes `full_90_10` weights recommended for deployment.*

### Benchmark Analysis

- **Generalization Under Video-Level Shift**: `eval_yolo11s_960` achieves **62.7% Test mAP@50** (**30.9% mAP@50:95**) across 12 unseen coastal videos, trailing its validation score (64.8%) by 2.1 pp. This non-trivial val–test gap highlights genuine scene-level diversity (lighting, shoreline geometry, and camera distance) preserved by video-stratified splitting.
- **High Discriminability on Salient & Interactive Classes**: Structural landmarks (`Reef Rock`: >92% AP@50) and distinct high-contrast species/postures (`Clawed Lobster (Raised)`, `Clawed Lobster (Front)`, `Langoustine`, `Fish Shadow`) consistently exceed **70% Test AP@50** even at 640 px.
- **Primary Failure Modes (Small Scale & Pose Confusion)**: Performance degrades sharply on tiny, low-contrast shoreline targets (`Hermit Crab`, `Shrimp`, `Shell`) and scarce pose variants (`Langoustine (Front)`). Downscaling `1920×1080` frames to `640 px` compresses distant targets to <15 px, motivating our ongoing `960 px` and `YOLO11s` evaluation runs.
- **Full-Data Scaling (`full_90_10`)**: Expanding training coverage from 54 to 70 videos raises validation accuracy to **66.8% mAP@50** (`full_yolo11s_960`), making `full_*` weights recommended for downstream real-time deployment.

### Per-Class Evaluation — Best Model (`eval_yolo11s_960` on 12 Unseen Test Videos)

| ID | Class | Precision (%) | Recall (%) | **AP@50 (%)** | **AP@50:95 (%)** |
| ---: | --- | ---: | ---: | ---: | ---: |
| 14 | `Reef Rock` | 85.0 | 95.8 | **94.0** | 71.5 |
| 9 | `Clawed Lobster (Raised)` | 72.8 | 87.8 | **81.8** | 41.8 |
| 8 | `Clawed Lobster (Front)` | 92.5 | 77.7 | **81.4** | 49.4 |
| 5 | `Langoustine` | 94.1 | 52.7 | **76.7** | 33.2 |
| 13 | `Fish Shadow` | 64.7 | 78.1 | **72.0** | 38.5 |
| 3 | `Urchin / Sea Pineapple` | 82.1 | 71.6 | **70.0** | 19.5 |
| 4 | `Shell` | 80.1 | 57.7 | **62.8** | 29.9 |
| 1 | `Crab` | 68.3 | 66.0 | **61.7** | 29.4 |
| 10 | `Spiny Lobster` | 70.1 | 61.6 | **50.6** | 18.8 |
| 6 | `Langoustine (Front)` | 78.9 | 18.4 | **46.5** | 28.3 |
| 0 | `Shrimp` | 56.5 | 49.5 | **46.2** | 16.1 |
| 7 | `Clawed Lobster` | 49.5 | 34.3 | **38.6** | 13.8 |
| 2 | `Hermit Crab` | 43.2 | 47.7 | **32.9** | 11.8 |
| — | **All Active Classes (Mean)** | **72.1** | **61.4** | **62.7** | **30.9** |

### Optical Flow Temporal Ablation (`eval_yolo11s_960` on 12 Unseen Test Videos)

| Method | Test mAP@50 (%) | Δ AP@50 | Test mAP@50:95 (%) | Δ AP@50:95 | Extra Latency |
| --- | ---: | ---: | ---: | ---: | ---: |
| `eval_yolo11s_960` (RGB Single-Frame, 960×960) | **58.98** | — | **28.99** | — | — |
| + Local DIS Optical Flow Box Propagation (`t-1 → t`, 480×270) | **58.19** | -0.79 | **28.77** | -0.22 | +4.3 ms (CPU) |
| + Causal Ego-Flow Temporal EMA (`t-1 → t`, Real-Time) | **59.01** | +0.03 | **28.96** | -0.03 | +2.8 ms (CPU) |
| + Bidirectional Ego-Flow EMA (`t-1 ↔ t+1`, Offline) | **57.97** | -1.01 | **28.76** | -0.23 | +2.8 ms (offline) |

*Key finding (hyperparameters tuned strictly on `eval_val`, evaluated untouched on 12 unseen `eval_test` videos under uniform square `960×960` inference):* Naive local DIS optical-flow box propagation degrades Test mAP@50 by **−0.79 pp** (notably **−2.34 pp** on `Fish Shadow`) because moving water caustics corrupt local flow vectors and propagated phantom boxes introduce high-confidence false positives. Replacing local patch flow with **global ego-motion DIS flow (`320×180`, +2.8 ms CPU) + causal EMA rescoring** eliminates water-drift degradation and yields consistent gains on small/partially occluded species (`Hermit Crab` +0.94 pp, `Spiny Lobster` +0.70 pp, `Urchin / Sea Pineapple` +0.68 pp, `Clawed Lobster` +0.40 pp; Val mAP@50:95 +0.31 pp, overall Test mAP@50 +0.03 pp), while revealing that inference-only temporal rescoring cannot exceed the single-frame RGB recall ceiling.

### Single-Class Specialist Ablation (`Fish Shadow` on 12 Unseen Test Videos)

| Model | Training Scope | Test P (%) | Test R (%) | **Test AP@50 (%)** | **Test AP@50:95 (%)** | CPU ONNX (1080p) | Weights |
| --- | --- | ---: | ---: | ---: | ---: | ---: | :---: |
| `eval_yolo11s_960` | 15-Class Unified (all 23,913 train frames) | 64.7 | **78.1** | 72.0 | 38.5 | 196.7 ms (5.1 fps) | [PT](../models/weights/eval_yolo11s_960.pt) · [ONNX](../models/onnx/eval_yolo11s_960.onnx) |
| `eval_fish_yolo11s_960` | 1-Class Fish Specialist (2,410 pos + 4,820 hard neg) | **66.6** | 72.4 | **72.1** | **40.4** | 1242.5 ms (0.8 fps) | [PT](../models/weights/eval_fish_yolo11s_960.pt) · [ONNX](../models/onnx/eval_fish_yolo11s_960.onnx) |

*Takeaway: Specializing solely on `Fish Shadow` tightens bounding-box localization (**+1.9 pp AP@50:95**, **+1.9 pp Precision**), while AP@50 remains virtually identical (72.1% vs. 72.0%). Multi-class supervision in the unified model preserves higher Recall (78.1% vs. 72.4%) because explicit `Reef Rock` and `Urchin / Sea Pineapple` labels act as structured hard negatives.*

<details>
<summary><strong>Per-Class Test AP@50 (%) Comparison Across All Evaluation Models</strong></summary>

| Class | `eval_yolov8n_640` | `eval_yolo11n_640` | `eval_yolov8n_960` | `eval_yolo11s_960` |
| --- | ---: | ---: | ---: | ---: |
| `Shrimp` | 35.3 | 34.3 | 36.9 | 46.2 |
| `Crab` | 53.4 | 51.0 | 60.0 | 61.7 |
| `Hermit Crab` | 18.6 | 19.1 | 34.3 | 32.9 |
| `Urchin / Sea Pineapple` | 53.6 | 52.2 | 66.4 | 70.0 |
| `Shell` | 37.8 | 28.2 | 50.1 | 62.8 |
| `Langoustine` | 71.7 | 69.3 | 81.4 | 76.7 |
| `Langoustine (Front)` | 18.7 | 24.1 | 35.6 | 46.5 |
| `Clawed Lobster` | 16.6 | 43.5 | 47.5 | 38.6 |
| `Clawed Lobster (Front)` | 82.8 | 68.3 | 73.3 | 81.4 |
| `Clawed Lobster (Raised)` | 86.7 | 67.1 | 85.3 | 81.8 |
| `Spiny Lobster` | 51.2 | 41.2 | 49.0 | 50.6 |
| `Fish Shadow` | 70.5 | 70.6 | 72.0 | 72.0 |
| `Reef Rock` | 92.6 | 93.8 | 93.7 | 94.0 |
| **Overall mAP@50** | **53.0** | **51.0** | **60.4** | **62.7** |

</details>

---

## 4. Reproducibility

1. Download `10fps_dataset.tar` from [Baidu Netdisk](https://pan.baidu.com/s/1lPiyg1o-1QWjj91d4OTQGw?pwd=MaaP) (code `MaaP`) and extract into `10fps_dataset/`.
2. Run Ultralytics directly against the portable relative-path YAML (works identically on Windows, Linux, and Colab):

```bash
yolo detect train model=yolov8n.pt data=10fps_dataset/data_eval_70_15_15.yaml imgsz=640 epochs=50 patience=15 cls=1.0 cos_lr=True close_mosaic=10 seed=42
```

3. All released `.onnx` weights under `models/onnx/` are exported with `opset=12, simplify=True, nms=False` (input `[1, 3, H, W]`, standard YOLO output `[1, 19, N]`) and verified via ONNX Runtime.
