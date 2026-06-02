# RoLID-11K configs

This directory contains ready-to-run configuration entry points for RoLID-11K baselines.

## Files

- `faster_rcnn_r50_fpn_rolid11k.py`
- `retinanet_r50_fpn_rolid11k.py`
- `atss_r50_fpn_rolid11k.py`
- `dino_4scale_r50_rolid11k.py`
- `gsa_dino_rolid11k.py`

## Dataset layout

Expected COCO-style layout:

```text
data/rolid11k/
├── train/
├── val/
├── test/
└── annotations/
    ├── instances_train.json
    ├── instances_val.json
    └── instances_test.json
```

## Quick commands

```bash
python tools/train.py configs/rolid11k/faster_rcnn_r50_fpn_rolid11k.py
python tools/test.py configs/rolid11k/faster_rcnn_r50_fpn_rolid11k.py work_dirs/faster_rcnn/best_bbox_mAP.pth
```

Replace the config and checkpoint path for other baselines.
