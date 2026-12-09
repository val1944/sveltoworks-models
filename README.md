# SveltoWorks models

Model files that SveltoWorks Lister downloads the first time a feature needs them. This repository holds data only:
no code, and nothing here is ever run as a program. Lister refuses any file whose SHA-256 checksum does not match
the one built into the app.

The files are attached to this repository's releases, not stored in its folders.

## showroom-1: car outline model

`showroom-lite-half.onnx`: finds a car's outline in a photo, so the car can be placed in front of a dealership's
showroom photo.

| | |
|---|---|
| Size | 91,930,887 bytes |
| SHA-256 | `ebaf989487c789906529bfe3a36c2290b14705c48b1379ed2a3fa6d2e3e5b30b` |
| Format | ONNX, opset 19 (uses `DeformConv`), runs with ONNX Runtime on the processor |
| Input `photo` | float32, 1 x 3 x 1024 x 1024: RGB resized to 1024 x 1024, scaled to 0-1, then normalised with mean (0.485, 0.456, 0.406) and standard deviation (0.229, 0.224, 0.225) |
| Output `outline` | float32, 1 x 1 x 1024 x 1024: 0 (background) to 1 (car) |

Weights are stored at half precision and worked out at full precision.

### Where it comes from

- The model is BiRefNet-lite (Swin-T backbone) by ZhengPeng and co-authors, MIT licence:
  https://github.com/ZhengPeng7/BiRefNet. Its licence is in [LICENSE](LICENSE).
- SveltoWorks fine-tuned it on 3,994 car photos from the Open Images Dataset
  (https://storage.googleapis.com/openimages/web/index.html). The photos are CC BY 2.0 by their own authors, each
  credited in [PHOTO-CREDITS.csv](PHOTO-CREDITS.csv). The car boxes are Open Images annotations, CC BY 4.0, Google
  LLC. The photos themselves are not included here.
- The fine-tuning targets were outlines drawn by the full-size BiRefNet (same authors, MIT licence).

### Licence

The model file is shared under the same MIT licence as BiRefNet ([LICENSE](LICENSE)), with the credits above.
