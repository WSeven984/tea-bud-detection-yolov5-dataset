
teaRob - v7 2023-08-07 12:50pm
==============================

This dataset was exported via roboflow.com on December 9, 2023 at 2:57 AM GMT

Roboflow is an end-to-end computer vision platform that helps you
* collaborate with your team on computer vision projects
* collect & organize images
* understand and search unstructured image data
* annotate, and create datasets
* export, train, and deploy computer vision models
* use active learning to improve your dataset over time

For state of the art Computer Vision training notebooks you can use with this dataset,
visit https://github.com/roboflow/notebooks

To find over 100k other datasets and pre-trained models, visit https://universe.roboflow.com

The dataset includes 4143 images.
Tea are annotated in YOLO v5 PyTorch format.

The following pre-processing was applied to each image:
* Auto-orientation of pixel data (with EXIF-orientation stripping)
* Resize to 640x640 (Stretch)
* Auto-contrast via contrast stretching

The following augmentation was applied to create 3 versions of each source image:
* Random rotation of between -25 and +25 degrees
* Random exposure adjustment of between -49 and +49 percent
* Salt and pepper noise was applied to 6 percent of pixels

The following transformations were applied to the bounding boxes of each image:
* Random shear of between -11° to +11° horizontally and -13° to +13° vertically
* Salt and pepper noise was applied to 4 percent of pixels


