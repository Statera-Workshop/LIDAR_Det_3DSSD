# LIDAR_Det_3DSSD

**PAI-SG Phase 11 `3DSSD` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| 3DSSD | `perception.detection` | supervised | from_scratch, S budget | pass | 0.780 | 6 / 6 |

## Method

Fusion sampling (distance and feature space), shifted candidate points, centre-ness targets, no up-sampling layers. Reference: random LiDAR points as centres; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Yang et al., 3DSSD: Point-based 3D single stage object detector, CVPR 2020

## Results

Data: KITTI Object LiDAR, first 3,000 training frames, every 5th frame is test; 0-48 m ahead, 24 m to each side; class Car.

Value: AP (11 points), a detection is correct when its bird's-eye centre is within 1 m of the labelled one. **Not the KITTI IoU rule**.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `lm_3dssd` | 0.780 | 0.002 | 0.202 | 4.282 -> 0.897 | pass |
| 778 | `lm_3dssd_s778` | 0.772 | 0.002 | 0.202 | 4.282 -> 0.921 | pass |
| 779 | `lm_3dssd_s779` | 0.773 | 0.002 | 0.202 | 4.291 -> 0.915 | pass |
| 780 | `lm_3dssd_s780` | 0.775 | 0.002 | 0.202 | 4.322 -> 0.892 | pass |
| 781 | `lm_3dssd_s781` | 0.775 | 0.002 | 0.202 | 4.299 -> 0.888 | pass |
| 782 | `lm_3dssd_s782` | 0.773 | 0.002 | 0.202 | 4.315 -> 0.909 | pass |

All 6 finished seeds: mean 0.775, range 0.772 - 0.780 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 454410 |
| train_min | 11.5 |
| simple_reference | 0.0019 |
| peak_vram_gb | 1.84 |

</details>

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `lm_3dssd_model.pth` (1.9 MB), SHA-256 `6c1b578e4dee94aaaa05b7bd5cc75b746f5eed28161e3e4b3115e540787e71ed`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_mix.py --model 3dssd --name lm_3dssd
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
