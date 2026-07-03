# Tea Bud Detection YOLOv5 Dataset

YOLOv5-format tea bud detection dataset for computer vision training and evaluation.

This repository contains images and YOLO annotation labels for detecting tea buds. It can be used directly with YOLOv5 and other object detection frameworks that support the YOLO label format.

## Dataset Summary

- Task: object detection
- Class count: 1
- Class name: `bud`
- Annotation format: YOLOv5 PyTorch format
- Image size in exported dataset: 640 x 640
- Total images: 4143
- Total label files: 4143

## Dataset Split

| Split | Images | Labels |
| --- | ---: | ---: |
| Train | 3615 | 3615 |
| Valid | 491 | 491 |
| Test | 37 | 37 |

## Directory Structure

```text
.
├── data.yaml
├── train
│   ├── images
│   └── labels
├── valid
│   ├── images
│   └── labels
└── test
    ├── images
    └── labels
```

## Usage With YOLOv5

Place this repository next to your YOLOv5 project or clone it anywhere on your machine, then set the dataset config path when training:

```bash
python train.py --img 640 --batch 16 --epochs 50 --data /path/to/tea-bud-detection-yolov5-dataset/data.yaml --weights yolov5s.pt
```

The `data.yaml` file uses repository-relative paths:

```yaml
path: .
train: train/images
val: valid/images
test: test/images
nc: 1
names:
  0: bud
```

## Preprocessing And Augmentation

According to the exported Roboflow metadata, the dataset applies:

- Auto-orientation with EXIF orientation stripping
- Resize to 640 x 640 using stretch
- Auto-contrast via contrast stretching
- Random rotation between -25 and +25 degrees
- Random exposure adjustment between -49% and +49%
- Salt and pepper noise
- Bounding-box shear augmentation

## Source And License

This dataset was exported from Roboflow Universe.

- Original dataset: teaRob
- Source URL: https://universe.roboflow.com/ycy-9asp0/tearob
- Export date in metadata: December 9, 2023
- License: CC BY 4.0

Please cite or link the original Roboflow Universe dataset when using this dataset.

## Notes

This repository is intended as a clean open-source dataset package. Cache files and local training outputs are not included.
