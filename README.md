# HyperKvasir MES Score Annotations

Additional model-generated MES score annotations for the HyperKvasir dataset.
Not clinically approved.

- `labels/`: YOLO segmentation annotations, matched by image filename.
- `masks/`: indexed PNG annotations. Pixel value 255 means unlabeled.
- Class IDs: 0 = MES0, 1 = MES1, 2 = MES2, 3 = MES3.

Unlabeled pixels are not MES0. YOLO text does not encode ignored pixels.
Original images are not included.

## Original Dataset

Borgli, H. et al. HyperKvasir, a comprehensive multi-class image and video
dataset for gastrointestinal endoscopy. Scientific Data 7, 283 (2020).
[Original publication](https://doi.org/10.1038/s41597-020-00622-y).
[Original dataset](https://github.com/simula/hyper-kvasir).

Source dataset attribution: HyperKvasir contributors.
Annotations are additions, not the original dataset's reference annotations.
See the original dataset's [terms](https://github.com/simula/hyper-kvasir#terms-of-use).
License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
