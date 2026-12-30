# POSE_TopDown_HRNet

**PAI-SG Phase 11 `HRNet` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| HRNet | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 1.000 | 5 / 5 |

## Method

Three parallel resolutions with repeated fusion. Reference: the mean pose; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Sun et al., Deep high-resolution representation learning for human pose estimation, CVPR 2019

## Results

Data: SYNTHETIC articulated figures: 13 joints drawn as coloured limbs on a textured background with distractors, 128x96, one figure per image; 1,024 fixed test images. No human images.

Value: PCK@0.1 (joint within 10 % of the figure height).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_hrnet_v2` | 1.000 | 0.613 | 0.812 | 0.209 -> 0.004 | pass |
| 778 | `po_hrnet_v2_s778` | 1.000 | 0.612 | 0.812 | 0.210 -> 0.004 | pass |
| 779 | `po_hrnet_v2_s779` | 0.999 | 0.613 | 0.813 | 0.232 -> 0.004 | pass |
| 780 | `po_hrnet_v2_s780` | 1.000 | 0.612 | 0.812 | 0.218 -> 0.004 | pass |
| 781 | `po_hrnet_v2_s781` | 1.000 | 0.614 | 0.814 | 0.206 -> 0.004 | pass |

All 5 finished seeds: mean 1.000, range 0.999 - 1.000 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 3041325 |
| bs | 32 |
| train_min | 2.5 |
| pck_005 | 0.9994 |
| mean_pose_pck | 0.6125 |
| peak_vram_gb | 0.43 |

</details>

Synthetic figures only: this says nothing about accuracy on real people (COCO, MPII, Human3.6M).

## Earlier version (kept)

First version without BatchNorm after the branch fusion (the paper has it): one of the five seeds collapsed to empty heat maps; v2 adds it.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_hrnet` | 1.000 | 0.613 | 0.812 | 1.971 -> 0.006 | pass |
| 778 | `po_hrnet_s778` | 0.999 | 0.612 | 0.812 | 2.591 -> 0.005 | pass |
| 779 | `po_hrnet_s779` | 0.000 | 0.613 | 0.813 | 2.548 -> 0.886 | fail(below_min) |
| 780 | `po_hrnet_s780` | 1.000 | 0.612 | 0.812 | 2.639 -> 0.006 | pass |
| 781 | `po_hrnet_s781` | 1.000 | 0.614 | 0.814 | 3.488 -> 0.006 | pass |

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `po_hrnet_v2_model.pth` (12.3 MB), SHA-256 `ee9fda7db9587b6b804c0840909c447ade2da185cddfa1660de7b3b9af49053f`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose.py --model hrnet --name po_hrnet_v2
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
