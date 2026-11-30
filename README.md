<div align="center" markdown>

# TACO Litter: Boxes and Masks

20 photos of litter in real scenes, with ten litter classes and no labels, for practising bounding boxes, polygons and masks by hand and with the Smart Tool.

[![GitHub release](https://img.shields.io/github/v/release/supervisely-ecosystem/taco-litter-boxes-and-masks)](https://github.com/supervisely-ecosystem/taco-litter-boxes-and-masks/releases)
[![views](https://app.supervisely.com/img/badges/views/supervisely-ecosystem/taco-litter-boxes-and-masks.png)](https://supervisely.com)
[![downloads](https://app.supervisely.com/img/badges/downloads/supervisely-ecosystem/taco-litter-boxes-and-masks.png)](https://supervisely.com)

![A TACO litter photo in the image labeling toolbox](https://raw.githubusercontent.com/supervisely-ecosystem/taco-litter-boxes-and-masks/master/cover.png)

</div>

## Overview

This sample project contains 20 photos of litter in real scenes from the TACO dataset: woods, roads, pavements and beaches. Each photo has large shapes, such as cups, bottles, cans and cartons, next to thin or small parts, such as straws, bottle caps, pop tabs and cigarette butts. So the same image has work that suits pointing (box corners, polygon vertices) and work that suits tracing (long outlines, mask edges).

The project has one dataset, `ds0`, and ten classes, each of shape **Any Shape**, so an object can be drawn as a bounding box, a polygon or a mask. It has no labels:

`bottle`, `bottle cap`, `can`, `carton`, `cup`, `plastic bag or wrapper`, `cigarette`, `paper`, `other plastic`, `other litter`.

Use it to:

- place bounding boxes with two clicks and polygon vertices one by one;
- trace masks with the Mask Pen and clean their edges with the Brush;
- box an object with the Smart Tool and correct the mask it draws.

## How to Use This Project

1. Click **Get project** in the Supervisely Ecosystem and choose a team and a workspace.
2. Open the `ds0` dataset and an image in the image labeling toolbox.
3. Pick a class and draw each litter item with the tool that suits it.

See the complete walkthrough in [Mouse, Pen, Trackball or Touch for Image Annotation](https://docs.supervisely.com/use-cases/annotation-services/image-annotation-input-devices).

## Download

Download the project in Supervisely format: [project.zip](https://github.com/supervisely-ecosystem/taco-litter-boxes-and-masks/releases/download/v1.0.0/project.zip).

## Dataset Source and License

The images come from **TACO: Trash Annotations in Context** by Pedro F. Proença and Pedro Simões ([tacodataset.org](http://tacodataset.org), [GitHub](https://github.com/pedropro/TACO)). TACO's annotations are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Each image has its own licence, listed with its original URL in TACO's annotation file (`data/annotations.json`), and an image with no licence entry is CC BY 4.0 by TACO's terms. Every image in this project has no licence entry, so every image here is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Citation:

> Proença, P. F., Simões, P. (2020). TACO: Trash Annotations in Context for Litter Detection. arXiv preprint arXiv:2003.06975.

```
@article{taco2020,
    title={TACO: Trash Annotations in Context for Litter Detection},
    author={Pedro F Proença and Pedro Simões},
    journal={arXiv preprint arXiv:2003.06975},
    year={2020}
}
```

Changes:

- 20 of TACO's 1,500 images were selected, each with at least one large object (cup, bottle, can or carton) and at least one thin or small part (straw, bottle cap, pop tab or cigarette). Only images from TACO batches 1 to 7 were used: they have no per-image licence entry and so are CC BY 4.0. Batches 8 to 15, whose images are marked `CC` without a version or `ODBL (c) OpenLitterMap & Contributors`, were left out.
- Each file is named after its source batch and file name (`batch_5/000005.JPG` is `batch_5_000005.JPG`). The images were imported into Supervisely, which re-saved them as JPEG with the camera's EXIF rotation applied; they are not otherwise edited.
- The source's annotations are not included. The ten classes group TACO's super-categories: `bottle`, `bottle cap`, `can`, `carton`, `cup`, `cigarette` and `plastic bag or wrapper` (Plastic bag & wrapper) match one each; `paper` is Paper and Paper bag; `other plastic` is Other plastic, Plastic container and Plastic utensils; `other litter` is everything else, including lids, straws, pop tabs, broken glass, styrofoam and Unlabeled litter.

Images and their sources:

| File | TACO file | Source | Licence |
|---|---|---|---|
| `batch_1_000062.JPG` | `batch_1/000062.JPG` | [original](https://img.tacodataset.org/img/40888909583.jpg) | CC BY 4.0 |
| `batch_1_000098.JPG` | `batch_1/000098.JPG` | [original](https://img.tacodataset.org/img/32911423797.jpg) | CC BY 4.0 |
| `batch_1_000115.JPG` | `batch_1/000115.JPG` | [original](https://img.tacodataset.org/img/47855540001.jpg) | CC BY 4.0 |
| `batch_1_000117.JPG` | `batch_1/000117.JPG` | [original](https://img.tacodataset.org/img/40888917783.jpg) | CC BY 4.0 |
| `batch_1_000128.JPG` | `batch_1/000128.JPG` | [original](https://img.tacodataset.org/img/40888924973.jpg) | CC BY 4.0 |
| `batch_2_000021.JPG` | `batch_2/000021.JPG` | [original](https://img.tacodataset.org/img/40889047743.jpg) | CC BY 4.0 |
| `batch_2_000076.JPG` | `batch_2/000076.JPG` | [original](https://img.tacodataset.org/img/40889079733.jpg) | CC BY 4.0 |
| `batch_3_IMG_4862.JPG` | `batch_3/IMG_4862.JPG` | [original](https://img.tacodataset.org/img/47803608982.jpg) | CC BY 4.0 |
| `batch_3_IMG_4996.JPG` | `batch_3/IMG_4996.JPG` | [original](https://img.tacodataset.org/img/47066307114.jpg) | CC BY 4.0 |
| `batch_4_000032.JPG` | `batch_4/000032.JPG` | [original](https://img.tacodataset.org/img/46939797665.jpg) | CC BY 4.0 |
| `batch_5_000005.JPG` | `batch_5/000005.JPG` | [original](https://img.tacodataset.org/img/40889570153.jpg) | CC BY 4.0 |
| `batch_5_000012.JPG` | `batch_5/000012.JPG` | [original](https://img.tacodataset.org/img/32912038327.jpg) | CC BY 4.0 |
| `batch_5_000049.JPG` | `batch_5/000049.JPG` | [original](https://img.tacodataset.org/img/33978899298.jpg) | CC BY 4.0 |
| `batch_5_000067.JPG` | `batch_5/000067.JPG` | [original](https://img.tacodataset.org/img/47803952762.jpg) | CC BY 4.0 |
| `batch_5_000073.JPG` | `batch_5/000073.JPG` | [original](https://img.tacodataset.org/img/32912014107.jpg) | CC BY 4.0 |
| `batch_6_000024.JPG` | `batch_6/000024.JPG` | [original](https://img.tacodataset.org/img/47856258921.jpg) | CC BY 4.0 |
| `batch_7_000022.JPG` | `batch_7/000022.JPG` | [original](https://img.tacodataset.org/img/47066834024.jpg) | CC BY 4.0 |
| `batch_7_000036.JPG` | `batch_7/000036.JPG` | [original](https://img.tacodataset.org/img/40889669113.jpg) | CC BY 4.0 |
| `batch_7_000051.JPG` | `batch_7/000051.JPG` | [original](https://img.tacodataset.org/img/47066847104.jpg) | CC BY 4.0 |
| `batch_7_000078.JPG` | `batch_7/000078.JPG` | [original](https://img.tacodataset.org/img/32912184137.jpg) | CC BY 4.0 |
