# Week 02 Report - Splits and Preprocessing

## Split (patient-disjoint, stratified by tumor type, seed 42)
| split   | tumor_type   |   slices |   patients |
|:--------|:-------------|---------:|-----------:|
| test    | glioma       |      224 |         14 |
| test    | meningioma   |      116 |         12 |
| test    | pituitary    |      149 |          9 |
| train   | glioma       |      990 |         62 |
| train   | meningioma   |      443 |         57 |
| train   | pituitary    |      651 |         44 |
| val     | glioma       |      212 |         13 |
| val     | meningioma   |      149 |         13 |
| val     | pituitary    |      130 |          9 |

Verified: zero patient overlap between train/val/test.

## Pipeline
1. Resize to 256x256 (image bilinear, mask nearest-neighbour)
2. Per-scan percentile clipping and scaling to [0,1]
3. Z-score normalization, mean=0.2239, std=0.2329, fit on training scans only
4. Augmentation on training only: flip, rotation, scaling, translation (same matrix for image and mask), brightness/contrast, light noise

## Verification
- Same seed gives identical output; different seed gives different augmentation
- Masks remain binary after all transforms
- Val/test pipeline is deterministic and unaugmented
- Before/after grids saved in grids/
